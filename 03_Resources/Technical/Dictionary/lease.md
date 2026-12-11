## 쉽게 말하면

정해진 시간 동안만 유효한 임시 소유권 또는 잠금. 만료된 뒤 이전 소유 작업이 계속 실행될 수 있으므로 fencing token 같은 추가 보호가 필요할 수 있다.

## 설계 예시

작업자 A가 30초 동안 처리 권한 획득. 권한 만료 / 작업자 A는 아직 실행 중. 작업자 B가 권한 획득 → 쓰기 보호 필요.

```mermaid
sequenceDiagram
    participant A as 작업자 A
    participant L as 권한 관리
    participant B as 작업자 B
    L-->>A: 30초 유효한 권한 부여
    Note over A,L: 30초 경과 · A는 아직 실행 중
    L-->>B: B에 새 권한 부여
    Note over A,B: A가 계속 쓰지 못하도록 저장소에서 권한을 검사해야 함
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
