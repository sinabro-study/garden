## 쉽게 말하면

처리하는 쪽이 감당할 수 있는 속도에 맞춰 보내는 쪽을 늦추는 방법.

## 설계 예시

소비자가 초당 100건을 처리한다면 밀린 작업이 늘 때 생산자의 전송량을 낮춘다.

```mermaid
flowchart TD
P["생산자 · 초당 150건"] --> Q["대기열 · 초당 50건씩 증가"]
Q --> C["소비자 · 초당 100건"]
Q -.->|상한 근접 신호| L["생산자 전송량을 초당 100건 이하로 제한"]
L -.-> P
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
