## 쉽게 말하면

**기술 실현 가능성 검증 (Proof of Concept)**

핵심 기술이 실제 제약 속에서 필요한 일을 해낼 수 있는지, 가장 작은 범위에서 확인하는 작업이다.

## 설계 예시

새 메시지 브로커를 도입하기 전에 주문 이벤트를 발행하고 브로커가 재시작된 뒤에도 소비자가 미처리 이벤트를 다시 읽을 수 있는지 검증한다.

```mermaid
flowchart TD
A["질문 · 브로커 재시작 후 미처리 이벤트를 읽을 수 있나?"]
B["검증 · 테스트 이벤트 발행 후 브로커 재시작"]
A --> B
C["판정 · 이전 위치부터 미처리 이벤트 재수신 확인"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Prototype|Prototype]]
- [[03_Resources/Technical/Dictionary/Value of Information|Value of Information]]
