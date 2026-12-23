# 11단계 RDS 특정 시점 복원 실습

자동 백업을 사용해 노트가 삭제되기 전 시점으로 별도 DB를 복원하고, 앱을 그 DB에 연결해 읽기·쓰기를 확인한다. 12월 23일 시드니에서 복원 DB에 연결한 ECS 앱으로 삭제한 노트의 복구와 새 노트 저장을 검증했다. 재실습 전에는 RDS 두 대와 ECS 앱의 예상 비용을 확인하고 승인받는다. [로드맵](roadmap.md#11단계-데이터-복구-실습-pitr-계획), [비용 산정 근거](cost.md)

## 2026-12-12 첫 실습 결과

| 확인 항목 | 결과 |
|---|---|
| 삭제 전 복원점 | 08:08:57 UTC. A를 삭제하기 2초 전 |
| 원본 API | A 삭제 후 404. 삭제 후에 만든 노트 C는 조회 성공 |
| RDS 복원 | 17:12:41 KST에 요청, 17:24:32에 `available`. **11분 51초** |
| ECS 전환과 복원 API 검증 | 작업 정의 등록에서 AWS CLI의 JSON 입력 오류로 중단. 복원본의 A·B·C 확인 및 D 쓰기는 미측정 |

초기 쓰기 요청이 502를 반환했을 때 ALB 대상 하나가 비정상이었다. 두 대상이 모두 정상으로 바뀐 뒤 쓰기를 다시 검증했다. ECS 등록에 실패한 macOS의 `file:///dev/stdin` 입력은 권한이 제한된 임시 JSON 파일로 바꿨다. 수정한 AWS CLI 명령이 파일 내용을 전송하는 것은 로컬 모의 응답으로 검증했다.

17시 25분 45초에 ECS 전환 오류로 실행이 중단됐고, 18시 44분 27초에 정리를 시작했다. 복원 DB, ECS·NAT·ALB, 원본 DB와 최종 스냅샷, ECR 이미지를 지웠다. 18시 55분 3초에 AWS 조회에서 두 RDS 인스턴스와 관리 비밀, 수동 스냅샷·자동 백업, 앱 리소스·이미지가 0개였고 두 Terraform state도 비었다. 준비부터 삭제 확인까지 **2시간 6분 18초**, 원본 RDS 생성 시작부터는 **1시간 59분 58초**였다. [PITR 비용 추정](cost.md#pitr-실습-비용)

## 2026-12-23 재실습 결과

시드니에서 RDS MySQL 단일 AZ 원본과 복원본, ECS Fargate 작업 2개로 검증했다. 원본에서 A와 B를 저장했고 A를 삭제한 뒤 조회 결과가 404인지 확인했다. 삭제 이후에 저장한 C는 원본에서 조회됐다.

| 확인 항목 | 실측 결과 |
|---|---|
| 복원 시점 | 00:58:03 UTC. A를 삭제하기 2초 전 |
| 복원 요청부터 DB 준비까지 | 10:01:53 → 10:13:02 KST. **11분 9초** |
| 복원 DB로 ECS 전환 | 10:14:13 → 10:18:26 KST. 새 작업 정의로 서비스가 안정되고 ALB 대상이 정상 |
| 복원 데이터 읽기 | A와 B의 원래 제목과 ID 확인. 복원 시점 이후에 생성한 C는 404 |
| 복원 DB 쓰기 | 새 노트 D를 저장한 뒤 같은 제목과 ID로 조회. D가 C의 ID를 재사용해 C 확인을 먼저 수행 |
| 복원 요청부터 앱 검증까지 | **16분 37초**. 10:18:30 KST에 읽기·쓰기 확인 |
| 삭제 재현부터 앱 검증까지 | **20분 25초** |

ECS 작업 정의의 임시 JSON 파일 입력이 실제 AWS 환경에서도 통과했다. 앱은 복원본 전용 Secrets Manager 비밀을 읽었고, ALB를 통한 조회와 저장이 모두 성공했다.

10:18:32 KST에 정리를 시작했다. 10:28:58에 시드니에서 RDS 두 대, 관리 비밀, 최종 스냅샷, 자동 백업, ECS, NAT, ALB, 공인 IP, ECR 이미지, CloudWatch 실습 로그와 경보가 모두 0개였고 Terraform의 앱·DB state도 비었다. 확인된 실행 시간은 이미지 업로드 준비부터 삭제 확인까지 **45분 1초**다. [비용 추정](cost.md#pitr-실습-비용)

## 1. 원본 DB와 앱 준비

저장소 루트에서 [개인 계정과 리전 확인](teardown.md#개인-계정과-리전-확인)을 먼저 수행한다. 이후 명령은 같은 Bash 셸에서 실행한다. EKS가 꺼져 있고 같은 이름의 ECS·RDS 실습이 진행 중이지 않은지 확인한다. [ECS 배포 절차](04-ecs-alb.md)에 따라 ARM64 이미지를 ECR에 올린 후 태그를 `TAG`에 넣는다. 실습 중에는 앱 코드나 배포 태그를 바꾸는 `main` 푸시를 피한다.

```bash
set -euo pipefail
: "${TAG:?ECR에 올린 실습용 이미지 태그를 지정하세요}"
source_db=aws-tf-springboot-mysql
cluster=aws-tf-springboot-cluster
service=aws-tf-springboot-app
execution_role=aws-tf-springboot-task-execution
run_id=$(date -u +%Y%m%d%H%M%S)
restored_db="aws-tf-springboot-pitr-${run_id}"
policy_name="read-pitr-secret-${run_id}"
printf '복원 DB ID %s · 임시 정책 이름 %s\n' "$restored_db" "$policy_name"

terraform -chdir=terraform/data apply -var deletion_protection=false
terraform -chdir=terraform/app apply -var "image_tag=$TAG"
aws_sydney ecs wait services-stable --cluster "$cluster" --services "$service"
target_group=$(aws_sydney elbv2 describe-target-groups --names aws-tf-springboot-tg \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws_sydney elbv2 wait target-in-service --target-group-arn "$target_group"
notes_url="$(terraform -chdir=terraform/app output -raw alb_url)/api/notes"

post_note() {
  jq -n --arg title "$1" '{title:$title,category:"PITR",content:"복원 실습"}' |
    curl -fsS --max-time 15 -H 'Content-Type: application/json' --data-binary @- "$notes_url" |
    jq -er --arg title "$1" 'select(.title == $title) | .id'
}
check_note() {
  curl -fsS --max-time 15 "$notes_url/$1" |
    jq -e --arg title "$2" --argjson id "$1" '.id == $id and .title == $title' >/dev/null
}
http_code() {
  curl -sS --max-time 15 -o /dev/null -w '%{http_code}' "$@"
}
db_info() {
  aws_sydney rds describe-db-instances --db-instance-identifier "$1" --query 'DBInstances[0]' --output json
}
```

## 2. 복원 시점을 잡고 삭제 재현

노트 A·B를 저장한 후 기록한 UTC 시각을 복원 대상으로 쓴다. 시각이 저장 및 삭제와 같은 초에 걸치지 않도록 앞뒤에 2초씩 둔다. A를 삭제하고 조회가 404인지 확인한 뒤 C를 저장한다. C는 복원 시점 이후 쓰기가 복원 DB에 포함되지 않는지 확인하기 위한 노트다.

```bash
a_id=$(post_note "A-$run_id")
b_id=$(post_note "B-$run_id")
sleep 2
restore_time=$(date -u +%Y-%m-%dT%H:%M:%SZ)
printf '복원 시점 %s · A %s · B %s\n' "$restore_time" "$a_id" "$b_id"
sleep 2
incident_epoch=$(date -u +%s)
test "$(http_code -X DELETE "$notes_url/$a_id")" = 204
test "$(http_code "$notes_url/$a_id")" = 404
c_id=$(post_note "C-$run_id")
check_note "$c_id" "C-$run_id"
```

## 3. 별도 RDS 인스턴스로 복원

RDS의 최근 복원 가능 시각(`LatestRestorableTime`)이 목표 시각까지 도달했는지 최대 약 10분간 확인한다. 그 뒤 원본의 DB 서브넷 그룹과 보안 그룹을 복원 DB에 명시해 ECS에서 같은 사설 경로로 접근하게 한다. 실습용 복원 DB의 공개 접근과 삭제 방지는 끈다. `available`이 되면 완료 시각을 기록한다. [AWS 복원 명령 옵션](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-instance-to-point-in-time.html)

```bash
restore_ready=false
for attempt in {1..40}; do
  source_info=$(db_info "$source_db")
  latest=$(jq -r '.LatestRestorableTime // empty' <<<"$source_info")
  if [[ -n "$latest" ]] && python3 - "$restore_time" "$latest" <<'PY'
from datetime import datetime
import sys

chosen, latest = (datetime.fromisoformat(value.replace("Z", "+00:00")) for value in sys.argv[1:])
sys.exit(0 if chosen < latest else 1)
PY
  then
    restore_ready=true
    break
  fi
  sleep 15
done
test "$restore_ready" = true || { echo "복원 가능 시각이 목표에 도달하지 않았습니다."; false; }

db_subnet_group=$(jq -er '.DBSubnetGroup.DBSubnetGroupName' <<<"$source_info")
db_class=$(jq -er '.DBInstanceClass' <<<"$source_info")
groups=$(jq -er '[.VpcSecurityGroups[].VpcSecurityGroupId] | select(length > 0) | join(" ")' <<<"$source_info")
read -r -a db_security_groups <<<"$groups"
restore_start=$(date -u +%s)
aws_sydney rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier "$source_db" --target-db-instance-identifier "$restored_db" \
  --restore-time "$restore_time" --db-instance-class "$db_class" \
  --db-subnet-group-name "$db_subnet_group" --vpc-security-group-ids "${db_security_groups[@]}" \
  --no-multi-az --no-publicly-accessible --no-deletion-protection \
  --tags Key=Project,Value=aws-tf-springboot Key=Purpose,Value=pitr >/dev/null
aws_sydney rds wait db-instance-available --db-instance-identifier "$restored_db"
db_available=$(date -u +%s)
```

RDS for MySQL에서는 복원 후 `modify-db-instance`로 관리자 암호 관리를 켠다. RDS가 복원 DB용 Secrets Manager 비밀을 만들고 암호를 관리한다. 복원 DB에 이미 관리 비밀이 있으면 이 변경은 생략한다. [AWS RDS 암호 관리](https://docs.aws.amazon.com/cli/latest/reference/rds/modify-db-instance.html#options)

```bash
if ! db_info "$restored_db" | jq -e '.MasterUserSecret.SecretArn != null' >/dev/null; then
  aws_sydney rds modify-db-instance --db-instance-identifier "$restored_db" \
    --manage-master-user-password --apply-immediately >/dev/null
fi
```

## 4. ECS를 복원 DB에 연결

복원 DB 상태가 `available`, 비밀 상태가 `active`가 될 때까지 최대 약 5분간 기다린다. ECS의 작업 실행 역할에 이번 비밀 하나를 읽는 임시 권한을 준다. 새 작업 정의에는 복원 DB 주소와 비밀의 참조만 넣는다.

```bash
secret_ready=false
for attempt in {1..20}; do
  restored_info=$(db_info "$restored_db")
  if jq -e '.DBInstanceStatus == "available" and .MasterUserSecret.SecretStatus == "active"' \
    <<<"$restored_info" >/dev/null; then
    secret_ready=true
    break
  fi
  sleep 15
done
test "$secret_ready" = true || { echo "복원 DB의 관리 비밀이 준비되지 않았습니다."; false; }
restored_host=$(jq -er '.Endpoint.Address' <<<"$restored_info")
restored_secret=$(jq -er '.MasterUserSecret.SecretArn' <<<"$restored_info")
source_task=$(aws_sydney ecs describe-services --cluster "$cluster" --services "$service" \
  --query 'services[0].taskDefinition' --output text)

jq -n --arg arn "$restored_secret" '{Version:"2012-10-17",Statement:[
  {Effect:"Allow",Action:"secretsmanager:GetSecretValue",Resource:$arn}]}' |
  aws_sydney iam put-role-policy --role-name "$execution_role" --policy-name "$policy_name" \
    --policy-document file:///dev/stdin

restored_task=$(
  umask 077
  task_file=$(mktemp) || exit 1
  trap 'rm -f "$task_file"' EXIT
  aws_sydney ecs describe-task-definition --task-definition "$source_task" --query taskDefinition --output json |
    jq -e --arg host "$restored_host" --arg arn "$restored_secret" '
      {family, executionRoleArn, networkMode, containerDefinitions, requiresCompatibilities, cpu, memory, runtimePlatform}
      | (.containerDefinitions[] | select(.name == "app") | .environment[] | select(.name == "DB_HOST") | .value) = $host
      | (.containerDefinitions[] | select(.name == "app") | .secrets[] | select(.name == "DB_USERNAME") | .valueFrom) = ($arn + ":username::")
      | (.containerDefinitions[] | select(.name == "app") | .secrets[] | select(.name == "DB_PASSWORD") | .valueFrom) = ($arn + ":password::")
    ' >"$task_file" || exit 1
  aws_sydney ecs register-task-definition --cli-input-json "file://$task_file" \
    --query 'taskDefinition.taskDefinitionArn' --output text
)
printf '복원 작업 정의 %s\n' "${restored_task##*/}"
aws_sydney ecs update-service --cluster "$cluster" --service "$service" \
  --task-definition "$restored_task" >/dev/null
aws_sydney ecs wait services-stable --cluster "$cluster" --services "$service"
test "$(aws_sydney ecs describe-services --cluster "$cluster" --services "$service" \
  --query 'services[0].taskDefinition' --output text)" = "$restored_task"
```

새 작업이 뜨지 않으면 ECS 서비스 이벤트와 중지된 작업의 사유를 확인한다. 원본 연결이 필요하면 같은 `update-service` 명령에 `"$source_task"`를 전달하고 서비스 안정 상태를 기다린다. 복원 작업이 연결된 상태에서는 Terraform 재적용을 보류한다. 앱 루트는 원본 DB 주소를 읽기 때문이다.

## 5. 복구 시간과 누락 데이터 기록

복원 DB에서 A·B의 제목과 ID가 맞고 C가 404인지 먼저 확인한다. 복원 시점의 자동 증가 키 때문에 D가 C의 ID를 재사용할 수 있다. 그다음 D를 만들고 조회해 쓰기가 되는지 확인한다.

```bash
check_note "$a_id" "A-$run_id"
check_note "$b_id" "B-$run_id"
test "$(http_code "$notes_url/$c_id")" = 404
d_id=$(post_note "D-$run_id")
check_note "$d_id" "D-$run_id"
app_available=$(date -u +%s)

printf 'DB 복원 요청부터 available까지 %s초\n' "$((db_available - restore_start))"
printf '복원 요청부터 앱 읽기·쓰기 확인까지 %s초\n' "$((app_available - restore_start))"
printf '삭제 재현부터 앱 읽기·쓰기 확인까지 %s초\n' "$((app_available - incident_epoch))"
```

실측 때는 복원 대상 시각(UTC), 삭제 시각, 복원 요청부터 API 검증까지의 시간, 복원 시점 이후 쓰기 중 누락된 노트 수를 기록한다. 이 실습에서 서비스 복구 시간은 삭제 재현부터 앱 읽기·쓰기 성공까지로 잰다. RTO는 허용 가능한 복구 시간 목표다. RPO는 허용 가능한 데이터 손실의 시간 범위다. 복구 지점 검증에는 선택한 시각과 삭제 시각 사이의 간격을 적고, C는 **삭제 후 생성한 테스트 데이터**임을 표시한다.

## 6. 리소스 정리

명령 오류로 중단되면 이 절부터 진행한다. 새 Bash 셸을 열었다면 [개인 계정과 리전](teardown.md#개인-계정과-리전-확인)을 다시 확인하고 `set -euo pipefail`로 오류 시 중단하도록 설정한다. 1단계에서 기록한 `restored_db`와 `policy_name`, 실습 이미지 `TAG`, `execution_role`을 복구한다. 작업 정의 등록까지 성공했다면 4단계에서 출력한 이름과 버전으로 `restored_task`를 설정한다.

1. 앱 루트를 적용했다면 임시 역할 정책, Terraform 앱 리소스, CLI로 등록한 ECS 작업 정의 순서로 정리한다. 앱 리소스가 일부만 생성되었어도 이 절차를 적용한다. 역할이나 정책이 아직 없으면 `NoSuchEntity`가 반환될 수 있다. [ECS 정리 절차](teardown.md#ecs)

   ```bash
   if ! policy_error=$(aws_sydney iam delete-role-policy \
     --role-name "$execution_role" --policy-name "$policy_name" 2>&1); then
     [[ "$policy_error" == *NoSuchEntity* ]] || { printf '%s\n' "$policy_error" >&2; false; }
   fi
   terraform -chdir=terraform/app destroy -var "image_tag=$TAG"
   if [[ -n "${restored_task:-}" ]]; then
     aws_sydney ecs deregister-task-definition --task-definition "$restored_task" >/dev/null
   fi
   ```

2. 복원 인스턴스가 있으면 ID와 `Project`·`Purpose` 태그를 확인하고, 최종 스냅샷과 자동 백업을 남기지 않고 삭제한다. 삭제가 이미 진행 중이면 완료를 기다린다. 복원 인스턴스를 정리한 뒤 원본 DB와 서브넷 그룹을 Terraform으로 삭제한다.

   ```bash
   : "${restored_db:?이번 실습의 복원 DB ID를 지정하세요}"
   target=$(aws_sydney rds describe-db-instances --filters "Name=db-instance-id,Values=$restored_db" \
     --query 'DBInstances[0]' --output json)
   if [[ "$target" != null ]]; then
     jq -e --arg id "$restored_db" '
       .DBInstanceIdentifier == $id
       and any(.TagList[]; .Key == "Project" and .Value == "aws-tf-springboot")
       and any(.TagList[]; .Key == "Purpose" and .Value == "pitr")
     ' <<<"$target" >/dev/null || { echo '복원 DB ID와 실습 태그를 다시 확인하세요.' >&2; exit 1; }
     if [[ $(jq -er '.DBInstanceStatus' <<<"$target") != deleting ]]; then
       aws_sydney rds delete-db-instance --db-instance-identifier "$restored_db" \
         --skip-final-snapshot --delete-automated-backups >/dev/null
     fi
     aws_sydney rds wait db-instance-deleted --db-instance-identifier "$restored_db"
   fi
   terraform -chdir=terraform/data destroy -var deletion_protection=false
   ```

3. 원본의 최종 스냅샷, 이번 실습의 ECR 이미지, 남은 자동 백업과 ECS 작업 정의를 확인한다. 복원 DB용 관리 비밀도 삭제됐는지 확인한다. 두 Terraform 루트의 state 목록과 AWS CLI의 프로젝트 범위 조회가 비어야 정리가 완료된다. [스냅샷과 이미지 정리](teardown.md#rds와-실습-산출물-삭제), [삭제 결과 확인](teardown.md#삭제-결과-확인)
