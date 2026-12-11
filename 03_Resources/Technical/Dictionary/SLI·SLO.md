## 쉽게 말하면

SLI는 실제 서비스 품질을 수치로 나타내는 지표이고, SLO는 기간과 함께 정한 지표의 목표다.

## 설계 예시

최근 30일간 유효 주문 요청 중 500ms 내 성공 비율을 SLI로 삼고 99.9% 이상을 SLO로 정한다.

```mermaid
flowchart TD
A["최근 30일 유효 주문 1,000건"] --> B["500ms 이내 성공 998건"]
B --> C["SLI 실측 · 99.8%"]
D["합의한 SLO · 99.9% 이상"] --> E{"목표에 도달했는가?"}
C --> E
E -->|아니오| F["느리거나 실패한 요청 조사"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
