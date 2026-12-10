# Saturation: 포화
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

[[03_Resources/Technical/Dictionary/README#^cpu|CPU]], 메모리, [[03_Resources/Technical/Dictionary/README#^db|DB]] connection, thread, [[03_Resources/Technical/Dictionary/README#^kafka|Kafka]] [[03_Resources/Technical/Dictionary/README#^consumer|consumer]], network 등 유한 용량에 도달해 새 작업이 대기·거부되는 조건.

## 2. 구체적인 실패 시나리오

Spring 요청이 [[03_Resources/Technical/Dictionary/README#^db|DB]] [[03_Resources/Technical/Dictionary/README#^connection-pool|connection pool]]을 모두 점유한다. 대기 요청이 Tomcat thread를 차지하고 [[03_Resources/Technical/Dictionary/README#^health-check|health check]]도 지연돼 [[03_Resources/Technical/Dictionary/README#^kubernetes|Kubernetes]]가 [[03_Resources/Technical/Dictionary/README#^pod|Pod]]를 재시작한다.

## 3. 근본 원인 및 발생 메커니즘

풀 크기만 늘려 하위 [[03_Resources/Technical/Dictionary/README#^db|DB]] 한계를 초과, 무제한 큐/동시성, 느린 [[03_Resources/Technical/Dictionary/README#^consumer|consumer]], 메모리 누수.

## 4. 시스템 및 비즈니스 영향

[[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p99]] 급증, [[03_Resources/Technical/Dictionary/README#^timeout|timeout]] 폭풍, 재시작 루프, 데이터 지연과 전체 서비스 불능이 발생한다.

## 5. 사전 예방 전략

용량 계획, bounded queue, [[03_Resources/Technical/Dictionary/README#^backpressure|backpressure]], [[03_Resources/Technical/Dictionary/README#^bulkhead|bulkhead]], concurrency limit, 부하 shedding, 효율적 쿼리를 둔다.

## 6. 장애 감지 전략

[[03_Resources/Technical/Dictionary/README#^red-method|RED]]/[[03_Resources/Technical/Dictionary/README#^use-method|USE]], pool wait/active, queue age/depth, [[03_Resources/Technical/Dictionary/README#^gc|GC]] pause, throttle과 거부 수를 감지한다.

## 7. 장애 대응 및 복구 전략

저가치 트래픽을 제한하고 병목을 회복한 뒤 점진적으로 큐를 소비한다. [[03_Resources/Technical/Dictionary/README#^dlq|DLQ]]/대기 작업 영향도 확인한다.

## 8. 해결 전략의 한계 및 Trade-off

거부는 사용자 오류로 보이고 용량 여유는 비용을 낸다. 수평확장은 공유 [[03_Resources/Technical/Dictionary/README#^db|DB]]를 더 [[03_Resources/Technical/Dictionary/README#^saturation|포화]]시킬 수 있다.

## 9. 다른 실패 시나리오와의 복합 발생

지연 및 장애 시나리오가 자원 점유를 늘리고 재시도는 [[03_Resources/Technical/Dictionary/README#^saturation|포화]] 악화를 가속한다.

## 10. 재현 및 검증 방법

부하 ramp와 느린 의존성 주입으로 knee point를 찾고 풀/큐 한계와 회복 동작을 검증한다.

## 11. 설계 체크리스트

- [ ] 시작 조건과 영향 받는 요청·데이터 범위를 명시했는가?
- [ ] 실패 감지와 사용자 영향 지표를 연결했는가?
- [ ] 자동 재시도·복구가 중복이나 부하 증폭을 만들지 않는가?
- [ ] 복구 후 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]·재처리·정상화 기준이 있는가?
- [ ] 이 실패가 다른 실패와 결합할 때의 순서를 검토했는가?

## 사고 훈련

[[03_Resources/Technical/Dictionary/README#^spring-boot|Spring Boot]] 주문 서비스는 [[03_Resources/Technical/Dictionary/README#^mysql|MySQL]]과 [[03_Resources/Technical/Dictionary/README#^redis|Redis]]를 사용하고 주문 이벤트를 [[03_Resources/Technical/Dictionary/README#^kafka|Kafka]]로 전달한다. 대규모 할인 배포 직후 [[03_Resources/Technical/Dictionary/README#^db|DB]] 연결 지연이 커지고 일부 클라이언트는 [[03_Resources/Technical/Dictionary/README#^timeout|timeout]] 후 같은 주문을 재전송한다. 아래 질문에 근거를 들어 답하라.

- **Why:** 어떤 경계와 가정 때문에 첫 실패가 일어났는가?
- **Mechanism:** [[03_Resources/Technical/Dictionary/README#^timeout|timeout]], 재시도, 풀 점유, 이벤트 발행은 어떤 순서로 상호작용하는가?
- **Limitation:** 예방책은 어느 부하·장애 조건에서 한계에 이르는가?
- **Alternative:** sync 처리, 큐잉, 제한 모드 중 어떤 대안을 고려할 수 있는가?
- **Trade-off:** 응답 지연·중복 위험·비용·운영 복잡도 사이에서 무엇을 택하는가?
- **Counterexample:** 재시도를 제거하거나 [[03_Resources/Technical/Dictionary/README#^db|DB]] 용량을 늘리는 판단이 오히려 틀릴 조건은?
- **Verification:** 장애 주입, [[03_Resources/Technical/Dictionary/README#^invariant|불변식]], [[03_Resources/Technical/Dictionary/README#^sli|SLI]]와 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]로 어떤 증거를 얻을 것인가?

관련 품질 속성: [확장성](../Architecture%20Quality%20Attributes/Scalability.md), [신뢰성](../Architecture%20Quality%20Attributes/Reliability.md), [장애 내성](../Architecture%20Quality%20Attributes/Fault%20Tolerance.md), [복구 가능성](../Architecture%20Quality%20Attributes/Recoverability.md).
