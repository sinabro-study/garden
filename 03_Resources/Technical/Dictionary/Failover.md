## 쉽게 말하면

장애가 난 구성 요소의 역할이나 트래픽을 대체 구성 요소로 넘기는 작업.

## 설계 예시

쓰기 DB가 멈추면 이전 DB의 쓰기를 막고 복제본을 승격한다. 전환 전에 아직 복제되지 않은 쓰기가 있는지 확인한다.

```mermaid
flowchart TD
A["평소 · 주 DB에 쓰기"] --> B["주 DB 장애 감지"]
B --> C["기존 주 DB가 쓰지 못하게 격리"]
C --> D["복제본의 반영 지점 확인"]
D --> E["복제본 승격"]
E --> F["앱의 쓰기 경로 전환"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Failure Scenarios|Failure Scenarios]]
