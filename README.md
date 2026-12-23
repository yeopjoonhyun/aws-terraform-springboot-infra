# AWS Terraform Spring Boot Infra

Terraform으로 시드니 AWS 인프라를 구축하고, 같은 Spring Boot 노트 API를 **ECS Fargate와 EKS**에 각각 배포했습니다. ECS는 GitHub Actions로, EKS는 Argo CD로 배포하며 두 환경 모두 프라이빗 RDS MySQL을 사용합니다.

## 실측 결과

| ECS 검증 | 결과 |
| --- | --- |
| 롤링 배포 중 API 요청 | **186건 모두 HTTP 200** |
| DB를 사용하지 않는 경로에 10분간 부하 | **435,969건 성공 · 실패 0건** |
| CPU 부하에 따른 자동 확장 | **작업 2개 → 4개**, 부하 종료 후 2개로 복귀 |
| 작업 한 개를 중지하는 동안 헬스 체크 | **130건 모두 HTTP 200** |

[ECS 배포 기록](docs/07-cicd.md#켜진-ecs에-자동-배포-2026-11-18) · [ECS 부하 실측](docs/08-ha-observability.md)

EKS에서는 부하에 따라 파드가 **2개에서 4개로 확장**됐고 Slack 경보와 해제 알림을 받았습니다. 초기 배포 중 요청 40건이 실패해 파드 종료 전 `preStop`으로 15초간 대기하도록 바꿨습니다. 후속 롤백은 **3분 40초**, 요청 실패는 **0건**이었습니다. 배포와 롤백에서 교체한 파드가 각각 2개와 4개였고, 각 조건은 한 번씩 측정했습니다. [확장·경보 실측](docs/10-gitops-monitoring.md#부하-자동-확장-slack-경보), [배포·롤백 실측](docs/10-gitops-monitoring.md#gitops-배포-되돌리기-prestop-비교), [트러블슈팅](docs/troubleshooting.md)

## 아키텍처

그림을 누르면 원본 크기로 볼 수 있습니다.

### ECS Fargate

[![ECS Fargate 아키텍처 구성도](docs/diagrams/ecs-fargate.svg)](docs/diagrams/ecs-fargate.svg)

ECS에서 사용자 요청은 퍼블릭 로드 밸런서를 거쳐 Fargate 작업과 RDS MySQL로 이어집니다. GitHub Actions가 실행 중인 ECS 서비스를 갱신합니다. [ECS 아키텍처 상세](docs/ecs-architecture.md)

### EKS·GitOps

[![EKS·GitOps 아키텍처 구성도](docs/diagrams/eks-gitops.svg)](docs/diagrams/eks-gitops.svg)

EKS에서는 Argo CD가 매니페스트 저장소의 변경을 배포하고, Prometheus와 Alertmanager가 앱 지표를 바탕으로 Slack에 경보를 보냅니다. [EKS·GitOps 아키텍처 상세](docs/eks-gitops-architecture.md)

### EKS 배포에 쓰는 두 저장소

| 저장소 | 관리하는 내용 |
| --- | --- |
| `aws-terraform-springboot-infra` (이 저장소) | Spring Boot 앱 코드와 Dockerfile, AWS 인프라를 만드는 Terraform, 이미지 빌드와 배포를 시작하는 GitHub Actions |
| [aws-tf-springboot-manifests](https://github.com/yeopjoonhyun/aws-tf-springboot-manifests) | 앱을 EKS에서 실행하는 Kubernetes 설정. Deployment, Service, Ingress, 자동 확장 정책과 배포할 이미지 태그를 관리합니다. |

1. 인프라 저장소의 `main`에 앱 코드가 올라오면 GitHub Actions가 ARM64 이미지를 빌드해 ECR에 올립니다.
2. GitHub Actions가 매니페스트 저장소의 `base/kustomization.yaml`에서 이미지 태그(`newTag`)를 갱신해 커밋합니다.
3. Argo CD가 매니페스트 저장소 `main`의 `overlays/prod` 변경을 감지하고 EKS에 새 버전을 배포합니다. [GitOps 배포와 되돌리기](docs/10-gitops-monitoring.md#배포-흐름)

## 기술 스택
| 분류 | 사용 기술 |
|---|---|
| IaC | Terraform |
| Cloud | AWS (VPC, ECS, EKS, ECR, ALB, RDS, CloudWatch, IAM) |
| App | Spring Boot, Docker |
| Kubernetes | EKS, HPA, Kustomize, Helm |
| CI/CD | GitHub Actions, Argo CD |
| 관측 | Prometheus, Alertmanager, CloudWatch |

## 진행 단계
- [x] 1단계: 프로젝트 세팅, Terraform 기본 구성
- [x] 2단계: 네트워크(VPC, 서브넷 6개, 인터넷 게이트웨이, 퍼블릭 라우팅, 보안 그룹 3개)
- [x] 3단계: Spring Boot 앱 Docker화, ECR 업로드 ([문서](docs/03-app-docker.md))
- [x] 4단계: ECS Fargate + ALB 배포 ([문서](docs/04-ecs-alb.md))
- [x] 5단계: Terraform 다지기 (S3 원격 state와 잠금, 루트 분리, 모듈) ([문서](docs/05-remote-state.md))
- [x] 6단계: 데이터 계층 (RDS MySQL, Secrets Manager) ([문서](docs/06-rds.md))
- [x] 7단계: GitHub Actions CI/CD ([문서](docs/07-cicd.md)). main 푸시부터 ECS 무중단 배포까지 자동, AWS 접근은 장기 키 없이 OIDC
- [x] 8단계: [고가용성과 관측](docs/08-ha-observability.md) (멀티 AZ, CPU 자동 확장 2~4개 실측, CloudWatch 경보)
- [x] 9단계: [EKS 전환](docs/09-eks.md) (ARM64 노드 2대, ALB를 통한 RDS 저장 검증)
- [x] 10단계 [GitOps와 모니터링](docs/10-gitops-monitoring.md) (Argo CD 배포·롤백, Prometheus 지표와 Slack 경보 검증)
- [x] 11단계 [RDS 특정 시점 복원(PITR)](docs/11-pitr.md#2026-12-23-재실습-결과) (삭제 노트 복구와 새 노트 저장 검증. 삭제 재현부터 앱 검증까지 20분 25초)
- [x] 포트폴리오 문서 정리 ([구성도](#아키텍처), [삭제 절차](docs/teardown.md), [회고와 후속 조사](docs/retrospective.md), [면접 예상 질문](docs/interview.md))

자세한 계획과 순서를 정한 이유는 [로드맵](docs/roadmap.md)에 있습니다.

## 폴더 구조
```
bootstrap/          # Terraform state를 보관할 S3 버킷 (최초 1회)
terraform/network/  # VPC, 서브넷, 보안 그룹 (전부 무료, 항상 유지)
terraform/registry/ # ECR, GitHub Actions OIDC 배포 역할 (무료, 항상 유지)
terraform/data/     # RDS MySQL, 암호는 Secrets Manager (요금 발생, 쓸 때만 켜기)
terraform/app/      # NAT, ALB, ECS (요금 발생, 쓸 때만 켜기)
terraform/eks/      # EKS, ARM64 노드, NAT (요금 발생, 쓸 때만 켜기)
k8s/                # EKS 플랫폼 설치·정리 스크립트와 Argo CD 설정
app/                # Spring Boot 애플리케이션
docs/        # 설계 문서, 개발 일지, 트러블슈팅 기록
.github/     # GitHub Actions 워크플로 (CI: 테스트, 빌드, Terraform 검사 / CD: ECR 푸시, ECS 배포)
```

## 비용과 삭제 확인

NAT Gateway와 RDS는 실습에 필요한 동안만 켭니다. 시드니에서 ECS 작업 2개와 RDS·NAT·ALB를 730시간 유지하면 기본 구성은 **월 약 $111**로 추산됩니다. 삭제 뒤에는 AWS CLI로 서비스별 잔여 리소스를 확인하고, 별도 프로젝트 `aws-lab-audit`로 태그가 지정된 EBS와 Elastic IP를 조회합니다. [요금·가정과 실습 기록](docs/cost.md), [삭제 후 확인 절차](docs/teardown.md), [aws-lab-audit](https://github.com/yeopjoonhyun/aws-lab-audit)

## 공개 이력 보안 점검

2026년 11월 28일에 인프라·매니페스트·감사 도구 저장소의 당시 공개 Git 이력을 검사했습니다. Gitleaks 탐지는 0건이었고, 실제 개인 AWS 계정 번호와 Terraform state·tfvars·환경 파일도 발견되지 않았습니다. [점검 범위와 결과](docs/devlog.md#공개-이력-보안-점검)
