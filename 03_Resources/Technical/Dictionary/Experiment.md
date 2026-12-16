## 쉽게 말하면

**실험**

가설을 세우고 조건을 통제해 관찰한 결과로 가설을 판단하는 방법이다. 시작 전에 지표와 판정 기준을 정한다.

## 설계 예시

이미지 압축이 주문 페이지를 빠르게 만든다는 가설을 세운다. 같은 조건에서 기존 방식과 압축 방식을 비교해 p95 지연과 오류율을 본다.

```mermaid
flowchart TD
A["가설 · 이미지 압축으로 페이지 p95 지연이 감소"]
B["비교 · 같은 조건으로 기존 방식과 압축 방식 측정"]
A --> B
C["판정 · p95 개선 및 오류율 기준 충족 여부"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Benchmark|Benchmark]]
- [[03_Resources/Technical/Dictionary/Data Analysis|Data Analysis]]
