# 시스템 설계 검토 체크리스트

품질 목표와 실패 경로를 한 번에 검토하기 위한 문서다. 회의에서는 모든 항목에 막연히 체크하지 말고 핵심 사용자 여정별로 근거, 담당자, 검증 증거를 기록한다. 상세 개념은 [품질 속성 전체 목록](./Architecture%20Quality%20Attributes/README.md), [실패 시나리오 전체 목록](./Architecture%20Failure%20Scenarios/README.md)을 참고한다.

## 1. 요구와 경계

- [ ] 사용자 여정, 핵심 업무 결과, 데이터 [[03_Resources/Technical/Dictionary/README#^invariant|불변식]]이 정의되어 있는가?
- [ ] 요청량·동시 사용자·데이터 증가·피크와 성장 가정을 구분했는가?
- [ ] 신뢰 경계, 외부 의존성, 데이터 소유자와 장애 도메인을 표시했는가?
- [ ] 필수/선택 기능과 열화 시 제공할 기능을 구분했는가?

## 2. 품질 목표

| 속성 | 목표/[[03_Resources/Technical/Dictionary/README#^sli\|SLI]] | 검증 증거 | 책임자/기한 |
|---|---|---|---|
| 확장성·성능 |  |  |  |
| [[03_Resources/Technical/Dictionary/README#^availability\|가용성]]·[[03_Resources/Technical/Dictionary/README#^reliability\|신뢰성]]·일관성 |  |  |  |
| 장애 내성·복구 가능성 |  |  |  |
| 관측 가능성·유지보수성 |  |  |  |
| 비용 효율성·보안 |  |  |  |

- [ ] 지표 분자·분모·측정 창, 사용자 제외 조건을 합의했는가?
- [ ] [[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p95]]/[[03_Resources/Technical/Dictionary/README#^p50-p95-p99|p99]], 오류율, 대기열과 업무 성공을 함께 관찰하는가?
- [ ] [[03_Resources/Technical/Dictionary/README#^rto|RTO]]/[[03_Resources/Technical/Dictionary/README#^rpo|RPO]]는 목표와 복구 훈련 실측을 구분하는가?
- [ ] 각 목표가 명시적 대안 선택과 연결되어 있는가?

## 3. 데이터와 동시 실행

- [ ] [[03_Resources/Technical/Dictionary/README#^transaction|트랜잭션]] 경계와 [[03_Resources/Technical/Dictionary/README#^isolation-level|격리수준]]이 업무 [[03_Resources/Technical/Dictionary/README#^invariant|불변식]]을 보장하는가?
- [ ] 동시 업데이트, [[03_Resources/Technical/Dictionary/README#^hot-key|hot key]], [[03_Resources/Technical/Dictionary/README#^deadlock|deadlock]], [[03_Resources/Technical/Dictionary/README#^lost-update|lost update]]를 고려했는가?
- [ ] 재시도·중복 전달·응답 유실에도 [[03_Resources/Technical/Dictionary/README#^side-effect|side effect]]가 안전한가?
- [ ] 순서가 필요한 단위, 이벤트 버전, [[03_Resources/Technical/Dictionary/README#^stale-read|stale read]] 허용 범위가 있는가?
- [ ] [[03_Resources/Technical/Dictionary/README#^db|DB]]와 [[03_Resources/Technical/Dictionary/README#^kafka|Kafka]]/외부 [[03_Resources/Technical/Dictionary/README#^api|API]]의 [[03_Resources/Technical/Dictionary/README#^dual-write|dual write]] 실패 및 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]] 방법이 있는가?

## 4. 용량·장애 전파

- [ ] [[03_Resources/Technical/Dictionary/README#^cpu|CPU]] 외 [[03_Resources/Technical/Dictionary/README#^connection-pool|connection/thread pool]], 메모리, 큐, 외부 [[03_Resources/Technical/Dictionary/README#^quota|quota]]의 상한을 확인했는가?
- [ ] [[03_Resources/Technical/Dictionary/README#^timeout|timeout]]이 end-to-end [[03_Resources/Technical/Dictionary/README#^deadline|deadline]]보다 짧게 계층화되어 있는가?
- [ ] 재시도에 횟수 제한, [[03_Resources/Technical/Dictionary/README#^backoff|backoff]]/[[03_Resources/Technical/Dictionary/README#^jitter|jitter]], [[03_Resources/Technical/Dictionary/README#^idempotency|멱등성]], [[03_Resources/Technical/Dictionary/README#^retry-budget|retry budget]]이 있는가?
- [ ] [[03_Resources/Technical/Dictionary/README#^circuit-breaker|회로 차단]]·[[03_Resources/Technical/Dictionary/README#^bulkhead|bulkhead]]·[[03_Resources/Technical/Dictionary/README#^backpressure|backpressure]]·[[03_Resources/Technical/Dictionary/README#^load-shedding|부하 차단]] 기준이 있는가?
- [ ] 단일 장애점과 공통 원인 장애, 잘못된 [[03_Resources/Technical/Dictionary/README#^health-check|health check]]를 검토했는가?

## 5. 변경과 보안

- [ ] 배포 중 구/신 버전 공존과 [[03_Resources/Technical/Dictionary/README#^db|DB]]/[[03_Resources/Technical/Dictionary/README#^api|API]]/event schema 호환을 검증했는가?
- [ ] [[03_Resources/Technical/Dictionary/README#^scale-out|scale out]] 시 설정·세션·캐시·[[03_Resources/Technical/Dictionary/README#^lease|lease]]의 공유 가정이 맞는가?
- [ ] 권한 최소화, [[03_Resources/Technical/Dictionary/README#^tenant|tenant]] 경계, 비밀정보와 감사 흔적을 점검했는가?
- [ ] 배포 실패 시 [[03_Resources/Technical/Dictionary/README#^rollback|rollback]] 또는 [[03_Resources/Technical/Dictionary/README#^roll-forward|roll-forward]] 경로가 명확한가?

## 6. 탐지·복구·검증

- [ ] 로그·메트릭·트레이스가 주요 사용자 여정과 [[03_Resources/Technical/Dictionary/README#^correlation-id|correlation ID]]를 연결하는가?
- [ ] 알림이 사용자 영향이나 [[03_Resources/Technical/Dictionary/README#^slo|SLO]] 소진과 연결되고 운영 가능한가?
- [ ] 백업 복원, 메시지 재생, 데이터 [[03_Resources/Technical/Dictionary/README#^reconciliation|대사]], 정상화 기준을 연습했는가?
- [ ] 장애 주입, 부하 시험, 동시성 재현, 배포 검증의 성공 기준이 있는가?
- [ ] 수치가 목표값인지 실측인지 출처·환경·기간을 적었는가?

## 7. 결정 기록

| 결정 | 선택 이유/전제 | 포기한 점 | 반증 조건 | 재검토 시점 |
|---|---|---|---|---|
|  |  |  |  |  |

검토 시 발견한 항목을 [실패 시나리오](./Architecture%20Failure%20Scenarios/README.md)로 구체화하고 영향을 받는 [품질 속성](./Architecture%20Quality%20Attributes/README.md)의 목표·검증 항목을 갱신한다. 이 체크리스트는 조직의 표준 인증이나 완전성 보증이 아니라 근거를 놓치지 않기 위한 실무 도구다.
