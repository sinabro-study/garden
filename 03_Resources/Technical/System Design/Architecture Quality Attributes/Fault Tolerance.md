# Fault Tolerance (장애 내성)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

일부 구성 요소의 오류가 전체 시스템의 연쇄 실패로 번지지 않도록 격리하고 제한하는 능력.

## 2. 주요 측정 지표

실패 격리 범위, [[03_Resources/Technical/Dictionary/README#^bulkhead|bulkhead]]별 [[03_Resources/Technical/Dictionary/README#^saturation|포화]]도, [[03_Resources/Technical/Dictionary/README#^timeout|timeout]] 비율, 재시도율, 장애 전파 범위.

## 3. 내부 동작 원리

느린 의존성에 요청을 계속 보내면 호출 스레드와 [[03_Resources/Technical/Dictionary/README#^connection-pool|연결 풀]]이 고갈된다. 재시도는 원 부하를 증폭해 회복 중인 서비스에 부하를 더한다.

## 4. 설계 전략과 대안

[[03_Resources/Technical/Dictionary/README#^deadline|deadline]] 기반 [[03_Resources/Technical/Dictionary/README#^timeout|timeout]], 제한된 지수 [[03_Resources/Technical/Dictionary/README#^backoff|backoff]]+[[03_Resources/Technical/Dictionary/README#^jitter|jitter]], [[03_Resources/Technical/Dictionary/README#^circuit-breaker|circuit breaker]], [[03_Resources/Technical/Dictionary/README#^bulkhead|bulkhead]], rate limit, 큐 격리와 [[03_Resources/Technical/Dictionary/README#^fallback|fallback]]을 적용한다.

## 5. 기술적 한계 및 Trade-off

차단기는 오탐/회복 감지 지연이 있고 [[03_Resources/Technical/Dictionary/README#^fallback|fallback]]은 오래되거나 불완전한 데이터를 반환할 수 있다. [[03_Resources/Technical/Dictionary/README#^retry-budget|retry budget]] 없이 재시도하면 증폭기다.

## 6. 다른 품질 속성과의 관계 및 충돌

[[03_Resources/Technical/Dictionary/README#^availability|가용성]]·성능과 연관된다. 실패를 빠르게 반환하면 자원은 보호하지만 일시적 실패도 노출한다.

## 7. 실무 적용 사례

추천 서비스 실패가 체크아웃 [[03_Resources/Technical/Dictionary/README#^thread-pool|thread pool]]을 잠식하지 않도록 별도 풀과 제한 시간으로 격리한다.

## 8. 검증 방법

지연·오류 주입으로 thread/connection 고갈과 차단기 전이, 복구를 확인한다.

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
