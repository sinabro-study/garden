# Recovery: 복구
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

장애가 끝난 뒤 시스템이 정상 처리로 돌아오고, 대기 작업과 데이터가 올바른 순서·시점으로 수렴하는 조건.

## 2. 구체적인 실패 시나리오

[[03_Resources/Technical/Dictionary/README#^kafka|Kafka]] [[03_Resources/Technical/Dictionary/README#^consumer|consumer]]가 오래 중단됐다 복귀하며 오래된 이벤트를 대량 재생한다. 신규 트래픽과 경쟁해 [[03_Resources/Technical/Dictionary/README#^db|DB]]를 [[03_Resources/Technical/Dictionary/README#^saturation|포화]]시키고 이미 수동 보정된 상태를 덮어쓴다.

## 3. 근본 원인 및 발생 메커니즘

복구 절차의 미검증, 대기열 drain 속도 과대평가, [[03_Resources/Technical/Dictionary/README#^offset|offset]]·복구 시점 불일치, 손상 데이터 복제.

## 4. 시스템 및 비즈니스 영향

복구 후 재장애, 데이터 역전/중복, [[03_Resources/Technical/Dictionary/README#^rto|RTO]] 초과, 수동 대응 부담이 나타난다.

## 5. 사전 예방 전략

복구 모드 분리, replay 속도 제한, version/[[03_Resources/Technical/Dictionary/README#^idempotency|멱등]] 검증, 복원 시점 및 데이터 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]], 점진적 트래픽 복귀를 설계한다.

## 6. 장애 감지 전략

복구 상태, backlog age, 재생 속도, 오류/중복/[[03_Resources/Technical/Dictionary/README#^reconciliation|대사]] 차이를 별도 대시보드에서 본다.

## 7. 장애 대응 및 복구 전략

재생을 제어하고 영향 도메인별 승인/체크포인트를 두며, 정상화 기준을 충족한 뒤 완전 개방한다.

## 8. 해결 전략의 한계 및 Trade-off

느린 복구는 서비스 지연을 연장한다. 수동 게이트는 안전성을 높이는 대신 [[03_Resources/Technical/Dictionary/README#^rto|RTO]]를 늘린다.

## 9. 다른 실패 시나리오와의 복합 발생

loss, ordering, duplication, expiration과 복합된다. 백업 복원 후 외부 시스템 상태가 맞지 않을 수 있다.

## 10. 재현 및 검증 방법

백업 복원과 [[03_Resources/Technical/Dictionary/README#^consumer|consumer]] backlog 재생을 함께 연습하고 기존/신규 이벤트가 [[03_Resources/Technical/Dictionary/README#^invariant|불변식]]을 보존하는지 확인한다. [[03_Resources/Technical/Dictionary/README#^rto|RTO]]/[[03_Resources/Technical/Dictionary/README#^rpo|RPO]] 실측은 [복구 가능성](../Architecture%20Quality%20Attributes/Recoverability.md) 참조.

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
