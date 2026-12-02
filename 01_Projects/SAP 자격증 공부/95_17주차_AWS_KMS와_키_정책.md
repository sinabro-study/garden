# 17주차 세 번째 수업 · AWS KMS와 키 정책

**AWS Key Management Service(AWS KMS)**는 암호화 키를 만들고 관리하며 누가 키를 사용할 수 있는지 제어하는 서비스다.
이번 예제에서 Dev의 보고서 앱은 Prod의 S3 파일을 직접 읽는다.
파일은 **SSE-KMS**로 저장돼 있다. SSE-KMS는 S3가 KMS 키를 이용해 저장 데이터를 암호화하는 방식이다.
따라서 앱에 **S3 객체를 읽을 권한**과 **그 객체에 사용된 KMS 키로 복호화할 권한**이 모두 필요하다.

![AWS 공식 EC2·S3·KMS 아이콘으로 그린 SSE-KMS 객체의 교차 계정 읽기](images/week17-s3-kms-key-policy.png)

## 1. 봉투 암호화의 원리

월간 보고서 `reports/june.csv`를 암호화해서 저장한다고 가정한다.
파일을 나중에 읽으려면 암호화에 사용한 키도 보관해야 한다.
**봉투 암호화(Envelope encryption)**는 파일을 암호화한 뒤 그 파일을 열 수 있는 키까지 별도로 암호화해 함께 보관하는 방식이다.
보고서를 열 때는 먼저 데이터 키를 풀고, 그 데이터 키로 보고서를 푼다.

### 두 키의 역할

| 키 | 무엇을 암호화하고 복호화하는가? | SSE-KMS에서 누가 사용하는가? |
|---|---|---|
| **데이터 키(Data key)** | 보고서의 실제 내용 | S3가 평문 데이터 키를 사용해 파일을 암호화하거나 복호화한다. |
| **키 암호화 키(Key encryption key)** | 데이터 키 | AWS KMS가 관리하는 **KMS 키**로 데이터 키를 암호화하거나 복호화한다. |

S3 객체에는 **암호화된 보고서**와 **암호화된 데이터 키**가 함께 저장된다.

![업로드 시 파일과 데이터 키를 암호화하고 다운로드 시 각각 복호화하는 흐름](images/week17-s3-envelope-encryption.png)

### 업로드할 때 · 파일을 암호화하고 키를 보관한다

1. **S3가 데이터 키를 요청한다.** 앱이 `reports/june.csv`를 업로드하면 S3가 지정된 KMS 키를 사용해 `GenerateDataKey`를 요청한다.
2. **KMS가 같은 데이터 키를 두 형태로 돌려준다.** 하나는 바로 쓸 수 있는 **평문 데이터 키**이고, 다른 하나는 **KMS 키로 암호화된 데이터 키**다.
3. **S3가 보고서를 암호화한다.** 평문 데이터 키로 CSV 내용에 암호화를 적용한 뒤, 사용이 끝난 평문 데이터 키를 메모리에서 지운다.
4. **S3가 암호화된 결과를 저장한다.** 암호화된 CSV를 객체 데이터로 저장하고, 암호화된 데이터 키를 그 객체의 메타데이터에 함께 보관한다.

### 다운로드할 때 · 키를 먼저 풀고 파일을 연다

1. **앱이 `GetObject`를 요청한다.** Dev 앱은 `DevAppRole` 자격 증명으로 Prod의 보고서를 읽으려고 한다.
2. **KMS가 데이터 키를 복호화한다.** S3는 객체에 보관된 암호화된 데이터 키를 KMS에 보내 복호화를 요청한다. 이 단계에 `kms:Decrypt` 권한이 필요하다.
3. **S3가 보고서를 복호화한다.** KMS에서 돌려받은 평문 데이터 키로 CSV 내용을 복호화해 앱에 반환한다.

일반 다운로드에서 앱은 `GetObject`를 호출하고, S3와 KMS가 데이터 키와 파일의 복호화를 맡는다.

### 장점과 단점

**장점**

- **파일과 데이터 키를 함께 보관할 수 있다.** 보고서와 함께 저장되는 데이터 키도 암호화돼 있다. 저장된 두 값을 확보해도 KMS 키를 사용할 수 있어야 보고서를 복호화할 수 있다.
- **대용량 파일은 S3에서 처리한다.** S3가 파일 내용 전체를 암호화하고 KMS는 작은 데이터 키를 보호한다. 누가 데이터 키를 복호화할 수 있는지는 KMS 키 정책에서 관리할 수 있다.

**단점**

- **파일을 읽으려면 KMS 키에도 접근할 수 있어야 한다.** 예를 들어 S3 읽기 권한이 있어도 해당 KMS 키를 비활성화하면 그 키로 보호된 보고서는 복호화할 수 없다.
- **설정과 장애 원인이 늘어난다.** 다운로드가 거부되면 S3의 `s3:GetObject` 허용뿐 아니라 `kms:Decrypt` 권한과 KMS 키 상태도 확인해야 한다. 다른 계정에 공유할 때는 KMS 키 정책과 호출자 IAM 정책 양쪽의 허용을 맞춰야 한다.

## 2. 객체 권한과 키 권한을 양쪽 계정에서 확인한다

Dev의 `DevAppRole`은 Prod의 `prod-reports-demo` 버킷에 직접 요청한다.
버킷과 고객 관리형 KMS 키는 모두 Prod의 서울 리전(`ap-northeast-2`)에 있다.
지난 수업의 S3 설정에 KMS 권한을 추가하면 다음과 같다.

| 무엇을 허용할까? | Dev 쪽 `DevAppRole` 권한 정책 | Prod 쪽 리소스 정책 |
|---|---|---|
| S3 객체 읽기 | 객체 ARN을 대상으로 `s3:GetObject` 허용 | **S3 버킷 정책**에서 `DevAppRole`의 `s3:GetObject` 허용 |
| KMS 키로 복호화 | 정확한 KMS 키 ARN을 대상으로 `kms:Decrypt` 허용 | **KMS 키 정책**에서 `DevAppRole`의 `kms:Decrypt` 허용 |

Dev의 IAM 권한 정책에서 복호화 대상으로 지정할 예제 ARN은 다음과 같다.
`ap-northeast-2`는 키의 리전이고 `222222222222`는 키를 소유한 Prod 계정이다.

```text
arn:aws:kms:ap-northeast-2:222222222222:key/1234abcd-12ab-34cd-56ef-1234567890ab
```

같은 키에 붙은 Prod의 **키 정책**에서는 `Principal`에 `arn:aws:iam::111111111111:role/DevAppRole`을 지정한다.
이 키 정책에서 `Resource`의 `*`는 **정책이 붙어 있는 이 KMS 키**를 가리킨다.
Dev 역할의 IAM 정책에서는 위의 **특정 키 ARN**으로 복호화 범위를 지정한다.
[교차 계정 KMS 키 사용 권한](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html) · [KMS 키 정책 요소](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-overview.html)

## 3. 다른 계정에 직접 공유할 때 사용할 KMS 키

S3의 AWS 관리형 KMS 키 `aws/s3`로 암호화된 객체는 다른 계정의 역할에 직접 공유할 수 없다.
이 예제처럼 외부 계정 역할에 SSE-KMS 객체를 직접 공유하려면 **고객 관리형 KMS 키**로 객체를 암호화하고 해당 역할의 키 사용을 허용한다.
S3의 SSE-KMS에 쓰는 키는 버킷과 같은 리전에 둔다.
[S3 SSE-KMS의 교차 계정 키 선택](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)

## 확인 문제

![Dev 역할로 Prod의 S3 파일을 읽고 Prod의 KMS 키로 복호화하는 구성](images/week17-s3-kms-key-policy.png)

Dev(`111111111111`)의 EC2 앱은 `DevAppRole` 자격 증명으로 S3에 직접 `GetObject`를 호출한다.
Prod(`222222222222`)의 서울 리전에는 `prod-reports-demo` 버킷과 고객 관리형 KMS 키가 있다.
`reports/june.csv`는 이 키로 SSE-KMS 암호화돼 있다.
Dev IAM 권한 정책과 Prod 버킷 정책은 모두 이 파일의 `s3:GetObject`를 허용한다.
그림은 정상 구성이고 각 문항은 아래에 적힌 조건으로 판단한다.

**1-1.** Dev IAM 권한 정책과 Prod 키 정책도 모두 `kms:Decrypt`를 허용한다.
S3가 KMS에 복호화를 요청하는 것은 파일 내용과 암호화된 데이터 키 중 어느 쪽일까?
최종적으로 파일 내용을 복호화해 앱에 반환하는 서비스는 무엇일까?

**1-2.** Prod 키 정책은 `DevAppRole`에 `kms:Decrypt`를 허용하지만 Dev IAM 권한 정책에는 그 허용이 없다.
앱이 파일을 다운로드할 수 있을까?
빠진 허용을 어느 정책에 넣고 `Resource`로 어떤 리소스의 ARN을 지정해야 할까?

**2-1.** 반대로 Dev IAM 권한 정책에는 해당 키에 대한 `kms:Decrypt` 허용이 있지만 Prod 키 정책에는 `DevAppRole`을 허용하는 규칙이 없다.
어느 정책에 허용을 추가해야 할까?
그 허용문의 `Principal`로 어느 역할 ARN을 지정할까?

**2-2.** 별도 상황에서 Prod의 `reports/june.csv`는 Prod의 AWS 관리형 키 `aws/s3`로 암호화돼 있다.
Dev 역할에 S3 읽기 권한을 준 것만으로 직접 다운로드할 수 있을까?
교차 계정 직접 읽기가 필요하다면 어떤 종류의 KMS 키로 이 객체를 암호화해야 할까?

## 확인 문제 평가 · 2026-12-02

정답 3개, 부분 정답 1개(1-2).

- **1-1.** KMS는 암호화된 데이터 키를 복호화한다. S3가 복호화된 데이터 키로 파일을 풀어 앱에 반환한다.
- **1-2.** Dev 쪽 `DevAppRole` 권한 정책에 `kms:Decrypt` 허용이 빠져 다운로드가 거부된다. `Resource`는 Prod의 KMS 키 ARN이며 `arn:aws:kms:ap-northeast-2:222222222222:key/<키 ID>`처럼 키의 리전까지 포함한다.
- **2-1.** Prod의 KMS 키 정책에 `kms:Decrypt` 허용을 추가하고 `Principal`은 `arn:aws:iam::111111111111:role/DevAppRole`로 지정한다.
- **2-2.** Prod의 AWS 관리형 키 `aws/s3`를 Dev 역할이 직접 사용할 수 없어 다운로드가 거부된다. 교차 계정 직접 공유에는 고객 관리형 KMS 키로 파일을 암호화하고 두 계정 정책에서 키 사용을 허용한다.

**1-2 보완.** KMS 키 ARN에 서울 리전 `ap-northeast-2`를 넣어 정답으로 확인했다.
ARN의 접두사와 파티션 순서는 `arn:aws:`다. 앞 두 칸을 바꿔 쓴 부분은 표기 오타로 처리했다.
보완 후 최종 4/4로 수업을 마쳤다.
