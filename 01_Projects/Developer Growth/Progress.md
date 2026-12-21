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
| 2026-12-16 | 분산 시스템 | [복제와 Quorum: 장애 이후에도 보존되는 쓰기](Daily/2026/12/2026-12-16.md) |
| 2026-12-17 | 아키텍처 | [과부하 제어: Backpressure, Load Shedding과 Deadline Budget](Daily/2026/12/2026-12-17.md) |
| 2026-12-18 | Product & Business | [Error Budget과 기술 투자 우선순위](Daily/2026/12/2026-12-18.md) |
| 2026-12-20 | 복습 | [2주차 종합 복습: 비용, 정합성, 처리량과 기술 의사결정](Daily/2026/12/2026-12-20.md) |
| 2026-12-21 | CS · 알고리즘 | [Heap, Priority Queue와 Deadline Scheduling](Daily/2026/12/2026-12-21.md) |

## 학습 회고

실습을 마친 뒤 학습자가 직접 기록합니다.

| 날짜 | 설명할 수 있는 내용 | 실습 결과 | 다음 질문 |
| --- | --- | --- | --- |
| 2026-12-07 | Studied (학습 완료, 이해도 검증 일부 보류). Sliding Window, FIFO 큐, 만료 경계와 정렬 불변식, 전체 O(N) 및 공간 O(K) | Kotlin 구현 코드 검토 통과; 실제 테스트 실행 결과는 확인되지 않음 | 분할 상환 분석의 총합 증명, 상수와 입력 변수 구분, 개별 반복 최악 O(K)와 전체 O(N) 구분을 동적 배열 또는 두 스택 큐로 재검증 |
| 2026-12-08 | Studied (이론 이해도 검증 완료). CPU Cache 계층, Cache Line, Hit/Miss, 공간적·시간적 지역성, LRU와 Working Set, JVM IntArray(int[]) 및 Array<Int>/ArrayList<Int>의 Boxing·참조 배치 차이. 전날 분할 상환 분석 복습: 개별 원소 삭제 O(1), 총 삭제 횟수는 삽입 횟수 이하 | 이론 문제 검증: stride 16에서 Hit 0%, 데이터 활용률 6.25%; 2라인 LRU에서 정방향·역방향 순회 총 Miss 6회, Hit Ratio 95.3125%. JVM 자료구조 비교 정답. 실제 성능 측정은 생략 | 입력 크기 정의와 바이트/원소 단위 구분을 주의하고, JVM 성능 최적화 학습 시 JMH 및 순차·간격 접근 벤치마크 재방문 |
| 2026-12-09 | Studied (완료, 일관성 정의의 정밀도는 추후 검토). Linearizability는 각 연산을 호출~응답 구간 안의 한 시점에 배치하고 실시간 선후관계를 보존하며, Sequential Consistency는 각 클라이언트의 프로그램 순서를 보존하는 단일 전체 순서를 요구한다. Eventual Consistency는 추가 쓰기가 없고 복제·충돌 해결이 진행되면 결국 수렴하지만 수렴 시한이나 최신 읽기를 보장하지 않는다. | 최종 퀴즈: (1) A: 다른 클라이언트의 완료된 W(1) 뒤 R→0은 linearizability에서 불허; sequential consistency와 eventual consistency에서는 허용 가능. 12-13 복습에서 네 사례의 허용 여부를 모두 정확히 판정함. (2) B: A의 W와 겹치는 R→0은 linearizability·sequential consistency에서 허용 가능. Eventual consistency도 허용. (3) C: 자신의 W 완료 뒤 R→0은 linearizability·sequential consistency에서 불허; eventual consistency는 수렴 전 stale read를 허용. (4) D: 완료된 R→1 뒤 같은 클라이언트의 R→0은 linearizability와 sequential consistency에서 불허(단조 읽기도 위반), eventual consistency는 중간 역행을 허용. 네트워크 분할 설계: Region B는 상품 조회를 우선 제공해 기존 Replica의 가용성을 유지한다. 다만 데이터가 오래됐을 수 있음을 감수한다. 구매 요청은 write이므로 Primary가 있는 Region A로 보내며, 분할로 도달할 수 없고 요청 미전송이 확실하면 거부한다. 전송 후 응답 유실은 결과 미확정으로 처리한다. 재고가 남아 보여도 구매하지 못하는 UX는 나쁘지만, stale 재고에 기반해 접수한 구매를 나중에 처리하는 것보다 낫다고 판단했다. 장애 지역을 앱 인스턴스 위치만으로 추정하지 말고 Region A 호출 실패/Circuit Breaker 신호로 관측하되, 최종 구매 가능 여부는 서버가 권위 있게 판정한다. 연결 복구 후 Primary를 권위 있는 원본으로 삼아 복제 진행 위치와 누락을 확인한다. 상품별 버전 비교만으로 복제 전체의 완전성을 보장하지는 못한다. Replica 지연 해소를 기다리느라 Primary 복구 뒤 구매까지 계속 막지는 않는다. 구매 직후 최소 버전 읽기와 DB atomic update 설계 논의도 진행했으며 실제 구현은 검증하지 않음. | 일관성 정의의 정확성, 특히 Sequential Consistency 설명 및 Eventual Consistency의 전제·범위는 추후 재검토. 네트워크 분할 중 가용성·구매 정책의 사용자 경험과 장애 판정 구현을 추가 검토 |
| 2026-12-10 | 장애 격리, 공유 자원, Bulkhead, Little's Law, Timeout과 취소, Retry 증폭, Circuit Breaker, 분산 Rate Limiter, Quota Leasing | H: 최대 100대 기준 12 RPS 정적 fallback 선택; 가용성 희생과 혼재 모드·롤링 배포·burst 위험 검토. Bulkhead 50개 및 2초 응답에서 25 RPS 정답. HALF_OPEN 20대 × 5 = 100건 교정 후 정답; 시험 호출 자체 생성 오개념은 설명으로 교정. 여섯 개념 정의 재정리 완료. 실제 구현 미검증 | HALF_OPEN은 실제 유입 요청을 허용한다는 점 독립 재검증; fallback 전환 안전성 및 실제 부하 테스트 추후 검증 |

| 2026-12-11 | ROI, TCO, 기회비용, 민감도 분석, 정보의 가치, 기대 손실, Risk Appetite/Capacity, 수요 조절과 비즈니스 제약 | 이벤트 투자 기간·공헌이익률·외부 처리량 제약을 식별하고 판매 회차 분리 및 사전 검증 대안 제시. 최대 대기 5분 기준 최소 6,667 RPS 정답; Queue 적재량과 소진 시간은 교정. TCO 계산 정답, 기회비용은 순편익 기준으로 교정, 민감도 분석은 추가 설명 후 변수 변경의 의미를 재진술. 정보 획득 비용과 기대 손실 감소 비교 및 위험 감수 수준 설명 완료. 실제 실험 미수행 | 기회비용 순편익 계산과 민감도 분석 임계점 독립 재검증; ROI 및 정보 가치 가정의 근거 검토 |

| 2026-12-12 | Sliding Window Log, 분할 상환 분석, 동시성·락, Rate Limiter 지표, Redis ZSET·Span·Lua, 멱등성·만료, 복제 유실·Failover, 정책 전환과 경제성 | Kotlin 단일 JVM 구현 및 경계값·100개 동시 요청 테스트 통과(학습자 실행 보고, 독립 실행 미수행). 부하별 허용·거부 비율과 Fail Fast 효과 이론 검토. 비동기 복제 유실 200건으로 최대 1,400건 허용 가능함을 정확히 설명. Local/Redis 혼재 및 Cooldown 반례 검토; 가상 경제성 비교 후 계약 준수를 필수 제약으로 교정. 실제 k6 및 분산 장애 테스트 미수행 | 실제 부하·장애 검증, 전환 중 호출 중단 및 혼재 방지, 허용 결정 멱등성과 실제 외부 호출 제한 구분, ROI 가정 검증 |

| 2026-12-13 | 1주차 종합 복습: 분할 상환, CPU Cache, 일관성, 장애 격리, ROI, Rate Limiter, 재고 불변식, 멱등성, Graceful Degradation | Cache 계산 및 일관성 네 사례 독립 정답. HALF_OPEN 호출 수와 실제 유입 요청 동작 독립 재검증 통과. 분할 상환 O(1) 증명, Bulkhead 처리량, ROI 순편익 기준은 교정 또는 힌트 필요. 혼재 전환 1,800 RPS와 일괄 전환 위험 정답; 신규 호출 차단 및 마지막 실제 호출 기준 Cooldown 보완. 기능별 일관성 정책과 DB 부하 제한 설명; 최신 재고 미확보 시 숫자 미표시는 설명 후 이해. Atomic Update만으로 중복 방지 불가 및 Timeout 결과 미확정 정답; 멱등키·Unique Constraint와 기록만 성공한 경우의 구매 누락 보완. 새 실습 실행 없음 | 분할 상환 독립 증명, ROI·기회비용·민감도 임계점, 처리량과 동시성 계산, 분산 전환 및 멱등성 장애 검증. JVM 측정·k6·분산 장애 테스트 미수행 |

| 2026-12-14 | 두 스택 큐, FIFO 불변식, 총합 분석, 잠재 함수 분석, 최악 지연과 분할 상환 비용, 복합 연산 원자성, Lock 경합 및 테스트 설계 | FIFO 상태 추적과 동시성 반례, 공통 Lock 선택 독립 정답. 총합 비용 상한과 잠재량 변화 계산은 교정 후 이해; 독립 증명 추가 필요. ReentrantLock 기반 Kotlin 구현 코드 리뷰 통과, 순차 상태 추적 6개 정답. Producer/Consumer 동시 실행 테스트의 조기 종료 반례 도출 및 Producer 종료 확인 후 dequeue 수행으로 교정. Lock 대기 병목 식별 정답; 측정 지점 및 원인 규명 지표는 설명 필요. 실제 컴파일·테스트·성능 측정 미확인 | 총합 및 잠재 함수 독립 증명, 중복·빈 큐·동시 실행 테스트, Lock 대기와 점유 시간 분리 측정, 이동 개수와 지연 상관관계 검증 |

| 2026-12-15 | MESI, True/False Sharing, Volatile, 원자성, AtomicLong/LongAdder, CAS Retry Loop, 성능 가설 검증 | MESI 상태·Lost Update·CAS 비용 55회/실패 45회/O(N²) 독립 정답. CAS 쿠폰 구현 교정 후 코드 리뷰 통과(컴파일·동시성 테스트 미확인). Apple M3 Pro, sysctl Cache Line 128B 확인. 학습자 실행 보고: gap 0/1/8/16 중앙값 7.256/7.065/3.650/2.813ms; gap 0~32 추가 측정에서 비단조 분포 관측. 최종 분포 p50 6.991/7.011/2.853/2.759ms, 표본 수 미확인(p95=p99=max). 배열 정렬·코어 배치 및 인과관계 미검증. 모니터링 LongAdder, 제한 판단 Sliding Window Log+Lock 선택 정답; CAS와 시간 범위 불변식 구분 완료 | 표본 수·배열 배치·코어 배치 확인, JMH 재검증, CAS 동시성 테스트, 허용 결정과 실제 호출 시점 차이 검토 |

| 2026-12-16 | 비동기 복제와 ACK·내구성 구분, Quorum 교집합·가용성, Single Leader, Lost Update, Commit, Term, Split Brain | INCR의 원자성과 장애 후 복제 유실 구분 정답. 교집합 판정과 읽기 중심 정책 선택 통과; 최대 허용 장애 수는 설명 후 N−W 계산 독립 정답. 동시 쓰기의 버전 충돌, 미커밋 쓰기와 커밋 보존의 차이, 2:3 네트워크 분할에서 쓰기·선출 가능 여부 및 상위 Term 확인 후 Follower 전환 정답. 동일 Term 과반수 교집합과 1회 투표 조건은 설명으로 보완. Daily B의 실제 호출 경계 및 C의 epoch·테스트 설계는 별도 검증하지 않았으며 실습 미수행 | Quorum 교집합만으로 선형화 가능성이 보장되지 않는 이유, Raft 로그·커밋·선출 규칙, 실제 호출 기준 cooldown과 fencing 테스트를 추후 검증 |

| 2026-12-17 | Backpressure, Load Shedding, Bounded Queue, Deadline Budget, Bulkhead, 기능별 admission, 복구 ramp-up 및 Retry Budget | Queue 포화·거부·소진·개별 대기 시간 계산 교정 후 추가 문제 통과; 처리율 기반 대기열 용량은 일부 교정. Kotlin ArrayBlockingQueue 기반 접수와 소비 설계 및 Deadline 검증·예외 처리 코드 리뷰 진행. 포화·만료·예외·동시 접수 테스트 시나리오 확인, 실제 테스트 코드 실행 및 가짜 시계·장벽 검증 보류. 기능별 결제 우선 제한과 HPA 반례 독립 정답; 자원 격리와 점진적 복구는 설명 보완. 재시도 100 RPS 상한 정답, 결과 미확정과 동일 멱등키 및 p99 지표는 추가 설명으로 보완 | Queue 계산 독립 재검증, 가짜 시계 기반 만료 테스트와 동시 접수 테스트 실제 실행, 기능별 자원 격리 및 복구 지표 검증 |

## 학습 상태

자료 발행과 학습 상태는 별개입니다. Published: 자료 발행, In Progress: 학습 진행 중, Studied: 학습 완료·일부 검증 보류, Verified: 학습 및 계획된 이해도 검증 완료. 실습 생략 여부는 회고에 명시합니다. 새 발행 자료에 별도 학습 상태가 없으면 Published로 간주합니다.

| 날짜 | 상태 | 마지막 학습 위치 / 다음 단계 |
| --- | --- | --- |
| 2026-12-07 | Studied | 분할 상환 분석 추가 검증 |
| 2026-12-08 | Verified | 이론 검증 완료; 실제 성능 측정은 추후 JMH 학습에서 진행 |
| 2026-12-09 | Studied | 완료; 12-13 네 사례 판정 독립 재검증 통과, 정의 정밀도 추가 복습 |
| 2026-12-10 | Studied | 학습 완료; 12-13 HALF_OPEN 독립 재검증 통과, 구현 검증 보류 |
| 2026-12-11 | Studied | 학습 완료; 기회비용 및 민감도 분석 독립 재검증 보류 |
| 2026-12-12 | Studied | 단일 JVM 테스트 통과(학습자 보고); 실제 k6 및 분산 장애 검증 보류 |
| 2026-12-13 | Studied | 1주차 7/7 학습 완료; 분할 상환·경제성·자원 계산 추가 복습 및 실제 분산 검증 보류 |
| 2026-12-14 | Studied | 2주차 Day 1 학습 완료; 코드 리뷰 및 FIFO 추적 통과, 분할 상환 독립 증명과 실제 테스트·성능 측정 보류 |
| 2026-12-15 | Studied | 2주차 Day 2 완료; JVM 탐색 실험 수행, 인과관계 및 CAS 테스트 추가 검증 필요 |
| 2026-12-16 | Studied | 복제·Quorum 및 Leader 선출 기본 학습 완료; Daily B/C 및 Raft 세부 검증 보류 |
| 2026-12-17 | Studied | 2주차 Day 4 학습 완료; 실제 테스트와 일부 계산·복구 지표 독립 검증 보류 |
