# 기술 용어 사전

[[03_Resources/Technical/System Design/Architecture|Architecture]]에서 사용하는 용어를 한 파일씩 정리한다. 용어를 열면 쉬운 정의와 설계 예시를 볼 수 있다.

## 장애와 복구

| 용어 |
| --- |
| [[03_Resources/Technical/Dictionary/Backpressure\|Backpressure]] |
| [[03_Resources/Technical/Dictionary/Bulkhead\|Bulkhead]] |
| [[03_Resources/Technical/Dictionary/Circuit Breaker\|Circuit Breaker]] |
| [[03_Resources/Technical/Dictionary/Deadline\|Deadline]] |
| [[03_Resources/Technical/Dictionary/Timeout\|Timeout]] |
| [[03_Resources/Technical/Dictionary/Retry Budget\|Retry Budget]] |
| [[03_Resources/Technical/Dictionary/Failover\|Failover]] |
| [[03_Resources/Technical/Dictionary/Graceful Degradation\|Graceful Degradation]] |
| [[03_Resources/Technical/Dictionary/Load Shedding\|Load Shedding]] |
| [[03_Resources/Technical/Dictionary/SPOF\|SPOF]] |
| [[03_Resources/Technical/Dictionary/RTO와 RPO\|RTO와 RPO]] |
| [[03_Resources/Technical/Dictionary/시점 복원\|시점 복원]] |
| [[03_Resources/Technical/Dictionary/헬스체크와 공유 의존성\|헬스체크와 공유 의존성]] |
| [[03_Resources/Technical/Dictionary/AZ 장애 용량\|AZ 장애 용량]] |
| [[03_Resources/Technical/Dictionary/재시도와 DLQ\|재시도와 DLQ]] |

## 데이터와 메시지

| 용어 |
| --- |
| [[03_Resources/Technical/Dictionary/Cache Stampede\|Cache Stampede]] |
| [[03_Resources/Technical/Dictionary/TTL\|TTL]] |
| [[03_Resources/Technical/Dictionary/Fencing Token\|Fencing Token]] |
| [[03_Resources/Technical/Dictionary/Hot Key\|Hot Key]] |
| [[03_Resources/Technical/Dictionary/샤딩\|샤딩]] |
| [[03_Resources/Technical/Dictionary/Kafka Partition Key\|Kafka Partition Key]] |
| [[03_Resources/Technical/Dictionary/이벤트 버전\|이벤트 버전]] |
| [[03_Resources/Technical/Dictionary/이벤트 재생\|이벤트 재생]] |
| [[03_Resources/Technical/Dictionary/상태 머신\|상태 머신]] |
| [[03_Resources/Technical/Dictionary/Transactional Outbox\|Transactional Outbox]] |
| [[03_Resources/Technical/Dictionary/데이터 대사\|데이터 대사]] |
| [[03_Resources/Technical/Dictionary/멱등성 키\|멱등성 키]] |
| [[03_Resources/Technical/Dictionary/Unique Constraint\|Unique Constraint]] |
| [[03_Resources/Technical/Dictionary/Lost Update\|Lost Update]] |
| [[03_Resources/Technical/Dictionary/잠금\|잠금]] |
| [[03_Resources/Technical/Dictionary/트랜잭션 격리\|트랜잭션 격리]] |
| [[03_Resources/Technical/Dictionary/MVCC\|MVCC]] |
| [[03_Resources/Technical/Dictionary/읽기 일관성\|읽기 일관성]] |

## 성능과 운영

| 용어 |
| --- |
| [[03_Resources/Technical/Dictionary/SLI·SLO\|SLI·SLO]] |
| [[03_Resources/Technical/Dictionary/부하 시험과 지연 백분위수\|부하 시험과 지연 백분위수]] |
| [[03_Resources/Technical/Dictionary/연결 풀과 캐시\|연결 풀과 캐시]] |
| [[03_Resources/Technical/Dictionary/자동 확장\|자동 확장]] |
| [[03_Resources/Technical/Dictionary/용량 계획\|용량 계획]] |
| [[03_Resources/Technical/Dictionary/Unit Economics\|Unit Economics]] |
| [[03_Resources/Technical/Dictionary/분산 추적\|분산 추적]] |
| [[03_Resources/Technical/Dictionary/모니터링과 배포\|모니터링과 배포]] |

## 설계와 보안

| 용어 |
| --- |
| [[03_Resources/Technical/Dictionary/ADR\|ADR]] |
| [[03_Resources/Technical/Dictionary/계약 테스트\|계약 테스트]] |
| [[03_Resources/Technical/Dictionary/점진적 마이그레이션\|점진적 마이그레이션]] |
| [[03_Resources/Technical/Dictionary/애플리케이션 구조\|애플리케이션 구조]] |
| [[03_Resources/Technical/Dictionary/최소 권한\|최소 권한]] |
| [[03_Resources/Technical/Dictionary/위협 모델링\|위협 모델링]] |
| [[03_Resources/Technical/Dictionary/테넌트 격리\|테넌트 격리]] |

## 검토 체크리스트 추가 용어

| 용어 |
| --- |
| [[03_Resources/Technical/Dictionary/API\|API]] |
| [[03_Resources/Technical/Dictionary/backoff\|backoff]] |
| [[03_Resources/Technical/Dictionary/correlation ID\|correlation ID]] |
| [[03_Resources/Technical/Dictionary/CPU\|CPU]] |
| [[03_Resources/Technical/Dictionary/DB\|DB]] |
| [[03_Resources/Technical/Dictionary/deadlock\|deadlock]] |
| [[03_Resources/Technical/Dictionary/dual write\|dual write]] |
| [[03_Resources/Technical/Dictionary/jitter\|jitter]] |
| [[03_Resources/Technical/Dictionary/Kafka\|Kafka]] |
| [[03_Resources/Technical/Dictionary/lease\|lease]] |
| [[03_Resources/Technical/Dictionary/quota\|quota]] |
| [[03_Resources/Technical/Dictionary/roll-forward\|roll-forward]] |
| [[03_Resources/Technical/Dictionary/rollback\|rollback]] |
| [[03_Resources/Technical/Dictionary/scale out\|scale out]] |
| [[03_Resources/Technical/Dictionary/side effect\|side effect]] |
| [[03_Resources/Technical/Dictionary/stale read\|stale read]] |
| [[03_Resources/Technical/Dictionary/tenant\|tenant]] |
| [[03_Resources/Technical/Dictionary/가용성\|가용성]] |
| [[03_Resources/Technical/Dictionary/멱등성\|멱등성]] |
| [[03_Resources/Technical/Dictionary/불변식\|불변식]] |
| [[03_Resources/Technical/Dictionary/신뢰성\|신뢰성]] |
| [[03_Resources/Technical/Dictionary/트랜잭션\|트랜잭션]] |

## 투자와 위험 의사결정

```mermaid
flowchart TD
A["경제성 분석"] --> B["불확실성 분석"] --> C["불확실성 감소"] --> D["위험 판단 및 대응"] --> E["의사결정과 실행"]
E --> F["실제 결과 측정"]
F -->|전제 변화 또는 목표 미달| B
```

| 단계 | 핵심 질문 | 용어 |
| --- | --- | --- |
| 경제성 분석 (Economic Analysis) | 투자할 가치가 있는가? | [[03_Resources/Technical/Dictionary/ROI\|ROI]], [[03_Resources/Technical/Dictionary/TCO\|TCO]], [[03_Resources/Technical/Dictionary/Opportunity Cost\|Opportunity Cost]] |
| 불확실성 분석 (Uncertainty Analysis) | 어떤 변수와 상황에서 결정이 바뀌는가? | [[03_Resources/Technical/Dictionary/Sensitivity Analysis\|Sensitivity Analysis]], [[03_Resources/Technical/Dictionary/Scenario Analysis\|Scenario Analysis]], [[03_Resources/Technical/Dictionary/Expected Loss\|Expected Loss]], [[03_Resources/Technical/Dictionary/Worst-case Analysis\|Worst-case Analysis]] |
| 불확실성 감소 (Uncertainty Reduction) | 어떤 정보를 더 얻고 어떻게 검증할 것인가? | [[03_Resources/Technical/Dictionary/Value of Information\|Value of Information]], [[03_Resources/Technical/Dictionary/PoC\|PoC]], [[03_Resources/Technical/Dictionary/Prototype\|Prototype]], [[03_Resources/Technical/Dictionary/Experiment\|Experiment]], [[03_Resources/Technical/Dictionary/Benchmark\|Benchmark]], [[03_Resources/Technical/Dictionary/부하 시험과 지연 백분위수\|Load Test]], [[03_Resources/Technical/Dictionary/Data Analysis\|Data Analysis]] |
| 위험 판단 및 대응 (Risk Evaluation & Treatment) | 남은 위험을 감당할 수 있으며 어떻게 대응할 것인가? | [[03_Resources/Technical/Dictionary/Risk Capacity\|Risk Capacity]], [[03_Resources/Technical/Dictionary/Risk Appetite\|Risk Appetite]], [[03_Resources/Technical/Dictionary/Risk Tolerance\|Risk Tolerance]], [[03_Resources/Technical/Dictionary/Risk Mitigation\|Risk Mitigation]], [[03_Resources/Technical/Dictionary/Risk Acceptance\|Risk Acceptance]], [[03_Resources/Technical/Dictionary/Risk Avoidance\|Risk Avoidance]], [[03_Resources/Technical/Dictionary/Risk Transfer\|Risk Transfer]] |
