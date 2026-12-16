## 쉽게 말하면

**벤치마크**

정해진 환경과 작업에서 시스템이나 구성 요소의 성능을 측정하고, 기준값 또는 대안과 비교하는 방법이다.

## 설계 예시

같은 서버와 데이터에서 직렬화 라이브러리 두 개의 처리량과 CPU 사용률을 측정한다. 운영 트래픽에 가까운 조건의 처리 한계는 별도의 부하 시험에서 확인한다.

```mermaid
flowchart TD
A["조건 · 동일 서버와 입력 데이터 사용"]
B["측정 · 라이브러리 A와 B의 처리량 및 CPU"]
A --> B
C["비교 · 동일 조건에서 얻은 수치를 비교"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/부하 시험과 지연 백분위수|Load Test]]
- [[03_Resources/Technical/Dictionary/Experiment|Experiment]]
