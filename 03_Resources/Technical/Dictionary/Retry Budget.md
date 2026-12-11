## 쉽게 말하면

일정 기간이나 전체 요청 대비 허용하는 재시도 총량.

## 설계 예시

정상 요청 100건당 재시도 5건을 허용하면 장애 중 재시도가 요청량을 크게 늘리는 것을 막을 수 있다.

```mermaid
flowchart TD
A["관측 창 · 원 요청 100건"] --> B["허용 재시도 5건"]
B --> C{"남은 예산이 있는가?"}
C -->|예| D["재시도 1회 사용"]
C -->|아니오| E["추가 재시도 중단"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
