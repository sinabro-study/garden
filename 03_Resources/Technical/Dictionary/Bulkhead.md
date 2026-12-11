## 쉽게 말하면

한 기능의 장애가 다른 기능의 자원을 빼앗지 않도록 자원을 나누는 설계.

## 설계 예시

추천과 결제의 작업 풀을 분리하면 추천 요청이 밀려도 결제용 스레드는 남는다.

```mermaid
flowchart TD
U["쇼핑 요청"] --> R["추천 풀 · 10개 모두 대기"]
U --> P["결제 풀 · 10개 별도 확보"]
R --> X["추천 지연 또는 생략"]
P --> Y["결제는 계속 처리"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
