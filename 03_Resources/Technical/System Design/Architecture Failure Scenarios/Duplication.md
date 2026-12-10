# Duplication: 중복
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

클라이언트 재시도, at-least-once 전달, [[03_Resources/Technical/Dictionary/README#^timeout|timeout]] 이후 결과 불명확성으로 같은 논리 요청이 다시 실행되는 조건.

## 2. 구체적인 실패 시나리오

결제가 성공했지만 응답 유실로 클라이언트가 재요청한다. 서버는 첫 요청 결과를 모른 채 두 번째 결제를 만든다.

## 3. 근본 원인 및 발생 메커니즘

비[[03_Resources/Technical/Dictionary/README#^idempotency|멱등]] [[03_Resources/Technical/Dictionary/README#^api|API]], 처리 결과 저장과 [[03_Resources/Technical/Dictionary/README#^side-effect|부작용]] 분리, [[03_Resources/Technical/Dictionary/README#^idempotency-key|idempotency key]] 범위/[[03_Resources/Technical/Dictionary/README#^ttl|TTL]] 오류, 동시 키 경쟁.

## 4. 시스템 및 비즈니스 영향

중복 과금·재고 차감·알림, 원장 불일치와 수동 환불이 발생한다.

## 5. 사전 예방 전략

요청 키와 payload hash를 저장하고 unique 제약으로 경쟁을 막는다. 결과를 재사용하며 외부 [[03_Resources/Technical/Dictionary/README#^side-effect|부작용]]에는 provider [[03_Resources/Technical/Dictionary/README#^idempotency|idempotency]] 또는 [[03_Resources/Technical/Dictionary/README#^outbox-pattern|outbox]]를 고려한다.

## 6. 장애 감지 전략

키 충돌·중복 억제 건수, 재시도 원인, 중복 원장 탐지, key 보존 상태를 본다.

## 7. 장애 대응 및 복구 전략

중복 ledger를 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]해 보정하고 재처리는 같은 키/업무 식별자로 수행한다. 외부 [[03_Resources/Technical/Dictionary/README#^side-effect|부작용]] 취소 가능 여부를 분리한다.

## 8. 해결 전략의 한계 및 Trade-off

키 [[03_Resources/Technical/Dictionary/README#^ttl|TTL]]이 너무 짧으면 중복이 다시 열리고 길면 저장/개인정보 비용이 든다. 임의의 exactly-once 약속은 경계 밖을 보장하지 않는다.

## 9. 다른 실패 시나리오와의 복합 발생

동시성은 같은 키의 원자성 문제를, loss는 결과 불명확 후 중복 재시도를, recovery는 재생 중 중복을 유발한다.

## 10. 재현 및 검증 방법

응답 전/후 프로세스를 강제 종료하고 같은 키를 직렬·동시 재전송해 [[03_Resources/Technical/Dictionary/README#^side-effect|side effect]]가 한 번만 발생하는지 검증한다. [멱등성](../../../../04_Archive/면접%20준비/10_단원_10_멱등성.md) 참조.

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
