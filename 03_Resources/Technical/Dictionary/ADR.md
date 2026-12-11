## 쉽게 말하면

Architecture Decision Record의 약자. 설계 선택과 그 배경, 검토한 대안, 감수할 영향을 남기는 기록.

## 설계 예시

결제 중복을 막기 위해 어떤 경계에 요청 키를 저장하고 언제 이 결정을 다시 볼지 남긴다.

```mermaid
flowchart TD
A["결제 응답 유실"] --> B{"재요청을 어떻게 처리할까?"}
B --> C["재요청 금지 · 결제 성공 여부를 모름"]
B --> D["같은 결제 키 사용 · 제공자가 키를 지원해야 함"]
D --> E["ADR 기록 · 선택 이유와 지원 중단 시 재검토 조건"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
