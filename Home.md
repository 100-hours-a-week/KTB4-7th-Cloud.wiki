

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

## 현재 상태 — 2026-09-30

기존 문서에는 9월 30일 매출 분석 Q1·Q2의 Smoke와 Load 계획, 조건부 선택 Load가 적혀 있습니다. 계획은 실행 결과가 아닙니다. 현재 위키 페이지 목록에서 별도 실행 결과 보고서는 확인되지 않으므로 실제 실행 여부는 보고서와 실행 근거를 확인해 기록합니다.

99.9% 정상 완료율, 500ms 이내 95%, 1초 이내 99%는 내부 검토용 초기 목표입니다. 외부 SLA나 달성된 실측값으로 표현하지 않습니다. 운영 SLO는 실제 제공이 시작된 시점부터 별도로 집계합니다.

## 기록 원칙

- 테스트 전제와 목표는 SLI·SLO 설계 문서에 둡니다. 실행별 수치와 로그·대시보드 증거는 실행 보고서에 둡니다.
- 결과는 실행 ID별로 추가합니다. 이전 실행의 숫자를 새 결과로 덮어쓰지 않습니다.
- 병목은 CPU 사용률 하나로 단정하지 않고, 요청 구간·애플리케이션·DB 지표와 로그의 시간 관계로 설명합니다.
- 개선 전후를 비교할 때는 부하, 데이터, 스크립트, 측정 위치 등 조건을 맞추고, 달라진 조건이 있으면 비교 한계를 밝힙니다.
- 설계 선택은 결정 로그에 대안, 선택 이유, 출처, 남은 한계와 재검토 조건을 남깁니다.
- 로그·캡처를 첨부할 때 토큰, 세션 값, 점주 개인정보와 운영 비밀값을 제거합니다.

## Wiki 메뉴

상단 메뉴의 Wiki pages 목록과 [_Sidebar](https://github.com/100-hours-a-week/KTB4-7th-Cloud/wiki/_Sidebar)를 통해 문서를 찾을 수 있습니다. 클라우드 구현은 [KTB4-7th-Cloud 저장소](https://github.com/100-hours-a-week/KTB4-7th-Cloud)에서 확인합니다.
