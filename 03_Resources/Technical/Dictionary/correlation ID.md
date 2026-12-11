## 쉽게 말하면

여러 로그·요청·처리 단계가 같은 업무 흐름에 속함을 연결하는 식별자.

## 설계 예시

주문 API 로그: ID req-42. 결제 호출 로그: ID req-42. 같은 ID로 두 서비스 로그 찾기.

```mermaid
flowchart TD
A["사용자 주문 요청 · req-42"] --> B["주문 API 로그 · req-42"]
A --> C["결제 호출 로그 · req-42"]
B --> D["req-42로 두 로그를 함께 검색"]
C --> D
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
