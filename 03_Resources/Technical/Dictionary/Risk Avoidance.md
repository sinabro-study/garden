## 쉽게 말하면

**위험 회피**

위험을 일으키는 활동을 하지 않거나 중단해 그 활동에서 생기는 위험을 피하는 대응이다.

## 설계 예시

민감한 결제 정보를 직접 저장하는 기능을 제공하지 않고, 결제사의 호스팅 화면에서 결제를 완료하도록 설계한다. 외부 결제 의존성은 따로 검토한다.

```mermaid
flowchart TD
A["위험 원인 · 자체 시스템이 민감한 결제 정보를 보관"]
B["회피 · 직접 저장 기능 제외 및 호스팅 결제 채택"]
A --> B
C["별도 검토 · 외부 서비스 의존성 평가"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Risk Mitigation|Risk Mitigation]]
- [[03_Resources/Technical/Dictionary/Risk Transfer|Risk Transfer]]
