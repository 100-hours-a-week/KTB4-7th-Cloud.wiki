
**클라우드의 조사, 설계, 운영 목표, 부하 테스트 결과와 선택 근거를 한곳에서 추적하기 위한 페이지입니다.**

**숫자가 적혀 있어도 실측 결과인지, 설계 가정인지, 목표 제안인지, 실행 계획인지 구분이 필요합니다.**

## 문서 읽는 순서

1. [SLI·SLO 설계](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI----SLO-%EC%84%A4%EA%B3%84)에서 측정 대상과 현재 테스트 계획을 확인합니다.
2. [SLI·SLO 목표 선정 근거](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI---SLO-%EB%AA%A9%ED%91%9C-%EC%84%A0%EC%A0%95-%EA%B7%BC%EA%B1%B0)에서 목표 수치와 범위의 이유를 확인합니다.
3. 테스트 후에는 [부하 테스트 결과·병목 분석 보고서 양식](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/Load-Test-Report-Template)을 복사해 실행 결과를 남깁니다.
4. 대안을 비교하고 선택하거나 보류할 때는 [클라우드 조사·설계 결정 로그](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/Cloud-Decision-Log)에 근거와 변경 이력을 남깁니다.

## 현재 위키의 기존 문서

| 문서 | 쓰임 |
|---|---|
| [SLI·SLO 설계](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI----SLO-%EC%84%A4%EA%B3%84) | 기능별 측정 범위, 성공 판정, 목표와 실행 계획 |
| [SLI·SLO 목표 선정 근거](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/SLI---SLO-%EB%AA%A9%ED%91%9C-%EC%84%A0%EC%A0%95-%EA%B7%BC%EA%B1%B0) | 초기 목표·시험 범위가 나온 이유와 한계 |

## k6 터미널 실행 방법

명령은 [KTB4-7th-Cloud 저장소](https://github.com/100-hours-a-week/KTB4-7th-Cloud)의 루트 디렉터리에서 실행합니다. 실행 스크립트는 [`tests/k6/sales-analysis.js`](https://github.com/100-hours-a-week/KTB4-7th-Cloud/blob/main/tests/k6/sales-analysis.js), 상세 설명은 [`tests/k6/README.md`](https://github.com/100-hours-a-week/KTB4-7th-Cloud/blob/main/tests/k6/README.md)에 있습니다. k6 0.34.0 이상이 필요합니다.

### 1. 대상과 테스트 데이터 설정

실제 테스트 대상의 origin과 준비된 매출 데이터의 Q2 기간으로 바꿉니다. BASE_URL에는 경로를 붙이지 않습니다. Cookie 값은 Wiki에 저장하지 말고 터미널의 숨김 입력으로 넣습니다.

macOS 기본 zsh 기준:

```sh
k6 version
export BASE_URL='https://<테스트 대상 도메인>'
export Q2_START_DATE='2026-09-01'
export Q2_END_DATE='2026-09-28'
read -s 'COOKIE_HEADER?인증 세션 Cookie: '
export COOKIE_HEADER
printf '\n'
```

bash를 사용하는 경우에는 Cookie 입력 줄을 다음으로 바꿉니다.

```bash
read -r -s -p '인증 세션 Cookie: ' COOKIE_HEADER
printf '\n'
export COOKIE_HEADER
```

Q2 날짜는 예시 값이므로 해당 테스트 계정 매장에 데이터가 있는 날짜로 설정합니다. 스크립트는 Q1·Q2 모두 HTTP 200, `COMPLETED`, 요청한 기간이 맞는 응답을 확인합니다. 정상 세션과 매장 데이터가 준비되지 않았으면 부하 시험을 시작하지 않습니다.

### 2. Smoke부터 순서대로 실행

각 명령은 이전 실행이 끝난 뒤 하나씩 실행합니다. 먼저 1 RPS Smoke로 인증·응답·데이터를 확인하고, 환경이 안정적일 때 필수 5 RPS Load를 진행합니다. 10 RPS 추가 Load는 5 RPS 결과가 안정적이고 다른 사용자나 테스트 환경에 영향이 없을 때만 선택합니다.

```sh
k6 run -e PROFILE=smoke tests/k6/sales-analysis.js
k6 run -e PROFILE=load tests/k6/sales-analysis.js
# 선택 실행: 5 RPS 결과와 자원 상태가 안정적일 때만 실행
k6 run -e PROFILE=extended tests/k6/sales-analysis.js
```

| 프로필 | 부하·시간 | 용도 |
|---|---|---|
| `smoke` | 1 RPS, 2분 | 기능·인증·응답 계약 확인. Q1·Q2 모두 정상 응답이어야 합니다. |
| `load` | 5 RPS, 10분 | 필수 예상 부하 검증. Q1·Q2별 SLI 기준을 확인합니다. |
| `extended` | 10 RPS, 30분 | 선택 검증. 기본 Load와 자원 상태가 안정적일 때만 실행합니다. |

`dropped_iterations`가 0이 아니면 목표 부하를 만들지 못한 실행이므로 합격 처리하지 않습니다. 종료 뒤 Q1·Q2별 요청 수, 정상 완료율, 500ms·1초 이내 완료율, p95·p99와 실행 조건을 [부하 테스트 결과·병목 분석 보고서 양식](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC---%EB%B3%91%EB%AA%A9-%EB%B6%84%EC%84%9D-%EB%B3%B4%EA%B3%A0%EC%84%9C)에 기록합니다. 개선 후에는 같은 환경·데이터·날짜·프로필·스크립트 조건으로 다시 실행하고, 달라진 조건은 보고서에 밝혀 둡니다.

## 기록 원칙

- 테스트 전제와 목표는 SLI·SLO 설계 문서에 둡니다. 실행별 수치와 로그·대시보드 증거는 실행 보고서에 둡니다.
- 결과는 실행 ID별로 추가합니다. 이전 실행의 숫자를 새 결과로 덮어쓰지 않습니다.
- 병목은 CPU 사용률 하나로 단정하지 않고, 요청 구간·애플리케이션·DB 지표와 로그의 시간 관계로 설명합니다.
- 개선 전후를 비교할 때는 부하, 데이터, 스크립트, 측정 위치 등 조건을 맞추고, 달라진 조건이 있으면 비교 한계를 밝힙니다.
- 설계 선택은 결정 로그에 대안, 선택 이유, 출처, 남은 한계와 재검토 조건을 남깁니다.
- 로그·캡처를 첨부할 때 토큰, 세션 값, 점주 개인정보와 운영 비밀값을 제거합니다.

## Wiki 메뉴

상단 메뉴의 Wiki pages 목록과 [_Sidebar](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/_Sidebar)를 통해 문서를 찾을 수 있습니다. 클라우드 구현은 [KTB4-7th-Cloud 저장소](https://github.com/100-hours-a-week/KTB4-7th-Cloud)에서 확인합니다.
