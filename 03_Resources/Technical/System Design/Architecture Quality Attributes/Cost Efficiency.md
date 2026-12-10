# Cost Efficiency (비용 효율성)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

정해진 품질과 위험 수준을 유지하면서 비용 대비 가치가 충분한 상태. 최저 비용과 같지 않다.

## 2. 주요 측정 지표

비용/성공 요청, 비용/주문, 유휴 용량, 저장·전송 비용, 인시던트 비용.

## 3. 내부 동작 원리

자원 사용률만 높이면 피크 여유와 장애 내성이 줄어들 수 있다. 분산 시스템의 호출·저장·관측 비용은 사용량에 따라 증가한다.

## 4. 설계 전략과 대안

태깅과 [[03_Resources/Technical/Dictionary/README#^unit-economics|unit economics]], [[03_Resources/Technical/Dictionary/README#^autoscaling|autoscaling]], 예약/[[03_Resources/Technical/Dictionary/README#^spot|spot]] 혼합, 저장 수명주기, 비용 한도와 알림, 용량 계획을 사용한다.

## 5. 기술적 한계 및 Trade-off

절감이 백업·중복 용량·관측을 약화하면 사고 비용이 커질 수 있다. 유휴 최소화는 급증 대응 지연을 키운다.

## 6. 다른 품질 속성과의 관계 및 충돌

[[03_Resources/Technical/Dictionary/README#^availability|가용성]]·성능·복구성의 목표를 비용과 함께 최적화한다.

## 7. 실무 적용 사례

이벤트 [[03_Resources/Technical/Dictionary/README#^consumer|소비자]] [[03_Resources/Technical/Dictionary/README#^scale-to-zero|scale-to-zero]]가 허용되는지, 재기동 지연이 처리 지연 목표를 위반하는지 계산한다.

## 8. 검증 방법

워크로드별 비용과 품질 지표를 함께 추적하고 피크·장애 모드 비용을 시험한다.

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
