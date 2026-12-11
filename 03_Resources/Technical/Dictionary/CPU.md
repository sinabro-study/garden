## 쉽게 말하면

프로그램 명령을 실행하는 프로세서 자원. 사용률만으로 포화를 판단하지 말고 대기열, 메모리, 입출력, 연결 풀 등도 함께 확인한다.

## 설계 예시

주문 요청 도착. CPU가 가격과 할인 계산. CPU 포화 시 계산 대기.

```mermaid
flowchart TD
A["가격 계산 요청"] --> Q["실행 대기열"]
Q --> C["CPU · 할인과 총액 계산"]
C --> R["계산 결과 반환"]
A -.->|도착이 처리보다 빠름| Q
```

## 설계 문서

- [[03_Resources/Technical/System Design/System Design Review Checklist|System Design Review Checklist]]
