## 쉽게 말하면

같은 과거 값을 읽은 요청들이 차례로 덮어써 먼저 반영한 변경이 사라지는 현상.

## 설계 예시

두 요청이 재고 10을 읽고 각각 1개를 판매한 뒤 모두 9를 저장하면 한 차감이 사라진다.

```mermaid
sequenceDiagram
    participant A as 요청 A
    participant B as 요청 B
    participant S as 재고 DB
    S-->>A: 재고 10
    S-->>B: 재고 10
    A->>S: 1개 판매 후 9 저장
    B->>S: 과거 값 10에서 계산한 9 저장
    Note over S: 두 건 팔렸지만 재고 9 · 한 차감이 사라짐
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
