## 쉽게 말하면

새로 권한을 얻을 때 더 큰 번호를 발급하고, 데이터를 쓰는 곳에서 오래된 번호의 요청을 거절하는 방법.

## 설계 예시

작업자 A의 번호가 7이고 B가 8을 발급받아 쓴 뒤라면, A가 늦게 보낸 번호 7의 쓰기를 거절한다.

```mermaid
sequenceDiagram
    participant A as 작업자 A
    participant B as 작업자 B
    participant S as 저장소
    Note over A: 토큰 7 획득 후 멈춤
    B->>S: 토큰 8로 쓰기
    S-->>B: 저장 · 최신 토큰 8 기록
    A->>S: 뒤늦게 토큰 7로 쓰기
    S-->>A: 오래된 토큰이라 거부
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
