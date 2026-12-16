## 쉽게 말하면

**데이터 분석**

기록된 데이터를 정리하고 비교해 의사결정에 필요한 패턴과 근거를 찾는 작업이다. 관찰한 연관성의 원인은 별도로 확인한다.

## 설계 예시

지난 30일의 주문 로그를 시간대별로 집계해 주문 피크와 실패율을 확인한다. 누락된 로그나 집계 방식이 결론에 미치는 영향도 살핀다.

```mermaid
flowchart TD
A["수집 · 30일간 주문 로그"]
B["집계 · 시간대별 주문량과 실패율"]
A --> B
C["활용 · 피크를 기준으로 부하 시험 조건 설정"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Experiment|Experiment]]
- [[03_Resources/Technical/Dictionary/부하 시험과 지연 백분위수|Load Test]]
