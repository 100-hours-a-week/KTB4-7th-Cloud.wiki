## 도입 배경과 목표

기존에는 AWS 콘솔에서 EC2, RDS, S3, 네트워크 등을 직접 설정하고 관리했습니다. v1 에서는 운영 중인 자원은 있었지만, 실제 구성을 코드로 확인하고 변경 이력을 남길 수 있는 IaC 작성을 하지 않았습니다.

Terraform을 이용하면 기존 운영 자원을 유지하면서 변경 내용을 확인하고 적용할 수 있기 때문에 도입했습니다.

목표는 **기존 서비스를 새로 만들지 않고, 운영 중인 AWS 자원을 Terraform으로 관리하는 것**입니다. V2 확장과 데이터베이스 마이그레이션 전에 현재 환경을 코드로 정리해봤습니다.

- 현재 인프라 구성을 코드로 확인할 수 있도록 정리
- 팀이 같은 관리 정보를 사용하는 원격 state 구성
- 기존 서버와 DB, 데이터를 유지하며 관리 방식 전환


## 관리 범위

기존 자원 46개를 연결했습니다. 개수에는 서버뿐 아니라 IAM 정책과 S3 설정 등 개별 Terraform 리소스가 포함됩니다.

| 구분 | 관리 대상 | 개수 |
|---|---|---:|
| 네트워크 | VPC, 서브넷, 인터넷 게이트웨이, 라우팅 테이블과 연결 | 8 |
| 보안 | 백엔드, AI, DB 보안 그룹 | 3 |
| 컴퓨팅 | 백엔드와 AI EC2, 백엔드 Elastic IP | 3 |
| DB | RDS MySQL, DB 서브넷 그룹 | 2 |
| 스토리지 | 업로드 S3, 버전 관리, 암호화, 공개 차단, 소유권, 수명 주기 | 6 |
| 이미지 저장소 | 백엔드와 AI ECR | 2 |
| 권한 | IAM 역할, 정책, 인스턴스 프로파일, GitHub OIDC | 20 |
| 환경 설정 | 백엔드와 AI Secrets Manager 메타데이터 | 2 |
| **합계** | | **46** |

EC2 루트 EBS는 EC2 설정에 포함했습니다. Secret 값과 DB 데이터, S3 업로드 파일은 코드에 넣지 않았습니다. Cloudflare Workers와 서버 내부의 Docker, Nginx, CloudWatch Agent 설정은 별도로 관리합니다. 공용 SSM 로그 그룹과 일부 AWS 기본 자원도 이번 범위에서 제외했습니다.

## 코드 구성

~~~text
terraform/
├── bootstrap/          # state 저장소 설정
│   ├── main.tf
│   └── backend.tf
└── environments/
    └── prod/           # 기존 운영 자원 설정
        ├── network.tf
        ├── security.tf
        ├── compute.tf
        ├── database.tf
        ├── storage.tf
        ├── registry.tf
        ├── iam.tf
        ├── secrets.tf
        ├── imports.tf
        ├── backend.tf
        ├── providers.tf
        ├── versions.tf
        └── outputs.tf
~~~

영역별로 파일을 나눴으며, 같은 폴더의 .tf 파일은 함께 실행됩니다. 두 실행 폴더의 .terraform.lock.hcl로 provider 버전을 고정합니다.

state는 코드와 실제 AWS 자원을 연결하는 관리 정보입니다. 팀이 같은 state를 사용하도록 업로드 버킷과 별도의 S3 버킷에 저장했습니다.

| S3 state 경로 | 관리 대상 |
|---|---|
| memme/prod/terraform.tfstate | 기존 운영 자원 46개 |
| memme/bootstrap/terraform.tfstate | 신규 state 버킷과 관련 설정 5개 |

state 버킷에는 AES256 암호화, 버전 관리, 공개 차단, HTTPS 강제 정책을 적용했습니다. 동시 실행은 S3 lockfile로 제어합니다.

## 적용 과정과 결과

1. AWS에서 현재 설정과 자원 ID를 조회했습니다.
2. Terraform 코드를 작성하고 fmt와 validate로 검사했습니다.
3. 전용 S3 저장소를 만든 뒤 원격 state를 연결했습니다.
4. plan에서 기존 자원 46개만 import되고, 생성, 수정, 삭제가 없는지 확인했습니다.
5. 저장한 계획을 적용하고 다시 plan을 실행했습니다.

2026년 10월 6일 14:48 KST, AWS CloudShell에서 아래 결과를 확인했습니다.

| 확인 항목 | 결과 |
|---|---|
| 기존 자원 연결 | 46개 import 완료 |
| 기존 자원 생성, 수정, 삭제 | 모두 0개 |
| 운영 환경과 state 저장소의 plan | 모두 No changes, 종료 코드 0 |
| state 목록 | 운영 46개, 저장소 설정 5개 |
| 원격 저장소 | 암호화, 버전 관리, 공개 차단, HTTPS 강제 확인 |
| 코드 검사 | fmt와 validate 통과, 로컬과 CloudShell의 운영 .tf 13개 일치 |

~~~text
Apply complete! Resources: 46 imported, 0 added, 0 changed, 0 destroyed.
~~~

기존 서버 설정과 DB 데이터, S3 업로드 파일은 변경하지 않았습니다. 새로 생성한 자원은 state 저장소와 관련 설정 5개입니다.

## 운영 방법

AWS 인증을 마친 터미널에서 코드 최상위 폴더를 기준으로 실행합니다.

~~~sh
terraform -chdir=terraform/environments/prod init
terraform -chdir=terraform/environments/prod fmt -check
terraform -chdir=terraform/environments/prod validate
terraform -chdir=terraform/environments/prod state list
terraform -chdir=terraform/environments/prod plan -out=change.tfplan
~~~

plan에서 생성, 수정, 삭제 대상을 확인한 뒤 저장한 계획을 적용합니다.

~~~sh
terraform -chdir=terraform/environments/prod apply change.tfplan
~~~

이미 연결한 자원은 다시 import하지 않습니다. 앱 배포는 기존 CI/CD를 사용합니다.

- Git에 포함: .tf 코드, .terraform.lock.hcl, 문서
- Git에서 제외: state, plan 파일, .terraform/ 폴더, 비밀번호와 토큰

자원에는 prevent_destroy=true를 설정했고, RDS 삭제 보호와 S3의 force_destroy=false를 유지했습니다. 다만 코드에서 resource 자체를 지우면 prevent_destroy도 사라지므로 삭제 계획을 반드시 확인합니다.

## 다음 작업

- 새 환경에서도 사용할 수 있도록 기존 자원 ID 참조를 정리하고, 보안 그룹 규칙을 별도 리소스로 분리
- ECS 또는 EC2 Auto Scaling 확장 구성 추가
- RDS에서 EC2 MySQL로 데이터 이전 및 변경분 동기화, 전환 과정 검증

현재 완료한 작업은 기존 인프라의 Terraform 연결입니다. DB 마이그레이션과 확장 구성은 아직 진행하지 않았습니다.

## 참고

- [Terraform import](https://developer.hashicorp.com/terraform/language/import)
- [S3 backend와 state 잠금](https://developer.hashicorp.com/terraform/language/backend/s3)
