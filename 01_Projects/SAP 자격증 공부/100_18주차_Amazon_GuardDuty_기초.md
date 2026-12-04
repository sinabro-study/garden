# 18주차 세 번째 수업 · Amazon GuardDuty 기초

Prod 계정의 EC2 앱은 평소 `ProdAppRole`로 AWS API를 호출한다.
어느 날 이 역할의 자격 증명이 평소와 다른 방식으로 사용된 정황이 포착됐다.
**Amazon GuardDuty**는 AWS 계정에서 발생하는 활동을 분석해 잠재적인 위협을 찾아내는 서비스다.
GuardDuty가 의심 활동을 감지하면 조사에 사용할 **탐지 결과(Finding)**를 생성한다.

![AWS 공식 아이콘으로 그린 GuardDuty의 분석 자료, 탐지 결과와 알림 흐름](images/week18-guardduty-finding.png)

## 1. GuardDuty가 보는 정보와 남기는 결과

| 기본 분석 자료 | 예제에서 확인할 수 있는 신호 |
|---|---|
| CloudTrail 관리 이벤트 | 어떤 역할이 어떤 AWS 관리 API를 호출했는지 |
| EC2의 VPC Flow Logs | 인스턴스가 어느 IP와 통신했는지 |
| Route 53 Resolver DNS 쿼리 로그 | 인스턴스가 어떤 도메인 이름을 조회했는지 |

GuardDuty는 이런 신호를 평소 활동 패턴이나 알려진 위협 정보와 함께 분석한다.
예를 들어 `ProdAppRole`의 자격 증명이 비정상적으로 사용됐을 가능성을 발견하면, 관련 역할과 의심 활동이 담긴 Finding을 생성한다.
보안팀은 GuardDuty의 **Findings** 화면에서 유형과 심각도, 관련 역할 또는 리소스, 관찰된 활동을 확인한다.
Finding은 **조사할 잠재 위협**을 알려준다. 실제 자격 증명 유출 여부는 개별 호출과 운영 내역을 더 확인해 판단한다.
[GuardDuty 기본 분석 자료](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html) · [GuardDuty의 탐지 결과](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings.html)

## 2. 감사를 위한 기록과 위협 분석을 따로 설정한다

GuardDuty를 켜면 기본 데이터 소스의 분석을 시작한다.
CloudTrail 관리 이벤트는 GuardDuty가 별도의 이벤트 스트림으로 받으므로, 감사용 S3 버킷에 로그를 보내는 **CloudTrail 추적(Trail)** 없이도 분석할 수 있다.
관리 이벤트 원본을 장기 보관하려면 CloudTrail 추적을 따로 구성한다.
[GuardDuty의 CloudTrail 관리 이벤트 수집 방식](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html)

S3 객체의 `GetObject`나 `DeleteObject` 같은 API로 발생하는 의심 활동을 분석하려면 **GuardDuty S3 Protection**을 사용한다.
S3 Protection은 S3 데이터 이벤트를 분석한다.
감사를 위해 개별 `GetObject` 이벤트를 S3 로그 버킷에 보관하려면 **CloudTrail 추적에서 S3 데이터 이벤트 수집**을 따로 설정한다.
[GuardDuty S3 Protection](https://docs.aws.amazon.com/guardduty/latest/ug/s3-protection.html)

## 3. 탐지, 조사, 알림

| 보안팀의 질문 | 확인할 서비스 |
|---|---|
| 이 역할에서 자격 증명 오용으로 의심되는 활동이 탐지됐나? | **GuardDuty**의 Finding |
| 이 역할 세션이 언제 어떤 보안 그룹을 변경하려 했나? | **CloudTrail**의 API 호출 기록 |
| 보안 그룹의 설정이 어떻게 바뀌었고 사내 기준을 지켰나? | **AWS Config**의 구성 이력과 규칙 평가 |

GuardDuty가 Finding을 생성하는 것만으로 해당 역할의 권한이나 EC2 설정이 바뀌지는 않는다.
보안팀이 알림을 받으려면 GuardDuty가 발행하는 Finding 이벤트에 맞는 **EventBridge 규칙**을 만들고 **SNS 토픽**으로 보내도록 구성할 수 있다.
이 예제에서는 알림을 받은 운영팀이 사실관계를 확인하고 후속 조치를 결정한다.
[EventBridge로 GuardDuty 탐지 결과 처리하기](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings_eventbridge.html)

## 확인 문제

![문제의 GuardDuty 분석과 Finding 알림 흐름](images/week18-guardduty-finding.png)

Prod의 서울 리전에서 `ProdAppRole`의 비정상적인 AWS API 사용을 의심하고 있다.
GuardDuty의 기본 위협 탐지는 켜져 있다.
CloudTrail 이벤트 기록은 사용할 수 있지만 S3에 로그를 보내는 추적을 별도로 만들지 않았다.
보안 그룹의 구성 기록기와 `restricted-ssh` 평가 규칙은 AWS Config에서 동작하고 있다.
GuardDuty 결과를 이메일로 전달하거나 자동으로 수정하는 구성은 아직 없다.

**1-1.** 잠재적인 자격 증명 오용을 탐지하면 어느 서비스가 어떤 결과를 만들까?
조사할 활동의 심각도와 관련 역할은 어디에서 확인할까?

**1-2.** 같은 역할 세션이 보안 그룹 규칙을 추가했는지 확인하고 싶다.
실제 `AuthorizeSecurityGroupIngress` 호출은 어느 서비스에서 찾을까?
변경된 규칙이 사내 SSH 기준을 지키는지는 어느 서비스에서 확인할까?

**2-1.** CloudTrail 추적을 만들지 않았어도 GuardDuty는 기본 위협 탐지에 쓰는 CloudTrail 관리 이벤트를 분석할 수 있을까?
그 이유는 무엇일까?

**2-2.** 이제 Prod S3에서 의심스러운 객체 읽기를 탐지하고 싶다.
GuardDuty에서 어느 보호 기능을 사용할까?
각 `GetObject` 요청의 원본 감사 로그까지 보관하려면 어느 서비스에서 무엇을 따로 설정할까?

**3-1.** GuardDuty가 Finding을 만들면 `ProdAppRole`의 권한이 자동으로 차단될까?
이 예제처럼 자동 차단 없이 보안팀에 이메일 알림만 보내려면 어느 두 서비스를 연결할까?

## 확인 문제 평가 · 2026-12-04

정답 4개, 부분 정답 1개(2-2).

- **1-1.** GuardDuty가 잠재 위협을 탐지하면 Finding을 만든다. Finding 상세에서 의심 활동, 심각도, 관련 역할을 확인한다.
- **1-2.** `AuthorizeSecurityGroupIngress` 호출은 CloudTrail에서 확인한다. 사내 SSH 기준 충족 여부는 AWS Config의 규칙 평가에서 확인한다.
- **2-1.** GuardDuty는 별도 이벤트 스트림으로 CloudTrail 관리 이벤트를 받으므로 추적 없이도 분석할 수 있다.
- **2-2.** GuardDuty S3 Protection을 사용하고 원본 감사 로그에는 CloudTrail 추적을 쓰는 것은 맞았다. 개별 `GetObject`를 보관하려면 추적의 이벤트 선택에서 대상 버킷의 S3 객체 읽기 데이터 이벤트를 추가로 수집해야 한다.
- **3-1.** Finding이 생성돼도 이 구성에서 역할 권한은 자동 차단되지 않는다. EventBridge 규칙이 Finding 이벤트를 SNS 토픽으로 전달하도록 하고 보안팀 이메일을 구독시킨다.

**2-2 보완.** CloudTrail 추적에서 대상 S3 버킷의 객체 읽기 데이터 이벤트 수집을 켠다고 답했다.
보완 후 최종 5/5로 수업을 마쳤다.
