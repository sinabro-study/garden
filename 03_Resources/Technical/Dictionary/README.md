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


## 설계 문서

- [Architecture Quality Attributes](../System%20Design/Architecture%20Quality%20Attributes/README.md)
- [Architecture Failure Scenarios](../System%20Design/Architecture%20Failure%20Scenarios/README.md)
- [시스템 설계 검토 체크리스트](../System%20Design/System%20Design%20Review%20Checklist.md)
