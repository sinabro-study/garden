# Reliability (신뢰성)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

시간이 지나도 의도한 결과를 반복해서 정확히 제공하는 성질. 응답이 왔다는 것과 업무가 정확히 끝났다는 것은 다르다.

## 2. 주요 측정 지표

업무 성공률, 데이터 [[03_Resources/Technical/Dictionary/README#^invariant|불변식]] 위반률, 재처리율, 오류율, [[03_Resources/Technical/Dictionary/README#^slo|SLO]]. 비즈니스 결과와 기술 응답을 분리해 측정한다.

## 3. 내부 동작 원리

부분 실패와 재시도는 같은 작업의 중복 실행을 만든다. 메시지 전달 보장만으로 업무 결과의 정확성이 보장되지 않으며 경계는 저장소·외부 시스템을 가로지른다.

## 4. 설계 전략과 대안

[[03_Resources/Technical/Dictionary/README#^db|DB]] 제약조건, [[03_Resources/Technical/Dictionary/README#^transaction|트랜잭션]] 경계, 업무 [[03_Resources/Technical/Dictionary/README#^idempotency|멱등성]], [[03_Resources/Technical/Dictionary/README#^outbox-pattern|Outbox]]/[[03_Resources/Technical/Dictionary/README#^consumer|소비자]] 중복 제거, 재처리와 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]] 작업을 사용한다.

## 5. 기술적 한계 및 Trade-off

“정확히 한 번”은 보통 단일 경계 밖에서 end-to-end 보장이 아니다. 중복 제거 보존 기간, 외부 [[03_Resources/Technical/Dictionary/README#^side-effect|부작용]], 보상 불가능 작업에 한계가 있다.

## 6. 다른 품질 속성과의 관계 및 충돌

[[03_Resources/Technical/Dictionary/README#^availability|가용성]]은 접근 가능성, [[03_Resources/Technical/Dictionary/README#^reliability|신뢰성]]은 결과의 정확성을 포함한다. 강한 검증은 지연과 [[03_Resources/Technical/Dictionary/README#^availability|가용성]]에 비용을 더한다.

## 7. 실무 적용 사례

재고 차감 후 이벤트 발행 실패 때 원장과 downstream을 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]한다. 기존 [[03_Resources/Technical/Dictionary/README#^idempotency|멱등성]]·[[03_Resources/Technical/Dictionary/README#^outbox-pattern|Outbox]] 자료를 참고한다.

## 8. 검증 방법

중복·재시도·프로세스 종료를 주입하고 [[03_Resources/Technical/Dictionary/README#^invariant|불변식]]과 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]] 결과를 검증한다. 성공률 지표의 분모를 고정한다.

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
