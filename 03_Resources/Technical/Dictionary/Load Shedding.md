## 쉽게 말하면

시스템이 감당할 수 없는 유입 작업을 일부 거부해 남은 작업의 처리를 보호하는 방법.

## 설계 예시

보고서 요청을 먼저 제한해 주문 확인에 쓸 용량을 확보한다.

```mermaid
flowchart TD
A["피크 트래픽 · 처리 한도 도달"] --> Q{"새 요청의 우선순위"}
Q -->|주문 확인| O["확보한 용량으로 처리"]
Q -->|대용량 보고서| X["즉시 거절 · 재시도 안내"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
