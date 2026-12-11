## 쉽게 말하면

복제 지연이나 캐시 갱신 지연 때문에 최신 쓰기보다 이전 상태를 반환하는 읽기. 허용 여부와 허용 시간을 업무별로 정한다.

## 설계 예시

주 DB에서 주문 상태를 승인으로 변경. 복제 DB에 변경이 아직 도착하지 않음. 복제 DB 조회는 이전 대기 상태 반환.

```mermaid
sequenceDiagram
    participant A as 주문 API
    participant P as 주 DB
    participant R as 복제 DB
    A->>P: 상태를 승인으로 저장
    P-->>A: 저장 완료
    A->>R: 주문 상태 조회
    R-->>A: 결제 대기 · 과거 값
    P-->>R: 뒤늦게 승인 변경 반영
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
