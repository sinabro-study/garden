## 쉽게 말하면

소프트웨어 구성 요소가 정해진 요청·응답 계약으로 기능을 호출하는 인터페이스. 외부 API는 인증, 버전, 오류 형식, 제한 정책까지 계약에 포함할 수 있다.

## 설계 예시

앱: 주문 42 조회 요청. 주문 API: 주문 42 찾기. 앱: 주문 상태 응답 받음.

```mermaid
sequenceDiagram
    participant A as 쇼핑 앱
    participant B as 주문 API
    participant C as 주문 저장소
    A->>B: 주문 42의 상태 요청
    B->>C: 주문 번호로 데이터 조회
    C-->>B: 배송 중
    B-->>A: status = SHIPPING
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
