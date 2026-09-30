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

이 절차는 로컬 시험입니다. k6 분석 조회 요청은 로컬 Nginx 127.0.0.1:8088을 거쳐 Backend 127.0.0.1:8080으로 전달됩니다. 운영 서버에는 요청하지 않습니다. 현재 부하 스크립트의 측정 대상은 GET /v1/sales/analyses의 Q1, Q2 조회입니다. 목표와 프로필별 판정 기준은 [SLI·SLO 설계](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI----SLO-%EC%84%A4%EA%B3%84)를 참고합니다.

### 터미널 1 / Backend 확인 및 실행

먼저 로컬 API가 이미 응답하는지 확인합니다.

~~~bash
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' \
  http://127.0.0.1:8080/v1/auth/csrf-token
~~~

HTTP 204이면 Backend가 실행 중이므로 다시 띄우지 말고 다음 단계로 갑니다. HTTP 000이면 Backend가 꺼져 있거나 연결할 수 없는 상태입니다. 이때만 아래 명령으로 Backend를 실행하고, 이 터미널을 열어 둡니다.

~~~bash
cd "/Users/jake/Documents/ChatGPT/Final Project/repos/KTB4-7th-BE-ci-mail-env"

./gradlew \
  -Dorg.gradle.java.installations.paths=/opt/homebrew/opt/openjdk@25/libexec/openjdk.jdk/Contents/Home \
  -I '/tmp/codex-k6-bootrun.XXXXXX.gradle' \
  bootRun \
  --args='--spring.profiles.active=local --server.port=8080 --app.sales.storage-directory=/tmp/codex-memme-k6-storage'
~~~

참고: Gradle init script와 아래 로컬 실행 스크립트는 이 개발 환경에서 만든 임시 파일입니다. 저장소에는 포함되지 않아 다른 컴퓨터에는 없을 수 있습니다.

### 터미널 2 / 테스트 Nginx 실행 및 확인

Cloud 저장소에서 로컬 테스트용 Nginx를 실행합니다. 포트 8088은 이 컴퓨터의 localhost에만 열립니다.

~~~bash
cd "/Users/jake/Documents/ChatGPT/Final Project/repos/KTB4-7th-Cloud"

docker compose -f tests/k6/nginx/compose.yaml up -d
docker compose -f tests/k6/nginx/compose.yaml ps

curl -sS -o /dev/null -w 'HTTP %{http_code}\n' \
  http://127.0.0.1:8088/v1/auth/csrf-token
~~~

마지막 확인이 HTTP 204이면 프록시 준비가 끝났습니다. HTTP 502면 Backend가 8080에서 실행 중인지 먼저 확인하고, 준비되기 전에는 k6를 실행하지 않습니다.

### 터미널 3 / Nginx 로그 보기

테스트 전에 로그 보기 터미널을 열어 둡니다. k6 요청은 load_test 값이 k6인 JSON 한 줄로 표시됩니다.

~~~bash
cd "/Users/jake/Documents/ChatGPT/Final Project/repos/KTB4-7th-Cloud"
docker compose -f tests/k6/nginx/compose.yaml logs -f --tail=0 k6-nginx
~~~

### 터미널 4 / 테스트 데이터 준비 및 k6 실행

임시 실행 스크립트는 로컬 테스트 계정과 합성 매출 데이터를 준비한 뒤 k6를 실행합니다. 준비용 인증/업로드/Q1·Q2 사전 확인 요청은 Backend 8080으로 직접 보냅니다. 실제 부하 측정 요청인 GET /v1/sales/analyses만 Nginx 8088을 통과합니다.

현재 이 개발 환경의 스크립트에는 Nginx 경유 설정이 이미 반영되어 있어 코드를 다시 수정할 필요가 없습니다. 마지막 단계가 아래처럼 되어 있는지 확인할 수 있습니다.

~~~bash
grep -n -A8 'k6 실행 (Nginx 경유)' /tmp/codex-memme-local-k6-run.sh
~~~

마지막 단계는 BASE_URL을 127.0.0.1:8088로 지정한 뒤 k6를 실행합니다. 스크립트 상단의 BASE_URL=127.0.0.1:8080은 테스트 계정/데이터 준비용이므로 그대로 둡니다.

~~~bash
echo '[5/5] k6 실행 (Nginx 경유)'
cd "$CLOUD_REPO"
export Q2_START_DATE Q2_END_DATE
export COOKIE_HEADER="$cookie_header"
PROFILE="${PROFILE:-smoke}"
SUMMARY="/tmp/k6-${PROFILE}-summary.json"
export BASE_URL='http://127.0.0.1:8088'
k6 run --summary-export="$SUMMARY" -e PROFILE="$PROFILE" tests/k6/sales-analysis.js
~~~

같은 터미널에서 Smoke부터 실행합니다. 실행 스크립트가 계정과 테스트 데이터를 만들고, 마지막에 k6 결과를 출력합니다.

~~~bash
cd "/Users/jake/Documents/ChatGPT/Final Project/repos/KTB4-7th-Cloud"
PROFILE=smoke bash /tmp/codex-memme-local-k6-run.sh
~~~

Smoke가 정상 완료되면 Load를 실행합니다. Extended는 Load 결과와 로컬 자원 상태를 확인한 뒤 필요할 때 실행합니다. 각 실행은 테스트 계정과 데이터를 새로 준비합니다.

~~~bash
PROFILE=load bash /tmp/codex-memme-local-k6-run.sh

# 선택 실행
PROFILE=extended bash /tmp/codex-memme-local-k6-run.sh
~~~

요약 파일은 /tmp/k6-smoke-summary.json, /tmp/k6-load-summary.json, /tmp/k6-extended-summary.json에 저장됩니다. 예를 들어 Smoke 결과의 주요 수치는 다음으로 확인합니다.

~~~bash
jq '.metrics | with_entries(select(.key | test("q1_|q2_|http_req_failed|dropped_iterations|http_req_duration")))' /tmp/k6-smoke-summary.json
~~~

k6 터미널에서는 클라이언트 기준 결과를 보고, 터미널 3에서는 Nginx request_time과 upstream_response_time을 확인합니다. 두 측정값은 구간이 다르므로 각각 기록합니다. 로그 보기 터미널에서 Ctrl+C를 누르면 로그 출력만 종료됩니다.

테스트가 끝난 뒤 테스트용 Nginx를 종료하려면 터미널 2에서 실행합니다.

~~~bash
docker compose -f tests/k6/nginx/compose.yaml down
~~~

## 기록 원칙

- 테스트 전제와 목표는 SLI·SLO 설계 문서에 둡니다. 실행별 수치와 로그·대시보드 증거는 실행 보고서에 둡니다.
- 결과는 실행 ID별로 추가합니다. 이전 실행의 숫자를 새 결과로 덮어쓰지 않습니다.
- 병목은 CPU 사용률 하나로 단정하지 않고, 요청 구간·애플리케이션·DB 지표와 로그의 시간 관계로 설명합니다.
- 개선 전후를 비교할 때는 부하, 데이터, 스크립트, 측정 위치 등 조건을 맞추고, 달라진 조건이 있으면 비교 한계를 밝힙니다.
- 설계 선택은 결정 로그에 대안, 선택 이유, 출처, 남은 한계와 재검토 조건을 남깁니다.
- 로그·캡처를 첨부할 때 토큰, 세션 값, 점주 개인정보와 운영 비밀값을 제거합니다.

## Wiki 메뉴

상단 메뉴의 Wiki pages 목록과 [_Sidebar](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/_Sidebar)를 통해 문서를 찾을 수 있습니다. 클라우드 구현은 [KTB4-7th-Cloud 저장소](https://github.com/100-hours-a-week/KTB4-7th-Cloud)에서 확인합니다.
