## 쉽게 말하면

특정 작업이나 응답을 기다리는 최대 시간.

## 설계 예시

아래 예시에서 결제사는 요청을 보낸 뒤 150ms에 승인을 저장한다. 응답은 네트워크 지연으로 260ms에 도착하지만, 주문 API는 200ms에 기다리기를 끝낸다.

```mermaid
sequenceDiagram
    participant A as 주문 API
    participant P as 결제사
    A->>P: 0ms · 주문 42 결제 요청
    Note over P: 150ms · 승인 저장 완료
    Note over A: 200ms · 응답 대기 종료
    P-->>A: 260ms · 승인 응답 도착
    Note over A: 이 호출에서는 이미 응답을 기다리지 않음
    A->>P: 같은 요청 키로 결과 확인
    P-->>A: 주문 42의 기존 승인 반환
```

200ms 시점에 주문 API가 아는 사실은 응답을 제때 받지 못했다는 것이다. 결제 결과가 확인되기 전에는 보류 상태로 두고, 결제사가 지원하는 경우 [[03_Resources/Technical/Dictionary/멱등성 키|같은 요청 키]]를 재사용하거나 승인 결과를 조회한다.

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
