# Architecture Failure Scenarios

> 이 문서의 관점은 설계 검토용 분류이며 공인 표준 분류가 아니다. 실패는 구현 결함만이 아니라 정상 구성 요소의 지연·경쟁·용량 한계·운영 변경에서도 발생한다.

> 용어 정의는 [Technical Dictionary](../../Dictionary/README.md)를 참고한다.

## 사용법

각 시나리오를 실제 요청 경로와 데이터 경계에 대입한다. 실패 발생 원인부터 영향, 예방, 탐지, 대응, 복합 조건, 재현 순으로 검토한다. “재시도한다”는 답만으로는 부족하다. 재시도가 안전한지, 제한은 무엇인지, 성공 여부를 어떻게 아는지 함께 정의한다.

| 파일 | 관점 | 핵심 질문 |
|---|---|---|
| [Failure](./Failure.md) | 장애 |
| [Latency](./Latency.md) | 지연 |
| [Concurrency](./Concurrency.md) | 동시성 |
| [Ordering](./Ordering.md) | 순서 |
| [Duplication](./Duplication.md) | 중복 |
| [Loss](./Loss.md) | 유실 |
| [Expiration](./Expiration.md) | 만료 |
| [Saturation](./Saturation.md) | [[03_Resources/Technical/Dictionary/README#^saturation\|포화]] |
| [Recovery](./Recovery.md) | 복구 |
| [Change](./Change.md) | 변경 |

품질 목표와 지표는 [Architecture Quality Attributes](../Architecture%20Quality%20Attributes/README.md), 통합 검토 흐름은 [시스템 설계 검토 체크리스트](../System%20Design%20Review%20Checklist.md)를 참고한다. 기존 분산 처리 자료인 [멱등성](../../../../04_Archive/면접%20준비/10_단원_10_멱등성.md), [Outbox·Saga](../../../../04_Archive/면접%20준비/11_단원_11_Outbox_Saga.md), [Lock](../../../../04_Archive/면접%20준비/04_단원_04_Lock.md)도 연결해 읽는다.
