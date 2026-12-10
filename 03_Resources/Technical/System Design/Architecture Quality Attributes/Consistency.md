# Consistency (일관성)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

여러 읽기/쓰기에서 어떤 데이터 상태를 관찰할 수 있는지에 대한 보장. 시스템마다 [[03_Resources/Technical/Dictionary/README#^linearizability|선형화 가능성]]부터 최종적 수렴까지 선택지가 있다.

## 2. 주요 측정 지표

복제 지연, [[03_Resources/Technical/Dictionary/README#^stale-read|stale read]] 비율, 충돌률, [[03_Resources/Technical/Dictionary/README#^invariant|불변식]] 위반, 수렴 시간. “일관성”을 데이터 항목과 연산별로 정의한다.

## 3. 내부 동작 원리

비동기 복제에서는 쓰기 승인 후 복제본 적용 전 읽기가 과거 값을 볼 수 있다. [[03_Resources/Technical/Dictionary/README#^network-partition|네트워크 분할]] 상황에서는 모든 노드의 최신성·[[03_Resources/Technical/Dictionary/README#^availability|가용성]]을 동시에 보장할 수 없는 제약이 나타난다.

## 4. 설계 전략과 대안

[[03_Resources/Technical/Dictionary/README#^mysql|MySQL]] [[03_Resources/Technical/Dictionary/README#^transaction|트랜잭션]]/[[03_Resources/Technical/Dictionary/README#^isolation-level|격리수준]], 단일 writer, optimistic/[[03_Resources/Technical/Dictionary/README#^pessimistic-lock|pessimistic locking]], version 조건, 읽기 경로 라우팅, 이벤트 기반 수렴을 선택한다.

## 5. 기술적 한계 및 Trade-off

강한 일관성은 네트워크 왕복과 [[03_Resources/Technical/Dictionary/README#^availability|가용성]] 비용을 높인다. [[03_Resources/Technical/Dictionary/README#^eventual-consistency|최종 일관성]]은 사용자 경험·충돌 해결·보상 설계를 요구한다.

## 6. 다른 품질 속성과의 관계 및 충돌

성능과 [[03_Resources/Technical/Dictionary/README#^availability|가용성]]의 선택에 영향을 준다. 캐시는 성능을 높이지만 stale window를 만든다.

## 7. 실무 적용 사례

잔여 수량이 절대 음수가 되면 안 되는 재고 쓰기와, 잠시 늦어도 되는 검색 색인을 다른 일관성으로 설계한다.

## 8. 검증 방법

동시 쓰기, 복제 지연, 장애 전환을 재현하고 [[03_Resources/Technical/Dictionary/README#^invariant|불변식]]·읽기 가시성·수렴 시간을 측정한다.

## 9. 설계 체크리스트

- [ ] 사용자 여정과 목표 부하/데이터 규모를 정의했는가?
- [ ] 지표의 분자·분모·측정 창과 제외 대상을 명시했는가?
- [ ] 정상·피크·장애 상황을 각각 검토했는가?
- [ ] 대안과 운영 비용, 실패 시 동작을 비교했는가?
- [ ] 검증 결과가 목표를 충족하는지 증거를 남겼는가?

## 사고 훈련

다음 상황을 가정해 답을 작성한다. [[03_Resources/Technical/Dictionary/README#^spring-boot|Spring Boot]] 주문 [[03_Resources/Technical/Dictionary/README#^api|API]]가 평소보다 10배의 요청을 받고, [[03_Resources/Technical/Dictionary/README#^mysql|MySQL]] 읽기 복제본 지연이 커지며 [[03_Resources/Technical/Dictionary/README#^redis|Redis]] 캐시 키 일부가 동시에 만료됐다. 팀은 한 달 내 비용을 20% 줄여야 한다. 어떤 데이터와 사용자 작업부터 보호할지 정하고, 다음 질문에 설계 근거를 답하라.

- **Why:** 현상이 나타난 근본 원인은 무엇인가?
- **Mechanism:** 요청 경로 내부에서 어떤 자원 경쟁과 데이터 흐름이 일어나는가?
- **Limitation:** 선택한 대안은 어떤 부하나 장애 조건에서 한계에 이르는가?
- **Alternative:** 다른 설계는 무엇이며 어떤 전제에서 더 적절한가?
- **Trade-off:** 무엇을 얻고 어떤 사용자 경험·비용·복잡도를 감수하는가?
- **Counterexample:** 어떤 실측 결과가 내 판단을 틀렸다고 보여줄 수 있는가?
- **Verification:** 부하·장애 주입과 운영 지표로 어떻게 판단을 검증하는가?

관련 실패 검토: [실패 시나리오 목록](../Architecture%20Failure%20Scenarios/README.md).
