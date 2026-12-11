## 쉽게 말하면

이벤트를 파티션 로그에 저장하고 생산자와 소비자가 비동기로 교환하도록 하는 분산 이벤트 스트리밍 플랫폼.

## 설계 예시

주문 서비스가 이벤트 발행. Kafka 로그에 이벤트 보관. 출고 서비스가 로그를 읽어 처리.

```mermaid
sequenceDiagram
    participant O as 주문 서비스
    participant K as Kafka 로그
    participant S as 출고 서비스
    O->>K: 주문 42 확정 이벤트 발행
    K-->>O: 로그에 기록됨
    Note over K: 출고 서비스가 잠시 멈춰도 보관 기간 내 이벤트는 남음
    S->>K: 다음 이벤트 읽기
    K-->>S: 주문 42 확정 이벤트
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
