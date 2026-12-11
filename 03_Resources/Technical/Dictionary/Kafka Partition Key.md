## 쉽게 말하면

Kafka 생산자가 메시지를 어느 파티션으로 보낼지 정할 때 쓰는 키.

## 설계 예시

주문 ID를 키로 써 같은 주문 이벤트를 같은 파티션에 배치한다. 처리 결과에도 순서가 필요하면 소비자의 병렬 처리와 재시도를 함께 검토한다.

```mermaid
flowchart TD
A["주문 42 승인"] -->|키 42| P["파티션 0 · 승인 → 취소"]
B["주문 42 취소"] -->|키 42| P
C["주문 17 승인"] -->|키 17| Q["파티션 1"]
P --> D["같은 파티션의 기록 순서로 읽음"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
