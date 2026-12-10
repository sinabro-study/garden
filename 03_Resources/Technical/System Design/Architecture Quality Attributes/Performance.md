# Performance (성능)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

요청을 처리하는 속도와 처리량을 목표 부하에서 유지하는 능력. 평균만으로 꼬리 지연을 가리면 안 된다.

## 2. 주요 측정 지표

[[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p50]]/[[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p95]]/[[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p99]], 처리량, 오류율, [[03_Resources/Technical/Dictionary/README#^saturation|포화]]도, 리소스 사용량. [[03_Resources/Technical/Dictionary/README#^sli|SLI]]의 요청 집합과 측정 창을 고정한다.

## 3. 내부 동작 원리

대기열과 자원 경쟁은 부하가 용량에 가까워질수록 대기시간을 비선형으로 키운다. 동기 [[03_Resources/Technical/Dictionary/README#^fan-out|fan-out]]은 느린 하위 서비스의 꼬리 지연을 전체 요청에 전달한다.

## 4. 설계 전략과 대안

쿼리 계획·인덱스, 캐시, 배치, 비동기 처리, 제한 시간, 동시성 제한을 병목 증거에 따라 적용한다.

## 5. 기술적 한계 및 Trade-off

캐시 적중률은 정확성·무효화 복잡도를, 큰 배치는 메모리·락 보유시간을, 병렬화는 자원 경쟁을 늘릴 수 있다.

## 6. 다른 품질 속성과의 관계 및 충돌

비용·일관성·유지보수성과 연결된다. 더 낮은 지연을 위한 복제/캐시는 비용과 데이터 신선도를 바꾼다.

## 7. 실무 적용 사례

큰 주문의 반복 조회에서 쿼리 수와 [[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p95]]를 먼저 계측하고, 개선 전후 동일 요청군·데이터 분포인지 확인한다.

## 8. 검증 방법

프로파일링과 부하 시험, [[03_Resources/Technical/Dictionary/README#^flame-graph|flame graph]]/쿼리 계획, 분산 추적을 사용한다. 수치는 환경과 워크로드가 검증된 경우만 실측으로 기록한다.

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
