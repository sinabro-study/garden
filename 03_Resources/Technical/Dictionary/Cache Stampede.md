## 쉽게 말하면

많은 요청이 동시에 캐시에서 값을 찾지 못해 원본에 몰리는 현상.

## 설계 예시

인기 상품 캐시가 만료된 순간 수백 요청이 같은 상품을 DB에 조회한다.

```mermaid
flowchart TD
A["인기 상품 캐시 만료"] --> R1["요청 1 · 캐시 미스"]
A --> R2["요청 2 · 캐시 미스"]
A --> R3["요청 3 · 캐시 미스"]
R1 --> D[("같은 상품을 원본 DB에 조회")]
R2 --> D
R3 --> D
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
