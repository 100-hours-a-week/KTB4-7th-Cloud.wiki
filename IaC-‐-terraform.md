## 1. 도입 배경과 목표

v1 인프라는 AWS 콘솔에서 직접 설정해 운영해서, 현재 구성을 코드로 확인하거나 변경 전후를 검토할 기준이 없었습니다. v2 확장 전에 기존 환경부터 Terraform으로 관리하도록 정리했습니다.

목표는 **기존 자원의 생성, 수정, 삭제 없이 현재 운영 환경을 그대로 Terraform 관리로 전환하는 것**이었습니다. 구조 개선은 연결이 끝난 뒤 별도 작업으로 나눴습니다.

## 2. 관리 범위와 코드 구성

기존 운영 자원 46개(서버 수가 아니라 Terraform resource 수)를 연결했습니다.

| 구분 | 관리 대상 | 개수 | 코드 |
|---|---|---:|---|
| 네트워크 | VPC, 서브넷, 인터넷 게이트웨이, 라우팅 테이블과 연결 | 8 | `network.tf` |
| 보안 | 백엔드, AI, DB 보안 그룹 | 3 | `security.tf` |
| 컴퓨팅 | 백엔드와 AI EC2, 백엔드 Elastic IP | 3 | `compute.tf` |
| DB | RDS MySQL, DB 서브넷 그룹 | 2 | `database.tf` |
| 스토리지 | 업로드 S3와 버전 관리, 암호화, 공개 차단, 소유권, 수명 주기 | 6 | `storage.tf` |
| 이미지 저장소 | 백엔드와 AI ECR | 2 | `registry.tf` |
| 권한 | IAM 역할, 정책, 정책 연결, 인스턴스 프로파일, GitHub OIDC | 20 | `iam.tf` |
| 환경 설정 | 백엔드와 AI Secrets Manager 메타데이터 | 2 | `secrets.tf` |
| 합계 | 기존 운영 자원 | **46** | |

Secret은 값 없이 메타데이터만 관리하고, DB 레코드와 S3 업로드 파일은 관리 대상에서 뺐습니다.

```text
terraform/
├── bootstrap/             # 전용 state 버킷과 관련 설정 5개
│   ├── main.tf
│   └── backend.tf
└── environments/prod/     # 기존 운영 자원 46개
    ├── network.tf ...     # 위 표의 영역별 자원 설정
    ├── imports.tf         # 기존 자원 ID와 Terraform 주소의 연결
    ├── backend.tf         # S3 state 저장 위치와 잠금
    ├── providers.tf       # AWS 계정과 리전 제한
    ├── versions.tf        # Terraform과 AWS Provider 버전
    └── outputs.tf         # EC2 ID, DB 주소, S3 이름
```

## 3. 기존 자원을 연결한 과정

| 단계 | 내용 |
|---|---|
| ① 현재 설정을 코드로 | AWS 조회 API로 자원과 import ID를 수집하고 Provider로 HCL을 생성해 영역별 파일로 분리. 기존 값과 코드를 먼저 맞춰 초기 plan에 변경이 섞이지 않게 함 |
| ② 원격 state 저장소 | 전용 S3 버킷을 bootstrap 구성으로 만들고 로컬 state를 S3로 옮긴 뒤, 운영 구성도 같은 버킷의 별도 key에 연결 |
| ③ import 계획 검사 후 적용 | `imports.tf`의 import 블록으로 plan을 만들고, 아래 조건을 확인한 뒤 저장한 계획을 CloudShell에서 apply |
| ④ 적용 후 재확인 | state 목록과 자원 목록 대조, 두 구성 다시 plan |

import가 포함된 apply도 코드와 실제 설정이 다르면 자원을 바꿀 수 있어, 적용 전에 다음을 검사했습니다.

| 검사 항목 | 초기 연결 계획의 통과 조건 |
|---|---|
| 연결 대상 | 사전에 정리한 46개 자원 주소와 일치 |
| import 수 | 46개 |
| 기존 자원 생성, 수정, 삭제 | 모두 0개 |
| 계획 JSON 검사 | import 정보 외에 관리 자원의 변경 작업이 없어야 함 |

## 4. state 저장

팀원마다 로컬 state를 쓰지 않도록, 업로드 버킷과 분리한 **state 전용 S3 버킷**을 backend로 썼습니다. state와 plan 파일은 Git에 넣지 않았습니다.

| 같은 전용 버킷 안의 state key | 관리 대상 |
|---|---|
| `memme/prod/terraform.tfstate` | 기존 운영 자원 46개 |
| `memme/bootstrap/terraform.tfstate` | state 버킷과 관련 설정 5개 |

| 설정 | 적용 이유 |
|---|---|
| AES256 암호화 | 저장된 state 파일을 암호화 |
| S3 버전 관리 | state를 잘못 덮어쓰거나 손상했을 때 이전 파일을 복구할 수 있도록 보관 |
| 공개 접근 차단 | state가 공개되지 않도록 제한 |
| HTTPS 강제 정책 | 암호화되지 않은 전송을 거부 |
| `use_lockfile = true` | 같은 state를 사용하는 실행들이 동시에 state를 수정하지 않도록 잠금 |

## 5. 코드 작성 중 처리한 사항

| 항목 | 처리 |
|---|---|
| 보안 그룹 상호 참조 | 직접 참조로 바꾸면 순환 의존이 생겨 기존 상대 SG ID를 유지. 새 환경 생성용으로 쓰려면 규칙을 독립 resource로 분리해야 함 |
| Secrets Manager | 조회 API가 반환하지 않는 `recovery_window_in_days`, `force_overwrite_replica_secret` 두 항목만 `ignore_changes`, 나머지는 변경 감지 유지 |
| 삭제 방지 | 모든 자원 `prevent_destroy = true`, RDS `deletion_protection = true`, S3 `force_destroy = false` 유지 |
| 잘못된 계정 적용 방지 | Provider와 backend에 대상 계정 제한, 서울 리전 지정, AWS Provider `6.67.0` 고정 |

## 6. 적용 결과 (2026-10-06)

```text
Apply complete! Resources: 46 imported, 0 added, 0 changed, 0 destroyed.
```

| 검증 항목 | 결과 |
|---|---|
| 기존 운영 자원 | 46개 import, 기존 자원 생성 0개, 수정 0개, 삭제 0개 |
| 신규 state 저장소 | 전용 S3 버킷과 관련 설정 5개 생성 |
| 운영 state 목록 | 사전에 정리한 자원 주소 46개와 일치 |
| bootstrap state 목록 | 저장소 설정 5개 확인 |
| 연결 후 `plan -detailed-exitcode` | 두 구성 모두 exit 0, `No changes` |
| 원격 state | 두 key에서 AES256 암호화와 S3 Version ID 확인 |
| 버킷 보호 설정 | 버전 관리 Enabled, 공개 차단 4개 모두 true, HTTPS 정책 확인 |
| 실행 잠금 | S3 lockfile 사용 설정, 검증 종료 후 남은 잠금 객체 없음 |
| 코드 검증 | `fmt -check`, `validate` 통과 |
| 실행한 코드 일치 여부 | 로컬과 CloudShell의 운영 `.tf` 13개가 공백 제외 SHA-256 기준으로 일치 |

## 7. 이후 변경: ECS 접근 규칙 반영

ECS 전환 때 콘솔에서 추가한 DB, AI 보안 그룹 수신 규칙 두 개를 `security.tf`에도 반영해, 이후 apply에서 제거 대상으로 잡히지 않게 했습니다.

| 기존 관리 자원 | 추가한 수신 규칙 | 용도 |
|---|---|---|
| `aws_security_group.memme_db_sg` | ECS Backend SG → TCP 3306 | ECS Backend의 MySQL 연결 |
| `aws_security_group.memme_ai_sg` | ECS Backend SG → TCP 8000 | ECS Backend의 AI API 호출 |
