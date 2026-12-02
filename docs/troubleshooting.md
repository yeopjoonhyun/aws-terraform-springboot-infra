# 트러블슈팅

## 계정과 권한

### 서울 리전에서 VPC 생성이 거부됨

**증상.** 11월 8일 `terraform plan`은 통과했지만, 서울에서 VPC를 만들 때 `explicit deny in a service control policy` 오류가 났다. `aws sts get-caller-identity`는 성공했고 VPC 조회도 같은 오류로 거부됐다. SCP는 AWS 조직이 계정에서 허용할 작업의 범위를 제한하는 정책이다. [최초 오류 기록](devlog.md#트러블슈팅-apply-실패-scp-explicit-deny)

**확인과 해결.** 처음에는 플랜 제한을 의심해 유료 플랜으로 올렸지만 서울의 거부는 이어졌다. 당시 같은 자격 증명으로 `describe-vpcs`의 리전만 바꾸자 시드니에서 성공했고 서울·도쿄·미국 동부에서는 거부됐다. 프로젝트의 기본 리전을 `ap-southeast-2`로 설정한 뒤 VPC 생성·조회·삭제를 확인했다. 같은 오류를 만나면 호출한 작업과 리전을 먼저 기록한다. [리전별 비교 기록](devlog.md#해결-scp는-플랜이-아니라-리전-제한이었다)

### 시드니에서도 RDS·ALB·NAT 생성이 거부됨

**증상.** 11월 19일에는 시드니에서 RDS·ALB·NAT 생성이 SCP로 거부됐다. AWS의 지출 한도 알림이 온 시각과 CloudTrail의 거부 기록을 대조했다. 당시 지출 한도는 $20이었고 AWS가 표시한 월 예상 사용액은 $37.10이었다. AWS의 프로젝트 지출 한도는 예상 사용액을 기준으로 신규 리소스 생성을 차단할 수 있다. [비용 차단 조사 기록](devlog.md#2026-11-24), [AWS 지출 한도 안내](https://docs.aws.amazon.com/accounts/latest/reference/create-spend-limit.html)

**확인과 해결.** 11월 24일 AWS Settings의 Billing에서 한도를 $40로 조정한 뒤, 같은 리전에서 RDS·ALB·NAT를 생성해 ECS 자동 확장을 검증했다. 실습 후 생성한 리소스와 이미지, 최종 스냅샷까지 삭제했다. 11월 17일 OIDC 공급자 조회를 막았던 요청에는 CloudTrail에 다른 정책 ID가 기록됐다. 같은 오류 문구를 볼 때는 CloudTrail의 대상 작업과 정책, Billing 알림을 함께 확인한다. [재배포와 정리 검증](08-ha-observability.md#실측-결과-2026-11-24), [OIDC 차단 확인 기록](devlog.md#2026-11-25)

### GitHub Actions의 OIDC 역할 전환이 실패함

**증상.** 11월 25일 장기 키를 임시 자격 증명으로 바꾸는 과정에서 `sts:AssumeRoleWithWebIdentity`가 거부됐다. OIDC 토큰의 `sub`는 실행 주체를 나타내는 값이다. 이 저장소의 실패 이벤트에서 소유자와 저장소 이름 뒤에 ID가 붙은 형식(`repo:소유자@ID/저장소@ID:ref:refs/heads/main`)을 확인했다. [OIDC 전환 기록](07-cicd.md#장기-키에서-oidc로-바꾼-과정)

**확인과 해결.** CloudTrail의 실패 이벤트에 남은 `sub`를 역할 신뢰 정책과 대조했다. 실제 형식을 반영하면서 `aud`는 `sts.amazonaws.com`으로, `sub`는 해당 저장소의 `main` 실행으로 제한했다. 새 역할로 CI가 성공한 뒤 기존 IAM 사용자와 키를 삭제했다. 이 형식은 당시 이 저장소에서 관찰한 값이다. [역할 신뢰 정책](../terraform/registry/deployer.tf), [GitHub의 AWS OIDC 설정 안내](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws#configuring-the-role-and-trust-policy)

### Slack 웹훅용 SSM 파라미터의 이름이 거부됨

**증상.** 11월 27일 AWS Systems Manager Parameter Store에 Slack 웹훅을 저장하려고 만든 `/aws-tf-springboot/…` 이름이 `reserved parameter name` 오류로 거부됐다. 파라미터 이름에는 대소문자 구분 없이 `aws`, `ssm` 예약 접두사를 쓸 수 없다. [당시 오류 기록](devlog.md#2026-11-27), [AWS 파라미터 이름 규칙](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-a-parameter.html)

**확인과 해결.** `/saa-notes/slack-webhook`으로 바꿔 `SecureString`으로 저장했고 배포 스크립트도 같은 경로를 읽게 했다. 이후 실습에서 Alertmanager가 Slack으로 경보와 해제 알림을 보냈다. [배포 스크립트](../k8s/deploy.sh), [Slack 경보 실측](10-gitops-monitoring.md#부하-자동-확장-slack-경보)

## 배포

### Argo CD에서 이미지 태그가 사라짐

**증상.** ECR 이미지 주소와 `newTag`를 같은 Kustomize 오버레이에서 관리하자 최종 Deployment의 이미지에서 태그가 빠졌다. Argo CD가 오버레이에 `app=<ECR 주소>`를 적용할 때 같은 계층의 `images` 항목을 덮어쓰면서 `newTag`가 사라졌다. 로컬 Kustomize에서 `edit set image`로 재현했다. [GitOps 설계 결정](10-gitops-monitoring.md#설계-결정)

**확인과 해결.** GitHub Actions가 갱신하는 `newTag`는 `base/kustomization.yaml`에 두고, Argo CD는 `overlays/prod`에서 이름만 바꾸게 했다. 계정 번호가 포함된 ECR 주소는 `deploy.sh`가 배포 시점에 넣는다. 12월 2일 매니페스트 복사본을 가상 레지스트리 주소로 빌드해 같은 계층에서는 태그가 빠지고, 두 계층에서는 최종 `image`에 주소와 태그가 모두 남는 것을 확인했다. [Argo CD 설정](../k8s/argocd-app.yaml), [매니페스트의 base 설정](https://github.com/yeopjoonhyun/aws-tf-springboot-manifests/blob/main/base/kustomization.yaml)

### 숫자로만 된 이미지 태그가 빌드를 막음

**증상.** `newTag: 0000000`을 그대로 쓰면 YAML 파서가 값을 숫자로 해석했다. Kustomize는 `newTag`에 문자열을 요구하므로 `cannot unmarshal number` 오류로 빌드를 중단했다. [11월 27일 개발 일지](devlog.md#2026-11-27)

**확인과 해결.** `newTag: "0000000"`으로 감싸 선행 0을 포함한 문자열로 보존했다. GitHub Actions의 태그 치환도 따옴표를 유지한다. 로컬 빌드에서 따옴표 유무만 바꿔 한쪽은 같은 오류가 나고, 다른 쪽은 최종 이미지에 `:0000000`이 남는 것을 확인했다. [태그 갱신 워크플로](../.github/workflows/ci.yml)

### Application이 Healthy인데 ALB 주소가 비어 있음

**증상.** 11월 27일 첫 배포에서 앱 리소스가 생기기 전에 Argo CD Application이 잠깐 `Healthy`로 표시됐다. 이 값을 완료 조건으로 쓰던 `deploy.sh`는 Ingress에 ALB 주소가 할당되기 전에 끝났다. [첫 동기화 기록](10-gitops-monitoring.md#막힌-것)

**확인과 해결.** 스크립트가 `saa-notes` Deployment 생성을 기다린 뒤 `kubectl rollout status`로 파드 교체 완료를 확인하고, Ingress의 `.status.loadBalancer.ingress[0].hostname`이 채워질 때까지 기다리게 바꿨다. 접속까지 검증할 때는 출력된 주소에서 앱의 HTTP 응답을 확인한다. [배포 스크립트](../k8s/deploy.sh), [설치와 기본 검증](10-gitops-monitoring.md#설치와-기본-검증)

### HPA와 Argo CD가 파드 수를 서로 덮어쓸 수 있음

**원인.** HPA는 부하에 따라 Deployment의 파드 수를 조절한다. Git에 `spec.replicas`를 고정하면 Argo CD의 `selfHeal`이 HPA가 바꾼 값을 Git 값으로 되돌릴 수 있다. 이 문제는 설정을 검토해 예방했다.

**확인과 해결.** Deployment에서 `replicas`를 생략하고 HPA에 CPU 목표 60%와 파드 범위 2~4개를 설정했다. 로컬 빌드에서 두 리소스에 이 설정이 반영되는 것을 확인했고, 11월 27일 EKS 실습에선 부하를 주자 실제로 파드가 2개에서 4개로 늘어났다. [Deployment 설정](https://github.com/yeopjoonhyun/aws-tf-springboot-manifests/blob/main/base/deployment.yaml), [HPA 설정](https://github.com/yeopjoonhyun/aws-tf-springboot-manifests/blob/main/base/hpa.yaml), [자동 확장 실측](10-gitops-monitoring.md#부하-자동-확장-slack-경보)
