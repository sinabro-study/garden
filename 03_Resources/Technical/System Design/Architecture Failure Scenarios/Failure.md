# Failure: 장애
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

프로세스·노드·[[03_Resources/Technical/Dictionary/README#^az|AZ]]·외부 서비스 또는 담당 구성 요소가 비정상 종료되거나 응답하지 않는 조건. 배포 오류와 공통 의존성 장애도 포함한다.

## 2. 구체적인 실패 시나리오

[[03_Resources/Technical/Dictionary/README#^mysql|MySQL]] writer가 끊겼는데 애플리케이션은 기존 커넥션을 재사용한다. [[03_Resources/Technical/Dictionary/README#^readiness|준비 상태]]가 잘못돼 새 [[03_Resources/Technical/Dictionary/README#^pod|Pod]]까지 트래픽을 받고 요청이 실패한다.

## 3. 근본 원인 및 발생 메커니즘

복제본을 독립된 실패 도메인으로 오인하거나 [[03_Resources/Technical/Dictionary/README#^health-check|헬스체크]]가 프로세스 생존만 확인한다. 공통 설정·자격 증명·리전 장애가 중복 구성을 함께 무력화한다.

## 4. 시스템 및 비즈니스 영향

주문·결제 실패, 중복 재시도, 큐 적체, 데이터 손실, 오류 전파와 고객 이탈이 발생할 수 있다.

## 5. 사전 예방 전략

[[03_Resources/Technical/Dictionary/README#^spof|SPOF]] 및 공통 원인 분석, 다중 [[03_Resources/Technical/Dictionary/README#^az|AZ]], 준비/생존 프로브 분리, 연결 재생성·시간제한, 대체 경로, 안전한 제한 모드를 설계한다.

## 6. 장애 감지 전략

synthetic journey, 의존성별 오류/[[03_Resources/Technical/Dictionary/README#^availability|가용성]], 장애조치 이벤트, [[03_Resources/Technical/Dictionary/README#^db|DB]] connection 상태를 알린다. 단순 [[03_Resources/Technical/Dictionary/README#^pod|Pod]] 수는 사용자 영향 지표가 아니다.

## 7. 장애 대응 및 복구 전략

[[03_Resources/Technical/Dictionary/README#^blast-radius|영향 범위]] 제한 후 트래픽 전환, 재시도 폭주 제한, 큐·데이터 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]], 장애 원인 제거 뒤 점진 복귀한다.

## 8. 해결 전략의 한계 및 Trade-off

중복은 공통 원인 장애를 제거하지 않고 자동조치는 데이터 손실을 확대할 수 있다. standby 비용과 수동 판단 지연을 비교한다.

## 9. 다른 실패 시나리오와의 복합 발생

지연이 함께 발생하면 커넥션이 고갈되고, 복구 때 재전송이 중복 처리로 번질 수 있다.

## 10. 재현 및 검증 방법

프로세스 kill, [[03_Resources/Technical/Dictionary/README#^az|AZ]]/네트워크 차단, [[03_Resources/Technical/Dictionary/README#^db|DB]] failover를 각각 재현하고 [[03_Resources/Technical/Dictionary/README#^slo|SLO]]·[[03_Resources/Technical/Dictionary/README#^rto|RTO]]·중복 여부를 확인한다.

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
