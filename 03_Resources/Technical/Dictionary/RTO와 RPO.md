## 쉽게 말하면

RTO는 서비스 복구까지 허용하는 시간이다. RPO는 복구 시 허용하는 데이터 손실을 시간으로 표현한 목표다.

## 설계 예시

RTO 30분과 RPO 5분 목표라면 30분 안에 서비스를 되살리고 잃을 수 있는 변경을 장애 직전 5분 범위로 제한한다.

```mermaid
flowchart TD
A["13:55 · 복구 가능한 마지막 데이터"] -->|RPO 범위 · 최대 5분 손실| B["14:00 · 장애 발생"]
B -->|RTO 범위 · 최대 30분 중단| C["14:30 · 서비스 재개 목표"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
