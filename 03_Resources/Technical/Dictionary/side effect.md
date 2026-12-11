## 쉽게 말하면

반환값 외에 외부 상태를 변경하는 효과. 결제 실행, 데이터 저장, 메시지 발행 등이 해당한다.

## 설계 예시

결제 API 호출. 결제사가 고객에게 청구. 응답을 잃어도 청구는 남을 수 있음.

```mermaid
sequenceDiagram
    participant A as 주문 API
    participant P as 결제사
    A->>P: 결제 요청
    Note over P: 고객 카드에 청구 기록 저장
    P--xA: 승인 응답 유실
    Note over A,P: 호출 결과는 불명확해도 청구 기록은 남음
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
