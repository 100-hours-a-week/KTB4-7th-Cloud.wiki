## 구성

로컬 Backend 앞에 테스트용 Nginx를 두고, k6 결과와 Nginx 로그, Backend 자원 지표를 같은 실행 결과 폴더에 저장했다.

~~~text
k6 → Nginx(127.0.0.1:8088)
   → Backend(host.docker.internal:8080)
   → H2 인메모리 DB
~~~

Nginx는 Docker로 실행하고 8088 포트는 로컬에만 공개했다. Java 25 기반 수집기는 실행 중인 Backend JVM에 연결해 CPU, 메모리, GC, 연결 풀과 쿼리 통계를 수집한다.

| 파일 | 역할 |
|---|---|
| tests/k6/nginx/compose.yaml | Nginx 컨테이너와 8088 포트 설정 |
| tests/k6/nginx/nginx.conf | Backend 프록시, JSON 접근 로그 설정 |
| tests/k6/sales-analysis.js | SLI-1의 Q1, Q2 조회와 응답 검증 |
| local-k6-monitor/LocalMonitor.java | JVM, Hikari 연결 풀, H2, Hibernate 지표 수집 |
| local-k6-monitor/run.sh | 수집기와 k6 실행, 결과 저장 |

## 실행

Backend가 8080에서 실행 중이어야 한다. Backend 실행과 인증 준비는 [k6 터미널 실행 방법](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/k6-%ED%84%B0%EB%AF%B8%EB%84%90-%EC%8B%A4%ED%96%89-%EB%B0%A9%EB%B2%95)을 참고한다. 아래 경로는 현재 Mac 기준이며, 수집기는 개인 작업 폴더에 있다.

### 1. Nginx 실행

~~~bash
cd "/Users/jake/Documents/ChatGPT/Final Project/repos/KTB4-7th-Cloud"
docker compose -f tests/k6/nginx/compose.yaml up -d
~~~

### 2. Smoke 확인 후 Load 실행

Smoke는 1 RPS로 2분, Load는 5 RPS로 10분 실행한다.

~~~bash
PROFILE=smoke bash "/Users/jake/Documents/ChatGPT/Final Project/local-k6-monitor/run.sh"
~~~

Smoke 결과를 확인한 뒤 실행한다.

~~~bash
PROFILE=load bash "/Users/jake/Documents/ChatGPT/Final Project/local-k6-monitor/run.sh"
~~~

run.sh는 /tmp/codex-memme-local-k6-run.sh로 테스트 계정과 매출 데이터를 준비한 뒤 k6를 실행한다. 준비 요청은 Backend 8080으로 보내고, 실제 Q1, Q2 조회 부하만 Nginx 8088을 통과한다. 현재 대상은 SLI-1이다.

k6 run만 실행하면 수집기는 시작되지 않는다.

### 3. 결과 확인

실행 시 출력된 결과 폴더를 연다. XXXXXX는 실제 출력값으로 바꾼다.

~~~bash
open /tmp/k6-local-monitor-XXXXXX
~~~

실행이 끝나면 수집기와 관측용 DB 연결을 닫고 Hibernate 통계 설정을 복구한다. Backend와 Nginx는 계속 실행된다. Ctrl+C로 중단한 결과는 부분 측정값이며, 보관할 파일은 /tmp 밖으로 복사한다.

## 저장 파일

| 파일 | 확인할 내용 |
|---|---|
| k6-summary.json | Q1, Q2 완료율, 500ms와 1초 이내 완료율, p95, p99 |
| k6-timeseries.json | 요청 시각, 응답시간, HTTP 상태, 오류 코드, Q1/Q2 태그 |
| metrics.csv | CPU, Heap, 비힙, GC, 연결 풀 사용량과 대기자 수, H2 락과 세션 수 |
| process-memory.csv | Backend 프로세스 RSS(KiB) |
| queries-before.csv, queries-after.csv | 쿼리 해시별 실행 횟수, 총 시간, 최대 시간 |
| nginx.log | 요청 시각, 응답 상태, Nginx와 Backend 응답시간 |
| threads.txt | JVM 스레드 상태와 호출 스택 |
| db-scope.txt, monitor-summary.json | 실제 DB, Backend PID, 자원 최댓값과 누적 지표 증가량 |

## Nginx 로그 확인

| 필드 | 의미 |
|---|---|
| status, upstream_status | Nginx와 Backend의 응답 상태 |
| request_time | Nginx가 요청을 읽기 시작한 뒤 로그를 기록할 때까지의 시간 |
| upstream_response_time | Backend에서 응답을 받는 데 걸린 시간. SQL 실행시간과는 다름 |
| request_id | Nginx에서 생성해 X-Request-ID로 Backend에 전달하는 식별자 |
| load_test | X-Load-Test 헤더 값. k6 요청은 k6로 기록 |

처리시간 단위는 초다. 로그는 API 경로와 load_test=k6로 추린다. uri에는 쿼리 문자열이 없어 Q1, Q2 구분은 k6 결과에서 확인한다.

실시간 로그를 보려면 Cloud 저장소 루트에서 실행한다.

~~~bash
docker compose -f tests/k6/nginx/compose.yaml logs -f --tail=0 k6-nginx
~~~

## 결과 비교

- 수집 결과에는 계정 생성과 업로드 준비 단계도 포함된다. 실제 부하 구간은 k6 요청 시각으로 나눠 본다.
- JVM 지표와 스레드 시각은 UTC다. 각 로그의 시간대를 확인해 같은 시각으로 맞춘다.
- k6와 Nginx는 측정 구간이 달라 두 응답시간의 차이를 네트워크 시간으로 단정하지 않는다.
- pool_waiting은 순간 대기자 수다. 2초보다 짧은 대기는 수집에서 빠질 수 있다.
- Hibernate 쿼리 횟수와 총 시간은 테스트 전후 차이를 비교한다. 최대 시간에는 과거 실행이 포함될 수 있다.

현재 수집기는 로컬 H2용이다. 운영 RDS 지표는 CloudWatch에서 별도로 확인한다. k6 시계열에 Nginx request_id가 없어 요청별 연결 대신 같은 시간대의 지표를 비교한다. Nginx의 upstream_connect_time과 upstream_header_time은 아직 기록하지 않는다.

결과는 파일로 저장하며, Nginx SLO 자동 집계와 실시간 대시보드는 아직 구성하지 않았다. 분석 내용은 [부하테스트 결과 및 보고서](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI%E2%80%901-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EB%B3%B4%EA%B3%A0%EC%84%9C)에 남긴다.
