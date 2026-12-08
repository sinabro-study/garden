# 18주차 다섯 번째 수업 · AWS WAF 기초

쇼핑몰의 ALB는 HTTPS 요청을 받아 EC2 앱에 전달한다.
운영팀은 로그인 요청이 과도하게 들어올 때 웹 요청을 제한하고 싶다.
**AWS WAF(Web Application Firewall)**는 보호 대상에 연결해 HTTP 요청의 경로, 메서드, 헤더 등의 조건을 검사하는 서비스다.
이 예제에서는 ALB에 **Web ACL**을 연결한다. AWS 문서에는 **protection pack (web ACL)**로도 표기된다.

![AWS 공식 ALB·WAF·EC2 아이콘으로 그린 웹 요청 검사 흐름](images/week18-waf-alb.png)

## 1. 보안 그룹과 WAF가 확인하는 것

| 설정 | 이 예제에서 확인하는 조건 |
|---|---|
| ALB의 보안 그룹 | 허용된 출발지에서 TCP 443으로 들어오는 연결인가? |
| ALB의 Web ACL | HTTP 메서드가 `POST`이고 경로가 `/login`인 요청인가? 어떤 규칙에 일치하는가? |

브라우저가 ALB에 HTTPS로 접속하면 ALB의 HTTPS 리스너에서 TLS 연결이 끝난다.
ALB에 연결한 WAF는 HTTP 요청을 평가한다. 허용된 요청은 ALB의 리스너 규칙에 따라 대상 그룹으로 전달될 수 있다.
예제처럼 특정 URL만 검사하려면 WAF 규칙에 HTTP 요청 조건을 지정한다.
[AWS WAF의 보호 대상과 Web ACL](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl.html)

## 2. 규칙에 맞았을 때의 동작

| 규칙 동작 | 요청이 일치하면 어떻게 되나? |
|---|---|
| `Count` | 일치한 요청을 집계한 뒤 다음 규칙의 평가를 계속한다. |
| `Block` | 요청을 차단하고 평가를 끝낸다. 기본 차단 응답은 HTTP `403`이다. |
| `Allow` | 요청을 허용하고 평가를 끝낸다. |

Web ACL은 **우선순위 숫자가 작은 규칙부터** 평가한다.
평가를 끝내는 규칙이 없으면 Web ACL의 **기본 동작(Default action)**을 적용한다.
예를 들어 요청이 `Count`에 일치하고 이후에 차단이나 허용을 결정하는 규칙이 없다면 기본 동작이 결과를 정한다.
운영팀은 새 규칙의 영향 범위를 확인하려고 `Count`로 시작하고, 필요한 경우에 해당 규칙의 동작을 `Block`으로 바꿀 수 있다.
[AWS WAF 규칙 동작](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-rule-actions.html) · [규칙 평가 순서](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-processing-order.html) · [Web ACL 기본 동작](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-default-action.html)

## 3. 로그인 요청만 IP별로 제한한다

**요청률 기반 규칙(Rate-based rule)**은 정해진 평가 시간 범위에서 같은 기준으로 묶인 요청을 집계한다.
이 예제는 `POST /login`만 집계 대상으로 설정하고 IP 주소별로 요청을 묶는다.
IP 하나의 요청률이 설정한 한도를 넘는 것으로 평가되면 그 IP의 범위에 해당하는 요청에 규칙 동작을 적용한다.
`GET /menu`는 집계 조건에서 벗어나므로 이 로그인 규칙의 적용을 받지 않는다.
WAF는 요청률을 추정하므로 특정 번째 요청에서 정확히 차단된다고 보장하지 않는다.
[요청률 기반 규칙의 평가 범위와 집계](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-high-level-settings.html) · [요청률 제한의 정확도](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-caveats.html)

## 4. 웹 요청 기록과 설정 변경 기록

**WAF 로그**는 어떤 HTTP 요청이 어떤 규칙에 일치했고 차단됐는지 조사할 때 쓴다.
이 로그를 보관하려면 Web ACL에서 로깅을 켜고 CloudWatch Logs 같은 저장 대상을 지정한다.
누가 Web ACL 설정 자체를 변경했는지 조사할 때는 **CloudTrail 관리 이벤트**에서 `UpdateWebACL` 같은 API 호출을 확인한다.
[AWS WAF 웹 요청 로깅](https://docs.aws.amazon.com/waf/latest/developerguide/logging.html) · [CloudTrail의 WAF API 기록](https://docs.aws.amazon.com/waf/latest/developerguide/understanding-waf-entries.html)

## 확인 문제

![문제의 브라우저, Web ACL이 연결된 ALB, EC2 앱](images/week18-waf-alb.png)

쇼핑몰 브라우저는 서울 리전의 ALB에 HTTPS 443으로 접속한다.
ALB 보안 그룹은 이 연결을 허용한다.
EC2 앱에는 `POST /login`과 `GET /menu`가 있다.
ALB에 연결한 Web ACL의 기본 동작은 `Allow`다.
각 문항은 해당 문항에 나온 규칙과 조건으로 판단한다.

**1-1.** 접속 출발지와 TCP 443을 기준으로 연결을 허용하는 설정은 무엇인가?
`POST /login`처럼 HTTP 경로와 메서드를 기준으로 요청을 검사할 설정은 무엇인가?

**1-2.** Web ACL에는 `POST /login`에 일치하는 `Count` 규칙만 있다.
이 요청은 WAF에서 차단될까, 통과할까?
같은 규칙의 동작을 `Block`으로 바꾸면 이후 일치하는 요청은 어떻게 될까?

**2-1.** Web ACL에 우선순위 10번의 `POST /login` 관찰용 `Count` 규칙과 20번의 로그인 요청률 제한 `Block` 규칙이 있다.
20번 규칙은 `POST /login`만 출발지 IP별로 집계한다.
현재 WAF가 IP A를 한도 초과로 판정했고 IP B는 한도 이내다.
IP A의 `POST /login`, IP B의 `POST /login`, IP A의 `GET /menu`는 각각 WAF에서 차단될까, 통과할까?

**2-2.** 로그인 규칙의 한도를 5분 동안 IP별 100건으로 설정했다.
언제나 101번째 요청부터 차단한다고 말할 수 있을까?

**3-1.** WAF가 특정 HTTP 요청을 어떤 규칙으로 차단했는지 확인하고 싶다.
별도로 누가 Web ACL 설정을 바꿨는지도 조사해야 한다.
각각 어떤 로그를 사용하면 될까?
