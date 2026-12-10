# Scalability (확장성)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

부하 증가에도 처리량과 사용자 경험을 목표 범위에 유지하는 능력.

## 2. 주요 측정 지표

요청량·동시성·데이터량을 분리하고 처리량, [[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p95]]/[[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p99]] 지연, 비용/요청, 큐 대기시간을 부하 구간별로 잰다.

## 3. 내부 동작 원리

[[03_Resources/Technical/Dictionary/README#^cpu|CPU]] 증가가 선형으로 처리량을 늘리지 않는 이유는 [[03_Resources/Technical/Dictionary/README#^db|DB]] lock, [[03_Resources/Technical/Dictionary/README#^connection-pool|connection pool]], [[03_Resources/Technical/Dictionary/README#^hot-key|hot key]] 같은 공유 병목 때문이다. Spring 인스턴스만 늘리면 [[03_Resources/Technical/Dictionary/README#^mysql|MySQL]] 최대 연결 수나 [[03_Resources/Technical/Dictionary/README#^redis|Redis]] 단일 키가 먼저 한계에 도달할 수 있다.

## 4. 설계 전략과 대안

[[03_Resources/Technical/Dictionary/README#^scale-up|수직 확장]]은 단순하지만 상한·단일 장애점이 남는다. [[03_Resources/Technical/Dictionary/README#^scale-out|수평 확장]]은 [[03_Resources/Technical/Dictionary/README#^stateless|stateless]] 처리, [[03_Resources/Technical/Dictionary/README#^sharding|샤딩]], 비동기 큐, 캐시를 조합한다. 읽기 복제본은 읽기 확장에 유효하지만 복제 지연과 쓰기 병목을 해결하지 않는다.

## 5. 기술적 한계 및 Trade-off

[[03_Resources/Technical/Dictionary/README#^sharding|샤딩]]은 운영·쿼리·재분배 복잡도를 키우고 캐시는 무효화와 일관성 비용을 만든다. [[03_Resources/Technical/Dictionary/README#^autoscaling|자동 확장]]은 초기화 시간과 비용 급증을 동반한다.

## 6. 다른 품질 속성과의 관계 및 충돌

[[03_Resources/Technical/Dictionary/README#^availability|가용성]]·비용·일관성과 연결된다. 중복 용량은 장애 여유를 주지만 비용을 높이며, 비동기화는 처리량을 높이는 대신 가시 지연을 허용한다.

## 7. 실무 적용 사례

주문 조회 폭증이면 먼저 읽기 패턴과 인덱스, 캐시 적중률을 확인한다. 쓰기 핫스팟이면 키 분산 또는 도메인 분할을 검토한다.

## 8. 검증 방법

대표 부하와 급증/장시간 부하를 구분해 부하 시험하고, 한계점에서 큐 길이·[[03_Resources/Technical/Dictionary/README#^db|DB]] 대기·오류율을 관측한다.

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
