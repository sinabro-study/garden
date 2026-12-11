## 쉽게 말하면

일부 기능을 줄여서 핵심 기능을 계속 제공하는 방식.

## 설계 예시

추천 서비스가 멈춰도 상품 검색과 결제는 계속 제공한다.

```mermaid
flowchart TD
A["상품 페이지 요청"] --> Q{"추천 서비스 응답 가능?"}
Q -->|예| B["상품 정보와 추천 표시"]
Q -->|아니오| C["상품 정보만 표시"]
B --> D["구매 진행"]
C --> D
```

## 설계 문서

- [[03_Resources/Technical/System Design/Quality Attributes|Quality Attributes]]
