## 쉽게 말하면

문제 발생 시 코드·설정 등을 이전 상태로 되돌리는 대응. 이미 변경된 데이터나 외부 부작용은 별도 복구가 필요할 수 있다.

## 설계 예시

새 버전 배포 뒤 오류 증가. 이전 버전으로 트래픽 전환. 응답 정상화 / 이미 쓴 데이터 별도 확인.

```mermaid
flowchart TD
A["버전 2 배포 후 오류 증가"] --> B["트래픽을 버전 1로 되돌림"]
A --> C["버전 2에서 이미 쓴 주문 데이터"]
B --> D["코드 동작은 이전 상태"]
C --> E["기존 버전과 데이터 호환 여부 별도 확인"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
