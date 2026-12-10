# Security (보안)
> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.


## 1. 개념 및 목적

기밀성·무결성·[[03_Resources/Technical/Dictionary/README#^availability|가용성]]을 위협으로부터 보호하고 권한 있는 주체의 행위를 검증하는 능력.

## 2. 주요 측정 지표

권한 과다 수, 취약점 해결 시간, 비밀 노출, 감사 이벤트 커버리지, 탐지·차단 시간.

## 3. 내부 동작 원리

과도한 권한과 신뢰 경계 혼동은 침해의 [[03_Resources/Technical/Dictionary/README#^blast-radius|영향 범위]]를 넓힌다. 비밀이 로그·trace·백업에 복제될 수도 있다.

## 4. 설계 전략과 대안

최소 권한 [[03_Resources/Technical/Dictionary/README#^iam|IAM]], 인증/인가 분리, [[03_Resources/Technical/Dictionary/README#^tls|TLS]]/암호화, secret manager, 입력 검증, 감사 로그, 패치와 [[03_Resources/Technical/Dictionary/README#^threat-modeling|threat modeling]].

## 5. 기술적 한계 및 Trade-off

암호화는 키 관리 실패를 해결하지 않고 보안 통제는 지연·운영·복구 접근성을 제한할 수 있다.

## 6. 다른 품질 속성과의 관계 및 충돌

[[03_Resources/Technical/Dictionary/README#^availability|가용성]]·복구성과 충돌할 수 있다. 권한 축소는 복구 자동화도 막지 않도록 검증한다.

## 7. 실무 적용 사례

Spring [[03_Resources/Technical/Dictionary/README#^api|API]]에서 사용자·[[03_Resources/Technical/Dictionary/README#^tenant|tenant]] scope를 데이터 조회 조건에 강제하고 배치 계정은 필요한 테이블/행위만 허용한다.

## 8. 검증 방법

위협 모델, 권한 테스트, secret scan, 침투/복구 훈련으로 예방과 탐지를 함께 검증한다.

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
