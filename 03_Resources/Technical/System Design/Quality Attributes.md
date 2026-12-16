# 품질 속성 (Quality Attributes)

[[03_Resources/Technical/System Design/Architecture|Architecture]]의 비즈니스 요구사항에서 우선할 품질 속성을 고른다. 각 목표는 사용자 여정과 허용 한계로 구체화하고 [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]로 원칙이 깨지는 조건을 확인한다.

## 확장성 (Scalability)

- **원칙** · 부하와 데이터가 커져도 핵심 기능의 품질 목표와 비용 한도를 지킬 수 있어야 한다.
- **핵심 질문** · 요청량, 동시성, 데이터량 중 무엇이 먼저 증가하며 어느 공유 자원이 가장 먼저 한계에 닿는가?
- **발생 가능한 문제** · 인스턴스를 늘려도 특정 키나 공유 저장소에 부하가 집중돼 처리량이 늘지 않는다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/자동 확장|자동 확장]], [[03_Resources/Technical/Dictionary/샤딩|샤딩]], [[03_Resources/Technical/Dictionary/Hot Key|Hot Key]]

## 가용성 (Availability)

- **원칙** · 일부 구성 요소에 장애가 발생해도 핵심 사용자 여정은 합의한 수준으로 이용할 수 있어야 한다.
- **핵심 질문** · 어떤 구성 요소가 멈추면 사용자 작업 전체가 막히며, 선택 기능을 생략해도 핵심 기능을 수행할 수 있는가?
- **발생 가능한 문제** · 공유 의존성의 장애로 정상 인스턴스까지 요청을 처리하지 못한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/헬스체크와 공유 의존성|헬스체크와 공유 의존성]], [[03_Resources/Technical/Dictionary/AZ 장애 용량|AZ 장애 용량]], [[03_Resources/Technical/Dictionary/Graceful Degradation|Graceful Degradation]]

## 신뢰성 (Reliability)

- **원칙** · 시스템은 약속한 업무 결과를 반복해서 제공하고, 결과가 불확실하면 그 상태를 드러내야 한다.
- **핵심 질문** · 성공 응답과 실제 업무 완료를 같은 것으로 볼 수 있는가? 중복되거나 누락된 결과를 어떻게 알아내는가?
- **발생 가능한 문제** · 요청이 성공으로 집계되지만 출고가 누락되거나 중복 결제가 발생한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/SLI·SLO|SLI·SLO]], [[03_Resources/Technical/Dictionary/멱등성 키|멱등성 키]], [[03_Resources/Technical/Dictionary/데이터 대사|데이터 대사]]

## 일관성 (Consistency)

- **원칙** · 업무 불변식과 읽기 최신성의 허용 범위를 데이터와 연산별로 정해야 한다.
- **핵심 질문** · 동시에 변경될 때 어떤 상태가 절대 허용되지 않으며, 언제까지 과거 값을 읽어도 되는가?
- **발생 가능한 문제** · 초과 판매가 발생하거나 사용자가 방금 저장한 변경을 조회하지 못한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/트랜잭션 격리|트랜잭션 격리]], [[03_Resources/Technical/Dictionary/MVCC|MVCC]], [[03_Resources/Technical/Dictionary/읽기 일관성|읽기 일관성]]

## 성능 (Performance)

- **원칙** · 합의한 워크로드에서 핵심 기능의 응답시간과 처리량 목표를 충족해야 한다.
- **핵심 질문** · 어떤 요청군의 꼬리 지연을 제한해야 하며, 대기와 실행 중 어디에서 시간이 소모되는가?
- **발생 가능한 문제** · 평균 응답시간이 정상이어도 일부 고객이 장시간 대기하거나 요청을 포기한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/부하 시험과 지연 백분위수|부하 시험과 지연 백분위수]], [[03_Resources/Technical/Dictionary/연결 풀과 캐시|연결 풀과 캐시]]

## 장애 내성 (Fault Tolerance)

- **원칙** · 부분 장애가 정상 기능의 자원까지 소모하지 않도록 영향 범위를 제한해야 한다.
- **핵심 질문** · 느려진 의존성이 어떤 스레드, 연결, 큐를 점유하며 무관한 요청까지 막을 수 있는가?
- **발생 가능한 문제** · 지연과 재시도가 공유 자원을 고갈시켜 장애가 다른 기능으로 번진다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/Timeout|Timeout]], [[03_Resources/Technical/Dictionary/Retry Budget|Retry Budget]], [[03_Resources/Technical/Dictionary/Bulkhead|Bulkhead]], [[03_Resources/Technical/Dictionary/Circuit Breaker|Circuit Breaker]]

## 복구 가능성 (Recoverability)

- **원칙** · 서비스와 데이터는 합의한 시간과 허용 손실 범위 안에서 일관된 업무 상태로 돌아올 수 있어야 한다.
- **핵심 질문** · 사용자 관점에서 언제 복구 완료인가? 어디까지 데이터를 잃어도 되며 외부 시스템과 어떻게 맞추는가?
- **발생 가능한 문제** · 백업에서 DB는 복원했지만 결제 원장과 불일치해 정상 서비스를 재개하지 못한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/RTO와 RPO|RTO와 RPO]], [[03_Resources/Technical/Dictionary/시점 복원|시점 복원]], [[03_Resources/Technical/Dictionary/데이터 대사|데이터 대사]]

## 관측 가능성 (Observability)

- **원칙** · 사용자 영향과 시스템 내부 상태를 연결해 실패 경로를 추적할 수 있어야 한다.
- **핵심 질문** · 알림을 받은 운영자가 영향받은 요청과 의존성을 구분할 수 있는가?
- **발생 가능한 문제** · 전체 평균 지표가 정상으로 보이는 동안 특정 고객의 오류가 누락되고 원인 파악이 지연된다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/SLI·SLO|SLI·SLO]], [[03_Resources/Technical/Dictionary/모니터링과 배포|모니터링과 배포]], [[03_Resources/Technical/Dictionary/분산 추적|분산 추적]]

## 유지보수성 (Maintainability)

- **원칙** · 예상되는 변경은 책임 경계 안에서 적용하고 검증할 수 있어야 한다.
- **핵심 질문** · 한 업무 규칙을 바꾸려면 몇 팀과 배포 단위가 함께 움직여야 하는가?
- **발생 가능한 문제** · 작은 기능 변경도 여러 시스템의 동시 배포를 필요로 해 회귀 위험과 조정 비용이 커진다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/애플리케이션 구조|애플리케이션 구조]], [[03_Resources/Technical/Dictionary/계약 테스트|계약 테스트]], [[03_Resources/Technical/Dictionary/ADR|ADR]]

## 비용 효율성 (Cost Efficiency)

- **원칙** · 품질 목표를 만족하는 범위에서 업무 단위당 총비용을 관리할 수 있어야 한다.
- **핵심 질문** · 정상·피크·장애 중 성공한 주문 한 건에 얼마를 쓰며, 용량을 줄이면 어떤 품질 목표가 영향을 받는가?
- **발생 가능한 문제** · 평시 인프라 비용을 줄였지만 피크 요청 손실과 운영 대응 비용이 더 크게 증가한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/Unit Economics|Unit Economics]], [[03_Resources/Technical/Dictionary/자동 확장|자동 확장]], [[03_Resources/Technical/Dictionary/용량 계획|용량 계획]]

- **투자 대안 비교** · [[03_Resources/Technical/Dictionary/ROI|ROI]], [[03_Resources/Technical/Dictionary/TCO|TCO]], [[03_Resources/Technical/Dictionary/Opportunity Cost|Opportunity Cost]], [[03_Resources/Technical/Dictionary/Sensitivity Analysis|Sensitivity Analysis]], [[03_Resources/Technical/Dictionary/Value of Information|Value of Information]], [[03_Resources/Technical/Dictionary/Expected Loss|Expected Loss]], [[03_Resources/Technical/Dictionary/Risk Appetite|Risk Appetite]].


## 보안 (Security)

- **원칙** · 보호 대상을 식별하고 신뢰 경계마다 주체가 허가받은 작업만 수행하도록 해야 한다.
- **핵심 질문** · 누가 어떤 데이터에 접근할 수 있으며 자격 증명이 노출되면 영향은 어디까지인가?
- **발생 가능한 문제** · 다른 고객의 데이터가 노출되거나 과도한 권한으로 비인가 변경이 발생한다.
- **관련 기술 용어** · [[03_Resources/Technical/Dictionary/최소 권한|최소 권한]], [[03_Resources/Technical/Dictionary/위협 모델링|위협 모델링]], [[03_Resources/Technical/Dictionary/테넌트 격리|테넌트 격리]]
