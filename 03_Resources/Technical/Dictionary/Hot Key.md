## 쉽게 말하면

요청이 유독 많이 집중되는 데이터 키.

## 설계 예시

대부분의 조회가 한 인기 상품에 몰리면 전체 서버에 여유가 있어도 그 키를 처리하는 곳은 포화될 수 있다.

```mermaid
flowchart TD
A["상품 A 조회 · 90%"] --> X["노드 1 · 포화"]
B["상품 B 조회 · 5%"] --> Y["노드 2 · 여유"]
C["상품 C 조회 · 5%"] --> Z["노드 3 · 여유"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
