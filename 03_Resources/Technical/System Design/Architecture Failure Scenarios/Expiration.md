# Expiration: 만료
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

[[03_Resources/Technical/Dictionary/README#^ttl|TTL]]·[[03_Resources/Technical/Dictionary/README#^lease|lease]]·인증서·세션·캐시가 만료되거나 만료 경계에서 대량 갱신이 일어나는 조건.

## 2. 구체적인 실패 시나리오

인기 [[03_Resources/Technical/Dictionary/README#^redis|Redis]] 키가 동시 만료돼 모든 [[03_Resources/Technical/Dictionary/README#^pod|Pod]]가 [[03_Resources/Technical/Dictionary/README#^mysql|MySQL]]으로 조회한다. 분산 락 [[03_Resources/Technical/Dictionary/README#^lease|lease]]는 만료됐으나 기존 작업은 살아 있어 두 소유자가 쓰기 경쟁을 한다.

## 3. 근본 원인 및 발생 메커니즘

동일 [[03_Resources/Technical/Dictionary/README#^ttl|TTL]], 만료 [[03_Resources/Technical/Dictionary/README#^jitter|jitter]] 부재, 만료 시점과 작업 시간 불일치, 시계 편차, cache miss stampede.

## 4. 시스템 및 비즈니스 영향

[[03_Resources/Technical/Dictionary/README#^db|DB]] 과부하, 지연, 인증 실패, 소유권 중복과 데이터 손상이 발생할 수 있다.

## 5. 사전 예방 전략

[[03_Resources/Technical/Dictionary/README#^ttl|TTL]] 분산, [[03_Resources/Technical/Dictionary/README#^request-coalescing|request coalescing]], [[03_Resources/Technical/Dictionary/README#^stale-while-revalidate|stale-while-revalidate]], 사전 갱신, [[03_Resources/Technical/Dictionary/README#^lease|lease]] [[03_Resources/Technical/Dictionary/README#^fencing-token|fencing token]], 시계 동기화를 적용한다.

## 6. 장애 감지 전략

cache miss·만료율, 원본 부하, [[03_Resources/Technical/Dictionary/README#^lease|lease]] 갱신 실패, 인증서 만료일을 모니터링한다.

## 7. 장애 대응 및 복구 전략

갱신 유입을 제한하고 안전한 [[03_Resources/Technical/Dictionary/README#^fallback|fallback]]을 제공한다. 만료된 [[03_Resources/Technical/Dictionary/README#^lease|lease]] 소유자의 쓰기는 [[03_Resources/Technical/Dictionary/README#^fencing-token|fencing]]으로 거부하고 필요하면 데이터 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]]한다.

## 8. 해결 전략의 한계 및 Trade-off

stale 값은 업무상 허용되지 않을 수 있으며 락은 중복 [[03_Resources/Technical/Dictionary/README#^side-effect|부작용]]을 완전히 취소하지 않는다.

## 9. 다른 실패 시나리오와의 복합 발생

[[03_Resources/Technical/Dictionary/README#^saturation|포화]]와 지연, 만료 후 동시 재생, 복구 시 대량 cache cold start와 결합된다.

## 10. 재현 및 검증 방법

[[03_Resources/Technical/Dictionary/README#^ttl|TTL]] 경계에서 요청 burst를 발생시키고 [[03_Resources/Technical/Dictionary/README#^db|DB]] 부하·중복 계산·stale 허용 범위를 점검한다.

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
