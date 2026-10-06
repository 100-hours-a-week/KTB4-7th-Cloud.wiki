> 작성일: 2026-10-06 · 대상: Memme 운영 AWS 환경 · 상태: 기존 자원 코드화 및 원격 state 연결 완료

## 1. 도입 배경과 목표

기존에는 AWS 콘솔에서 EC2, RDS, S3, 네트워크 등을 직접 설정하고 관리했습니다. 운영 중인 자원은 있었지만, 실제 구성을 코드로 확인하고 변경 이력을 남길 수 있는 IaC 관리가 부족했습니다.

이번 작업의 목표는 **기존 서비스를 새로 만들지 않고, 운영 중인 AWS 자원을 Terraform으로 관리하는 것**입니다. V2 확장과 데이터베이스 마이그레이션에 앞서 현재 환경을 코드로 정리했습니다.

- 현재 인프라 구성을 코드로 확인할 수 있도록 정리
- 변경 전 plan으로 영향 범위를 검토
- 팀이 같은 관리 정보를 사용하는 원격 state 구성
- 기존 서버와 DB·업로드 데이터를 유지하며 관리 방식 전환

## 2. 관리 방식

Terraform의 **import**를 사용했습니다. import는 이미 존재하는 AWS 자원을 Terraform의 관리 목록에 등록하는 작업입니다. 기존 자원을 삭제하거나 다시 생성하는 작업이 아닙니다.

**Terraform 코드**는 원하는 설정을 표현하고, **state**는 코드의 자원과 실제 AWS 자원을 연결하는 관리 정보입니다. 코드와 실제 환경의 차이는 **plan**으로 확인하고, 검토한 변경은 **apply**로 반영합니다.

관리 정보는 팀이 같은 state를 사용할 수 있도록 S3 backend에 저장했습니다. 동시 실행 충돌을 막기 위해 S3 lockfile을 사용합니다.

## 3. 코드화 범위

기존 운영 자원 **46개**를 등록했습니다. 아래 개수는 서버 대수만이 아니라 정책·버킷 설정 등 Terraform에서 개별 관리하는 resource 수입니다.

| 영역 | 주요 구성 | resource 수 |
|---|---|---:|
| 네트워크 | VPC, 서브넷, 인터넷 게이트웨이, 라우팅 테이블과 연결 | 8 |
| 보안 | Backend·AI·DB 보안 그룹 | 3 |
| 컴퓨팅 | Backend·AI EC2, Backend Elastic IP | 3 |
| 데이터베이스 | RDS MySQL, DB 서브넷 그룹 | 2 |
| 스토리지 | 업로드 S3와 버전 관리·암호화·공개 차단·소유권·수명 주기 | 6 |
| 이미지 저장소 | Backend·AI ECR | 2 |
| 권한 | EC2·GitHub Actions IAM 역할, 정책, 프로파일, OIDC | 20 |
| 환경 설정 | Backend·AI Secrets Manager 메타데이터 | 2 |
| **합계** | | **46** |

EC2 루트 EBS 설정은 EC2 resource 내부에서 관리합니다. Secret의 값, DB 레코드, S3 업로드 파일은 Terraform 코드에 포함하지 않았습니다.

Cloudflare Workers, 서버 내부 Docker·Nginx·CloudWatch Agent 설정, 공용 SSM 로그 그룹과 일부 AWS 기본 자원은 이번 인수 범위에서 제외했습니다. AWS 관리형 KMS 키와 기본 RDS parameter/option group은 기존 설정을 참조합니다.

## 4. 코드와 state 구성

~~~text
terraform/
├── bootstrap/              # state 저장소 구성
│   ├── main.tf
│   ├── backend.tf
│   └── .terraform.lock.hcl
└── environments/
    └── prod/               # 기존 운영 자원 46개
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
        ├── outputs.tf
        └── .terraform.lock.hcl
~~~

같은 실행 폴더의 .tf 파일들은 함께 읽힙니다. 파일 분리는 관리 영역을 구분하기 위한 구성입니다.

| state key | 관리 대상 |
|---|---|
| memme/prod/terraform.tfstate | 기존 운영 자원 46개 |
| memme/bootstrap/terraform.tfstate | 신규 state S3 버킷 및 저장소 설정 5개 |

두 state는 전용 S3 버킷에 보관합니다. 기존 업로드 S3와는 별도 저장소입니다.

- AES256 기본 암호화
- 버전 관리 활성화
- 공개 접근 차단 4개 옵션 모두 활성화
- HTTPS가 아닌 요청을 거부하는 정책
- S3 lockfile을 통한 state 잠금

## 5. 기존 환경 연결 과정

1. AWS 조회 API로 현재 자원, 설정, import 대상 ID를 수집했습니다.
2. Terraform 코드를 네트워크·컴퓨팅·DB·스토리지·권한 등으로 분리했습니다.
3. fmt와 validate로 형식과 구문을 검사했습니다.
4. 연결 전 plan에서 **46개 import, 기존 자원 생성·수정·삭제 0개**인지 확인했습니다.
5. 전용 state S3 버킷과 설정 5개를 만들고 bootstrap state를 이관했습니다.
6. 운영 폴더의 S3 backend를 연결하고, 최신 plan을 다시 검사한 뒤 저장된 계획을 적용했습니다.
7. 연결 후 plan, state 목록, S3 저장 상태와 보호 설정을 검증했습니다.

모든 관리 자원에 prevent_destroy=true를 넣고, RDS의 기존 삭제 보호와 S3의 force_destroy=false를 유지했습니다. 다만 resource 구문을 코드에서 제거하면 prevent_destroy도 함께 사라지므로, 삭제 계획 검토는 계속 필요합니다.

## 6. 검증 결과

**2026-10-06 14:48 KST, AWS CloudShell 인증 환경에서 확인했습니다.**

| 검증 항목 | 결과 |
|---|---|
| 기존 운영 자원 등록 | 46개 import 완료 |
| import 적용에 따른 기존 자원 생성·수정·삭제 | 모두 0개 |
| 연결 후 운영 plan | No changes, exit code 0 |
| 연결 후 bootstrap plan | No changes, exit code 0 |
| 운영 state 목록 | 수집한 대상 46개와 정확히 일치 |
| bootstrap state 목록 | 신규 저장소 설정 5개 |
| 원격 state 저장 | 두 key의 AES256 암호화와 Version ID 확인 |
| 저장소 보호 | 버전 관리·공개 차단·HTTPS 강제 확인 |
| 잠금 해제 | 검증 종료 후 남은 lockfile 없음 |
| 코드 일치 | 로컬과 CloudShell의 운영 .tf 13개 지문 일치 |
| 형식·구문 검사 | 운영·bootstrap 모두 통과 |

실제 적용 로그:

~~~text
Apply complete! Resources: 46 imported, 0 added, 0 changed, 0 destroyed.
~~~

DB 데이터, 기존 S3 업로드 파일, Secret 값은 조회하거나 변경하지 않았습니다. 이 결과는 검증 시점의 구성 일치를 뜻하며, 이후 변경 작업에서도 plan을 다시 확인해야 합니다.

## 7. 이후 사용 방법

AWS에 인증된 터미널에서 코드 최상위 폴더를 기준으로 실행합니다. Terraform 설치와 AWS 인증은 별개이며, 팀원이 실행하려면 자원과 원격 state에 대한 적절한 권한이 필요합니다.

~~~sh
terraform -chdir=terraform/environments/prod init
terraform -chdir=terraform/environments/prod fmt -check
terraform -chdir=terraform/environments/prod validate
terraform -chdir=terraform/environments/prod state list
terraform -chdir=terraform/environments/prod plan
~~~

인프라 변경 순서는 **코드 수정 → plan 검토 → 검토한 계획 apply → 결과 확인**입니다.

~~~sh
terraform -chdir=terraform/environments/prod plan -out=change.tfplan
# 생성·수정·삭제 대상을 검토한 뒤 실행
terraform -chdir=terraform/environments/prod apply change.tfplan
~~~

이미 연결된 자원은 다시 import할 필요가 없습니다. 앱 코드는 기존 CI/CD로 배포하고, Terraform은 AWS 인프라 설정을 관리합니다.

Git에는 .tf 코드, .terraform.lock.hcl, 설명 문서를 남깁니다. 실제 state, plan 파일, .terraform/ 폴더, 비밀번호·토큰과 Secret 값은 올리지 않습니다. 코드 파일은 현재 작업 산출물에 있으며, Cloud 저장소 코드 영역의 커밋·푸시는 별도 작업입니다.

## 8. 한계와 다음 단계

- 현재 코드의 목적은 **기존 운영 환경 인수**입니다. 새 환경을 그대로 복제하는 용도로 사용하려면 일부 기존 ID 참조를 정리해야 합니다.
- 보안 그룹 사이의 양방향 참조는 기존 상대 SG ID를 사용합니다. 새 환경 생성용으로 확장할 때는 규칙을 별도 resource로 분리하는 작업이 필요합니다.
- ECS 또는 EC2 Auto Scaling 확장 구성은 후속 작업입니다.
- RDS → EC2 MySQL 데이터 이전, 변경분 동기화, 읽기·쓰기 중단 없는 전환은 아직 수행하지 않았습니다. IaC 연결 완료와 데이터 마이그레이션 완료는 별개입니다.

**성과:** 기존 AWS 운영 자원 46개를 변경 없이 Terraform 관리에 연결하고, 원격 state와 검증 절차를 마련했습니다. 이후 인프라 변경을 코드와 plan으로 검토할 수 있는 기반을 구축했습니다.

## 참고 자료

- [Terraform 기존 자원 import](https://developer.hashicorp.com/terraform/language/import)
- [기존 자원의 Terraform 코드 생성](https://developer.hashicorp.com/terraform/language/import/generating-configuration)
- [S3 backend와 state 잠금](https://developer.hashicorp.com/terraform/language/backend/s3)
