## 구성한 내용

Backend를 직접 호출하던 k6 요청이 테스트용 Nginx를 통과하도록 로컬 프록시를 구성했다. k6에서 발생한 지연과 실패를 같은 시간대의 Nginx 로그와 비교하기 위한 작업이다.

~~~text
k6 → 127.0.0.1:8088 Nginx → 127.0.0.1:8080 Backend → Backend에 설정된 DB
~~~

| 파일 | 설정한 내용 |
|---|---|
| tests/k6/nginx/compose.yaml | Docker Compose로 테스트용 Nginx 실행. 호스트의 127.0.0.1:8088에만 포트 공개 |
| tests/k6/nginx/nginx.conf | 요청을 로컬 Backend 8080으로 전달하고 JSON 접근 로그 기록 |
| tests/k6/sales-analysis.js | 분석 조회 요청에 X-Load-Test: k6 헤더 추가. BASE_URL을 8088로 지정해 Nginx 경유 |
| deploy/backend/nginx/nginx.conf | 운영용 Nginx 설정에도 JSON 접근 로그 형식 적용 |

분석 조회 GET 요청을 부하 측정 대상으로 삼았다. 계정 생성, 인증, 데이터 업로드 등 사전 준비 요청은 Backend 8080으로 직접 보낼 수 있다.

## 실행 방법

Backend를 8080에서 실행하고, 인증 Cookie와 Q2 날짜를 준비한 뒤 Cloud 저장소 루트에서 실행한다. 인증 설정과 Load 명령은 [k6 터미널 실행 방법](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/k6-%ED%84%B0%EB%AF%B8%EB%84%90-%EC%8B%A4%ED%96%89-%EB%B0%A9%EB%B2%95)에 정리했다.

~~~bash
docker compose -f tests/k6/nginx/compose.yaml up -d
export BASE_URL='http://127.0.0.1:8088'
~~~

별도 터미널에서 로그를 연다.

~~~bash
docker compose -f tests/k6/nginx/compose.yaml logs -f --tail=0 k6-nginx
~~~

k6 터미널에서 Smoke를 실행한다.

~~~bash
k6 run --summary-export=/tmp/k6-sli1-smoke-summary.json \
  -e PROFILE=smoke tests/k6/sales-analysis.js
~~~

분석 조회 로그에 load_test=k6가 찍히는지 확인한다. 이 값으로 일반 요청과 부하테스트 요청을 구분한다.

## 남기는 로그

시각, 요청 ID, 메서드, 경로, HTTP 상태, 전체 처리시간, Backend 응답시간, 업스트림 상태, 테스트 표시값을 기록한다.

아래는 로그 형식 예시다.

~~~json
{"time":"2026-09-30T12:00:00+09:00","request_id":"abc123","method":"GET","uri":"/v1/sales/analyses","status":200,"request_time":0.118,"upstream_response_time":"0.117","upstream_status":"200","load_test":"k6"}
~~~

| 확인 값 | 용도 |
|---|---|
| k6 http_req_duration, 실패율, Q1/Q2별 결과 | 부하를 보낸 컴퓨터에서 본 응답시간과 실패 확인 |
| Nginx status, upstream_status | Nginx와 Backend의 응답 상태 확인 |
| Nginx request_time | Nginx가 요청을 읽기 시작해 응답을 보내고 로그를 기록하기까지의 시간 |
| Nginx upstream_response_time | Backend에서 응답을 받는 데 걸린 시간 |

같은 테스트 구간의 k6 결과와 Nginx 로그를 대조한다. Backend 응답시간도 길면 애플리케이션과 DB를 확인하고, Nginx 전체 시간만 길면 요청 수신과 응답 전송 구간을 확인한다.

k6와 Nginx는 측정 구간이 달라 두 값의 차이를 네트워크 시간으로 단정할 수 없다. k6의 http_req_duration에는 초기 DNS 조회와 TCP/TLS 연결 설정 시간이 포함되지 않는다.

## 결과 기록

Nginx는 요청별 로그를 남긴다. p95와 SLO 비율의 자동 집계, 로그 수집 대시보드는 이 구성에 포함되지 않는다. 로그를 보관하고 테스트 구간별로 집계해야 한다.

이 테스트는 로컬 Backend의 성능 측정이다. 운영 SLO는 운영 Nginx의 실제 요청으로 별도 평가한다. Backend가 RDS에 연결돼 있다면 테스트 부하는 해당 DB에도 전달된다.

- [SLI-1 부하테스트 결과 및 보고서](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI%E2%80%901-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EB%B3%B4%EA%B3%A0%EC%84%9C)
- [SLI/SLO 설계](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI----SLO-%EC%84%A4%EA%B3%84)

참고: [k6 지표](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/), [Nginx 로그 변수](https://nginx.org/en/docs/http/ngx_http_log_module.html), [Nginx upstream 변수](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
