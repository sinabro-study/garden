## 쉽게 말하면

**위험 수용**

위험의 영향과 대응 비용을 검토한 뒤 남은 위험을 의도적으로 감수하는 결정이다. 책임자와 재검토 조건을 정해 기록한다.

## 설계 예시

사내 보고서가 장애 시 늦게 생성될 수 있음을 수용하고, 지연이 하루를 넘으면 운영팀이 대안을 다시 검토하도록 정한다.

```mermaid
flowchart TD
A["평가 · 보고서 지연의 업무 영향 확인"]
B["수용 · 운영 책임자가 남은 지연 위험 승인"]
A --> B
C["재검토 · 하루 초과 지연이 생기면 대응 검토"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Risk Tolerance|Risk Tolerance]]
- [[03_Resources/Technical/Dictionary/Risk Mitigation|Risk Mitigation]]
