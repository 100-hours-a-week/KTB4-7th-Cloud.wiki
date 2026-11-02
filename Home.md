# 맴매 클라우드 작업 기록

카카오테크 부트캠프 4기 최종 프로젝트 **맴매(memme)** 에서 클라우드를 맡아 진행한 작업을 정리한 개인 위키입니다.

맴매는 음식점 점주가 POS 매출 파일을 올리면 매장 운영을 분석하고, AI가 날씨와 상권 데이터를 근거로 운영 개선안을 제안하는 서비스입니다. 팀은 5명(풀스택 2, AI 2, 클라우드 1)이고, 저는 AWS 인프라 설계와 운영 전체를 담당했습니다.

> 각 문서는 **결론 → 상황 → 원인 → 조치 → 결과 → 한계** 순서로 썼습니다. 수치는 실측, 예상치, 미확인을 구분해 표시했습니다.

![맴매 V2 운영 아키텍처](images/v2-architecture.png)

## 한눈에 보는 성과

| 작업 | 결과 | 문서 |
|---|---|---|
| RDS → EC2 MySQL 무중단 이전 | 리허설 쓰기 오류 **25건 → 0건**, 쓰기 중단 구간 **24.0초 → 1.9초**, 797,975행 해시 일치 | [DB 무중단 마이그레이션](DB-무중단-마이그레이션) |
| 업로드 목록 쿼리 개선 | **1,227ms → 15.7ms (약 78배)** | [업로드 목록 쿼리 개선](업로드-목록-쿼리-개선) |
| ECS 전환과 세션 공유 | 태스크 교체 중 401 **2,151건 → 0건** | [ECS 전환과 Redis 세션 공유](ECS-전환과-Redis-세션-공유) |
| 롤링 배포 단축 | **7분 13초 → 최대 4분 49초**, 배포 중 DB 연결 거부 **0건** | [롤링 배포 단축과 DB 연결 예산](롤링-배포-단축과-DB-연결-예산) |
| 자동 배포와 롤백 | dev CI 성공 시 BE, AI, FE **자동 배포**, DB 변경 감지 시 중단, 원클릭 롤백 | [자동 배포와 원클릭 롤백](자동-배포와-원클릭-롤백) |
| 모니터링 | 공개 포트 0개 PLG, 알림 37개, 14일 재생 시 **실제 장애 3건에서만** 울리는 SLO 알림 | [PLG 모니터링과 SLO 알림](PLG-모니터링과-SLO-알림) |
| 외부 공격 대응 | ELB 5xx **약 55,400건 → 0건**, 웹 CPU **100% → 34.7%** | [외부 공격 대응](외부-공격-대응) |

## 인프라 변화 요약

| 단계 | 구성 | 바꾼 이유 |
|---|---|---|
| V1 | EC2 1대 + Docker Compose(Blue/Green), RDS 단일 | 빠른 첫 배포 |
| V2 | ECS Fargate 웹 2 + 배치 1, ALB + WAF, EC2 MySQL Primary/Replica + ProxySQL, ElastiCache Redis, PLG 모니터링 | 서버 1대가 단일 장애점, DB 복제와 전환을 직접 다루기 위함 |
| V3 | EKS 기반 MSA 설계(구현 미포함) | 과정 요구사항 |

## 기술

`AWS (ECS Fargate, ALB, WAF, EC2, ElastiCache, ECR, S3, CloudWatch, SSM)` `MySQL 8 (GTID, 반동기 복제)` `ProxySQL` `MySQL Router` `Orchestrator` `Grafana` `Prometheus` `Loki` `Alloy` `Cloudflare Tunnel/Access` `GitHub Actions (OIDC)` `Terraform` `k6` `Python`

## 인프라 관리

- [IaC - Terraform](IaC-‐-terraform): V1 기존 자원 46개를 Terraform으로 연결한 기록
