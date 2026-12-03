# 18주차 첫 수업 · AWS CloudTrail 기초

운영팀이 Prod의 보안 그룹에 새 인바운드 규칙이 추가된 것을 발견했다.
언제 누가 이 작업을 요청했는지 확인하려면 **AWS CloudTrail**에서 계정 활동 기록을 찾는다.
CloudTrail은 콘솔, CLI, SDK 등을 통해 발생한 AWS 작업을 이벤트로 기록한다.
이벤트에서 호출 주체, 작업 이름, 시각과 요청에 사용한 값을 확인할 수 있다.

![AWS 공식 CloudTrail·EC2·S3 아이콘으로 그린 관리 이벤트와 데이터 이벤트의 조회 경로](images/week18-cloudtrail-event-types.png)

## 1. 관리 이벤트와 데이터 이벤트

| 유형 | 어떤 작업인가? | 예제 |
|---|---|---|
| **관리 이벤트(Management event)** | 리소스의 설정을 조회하거나 변경하는 작업 | `AuthorizeSecurityGroupIngress`로 보안 그룹 인바운드 규칙 추가 |
| **데이터 이벤트(Data event)** | 리소스 안의 데이터나 기능에 대해 실행한 작업 | `GetObject`로 S3 보고서 읽기, `PutObject`로 S3 객체 저장 |

같은 S3에서도 버킷 정책을 수정하는 `PutBucketPolicy`는 관리 이벤트이고, 객체를 읽는 `GetObject`는 데이터 이벤트다.
CloudTrail에서 이 둘은 기록하고 조회하는 방법이 다르다.
[CloudTrail 이벤트 유형](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-events.html)

## 2. 최근 이벤트 확인과 지속적인 로그 보관

**이벤트 기록(Event history)**은 계정에서 기본 제공된다.
리전별로 최근 90일의 **관리 이벤트**를 확인할 수 있다.
서울에서 보안 그룹 규칙을 바꾼 기록을 보려면 서울 리전에서 이벤트 기록을 열고 `AuthorizeSecurityGroupIngress`를 찾는다.
S3 `GetObject`는 데이터 이벤트라 이벤트 기록에 표시되지 않는다.
[CloudTrail 이벤트 기록의 범위](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)

**추적(Trail)**을 구성하면 선택한 이벤트를 지정한 S3 로그 버킷으로 계속 보낼 수 있다.
감사 로그가 1년치 필요하면 미리 추적을 구성하고 로그 버킷에서 1년 보관을 설정한다.
예제의 `prod-reports-demo`는 보고서가 있는 버킷이고 `prod-audit-logs-demo`는 CloudTrail 로그가 저장되는 버킷이다.
[CloudTrail 추적과 S3 로그 전달](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-trails.html)

추적에서 **S3 데이터 이벤트**는 별도로 선택한다.
보고서 읽기를 감사하려면 `prod-reports-demo`의 객체에 대한 읽기 이벤트를 선택한다.
데이터 이벤트 기록을 켜면 그 이후에 조건에 맞는 요청이 추적에 기록된다.
수집이 꺼져 있던 시점의 요청은 나중에 설정을 변경해도 그 추적에 소급해서 생기지 않는다.
[CloudTrail 데이터 이벤트 설정](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)

## 3. 이벤트에서 읽을 항목

| 필드 | 확인할 내용 |
|---|---|
| `eventName` | 호출한 AWS 작업 이름 |
| `eventTime` | 이벤트의 UTC 시각 |
| `awsRegion` | 요청이 처리된 AWS 리전 |
| `userIdentity.arn` | 요청에 사용된 IAM 주체 또는 역할 세션의 ARN |
| `requestParameters` | 요청에 전달된 값. 보안 그룹 규칙 추가라면 대상 그룹 ID 등을 볼 수 있다. |

역할을 맡아 요청했다면 이벤트에 역할 세션이 남을 수 있다.
예를 들어 `assumed-role/ProdOpsRole/morning-review`에서 `ProdOpsRole`은 역할 이름이고 `morning-review`는 세션 이름이다.
담당자가 누구인지 확인해야 할 때는 세션 이름과 함께 인증 또는 세션 발급 기록을 확인한다.
[CloudTrail 이벤트 필드](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html) · [CloudTrail의 요청 주체 기록](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html)

## 확인 문제

![문제의 보안 그룹 변경과 S3 객체 읽기 및 로그 저장 경로](images/week18-cloudtrail-event-types.png)

Prod 계정의 서울 리전(`ap-northeast-2`)에 보안 그룹과 `prod-reports-demo` 버킷이 있다.
운영팀은 어제 추가된 인바운드 규칙과 어제 읽힌 `reports/june.csv`의 요청 주체를 확인하고 싶다.
현재 CloudTrail 이벤트 기록을 사용할 수 있고, 어제는 이 버킷의 S3 데이터 이벤트를 수집하지 않았다.

**1-1.** 인바운드 규칙을 추가한 `AuthorizeSecurityGroupIngress`는 어떤 유형의 이벤트인가?
어제의 호출 기록을 어느 리전에서 어떤 화면으로 확인할까?

**1-2.** `GetObject`는 어떤 유형의 이벤트인가?
이벤트 기록에 `reports/june.csv`를 읽은 기록이 없다는 사실만으로 아무도 파일을 읽지 않았다고 판단할 수 있을까? 이유는 무엇인가?

**2-1.** 이제부터 보안 그룹 변경과 보고서 읽기 기록을 모두 1년간 보관하려고 한다.
어떤 CloudTrail 기능을 설정하고 `GetObject` 수집을 위해 무엇을 추가로 선택할까?
수집한 로그는 어느 버킷에 저장하고 보관 기간은 어디에서 관리할까?

**2-2.** 오늘부터 보고서 버킷의 읽기 이벤트를 수집한다.
어제 기록하지 않았던 `GetObject` 요청이 새 추적 로그에 자동으로 생길까?

**3-1.** 아래는 어제의 보안 그룹 이벤트 일부다.
어느 역할 세션이 어떤 AWS 작업을 어느 보안 그룹에 요청했는가?

```json
{
  "eventTime": "2026-12-02T00:15:00Z",
  "awsRegion": "ap-northeast-2",
  "eventName": "AuthorizeSecurityGroupIngress",
  "userIdentity": {
    "type": "AssumedRole",
    "arn": "arn:aws:sts::222222222222:assumed-role/ProdOpsRole/morning-review"
  },
  "requestParameters": {
    "groupId": "sg-0123456789abcdef0"
  }
}
```

## 확인 문제 평가 · 2026-12-03

정답 4개, 부분 정답 1개(1-1).

- **1-1.** `AuthorizeSecurityGroupIngress`를 관리 이벤트로 분류한 것은 맞았다. Prod 계정의 서울 리전(`ap-northeast-2`)에서 CloudTrail **이벤트 기록(Event history)**을 열면 어제의 호출을 조회할 수 있다. S3 데이터 이벤트 수집 여부는 이 관리 이벤트 조회에 영향을 주지 않는다.
- **1-2.** `GetObject`는 데이터 이벤트다. 이벤트 기록은 관리 이벤트만 보여주고, 어제 이 버킷의 S3 데이터 이벤트도 수집하지 않았다. 기록이 보이지 않는 것만으로 요청이 없었다고 판단할 수 없다.
- **2-1.** CloudTrail 추적을 구성해 관리 이벤트를 수집하고 `prod-reports-demo`의 S3 객체 읽기 데이터 이벤트를 별도로 선택한다. 로그를 `prod-audit-logs-demo`에 보내고 S3에서 보관 기간을 관리한다. 답변의 ‘선택한 버킷’은 추적의 로그 저장 대상으로 이해했다.
- **2-2.** 오늘 수집을 시작해도 어제의 미수집 요청은 새 추적 로그에 소급해서 생기지 않는다.
- **3-1.** `ProdOpsRole`의 `morning-review` 세션이 `sg-0123456789abcdef0`을 대상으로 `AuthorizeSecurityGroupIngress`를 요청했다.

**1-1 보완.** Prod 계정의 서울 리전(`ap-northeast-2`)에서 CloudTrail의 이벤트 기록(Event history)을 확인한다고 답했다.
보완 후 최종 5/5로 수업을 마쳤다.
