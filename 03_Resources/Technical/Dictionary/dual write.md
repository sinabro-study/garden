## 쉽게 말하면

하나의 업무에서 서로 다른 저장소나 시스템에 각각 쓰는 방식. 두 쓰기가 원자적이지 않으면 일부만 성공할 수 있다.

## 설계 예시

주문 DB에 저장 성공. 이벤트 발행 실패. 주문은 있지만 출고 요청은 없음.

```mermaid
flowchart TD
A["주문 확정"] --> B["DB 저장 성공"]
B --> Q{"이벤트 발행 성공?"}
Q -->|예| C["출고 서비스가 주문 확인"]
Q -->|실패| D["DB 주문은 남지만 출고 착수 못함"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
