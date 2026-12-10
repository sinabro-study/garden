# Ordering: 순서
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

요청·이벤트의 생성 순서와 처리/관찰 순서가 달라지는 조건.

## 2. 구체적인 실패 시나리오

주문 상태 v2 이벤트가 먼저 처리된 뒤 지연된 v1 이벤트가 도착해 상태를 이전 값으로 되돌린다. 재시도와 [[03_Resources/Technical/Dictionary/README#^partition|파티션]] 변경도 순서를 바꿀 수 있다.

## 3. 근본 원인 및 발생 메커니즘

병렬 [[03_Resources/Technical/Dictionary/README#^consumer|consumer]], 서로 다른 [[03_Resources/Technical/Dictionary/README#^partition-key|파티션 키]], 재전송, 시계 기반 timestamp 비교, 여러 [[03_Resources/Technical/Dictionary/README#^producer|producer]].

## 4. 시스템 및 비즈니스 영향

상태 역전, 잘못된 알림·정산, 후속 작업의 잘못된 실행이 발생한다.

## 5. 사전 예방 전략

순서가 필요한 [[03_Resources/Technical/Dictionary/README#^aggregate|aggregate key]]로 파티셔닝, sequence/version 검증, 상태 전이 조건, 이벤트 시간과 처리 시간 구분.

## 6. 장애 감지 전략

[[03_Resources/Technical/Dictionary/README#^consumer-lag|partition별 lag]], 버전 거부·역전 건수, 이벤트 생성-처리 지연을 관측한다.

## 7. 장애 대응 및 복구 전략

오래된 이벤트 격리, 재생 시 version 검증, 원장/상태 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]] 후 재처리한다.

## 8. 해결 전략의 한계 및 Trade-off

같은 [[03_Resources/Technical/Dictionary/README#^partition|파티션]]은 병렬성을 줄이고 [[03_Resources/Technical/Dictionary/README#^key-skew|key skew]]를 만들 수 있다. 전역 순서는 높은 비용을 들여도 처리량을 제한한다.

## 9. 다른 실패 시나리오와의 복합 발생

중복 이벤트는 순서 보장을 우회하며 복구/재생 시 오래된 이벤트가 더 자주 나타난다.

## 10. 재현 및 검증 방법

순서 뒤바꿈과 [[03_Resources/Technical/Dictionary/README#^consumer|consumer]] 재시작, [[03_Resources/Technical/Dictionary/README#^partition|partition]] 재배치를 주입하고 [[03_Resources/Technical/Dictionary/README#^aggregate|aggregate]] [[03_Resources/Technical/Dictionary/README#^invariant|불변식]] 및 최종 상태를 검사한다.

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
