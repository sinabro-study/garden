# 17주차 네 번째 수업 · AWS Certificate Manager와 TLS 인증서

**AWS Certificate Manager(ACM)**는 TLS 인증서를 발급하거나 가져와서 AWS 서비스에 연결할 수 있게 관리한다.
브라우저가 `https://shop.example.com`에 접속하면, TLS 연결을 받는 서버가 인증서를 제시한다.
브라우저는 인증서가 **접속한 이름인 `shop.example.com`을 포함하는지**, 신뢰할 수 있는 인증기관이 발급했는지, 유효 기간 안인지 확인한다.
인증서를 확인하고 TLS 연결을 맺으면 그 연결에서 오가는 요청과 응답이 보호된다.

![AWS 공식 ALB·EC2·CloudFront·ACM 아이콘으로 그린 인증서 연결과 리전](images/week17-acm-tls.png)

## 1. 인증서는 TLS 연결을 받는 곳에 연결한다

서울 리전의 ALB가 `shop.example.com`의 HTTPS 요청을 받는다.
ALB의 **HTTPS 443 리스너**에 `shop.example.com`을 포함하는 ACM 인증서를 연결한다.
브라우저의 TLS 연결은 이 리스너에서 끝난다. 이를 **TLS 종료(TLS termination)**라고 한다.

그다음 ALB는 리스너 규칙에 따라 대상 그룹의 EC2로 별도 요청을 보낸다.
그림에서는 대상 그룹이 **HTTP 8080**이므로, TLS로 보호되는 구간은 브라우저에서 ALB까지다.
ALB에서 EC2까지도 암호화하려면 **대상 그룹 프로토콜을 HTTPS로** 사용하고 EC2 앱에서도 HTTPS를 받을 수 있도록 설정한다.
이때 ALB가 EC2와 별도의 TLS 연결을 맺는다.
[ALB의 HTTPS 리스너와 TLS 종료](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html) · [ALB 대상 그룹 프로토콜](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)

## 2. 인증서는 붙일 서비스에 맞는 리전에서 준비한다

| 인증서를 연결할 위치 | 예제 도메인 | ACM에서 요청할 리전 |
|---|---|---|
| 서울 ALB의 HTTPS 리스너 | `shop.example.com` | ALB와 같은 서울 리전 `ap-northeast-2` |
| CloudFront 배포의 사용자 접속 구간 | `cdn.example.com` | 미국 동부 버지니아 북부 `us-east-1` |

ACM 인증서는 리전 리소스다.
같은 도메인을 두 리전의 ALB에서 서비스한다면 각 ALB 리전에 인증서를 준비한다.
CloudFront에 위 규칙을 적용하는 구간은 **브라우저에서 CloudFront까지**다.
CloudFront가 오리진과 HTTPS로 통신한다면 그 연결에서 오리진의 인증서를 별도로 사용한다.
[ACM의 리전 규칙](https://docs.aws.amazon.com/acm/latest/userguide/) · [CloudFront의 TLS 인증서 요구 사항](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html)

## 3. DNS 접속 레코드와 ACM 검증 레코드의 역할

| DNS 레코드 | 이 예제의 역할 |
|---|---|
| Route 53의 `shop.example.com` A 레코드(Alias) | 브라우저가 접속할 ALB를 찾게 한다. |
| ACM이 제공하는 검증용 CNAME | ACM이 신청자의 도메인 제어권을 확인하고 DNS 검증 방식의 갱신에 사용한다. |

이 예제의 ACM 공개 인증서는 DNS 검증으로 발급하며 ALB에 연결해 사용한다.
ACM에서 안내한 검증용 CNAME을 공개 DNS에 추가하면 도메인 제어권을 확인할 수 있다.
인증서를 사용하면서 검증용 CNAME을 유지하면 ACM이 자동 갱신을 수행할 수 있다.
검증용 CNAME을 삭제해도 이미 발급된 유효한 인증서와 접속용 Alias는 계속 사용할 수 있다.
갱신 때 도메인 제어권 확인에 실패해 인증서가 만료되면 브라우저의 HTTPS 인증서 검사를 통과할 수 없다.
[ACM의 DNS 검증 및 자동 갱신 조건](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)

## 확인 문제

![문제의 서울 ALB, CloudFront 사용자 접속 구간과 ACM 인증서 배치](images/week17-acm-tls.png)

`shop.example.com`은 Route 53 A 레코드의 Alias로 서울 ALB에 연결돼 있다.
브라우저는 ALB의 HTTPS 443 리스너에 접속하고, ALB는 EC2 대상 그룹에 HTTP 8080으로 전달한다.
ACM이 발급한 `shop.example.com` 공개 인증서는 DNS 검증을 통과했고 ALB에 연결돼 있다.
별도 도메인 `cdn.example.com`은 CloudFront 배포의 사용자 접속 주소로 사용할 예정이다.

**1-1.** `shop.example.com`의 인증서는 ALB의 어느 설정에 연결할까?
현재 브라우저 → ALB와 ALB → EC2 중 어느 구간이 TLS로 보호될까?

**1-2.** ALB → EC2 구간에도 암호화가 필요해졌다.
대상 그룹의 프로토콜을 무엇으로 바꾸고 EC2 앱에는 무엇을 준비해야 할까?

**2-1.** `shop.example.com`을 서울 ALB에 연결하는 인증서와 `cdn.example.com`을 CloudFront 사용자 접속에 쓰는 인증서는 각각 어느 리전에서 요청할까?

**2-2.** `shop.example.com`의 Route 53 Alias는 그대로 두고 ACM 검증용 CNAME만 삭제했다.
인증서가 아직 유효할 때 브라우저 접속은 어떻게 될까?
이후 ACM이 자동 갱신을 시도할 때는 무엇이 문제가 될까?

## 확인 문제 평가 · 2026-12-02

하위 4/4 정답.

- **1-1.** `shop.example.com` 인증서는 ALB의 HTTPS 443 리스너에 연결한다. 현재 구성에서 TLS는 브라우저와 ALB 사이를 보호한다.
- **1-2.** 대상 그룹을 HTTPS로 설정한다. EC2 앱도 해당 대상 포트에서 서버 인증서와 개인키를 사용해 HTTPS 요청을 받도록 설정한다.
- **2-1.** 서울 ALB의 인증서는 `ap-northeast-2`에서 요청한다. CloudFront 사용자 접속 인증서는 `us-east-1`에서 요청한다.
- **2-2.** 접속용 Alias가 유지되고 기존 인증서가 유효하면 브라우저는 정상적으로 접속한다. 검증용 CNAME이 빠져 ACM이 도메인 제어권을 재확인할 수 없으면 자동 갱신이 실패한다. 유효한 인증서로 교체하기 전에 기존 인증서가 만료되면 브라우저의 HTTPS 인증서 검증이 실패한다.
