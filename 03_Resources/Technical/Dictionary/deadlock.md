## 쉽게 말하면

여러 작업이 서로가 보유한 자원을 기다리는 순환을 형성해 진행하지 못하는 상태.

## 설계 예시

요청 A가 상품 1 잠금. 요청 B가 상품 2 잠금. A와 B가 서로의 잠금을 기다림.

```mermaid
flowchart TD
A["트랜잭션 A · 재고 1 잠금 보유"] -->|B가 가진 재고 2 필요| B["트랜잭션 B · 재고 2 잠금 보유"]
B -->|A가 가진 재고 1 필요| A
B -.-> C["DB가 순환을 끊기 위해 한 트랜잭션 롤백"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
