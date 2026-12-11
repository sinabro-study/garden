# 실패 시나리오 (Failure Scenarios)

[[03_Resources/Technical/System Design/Architecture|Architecture]]에서 정한 사용자 여정과 [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]의 원칙을 실제 요청·데이터 경계에 대입한다. 한 실패의 결과가 다음 실패의 조건이 되면 사건의 순서를 연결해 검토한다.

## 장애 (Failure)

- **원칙** · 구성 요소가 멈춰도 전체 기능에 대한 영향이 정해진 경계 안에 머물러야 한다.
- **핵심 질문** · 애플리케이션, 저장소, 외부 의존성 중 하나가 사라지면 어떤 경로가 함께 멈추는가?
- **발생 가능한 문제** · 공유 저장소나 인증 의존성이 단일 장애점이 되어 정상 인스턴스도 서비스를 제공하지 못한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/헬스체크와 공유 의존성|헬스체크와 공유 의존성]], [[03_Resources/Technical/Dictionary/SPOF|SPOF]], [[03_Resources/Technical/Dictionary/Failover|Failover]]

## 지연 (Latency)

- **원칙** · 작업의 대기와 재시도는 전체 요청 시간과 자원 한도 안에서 끝나야 한다.
- **핵심 질문** · 의존성이 응답하긴 하지만 평소보다 100배 느리면 호출자와 서버에는 각각 어떤 작업이 남는가?
- **발생 가능한 문제** · 타임아웃으로 응답은 끝났지만 서버 작업이 계속되고 재시도가 더해져 연결 풀이 고갈된다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/Deadline|Deadline]], [[03_Resources/Technical/Dictionary/Timeout|Timeout]], [[03_Resources/Technical/Dictionary/Retry Budget|Retry Budget]], [[03_Resources/Technical/Dictionary/Circuit Breaker|Circuit Breaker]]

## 동시성 (Concurrency)

- **원칙** · 같은 상태를 동시에 변경해도 업무 불변식이 유지돼야 한다.
- **핵심 질문** · 두 작업이 같은 상태를 읽고 모두 변경 조건을 통과하면 어떤 결과가 남는가?
- **발생 가능한 문제** · 마지막 재고가 두 번 판매되거나 먼저 처리한 변경이 나중 쓰기에 덮인다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/잠금|잠금]], [[03_Resources/Technical/Dictionary/트랜잭션 격리|트랜잭션 격리]], [[03_Resources/Technical/Dictionary/Lost Update|Lost Update]]

## 순서 (Ordering)

- **원칙** · 도착 순서가 바뀌어도 허용된 상태 전이만 적용돼야 한다.
- **핵심 질문** · 취소 이벤트가 승인 이벤트보다 먼저 도착하거나 오래된 이벤트가 뒤늦게 도착하면 어떤 상태가 남는가?
- **발생 가능한 문제** · 완료 상태가 과거 상태로 돌아가거나 필수 단계가 생략된다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/Kafka Partition Key|Kafka Partition Key]], [[03_Resources/Technical/Dictionary/이벤트 버전|이벤트 버전]], [[03_Resources/Technical/Dictionary/상태 머신|상태 머신]]

## 중복 (Duplication)

- **원칙** · 같은 논리적 업무 요청이 반복돼도 중복 부작용이 없어야 한다.
- **핵심 질문** · 처리는 끝났지만 응답을 못 받은 호출자가 동일 작업을 다시 요청하면 기존 결과를 식별할 수 있는가?
- **발생 가능한 문제** · 같은 주문에 대해 결제, 수량 차감, 알림 발송이 중복 실행된다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/멱등성 키|멱등성 키]], [[03_Resources/Technical/Dictionary/Unique Constraint|Unique Constraint]]

## 유실 (Loss)

- **원칙** · 수락한 업무가 처리되지 않으면 누락을 발견하고 재처리하거나 보정할 수 있어야 한다.
- **핵심 질문** · 상태 저장과 발행, 메시지 확인과 상태 저장 사이에서 각각 프로세스가 종료되면 무엇이 남는가?
- **발생 가능한 문제** · 주문은 저장됐지만 이벤트가 전달되지 않아 출고 의뢰가 생기지 않는다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/Transactional Outbox|Transactional Outbox]], [[03_Resources/Technical/Dictionary/재시도와 DLQ|재시도와 DLQ]], [[03_Resources/Technical/Dictionary/데이터 대사|데이터 대사]]

## 만료 (Expiration)

- **원칙** · 유효기간이 끝나도 안전 조건이 유지되고 갱신 요청을 감당할 수 있어야 한다.
- **핵심 질문** · 인기 캐시 키가 동시에 만료되거나 임대 기간이 끝난 작업자가 계속 실행되면 어떻게 되는가?
- **발생 가능한 문제** · 원본 저장소로 조회가 몰리거나 이전 작업자와 새 작업자가 동시에 상태를 변경한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/TTL|TTL]], [[03_Resources/Technical/Dictionary/Cache Stampede|Cache Stampede]], [[03_Resources/Technical/Dictionary/Fencing Token|Fencing Token]]

## 포화 (Saturation)

- **원칙** · 처리 용량을 넘는 작업은 대기열을 무한히 늘리지 않고 우선순위와 한도에 따라 제어해야 한다.
- **핵심 질문** · 가장 먼저 차는 자원은 무엇이고, 어떤 요청부터 대기·거부할 것인가?
- **발생 가능한 문제** · 공용 연결이나 스레드를 모두 점유해 핵심 요청과 상태 확인 요청이 함께 지연된다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/연결 풀과 캐시|연결 풀과 캐시]], [[03_Resources/Technical/Dictionary/Backpressure|Backpressure]], [[03_Resources/Technical/Dictionary/Load Shedding|Load Shedding]]

## 복구 (Recovery)

- **원칙** · 복구와 재처리 과정에서도 최신 상태, 업무 불변식, 정상 요청의 처리 여력을 지켜야 한다.
- **핵심 질문** · 복원 또는 재생을 시작하면 어느 시점부터 처리하고, 복구 중 새로 들어오는 변경과 어떻게 합치는가?
- **발생 가능한 문제** · 과거 이벤트가 보정된 상태를 덮거나 밀린 작업의 재생으로 장애가 다시 발생한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/시점 복원|시점 복원]], [[03_Resources/Technical/Dictionary/이벤트 재생|이벤트 재생]], [[03_Resources/Technical/Dictionary/데이터 대사|데이터 대사]]

## 변경 (Change)

- **원칙** · 배포와 설정 변경 중에 함께 실행되는 구성은 서로 호환돼야 하며 변경 실패에도 안전한 수습 경로가 있어야 한다.
- **핵심 질문** · 구버전·신버전이 함께 실행되면 같은 데이터와 메시지를 모두 읽을 수 있는가? 코드만 되돌려도 되는가?
- **발생 가능한 문제** · 기존 버전이 변경된 스키마를 읽지 못해 일부 요청이 실패하고 이전 버전으로 복귀할 수도 없다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/점진적 마이그레이션|점진적 마이그레이션]], [[03_Resources/Technical/Dictionary/모니터링과 배포|모니터링과 배포]], [[03_Resources/Technical/Dictionary/계약 테스트|계약 테스트]]
