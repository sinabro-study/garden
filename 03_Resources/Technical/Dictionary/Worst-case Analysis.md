## 쉽게 말하면

**최악의 경우 분석**

검토 범위 안에서 결과가 가장 나빠지는 조건을 찾아 버틸 수 있는지 확인하는 방법이다. 어떤 장애 조합과 기간을 가정했는지 명시한다.

## 설계 예시

가용 영역 한 곳이 피크 시간에 30분 동안 중단되는 상황을 가정하고, 남은 용량으로 승인된 주문을 잃지 않고 처리할 수 있는지 평가한다.

```mermaid
flowchart TD
A["장애 조건 · 피크 시간에 가용 영역 하나 중단"]
B["영향 · 남은 용량과 주문 적체 추정"]
A --> B
C["판단 · 주문 유실과 복구 목표 확인"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Scenario Analysis|Scenario Analysis]]
- [[03_Resources/Technical/Dictionary/Risk Capacity|Risk Capacity]]
