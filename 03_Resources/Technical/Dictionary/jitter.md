## 쉽게 말하면

재시도나 갱신 시점에 무작위 편차를 주어 여러 클라이언트의 동시 실행을 분산하는 방식.

## 설계 예시

세 요청이 모두 1초 뒤 재시도 예정. 각 요청에 다른 무작위 지연 추가. 1.1초 / 1.3초 / 1.7초로 분산.

```mermaid
flowchart TD
A["세 요청이 동시에 실패"] --> B["기본 대기 1초"]
B -->|편차 0.1초| X["요청 A · 1.1초에 재시도"]
B -->|편차 0.3초| Y["요청 B · 1.3초에 재시도"]
B -->|편차 0.7초| Z["요청 C · 1.7초에 재시도"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
