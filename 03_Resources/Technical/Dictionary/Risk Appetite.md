## 쉽게 말하면

**위험 선호도**

조직이 목표를 달성하기 위해 감수할 의향이 있는 위험의 종류와 수준이다. 시스템마다 업무의 중요도에 맞춰 적용한다.

## 설계 예시

운영 비용을 줄일 때 사내 보고서 갱신이 일시적으로 지연되는 위험은 감수할 수 있다. 승인된 결제 기록을 잃을 위험에는 매우 낮은 수준만 허용하므로, 결제 설계에는 별도의 복구 목표와 검증 조건을 둔다.

```mermaid
flowchart TD
A["목표 · 운영 비용 절감"] --> B["사내 보고서 · 일시적 지연 감수"]
A --> C["결제 기록 유실 · 매우 낮은 위험만 감수"]
C --> D["복구 목표 설정과 복원 검증"]
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Expected Loss|Expected Loss]]
- [[03_Resources/Technical/Dictionary/RTO와 RPO|RTO와 RPO]]
