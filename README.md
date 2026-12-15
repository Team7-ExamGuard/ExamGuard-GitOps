# ExamGuard-GitOps

ArgoCD가 ExamGuard 클러스터에 배포하는 매니페스트 저장소. 이 저장소의 `main`이 곧 클러스터의 원하는 상태다.

```
bootstrap/  app-of-apps 루트 Application (처음 한 번만 kubectl apply)
apps/       ArgoCD Application 정의. 파일 하나 = 배포 단위 하나
charts/     직접 만든 Helm 차트 (examguard: FE·BE·HTTPRoute·HPA·정문 트래픽 정책 / grafana-dashboards: Grafana 대시보드 JSON / alert-rules: 알림 규칙)
values/     외부 Helm 차트(LGTM 등)에 넣는 설정값
```

## 경계

- ArgoCD보다 먼저 설치하는 것(Calico, MetalLB, Envoy Gateway, local-path, CloudNativePG, ArgoCD 자신)은 [ExamGuard-Infra](https://github.com/Team7-ExamGuard/ExamGuard-Infra)에서 관리한다.
- 비밀 값은 올리지 않는다. 차트는 클러스터에 직접 만든 Secret의 이름만 참조한다.
  - `examguard-db-app`: CloudNativePG가 만든 DB 접속 정보
  - `examguard-jwt`: JWT 서명 키 (`kubectl create secret generic examguard-jwt -n examguard --from-literal=JWT_SECRET="$(openssl rand -base64 48)"`)
  - `grafana-admin`: Grafana admin 계정 (`kubectl create secret generic grafana-admin -n observability --from-literal=admin-user=admin --from-literal=admin-password="$(openssl rand -base64 24)"`). 클러스터를 새로 만들 때는 `observability` 네임스페이스가 아직 없으니 `kubectl create namespace observability`를 먼저 한다

## 관측 구성 (observability 네임스페이스)

수집기는 역할별로 따로 띄우고, 저장은 LGTM(Mimir·Loki·Tempo, 원본은 SeaweedFS), 화면은 Grafana가 맡는다.

| 신호 | 수집 (Application) | 개수 | 경로 |
|---|---|---|---|
| 메트릭 | Prometheus Agent (`prometheus`) + kube-state-metrics + node-exporter | 1 + 1 + 노드마다 | kubelet·cAdvisor·KSM·node-exporter·어노테이션 Pod를 긁어 → Mimir (remote_write) |
| 로그 | Vector (`vector`, DaemonSet) | 노드마다 | `/var/log/pods` → Loki |
| 트레이스 | OTel Collector (`otel-collector`) | 2 | BE OTel agent → OTLP 4317·4318 → Tempo |
| 쿠버네티스 이벤트 | OTel Collector (`otel-events`) | 1 (중복 방지) | API 서버 이벤트 → Loki OTLP (`service_name="kubernetes-events"`) |

- 앱 메트릭 수집 대상: Pod에 `k8s.grafana.com/scrape: "true"`와 `k8s.grafana.com/metrics.portName`(필요하면 `metrics.path`)을 붙이면 Prometheus의 `annotated-pods` 잡이 15초마다 수집한다
- Prometheus Agent는 1개라 그 노드가 꺼지면 다른 노드에 다시 뜰 때까지(약 1~2분: 노드 NotReady 판정 40~50초 + 축출 대기 30초 + 기동) 메트릭이 빈다. kube-state-metrics·Grafana·otel-events도 1개라 축출 대기를 기본 5분에서 30초로 줄였다
- metrics-server(`kube-system`, 2개·장비 분산)는 HPA·`kubectl top`용 현재 CPU·메모리만 제공한다 (기록은 위 Mimir 경로)
- Grafana 데이터소스: Mimir(`mimir`, 기본)·Loki(`loki`)·Tempo(`tempo`), `values/grafana.yaml`에서 등록. 로그의 `trace_id` → Tempo 링크, 트레이스 span → 같은 trace ID의 Loki 로그로 이동
- Grafana 대시보드: `ExamGuard` 폴더의 `ExamGuard · 서비스`(API·답안 저장·BE 리소스·로그), `ExamGuard · 클러스터`(노드·Pod·DB 복제·ArgoCD)
- 알림: `charts/alert-rules/rules/*.yaml` → ConfigMap → Mimir ruler(2개)가 평가 → Mimir Alertmanager(3개). Grafana 알림 화면에서 규칙(데이터소스 Mimir)과 울리는 알림(데이터소스 Mimir Alertmanager)을 본다. 보낼 곳(receiver)은 아직 없음

## 시작

```bash
kubectl apply -f bootstrap/root.yaml
```

Grafana UI: `http://grafana.examguard.internal` (맥북 `/etc/hosts`에 `192.168.1.200 grafana.examguard.internal`, 로그인 정보는 `grafana-admin` Secret)

## 변경 방법

- 배포 버전 변경: 자동. BE·FE main에 머지되면 CI(`update-gitops` 잡)가 `charts/examguard/values.yaml`의 이미지 `tag`를 커밋 SHA로 바꿔 push하고, ArgoCD가 3분 안에 sync한다
- CI도 이 저장소 main에 커밋하므로, 손으로 고치기 전에는 항상 `git pull`
- 대시보드 변경: UI에서는 저장되지 않는다. `charts/grafana-dashboards/dashboards/*.json`을 고치거나 새 JSON을 넣고 push하면 ArgoCD가 ConfigMap을 바꾸고 Grafana가 30초 안에 다시 읽는다 (uid는 파일마다 다르게). UI에서 고친 뒤 대시보드 설정 → JSON Model을 복사해 붙여 넣어도 된다
- 알림 규칙 변경: UI·API로는 못 고친다(읽기 전용). `charts/alert-rules/rules/*.yaml`을 고치거나 새 파일을 넣고 push하면 ArgoCD가 ConfigMap을 바꾸고 ruler가 1분 안에 다시 읽는다
- 되돌리기: 해당 커밋을 `git revert` 후 push
- ArgoCD로 넘긴 뒤에는 `helm upgrade`·`helm rollback`·`kubectl edit`을 쓰지 않는다 (self-heal이 Git 상태로 되돌린다)
