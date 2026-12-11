## 쉽게 말하면

실패 후 재시도 사이의 대기시간을 늘려 부하 집중을 줄이는 방식. 지수 백오프는 시도 횟수에 따라 대기시간을 지수적으로 늘린다.

## 설계 예시

첫 실패: 1초 후 재시도. 두 번째 실패: 2초 후 재시도. 세 번째 실패: 4초 후 재시도.

```mermaid
flowchart TD
A["t=0초 · 첫 실패"] -->|1초 대기| B["t=1초 · 두 번째 실패"]
B -->|2초 대기| C["t=3초 · 세 번째 실패"]
C -->|4초 대기| D["t=7초 · 다음 시도"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
