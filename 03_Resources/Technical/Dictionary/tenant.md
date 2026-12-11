## 쉽게 말하면

공유 서비스에서 데이터와 권한을 분리해 관리하는 고객 또는 조직 단위.

## 설계 예시

같은 예약 서비스를 A사와 B사가 사용. 각 요청에 소속 조직 식별. A사는 A사 예약 범위에서 작업.

```mermaid
flowchart TD
A["A사 사용자"] --> P["공유 예약 서비스 · 조직 확인"]
B["B사 사용자"] --> P
P -->|A사 요청| X[("A사 예약 범위")]
P -->|B사 요청| Y[("B사 예약 범위")]
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
