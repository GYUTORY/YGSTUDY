---
title: Shield Advanced 구독 이후 운영
tags: [aws, security, network, monitoring, iac]
updated: 2027-01-02
---

# Shield Advanced 구독 이후 운영

[Shield](Shield.md) 문서는 Standard와 Advanced의 차이, 구독과 보호 리소스 등록, 기본 알람까지 다룬다. 이 문서는 그 뒤를 다룬다. 구독을 마치고 1년쯤 지나면 보호 그룹은 누가 만들었는지 모르게 되고, 비상 연락처는 퇴사자 번호로 남아 있고, 공격이 들어온 날에는 어떤 명령부터 쳐야 하는지 아무도 기억하지 못한다. 그런 상황을 줄이려고 정리한 운영 문서다.

AWS 문서와 CLI 도움말은 대응 팀을 Shield Response Team(SRT)이라고 부른다. Shield 문서와 이 문서에서는 DRT로 쓰고 같은 팀을 가리킨다.

## 구독 직후에 확인하는 세 가지

구독했다는 사실과 실제로 보호받는다는 사실은 다르다. 인수인계를 받았거나 오래된 계정을 열었을 때 가장 먼저 아래 세 명령을 돌린다. Shield API는 글로벌 엔드포인트(`shield.us-east-1.amazonaws.com`) 하나뿐이라 리전 설정이 어떻든 같은 결과가 나온다.

```bash
# 구독이 살아 있는지
aws shield get-subscription-state

# 보호 등록된 리소스가 몇 개인지, 어떤 것인지
aws shield list-protections \
  --query 'Protections[].[Name,ResourceArn,length(HealthCheckIds)]' --output table

# Proactive Engagement 상태와 보호 개수 한도
aws shield describe-subscription \
  --query 'Subscription.[AutoRenew,EndTime,ProactiveEngagementStatus,Limits]'
```

`list-protections`의 세 번째 열이 0인 행은 헬스 체크가 연결되지 않은 보호다. `ProactiveEngagementStatus`가 `DISABLED`면 DRT가 먼저 전화하는 경로는 꺼져 있다. 이 문서의 다음 절부터는 이 두 값을 어떻게 채우는지, 채우고도 어디서 조용히 어긋나는지를 다룬다.

## Protection Group

### 리소스를 묶는 이유

Shield Advanced는 보호 리소스마다 평소 트래픽을 학습하고 거기서 벗어나는 정도로 공격을 판단한다.

같은 서비스를 ALB 세 개로 나눠 서빙하면 공격 트래픽도 세 곳에 나뉘어 들어올 수 있다. ALB 하나하나는 평소 대비 증가폭이 작아 보여도 서비스 전체로 보면 이미 이상한 상태다.

보호 그룹은 이런 리소스를 하나의 단위로 묶어 탐지, 완화, 보고를 그룹 기준으로 수행하게 하는 기능이다. CLI 도움말은 `--aggregation`을 "그룹의 리소스 데이터를 Shield가 탐지·완화·보고용으로 어떻게 합치는지"라고 설명한다.

Shield의 실제 탐지 알고리즘은 공개되어 있지 않다. 아래 내용은 집계값이 어떻게 달라지는지를 산수로 따라가 본 것이고, 임계값이 얼마인지는 모른다.

### 집계 방식 세 가지

다이어그램은 같은 ALB 세 개가 집계 방식에 따라 서로 다른 값 하나로 줄어드는 구조를 보여준다. 탐지는 그 값 하나를 기준으로 돌아간다.

```mermaid
flowchart LR
    A1["order-alb 트래픽"] --> AGG
    A2["payment-alb 트래픽"] --> AGG
    A3["search-alb 트래픽"] --> AGG
    AGG{"aggregation"}
    AGG -- "SUM" --> V1["세 ALB 합계"]
    AGG -- "MEAN" --> V2["세 ALB 평균"]
    AGG -- "MAX" --> V3["가장 큰 ALB 하나"]
    V1 --> DET["그룹 단위 탐지, 완화, 보고"]
    V2 --> DET
    V3 --> DET
```

AWS 도움말이 권하는 용도는 이렇다. SUM은 EC2 인스턴스가 늘었다 줄었다 하는 Elastic IP 묶음처럼 대부분의 경우에 맞는다. MEAN은 트래픽을 고르게 나눠 받는 로드 밸런서나 Global Accelerator에 맞는다. MAX는 트래픽을 서로 나눠 갖지 않거나 고르지 않게 나눠 갖는 리소스, 예를 들어 CloudFront와 그 오리진에 맞는다.

ALB 세 개를 두고 숫자를 넣어 보면 차이가 드러난다. 단위는 임의로 둔 상대값이다.

| 상황 | order | payment | search | SUM | MEAN | MAX |
|---|---|---|---|---|---|---|
| 평시, 고르게 분산 | 100 | 100 | 100 | 300 | 100 | 100 |
| order 하나에만 공격 | 900 | 100 | 100 | 1100 (평시 대비 3.7배) | 367 (3.7배) | 900 (9배) |
| 세 곳에 고르게 공격 | 300 | 300 | 300 | 900 (3배) | 300 (3배) | 300 (3배) |
| 평시, payment가 지배적 | 50 | 500 | 50 | 600 | 200 | 500 |
| search 하나에만 공격 | 50 | 500 | 450 | 1000 (1.7배) | 333 (1.7배) | 500 (1배) |

표에서 읽을 것이 세 가지 있다.

첫째, 멤버 수가 고정이면 SUM과 MEAN은 평시 대비 변화율이 같다. MEAN은 SUM을 멤버 수로 나눈 값이라서 비율이 달라지지 않는다. 둘의 차이는 절대값의 크기와, 멤버를 추가하거나 뺄 때 기준선이 움직이는 방식에서 나온다. "SUM이 더 민감하다"는 말은 성립하지 않는다.

둘째, MAX는 한 곳에 몰린 공격에 민감하다. 평시가 고른 서비스에서 order 하나가 공격받으면 MAX는 9배로 뛴다. 반대로 평시에 한 ALB가 지배적인 서비스에서는 MAX가 그 지배적인 ALB 값만 따라가서, 작은 ALB 하나가 공격을 받아도 MAX는 500 그대로다. 마지막 행이 이 경우다. payment가 항상 크면 MAX 그룹에서 나머지 ALB는 사실상 감시 대상에서 빠진다.

셋째, 세 곳에 고르게 들어오는 공격은 세 방식이 똑같이 3배로 본다. 집계 방식을 고르는 일은 공격이 어떻게 분포하느냐에 대한 가정을 고르는 일이다. 서비스 구성을 보고 트래픽이 균등하면 MEAN, 편중되어 있으면 SUM, 리소스마다 역할이 달라 합산이 의미 없으면 개별 보호에 맡기고 MAX 그룹은 따로 둔다.

### 그룹 생성과 헬스 체크 연결

멤버는 보호 등록이 끝난 리소스여야 한다. 그룹 생성에서 막히면 `list-protections`로 해당 ARN이 있는지부터 본다.

`--pattern`에 따라 필요한 옵션이 달라지고, `BY_RESOURCE_TYPE`을 쓰면 나중에 보호 등록하는 같은 종류의 리소스가 자동으로 그룹에 들어온다. 이 방식은 ALB가 늘어나는 환경에서 그룹 갱신을 잊는 문제를 없애 주지만, 서로 다른 서비스의 ALB가 한 그룹에 섞인다.

```bash
aws shield create-protection-group \
  --protection-group-id order-service \
  --aggregation MEAN \
  --pattern ARBITRARY \
  --members \
    arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/order-alb/1111111111111111 \
    arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/payment-alb/2222222222222222 \
    arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/search-alb/3333333333333333

aws shield list-resources-in-protection-group --protection-group-id order-service
```

헬스 체크는 보호(Protection) 단위로 연결한다. 그룹에 연결하는 것이 아니다. 보호 ID는 ARN으로 조회한다.

```bash
PID=$(aws shield describe-protection \
  --resource-arn arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/order-alb/1111111111111111 \
  --query 'Protection.Id' --output text)

aws shield associate-health-check \
  --protection-id "$PID" \
  --health-check-arn arn:aws:route53:::healthcheck/abcd1234-5678-90ab-cdef-1234567890ab

aws shield describe-protection --protection-id "$PID" --query 'Protection.HealthCheckIds'
```

### Terraform

보호, 헬스 체크 연결, 그룹을 같은 모듈에 둔다. 아래는 provider 문서의 인자 이름을 기준으로 썼고, 이 문서를 쓴 환경에는 Terraform이 없어서 `plan`으로 확인하지는 못했다. 적용 전에 `terraform validate`와 `plan`을 돌려야 한다.

```hcl
variable "albs" {
  type = map(object({
    arn      = string
    dns_name = string
  }))
}

resource "aws_route53_health_check" "alb" {
  for_each          = var.albs
  type              = "HTTPS"
  fqdn              = each.value.dns_name
  port              = 443
  resource_path     = "/healthz"
  request_interval  = 10
  failure_threshold = 2
  enable_sni        = true

  tags = { Name = "shield-${each.key}" }
}

resource "aws_shield_protection" "alb" {
  for_each     = var.albs
  name         = each.key
  resource_arn = each.value.arn
}

resource "aws_shield_protection_health_check_association" "alb" {
  for_each             = var.albs
  health_check_arn     = aws_route53_health_check.alb[each.key].arn
  shield_protection_id = aws_shield_protection.alb[each.key].id
}

resource "aws_shield_protection_group" "order_service" {
  protection_group_id = "order-service"
  aggregation         = "MEAN"
  pattern             = "ARBITRARY"
  members             = [for p in aws_shield_protection.alb : p.resource_arn]
}
```

`aws_shield_protection_group`의 `members`가 `aws_shield_protection.alb`의 속성을 참조하므로 Terraform이 보호 등록을 먼저 만든다. 멤버 ARN을 변수에서 직접 가져오면 이 의존이 사라져서 `apply` 도중 그룹 생성이 보호 등록보다 앞서 실패할 수 있다.

### 헬스 체크가 항상 Unhealthy인 경우

헬스 체크를 연결하는 목적은 두 가지다. Shield의 health-based detection에 입력을 주는 것, 그리고 Proactive Engagement의 발동 조건을 만드는 것이다. 헬스 체크가 실제 서비스 상태를 반영하지 못하면 둘 다 무의미해진다. 겪기 쉬운 형태가 네 가지다.

경로가 인증을 요구하는 경우가 가장 흔하다. `/health`가 Spring Security 필터 체인 안에 있거나 ALB 리스너에 OIDC 인증 액션이 걸려 있으면 Route 53 헬스 체커는 401이나 403을 받는다.

Route 53은 2xx와 3xx를 정상으로 보고 나머지는 실패로 본다([판정 방식](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html)). 그래서 헬스 체크가 생성 직후부터 줄곧 Unhealthy이고 아무도 신경 쓰지 않는 상태가 된다.

상시 Unhealthy 헬스 체크는 실제 장애와 구분이 안 되므로 신호로서 가치가 없다.

반대 방향도 있다. 인증 액션이 로그인 페이지로 302를 돌려주면 3xx라서 항상 Healthy로 판정된다. 앱이 완전히 죽어도 ALB가 리다이렉트를 계속 내보내는 한 Unhealthy가 되지 않고, Proactive Engagement의 조건이 영영 충족되지 않는다.

WAF나 보안 그룹이 헬스 체커를 막는 경우가 있다. 지역 차단 규칙이나 rate-based 규칙이 Route 53 헬스 체커의 IP를 걸러내면 평상시에도 일부 체커가 실패한다. 헬스 체커 IP 대역은 AWS가 공개하는 `ip-ranges.json`의 `ROUTE53_HEALTHCHECKS` 서비스에서 얻어 허용한다.

경로가 CloudFront나 외부 프록시를 거치는 경우도 있다. ALB를 보호하면서 헬스 체크는 서비스 도메인(CloudFront로 향함)을 보게 두면, 캐시된 응답 때문에 ALB가 죽어도 Healthy로 남는다. ALB를 보호하는 헬스 체크는 ALB의 DNS 이름을 직접 가리켜야 한다. ALB가 호스트 기반 라우팅을 쓰면 기본 규칙에서 `/healthz`가 200을 내야 한다.

이런 문제를 막으려면 헬스 체크용 경로를 인증 앞단에서 200 고정으로 응답하게 따로 두는 쪽이 낫다. 앱 프로세스가 살아 있는지만 보고 DB까지 확인하지 않는다. DB가 느려진 것과 공격을 구분하지 못하기 때문이다. 연결한 뒤에는 Route 53 콘솔에서 상태가 Healthy인지 한 번 확인하고, 일부러 앱을 내려서 Unhealthy로 바뀌는지도 스테이징에서 본다.

## Proactive Engagement

### DRT가 먼저 연락하는 조건

Proactive Engagement를 켜 두면 공격이 탐지되고 그 리소스에 연결된 헬스 체크가 Unhealthy일 때 DRT가 등록된 연락처로 먼저 연락한다. 공격만 탐지됐다고 전화가 오지 않는다. 탐지된 이벤트와 Unhealthy가 겹쳐야 한다. 서비스가 공격을 흡수하고 있다면 DRT는 연락하지 않고, 그 판단은 CloudWatch 알람을 받은 온콜이 해야 한다.

필요한 조건은 세 가지다. Business 또는 Enterprise Support 플랜이 있어야 하고, 보호 리소스에 헬스 체크가 연결되어 있어야 하고, 연락처 목록에 전화번호가 최소 하나는 있어야 한다.

마지막 조건은 CLI 도움말에 "To enable proactive engagement, the contact list must include at least one phone number"로 적혀 있다.

시퀀스 다이어그램은 공격 탐지부터 DRT가 연락하기까지의 순서와, 조건이 충족되지 않을 때 연락 없이 끝나는 갈래를 보여준다.

```mermaid
sequenceDiagram
    participant ATK as 공격 트래픽
    participant ALB as ALB (보호 리소스)
    participant HC as Route 53 헬스 체크
    participant SH as Shield Advanced
    participant DRT as DRT
    participant OPS as 비상 연락처
    participant WAF as WAF Web ACL

    ATK->>ALB: 대량 요청
    SH->>SH: 이벤트 탐지
    ALB-->>HC: 응답 지연, 실패
    HC->>SH: Unhealthy
    alt Proactive Engagement ENABLED 이고 Unhealthy
        SH->>DRT: 에스컬레이션
        DRT->>OPS: 전화, 이메일
        OPS-->>DRT: 응답, 상황 공유
        DRT->>WAF: 규칙 추가 (DRT 역할 권한 필요)
    else 헬스 체크 Healthy 또는 미연결
        SH-->>OPS: 연락 없음, CloudWatch 알람만 발송
    end
```

DRT가 WAF 규칙을 대신 넣으려면 DRT 접근 권한(`associate-drt-role`)이 미리 부여되어 있어야 한다. 이 설정은 [Shield](Shield.md)의 DRT 권한 부여 절에 있다. 다이어그램 마지막의 규칙 추가가 실패하는 계정은 대개 이 단계가 빠져 있다.

### 등록 절차

연락처는 JSON 파일로 넘기는 편이 안전하다. 쉼표나 공백이 들어간 메모를 셸 인용 규칙에 맞춰 쓰는 일이 번거롭고 틀리기 쉽다. 전화번호는 국가 번호를 붙인 국제 형식으로 쓴다.

```json
[
  {
    "EmailAddress": "infra-oncall@example.com",
    "PhoneNumber": "+821012345678",
    "ContactNotes": "인프라 온콜 1차. 24시간 수신"
  },
  {
    "EmailAddress": "security-lead@example.com",
    "PhoneNumber": "+821098765432",
    "ContactNotes": "보안 담당 2차. 1차가 15분 안에 못 받을 때"
  }
]
```

```bash
aws shield associate-proactive-engagement-details \
  --emergency-contact-list file://contacts.json

aws shield enable-proactive-engagement

aws shield describe-subscription --query 'Subscription.ProactiveEngagementStatus'
```

상태는 `PENDING`을 거쳐 `ENABLED`가 된다. `PENDING`으로 남아 있으면 요청이 아직 처리되지 않은 것이므로 `ENABLED`가 될 때까지 켜졌다고 보고하지 않는다.

연락처 목록은 호출할 때마다 통째로 교체된다. 도움말에도 "The contacts that you provide here replace any contacts that were already defined"라고 적혀 있다.

연락처 한 명만 바꾸려고 `update-emergency-contact-settings`에 새 한 명만 넘기면 나머지가 사라진다. 수정할 때는 현재 목록을 먼저 받아서 고친다.

```bash
aws shield describe-emergency-contact-settings \
  --query 'EmergencyContactList' > contacts.json
# contacts.json 을 편집한 뒤
aws shield update-emergency-contact-settings \
  --emergency-contact-list file://contacts.json
```

### 연락처가 낡았을 때

구독 후 1년 반쯤 지난 계정에서 있을 법한 상황이다. 등록한 연락처 둘 다 구독을 진행했던 담당자와 그 팀장의 번호였고, 둘 다 팀을 옮긴 뒤였다.

이메일은 개인 계정이라 반송되거나 아무도 읽지 않는 받은편지함에 쌓였다. 공격이 와서 헬스 체크가 Unhealthy가 되고 DRT가 연락을 시도했지만 받는 사람이 없었고, 온콜은 CloudWatch 알람을 보고 한참 뒤에야 Support 케이스를 직접 열었다.

Proactive Engagement 상태는 내내 `ENABLED`였고 `describe-subscription`으로 보면 아무 이상이 없었다.

이 기능은 켜져 있는 것과 닿는 것이 별개다. 상태값은 설정이 있는지만 말해 준다.

연락처에 사람 번호를 넣으면 이동과 퇴사로 반드시 낡는다. 팀 공용 이메일 그룹과, 온콜 로테이션을 따라가는 번호(온콜 도구가 전달해 주는 전화번호)를 넣는 편이 낫다.

공용 번호를 쓸 수 없으면 분기마다 `describe-emergency-contact-settings` 결과를 온콜 명단과 맞춰 보는 일을 반복 일정에 넣는다.

헬스 체크도 같은 식으로 낡는다. ALB를 교체하면서 보호 등록은 새로 했는데 헬스 체크 연결을 빼먹으면, 새 리소스는 Proactive Engagement의 조건을 채우지 못한다. `list-protections`의 `HealthCheckIds` 개수가 0인 보호는 전화가 오지 않는 보호다.

## 비용 보호 신청

### 대상이 되는 사용량

비용 보호는 DDoS 때문에 늘어난 사용량만큼 AWS 크레딧을 신청하는 절차다. 자동으로 환불되지 않는다.

대상 리소스와 사용량은 표와 같다. 청구서에 찍히는 사용 유형 이름은 시점마다 바뀔 수 있으므로 신청 전에 [Shield Advanced 개발자 문서](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)의 비용 보호 장에서 확인한다.

| 보호 등록한 리소스 | 늘어난 사용량 중 신청 대상 | Cost Explorer 필터 서비스 |
|---|---|---|
| CloudFront 배포 | 데이터 전송, HTTP(S) 요청 | Amazon CloudFront |
| ALB, CLB | 로드 밸런서 사용량 (처리 용량 단위 증가분) | Amazon Elastic Load Balancing |
| Elastic IP를 단 EC2 | 인터넷으로 나가는 데이터 전송 | Amazon Elastic Compute Cloud |
| Route 53 호스티드 존 | DNS 쿼리 | Amazon Route 53 |
| Global Accelerator | 데이터 전송 | AWS Global Accelerator |

전제는 하나뿐이다. 그 리소스가 Shield Advanced 보호로 등록되어 있어야 한다.

### 신청 전에 모으는 것

크레딧은 Support 케이스로 신청하고 심사를 받는다. 신청 기한이 있으므로 공격이 끝나면 바로 증거를 모은다. 심사하는 쪽이 보고 싶은 것은 "공격이 있었고, 그 때문에 이만큼 늘었다"는 두 가지이므로 둘을 각각 자료로 만든다.

공격이 있었다는 근거는 이벤트 ID와 시간대다.

```bash
aws shield list-attacks \
  --resource-arns arn:aws:cloudfront::123456789012:distribution/E1ABCDEFGHIJKL \
  --start-time FromInclusive=$(date -d '-3 days' +%s),ToExclusive=$(date +%s) \
  --query 'AttackSummaries[].[AttackId,StartTime,EndTime,AttackVectors[].VectorType]' \
  --output json
```

늘어난 만큼은 Cost Explorer로 서비스별, 사용 유형별로 평소와 비교한다. 평소는 공격 직전 같은 요일 값이 가장 깔끔하다. 이벤트가 있던 주와 비교하면 마케팅 트래픽이 섞인다.

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-11-18,End=2026-11-25 \
  --granularity DAILY \
  --metrics UsageQuantity UnblendedCost \
  --filter '{"Dimensions":{"Key":"SERVICE","Values":["Amazon CloudFront"]}}' \
  --group-by Type=DIMENSION,Key=USAGE_TYPE
```

공격 날짜의 `UsageQuantity`를 평소 날짜와 나란히 두고, 사용 유형별로 증가분을 계산한다. 유형마다 단위가 다르므로 요청 수와 GB를 한 열에 섞지 않는다.

### Support 케이스에 붙이는 것

케이스에 붙이는 자료는 아래 목록과 같다. 이 목록은 내가 쓰는 구성이고, 필수 항목은 개발자 문서의 신청 절차를 따른다.

- 공격 이벤트 ID, 시작과 종료 시각(`list-attacks` 결과 원문)
- 대상 리소스 ARN과 `describe-protection` 결과
- 보호 등록 시점을 보여주는 CloudTrail의 `CreateProtection` 이벤트. 리소스가 언제부터 보호 대상이었는지 증명한다
- CloudWatch의 `DDoSAttackBitsPerSecond` 등 메트릭 그래프
- Cost Explorer 평소 대비 증가분 표(서비스, 사용 유형별)
- DDoS와 무관하게 늘어난 사용량이 있다면 구분해 둔 설명

이벤트가 진행 중일 때는 신청하지 않는다. 공격이 끝나고 청구가 확정되는 시점에 신청한다. 증가분이 아직 청구서에 반영되기 전이면 심사할 근거가 없다.

### 대상에서 빠지는 경우

가장 많이 나오는 실수는 구독만 하고 보호 등록을 안 한 리소스가 공격 대상이 된 경우다. 구독은 계정 단위이고 보호는 ARN 단위이므로, 등록하지 않은 리소스는 구독 여부와 관계없이 비용 보호 대상이 아니다. 모양은 이렇게 나온다.

CloudFront 배포는 등록했는데 오리진 ALB는 등록하지 않은 경우가 있다. 공격이 CloudFront를 우회해 ALB로 직접 들어오면(오리진 주소가 알려져 있을 때) ALB의 사용량 증가는 신청 대상이 아니다.

Route 53 호스티드 존을 보호하지 않은 채 DNS 쿼리가 폭증한 경우도 같다. Elastic IP를 단 EC2의 아웃바운드 전송도 EIP를 보호 등록하지 않았다면 해당하지 않는다.

그래서 서비스를 만들 때 CloudFront, ALB, EIP, 호스티드 존을 보호 등록 대상에 같이 넣어야 한다. 다음 절의 Firewall Manager 정책이 이 누락을 줄여 준다.

DDoS와 상관없는 증가도 대상이 아니다. 배포 직후 트래픽이 원래 늘었거나, 크롤러가 몰렸거나, 로그 버킷 복제로 전송량이 늘었다면 이 부분은 빼고 신청한다.

## Firewall Manager로 조직 전체에 적용

### 구조

계정이 여러 개일 때 계정마다 `create-protection`을 반복하는 방식은 새 계정과 새 리소스가 생길 때마다 누락이 생긴다. Firewall Manager는 Organizations 안에서 정책 하나를 만들어 두면 범위에 드는 멤버 계정의 리소스에 보호와 Web ACL을 자동으로 만든다.

다이어그램은 관리 계정에서 정책을 거쳐 멤버 계정 리소스에 닿는 경로와, 범위 밖 리소스가 조용히 제외되는 갈래를 보여준다.

```mermaid
flowchart TB
    ORG["Organizations 관리 계정"] -->|"associate-admin-account"| ADM["Firewall Manager 관리자 계정"]
    ADM --> P1["Shield Advanced 정책"]
    ADM --> P2["WAFv2 정책"]
    P1 --> SCOPE{"정책 범위: IncludeMap 와 리소스 태그"}
    P2 --> SCOPE
    SCOPE -->|"범위 안"| M1["멤버 계정 A: ALB, CloudFront"]
    SCOPE -->|"범위 안"| M2["멤버 계정 B: Elastic IP"]
    SCOPE -->|"범위 밖"| X["보호 없음, 오류도 없음"]
    M1 --> R["보호 등록과 Web ACL 연결 (자동 교정)"]
    M2 --> R
    R --> C["컴플라이언스 보고: list-compliance-status"]
```

### 사전 조건

Organizations 조직이 있어야 하고, 관리 계정에서 Firewall Manager 관리자 계정을 지정해야 한다.

```bash
aws fms associate-admin-account --admin-account 111122223333
```

Firewall Manager가 멤버 계정의 리소스를 인식하려면 대상 계정과 리전에서 AWS Config가 켜져 있어야 한다.

이 요건은 [Firewall Manager 개발자 문서](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)의 사전 조건 장에 있고, Config가 꺼진 계정은 정책이 있어도 리소스가 목록에 올라오지 않는다.

Shield Advanced 정책이 멤버 계정을 구독 상태로 만들어 주는지는 확인하지 못했다. 정책을 적용하기 전에 멤버 계정에서 `aws shield get-subscription-state`로 직접 확인한다.

CloudFront를 대상으로 하는 정책은 us-east-1 리전에서 만드는 것이 요건이다. 다른 리전의 Firewall Manager 콘솔에서는 CloudFront 정책을 만들 수 없는 경우가 있으니 CLI도 `--region us-east-1`로 맞춘다.

### Shield Advanced 정책

정책은 JSON으로 만든다. `ManagedServiceData`는 JSON을 문자열로 한 번 더 감싼 값이라 따옴표를 이스케이프해야 한다.

아래는 CLI 도움말에 나온 CloudFront용 구성을 따랐다. L7 자동 완화는 `COUNT`로 시작한다.

ALB, EIP 등 다른 리소스 유형을 대상으로 하는 Shield Advanced 정책은 도움말에 `ManagedServiceData`가 빈 문자열이라고 적혀 있다.

```json
{
  "PolicyName": "shield-advanced-cloudfront-prod",
  "SecurityServicePolicyData": {
    "Type": "SHIELD_ADVANCED",
    "ManagedServiceData": "{\"type\":\"SHIELD_ADVANCED\",\"automaticResponseConfiguration\":{\"automaticResponseStatus\":\"ENABLED\",\"automaticResponseAction\":\"COUNT\"},\"overrideCustomerWebaclClassic\":false,\"optimizeUnassociatedWebACL\":true}"
  },
  "ResourceType": "AWS::CloudFront::Distribution",
  "ResourceTags": [{ "Key": "ddos-protect", "Value": "true" }],
  "ExcludeResourceTags": false,
  "RemediationEnabled": false,
  "IncludeMap": { "ORG_UNIT": ["ou-abcd-12345678"] }
}
```

```bash
aws fms put-policy --policy file://shield-policy.json --region us-east-1
```

Shield Advanced 정책이 지원하는 리소스 유형은 `AWS::ElasticLoadBalancingV2::LoadBalancer`, `AWS::ElasticLoadBalancing::LoadBalancer`, `AWS::EC2::EIP`, `AWS::CloudFront::Distribution`이다. 정책은 리소스 유형마다 따로 만든다.

처음에는 `RemediationEnabled`를 `false`로 둔다. 이 값이 `false`면 Firewall Manager는 비준수 리소스를 보고만 하고 고치지 않는다. 보고서에서 범위가 의도대로 잡혔는지 본 다음 `true`로 바꾸면 이후에 범위에 들어오는 리소스에 자동으로 적용된다.

### 정책 범위와 태그

범위는 두 겹으로 정해진다. `IncludeMap`과 `ExcludeMap`이 계정 또는 OU를 거르고, `ResourceTags`가 그 안에서 리소스를 거른다. 태그 동작은 아래 세 가지를 알아 두어야 한다.

`ExcludeResourceTags`가 `false`고 `ResourceTags`가 있으면 그 태그가 붙은 리소스만 범위에 들어온다. 태그가 없는 새 ALB는 범위 밖이다. 정책 상태는 정상이고 컴플라이언스도 전부 초록인데 새 ALB에는 보호가 없는 상황이 이렇게 만들어진다. 오류가 나지 않기 때문에 알아채기 어렵다.

`ExcludeResourceTags`를 `true`로 두면 반대가 된다. 그 태그가 붙은 리소스만 범위에서 빠지고 나머지는 전부 들어온다. 보호가 빠지는 것보다 불필요한 보호가 생기는 편이 낫다면 이 방식을 쓰고, 제외할 리소스에 `ddos-exempt=true` 같은 태그를 단다.

태그는 키와 값이 모두 같아야 일치한다. 여러 태그를 쓰면 기본은 AND이고 `ResourceTagLogicalOperator`를 `OR`로 바꿀 수 있다. 값이 빈 문자열인 태그는 빈 문자열인 태그와만 일치한다. `ddos-protect`와 `ddos-protect=true`는 다른 태그다.

보호 개수에도 한도가 있다. `describe-subscription`의 `Limits`에 보호 유형별 최대 개수가 나온다. 정책으로 한꺼번에 적용하다 한도에 걸리면 일부 리소스만 보호되고 나머지는 비준수 상태로 남는다. 범위를 넓히기 전에 대상 개수와 한도를 맞춰 본다. 한도는 서포트에 올려 요청한다.

범위에서 빠진 리소스의 보호는 정리되지 않는다. 정책의 `DeleteUnusedFMManagedResources`는 Shield Advanced 정책에서는 쓸 수 없다고 도움말에 명시되어 있다. 태그를 지우거나 계정을 OU 밖으로 옮겨도 이미 만들어진 보호는 남고, 정리는 수동이다.

### 자동 교정이 기존 WAF를 덮어쓰는 경우

Shield Advanced 정책은 보호 등록을 하고, WAF 규칙은 별도의 WAFv2 정책이 올린다. 두 정책을 같이 쓰는 조직에서 자동 교정이 일으키는 사고는 후자에서 나온다.

멤버 계정이 이미 자기 Web ACL을 ALB에 연결해 둔 경우를 생각한다. WAFv2 정책의 `ManagedServiceData`에는 `overrideCustomerWebACLAssociation`이라는 값이 있고, `RemediationEnabled`가 `true`일 때 이 값에 따라 동작이 갈린다.

`false`면 이미 다른 Web ACL이 연결된 리소스는 Firewall Manager가 건드리지 않고 비준수로 보고한다. 정책 규칙은 그 리소스에 적용되지 않는다. 컴플라이언스 목록에 붉은 줄이 남는 대신 기존 보호는 그대로다.

`true`면 Firewall Manager가 기존 연결을 끊고 정책의 Web ACL을 연결한다. 팀이 몇 달에 걸쳐 쌓은 rate-based 규칙, IP 허용 목록, 커스텀 규칙이 담긴 기존 Web ACL은 삭제되지는 않지만 리소스에서 분리된다.

그 순간부터 해당 ALB를 지키는 것은 정책의 규칙뿐이다. 정책에 팀 고유 규칙이 없으면 직전까지 막던 것이 열린다.

분리 동작의 정확한 범위는 개발자 문서의 WAF 정책 장에서 확인한다.

그래서 교정을 켜기 전에 순서를 둔다. 멤버 계정의 기존 Web ACL 연결 현황을 `aws wafv2 list-resources-for-web-acl`로 뽑아 어떤 리소스가 이미 보호 중인지 파악한다.

기존 규칙 중 조직 공통으로 올릴 만한 것은 정책의 규칙 그룹으로 옮기고, 팀 고유 규칙은 Firewall Manager가 만든 Web ACL 안에 계정이 직접 추가하는 방식으로 이전한다. 먼저 테스트 OU 하나에 `overrideCustomerWebACLAssociation`을 `true`로 걸어 연결이 바뀌는 모습을 확인한 뒤 확대한다.

```bash
aws fms list-compliance-status --policy-id <policy-id>

aws fms get-compliance-detail \
  --policy-id <policy-id> \
  --member-account 444455556666
```

`get-compliance-detail`은 계정 하나의 비준수 리소스와 사유를 보여준다. 교정을 켠 직후 한동안은 이 명령을 계정별로 반복해서 어느 리소스가 어떤 상태로 바뀌었는지 기록해 둔다.

## 공격 중 대응 runbook

### 흐름

알람이 울린 뒤 처음 15분 동안 할 일을 정해 두지 않으면 사람마다 다른 순서로 움직인다. 다이어그램은 알람에서 시작해 계층을 판별하고 대응을 고르는 분기를 보여준다.

```mermaid
flowchart TD
    A["DDoSDetected 알람"] --> B["list-attacks 로 진행 중 이벤트 확인"]
    B --> C{"어느 메트릭이 치솟는가"}
    C -->|"BitsPerSecond, PacketsPerSecond"| D["L3 L4 공격: Shield 가 자동 완화, 서비스 영향만 감시"]
    C -->|"RequestsPerSecond"| E["L7 공격: WAF 규칙 확인"]
    E --> F{"서비스 영향 있음"}
    F -->|"있음"| G["WAF 규칙 Count 를 Block 으로, 필요 시 Support 케이스 Urgent"]
    F -->|"없음"| H["Count 로 관찰 유지"]
    D --> I["종료 후 describe-attack 으로 기록"]
    G --> I
    H --> I
```

### 메트릭 확인

공격 중에 쓰는 메트릭은 네 개다. 네임스페이스는 `AWS/DDoSProtection`이고 `ResourceArn` 차원이 필요하다. CloudFront, Route 53, Global Accelerator 같은 글로벌 리소스의 메트릭은 us-east-1에서 조회해야 한다. 리전을 틀리면 데이터가 비어 있어서 공격이 없는 것처럼 보인다.

| 메트릭 | 의미 | 읽는 법 |
|---|---|---|
| DDoSDetected | 탐지 여부 (0 또는 1) | 1이면 이벤트가 진행 중이다 |
| DDoSAttackBitsPerSecond | 공격 대역폭 | L3/L4 볼류메트릭 공격의 크기 |
| DDoSAttackPacketsPerSecond | 공격 패킷 수 | SYN Flood처럼 패킷 수로 압박하는 공격에서 치솟는다 |
| DDoSAttackRequestsPerSecond | L7 공격 요청 수 | HTTP Flood. WAF 규칙을 만질 근거가 된다 |

```bash
ARN=arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/order-alb/1111111111111111

for M in DDoSDetected DDoSAttackBitsPerSecond DDoSAttackPacketsPerSecond DDoSAttackRequestsPerSecond; do
  echo "== $M"
  aws cloudwatch get-metric-statistics \
    --namespace AWS/DDoSProtection \
    --metric-name "$M" \
    --dimensions Name=ResourceArn,Value="$ARN" \
    --start-time "$(date -u -d '-30 min' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 60 --statistics Maximum \
    --query 'sort_by(Datapoints,&Timestamp)[].[Timestamp,Maximum]' --output text
done
```

세 값이 모두 0인데 서비스가 느리다면 Shield가 보지 못하는 문제를 먼저 의심한다. 보호 등록이 안 된 리소스이거나 공격이 아닌 정상 트래픽 폭증일 수 있다. `describe-protection --resource-arn`이 `ResourceNotFoundException`을 내면 그 리소스는 Standard만 받고 있다.

### 이벤트 조회

진행 중인 이벤트는 시간 범위 없이 `list-attacks`를 부르면 나온다. 도움말에 "all ongoing DDoS attacks or all DDoS attacks during a specified time period"로 적혀 있다.

```bash
aws shield list-attacks \
  --resource-arns "$ARN" \
  --query 'AttackSummaries[].[AttackId,StartTime,EndTime,AttackVectors[].VectorType]' \
  --output json

aws shield describe-attack --attack-id <attack-id>
```

`describe-attack`이 돌려주는 JSON은 길다. 읽을 곳을 정해 두고 쿼리로 줄인다.

```bash
aws shield describe-attack --attack-id <attack-id> \
  --query 'Attack.{start:StartTime,end:EndTime,mitigations:Mitigations[].MitigationName,props:AttackProperties[].{layer:AttackLayer,by:AttackPropertyIdentifier,total:Total,unit:Unit,top:TopContributors[0:3]}}'
```

### 사후 분석 보고서 읽는 법

이벤트 상세는 Shield 콘솔의 Events에서 보거나 `describe-attack` 결과로 본다. 아래는 값이 가상인 응답의 일부다. 필드 구조는 CLI 도움말의 출력 정의를 따랐다.

```json
{
  "AttackId": "a1b2c3d4-0000-1111-2222-333344445555",
  "ResourceArn": "arn:aws:elasticloadbalancing:...:loadbalancer/app/order-alb/1111111111111111",
  "StartTime": "2026-11-21T03:12:00+09:00",
  "EndTime": "2026-11-21T03:58:00+09:00",
  "AttackProperties": [
    {
      "AttackLayer": "APPLICATION",
      "AttackPropertyIdentifier": "SOURCE_COUNTRY",
      "TopContributors": [
        { "Name": "XX", "Value": 61000 },
        { "Name": "YY", "Value": 9000 }
      ],
      "Unit": "REQUESTS",
      "Total": 82000
    }
  ],
  "Mitigations": [{ "MitigationName": "..." }]
}
```

읽는 순서는 이렇다.

`AttackLayer`로 계층부터 가른다. `NETWORK`는 L3/L4, `APPLICATION`은 L7이다.

보고서에 L7 이벤트가 있으면 WAF 규칙을 손봐야 하는 사건이고, `NETWORK`뿐이라면 Shield가 흡수한 사건이라 서비스 영향이 있었는지만 보면 된다.

네트워크 계층 이벤트의 상위 기여자는 `describe-attack`이 아니라 CloudWatch 메트릭에서 본다. 도움말에도 그렇게 적혀 있다.

`AttackPropertyIdentifier`는 `SOURCE_COUNTRY`, `SOURCE_ASN`, `SOURCE_IP_ADDRESS`, `SOURCE_USER_AGENT`, `REFERRER`, `DESTINATION_URL` 등으로 나온다. 여기서 다음 방어 규칙의 후보가 나온다.

`TopContributors`의 `Value`는 `Total`에 대한 비율로 읽는다. 위 예시는 국가 하나가 82,000 중 61,000을 차지하므로 지역 차단 또는 해당 국가에 한정한 rate-based 규칙이 후보다.

기여자가 고르게 퍼져 있고 `SOURCE_IP_ADDRESS`가 수천 개라면 IP 차단은 효과가 없고 URL과 User-Agent 패턴, rate-based 규칙으로 가야 한다.

`Value`는 도움말상 "Protection units"로 표현되는 값이라 절대 트래픽 양이 아니다.

`DESTINATION_URL` 항목이 있으면 공격이 어디를 노렸는지 알 수 있다. 로그인이나 검색 같은 무거운 엔드포인트 하나에 몰려 있으면 해당 경로에만 더 낮은 rate 한도를 거는 규칙으로 막는다.

`VectorType`은 공격 방식이다. `SYN_FLOOD`, `DNS_REFLECTION`, `UDP_TRAFFIC`, `HTTP_REFLECTION` 같은 값이 온다. 반사형 공격(`*_REFLECTION`)은 출발지가 위조된 증폭 트래픽이어서 소스 IP를 막을 수 없고, 이 계열이 반복되면 열려 있는 UDP 포트가 없는지 SG와 NACL을 다시 본다.

`Mitigations`에는 취해진 완화 조치가 나온다. 자동 완화가 켜져 있었는데 이 목록이 비어 있다면 자동 완화가 걸리지 않았을 가능성이 크므로 WAF 연결과 규칙 상태부터 본다.

서비스 영향이 있었다면 `StartTime`과 영향이 시작된 시각의 차이를 계산한다.

이 차이가 탐지 지연이다. 헬스 체크 간격과 임계값이 클수록 커지므로, 개선 여부는 이 숫자를 사건마다 기록해 두고 비교한다.

마지막으로 `StartTime`과 `EndTime`, 대상 ARN, 관찰한 서비스 영향, 취한 조치를 한 곳에 적어 둔다. 비용 보호를 신청할 때 이 기록이 그대로 들어간다.

## 참고

- [Shield](Shield.md) — 구독, 보호 등록, DRT 권한 부여
- [WAF](WAF.md) — Web ACL과 rate-based 규칙
- [AWS WAF, Shield, Firewall Manager 개발자 문서](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
- [Firewall Manager 개발자 문서](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)
- [Shield Advanced API 레퍼런스](https://docs.aws.amazon.com/waf/latest/DDOSAPIReference/Welcome.html)
- [AWS CLI shield 명령](https://docs.aws.amazon.com/cli/latest/reference/shield/index.html)
- [AWS CLI fms 명령](https://docs.aws.amazon.com/cli/latest/reference/fms/index.html)
- [Route 53 헬스 체크 판정 방식](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html)
- [Terraform aws_shield_protection_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/shield_protection_group)
- [Terraform aws_shield_protection_health_check_association](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/shield_protection_health_check_association)
