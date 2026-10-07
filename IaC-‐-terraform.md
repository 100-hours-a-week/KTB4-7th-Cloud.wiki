## 도입 배경과 목표

기존에는 AWS 콘솔에서 EC2, RDS, S3, 네트워크 등을 직접 설정하고 관리했습니다. v1 에서는 운영 중인 자원은 있었지만, 실제 구성을 코드로 확인하고 변경 사항을 남길 수 있는 IaC 작성을 하지 않았습니다.

Terraform은 팀이 같은 기준으로 구서을 확인하고 기존 운영 자원을 유지하면서 변경 내용을 확인하고 적용할 수 있기에 도입했습니다.

목표는 **기존 서비스를 새로 만들지 않고, 운영 중인 AWS 자원을 Terraform으로 관리하는 것**입니다. V2 확장과 데이터베이스 마이그레이션 전에 현재 환경을 코드로 정리해봤습니다.

- 현재 인프라 구성을 코드로 확인할 수 있도록 정리
- 팀이 같은 관리 정보를 사용하는 state 구성
- 기존 서버와 DB, 데이터를 유지하며 관리 방식 전환


## 관리 범위

| 구분 | 관리 대상 |
|---|---|
| 네트워크 | VPC, 서브넷, 인터넷 게이트웨이, 라우팅 테이블과 연결 | 
| 보안 | 백엔드, AI, DB 보안 그룹 | 
| 컴퓨팅 | 백엔드와 AI EC2, 백엔드 Elastic IP |
| DB | RDS MySQL, DB 서브넷 그룹 | 
| 스토리지 | 업로드 S3, 버전 관리, 암호화, 공개 차단, 소유권, 수명 주기 | 
| 이미지 저장소 | 백엔드와 AI ECR | 
| 권한 | IAM 역할, 정책, 인스턴스 프로파일, GitHub OIDC | 
| 환경 설정 | 백엔드와 AI Secrets Manager 메타데이터 |


Secret 값과 DB 데이터, S3 업로드 파일은 노출 방지를 위해 코드에 넣지 않았습니다. Cloudflare Workers와 서버 내부의 Docker, Nginx, CloudWatch Agent 설정은 별도로 기본 배포 코드에 작성되어 있어서 제외했습니다. 

## 코드 구성

~~~text
terraform/
├── bootstrap/              # state 저장소 설정
│   ├── main.tf               # state용 S3 생성, 암호화 및 접근 제한
│   └── backend.tf            # bootstrap state의 S3 저장 위치
└── environments/
    └── prod/               # 운영 AWS 자원 설정
        ├── network.tf        # VPC, 서브넷, 라우팅, 인터넷 연결
        ├── security.tf       # 보안 그룹과 허용 포트
        ├── compute.tf        # Backend/AI EC2, 루트 디스크, 고정 IP
        ├── database.tf       # RDS MySQL과 DB 서브넷 설정
        ├── storage.tf        # 업로드용 S3와 보안,보관 설정
        ├── registry.tf       # Backend/AI 이미지 저장소 ECR
        ├── iam.tf            # EC2와 GitHub Actions의 AWS 접근 권한
        ├── secrets.tf        # Secrets Manager 설정 (비밀값 제외)
        ├── imports.tf        # 기존 AWS 자원을 Terraform에 연결
        ├── backend.tf        # 운영 state의 S3 저장 위치
        ├── providers.tf      # AWS 계정과 리전 설정
        ├── versions.tf       # Terraform과 AWS Provider 버전 지정
        └── outputs.tf        # 서버 ID, DB 주소, S3 이름 출력
~~~
state는 Terraform 코드가 실제 AWS의 어떤 자원과 연결되는지, 그 자원의 ID·주소·설정값 등을 기록해 두고 이후 변경 사항을 판단할 때 사용하는 파일입니다. 

팀이 같은 state를 사용하도록 업로드 버킷과 별도의 S3 버킷에 저장했습니다.

| S3 state 경로 | 관리 대상 |
|---|---|
| memme/prod/terraform.tfstate | 기존 운영 자원 |
| memme/bootstrap/terraform.tfstate | 신규 state 버킷과 관련 설정 |

state 버킷에는 AES256 암호화, 버전 관리, 공개 차단, HTTPS 강제 정책을 적용했습니다.

## 적용 방법

AWS 인증을 마친 터미널에서 코드 최상위 폴더를 기준으로 실행합니다.

~~~sh
terraform -chdir=terraform/environments/prod init   # 필요한 도구 설치 및 S3 state 연결
terraform -chdir=terraform/environments/prod fmt -check   # 코드 형식 확인
terraform -chdir=terraform/environments/prod validate   # 코드 문법과 설정 오류 확인
terraform -chdir=terraform/environments/prod state list   # Terraform이 관리 중인 자원 목록 확인
terraform -chdir=terraform/environments/prod plan -out=change.tfplan   # AWS 변경 사항을 미리 확인하고 저장
~~~

plan에서 생성, 수정, 삭제 대상을 확인한 뒤 저장한 계획을 적용합니다.

~~~sh
terraform -chdir=terraform/environments/prod apply change.tfplan  # 저장한 변경 계획을 실제 AWS 자원에 적용
~~~

이미 연결한 자원은 다시 import하지 않습니다. 앱 배포는 기존 CI/CD를 사용합니다.


## 이후

현재 완료한 작업은 v1 기준 인프라의 Terraform 연결입니다. v2 기준 DB 마이그레이션과 확장 구성은 아직 진행하지 않았습니다.


