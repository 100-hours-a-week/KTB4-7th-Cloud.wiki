
**클라우드의 조사, 설계, 운영 목표, 부하 테스트 결과와 선택 근거를 한곳에서 추적하기 위한 페이지입니다.**

**숫자가 적혀 있어도 실측 결과인지, 설계 가정인지, 목표 제안인지, 실행 계획인지 구분이 필요합니다.**

## 문서 읽는 순서

1. [SLI·SLO 설계](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI----SLO-%EC%84%A4%EA%B3%84)에서 측정 대상과 현재 테스트 계획을 확인합니다.
2. [SLI·SLO 목표 선정 근거](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI---SLO-%EB%AA%A9%ED%91%9C-%EC%84%A0%EC%A0%95-%EA%B7%BC%EA%B1%B0)에서 목표 수치와 범위의 이유를 확인합니다.
3. 테스트 후에는 [부하 테스트 결과·병목 분석 보고서](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC-%C2%B7%EB%B3%91%EB%AA%A9-%EB%B6%84%EC%84%9D-%EB%B3%B4%EA%B3%A0%EC%84%9C)을 복사해 실행 결과를 남깁니다.
4. 대안을 비교하고 선택하거나 보류할 때는 [클라우드 조사·설계 결정 로그](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%A1%B0%EC%82%AC-%EB%B0%8F-%EC%84%A4%EA%B3%84-%EA%B2%B0%EC%A0%95-%EB%A1%9C%EA%B7%B8)에 근거와 변경 이력을 남깁니다.

## 현재 위키의 기존 문서

| 문서 | 쓰임 |
|---|---|
| [SLI·SLO 설계](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI----SLO-%EC%84%A4%EA%B3%84) | 기능별 측정 범위, 성공 판정, 목표와 실행 계획 |
| [SLI·SLO 목표 선정 근거](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI---SLO-%EB%AA%A9%ED%91%9C-%EC%84%A0%EC%A0%95-%EA%B7%BC%EA%B1%B0) | 초기 목표·시험 범위가 나온 이유와 한계 |

## k6 터미널 실행 방법


### 서버를 직접 실행해야 하는 경우

로컬 API가 꺼져 있고 8080 포트가 비어 있을 때만 별도 터미널에서 실행합니다. 포트가 이미 사용 중이면 중복 실행하지 않습니다.

~~~bash
cd "/Users/jake/Documents/ChatGPT/Final Project/repos/KTB4-7th-BE-ci-mail-env"
./gradlew -Dorg.gradle.java.installations.paths=/opt/homebrew/opt/openjdk@25/libexec/openjdk.jdk/Contents/Home -I '/tmp/codex-k6-bootrun.XXXXXX.gradle' bootRun --args='--spring.profiles.active=local --server.port=8080 --app.sales.storage-directory=/tmp/codex-memme-k6-storage'
~~~

> 참고: /tmp/codex-memme-local-k6-run.sh와 Gradle init script는 이번 로컬 실행을 위해 만든 임시 파일이며 Git 저장소에는 포함되어 있지 않습니다. 따라서 이 실행 방법은 해당 파일이 있는 개발 환경에서만 그대로 사용할 수 있습니다.

## 기록 원칙

- 테스트 전제와 목표는 SLI·SLO 설계 문서에 둡니다. 실행별 수치와 로그·대시보드 증거는 실행 보고서에 둡니다.
- 결과는 실행 ID별로 추가합니다. 이전 실행의 숫자를 새 결과로 덮어쓰지 않습니다.
- 병목은 CPU 사용률 하나로 단정하지 않고, 요청 구간·애플리케이션·DB 지표와 로그의 시간 관계로 설명합니다.
- 개선 전후를 비교할 때는 부하, 데이터, 스크립트, 측정 위치 등 조건을 맞추고, 달라진 조건이 있으면 비교 한계를 밝힙니다.
- 설계 선택은 결정 로그에 대안, 선택 이유, 출처, 남은 한계와 재검토 조건을 남깁니다.
- 로그·캡처를 첨부할 때 토큰, 세션 값, 점주 개인정보와 운영 비밀값을 제거합니다.

## Wiki 메뉴

상단 메뉴의 Wiki pages 목록과 [_Sidebar](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/_Sidebar)를 통해 문서를 찾을 수 있습니다. 클라우드 구현은 [KTB4-7th-Cloud 저장소](https://github.com/100-hours-a-week/KTB4-7th-Cloud)에서 확인합니다.
