## 쉽게 말하면

문제를 수정한 새 버전이나 후속 변경을 적용해 정상 상태로 진행하는 대응.

## 설계 예시

새 버전에서 주문 오류 발견. 오류를 고친 후속 버전 준비. 수정 버전 배포로 정상화.

```mermaid
flowchart TD
A["버전 2에서 주문 오류"] --> B["현재 스키마와 호환되는 수정 작성"]
B --> C["버전 3 배포"]
C --> D{"주문 오류 감소?"}
D -->|예| E["수정 버전 유지"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
