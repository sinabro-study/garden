## 쉽게 말하면

주문이나 성공 요청처럼 업무 가치의 기준이 되는 한 단위의 수익과 비용을 보는 방식.

## 설계 예시

서버 비용이 비슷해도 성공 주문이 절반으로 줄면 주문당 인프라 비용은 두 배가 된다.

```mermaid
flowchart TD
C["인프라 비용 10만원"] --> A["성공 주문 1,000건"]
C --> B["성공 주문 500건"]
A --> X["100원 / 성공 주문 1건"]
B --> Y["200원 / 성공 주문 1건"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
