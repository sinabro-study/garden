## 쉽게 말하면

Single Point of Failure의 약자. 하나가 멈추면 핵심 기능까지 중단되는 단일 장애점.

## 설계 예시

서버가 세 대여도 모두 같은 인증 서버만 사용하면 그 인증 서버가 주문의 SPOF가 될 수 있다.

```mermaid
flowchart TD
A["주문 서버 A"] --> S["인증 서버 한 대"]
B["주문 서버 B"] --> S
C["주문 서버 C"] --> S
S -->|인증 서버 중단| X["세 주문 서버 모두 로그인 요청 처리 불가"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
