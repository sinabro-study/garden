# 18주차 두 번째 수업 · AWS Config 기초

Prod의 보안 그룹에서 SSH 접속을 회사 IP에만 허용하고 있었다.
운영 중 `0.0.0.0/0`에서 TCP 22로 들어오는 새 규칙이 추가됐다.

**AWS Config**는 기록 대상으로 설정한 AWS 리소스의 구성을 기록하고 규칙을 기준으로 준수 여부를 평가하는 서비스다.
이 예제에서는 보안 그룹의 **변경 전후 설정**과 **공개 SSH 금지 기준을 지켰는지**를 AWS Config로 확인한다.

![AWS 공식 Config·CloudTrail·EC2 아이콘으로 그린 보안 그룹 변경과 기록](images/week18-config-cloudtrail.png)

## 1. 구성 기록과 호출 기록을 함께 보는 이유

| 알고 싶은 것 | 확인할 곳 | 확인하는 내용 |
|---|---|---|
| 보안 그룹이 바뀌기 전과 후의 설정이 무엇이었나? | AWS Config의 리소스 구성 이력 | 인바운드 규칙에 허용된 포트와 출발지 CIDR |
| 누가 언제 규칙을 추가했나? | AWS CloudTrail의 관리 이벤트 | `AuthorizeSecurityGroupIngress`의 호출 주체, 시각, 대상 그룹 ID |

**구성 기록기(Configuration recorder)**는 켜진 상태에서 선택한 리소스 유형의 설정을 수집한다.
예제에서 보안 그룹이 기록 대상이면 해당 그룹의 **구성 이력(Configuration history)**에서 규칙이 바뀌기 전과 후에 기록된 구성을 각각 확인할 수 있다.
CloudTrail의 작업 기록을 보안 그룹 ID와 변경 시각으로 함께 찾아보면 해당 설정을 만든 요청과 호출 주체를 확인할 수 있다.
[AWS Config의 구성 이력](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) · [CloudTrail 관리 이벤트 조회](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)

## 2. 기록한 설정을 규칙으로 평가한다

**Config 규칙(Config rule)**은 리소스가 지켜야 할 조건을 검사한다.
예를 들어 AWS 관리형 규칙 `restricted-ssh`는 보안 그룹이 `0.0.0.0/0` 또는 `::/0`에 SSH를 허용하는지 평가한다.
이 수업에서는 IPv4 규칙을 평가한다.

| 보안 그룹 설정 | `restricted-ssh` 평가 결과 |
|---|---|
| TCP 22 출발지가 회사 IP `203.0.113.10/32`로 제한됨 | `COMPLIANT` · 준수 |
| TCP 22 출발지에 `0.0.0.0/0`이 추가됨 | `NON_COMPLIANT` · 비준수 |

회사 IP를 허용하는 규칙이 그대로 있어도 `0.0.0.0/0`을 추가하면 공개 SSH 허용 상태가 된다.
이 예제의 `restricted-ssh` 규칙은 변경된 구성을 평가해 비준수로 표시한다.
운영팀이 공개 규칙을 제거하면 후속 평가에서 준수로 바뀔 수 있다.
[AWS Config `restricted-ssh` 규칙](https://docs.aws.amazon.com/config/latest/developerguide/restricted-ssh.html)

## 3. 비준수 표시와 자동 수정

예제의 Config 규칙을 적용하면 공개 SSH가 허용된 상태를 발견할 수 있다.
보안 그룹의 공개 규칙을 없애려면 운영자가 직접 변경하거나 별도의 **수정 작업(Remediation action)**을 설정한다.
자동 수정에는 비준수 리소스에 수행할 작업을 정의한 AWS Systems Manager Automation 문서와 그 작업을 수행할 권한이 필요하다.
[AWS Config 수정 작업](https://docs.aws.amazon.com/config/latest/developerguide/remediation.html)

## 확인 문제

![문제의 보안 그룹 설정 변경과 Config·CloudTrail 조회 경로](images/week18-config-cloudtrail.png)

Prod 계정의 서울 리전(`ap-northeast-2`)에 보안 그룹 `sg-0123456789abcdef0`이 있다.
원래는 `203.0.113.10/32`만 TCP 22로 들어올 수 있었다.
오늘 `0.0.0.0/0`도 TCP 22로 들어올 수 있도록 규칙이 추가됐고 기존 규칙은 남아 있다.
변경 전부터 Config 구성 기록기가 이 보안 그룹을 기록하고 있었으며 `restricted-ssh` 규칙도 활성화돼 있다.
자동 수정 작업은 연결돼 있지 않다.

**1-1.** 변경 전과 후의 인바운드 규칙을 비교하려면 어느 서비스의 어떤 이력을 확인할까?

**1-2.** 누가 규칙 추가를 요청했는지 조사하려면 어느 서비스에서 어떤 API 이벤트를 찾을까?

**2-1.** 새 규칙이 추가된 뒤 `restricted-ssh`가 평가하면 결과는 무엇일까?
회사 IP를 허용하는 기존 규칙이 남아 있어도 그 결과가 나오는 이유는 무엇일까?

**2-2.** `restricted-ssh` 규칙의 평가만으로 공개 규칙이 제거될까?
위반을 발견했을 때 사람이 개입하지 않고 수정하게 하려면 무엇을 별도로 설정할까?

**3-1.** 별도 상황에서 구성 기록기는 계속 동작하지만 `restricted-ssh` 규칙은 처음부터 설정하지 않았다.
보안 그룹 설정의 변경 이력과 `restricted-ssh` 기준의 평가 결과를 각각 확인할 수 있을까?

## 확인 문제 평가 · 2026-12-03

최초 정답 4개, 부분 정답 1개(3-1). 보완 후 최종 5/5.

- **1-1.** AWS Config의 리소스 구성 이력에서 인바운드 규칙을 비교한다.
- **1-2.** AWS CloudTrail에서 `AuthorizeSecurityGroupIngress` 이벤트를 찾아 호출 주체를 확인한다.
- **2-1.** `restricted-ssh`는 `NON_COMPLIANT`로 평가한다. TCP 22를 허용하는 `0.0.0.0/0` 규칙이 추가되어 기존 회사 IP 범위 밖에서도 보안 그룹이 SSH 트래픽을 허용하기 때문이다.
- **2-2.** 평가만으로는 공개 규칙이 제거되지 않는다. 사람이 개입하지 않고 수정하려면 자동 수정 작업을 별도로 설정한다.
- **3-1 보완.** 구성 기록기가 해당 보안 그룹을 계속 기록하고 있으므로 변경 이력을 확인할 수 있다. `restricted-ssh`를 설정하지 않았으므로 해당 규칙의 평가 결과는 없다.
