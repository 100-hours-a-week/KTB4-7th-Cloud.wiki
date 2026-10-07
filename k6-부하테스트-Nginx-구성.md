## 구성

SLI-1 매출 분석 조회 요청을 Nginx로 보내고, k6 결과와 Nginx 로그, Backend CPU, 메모리, GC를 함께 저장했다. 타임아웃이 발생한 뒤에는 Backend 직접 호출과 비교하고 연결 구간을 추가로 측정했다.

~~~text
k6 → Nginx(127.0.0.1:8088)
   → 로컬 Backend(host.docker.internal:8080)
~~~

Nginx는 Docker로 실행하고 8088 포트는 로컬에만 공개했다. 수집기는 실행 중인 Backend JVM에 연결한다.

| 파일 | 역할 |
|---|---|
| tests/k6/nginx/compose.yaml | Nginx 컨테이너와 8088 포트 설정 |
| tests/k6/nginx/nginx.conf | Backend 프록시와 JSON 접근 로그 설정 |
| tests/k6/sales-analysis.js | Q1, Q2 조회와 응답 검증 |
| local-k6-monitor/LocalMonitor.java | Backend JVM 자원과 스레드 상태 수집 |
| local-k6-monitor/run.sh | 수집기와 k6 실행, 결과 저장 |

## 초기 테스트 실행

Backend가 8080에서 실행 중이어야 한다. 수집기는 현재 Mac의 개인 작업 폴더에 있으며 Java 25 환경에서 사용했다. Backend 실행과 인증 준비는 [k6 터미널 실행 방법](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/k6-%ED%84%B0%EB%AF%B8%EB%84%90-%EC%8B%A4%ED%96%89-%EB%B0%A9%EB%B2%95)을 참고한다.

### 1. Nginx 실행

~~~bash
cd "/Users/jake/Documents/ChatGPT/Final Project/repos/KTB4-7th-Cloud"
docker compose -f tests/k6/nginx/compose.yaml up -d
~~~

### 2. Smoke와 Load

Smoke는 1 RPS로 2분, Load는 5 RPS로 10분이다. 각 실행이 끝나면 결과를 확인한다.

~~~bash
PROFILE=smoke bash "/Users/jake/Documents/ChatGPT/Final Project/local-k6-monitor/run.sh"
~~~

~~~bash
PROFILE=load bash "/Users/jake/Documents/ChatGPT/Final Project/local-k6-monitor/run.sh"
~~~

준비 스크립트는 계정 생성, 로그인, 매출 업로드를 Backend 8080으로 요청한다. 실제 k6 조회 부하만 Nginx 8088을 통과한다. Q1은 이번 달 조회, Q2는 지정 기간 조회이며 HTTP 200, COMPLETED, 요청 기간 일치로 정상 완료를 판정한다.

기본 진행 조건은 Smoke 통과 후 Load 실행이다. 보고서의 초기 Smoke는 Q2 1건이 실패했고, 이후 Load는 원인 분석용 측정으로 기록했다.

### 3. 결과 폴더

실행 시 출력된 경로를 사용한다. XXXXXX는 실제 출력값으로 바꾼다.

~~~bash
open /tmp/k6-local-monitor-XXXXXX
~~~

k6 run만 실행하면 수집기는 시작되지 않는다. 실행이 끝나면 수집은 종료되고 Backend와 Nginx는 계속 실행된다. 중단한 결과는 부분 측정값이며, 보관할 파일은 /tmp 밖으로 복사한다.

## 저장 자료

| 파일 | 확인할 내용 |
|---|---|
| k6-summary.json | Q1, Q2 완료율, 500ms와 1초 이내 완료율, p95, p99 |
| k6-timeseries.json | 요청 시각, 응답시간, HTTP 상태, 오류 코드, Q1/Q2 태그 |
| metrics.csv | Backend CPU, Heap, 비힙, GC |
| process-memory.csv | Backend 프로세스 RSS(KiB) |
| nginx.log | 요청 시각, 응답 상태, 프록시 처리시간 |
| threads.txt | JVM 스레드 상태와 호출 스택 |
| monitor-summary.json | Backend 자원 최댓값과 누적 지표 증가량 |

초기 Smoke 자료는 k6-local-monitor-xUqIpX, Load 자료는 k6-local-monitor-W9m8Rd에 저장했다. 수집에는 준비 단계도 포함되므로 보고서에서는 실제 k6 요청 구간만 집계했다.

## Nginx 로그

| 필드 | 의미 |
|---|---|
| status, upstream_status | Nginx와 Backend의 응답 상태 |
| request_time | Nginx가 요청을 읽기 시작해 로그를 기록할 때까지의 시간 |
| upstream_response_time | Backend에서 응답을 받는 데 걸린 시간 |
| request_id | Nginx가 생성해 X-Request-ID로 Backend에 전달하는 식별자 |
| load_test | X-Load-Test 헤더 값. k6 요청은 k6로 기록 |

처리시간 단위는 초다. API 경로와 load_test=k6로 로그를 추린다. 초기 로그의 uri에는 쿼리 문자열이 없어 Q1, Q2는 k6 태그로 구분한다.

실시간 로그는 Cloud 저장소 루트에서 확인한다.

~~~bash
docker compose -f tests/k6/nginx/compose.yaml logs -f --tail=0 k6-nginx
~~~

## 타임아웃 추가 검증

초기 Load에서 43건의 타임아웃과 동일한 건수의 Nginx 499가 발생했다. 2026-10-02 13:31~13:53 KST에 같은 Backend 프로세스, 계정, 매출 데이터로 호출 경로를 비교했다.

- 공통 조건은 5 RPS, 사전 VU 10명, 최대 30명, 요청 타임아웃 10초다.
- Nginx 경유와 Backend 직접 호출은 각각 10분, 직접 호출에서 매 요청 새 TCP 연결을 만드는 조건은 2분 실행했다.
- X-Diagnostic-ID로 k6, Nginx, Backend 로그를 연결했다.
- 초기 로그에 없던 upstream_connect_time, upstream_header_time을 추가하고 Backend 요청 도착과 처리 종료 시각을 기록했다.
- Nginx 컨테이너에서 Backend 방향 TCP 소켓 상태를 약 1초마다 수집했다.

추가 검증에서 Nginx 경유는 2,993건 중 72건이 타임아웃으로 실패했다. Backend 직접 호출은 3,000건, 새 TCP 연결 조건은 601건 모두 정상 완료했다.

실패 72건은 Backend 도착 기록이 없었고 연결 완료 시간도 기록되지 않았다. Backend 방향 소켓에서 SYN_SENT가 관측돼, 컨테이너에서 Mac의 Backend로 TCP 연결을 수립하는 구간을 우선 조사 대상으로 정했다. 소켓 자료는 실패 전체와 일대일로 연결한 결과가 아니며 세부 원인은 아직 확정하지 않았다.

각 로그의 시간대를 맞춰 비교한다. 초기 테스트는 같은 시간대의 지표로 비교했고, 추가 검증은 X-Diagnostic-ID로 요청을 연결했다. k6와 Nginx 응답시간의 차이를 그대로 네트워크 시간으로 해석하지 않는다.

측정값과 목표 대비 판정은 [SLI-1 부하테스트 결과 및 보고서](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI%E2%80%901-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EB%B3%B4%EA%B3%A0%EC%84%9C)에 정리했다.
