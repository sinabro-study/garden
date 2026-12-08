# 18주차 네 번째 수업 · AWS Security Hub와 Security Hub CSPM

Prod의 보안 그룹에서 인터넷 전체에 SSH를 허용하고 있다.
같은 계정에서 GuardDuty가 `ProdAppRole`의 의심스러운 API 사용도 탐지했다.
운영팀은 두 결과를 한곳에서 보고 어느 것부터 조사할지 정하려고 한다.

![AWS 공식 아이콘으로 그린 Config 검사와 GuardDuty 탐지 결과의 흐름](images/week18-security-hub-findings.png)

## 1. 보안 기준 검사와 위협 탐지를 한 화면에서 본다

  **AWS Security Hub CSPM(Cloud Security Posture Management)**은 활성화한 보안 기준에 따라 AWS 리소스 설정을 검사하고 결과를 보여준다.
여러 개의 검사 항목을 묶은 것을 **표준(Standard)**이라고 한다.
개별 검사 항목은 **컨트롤(Control)**이라고 한다.

예를 들어 컨트롤 `EC2.13`은 보안 그룹이 IPv4 전체(`0.0.0.0/0`)나 IPv6 전체(`::/0`)에 TCP 22를 허용하는지 확인한다.
공개 SSH 규칙이 있으면 이 컨트롤의 검사가 실패한다.
CSPM은 이 검사에 AWS Config의 서비스 연결 규칙을 사용한다.
[Security Hub CSPM의 보안 컨트롤](https://docs.aws.amazon.com/securityhub/latest/userguide/controls-view-manage.html) · [공개 SSH를 검사하는 EC2.13](https://docs.aws.amazon.com/securityhub/latest/userguide/ec2-controls.html#ec2-13)

Security Hub CSPM은 보안 기준 검사 결과뿐 아니라 GuardDuty 같은 연동 서비스가 만든 Finding도 가져와 **Findings** 화면에 표시한다.
공개 SSH 검사 실패는 보안 그룹 설정이 기준을 위반했다는 뜻이다.
GuardDuty Finding은 관찰된 활동에 조사할 위협 신호가 있다는 뜻이다.
두 결과가 한 화면에 있어도 같은 사건에 속하는지는 관련 리소스와 시각을 확인해서 판단한다.
[Security Hub CSPM의 AWS 서비스 연동](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-internal-providers.html)

## 2. AWS Config, Security Hub CSPM, Security Hub의 역할

| 서비스 | 이 예제에서 하는 일 |
|---|---|
| **AWS Config** | 보안 그룹 설정을 기록한다. 서비스 연결 규칙으로 `EC2.13`의 검사에 필요한 구성을 평가한다. |
| **Amazon GuardDuty** | 의심스러운 역할 활동을 분석하고 위협 탐지 Finding을 만든다. |
| **AWS Security Hub CSPM** | 활성화한 컨트롤의 검사 결과와 연동 서비스가 보낸 Finding을 한곳에서 보여준다. |
| **AWS Security Hub** | 여러 보안 서비스의 결과를 연관 분석해 어떤 위험에 먼저 대응할지 판단하도록 돕는다. |

두 서비스가 함께 켜져 있으면 Security Hub CSPM의 결과가 Security Hub로 전달된다.
Security Hub는 다른 보안 서비스의 결과와 함께 분석해 중요한 위험을 파악하는 데 쓴다.
[AWS Security Hub와 Security Hub CSPM의 역할](https://docs.aws.amazon.com/securityhub/latest/userguide/what-are-securityhub-services.html)

`EC2.13`처럼 AWS Config 기록에 의존하는 검사는 대상 리소스 유형이 기록돼야 정확하게 평가할 수 있다.
이 수업의 **CSPM만 활성화한 경우**에는 AWS Config에서 해당 리소스 유형을 기록하도록 설정한다.
Security Hub도 함께 활성화한 구성에서는 AWS가 CSPM용 서비스 연결 구성 기록기를 관리할 수 있다.
[Security Hub CSPM과 AWS Config 기록 설정](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-setup-prereqs.html)

## 3. 검사 결과를 확인한 뒤 조치한다

운영팀은 CSPM에서 실패한 컨트롤과 해당 보안 그룹 ID를 확인한다.
누가 그 규칙을 추가했는지 알아보려면 CloudTrail에서 `AuthorizeSecurityGroupIngress`를 찾는다.
공개 규칙을 제거하려면 운영자가 보안 그룹을 변경하거나 사전에 연결한 수정 자동화가 실행돼야 한다.
Finding의 표시와 실제 리소스 변경은 각각 별도의 단계다.

## 확인 문제

![문제의 AWS Config, GuardDuty, Security Hub CSPM 및 Security Hub 배치](images/week18-security-hub-findings.png)

Prod의 서울 리전에서 Security Hub CSPM과 GuardDuty가 켜져 있고 두 서비스가 연동돼 있다.
보안 그룹은 AWS Config에서 기록되고 `EC2.13` 컨트롤도 켜져 있다.
보안 그룹 `sg-0123456789abcdef0`에는 `0.0.0.0/0`에서 TCP 22로 들어오는 것을 허용하는 규칙이 있다.
GuardDuty는 `ProdAppRole`의 의심스러운 API 사용을 탐지했다.
자동 수정은 설정하지 않았다.

**1-1.** `EC2.13` 검사 결과는 통과와 실패 중 어느 쪽일까?
그 결과를 표시하는 서비스와 구성 평가에 쓰이는 서비스를 각각 적어줘.

**1-2.** 의심스러운 역할 활동에 대한 위협 Finding을 처음 만드는 서비스는 무엇일까?
그 결과와 `EC2.13` 실패를 한 화면에서 함께 보려면 어느 서비스의 Findings 화면을 볼까?

**2-1.** 별도 계정에서는 Security Hub CSPM만 활성화했다.
`EC2.13`은 켰지만 AWS Config가 해당 리전에서 보안 그룹을 기록하지 않는다.
보안 그룹을 정확히 평가하려면 어떤 기록 설정을 추가해야 할까?

**2-2.** Prod에서 여러 보안 서비스의 결과를 서로 연관 지어 어떤 위험에 먼저 대응할지 보고 싶다.
이때 Security Hub CSPM에 더해 어느 서비스를 사용할까?

**3-1.** `EC2.13` 실패가 표시되면 공개 SSH 규칙이 자동으로 사라질까?
누가 규칙을 추가했는지 확인하려면 어느 서비스를 보고, 실제 규칙을 없애려면 어떤 조치가 필요할까?

## 확인 문제 평가 · 2026-12-08

정답 4개, 미응답 1개(2-1).

- **1-1.** `EC2.13` 검사는 실패한다. AWS Config 규칙이 구성을 평가하고 Security Hub CSPM이 검사 결과를 보여준다.
- **1-2.** GuardDuty가 의심스러운 역할 활동의 Finding을 생성한다. Security Hub CSPM의 Findings에서 이 결과와 `EC2.13` 검사 결과를 함께 볼 수 있다.
- **2-1.** 미응답.
- **2-2.** AWS Security Hub에서 여러 보안 서비스의 결과를 함께 분석해 대응 우선순위를 정한다.
- **3-1.** 검사 실패만으로 공개 SSH 규칙은 자동 제거되지 않는다. CloudTrail의 `AuthorizeSecurityGroupIngress` 이벤트로 호출 주체를 확인하고 보안 그룹에서 해당 인바운드 규칙을 제거한다.

**2-1 보완 답변 · 2026-12-08.** 평가 규칙을 언급한 답은 부분 정답이다. `EC2.13`은 이미 켜져 있다. 해당 리전의 AWS Config 구성 기록기에서 보안 그룹(`AWS::EC2::SecurityGroup`)을 기록하도록 설정해야 한다.

**2-1 보완 확인.** AWS Config의 구성 기록 대상으로 `AWS::EC2::SecurityGroup`을 선택한다고 정확히 답했다. 보완 후 최종 5/5로 수업을 마쳤다.
