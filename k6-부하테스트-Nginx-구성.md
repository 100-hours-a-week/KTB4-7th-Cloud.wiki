
이 페이지는 기존 [SLI/SLO 설계](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI----SLO-%EC%84%A4%EA%B3%84)의 목표 수치나 실행 프로필을 반복하지 않는다. 계측 구성을 정한 이유, 각 측정 위치에서 얻는 값과 해석 방법만 설명한다. 실제 터미널 실행 순서는 [Home의 k6 터미널 실행 방법](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki#k6-%ED%84%B0%EB%AF%B8%EB%84%90-%EC%8B%A4%ED%96%89-%EB%B0%A9%EB%B2%95)을 따른다.

## 왜 Nginx와 k6를 함께 보나

k6와 Nginx는 같은 API 요청을 서로 다른 위치에서 측정합니다. 함께 보면 **정해 둔 부하에서 API가 어떻게 반응했는지**와 **서비스 진입점에서 실제 요청이 어떻게 처리됐는지**를 나눠 살펴볼 수 있습니다.

| 구분 | 측정 위치 | 확인할 수 있는 것 |
| --- | --- | --- |
| k6 부하 테스트 | k6를 실행한 컴퓨터 | 설정한 부하에서의 응답 시간과 오류 |
| Nginx 로그 | 실제 요청이 통과하는 Nginx | 서비스 진입점의 전체 처리 시간과 백엔드 응답 시간 |

## 주요 지표

- **k6 `http_req_duration`**: 요청을 보내고 응답을 받을 때까지 k6가 측정한 시간입니다. DNS 조회와 TCP/TLS 연결 설정 시간은 포함하지 않습니다.
- **Nginx `$request_time`**: Nginx가 요청을 읽기 시작한 뒤 응답을 보내고 로그를 기록할 때까지 걸린 시간입니다.
- **Nginx `$upstream_response_time`**: Nginx가 백엔드 서버에서 응답을 받는 데 걸린 시간입니다.

각 지표는 측정 시작점과 종료점이 다릅니다. 따라서 k6와 Nginx의 응답 시간 차이를 단순히 네트워크 지연 시간이라고 해석하면 안 됩니다. ([k6 지표 문서](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/), [Nginx 로그 변수 문서](https://nginx.org/en/docs/http/ngx_http_log_module.html), [Nginx upstream 변수 문서](https://nginx.org/en/docs/http/ngx_http_upstream_module.html))

## 결과를 함께 보는 방법

- **k6 응답 시간과 Nginx 백엔드 응답 시간이 함께 증가하면** 애플리케이션, DB, 내부 의존성을 추가로 살펴봅니다.
- **Nginx 전체 처리 시간은 높은데 백엔드 응답 시간은 낮으면** 요청 수신, 응답 전송, 프록시 구간 등을 살펴봅니다.
- **두 지표의 값이 다르면** 먼저 요청 경로와 측정 구간이 같은지 확인합니다. 숫자 차이만으로 원인을 단정하지 않습니다.

k6 요청이 Nginx를 통과해야 같은 요청에 대한 k6 결과와 Nginx 로그를 비교할 수 있습니다. `127.0.0.1:8080`처럼 백엔드를 직접 호출하면 k6 결과는 나오지만 Nginx 로그는 남지 않습니다.

> k6는 지정한 부하에 대한 테스트 결과를 보여주고, Nginx는 서비스 진입점에서 관찰한 운영 지표를 보여줍니다. 두 결과를 함께 보면 부하 테스트 결과를 운영 상태와 연결해 해석할 수 있습니다.

## 구성한 요청 경로

`k6 → 127.0.0.1:8088 로컬 테스트 Nginx → 로컬 Backend 127.0.0.1:8080`

이 비교 경로를 사용하려면 분석 API를 실행하는 k6 프로세스의 `BASE_URL`을 `http://127.0.0.1:8088`로 지정해야 한다. 계정 생성/인증/합성 데이터 업로드 같은 사전 준비 요청은 기존 실행 도구가 Backend `8080`으로 직접 보낼 수 있다. 부하 측정 대상인 분석 조회 요청만 Nginx를 지나므로, Nginx 로그와 k6 결과를 같은 테스트 구간에서 대조할 수 있다.

| 구성 | 설정 | 목적 |
|---|---|---|
| 로컬 테스트 Nginx | `tests/k6/nginx/compose.yaml`, `nginx.conf`. 호스트의 `127.0.0.1:8088`만 열어 Backend `8080`으로 전달 | 부하를 외부 운영 서버에 보내지 않고, 같은 요청의 Nginx 계측값 확인 |
| k6 요청 표시 | `tests/k6/sales-analysis.js`가 `X-Load-Test: k6` 헤더 전송 | Nginx 로그에서 시험 요청과 일반 요청 구분 |
| 배포 Nginx 로그 | `deploy/backend/nginx/nginx.conf`가 JSON 로그를 표준 출력으로 기록 | 배포 후 API 진입점의 요청 상태와 시간을 관측 |

두 Nginx 설정은 시각, 요청 ID, 메서드, 경로, HTTP 상태, `request_time`, `upstream_response_time`, 업스트림 상태와 테스트 표시값을 남긴다. 예시는 다음과 같다.

```json
{"time":"2026-09-30T12:00:00+09:00","request_id":"abc123","method":"GET","uri":"/v1/sales/analyses","status":200,"request_time":0.118,"upstream_response_time":"0.117","upstream_status":"200","load_test":"k6"}
```

## 테스트에서 확인할 수 있는 데이터

| 위치 | 확인 값 | 용도 |
|---|---|---|
| k6 터미널/요약 JSON | 요청 수, 실패율, Q1/Q2별 업무 응답 검증과 지연 분포, p95/p99, 누락 iteration | 지정한 테스트 부하에서 API 품질과 발생기 상태 확인. 지표명과 판정 기준은 기존 실행 안내에 있음 |
| Nginx 접근 로그 | 요청별 HTTP 상태, `request_time`, `upstream_response_time`, 업스트림 상태, `load_test` | 요청이 Nginx에 도달했는지, Backend 응답 구간이 얼마나 걸렸는지 확인 |

Nginx는 요청별 원본 로그를 남긴다. 이 설정에는 p95나 SLO 비율을 자동 계산하는 로그 수집/집계기와 대시보드가 포함되지 않는다. 비교 보고서에서 Nginx 분포를 수치화하려면 로그를 보관하고 별도로 집계해야 한다.

## 운영 SLI와 부하 결과의 경계

- k6 요청에는 `X-Load-Test: k6`가 표시되므로 운영 사용자 요청과 시험 요청을 집계에서 분리할 수 있다. 부하 테스트 결과를 14일 운영 SLO 달성으로 간주하지 않는다.
- Nginx 로그는 HTTP 상태와 시간을 알지만 응답 본문의 업무 상태 `COMPLETED` / `EMPTY`를 읽지 않는다. 정상 완료율 SLI를 완성하려면 Backend가 업무 결과를 기록하고 Nginx 요청 ID와 연결하는 계측이 추가로 필요하다.
- 로컬 프록시 설정과 배포용 로그 설정은 Cloud 저장소 작업 폴더에 반영되어 있다. Git 병합과 운영 배포 전까지 EC2의 실제 운영 로그는 바뀌지 않는다.
- 기준일 현재 로컬 Backend가 `8080`에서 실행되지 않아, 설정 구문만 검증했다. 실제 k6 실행 결과는 아직 없다.

Nginx 변수의 시간 정의는 [Nginx 로그 모듈 문서](https://nginx.org/en/docs/http/ngx_http_log_module.html)와 [Nginx upstream 모듈 문서](https://nginx.org/en/docs/http/ngx_http_upstream_module.html), k6 측정 정의는 [Grafana k6 내장 지표 문서](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/)를 참고한다.
