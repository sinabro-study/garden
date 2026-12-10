# Recoverability (복구 가능성)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

장애나 데이터 손상 뒤 서비스와 데이터를 정해진 시간·시점까지 복원하는 능력.

## 2. 주요 측정 지표

[[03_Resources/Technical/Dictionary/README#^rto|RTO]], [[03_Resources/Technical/Dictionary/README#^rpo|RPO]], 복구 성공률, 백업 복원 시간, 복구 뒤 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]] 불일치 수. [[03_Resources/Technical/Dictionary/README#^rto|RTO]]/[[03_Resources/Technical/Dictionary/README#^rpo|RPO]]는 목표와 실제 훈련값을 구별한다.

## 3. 내부 동작 원리

백업 성공은 복원 가능성을 증명하지 않는다. 로그·키·스키마·의존 서비스가 빠지거나 손상된 데이터가 복제되면 복구 시점 선택이 중요하다.

## 4. 설계 전략과 대안

백업과 [[03_Resources/Technical/Dictionary/README#^pitr|PITR]], 다중 [[03_Resources/Technical/Dictionary/README#^az|AZ]]/리전 전략, 불변 백업, [[03_Resources/Technical/Dictionary/README#^runbook|runbook]], 데이터 재구축과 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]], 정기 복원 훈련을 결합한다.

## 5. 기술적 한계 및 Trade-off

복제는 삭제·암호화 사고도 복제한다. 낮은 [[03_Resources/Technical/Dictionary/README#^rpo|RPO]]/[[03_Resources/Technical/Dictionary/README#^rto|RTO]]는 비용과 운영 복잡도를 크게 올린다.

## 6. 다른 품질 속성과의 관계 및 충돌

[[03_Resources/Technical/Dictionary/README#^availability|가용성]]과 비용의 절충이다. warm standby 비용과 장애시 복구 지연을 비교한다.

## 7. 실무 적용 사례

주문 [[03_Resources/Technical/Dictionary/README#^db|DB]]를 [[03_Resources/Technical/Dictionary/README#^pitr|PITR]] 복구하고 메시지 소비 [[03_Resources/Technical/Dictionary/README#^offset|offset]]/외부 결제 상태를 어떻게 조정할지 [[03_Resources/Technical/Dictionary/README#^runbook|runbook]]에 포함한다.

## 8. 검증 방법

격리된 환경에서 실제 복원, 애플리케이션 기동, 데이터 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]], [[03_Resources/Technical/Dictionary/README#^rto|RTO]]/[[03_Resources/Technical/Dictionary/README#^rpo|RPO]] 측정을 수행한다.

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
