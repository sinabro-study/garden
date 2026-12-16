# Glossary

1주차 핵심 개념 암기용 요약. 정의는 공백 포함 15글자 이내이며 상세 보장 조건과 한계는 일별 학습 자료를 참고한다.

## 자료구조 및 알고리즘

[[Daily/2026/12/2026-12-07|관련 학습 자료]]

| 개념 | 핵심 정의 |
| --- | --- |
| Amortized Analysis | 연산당 상환 비용의 상한 |
| Sliding Window | 이동 범위 내 데이터 처리 |

## CPU Cache 및 메모리

[[Daily/2026/12/2026-12-08|관련 학습 자료]]

| 개념 | 핵심 정의 |
| --- | --- |
| Spatial Locality | 인접 데이터 접근 특성 |
| Temporal Locality | 최근 데이터 재접근 특성 |
| Cache Line | 캐시 데이터 전송 단위 |
| Working Set | 일정 기간 사용한 데이터 |

## 분산 시스템

[[Daily/2026/12/2026-12-09|관련 학습 자료]]

| 개념 | 핵심 정의 |
| --- | --- |
| Linearizability | 원자 실행과 실시간 순서 |
| Sequential Consistency | 공통 순서와 개별 순서 보장 |
| Eventual Consistency | 쓰기 중단 시 최종 수렴 |
| Read Your Writes | 자신의 쓰기 결과 읽기 |
| Monotonic Reads | 읽기 버전 역행 방지 |

## 장애 격리

[[Daily/2026/12/2026-12-10|관련 학습 자료]]

| 개념 | 핵심 정의 |
| --- | --- |
| Fault Isolation | 장애 전파 범위 제한 |
| Bulkhead | 자원 분리를 통한 격리 |
| Rate Limiter | 단위 시간당 요청량 제한 |
| Circuit Breaker | 실패 상태 기반 호출 차단 |
| Timeout | 최대 대기 시간 제한 |
| Retry | 실패한 작업 재시도 |
| Fail-open | 장애 시 요청 허용 |
| Fail-closed | 장애 시 요청 차단 |

## 기술 의사결정

[[Daily/2026/12/2026-12-11|관련 학습 자료]]

| 개념 | 핵심 정의 |
| --- | --- |
| ROI | 투자 비용 대비 순편익 |
| TCO | 전체 생명주기 비용 |
| Opportunity Cost | 포기한 최선 대안의 가치 |
| Sensitivity Analysis | 변수 변화에 따른 영향 분석 |
| Value of Information | 정보로 개선되는 결정 가치 |
| Expected Loss | 확률로 가중한 손실 |
| Risk Appetite | 감수하고자 하는 위험 수준 |
| Risk Capacity | 감당 가능한 최대 위험 |
| Hard Constraint | 반드시 충족할 제약 조건 |

## Rate Limiter 및 동시성

[[Daily/2026/12/2026-12-12|관련 학습 자료]]

| 개념 | 핵심 정의 |
| --- | --- |
| Fixed Window | 고정 시간 구간 집계 |
| Sliding Window Log | 이동 구간 요청 시각 집계 |
| Token Bucket | 토큰 기반 요청량 제어 |
| Race Condition | 실행 순서에 따른 오류 |
| Check-Then-Act | 상태 확인 후 작업 수행 |
| CAS | 기대값 일치 시 원자 변경 |
| Mutual Exclusion | 임계 영역 동시 진입 방지 |
| Idempotency | 반복 실행에도 동일한 효과 |
| Atomicity | 분할 불가능한 연산 단위 |
| Durability | 장애 이후에도 변경 보존 |
| Replication Lag | 복제본 데이터 반영 지연 |
