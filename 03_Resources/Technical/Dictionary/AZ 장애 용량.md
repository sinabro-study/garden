## 쉽게 말하면

가용 영역 하나가 중단됐을 때 남은 영역이 감당해야 할 처리 용량.

## 설계 예시

두 영역 중 하나를 잃어도 남은 영역에서 핵심 주문 트래픽을 처리할 수 있도록 용량을 잡는다.

```mermaid
flowchart TD
U["피크 유입 · 초당 100건"] --> A["영역 A · 평소 50건"]
U --> B["영역 B · 평소 50건"]
A -.-> X["장애로 트래픽 제외"]
X --> C{"영역 B의 처리 한도"}
C -->|100건 이상| D["핵심 요청 전량 처리"]
C -->|60건| E["초당 40건 초과"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
