## 쉽게 말하면

호출 실패가 계속될 때 잠시 호출을 멈추고 제한된 시험 호출로 복구를 확인하는 장치.

## 설계 예시

추천 호출이 연속 실패하면 매번 응답을 기다리는 대신 추천을 잠시 생략한다.

```mermaid
stateDiagram-v2
    state "닫힘 · 정상 호출" as Closed
    state "열림 · 즉시 차단" as Open
    state "반열림 · 일부 시험 호출" as Half
    [*] --> Closed
    Closed --> Open: 실패 임계치 도달
    Open --> Half: 대기 시간 경과
    Half --> Closed: 시험 성공
    Half --> Open: 시험 실패
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
