# Latency: 지연
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

정상보다 긴 응답시간과 느린 의존성으로 [[03_Resources/Technical/Dictionary/README#^deadline|deadline]]을 넘기거나 대기 자원을 점유하는 조건.

## 2. 구체적인 실패 시나리오

요청이 Spring에서 [[03_Resources/Technical/Dictionary/README#^mysql|MySQL]] 조회를 기다리는 동안 호출 스레드와 [[03_Resources/Technical/Dictionary/README#^db|DB]] 커넥션을 붙든다. 클라이언트 [[03_Resources/Technical/Dictionary/README#^timeout|timeout]] 후에도 서버 작업은 계속되어 재시도가 부하를 키운다.

## 3. 근본 원인 및 발생 메커니즘

전체 [[03_Resources/Technical/Dictionary/README#^deadline|deadline]] 부재, 무한/큰 [[03_Resources/Technical/Dictionary/README#^timeout|timeout]], [[03_Resources/Technical/Dictionary/README#^fan-out|fan-out]] 중 가장 느린 의존성, 재시도 [[03_Resources/Technical/Dictionary/README#^backoff|backoff]]·[[03_Resources/Technical/Dictionary/README#^jitter|jitter]] 누락.

## 4. 시스템 및 비즈니스 영향

[[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p99]] 악화, thread/[[03_Resources/Technical/Dictionary/README#^connection-pool|connection pool]] 고갈, 연쇄 장애, 클라이언트의 중복 요청이 발생한다.

## 5. 사전 예방 전략

전파된 [[03_Resources/Technical/Dictionary/README#^deadline|deadline]], 단계별 [[03_Resources/Technical/Dictionary/README#^timeout|timeout]], bounded retry, [[03_Resources/Technical/Dictionary/README#^circuit-breaker|circuit breaker]], [[03_Resources/Technical/Dictionary/README#^bulkhead|bulkhead]], 큐 기반 비동기화를 둔다.

## 6. 장애 감지 전략

지연 분포와 단계별 trace, [[03_Resources/Technical/Dictionary/README#^timeout|timeout]]·재시도·풀 대기 지표, queue age를 관측한다.

## 7. 장애 대응 및 복구 전략

느린 의존성을 격리하고 새 요청을 제한한다. [[03_Resources/Technical/Dictionary/README#^deadline|deadline]] 지난 작업 취소/폐기 여부를 명시하고 회복 뒤 부하를 천천히 복구한다.

## 8. 해결 전략의 한계 및 Trade-off

짧은 [[03_Resources/Technical/Dictionary/README#^timeout|timeout]]은 정상 느린 작업을 실패시키고 차단기는 일시 오류도 가릴 수 있다. 재시도는 [[03_Resources/Technical/Dictionary/README#^idempotency|멱등]] 작업에서만 제한한다.

## 9. 다른 실패 시나리오와의 복합 발생

[[03_Resources/Technical/Dictionary/README#^saturation|포화]] 및 장애 시나리오와 결합돼 자원 고갈을 일으키며, 재시도는 중복·순서 역전을 만든다.

## 10. 재현 및 검증 방법

의존성 응답에 지연을 주입하고 부하를 단계적으로 올려 [[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p99]], 풀 점유, 오류율, 회복시간을 기록한다.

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
