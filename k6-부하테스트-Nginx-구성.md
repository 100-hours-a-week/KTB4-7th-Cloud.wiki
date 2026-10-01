## 구성한 내용

k6 조회 요청을 테스트용 Nginx로 보내고, 같은 시간대의 **Nginx 로그, Backend CPU, 메모리, GC, 실제 DB 지표**를 함께 저장하도록 구성했다. 지연이나 실패가 발생했을 때 어느 구간부터 확인할지 판단하기 위한 설정이다.

```text
k6 → 127.0.0.1:8088, 테스트용 Nginx
   → host.docker.internal:8080, 로컬 Backend
   → H2 인메모리 DB
```

Nginx는 Docker 컨테이너에서 실행하고 호스트의 `127.0.0.1:8088`에만 포트를 공개한다. 수집기는 실행 중인 Backend JVM에 연결하므로 서버를 재시작하지 않는다. 현재 방식은 **파일 저장 방식**이며 실시간 그래프 대시보드는 포함하지 않는다.

| 파일 | 역할 |
|---|---|
| `tests/k6/nginx/compose.yaml` | 테스트용 Nginx 실행, 로컬 8088 포트 연결 |
| `tests/k6/nginx/nginx.conf` | Backend로 요청 전달, JSON 접근 로그 기록 |
| `tests/k6/sales-analysis.js` | SLI-1의 Q1, Q2 조회, 성공 기준과 응답시간 측정 |
| `local-k6-monitor/LocalMonitor.java` | Backend JVM, Hikari 연결 풀, H2 락, Hibernate 쿼리 통계 수집 |
| `local-k6-monitor/run.sh` | 지표 수집과 k6를 함께 실행하고 종료 시 로그와 요약 저장 |

Cloud 저장소 경로는 `tests/k6/...`이며 수집기 경로는 개인 작업 폴더의 `local-k6-monitor`다. 아래 명령은 현재 Mac의 로컬 경로를 기준으로 작성했다.

## 실행 방법

Backend가 **8080에서 실행 중**이어야 한다. 서버 실행과 인증 방식의 상세 설명은 [k6 터미널 실행 방법](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/k6-%ED%84%B0%EB%AF%B8%EB%84%90-%EC%8B%A4%ED%96%89-%EB%B0%A9%EB%B2%95)을 참고한다. 현재 수집기는 Java 25와 로컬 H2 환경에서 사용한다.

### 1. 테스트용 Nginx 실행

Cloud 저장소 루트에서 실행한다. 이미 켜져 있다면 다시 띄울 필요는 없다.

```bash
cd "/Users/jake/Documents/ChatGPT/Final Project/repos/KTB4-7th-Cloud"
docker compose -f tests/k6/nginx/compose.yaml up -d
```

### 2. k6와 지표 수집 함께 실행

**아래 통합 명령으로 실행해야 CPU, DB 지표가 함께 저장된다.** `k6 run`만 실행하면 별도 수집기가 시작되지 않는다.

Smoke, 1 RPS, 2분:

```bash
PROFILE=smoke bash "/Users/jake/Documents/ChatGPT/Final Project/local-k6-monitor/run.sh"
```

Smoke 결과 확인 후 Load, 5 RPS, 10분:

```bash
PROFILE=load bash "/Users/jake/Documents/ChatGPT/Final Project/local-k6-monitor/run.sh"
```

실행기는 `/tmp/codex-memme-local-k6-run.sh`로 테스트 계정과 매출 데이터를 준비한 뒤 k6를 실행한다. **계정 생성, 로그인, 업로드, 사전 확인은 Backend 8080에 직접 요청하고, 실제 k6 조회만 Nginx 8088을 통과한다.** 인증 Cookie와 Q2 날짜는 준비 스크립트가 전달한다.

`PROFILE`은 부하 패턴을 선택하는 변수다. 현재 통합 실행 대상은 **SLI-1 매출 분석 조회**이며 SLI-2, SLI-3을 자동으로 선택하지 않는다.

### 3. 결과 폴더 확인

실행할 때 아래 형태의 경로가 출력된다. 매 실행마다 새 폴더를 만든다.

```text
측정 파일: /tmp/k6-local-monitor-XXXXXX
```

Finder에서 열려면 `XXXXXX`를 실제 출력된 값으로 바꾼다.

```bash
open /tmp/k6-local-monitor-XXXXXX
```

완료되면 수집을 종료하고 관측용 DB 연결을 닫으며 Hibernate 통계 설정을 이전 상태로 복구한다. **Backend와 Nginx는 계속 실행된다.** 중간에 `Ctrl+C`로 종료한 결과는 부분 측정값이다. `/tmp` 파일은 장기 보관이 보장되지 않으므로 보고서에 사용할 결과는 따로 복사해 보관한다.

## 남기는 로그와 지표

### 확인할 항목과 저장 위치

| 확인할 항목 | 저장 파일 | 주요 값 |
|---|---|---|
| API 완료율, 응답시간 | `k6-summary.json` | Q1, Q2 정상 완료율, 500ms와 1초 기준, p95, p99 |
| 요청별 시각, 오류 정보 | `k6-timeseries.json` | 응답시간, HTTP 상태, 오류 코드, Q1, Q2 태그 |
| Backend CPU, Heap, 비힙, GC | `metrics.csv` | 전체 코어 기준 CPU 비율, 메모리 Bytes, GC 횟수와 누적 ms |
| Backend 프로세스 메모리 | `process-memory.csv` | RSS, KiB 단위 |
| DB 연결 풀 사용량, 대기자 수 | `metrics.csv` | `pool_active`, `pool_idle`, `pool_total`, `pool_waiting` |
| H2 락 대기, 세션 수 | `metrics.csv` | `db_blocked_sessions`, `db_table_locks`, `db_sessions` |
| 쿼리별 횟수, 실행시간 | `queries-before.csv`, `queries-after.csv` | SQL 본문 대신 해시, 누적 횟수, 총 시간, 최대 시간 |
| Nginx 처리시간, 응답 상태 | `nginx.log` | `status`, `request_time`, `upstream_response_time`, `upstream_status` |
| JVM 스레드가 기다린 위치 | `threads.txt` | 주기적으로 기록한 스레드 상태와 호출 스택 |
| 측정 대상과 자원 요약 | `db-scope.txt`, `monitor-summary.json` | 실제 DB, Backend PID, 자원 최댓값과 누적 카운터 증분 |

CPU 첫 샘플은 초기 구간이라 요약 최댓값에서 제외한다. JVM과 DB 상태, RSS는 약 **2초마다** 수집한다. 스레드는 약 **20초마다**, 또는 풀 대기나 락 대기가 관측될 때 기록한다. SQL 본문과 인증 Cookie는 결과 파일에 저장하지 않는다.

### Nginx 로그 형식

아래는 형식 예시다. 처리시간 단위는 초다.

```json
{"time":"2026-10-02T00:04:08+00:00","request_id":"example-id","method":"GET","uri":"/v1/sales/analyses","status":200,"request_time":0.012,"upstream_response_time":"0.011","upstream_status":"200","load_test":"k6"}
```

| 값 | 의미 |
|---|---|
| `status`, `upstream_status` | Nginx가 기록한 상태, 업스트림에서 받은 응답 상태 |
| `request_time` | Nginx가 요청을 읽기 시작해 로그를 기록하기까지 걸린 시간 |
| `upstream_response_time` | 업스트림에서 응답을 받는 데 걸린 시간. SQL 실행시간과는 다름 |
| `request_id` | Nginx에서 생성하고 `X-Request-ID`로 Backend에 전달하는 식별자 |
| `load_test` | 요청의 `X-Load-Test: k6` 헤더 값. 일반 요청과 테스트 요청 구분 |

실시간으로 Nginx 로그를 보고 싶을 때만 별도 터미널에서 아래 명령을 실행한다. 로그 파일 저장을 위해 계속 열어 둘 필요는 없다.

```bash
docker compose -f tests/k6/nginx/compose.yaml logs -f --tail=0 k6-nginx
```

`nginx.log`에는 같은 시간대 다른 요청도 섞일 수 있어 **API 경로와 `load_test=k6`로 필터링**한다. 현재 로그의 `uri`에는 쿼리 문자열이 없어 Q1, Q2 구분은 k6 결과에서 확인한다.

## 결과 기록과 해석 기준

- **측정 구간:** 수집은 계정 생성과 업로드 준비 전부터 시작한다. `monitor-summary.json`에도 준비 단계가 포함되므로 실제 부하 구간은 k6 요청 시각으로 나눠서 분석한다.
- **시간대:** JVM 지표와 스레드 시각은 UTC다. k6와 Nginx는 각 시각의 `Z`, `+00:00`, `+09:00`을 확인해 서울 시각으로 맞춘다. 이미 `+09:00`인 값에 9시간을 다시 더하지 않는다.
- **측정 위치:** k6는 클라이언트, Nginx는 프록시 측 시간이다. 두 값의 차이를 그대로 네트워크 시간으로 해석하지 않는다. k6의 `http_req_duration`에는 초기 DNS, TCP, TLS 연결 설정 시간이 포함되지 않는다.
- **풀 대기:** `pool_waiting`은 순간 대기자 수이며 요청별 연결 획득 시간이 아니다. 2초보다 짧은 사용이나 대기는 샘플에 잡히지 않을 수 있다.
- **쿼리 시간:** Hibernate 통계이며 모든 JDBC 작업을 포괄하지 않는다. 횟수와 총 시간은 전후 차이를 비교하고, 최대 시간은 과거 실행이 포함된 누적값임을 구분한다.
- **현재 범위:** 로컬 H2 전용 수집기다. 운영 MySQL의 디스크, 인덱스, 실행계획을 측정하는 구성은 아니다. 운영 SLO는 운영 트래픽으로 별도 평가한다.

현재 Nginx에는 **`upstream_connect_time`, `upstream_header_time`이 아직 기록되지 않는다.** 또한 k6 시계열에는 Nginx의 request_id가 없어 현재는 같은 시간대의 값으로 비교한다. 연결 대기와 응답 대기를 정확히 분리하려면 이 필드와 Backend 요청 도착 로그를 추가해야 한다.

Nginx 로그의 p95, p99, SLO 비율을 자동 계산하는 기능이나 그래프 대시보드는 없다. 분석 결과는 [SLI-1 부하테스트 결과 및 보고서](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI%E2%80%901-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EB%B3%B4%EA%B3%A0%EC%84%9C)에 기록한다.

참고: [k6 지표](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/), [Nginx 로그 변수](https://nginx.org/en/docs/http/ngx_http_log_module.html), [Nginx upstream 변수](https://nginx.org/en/docs/http/ngx_http_upstream_module.html).
