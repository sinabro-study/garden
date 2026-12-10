# Concurrency: 동시성
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

여러 요청/[[03_Resources/Technical/Dictionary/README#^consumer|consumer]]가 같은 상태를 겹치는 시간에 읽고 수정하는 조건.

## 2. 구체적인 실패 시나리오

재고 1개를 두 [[03_Resources/Technical/Dictionary/README#^transaction|트랜잭션]]이 각각 읽어 1개 차감 가능한 것으로 판단한다. 두 커밋 모두 성공하면 재고가 음수가 되거나 초과 판매된다.

## 3. 근본 원인 및 발생 메커니즘

읽기-수정-쓰기 분리, [[03_Resources/Technical/Dictionary/README#^transaction|트랜잭션]] 범위 밖 검사, [[03_Resources/Technical/Dictionary/README#^isolation-level|격리수준]] 오해, 분산 락 [[03_Resources/Technical/Dictionary/README#^lease|lease]] 만료 후 구 주체 지속 실행.

## 4. 시스템 및 비즈니스 영향

금전·재고 [[03_Resources/Technical/Dictionary/README#^invariant|불변식]] 위반, [[03_Resources/Technical/Dictionary/README#^lost-update|Lost Update]], 교착, 지연 급증이 생긴다.

## 5. 사전 예방 전략

[[03_Resources/Technical/Dictionary/README#^db|DB]] 제약/원자 update, version 기반 [[03_Resources/Technical/Dictionary/README#^optimistic-lock|optimistic lock]], 필요 시 [[03_Resources/Technical/Dictionary/README#^pessimistic-lock|행 잠금]], 일관된 lock 순서, 짧은 [[03_Resources/Technical/Dictionary/README#^transaction|트랜잭션]]을 고른다.

## 6. 장애 감지 전략

충돌/재시도율, [[03_Resources/Technical/Dictionary/README#^deadlock|deadlock]], 잠금 대기, [[03_Resources/Technical/Dictionary/README#^invariant|불변식]] 위반을 본다.

## 7. 장애 대응 및 복구 전략

충돌 요청을 안전하게 재시도하거나 사용자에게 명확히 실패시키고 [[03_Resources/Technical/Dictionary/README#^invariant|불변식]] 기준 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]·보정한다.

## 8. 해결 전략의 한계 및 Trade-off

락은 처리량과 [[03_Resources/Technical/Dictionary/README#^availability|가용성]]을 낮추고 optimistic 재시도는 hot row에서 폭증한다. 애플리케이션 검사만으로 경쟁을 차단하지 못한다.

## 9. 다른 실패 시나리오와의 복합 발생

중복 요청, 늦은 재시도, 복구 중 writer 전환이 경쟁을 늘린다.

## 10. 재현 및 검증 방법

동시 barrier로 경합 테스트하고 [[03_Resources/Technical/Dictionary/README#^db|DB]] [[03_Resources/Technical/Dictionary/README#^isolation-level|격리수준]]·제약·최종 원장 상태를 확인한다. 관련 [Lock](../../../../04_Archive/면접%20준비/04_단원_04_Lock.md), [MVCC](../../../../04_Archive/면접%20준비/03_단원_03_MVCC.md) 자료 참조.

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
