## 쉽게 말하면

**시나리오 분석**

서로 연결된 여러 가정을 한 묶음으로 바꿔, 상황별 결과를 비교하는 방법이다. 예를 들어 주문량과 배송비가 함께 달라지는 경우를 각각 비교한다.

## 설계 예시

기준 시나리오에서는 주문량과 배송비가 그대로다. 성장 시나리오에서는 주문량이 늘고 단위 배송비가 낮아진다. 악화 시나리오에서는 주문량이 줄고 배송비가 오른다. 각 상황에서 자동화 투자 후 순편익을 비교한다.

```mermaid
flowchart TD
A["기준 · 현재 주문량과 배송비"]
B["성장 · 주문 증가와 단위 배송비 하락"]
A --> B
C["악화 · 주문 감소와 단위 배송비 상승"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Sensitivity Analysis|Sensitivity Analysis]]
- [[03_Resources/Technical/Dictionary/Worst-case Analysis|Worst-case Analysis]]
