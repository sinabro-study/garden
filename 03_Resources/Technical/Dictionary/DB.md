## 쉽게 말하면

데이터를 저장하고 조회·변경하는 데이터베이스 시스템. 이 문서들의 MySQL 예시는 관계형 데이터베이스를 가리킨다.

## 설계 예시

주문 42 저장 요청. DB에 주문 상태 기록. 나중에 번호로 주문 조회.

```mermaid
sequenceDiagram
    participant A as 주문 서비스
    participant D as DB
    A->>D: 주문 42를 결제 대기로 저장
    D-->>A: 저장 완료
    Note over A: 서비스가 재시작돼도 DB 기록은 유지
    A->>D: 주문 42 조회
    D-->>A: 결제 대기
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
