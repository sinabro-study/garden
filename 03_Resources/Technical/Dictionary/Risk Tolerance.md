## 쉽게 말하면

**위험 허용 범위**

목표를 운영하면서 특정 위험에 대해 허용할 수 있는 편차나 한계다. 지표, 기간, 한계 초과 시의 대응을 정하면 판단에 쓸 수 있다.

## 설계 예시

주문 시스템의 월간 가용성 목표를 99.95%로 정하고 월 99.90%를 위험 허용 하한으로 정한다. 하한을 밑돌면 배포를 중단하고 개선 계획을 검토한다.

```mermaid
flowchart TD
A["목표 · 월간 가용성 99.95%"]
B["허용 하한 · 월간 가용성 99.90%"]
A --> B
C["한계 초과 · 배포를 멈추고 개선 검토"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Risk Appetite|Risk Appetite]]
- [[03_Resources/Technical/Dictionary/Risk Capacity|Risk Capacity]]
