# Technical Dictionary

시스템 설계 문서의 최종 용어 정리다. 용어는 기술 영역과 설계 맥락에 따라 분류했다. 한 용어가 여러 영역에 걸쳐도 정의는 대표 범주 한 곳에만 두어 중복을 줄인다. 제품별 보장과 동작은 실제 설정 및 문서에서 별도로 확인한다.

## Application

애플리케이션 코드와 런타임 안에서 주로 다루는 개념이다.

### API

**API (Application Programming Interface)**

소프트웨어 구성 요소가 정해진 요청·응답 계약으로 기능을 호출하는 인터페이스. 외부 API는 인증, 버전, 오류 형식, 제한 정책까지 계약에 포함할 수 있다. ^api

### GC

**GC (Garbage Collection)**

더 이상 사용하지 않는 메모리를 런타임이 회수하는 작업. 잦거나 긴 회수 정지는 애플리케이션 지연시간과 처리량에 영향을 줄 수 있다. ^gc

### idempotency key

**Idempotency key / 멱등성 키**

동일한 논리 요청의 재전송을 식별하는 키. 서버는 키와 처리 결과를 연결해 중복 부작용을 막거나 기존 결과를 돌려줄 수 있다. 키의 범위, 보존 기간, 동일 키·다른 요청 본문 처리 규칙을 정해야 한다. ^idempotency-key

### p50 p95 p99

**p50, p95, p99**

지연시간 분포의 백분위수. p99는 관측 요청의 99%가 그 값 이하로 완료됐다는 뜻이며, 평균에 가려지는 꼬리 지연을 보여준다. ^p50-p95-p99

### retry budget

**Retry budget / 재시도 예산**

일정 기간 또는 원래 요청량 대비 허용할 재시도 총량. 재시도가 장애 부하를 증폭하지 않도록 재시도율을 제한한다. ^retry-budget

### scale to zero

**Scale-to-zero**

유휴 시 애플리케이션 실행 용량을 0으로 줄이는 운영 방식. 비용을 줄일 수 있지만 다시 실행할 때 초기화 지연(cold start)이 생길 수 있다. ^scale-to-zero

### timeout

**Timeout / 타임아웃**

작업이나 응답을 기다리는 최대 시간. 호출자가 대기를 끝내더라도 서버의 작업이나 부작용이 자동 취소되는 것은 아니다. ^timeout

### deadline

**Deadline / 데드라인**

요청이 완료되어야 하는 절대 시각 또는 전체 시간 한도. 하위 호출은 남은 시간 안에서 실행되도록 제한한다. ^deadline

### backoff

**Backoff / 백오프**

실패 후 재시도 사이의 대기시간을 늘려 부하 집중을 줄이는 방식. 지수 백오프는 시도 횟수에 따라 대기시간을 지수적으로 늘린다. ^backoff

### jitter

**Jitter / 지터**

재시도나 갱신 시점에 무작위 편차를 주어 여러 클라이언트의 동시 실행을 분산하는 방식. ^jitter

### connection pool

**Connection pool / 연결 풀**

미리 생성한 데이터베이스·네트워크 연결을 재사용하는 자원 집합. 연결 수와 획득 대기시간에 상한을 둔다. ^connection-pool

### thread pool

**Thread pool / 스레드 풀**

작업을 실행할 스레드를 재사용하는 자원 집합. 실행 스레드와 대기열이 차면 요청이 대기하거나 거부된다. ^thread-pool

### fallback

**Fallback / 폴백**

주 경로가 실패했을 때 대체 결과나 제한된 기능을 제공하는 경로. 오래된 데이터 등 대체 결과의 업무 허용 범위를 정해야 한다. ^fallback

### stateless

**Stateless / 무상태**

후속 요청 처리에 필요한 세션 상태를 특정 애플리케이션 인스턴스의 로컬 메모리에 의존하지 않는 특성. ^stateless

### side effect

**Side effect / 부작용**

반환값 외에 외부 상태를 변경하는 효과. 결제 실행, 데이터 저장, 메시지 발행 등이 해당한다. ^side-effect

### spring boot

**Spring Boot**

Spring 기반 애플리케이션을 자동 설정과 실행 환경 구성으로 개발·운영하도록 돕는 Java 생태계 프레임워크. ^spring-boot

### flame graph

**Flame graph / 플레임 그래프**

스택 표본을 누적해 어떤 호출 경로가 자원을 많이 사용하는지 보여주는 시각화. 가로 폭은 보통 표본 비중을 나타내며 시간 순서를 뜻하지 않는다. ^flame-graph

### tenant

**Tenant / 테넌트**

공유 서비스에서 데이터와 권한을 분리해 관리하는 고객 또는 조직 단위. ^tenant


## Distributed Systems

네트워크로 분리된 여러 프로세스·저장소·서비스가 함께 동작할 때 나타나는 개념이다.

### at least once delivery

**At-least-once delivery**

메시지를 적어도 한 번 전달하려는 전달 보장. 결과가 불명확하면 재전달될 수 있으므로 소비자는 중복 메시지를 처리할 수 있어야 한다. ^at-least-once-delivery

### backpressure

**Backpressure / 백프레셔**

하위 구성 요소의 처리 능력이 부족할 때 상위 생산자의 유입을 늦추거나 제한해 대기열과 자원이 무한히 증가하지 않게 하는 제어 방식. ^backpressure

### bulkhead

**Bulkhead / 격벽**

자원 풀이나 동시성 한도를 기능별로 분리해 한 기능의 장애·포화가 다른 기능으로 번지는 범위를 제한하는 설계 방식. ^bulkhead

### circuit breaker

**Circuit breaker / 회로 차단기**

의존성 호출의 실패가 일정 조건을 넘으면 호출을 잠시 중단하고, 이후 제한적으로 복구 여부를 확인하는 장애 격리 패턴. ^circuit-breaker

### exactly once processing

**Exactly-once processing / 정확히 한 번 처리**

특정 처리 경계 안에서 결과가 한 번만 반영된다는 보장 또는 의미. DB, 메시지 브로커, 외부 API를 가로지르는 전체 업무가 자동으로 한 번만 실행된다는 뜻은 아니다. ^exactly-once-processing

### fan out

**Fan-out**

하나의 요청이나 이벤트가 여러 하위 호출 또는 소비자로 분기되는 구조. 전체 처리 지연과 실패 가능성은 분기 수, 호출의 직렬·병렬 방식, 가장 느린 하위 호출의 영향을 받는다. ^fan-out

### fencing token

**Fencing token**

잠금이나 lease를 새로 획득할 때마다 증가하는 세대 번호. 저장소가 오래된 토큰의 쓰기를 거부하면 lease 만료 뒤에도 작업을 계속하는 이전 소유자의 쓰기를 차단할 수 있다. ^fencing-token

### hot key

**Hot key / 핫 키**

요청이나 데이터가 특정 키 또는 레코드에 집중되어 전체 용량이 남아 있어도 해당 파티션·노드·잠금 지점이 먼저 병목이 되는 현상. ^hot-key

### lease

**Lease**

정해진 시간 동안만 유효한 임시 소유권 또는 잠금. 만료된 뒤 이전 소유 작업이 계속 실행될 수 있으므로 fencing token 같은 추가 보호가 필요할 수 있다. ^lease

### MVCC

**MVCC (Multi-Version Concurrency Control)**

데이터의 여러 버전을 유지해 읽기와 쓰기의 충돌을 줄이는 동시성 제어 방식. 읽기 시점과 버전 정리 방식은 데이터베이스 엔진 및 격리수준에 따라 다르다. ^mvcc

### outbox pattern

**Outbox pattern**

업무 데이터 변경과 발행할 이벤트를 같은 데이터베이스 트랜잭션에 저장한 뒤 별도 전달자가 브로커에 발행하는 패턴. 전달 중복이 가능하므로 소비자 멱등성이 필요하다. ^outbox-pattern

### saga

**Saga**

여러 서비스의 로컬 트랜잭션을 순서대로 수행하고 실패 시 보상 작업으로 업무 흐름을 조정하는 패턴. 보상은 이미 일어난 일을 언제나 완전히 원상 복구하지는 않는다. ^saga

### stale read

**Stale read / 오래된 값 읽기**

복제 지연이나 캐시 갱신 지연 때문에 최신 쓰기보다 이전 상태를 반환하는 읽기. 허용 여부와 허용 시간을 업무별로 정한다. ^stale-read

### idempotency

**Idempotency / 멱등성**

같은 논리 작업을 여러 번 수행해도 업무 상태에 한 번 수행한 것과 같은 효과를 내는 성질. 멱등성 키는 이를 구현하는 수단 중 하나다. ^idempotency

### dual write

**Dual write / 이중 쓰기**

하나의 업무에서 서로 다른 저장소나 시스템에 각각 쓰는 방식. 두 쓰기가 원자적이지 않으면 일부만 성공할 수 있다. ^dual-write

### ack

**ACK / ack**

수신 또는 처리를 확인하는 응답. 수신·영속화·업무 처리 중 어느 시점의 확인인지에 따라 보장 범위가 달라진다. ^ack

### offset

**Offset / 오프셋**

로그나 파티션 안의 레코드 위치. 소비자 offset 커밋은 처리 진척 기록이며 외부 DB 트랜잭션과 자동으로 원자적이지 않다. ^offset

### producer

**Producer / 생산자**

이벤트나 메시지를 생성해 브로커 등에 전달하는 구성 요소. ^producer

### consumer

**Consumer / 소비자**

메시지를 읽고 업무 처리를 실행하는 구성 요소. 재전달과 재시작을 고려해 처리 결과를 관리한다. ^consumer

### partition

**Partition / 파티션**

데이터나 이벤트 로그를 분할한 단위. Kafka의 순서 보장은 파티션 단위이며 서로 다른 파티션의 전역 순서는 보장하지 않는다. ^partition

### partition key

**Partition key / 파티션 키**

데이터나 메시지를 어느 파티션에 배치할지 결정하는 키. 같은 업무 단위의 순서와 부하 분산에 영향을 준다. ^partition-key

### consumer lag

**Consumer lag / 소비 지연**

생산 진척과 소비 진척 사이의 차이. 레코드 수 또는 시간으로 나타내며 단위를 명시해야 한다. ^consumer-lag

### aggregate

**Aggregate / 애그리거트**

일관된 업무 규칙과 변경 경계를 갖는 도메인 객체 묶음. aggregate key는 해당 업무 단위를 식별하는 키다. ^aggregate

### key skew

**Key skew / 키 편중**

특정 키나 파티션에 데이터 또는 트래픽이 불균등하게 집중되는 현상. ^key-skew

### linearizability

**Linearizability / 선형화 가능성**

각 연산이 호출과 응답 사이 한 순간에 실행된 것처럼 보이고 실제 시간상의 선후관계를 보존하는 일관성 보장. ^linearizability

### eventual consistency

**Eventual consistency / 최종 일관성**

추가 변경이 없고 전달·병합이 진행된다는 조건에서 복제 상태가 결국 수렴하는 모델. 그 자체로 수렴 시간 상한을 정하지 않는다. ^eventual-consistency

### network partition

**Network partition / 네트워크 분할**

노드가 살아 있어도 네트워크 문제로 일부 노드 집합 사이의 통신이 끊기는 조건. ^network-partition

### kafka

**Kafka**

이벤트를 파티션 로그에 저장하고 생산자와 소비자가 비동기로 교환하도록 하는 분산 이벤트 스트리밍 플랫폼. ^kafka


## External Contracts & Protocols

서비스 경계에서 다른 시스템과 합의해야 하는 인터페이스와 전달 의미다.

### API contract

**API contract / API 계약**

호출 가능한 경로·메서드·요청 및 응답 스키마·오류·인증·버전 호환성 등 제공자와 소비자가 지켜야 하는 약속. ^api-contract

### SLA

**SLA (Service Level Agreement)**

서비스 제공자와 고객이 합의한 서비스 수준 약정. 목표 미달 시 보상이나 책임 조건이 포함될 수 있어 내부 운영 목표인 SLO와 구분한다. ^sla

### schema compatibility

**Schema compatibility / 스키마 호환성**

생산자와 소비자의 서로 다른 메시지·데이터 스키마 버전이 함께 동작할 수 있는 정도. 호환 기준은 추가·삭제·필수 필드 변경 등 규칙으로 명시한다. ^schema-compatibility

### iam

**IAM (Identity and Access Management)**

주체의 신원을 확인하고 어떤 자원에 어떤 작업을 허용할지 관리하는 체계. 인증과 인가는 구분해 설계한다. ^iam

### tls

**TLS (Transport Layer Security)**

통신 상대의 인증과 전송 데이터의 기밀성·무결성을 제공하는 보안 프로토콜. 저장 데이터 암호화와는 별도다. ^tls


## Data & Storage

데이터베이스, 영속성, 백업·복원과 데이터 접근 특성에 관한 용어다.

### DB

**DB (Database)**

데이터를 저장하고 조회·변경하는 데이터베이스 시스템. 이 문서들의 MySQL 예시는 관계형 데이터베이스를 가리킨다. ^db

### PITR

**PITR (Point-In-Time Recovery)**

백업과 변경 로그 등을 사용해 데이터베이스를 특정 과거 시점으로 복원하는 방식. 가능한 복원 범위와 시간은 제품·보존 설정에 따라 달라진다. ^pitr

### TTL

**TTL (Time To Live)**

데이터·키·세션의 유효기간 또는 보관기간을 제한하는 설정. 만료 시점과 실제 삭제 시점은 구현에 따라 다를 수 있다. ^ttl

### transaction

**Transaction / 트랜잭션**

여러 데이터 연산을 하나의 논리 작업으로 묶는 경계. 원자성·격리 등 실제 보장은 저장소와 설정에 따라 결정된다. ^transaction

### isolation level

**Isolation level / 격리수준**

동시 트랜잭션 사이에서 어떤 변경과 읽기를 허용할지 정하는 수준. DB별 구현 차이를 확인해야 한다. ^isolation-level

### invariant

**Invariant / 불변식**

허용되는 모든 업무 상태에서 유지되어야 하는 조건. 예를 들어 재고가 음수가 되지 않는 규칙이다. ^invariant

### deadlock

**Deadlock / 교착 상태**

여러 작업이 서로가 보유한 자원을 기다리는 순환을 형성해 진행하지 못하는 상태. ^deadlock

### lost update

**Lost update / 갱신 유실**

동시에 읽은 과거 상태를 기반으로 각각 갱신하면서 한 작업의 변경이 다른 작업에 덮여 사라지는 현상. ^lost-update

### optimistic lock

**Optimistic locking / 낙관적 락**

충돌이 드물다고 보고 갱신 시 버전 등 조건을 검사해 경쟁 변경을 감지하는 방식. 충돌 처리와 재시도가 필요하다. ^optimistic-lock

### pessimistic lock

**Pessimistic locking / 비관적 락**

데이터를 변경하기 전 잠금을 획득해 경쟁 작업을 대기시키는 방식. 잠금 대기와 교착 비용이 있다. ^pessimistic-lock

### sharding

**Sharding / 샤딩**

데이터를 키나 범위에 따라 여러 독립 저장 단위로 나누는 방식. 교차 샤드 조회·트랜잭션과 재분배 비용이 생긴다. ^sharding

### cache stampede

**Cache stampede / 캐시 스탬피드**

캐시 만료나 누락 직후 여러 요청이 원본 데이터를 동시에 재생성해 하위 저장소에 부하가 집중되는 현상. ^cache-stampede

### stale while revalidate

**Stale-while-revalidate**

오래된 캐시 값을 허용 범위 안에서 반환하면서 백그라운드에서 값을 갱신하는 방식. ^stale-while-revalidate

### request coalescing

**Request coalescing**

동일 데이터를 위한 여러 동시 요청을 하나의 실제 조회나 갱신 작업으로 합치는 방식. ^request-coalescing

### reconciliation

**Reconciliation / 대사**

원장·이벤트·외부 처리 결과 등을 비교해 누락과 불일치를 찾아내는 작업. 탐지 뒤 보정 절차를 별도로 정한다. ^reconciliation

### mysql

**MySQL**

트랜잭션과 SQL을 지원하는 관계형 데이터베이스 시스템. 문서의 잠금·MVCC 사례는 주로 InnoDB를 전제로 한다. ^mysql

### redis

**Redis**

메모리 중심의 데이터 구조 저장소. 캐시·세션 등에 사용하며 내구성과 복제 보장은 운영 설정에 따라 다르다. ^redis


## Infrastructure & Cloud

실행 환경과 용량·네트워크 장애 영역을 설명하는 용어다.

### AZ

**AZ (Availability Zone)**

클라우드 리전 안에서 장애 영향을 나누도록 제공되는 가용 영역. AZ를 분리해도 리전·네트워크·설정·운영 같은 공통 원인 장애가 남을 수 있다. ^az

### CPU

**CPU (Central Processing Unit)**

프로그램 명령을 실행하는 프로세서 자원. 사용률만으로 포화를 판단하지 말고 대기열, 메모리, 입출력, 연결 풀 등도 함께 확인한다. ^cpu

### scale out

**Scale-out / 수평 확장**

실행 인스턴스나 노드 수를 늘려 처리 용량을 확장하는 방식. 공유 데이터베이스·캐시·네트워크가 병목이면 확장 효과가 제한된다. ^scale-out

### SPOF

**SPOF (Single Point of Failure)**

단일 구성 요소의 장애만으로 서비스 또는 핵심 기능이 중단되는 구조적 지점. 구성 요소 복제만으로 공통 원인 장애까지 제거되지는 않는다. ^spof

### autoscaling

**Autoscaling / 자동 확장**

지표나 일정에 따라 실행 용량을 자동 조절하는 운영 방식. 감지·기동 지연과 하위 자원 상한을 고려한다. ^autoscaling

### scale up

**Scale-up / 수직 확장**

인스턴스 하나의 CPU·메모리 등 자원 크기를 늘리는 확장 방식. ^scale-up

### kubernetes

**Kubernetes**

컨테이너 워크로드의 배치·실행·확장·복구를 관리하는 오케스트레이션 플랫폼. ^kubernetes

### pod

**Pod**

Kubernetes에서 함께 배치되고 네트워크·저장 자원을 공유할 수 있는 하나 이상의 컨테이너 실행 단위. ^pod

### health check

**Health check / 헬스체크**

구성 요소의 동작 상태를 확인하는 검사. 프로세스 생존과 사용자 요청 처리 가능 여부를 구분해야 한다. ^health-check

### readiness

**Readiness / 준비 상태**

인스턴스가 새 요청을 받을 준비가 됐는지 나타내는 상태. 준비 실패 시 트래픽 제외와 프로세스 재시작은 별도 동작이다. ^readiness

### quota

**Quota / 할당량**

계정·서비스·고객 등 단위로 허용된 자원 또는 요청의 최대 한도. ^quota

### spot

**Spot / 스팟 용량**

공급자의 여유 자원을 중단 가능 조건으로 사용하는 용량 방식. 중단과 재시작을 처리하도록 설계한다. ^spot


## Reliability, Observability & Operations

서비스 목표, 장애 감지, 용량 상태와 운영 복구에 관한 용어다.

### availability

**Availability / 가용성**

사용자가 필요할 때 기능을 성공적으로 사용할 수 있는 정도. 대상 사용자 여정, 유효 요청의 분모, 측정 기간을 정의해야 한다. ^availability

### DLQ

**DLQ (Dead Letter Queue)**

정상 경로에서 처리하지 못한 메시지를 별도로 보관하는 큐. 보관만으로 문제가 해결되지는 않으므로 원인 분류, 재처리, 폐기 정책을 둔다. ^dlq

### expand contract migration

**Expand-contract migration**

구·신 애플리케이션 버전이 함께 동작하도록 데이터 구조를 먼저 확장하고, 전환 뒤 사용하지 않는 구조를 제거하는 점진적 변경 방식. ^expand-contract-migration

### MTTR

**MTTR (Mean Time To Repair/Recover)**

장애를 복구하는 데 걸린 시간의 평균. 측정 시작·종료 시점과 포함하는 장애 범위를 명확히 해야 비교할 수 있다. ^mttr

### RPO

**RPO (Recovery Point Objective)**

장애 시 허용할 데이터 손실의 최대 시간 범위. 설계 목표와 복구 훈련에서 확인한 실제 결과를 구분한다. ^rpo

### RTO

**RTO (Recovery Time Objective)**

장애 발생부터 합의한 서비스 복구 상태까지 허용하는 목표 시간. 복구 범위와 정상화 기준을 먼저 정의해야 측정할 수 있다. ^rto

### RED method

**RED method**

서비스 단위로 Rate(요청률), Errors(오류), Duration(처리시간)을 함께 살피는 관측 방법. ^red-method

### reliability

**Reliability / 신뢰성**

시스템이 시간과 다양한 조건에 걸쳐 의도한 기능과 업무 결과를 정확히 제공하는 정도. 단순히 응답이 반환됐는지와 구분한다. ^reliability

### saturation

**Saturation / 포화**

CPU·메모리·연결 풀·큐 등 유한한 자원이 용량에 가까워져 작업이 대기·거부되거나 지연이 급격히 증가하는 상태. ^saturation

### SLI

**SLI (Service Level Indicator)**

사용자에게 제공된 서비스 수준을 나타내는 측정 지표. 예를 들어 유효 요청 중 정해진 시간 안에 성공한 요청의 비율이다. ^sli

### SLO

**SLO (Service Level Objective)**

특정 측정 기간에 달성하려는 SLI 목표. 측정 대상·집계 창·목표값을 함께 정의한다. ^slo

### USE method

**USE method**

자원별 Utilization(사용률), Saturation(대기·포화), Errors(오류)를 확인하는 관측 방법. ^use-method

### cardinality

**Cardinality / 카디널리티**

지표 라벨 등의 고유 값 또는 조합의 수. 값 종류가 많을수록 시계열 수와 저장·조회 비용이 증가할 수 있다. ^cardinality

### correlation id

**Correlation ID / 상관관계 ID**

여러 로그·요청·처리 단계가 같은 업무 흐름에 속함을 연결하는 식별자. ^correlation-id

### opentelemetry

**OpenTelemetry**

로그·메트릭·트레이스 등 관측 데이터를 계측·수집·전달하기 위한 API·도구·규격의 모음. ^opentelemetry

### context propagation

**Context propagation / 컨텍스트 전파**

요청이 서비스나 비동기 경계를 지날 때 trace 식별자 등 실행 맥락을 다음 단계에 전달하는 방식. ^context-propagation

### adr

**ADR (Architecture Decision Record)**

아키텍처 결정의 배경·대안·선택 이유·결과를 남기는 기록. ^adr

### canary

**Canary deployment / 카나리 배포**

일부 트래픽에 새 버전을 먼저 적용하고 품질을 확인한 뒤 적용 범위를 늘리는 배포 방식. ^canary

### blue green

**Blue-green deployment / 블루그린 배포**

구버전과 신버전 실행 환경을 별도로 준비한 뒤 트래픽을 전환하는 배포 방식. ^blue-green

### feature flag

**Feature flag / 기능 플래그**

배포와 별개로 기능의 활성화 범위나 동작을 설정으로 제어하는 장치. ^feature-flag

### rollback

**Rollback / 롤백**

문제 발생 시 코드·설정 등을 이전 상태로 되돌리는 대응. 이미 변경된 데이터나 외부 부작용은 별도 복구가 필요할 수 있다. ^rollback

### roll forward

**Roll-forward**

문제를 수정한 새 버전이나 후속 변경을 적용해 정상 상태로 진행하는 대응. ^roll-forward

### runbook

**Runbook / 런북**

운영 작업이나 장애 대응의 실행 순서·판단 조건·확인 방법을 기록한 절차서. ^runbook

### blast radius

**Blast radius / 영향 범위**

한 장애나 침해가 영향을 줄 수 있는 사용자·데이터·서비스의 범위. ^blast-radius

### graceful degradation

**Graceful degradation / 점진적 기능 축소**

일부 의존성이나 용량이 부족할 때 선택 기능의 품질을 낮추거나 생략해 핵심 기능을 유지하는 전략. ^graceful-degradation

### load shedding

**Load shedding / 부하 차단**

시스템 보호를 위해 처리할 수 없는 요청이나 우선순위가 낮은 작업을 의도적으로 거부하거나 폐기하는 전략. ^load-shedding

### unit economics

**Unit economics / 단위 경제성**

주문·성공 요청 등 가치 단위별 수익과 비용을 비교하는 관점. ^unit-economics

### threat modeling

**Threat modeling / 위협 모델링**

보호 대상과 신뢰 경계를 식별하고 가능한 공격 경로·영향·대응책을 체계적으로 검토하는 활동. ^threat-modeling


## 설계 문서

- [Architecture Quality Attributes](../System%20Design/Architecture%20Quality%20Attributes/README.md)
- [Architecture Failure Scenarios](../System%20Design/Architecture%20Failure%20Scenarios/README.md)
- [시스템 설계 검토 체크리스트](../System%20Design/System%20Design%20Review%20Checklist.md)
