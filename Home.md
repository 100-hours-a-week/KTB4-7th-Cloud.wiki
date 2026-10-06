
맴매 프로젝트의 클라우드 설계와 부하테스트 내용을 정리한 위키입니다.

어떤 기준으로 성능을 측정했고, 테스트 환경을 어떻게 구성했는지, 실제 결과에서 어떤 문제를 발견했는지 기록합니다. 목표를 정한 이유와 개선 전후 비교도 함께 담습니다.

## 문서 읽는 순서

1. **[SLI/SLO 설계](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI----SLO-%EC%84%A4%EA%B3%84)** — 측정할 API, 성공 기준, 응답시간 목표를 확인합니다.
2. **[목표 선정 근거](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI---SLO-%EB%AA%A9%ED%91%9C-%EC%84%A0%EC%A0%95-%EA%B7%BC%EA%B1%B0)** — 목표 수치와 부하 조건을 정한 이유를 설명합니다.
3. **[Nginx 테스트 구성](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/k6-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-Nginx-%EA%B5%AC%EC%84%B1)** — 요청 경로, 설정 파일, 로그 수집 방식을 정리했습니다.
4. **[k6 실행 방법](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/k6-%ED%84%B0%EB%AF%B8%EB%84%90-%EC%8B%A4%ED%96%89-%EB%B0%A9%EB%B2%95)** — 테스트 준비부터 실행 명령어와 결과 확인까지 안내합니다.
5. **[부하테스트 결과](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI%E2%80%901-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EB%B3%B4%EA%B3%A0%EC%84%9C)** — 실제 측정값, Nginx 로그 분석, 발견한 문제와 다음 작업을 확인합니다.

## 작업 기록

- **[부하테스트 보고서 양식](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC-%C2%B7%EB%B3%91%EB%AA%A9-%EB%B6%84%EC%84%9D-%EB%B3%B4%EA%B3%A0%EC%84%9C)** — 실행 조건, 측정값, 개선 전후 결과를 남기는 양식입니다.
- **[조사 및 설계 결정 로그](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%A1%B0%EC%82%AC-%EB%B0%8F-%EC%84%A4%EA%B3%84-%EA%B2%B0%EC%A0%95-%EB%A1%9C%EA%B7%B8)** — 비교한 대안과 선택 이유를 기록합니다.

## 인프라 관리

- **[Terraform IaC 도입 및 기존 AWS 자원 관리](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/Terraform-IaC-%EB%8F%84%EC%9E%85-%EB%B0%8F-%EA%B8%B0%EC%A1%B4-AWS-%EC%9E%90%EC%9B%90-%EA%B4%80%EB%A6%AC)** — 기존 자원 46개 코드화, S3 원격 state 연결, 변경 없는 인수 검증과 이후 사용 방법을 기록했습니다.
