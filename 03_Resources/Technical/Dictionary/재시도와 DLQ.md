## 쉽게 말하면

재시도는 실패 작업을 다시 실행하는 것이다. DLQ는 계속 실패한 메시지를 별도로 보관하는 큐다.

## 설계 예시

주소 형식이 잘못된 출고 메시지를 몇 차례 실패 후 DLQ에 보관하고 수정한 뒤 다시 처리한다.

```mermaid
flowchart TD
A["출고 메시지 처리"] --> Q{"성공했는가?"}
Q -->|예| S["처리 완료"]
Q -->|아니오| R{"재시도 횟수가 남았는가?"}
R -->|예| A
R -->|아니오| D["DLQ에 보관 · 원인 수정 후 재처리"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
