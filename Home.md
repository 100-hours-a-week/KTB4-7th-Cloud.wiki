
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

이 절차는 로컬 서버에 k6를 실행하는 방법입니다. 대상 URL은 http://127.0.0.1:8080 이며, 배포/운영 서버에는 요청하지 않습니다.

### 1. 로컬 API 응답 확인

터미널 1에서 API 응답을 확인합니다.

~~~bash
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:8080/v1/auth/csrf-token
~~~

HTTP 204가 나오면 서버가 준비된 상태입니다. 이미 서버가 실행 중이면 다시 띄우지 않습니다.

### 2. 세 프로필 실행을 위한 스크립트 설정

터미널 2에서 로컬 실행 스크립트의 마지막 k6 실행 부분을 한 번 수정합니다. 현재 스크립트는 smoke로 고정되어 있으므로, 아래 코드로 바꾸면 실행할 프로필과 요약 JSON 파일명을 선택할 수 있습니다.

기존 두 줄:

~~~bash
printf '\n$ k6 run -e PROFILE=smoke tests/k6/sales-analysis.js\n\n'
k6 run -e PROFILE=smoke tests/k6/sales-analysis.js
~~~

아래 코드로 교체:

~~~bash
PROFILE="${PROFILE:-smoke}"
SUMMARY="/tmp/k6-${PROFILE}-summary.json"

printf '\n$ k6 run --summary-export=%s -e PROFILE=%s tests/k6/sales-analysis.js\n\n' "$SUMMARY" "$PROFILE"
k6 run --summary-export="$SUMMARY" -e "PROFILE=$PROFILE" tests/k6/sales-analysis.js
~~~

### 3. 프로필별 테스트 실행

세 테스트는 한 번에 하나씩 실행합니다. **실행할 때 달라지는 값은 PROFILE뿐**입니다.

| 프로필 | 부하/시간 | 용도 |
|---|---:|---|
| smoke | 1 RPS / 2분 | 스크립트와 API 응답 사전 확인 |
| load | 5 RPS / 10분 | 초기 목표 부하에서 SLO 기준 확인 |
| extended | 10 RPS / 30분 | 더 긴 시간/높은 부하에서 안정성 확인 |

**Smoke**

~~~bash
PROFILE=smoke bash /tmp/codex-memme-local-k6-run.sh
~~~

**Load**

~~~bash
PROFILE=load bash /tmp/codex-memme-local-k6-run.sh
~~~

**Extended**

~~~bash
PROFILE=extended bash /tmp/codex-memme-local-k6-run.sh
~~~

각 실행 스크립트는 로컬 테스트 계정 생성, 합성 매출 데이터 업로드, 조회 응답 확인을 먼저 하고 k6를 실행합니다. 이 준비 단계에서는 로컬 인증/업로드 API를 호출하지만, **k6 부하 측정 대상은 GET /v1/sales/analyses 하나**입니다. 조회 조건 Q1과 Q2를 번갈아 보내며, Smoke는 총 1 RPS로 2분간 실행되어 각각 약 60회씩 측정합니다.

Smoke는 Q1/Q2 정상 완료율 100%와 dropped_iterations=0을 확인합니다. Load와 Extended는 Q1/Q2 각각 정상 완료율 99.9% 이상/500ms 이내 완료율 95% 이상/1초 이내 완료율 99% 이상과 dropped_iterations=0을 확인합니다. Smoke가 끝나면 Load를 실행하고, 결과와 서버 자원 상태를 확인한 뒤 Extended 실행 여부를 판단합니다. 중간에 Ctrl+C를 누르면 테스트가 중단되며 결과는 부분 측정값입니다.

### 4. JSON 결과 확인

실행별 요약 파일은 다음 경로에 저장됩니다.

- /tmp/k6-smoke-summary.json
- /tmp/k6-load-summary.json
- /tmp/k6-extended-summary.json

예를 들어 Load 결과의 주요 지표를 보려면 다음 명령을 실행합니다. 파일 경로의 프로필 이름을 바꾸면 다른 실행 결과도 확인할 수 있습니다.

~~~bash
jq '.metrics | with_entries(select(.key | test("q1_|q2_|http_req_failed|dropped_iterations|http_req_duration")))' /tmp/k6-load-summary.json
~~~

q1_*/q2_*는 조회 조건별 요청 수/정상 완료율/응답시간, http_req_failed는 요청 실패율, dropped_iterations는 목표 부하를 발생시키지 못한 횟수입니다.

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
