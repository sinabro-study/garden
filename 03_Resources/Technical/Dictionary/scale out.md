## 쉽게 말하면

실행 인스턴스나 노드 수를 늘려 처리 용량을 확장하는 방식. 공유 데이터베이스·캐시·네트워크가 병목이면 확장 효과가 제한된다.

## 설계 예시

주문 작업자 1대가 요청 처리. 작업자 2대를 추가. 요청을 작업자 3대에 분산.

```mermaid
flowchart TD
A["주문 요청 유입"] --> L["요청 분배"]
L --> B["기존 작업자 1"]
L --> C["추가 작업자 2"]
L --> D["추가 작업자 3"]
B --> S[("공유 DB")]
C --> S
D --> S
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
