## 쉽게 말하면

Time To Live의 약자. 캐시나 세션 같은 값이 유효한 기간.

## 설계 예시

상품 캐시에 TTL 60초를 주면 만료 뒤 다음 조회에서 원본을 다시 확인할 수 있다.

```mermaid
flowchart TD
A["0초 · 캐시에 상품 저장"] --> Q{"조회 시점"}
Q -->|30초| B["유효 · 캐시에서 응답"]
Q -->|60초 이후| C["만료 · 원본 조회 후 다시 저장"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
