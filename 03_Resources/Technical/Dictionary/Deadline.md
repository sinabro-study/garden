## 쉽게 말하면

하나의 작업 전체가 끝나야 하는 시각 또는 시간 한도.

## 설계 예시

주문 API의 한도가 500ms이고 이미 300ms를 썼다면 하위 호출은 남은 시간 안에 끝내야 한다.

```mermaid
sequenceDiagram
    participant U as 호출자
    participant A as 주문 API
    participant P as 결제 API
    U->>A: t=0ms · 전체 한도 500ms
    Note over A: 앞 단계에서 300ms 사용
    A->>P: t=300ms · 남은 시간 최대 200ms
    Note over U,P: t=500ms · 요청 전체의 마감
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
