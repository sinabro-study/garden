## 쉽게 말하면

업무 데이터와 보내야 할 이벤트 기록을 같은 DB 트랜잭션에서 저장하는 방식.

## 설계 예시

주문과 출고 요청 기록을 함께 저장하고 별도 작업자가 이벤트를 발행한다. 재발행에 대비해 소비자는 중복을 처리한다.

```mermaid
sequenceDiagram
    participant A as 주문 서비스
    participant D as 주문 DB
    participant W as 발행 작업자
    participant K as 브로커
    A->>D: 주문과 보낼 이벤트를 한 트랜잭션에 저장
    D-->>A: 둘 다 커밋
    Note over A,D: 여기서 앱이 종료돼도 발행할 기록은 남음
    W->>D: 미발행 이벤트 조회
    W->>K: 주문 확정 이벤트 발행
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
