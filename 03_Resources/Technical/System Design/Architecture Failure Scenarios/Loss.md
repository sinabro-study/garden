# Loss: 유실
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

요청/응답/이벤트가 승인됐다고 여겨졌지만 영속화·전달·소비 전에 사라지거나 영구 실패로 격리되는 조건.

## 2. 구체적인 실패 시나리오

[[03_Resources/Technical/Dictionary/README#^db|DB]] commit 직후 [[03_Resources/Technical/Dictionary/README#^kafka|Kafka]] publish 전 프로세스가 죽는다. 또는 [[03_Resources/Technical/Dictionary/README#^consumer|consumer]]가 메시지를 [[03_Resources/Technical/Dictionary/README#^ack|ack]]한 뒤 [[03_Resources/Technical/Dictionary/README#^db|DB]] [[03_Resources/Technical/Dictionary/README#^transaction|트랜잭션]]이 실패한다.

## 3. 근본 원인 및 발생 메커니즘

[[03_Resources/Technical/Dictionary/README#^dual-write|dual write]], [[03_Resources/Technical/Dictionary/README#^ack|ack]] 시점 오류, 메모리 큐, 만료·[[03_Resources/Technical/Dictionary/README#^dlq|DLQ]] 무관심, [[03_Resources/Technical/Dictionary/README#^offset|offset]]과 [[03_Resources/Technical/Dictionary/README#^db|DB]] commit 원자성 착각.

## 4. 시스템 및 비즈니스 영향

주문은 생성됐지만 출고가 시작되지 않는 등 시스템 간 상태가 갈라지고 고객이 알지 못하는 미완료 작업이 쌓인다.

## 5. 사전 예방 전략

transactional [[03_Resources/Technical/Dictionary/README#^outbox-pattern|outbox]], [[03_Resources/Technical/Dictionary/README#^ack|ack]]-after-commit, durable queue, 재시도/[[03_Resources/Technical/Dictionary/README#^dlq|DLQ]]와 재처리 절차, 주기적 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]를 쓴다.

## 6. 장애 감지 전략

[[03_Resources/Technical/Dictionary/README#^outbox-pattern|outbox]] 미발행 age, 메시지 수 대비 업무 건수, [[03_Resources/Technical/Dictionary/README#^dlq|DLQ]] 증가, end-to-end 처리 누락을 알린다.

## 7. 장애 대응 및 복구 전략

누락 식별 후 안전한 재처리, 중복 억제, 원장 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]로 복구한다. [Outbox·Saga](../../../../04_Archive/면접%20준비/11_단원_11_Outbox_Saga.md) 참조.

## 8. 해결 전략의 한계 및 Trade-off

내구성 옵션 비용과 지연, [[03_Resources/Technical/Dictionary/README#^dlq|DLQ]]는 자동 해결이 아니라 수동 큐가 될 수 있다.

## 9. 다른 실패 시나리오와의 복합 발생

중복과 순서가 함께 생길 수 있고 장기 지연은 [[03_Resources/Technical/Dictionary/README#^ttl|TTL]] 만료·보상 불가로 번진다.

## 10. 재현 및 검증 방법

commit/[[03_Resources/Technical/Dictionary/README#^ack|ack]] 각 경계에서 프로세스 종료를 주입하고 원장과 소비 결과가 결국 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]되는지 확인한다.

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
