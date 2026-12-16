## 쉽게 말하면

**위험 완화**

위험이 발생할 가능성이나 발생했을 때의 영향을 낮추는 대응이다. 조치 후에도 남는 위험을 다시 평가한다.

## 설계 예시

결제 응답 유실에 대비해 같은 요청 키의 결과를 재사용하도록 설계한다. 결제사가 요청 키를 지원하지 않는 조건은 남은 위험으로 검토한다.

```mermaid
flowchart TD
A["위험 · 결제 응답 유실 후 재요청으로 중복 청구"]
B["완화 · 같은 요청 키의 기존 결과 재사용"]
A --> B
C["재평가 · 요청 키 미지원 상황의 위험 확인"]
B --> C
```

## 관련 용어

- [[03_Resources/Technical/Dictionary/Risk Acceptance|Risk Acceptance]]
- [[03_Resources/Technical/Dictionary/Risk Avoidance|Risk Avoidance]]
- [[03_Resources/Technical/Dictionary/Risk Transfer|Risk Transfer]]
