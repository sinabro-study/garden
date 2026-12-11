## 쉽게 말하면

데이터의 여러 버전을 관리해 각 트랜잭션에 맞는 버전을 읽게 하는 동시성 제어 방식.

## 설계 예시

재고를 수정하는 중에도 다른 요청은 자신에게 보이는 이전 버전을 조회할 수 있다.

```mermaid
sequenceDiagram
    participant A as 조회 트랜잭션
    participant D as DB
    participant B as 쓰기 트랜잭션
    A->>D: 스냅샷에서 재고 읽기
    D-->>A: 버전 1 · 재고 10
    B->>D: 재고 9로 변경 후 커밋
    Note over D: 버전 1과 버전 2 보관
    A->>D: 같은 스냅샷으로 재조회
    D-->>A: 버전 1 · 재고 10
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
