# Maintainability (유지보수성)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

요구사항·조직·기술 변화에 안전하게 수정하고 배포할 수 있는 능력.

## 2. 주요 측정 지표

변경 리드타임, 실패 배포율, 변경 실패 복구 시간, 모듈 간 결합도, 결함 유출률.

## 3. 내부 동작 원리

강한 결합은 한 영역 변경을 여러 모듈·팀의 동시 조정으로 확장한다. 추상화가 실제 변화 경계와 맞지 않으면 간접 계층만 늘어난다.

## 4. 설계 전략과 대안

모듈 경계, 명시적 계약, 자동화된 검증, 점진적 마이그레이션, [[03_Resources/Technical/Dictionary/README#^adr|ADR]], 관측 가능한 배포를 선택한다.

## 5. 기술적 한계 및 Trade-off

과도한 일반화와 마이크로서비스 분리는 이동 부품·네트워크 계약·운영 부담을 늘린다.

## 6. 다른 품질 속성과의 관계 및 충돌

확장성·비용·성능과 충돌한다. 유연성은 초기 개발시간과 런타임 hop 비용을 요구할 수 있다.

## 7. 실무 적용 사례

단일 Spring 서비스에서 도메인 모듈 경계를 먼저 세우고 독립 배포 필요와 팀 소유권이 생길 때 분리 여부를 판단한다.

## 8. 검증 방법

변경 시 영향 모듈, 계약 테스트, [[03_Resources/Technical/Dictionary/README#^rollback|롤백]] 경로와 배포 리드타임을 리뷰한다.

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
