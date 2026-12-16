## 쉽게 말하면

**프로토타입**

제품이나 기능의 일부를 미리 만들어 설계 아이디어와 사용자 경험을 확인하는 시제품이다.

## 설계 예시

실제 결제 연동 전에 주문 확인 화면을 클릭할 수 있게 만든다. 사용자가 금액을 수정하고 결제를 확정하는 경로를 찾는지 관찰한다.

```mermaid
flowchart TD
A["제작 · 결제 화면 클릭 시제품"]
B["관찰 · 사용자가 금액을 수정하고 결제 확정"]
A --> B
C["수정 · 사용자가 막힌 버튼 위치와 문구 개선"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/PoC|PoC]]
- [[03_Resources/Technical/Dictionary/Experiment|Experiment]]
