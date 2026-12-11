## 쉽게 말하면

열이나 열 조합의 값이 서로 중복되지 않도록 DB가 강제하는 제약.

## 설계 예시

결제 요청 키에 유일 제약을 걸면 동시에 같은 키가 들어와도 레코드 두 개가 커밋되지 않는다.

```mermaid
sequenceDiagram
    participant A as 요청 A
    participant B as 요청 B
    participant D as DB
    A->>D: 결제 키 K42로 INSERT
    B->>D: 같은 K42로 INSERT
    D-->>A: 한 건 커밋
    D-->>B: K42 중복 오류
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
