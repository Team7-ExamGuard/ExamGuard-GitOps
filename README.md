# ExamGuard-GitOps

ArgoCD가 ExamGuard 클러스터에 배포하는 매니페스트 저장소. 이 저장소의 `main`이 곧 클러스터의 원하는 상태다.

```
bootstrap/  app-of-apps 루트 Application (처음 한 번만 kubectl apply)
apps/       ArgoCD Application 정의. 파일 하나 = 배포 단위 하나
charts/     직접 만든 Helm 차트 (examguard: FE·BE·HTTPRoute·HPA·Envoy Gateway 트래픽 정책·NetworkPolicy / grafana-dashboards: Grafana 대시보드 JSON / alert-rules: 알림 규칙 / cloudflared: 시연용 외부 https 주소)
values/     외부 Helm 차트(LGTM 등)에 넣는 설정값
secrets/    암호화한 Secret(SealedSecret)과 암호화용 공개 인증서
```

## 경계

- ArgoCD보다 먼저 설치하는 것(Calico, MetalLB, Envoy Gateway, local-path, CloudNativePG, ArgoCD 자신)은 [ExamGuard-Infra](https://github.com/Team7-ExamGuard/ExamGuard-Infra)에서 관리한다.
- 비밀 값은 그대로 올리지 않는다. Sealed Secrets로 암호화한 파일만 `secrets/`에 올리고, 차트는 Secret 이름만 참조한다.

## Secret 관리 (Sealed Secrets)

`secrets/*.yaml`은 공개 인증서(`secrets/sealing-cert.pem`)로 암호화한 SealedSecret이다. 푸는 데 필요한 봉인 키는 클러스터에만 있고, 컨트롤러(`kube-system`의 `sealed-secrets-controller`)가 풀어서 같은 이름의 Secret을 만든다.

| Secret | 네임스페이스 | 키 | 내용 |
|---|---|---|---|
| `examguard-jwt` | `examguard` | `JWT_SECRET` | JWT 서명 키 (`openssl rand -base64 48`) |
| `grafana-admin` | `observability` | `admin-user`, `admin-password` | Grafana admin 계정 (비밀번호 `openssl rand -base64 24`) |
| `alertmanager-discord` | `observability` | `webhook-url` | 알림 받을 Discord 웹훅 주소 (채널 편집 → 연동 → 웹후크에서 복사). 주소를 아는 사람은 누구나 그 채널에 글을 쓸 수 있다 |
| `cloudflared-credentials` | `cloudflared` | `credentials.json` | Cloudflare 터널 인증 JSON ([외부 접속 주소](#외부-접속-주소-cloudflare-tunnel-시연용)) |
| `examguard-db-backup-r2` | `examguard` | `ACCESS_KEY_ID`, `ACCESS_SECRET_KEY` | DB 백업을 저장할 Cloudflare R2 버킷 `examguard-db-backup`의 API 토큰 (개체 읽기 및 쓰기) |

`examguard-db-app`(DB 접속 정보)은 CloudNativePG가 클러스터 안에서 만들고 관리하므로 여기 없다.

값 바꾸기: 맥북(`brew install kubeseal`)의 저장소 폴더에서 암호화한 뒤 push한다. 클러스터에 접속하지 않아도 된다. 이름·네임스페이스가 다르면 풀리지 않으므로 표와 똑같이 적는다.

```bash
read -rs 'URL?웹훅 주소: '   # zsh. 셸 기록에 남지 않게 입력받는다
printf %s "$URL" | kubectl create secret generic alertmanager-discord -n observability --from-file=webhook-url=/dev/stdin --dry-run=client -o yaml \
  | kubeseal --cert secrets/sealing-cert.pem -o yaml > secrets/alertmanager-discord.yaml; unset URL
```

- Secret이 바뀌어도 Pod는 다시 뜨지 않는다. `examguard-jwt`는 환경 변수로 읽으므로 BE를 다시 띄워야 새 값이 적용된다
- `secrets/`에서 파일을 지우면 클러스터의 Secret도 지워진다
- 손으로 만든 같은 이름의 Secret이 이미 있으면 컨트롤러가 덮어쓰지 않는다. `kubectl annotate secret <이름> -n <네임스페이스> sealedsecrets.bitnami.com/managed=true`를 붙이면 넘겨받는다

봉인 키 백업: 이 키를 잃으면 `secrets/`의 파일을 풀 수 없다. 자동 교체를 꺼 두었으므로(`values/sealed-secrets.yaml`) 한 번만 백업하면 된다. 이 키로 모든 Secret을 풀 수 있으니 저장소에 올리지 않고 비밀번호 관리자 등에 보관한다.

```bash
# CP 노드에서
kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml
```

클러스터를 새로 만들 때는 `bootstrap/root.yaml`보다 먼저 백업한 키를 `kubectl apply -f <백업 파일>`로 넣는다.

## 네트워크 제한 (examguard 네임스페이스)

`charts/examguard/templates/networkpolicy.yaml`에 적힌 연결만 들어올 수 있고 나머지는 막는다. 적용은 Calico가 한다.

| 받는 쪽 | 허용하는 출발지 | 포트 |
|---|---|---|
| BE | Envoy 프록시, Prometheus Agent | 8080 |
| FE | Envoy 프록시 | 8080 |
| DB | BE | 5432 |
| DB | 다른 DB 인스턴스, CloudNativePG 오퍼레이터 | 5432, 8000 |
| DB | CP 노드 (`kubectl cnpg status`가 API 서버를 거쳐 접속) | 8000 |
| DB | Prometheus Agent | 9187 |

- 들어오는 연결만 제한한다. 나가는 연결은 제한하지 않고, 이 규칙은 `examguard` 네임스페이스에만 적용된다
- `examguard`에 새 Pod를 추가하면 들어오는 연결이 모두 막힌 상태로 시작하므로 같은 파일에 허용 규칙을 추가한다
- CP 노드를 추가하거나 IP를 바꾸면 `charts/examguard/values.yaml`의 `networkPolicy.controlPlaneIPs`도 고친다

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
- 알림: `charts/alert-rules/rules/*.yaml` → ConfigMap → Mimir ruler(2개)가 평가 → Mimir Alertmanager(3개). Grafana 알림 화면에서 규칙(데이터소스 Mimir)과 울리는 알림(데이터소스 Mimir Alertmanager)을 본다. 울린 알림은 Discord 채널로도 보낸다 (웹훅 주소는 Secret `alertmanager-discord`)

## 시작

```bash
kubectl apply -f bootstrap/root.yaml
```

Grafana UI: `http://grafana.examguard.internal` (맥북 `/etc/hosts`에 `192.168.1.200 grafana.examguard.internal`, 로그인 정보는 `grafana-admin` Secret)

## 외부 접속 주소 (Cloudflare Tunnel, 시연용)

서비스 시연(외부 폰 접속 포함)은 `https://examguard.space`로 한다. 클러스터 안 cloudflared(`cloudflared` Application, 장비마다 1개)가 Cloudflare로 아웃바운드 연결을 열어 두고 그 연결로 요청을 받으므로, 공인 IP나 공유기 포트포워딩이 필요 없다.

```
폰·브라우저 ─https→ Cloudflare(인증서) ─터널→ cloudflared ─→ Envoy Gateway ─→ HTTPRoute (/api → BE, / → FE)
```

- 밖에 여는 것은 `charts/cloudflared/templates/configmap.yaml`의 ingress 규칙(시연 주소 1개)뿐이고 다른 주소는 404. ArgoCD·Grafana의 HTTPRoute는 호스트 이름 `*.examguard.internal`로만 매칭되므로 내부망 전용 그대로
- k6 부하·장애 실험은 터널을 거치지 않고 내부망(`192.168.1.200`)으로 한다
- 터널 연결 수·요청 수 메트릭(`/metrics`)은 Prometheus Agent가 수집

처음 만들기 (한 번. 도메인이 Cloudflare에 Active 상태여야 한다):

1. 맥북에서 터널을 만든다. `~/.cloudflared/cert.pem`과 인증 JSON은 비밀값이라 그대로 저장소에 올리지 않는다

   ```bash
   brew install cloudflared
   cloudflared tunnel login                                # 브라우저에서 도메인 선택 → ~/.cloudflared/cert.pem
   cloudflared tunnel create examguard                     # 터널 ID 출력, 인증 JSON ~/.cloudflared/<터널 ID>.json 생성
   cloudflared tunnel route dns examguard examguard.space  # DNS에 CNAME examguard.space → <터널 ID>.cfargotunnel.com
   ```

2. 인증 JSON을 암호화해 `secrets/`에 넣는다 (저장소 폴더에서)

   ```bash
   kubectl create secret generic cloudflared-credentials -n cloudflared --from-file=credentials.json=$HOME/.cloudflared/<터널 ID>.json --dry-run=client -o yaml \
     | kubeseal --cert secrets/sealing-cert.pem -o yaml > secrets/cloudflared-credentials.yaml
   ```

3. `charts/cloudflared/values.yaml`의 `tunnel.id`·`tunnel.hostname`을 채워 push하면 ArgoCD가 배포한다 (비어 있으면 렌더링이 실패해 아무것도 배포되지 않는다)
4. 확인: `kubectl -n cloudflared get pods -o wide`(3개 Ready, 장비마다 1개) → 맥북에서 `cloudflared tunnel info examguard`(연결된 cloudflared 3개) → 폰 LTE로 `https://examguard.space` 로그인
5. Cloudflare 대시보드 → SSL/TLS → Edge Certificates → Always Use HTTPS를 켠다 (http로 들어와도 https로 보냄)

공개 전에 시드 계정 비밀번호를 바꾼다. 시드 계정(`admin`, `student1`~`student300`)은 모두 `1234`이고 비밀번호 변경 API가 없으므로 DB의 bcrypt 해시를 직접 바꾼다. admin은 따로, 학생 300명은 k6가 같은 비밀번호로 로그인하므로 공통 비밀번호 하나로 한다.

1. 맥북에서 해시를 만든다. 비밀번호를 두 번 입력하면 `admin:`·`student:` 뒤에 해시(`$2y$10$...`)가 나온다 (`-B` bcrypt, `-C 10` 시드와 같은 cost)

   ```bash
   htpasswd -nBC 10 admin
   htpasswd -nBC 10 student
   ```

2. CP 노드에서 두 해시를 Primary에 넣는다 (`UPDATE 1`, `UPDATE 300`이면 끝)

   ```bash
   read -rp 'admin 해시: ' A
   read -rp 'student 해시: ' S
   P=$(kubectl -n examguard get pod -l cnpg.io/cluster=examguard-db,cnpg.io/instanceRole=primary -o name)
   kubectl -n examguard exec -i "$P" -c postgres -- psql -d examguard -v a="$A" -v s="$S" <<'SQL'
   UPDATE users SET password = :'a' WHERE login_id = 'admin';
   UPDATE users SET password = :'s' WHERE role = 'STUDENT';
   SQL
   unset A S
   ```

- 바꾸기 전에 발급된 JWT는 만료(`access-token-validity: 3h`)까지 유효하다
- k6는 `-e PASSWORD=<학생 비밀번호> -e ADMIN_PASSWORD=<admin 비밀번호>`를 붙여 실행한다 (`ExamGuard-BE/k6/exam.js`, 없으면 `1234`로 로그인해 실패)
- DB를 새로 만들면 시드(`1234`)로 돌아가므로 다시 한다
- 시연·녹화가 아닐 때는 터널을 닫아 둘 수 있다: `values.yaml`의 `replicas`를 `0`으로 push (다시 열 때 `3`)
- 주소를 아예 없앨 때: `replicas: 0`으로 연결을 모두 끊은 뒤 맥북에서 `cloudflared tunnel delete examguard`, Cloudflare DNS에서 CNAME 삭제

## 변경 방법

- 배포 버전 변경: 자동. BE·FE main에 머지되면 CI(`update-gitops` 잡)가 `charts/examguard/values.yaml`의 이미지 `tag`를 커밋 SHA로 바꿔 push하고, ArgoCD가 3분 안에 sync한다
- CI도 이 저장소 main에 커밋하므로, 손으로 고치기 전에는 항상 `git pull`
- 대시보드 변경: UI에서는 저장되지 않는다. `charts/grafana-dashboards/dashboards/*.json`을 고치거나 새 JSON을 넣고 push하면 ArgoCD가 ConfigMap을 바꾸고 Grafana가 30초 안에 다시 읽는다 (uid는 파일마다 다르게). UI에서 고친 뒤 대시보드 설정 → JSON Model을 복사해 붙여 넣어도 된다
- 알림 규칙 변경: UI·API로는 못 고친다(읽기 전용). `charts/alert-rules/rules/*.yaml`을 고치거나 새 파일을 넣고 push하면 ArgoCD가 ConfigMap을 바꾸고 ruler가 1분 안에 다시 읽는다
- 알림 받을 곳·메시지 문구 변경: `values/mimir.yaml`의 `alertmanager.fallbackConfig`
- 알림 발송 테스트: CP 노드에서 `kubectl -n observability port-forward svc/mimir-gateway 18080:80 &` 후 `curl -X POST -H 'Content-Type: application/json' localhost:18080/alertmanager/api/v2/alerts -d '[{"labels":{"alertname":"TestAlert","severity":"warning"},"annotations":{"summary":"테스트 알림"}}]'` → 30초 안에 Discord에 🔥, 약 5~10분 뒤 ✅ (끝나면 `kill %1`)
- 되돌리기: 해당 커밋을 `git revert` 후 push
- ArgoCD로 넘긴 뒤에는 `helm upgrade`·`helm rollback`·`kubectl edit`을 쓰지 않는다 (self-heal이 Git 상태로 되돌린다)
