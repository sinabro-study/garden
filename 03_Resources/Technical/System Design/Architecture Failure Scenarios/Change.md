# Change: 변경
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 발생 조건

배포, schema migration, scale out, 설정/인증서 교체, [[03_Resources/Technical/Dictionary/README#^api|API]] 계약 변경으로 실행 중인 구성의 버전과 능력이 달라지는 조건.

## 2. 구체적인 실패 시나리오

새 애플리케이션이 컬럼을 읽기 시작했지만 구버전 Pod가 아직 실행 중이다. destructive migration 또는 메시지 schema 변경으로 롤백도 실패한다.

## 3. 근본 원인 및 발생 메커니즘

원자적 배포 가정, [[03_Resources/Technical/Dictionary/README#^expand-contract-migration|expand-contract]] 미사용, 설정 drift, readiness 미검증, 구/신 producer-consumer 호환성 미확인.

## 4. 시스템 및 비즈니스 영향

배포 중 오류·데이터 손상, 롤백 불가, 일부 사용자만 실패하는 혼합 버전 문제가 생긴다.

## 5. 사전 예방 전략

호환 가능한 expand-migrate-contract, canary/blue-green, feature flag, 자동 롤백 조건, 설정 버전 관리, 계약 테스트를 사용한다.

## 6. 장애 감지 전략

버전별 [[03_Resources/Technical/Dictionary/README#^sli|SLI]], 배포 마커, 오류 변화, schema/consumer lag, flag 상태를 연결한다.

## 7. 장애 대응 및 복구 전략

작은 배치로 점진 배포하고, 데이터 역호환성 여부에 맞는 롤백/roll-forward runbook을 실행한다.

## 8. 해결 전략의 한계 및 Trade-off

feature flag 조합과 구버전 지원은 복잡도를 누적한다. [[03_Resources/Technical/Dictionary/README#^db|DB]] 변경은 코드 롤백만으로 원복되지 않는다.

## 9. 다른 실패 시나리오와의 복합 발생

확장 중 구/신 Pod 혼재는 ordering·consistency를 바꾸고 배포 직후 장애는 recovery 절차를 시험한다.

## 10. 재현 및 검증 방법

구/신 버전 동시 실행, scale out 중 설정 적용, migration 중 재시작을 재현하고 rollback 및 데이터 호환을 검증한다.

## 11. 설계 체크리스트

- [ ] 시작 조건과 영향 받는 요청·데이터 범위를 명시했는가?
- [ ] 실패 감지와 사용자 영향 지표를 연결했는가?
- [ ] 자동 재시도·복구가 중복이나 부하 증폭을 만들지 않는가?
- [ ] 복구 후 대사·재처리·정상화 기준이 있는가?
- [ ] 이 실패가 다른 실패와 결합할 때의 순서를 검토했는가?

## 사고 훈련

Spring Boot 주문 서비스는 MySQL과 Redis를 사용하고 주문 이벤트를 Kafka로 전달한다. 대규모 할인 배포 직후 [[03_Resources/Technical/Dictionary/README#^db|DB]] 연결 지연이 커지고 일부 클라이언트는 timeout 후 같은 주문을 재전송한다. 아래 질문에 근거를 들어 답하라.

- **Why:** 어떤 경계와 가정 때문에 첫 실패가 일어났는가?
- **Mechanism:** timeout, 재시도, 풀 점유, 이벤트 발행은 어떤 순서로 상호작용하는가?
- **Limitation:** 예방책은 어느 부하·장애 조건에서 한계에 이르는가?
- **Alternative:** sync 처리, 큐잉, 제한 모드 중 어떤 대안을 고려할 수 있는가?
- **Trade-off:** 응답 지연·중복 위험·비용·운영 복잡도 사이에서 무엇을 택하는가?
- **Counterexample:** 재시도를 제거하거나 [[03_Resources/Technical/Dictionary/README#^db|DB]] 용량을 늘리는 판단이 오히려 틀릴 조건은?
- **Verification:** 장애 주입, 불변식, [[03_Resources/Technical/Dictionary/README#^sli|SLI]]와 대사로 어떤 증거를 얻을 것인가?

관련 품질 속성: [확장성](../Architecture%20Quality%20Attributes/Scalability.md), [신뢰성](../Architecture%20Quality%20Attributes/Reliability.md), [장애 내성](../Architecture%20Quality%20Attributes/Fault%20Tolerance.md), [복구 가능성](../Architecture%20Quality%20Attributes/Recoverability.md).
