# Progress

## 자료 발행

예약 실행은 원격 저장소에 발행하는 날짜별 자료를 기록합니다. 날짜는 서울 시간 기준입니다.

| 날짜 | 영역 | 학습 자료 |
| --- | --- | --- |
| 2026-12-07 | CS · 알고리즘 | [Sliding Window와 분할 상환 분석](Daily/2026/12/2026-12-07.md) |
| 2026-12-08 | CS · 시스템 원리 | [CPU Cache와 메모리 지역성](Daily/2026/12/2026-12-08.md) |
| 2026-12-09 | 분산 시스템 | [분산 시스템의 일관성 모델](Daily/2026/12/2026-12-09.md) |
| 2026-12-10 | 아키텍처 | [장애 격리 (Fault Isolation)](Daily/2026/12/2026-12-10.md) |
| 2026-12-11 | Product & Business | [기술 의사결정과 ROI](Daily/2026/12/2026-12-11.md) |
| 2026-12-12 | 실전 프로젝트 | [Rate Limiter 구현 및 부하 테스트](Daily/2026/12/2026-12-12.md) |
| 2026-12-13 | 복습 | [1주차 복습과 이해도 테스트](Daily/2026/12/2026-12-13.md) |
| 2026-12-14 | CS · 알고리즘 | [두 스택 큐와 분할 상환 분석의 증명](Daily/2026/12/2026-12-14.md) |
| 2026-12-15 | CS · 시스템 원리 | [Cache Coherence, False Sharing과 JVM 경합 측정](Daily/2026/12/2026-12-15.md) |

## 학습 회고

실습을 마친 뒤 학습자가 직접 기록합니다.

| 날짜 | 설명할 수 있는 내용 | 실습 결과 | 다음 질문 |
| --- | --- | --- | --- |
| 2026-12-07 | Studied (학습 완료, 이해도 검증 일부 보류). Sliding Window, FIFO 큐, 만료 경계와 정렬 불변식, 전체 O(N) 및 공간 O(K) | Kotlin 구현 코드 검토 통과; 실제 테스트 실행 결과는 확인되지 않음 | 분할 상환 분석의 총합 증명, 상수와 입력 변수 구분, 개별 반복 최악 O(K)와 전체 O(N) 구분을 동적 배열 또는 두 스택 큐로 재검증 |
| 2026-12-08 | Studied (이론 이해도 검증 완료). CPU Cache 계층, Cache Line, Hit/Miss, 공간적·시간적 지역성, LRU와 Working Set, JVM IntArray(int[]) 및 Array<Int>/ArrayList<Int>의 Boxing·참조 배치 차이. 전날 분할 상환 분석 복습: 개별 원소 삭제 O(1), 총 삭제 횟수는 삽입 횟수 이하 | 이론 문제 검증: stride 16에서 Hit 0%, 데이터 활용률 6.25%; 2라인 LRU에서 정방향·역방향 순회 총 Miss 6회, Hit Ratio 95.3125%. JVM 자료구조 비교 정답. 실제 성능 측정은 생략 | 입력 크기 정의와 바이트/원소 단위 구분을 주의하고, JVM 성능 최적화 학습 시 JMH 및 순차·간격 접근 벤치마크 재방문 |
| 2026-12-09 | Studied (완료, 일관성 정의의 정밀도는 추후 검토). Linearizability는 각 연산을 호출~응답 구간 안의 한 시점에 배치하고 실시간 선후관계를 보존하며, Sequential Consistency는 각 클라이언트의 프로그램 순서를 보존하는 단일 전체 순서를 요구한다. Eventual Consistency는 추가 쓰기가 없고 복제·충돌 해결이 진행되면 결국 수렴하지만 수렴 시한이나 최신 읽기를 보장하지 않는다. | 최종 퀴즈: (1) A: 세 모델 모두 불허—완료된 W(1) 뒤 R→0은 선형화 가능성과 순차 일관성에 위배되며, 유한 수렴 가정의 eventual consistency와도 양립하지 않음. (2) B: A의 W와 겹치는 R→0은 linearizability·sequential consistency에서 허용 가능. Eventual consistency도 허용. (3) C: 자신의 W 완료 뒤 R→0은 linearizability·sequential consistency에서 불허; eventual consistency는 수렴 전 stale read를 허용. (4) D: 완료된 R→1 뒤 같은 클라이언트의 R→0은 linearizability와 sequential consistency에서 불허(단조 읽기도 위반), eventual consistency는 중간 역행을 허용. 네트워크 분할 설계: Region B는 상품 조회를 우선 제공해 기존 Replica의 가용성을 유지한다. 다만 데이터가 오래됐을 수 있음을 감수한다. 구매 요청은 write이므로 Primary가 있는 Region A로 보내며, 분할로 도달할 수 없으면 실패 처리한다. 재고가 남아 보여도 구매하지 못하는 UX는 나쁘지만, stale 재고에 기반해 접수한 구매를 나중에 처리하는 것보다 낫다고 판단했다. 장애 지역을 앱 인스턴스 위치만으로 추정하지 말고 Region A 호출 실패/Circuit Breaker 신호로 관측하되, 최종 구매 가능 여부는 서버가 권위 있게 판정한다. 연결 복구 후 상품별 버전을 비교해 낮은 쪽을 높은 버전에 맞추고, 누락 상품만 보충한다. Replica 지연 해소를 기다리느라 Primary 복구 뒤 구매까지 계속 막지는 않는다. 구매 직후 최소 버전 읽기와 DB atomic update 설계 논의도 진행했으며 실제 구현은 검증하지 않음. | 일관성 정의의 정확성, 특히 Sequential Consistency 설명 및 Eventual Consistency의 전제·범위는 추후 재검토. 네트워크 분할 중 가용성·구매 정책의 사용자 경험과 장애 판정 구현을 추가 검토 |
| 2026-12-10 | 장애 격리, 공유 자원, Bulkhead, Little's Law, Timeout과 취소, Retry 증폭, Circuit Breaker, 분산 Rate Limiter, Quota Leasing | H: 최대 100대 기준 12 RPS 정적 fallback 선택; 가용성 희생과 혼재 모드·롤링 배포·burst 위험 검토. Bulkhead 50개 및 2초 응답에서 25 RPS 정답. HALF_OPEN 20대 × 5 = 100건 교정 후 정답; 시험 호출 자체 생성 오개념은 설명으로 교정. 여섯 개념 정의 재정리 완료. 실제 구현 미검증 | HALF_OPEN은 실제 유입 요청을 허용한다는 점 독립 재검증; fallback 전환 안전성 및 실제 부하 테스트 추후 검증 |

| 2026-12-11 | ROI, TCO, 기회비용, 민감도 분석, 정보의 가치, 기대 손실, Risk Appetite/Capacity, 수요 조절과 비즈니스 제약 | 이벤트 투자 기간·공헌이익률·외부 처리량 제약을 식별하고 판매 회차 분리 및 사전 검증 대안 제시. 최대 대기 5분 기준 최소 6,667 RPS 정답; Queue 적재량과 소진 시간은 교정. TCO 계산 정답, 기회비용은 순편익 기준으로 교정, 민감도 분석은 추가 설명 후 변수 변경의 의미를 재진술. 정보 획득 비용과 기대 손실 감소 비교 및 위험 감수 수준 설명 완료. 실제 실험 미수행 | 기회비용 순편익 계산과 민감도 분석 임계점 독립 재검증; ROI 및 정보 가치 가정의 근거 검토 |

## 학습 상태

자료 발행과 학습 상태는 별개입니다. Published: 자료 발행, In Progress: 학습 진행 중, Studied: 학습 완료·일부 검증 보류, Verified: 학습 및 계획된 이해도 검증 완료. 실습 생략 여부는 회고에 명시합니다. 새 발행 자료에 별도 학습 상태가 없으면 Published로 간주합니다.

| 날짜 | 상태 | 마지막 학습 위치 / 다음 단계 |
| --- | --- | --- |
| 2026-12-07 | Studied | 분할 상환 분석 추가 검증 |
| 2026-12-08 | Verified | 이론 검증 완료; 실제 성능 측정은 추후 JMH 학습에서 진행 |
| 2026-12-09 | Studied | 완료; 일관성 정의의 정밀도와 Sequential Consistency 설명을 추후 재검토 |
| 2026-12-10 | Studied | 학습 완료; HALF_OPEN 시험 호출 동작 독립 재검증 및 구현 검증 보류 |
| 2026-12-11 | Studied | 학습 완료; 기회비용 및 민감도 분석 독립 재검증 보류 |
