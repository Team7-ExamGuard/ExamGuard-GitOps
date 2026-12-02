# ExamGuard-GitOps

ArgoCD가 ExamGuard 클러스터에 배포하는 매니페스트 저장소. 이 저장소의 `main`이 곧 클러스터의 원하는 상태다.

```
bootstrap/  app-of-apps 루트 Application (처음 한 번만 kubectl apply)
apps/       ArgoCD Application 정의. 파일 하나 = 배포 단위 하나
charts/     직접 만든 Helm 차트 (examguard: FE·BE·HTTPRoute)
values/     외부 Helm 차트(LGTM 등)에 넣는 설정값
```

## 경계

- ArgoCD보다 먼저 설치하는 것(Calico, MetalLB, Envoy Gateway, local-path, CloudNativePG, ArgoCD 자신)은 [ExamGuard-Infra](https://github.com/Team7-ExamGuard/ExamGuard-Infra)에서 관리한다.
- 비밀 값은 올리지 않는다. 차트는 클러스터에 직접 만든 Secret의 이름만 참조한다.
  - `examguard-db-app`: CloudNativePG가 만든 DB 접속 정보
  - `examguard-jwt`: JWT 서명 키 (`kubectl create secret generic examguard-jwt -n examguard --from-literal=JWT_SECRET="$(openssl rand -base64 48)"`)

## 시작

```bash
kubectl apply -f bootstrap/root.yaml
```

## 변경 방법

- 배포 버전 변경: 자동. BE·FE main에 머지되면 CI(`update-gitops` 잡)가 `charts/examguard/values.yaml`의 이미지 `tag`를 커밋 SHA로 바꿔 push하고, ArgoCD가 3분 안에 sync한다
- CI도 이 저장소 main에 커밋하므로, 손으로 고치기 전에는 항상 `git pull`
- 되돌리기: 해당 커밋을 `git revert` 후 push
- ArgoCD로 넘긴 뒤에는 `helm upgrade`·`helm rollback`·`kubectl edit`을 쓰지 않는다 (self-heal이 Git 상태로 되돌린다)
