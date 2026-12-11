## 쉽게 말하면

계정·서비스·고객 등 단위로 허용된 자원 또는 요청의 최대 한도.

## 설계 예시

고객당 월 주문 내보내기 100건. 고객이 이번 달에 100건 사용. 101번째 요청은 한도 초과.

```mermaid
flowchart TD
A["고객별 월간 내보내기 한도 100건"] --> Q{"이번 달 이미 사용한 건수"}
Q -->|99건 이하| B["내보내기 허용 · 사용량 증가"]
Q -->|100건 이상| C["이번 달 한도 초과 응답"]
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
