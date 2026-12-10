# Availability (가용성)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

필요한 시점에 사용자가 기능을 이용할 수 있는 정도. 구성 요소의 생존이 아니라 핵심 사용자 여정의 성공으로 정의한다.

## 2. 주요 측정 지표

성공 요청/유효 요청, 가용 시간, 오류 예산 소진율, [[03_Resources/Technical/Dictionary/README#^mttr|MTTR]]. 99.9%는 측정 창과 제외 요청이 정의돼야 의미가 있다.

## 3. 내부 동작 원리

요청 경로의 필수 구성 요소 중 하나가 실패하면 전체 기능이 실패할 수 있다. 직렬 의존성의 [[03_Resources/Technical/Dictionary/README#^availability|가용성]]은 각 요소 [[03_Resources/Technical/Dictionary/README#^availability|가용성]]이 독립이라는 가정에서 곱으로 감소한다.

## 4. 설계 전략과 대안

다중 [[03_Resources/Technical/Dictionary/README#^az|AZ]], [[03_Resources/Technical/Dictionary/README#^health-check|헬스체크]]와 트래픽 제외, 제한된 기능 모드, 복제와 자동 장애조치. 중요도에 따라 [[03_Resources/Technical/Dictionary/README#^graceful-degradation|graceful degradation]]을 설계한다.

## 5. 기술적 한계 및 Trade-off

중복 구성은 공통 원인 장애, 잘못된 [[03_Resources/Technical/Dictionary/README#^health-check|헬스체크]], 잘못된 데이터 전파를 제거하지 않는다. 장애조치는 데이터 손실·전환 지연을 가질 수 있다.

## 6. 다른 품질 속성과의 관계 및 충돌

[[03_Resources/Technical/Dictionary/README#^reliability|신뢰성]]·복구성·비용과 충돌한다. 동기 검증을 추가하면 오동작은 줄지만 의존성 장애에 더 취약해질 수 있다.

## 7. 실무 적용 사례

결제와 추천은 동일한 [[03_Resources/Technical/Dictionary/README#^availability|가용성]] 목표가 필요하지 않을 수 있다. 핵심 구매는 유지하고 개인화 추천은 생략하는 식으로 기능별 목표를 정한다.

## 8. 검증 방법

사용자 관점 [[03_Resources/Technical/Dictionary/README#^sli|SLI]]와 합성 [[03_Resources/Technical/Dictionary/README#^transaction|트랜잭션]], 장애조치 연습으로 경로 전체를 확인한다. 구성 요소 ping만으로 [[03_Resources/Technical/Dictionary/README#^availability|가용성]]을 주장하지 않는다.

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
