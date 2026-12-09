---
title: AWS Shield
tags: [aws, security, network, cdn, cloud]
updated: 2026-12-09
---

# AWS Shield

Shield는 AWS 리소스 앞단에서 DDoS 트래픽을 흡수하는 관리형 서비스다. Standard는 모든 계정에 기본으로 붙어 있고, Advanced는 월 $3,000 약정으로 구독한다. 두 티어의 차이는 "방어 성능"보다 "무엇을 볼 수 있고, 누가 대신 움직여 주고, 어떤 리소스를 직접 지정했는가"에 가깝다. 이 문서는 두 티어가 어디까지 막아 주는지, 구독하고도 아무것도 보호받지 못하는 설정 실수가 어떤 모양인지를 중심으로 정리한다.

## DDoS 공격이 들어오는 층

DDoS는 여러 곳에서 동시에 트래픽을 보내 서비스를 못 쓰게 만드는 공격이다. 어느 계층을 노리느냐에 따라 막는 주체가 갈린다. Shield를 이해하려면 이 구분이 먼저다.

| 계층 | 대표 공격 | 소진되는 자원 | 막는 곳 |
|---|---|---|---|
| L3/L4 대역폭 | UDP Flood, ICMP Flood, DNS Amplification | 네트워크 대역폭 | Shield (Standard, Advanced) |
| L3/L4 프로토콜 | SYN Flood, 반사 공격 | 연결 테이블, 장비 CPU | Shield (Standard, Advanced) |
| L7 애플리케이션 | HTTP Flood, Slowloris | 웹 서버 스레드, DB 커넥션 | WAF, 앱 자체의 용량 |

L3/L4 공격은 패킷 모양 자체가 비정상이거나 양이 압도적이라 네트워크 장비 수준에서 걸러낼 수 있다. L7은 다르다. 정상 브라우저가 보내는 것과 똑같은 GET 요청이 초당 수만 개 들어오는 경우, 패킷만 봐서는 공격인지 이벤트 트래픽인지 구분이 안 된다. 요청의 내용과 빈도를 보는 WAF가 있어야 하는 이유가 이것이다.

## 트래픽이 지나가는 경로

아래 도식은 인터넷에서 들어온 트래픽이 계층별로 어디에서 걸러지는지 보여준다. Shield는 엣지와 ELB 앞단에서 L3/L4를 처리하고, WAF는 그 뒤에서 HTTP 요청을 해석한다. 애플리케이션까지 도달하는 것은 두 단계를 모두 통과한 요청뿐이다.

```mermaid
flowchart LR
    NET["인터넷 트래픽"] --> EDGE
    subgraph EDGE["Shield 보호 구간 (L3/L4)"]
        direction TB
        CF["CloudFront / Route 53 / Global Accelerator"]
        ELB["ALB / NLB / Elastic IP"]
    end
    EDGE --> WAF["WAF (L7 규칙, Rate-based)"]
    WAF --> APP["애플리케이션 (EC2 / ECS)"]
    EDGE -. "UDP Flood, SYN Flood 차단" .-> DROP1["폐기"]
    WAF -. "HTTP Flood, 봇 요청 차단" .-> DROP2["차단"]
```

CloudFront를 맨 앞에 두면 공격 트래픽이 오리진에 닿기 전에 엣지에서 끝난다. ALB를 인터넷에 직접 노출하면 ALB 앞에서 L3/L4는 Shield가 걸러 주지만 L7 요청은 WAF 규칙이 없는 한 그대로 타깃까지 내려온다.

## Shield Standard

별도 가입이 없다. 계정을 만든 순간부터 CloudFront, Route 53, ELB(ALB, CLB, NLB), Global Accelerator 앞단에서 SYN/ACK Flood, UDP 반사, DNS Query Flood 같은 흔한 L3/L4 공격을 자동으로 완화한다. 설정할 것도, 켜고 끌 것도 없다.

문제는 "보호받고 있다"는 사실을 확인할 방법이 거의 없다는 점이다. Standard로 막은 공격은 계정 쪽에 메트릭이나 이벤트로 남지 않는다. 대시보드에서 DDoSDetected를 찾아봐도 아무것도 안 나오고, 그건 공격이 없어서가 아니라 Standard에는 그 메트릭이 없어서다. 공격이 들어왔는지, 얼마나 막았는지는 알 수 없고, 막지 못한 쪽의 증상(지연, 5xx, Unhealthy)만 보인다.

Standard가 보호하는 범위에는 한계가 분명하다.

- L7 공격은 대상이 아니다. WAF 규칙이 없으면 정상 요청과 같은 취급을 받는다.
- 리소스 자체의 용량은 늘려 주지 않는다. 네트워크 앞단에서 공격 패킷을 걸러도, 통과한 요청이 많으면 EC2 CPU와 DB 커넥션은 그대로 소진된다.
- 스케일링으로 늘어난 비용은 보상되지 않는다. Auto Scaling이 공격 트래픽에 맞춰 인스턴스를 늘리면 그 비용은 그대로 청구된다.
- 공격 중에 AWS 쪽 담당 팀에 붙을 수 없다. 일반 Support 플랜의 응답 시간 안에서 움직여야 한다.

## Shield Advanced가 더하는 것

Advanced를 구독하면 Standard의 L3/L4 방어 위에 다음이 얹힌다. 보호받는 리소스를 직접 지정한다는 점이 모든 기능의 전제 조건이다.

```mermaid
flowchart TB
    subgraph STD["Standard (전 계정 기본)"]
        S1["L3/L4 자동 완화"]
        S2["CloudFront, Route 53, ELB, Global Accelerator 앞단"]
    end
    subgraph ADV["Advanced (구독 + 리소스 등록)"]
        A1["L3/L4 완화 (Standard와 같은 엔진)"]
        A2["Health-based detection"]
        A3["L7 자동 완화 (WAF 규칙 자동 생성)"]
        A4["DDoSDetected 등 메트릭, 공격 보고서"]
        A5["DRT 지원, 비용 보호 크레딧 신청"]
    end
    STD --> ADV
```

L3/L4 방어력 자체는 Standard와 같은 인프라를 쓴다. Advanced를 구독한다고 SYN Flood를 더 잘 막는 것은 아니다. 달라지는 것은 L7 대응 수단, 공격의 가시성, 그리고 사람과 비용 쪽 안전장치다.

### Health-based detection

Shield는 트래픽 패턴만 보지 않고, 보호 대상에 연결한 Route 53 헬스 체크가 실패하면 공격 가능성이 높다고 보고 탐지 임계값을 낮춘다. ALB 타깃이 Unhealthy로 돌아서기 시작했을 때 같은 규모의 트래픽을 더 빨리 공격으로 판단한다는 의미다. 헬스 체크를 연결하지 않으면 이 보강이 빠진다.

### L7 자동 완화

보호 대상이 CloudFront 배포나 ALB이고 WAF Web ACL이 연결돼 있으면 Shield가 공격 패턴을 보고 WAF 규칙을 직접 만들어 적용하는 기능을 켤 수 있다. DRT가 사람 손으로 하는 일과 별개로, 시스템이 자동으로 돌리는 부분이다.

```bash
aws shield enable-application-layer-automatic-response \
  --resource-arn arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/my-alb/1234567890abcdef \
  --action Block={}
```

처음 켤 때는 `Count={}`로 시작해서 정상 요청이 걸리는지 로그로 확인하고, 문제 없으면 `Block={}`으로 바꾸는 편이 안전하다. 이벤트 트래픽이 몰린 날 자동 규칙이 정상 사용자를 막는 사고가 날 수 있다.

### 비용 보호

DDoS로 보호 리소스의 사용량이 급증하면 그 증가분에 대해 AWS Support에 크레딧을 신청할 수 있다. "DDoS를 맞으면 비용이 전부 면제된다"가 아니다. 조건은 세 가지다.

- 해당 리소스가 Shield Advanced 보호 대상으로 등록돼 있어야 한다.
- 대상은 보호 리소스(CloudFront, Route 53, ELB, Elastic IP, Global Accelerator)에서 DDoS 때문에 늘어난 사용량 급증분이다. 평소 트래픽이나 DDoS와 무관한 증가는 포함되지 않는다.
- 자동으로 환불되지 않는다. 공격이 끝난 뒤 Support 케이스를 열어 신청하고 심사를 받아야 하고, 승인되면 계정 크레딧으로 돌아온다.

보호 대상에 등록하지 않은 리소스의 급증분은 신청 자체가 안 된다. 뒤의 "구독만 하고 등록하지 않은 경우"에서 다시 다룬다.

## 구독과 보호 리소스 등록

구독과 등록은 별개의 단계다. 구독은 계정 단위이고, 보호는 리소스 ARN 단위다.

```bash
# 계정 구독 (1년 약정, 자동 갱신)
aws shield create-subscription

# 보호 리소스 등록 (ARN마다 한 번씩)
aws shield create-protection \
  --name my-alb-protection \
  --resource-arn arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/my-alb/1234567890abcdef

# 등록된 보호 확인
aws shield list-protections
```

아래 도식은 구독과 등록이 따로 일어나는 두 단계이고, 등록 여부에 따라 보호 범위가 갈리는 것을 보여준다.

```mermaid
flowchart LR
    SUB["create-subscription (계정 단위)"] --> CHK{"create-protection으로 ARN 등록?"}
    CHK -- "등록함" --> ADV["Advanced 보호: DDoSDetected, DRT, 비용 보호"]
    CHK -- "등록 안 함" --> STDONLY["Standard와 동일한 보호"]
```

구독 후에 `list-protections`가 빈 배열이라면 지금 보호받는 것은 Standard와 똑같다.

### 보호 그룹

리소스 여러 개를 묶어서 한 단위로 탐지하고 싶을 때 보호 그룹을 만든다. 같은 서비스의 ALB 3개처럼, 개별 리소스의 트래픽은 작아도 합치면 공격이 보이는 경우에 쓴다. 알림 설정이 아니라 리소스 그룹핑 기능이다.

```bash
aws shield create-protection-group \
  --protection-group-id order-service \
  --aggregation MEAN \
  --pattern ARBITRARY \
  --members arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/order-alb/1111 \
            arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/payment-alb/2222
```

`--pattern`은 값에 따라 필요한 옵션이 다르다. `ALL`은 `--members` 없이 보호된 리소스 전부를 묶고, `ARBITRARY`는 `--members`를 직접 나열하고, `BY_RESOURCE_TYPE`은 `--resource-type`을 받는다. `ALL`에 `--members`를 같이 넘기면 오류가 난다. 집계 방식(`--aggregation`)은 SUM, MEAN, MAX 중에서 고른다.

## Health-based detection 설정

헬스 체크를 보호 대상에 연결한다.

```bash
aws route53 create-health-check \
  --caller-reference "$(date +%s)" \
  --health-check-config '{
    "Type": "HTTPS",
    "FullyQualifiedDomainName": "api.example.com",
    "Port": 443,
    "ResourcePath": "/health",
    "RequestInterval": 10,
    "FailureThreshold": 2
  }'

aws shield associate-health-check \
  --protection-id a1b2c3d4-5678-90ab-cdef-1234567890ab \
  --health-check-arn arn:aws:route53:::healthcheck/abc123
```

`RequestInterval`을 10초로 쓰는 fast 체크는 30초 체크보다 요금이 더 붙는다. 대신 실패를 확정하는 시간이 줄어든다. 감지 지연은 대략 `간격 × 임계값`이라서 30초에 임계값 3이면 헬스 체크 한 단계만 90초가 걸리고, 10초에 임계값 2면 20초 안팎이다. 헬스 체크 대상 경로(`/health`)는 DB까지 확인하는 deep check보다 앱 프로세스 수준의 가벼운 응답이 낫다. 공격 중에 DB가 느려져서 헬스 체크가 실패하는 것과 공격 자체를 구분하기 어려워지고, 헬스 체크 요청이 오히려 부하를 키울 수 있다.

## 공격 알림 구성

Advanced 보호 리소스에서 공격을 탐지하면 CloudWatch `AWS/DDoSProtection` 네임스페이스의 `DDoSDetected` 메트릭이 1이 된다. 알림은 이 메트릭에 알람을 걸고 SNS 토픽으로 보내는 구조다. 먼저 SNS 토픽과 구독을 만든다.

```bash
aws sns create-topic --name ddos-alerts

aws sns subscribe \
  --topic-arn arn:aws:sns:ap-northeast-2:123456789012:ddos-alerts \
  --protocol email \
  --notification-endpoint oncall@example.com
```

알람은 보호 리소스 ARN을 dimension으로 지정해서 만든다. 메트릭이 리소스별로 발행되기 때문에 dimension 없이 알람을 만들면 데이터가 없는 알람이 된다.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name shield-ddos-detected-my-alb \
  --alarm-description "DDoS attack detected on my-alb" \
  --namespace AWS/DDoSProtection \
  --metric-name DDoSDetected \
  --dimensions Name=ResourceArn,Value=arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/my-alb/1234567890abcdef \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-northeast-2:123456789012:ddos-alerts
```

CloudFront 배포나 Route 53 같은 글로벌 리소스를 보호한다면 알람과 SNS 토픽은 us-east-1에 만들어야 한다. 리전을 틀리면 알람이 영원히 `INSUFFICIENT_DATA` 상태로 남는다.

## 공격 발생부터 완화까지의 흐름

아래 도식은 공격이 시작된 시점부터 완화가 적용되는 순서를 보여준다. 탐지 시각은 헬스 체크 실패 판정 시점에 묶여 있고, 알람과 DRT 개입은 그 뒤에 일어난다.

```mermaid
sequenceDiagram
    participant ATK as 공격자
    participant ALB as ALB (보호 리소스)
    participant HC as Route 53 헬스 체크
    participant SH as Shield Advanced
    participant CW as CloudWatch Alarm
    participant SNS as SNS 토픽
    participant OPS as 온콜 담당자
    participant DRT as DRT
    participant WAF as WAF Web ACL

    ATK->>ALB: 대량 HTTP 요청
    ALB-->>HC: 응답 지연, 타임아웃
    HC->>SH: 헬스 체크 실패 (간격 x 임계값)
    SH->>SH: 공격 탐지, 탐지 임계값 하향
    SH->>CW: DDoSDetected = 1
    CW->>SNS: 알람 발송
    SNS-->>OPS: 이메일, 슬랙 알림
    OPS->>DRT: Support 케이스 (Urgent)
    DRT->>WAF: 규칙 추가 (DRT 역할 권한)
    WAF-->>ATK: 공격 트래픽 차단
```

Proactive engagement를 켜 두면 헬스 체크 실패 시 DRT가 먼저 등록된 연락처로 접촉한다. 이 기능과 DRT 지원 자체가 Business 또는 Enterprise Support 플랜을 요구한다. Developer 플랜이나 Basic 플랜에서 Advanced만 구독하면 DRT는 붙지 않는다.

### DRT 권한 부여

DRT가 WAF 규칙을 대신 넣으려면 계정이 DRT에게 접근 권한을 줘야 한다. 인라인 정책에 `wafv2:*`를 쓰는 대신 AWS 관리형 정책 `AWSShieldDRTAccessPolicy`를 붙인다. 이 정책은 DRT가 필요한 WAF, Shield, CloudWatch 읽기 권한 범위로 AWS가 관리한다.

```bash
cat > drt-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "drt.shield.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

aws iam create-role \
  --role-name DRTRole \
  --assume-role-policy-document file://drt-trust.json

aws iam attach-role-policy \
  --role-name DRTRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSShieldDRTAccessPolicy

aws shield associate-drt-role \
  --role-arn arn:aws:iam::123456789012:role/DRTRole
```

DRT가 공격 분석에 쓸 WAF 로그나 ALB 액세스 로그가 S3에 있다면 `aws shield associate-drt-log-bucket --log-bucket <버킷>`으로 읽기 권한도 따로 준다. 이 단계를 빼먹으면 DRT가 접촉해도 볼 로그가 없어서 첫 분석에서 시간이 걸린다.

## WAF Rate-based 규칙

L7 방어의 기본은 IP별 요청 수 제한이다. Shield Advanced의 자동 완화는 공격 중에 규칙을 만들어 주는 방식이고, 평소에 걸어 두는 Rate-based 규칙은 공격이 시작되는 순간 첫 방어선이 된다.

```json
{
  "Name": "HTTPFloodProtection",
  "Priority": 0,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 2000,
      "AggregateKeyType": "IP"
    }
  },
  "Action": { "Block": {} },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "HTTPFloodProtection"
  }
}
```

기본 평가 구간 5분 동안 같은 IP에서 2,000개를 넘으면 차단한다. 같은 사무실 NAT 뒤에서 수백 명이 쓰는 서비스에서는 한도를 낮게 잡으면 정상 사용자가 함께 막힌다. 처음에는 `Count`로 걸어서 지표를 며칠 보고 한도를 정한다.

## 설정이 어긋나서 보호가 비어 있던 경우

Shield 설정은 켜져 있어도 보호가 없는 상태가 쉽게 만들어진다. 겪을 만한 네 가지를 정리한다.

### Standard만 믿고 L7 HTTP Flood를 맞은 경우

CloudFront 없이 ALB를 인터넷에 직접 열어 두고 Standard만 쓰던 서비스가 있다. 어느 날 특정 API에 정상 브라우저처럼 보이는 GET 요청이 초당 수만 건씩 들어왔다. 패킷은 하나도 비정상이 아니었으니 Shield Standard 쪽에서는 걸러낼 것이 없었다. ALB는 요청을 계속 받아 타깃으로 넘겼고, 타깃 EC2의 CPU가 먼저 한계에 닿았다. 헬스 체크 응답이 늦어지면서 타깃이 하나씩 Unhealthy로 빠졌고, 남은 타깃에 부하가 몰려 연쇄적으로 전부 Unhealthy가 됐다. 모든 타깃이 Unhealthy가 되면 ALB는 요청을 전체 타깃에 그대로 내보내는 방식으로 동작하기 때문에, 서비스 장애는 풀리지 않고 서버만 더 괴롭힘을 당한다.

아래 도식은 이 장애가 타깃에서 ALB로 번지는 순서다. 패킷 수준에서 걸러지는 것이 없어서 부하가 그대로 EC2 CPU까지 내려오고, Unhealthy 전환이 연쇄로 이어지는 고리를 보면 된다.

```mermaid
flowchart TB
    REQ["정상 브라우저처럼 보이는 GET 요청 (초당 수만 건)"] --> STD["Shield Standard: 비정상 패킷 없음, 걸러낼 것 없음"]
    STD --> ALB["ALB: 요청을 그대로 타깃에 전달"]
    ALB --> CPU["타깃 EC2 CPU 한계"]
    CPU --> SLOW["헬스 체크 응답 지연"]
    SLOW --> UNH["타깃 하나씩 Unhealthy"]
    UNH --> LOAD["남은 타깃에 부하 집중"]
    LOAD --> CPU
    UNH --> ALL["전체 타깃 Unhealthy: ALB가 전체 타깃에 요청 분산"]
    ALL --> OUT["서비스 장애 지속"]
```

이 상황에서 CloudWatch를 보면 ALB의 `RequestCount`만 비정상적으로 높고, Shield 메트릭은 비어 있다. 처음 하는 대응은 WAF에 Rate-based 규칙을 급히 붙이는 일이 되는데, 평소에 규칙을 걸어 두지 않았다면 공격 중에 규칙을 만들고 검증해야 한다. ALB 앞에 WAF를 미리 붙여 두고, 가능하면 CloudFront를 맨 앞에 두는 것이 장애를 겪기 전에 해 둘 일이다.

### 구독만 하고 보호 리소스를 등록하지 않은 경우

Advanced를 구독하면 콘솔에 "구독 중" 표시가 뜨고 월 $3,000이 청구되기 시작한다. 그런데 보호 리소스를 하나도 등록하지 않으면 보호되는 것은 Standard 범위뿐이다. `DDoSDetected` 메트릭이 비어 있고, DRT가 볼 리소스도 없고, 비용 보호도 신청 대상이 없다. 공격을 맞은 뒤 Support에 크레딧을 요청하려 했을 때 "해당 리소스는 보호 대상이 아니었다"는 답을 받는 것이 보통 이 시점이다.

구독 직후와 새 리소스를 만들 때마다 `aws shield list-protections`로 목록을 확인한다. 리소스를 자주 만들고 지우는 환경이라면 Firewall Manager의 Shield Advanced 정책으로 새 리소스를 자동 등록하게 하는 쪽이 사람 손을 덜 탄다.

### Elastic IP와 NLB를 같이 쓰는 경우

Shield Advanced의 보호는 등록한 ARN에만 적용된다. 인터넷에서 NLB로 들어오는 트래픽은 NLB의 ARN을 보호 대상으로 등록해야 보호받는다. 그 뒤의 EC2 인스턴스에도 Elastic IP가 붙어 있고 보안 그룹이 열려 있다면, 그 EIP로 직접 들어오는 트래픽은 NLB 보호와 무관하다. EIP를 등록했다고 NLB 쪽이 보호되는 것도 아니고, NLB를 등록했다고 인스턴스의 EIP가 보호되는 것도 아니다.

아래 도식에서 보호 대상으로 등록된 경로와 등록되지 않은 경로가 어디서 갈리는지 보면 된다.

```mermaid
flowchart LR
    NET["인터넷 트래픽"] --> NLB["NLB (보호 대상 등록)"]
    NET -. "EIP 직접 접근" .-> EIP["인스턴스 EIP (미등록)"]
    NLB --> EC2["EC2 인스턴스"]
    EIP --> EC2
    NLB -. "Shield Advanced 보호 적용" .-> OK["L3/L4 완화"]
    EIP -. "Standard 범위만 적용" .-> GAP["보호 공백"]
```

실제로 문제가 되는 모양은 이렇다. NLB를 보호 대상으로 등록했는데 인스턴스에 남아 있던 EIP가 공격자에게 알려지면, 공격은 NLB를 우회해서 EIP로 직접 들어온다. 인스턴스 보안 그룹이 NLB 대역만 허용하도록 좁혀져 있는지, 그리고 직접 노출되는 EIP가 있다면 별도로 `create-protection`을 했는지를 각각 확인해야 한다.

### 헬스 체크 주기와 임계값이 느슨한 경우

Health-based detection 효과는 연결한 헬스 체크의 민감도에 직접 묶인다. 헬스 체크를 만들 때 기본값 그대로 30초 간격에 임계값 3으로 두면, 앱이 느려지기 시작한 뒤 실패로 확정될 때까지 90초가 걸린다. 공격은 그 시간 동안 이미 서비스를 흔들고 있고, `DDoSDetected` 알람도 그만큼 늦게 울린다. 온콜이 알림을 받는 시점에 서비스는 이미 몇 분째 응답하지 않은 뒤다.

반대 방향의 문제도 있다. 간격을 너무 좁히고 임계값을 1로 두면 배포 중 롤링 재시작이나 일시적인 느려짐에도 공격 의심 상태로 들어가 불필요한 알람이 늘어난다. 서비스의 정상 응답 시간과 배포 패턴을 보고, fast 간격과 임계값 2 정도에서 시작해 알람 빈도를 보며 조정한다.

## 모니터링

### CloudWatch 메트릭

`AWS/DDoSProtection` 네임스페이스에서 쓰는 메트릭은 `DDoSDetected`(탐지 여부, 0 또는 1), `DDoSAttackBitsPerSecond`(공격 대역폭), `DDoSAttackPacketsPerSecond`(공격 패킷 수), `DDoSAttackRequestsPerSecond`(L7 공격 요청 수)다. 모두 `ResourceArn` dimension을 요구한다.

```bash
aws cloudwatch put-dashboard \
  --dashboard-name shield-monitoring \
  --dashboard-body file://dashboard.json
```

```json
{
  "widgets": [
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/DDoSProtection", "DDoSDetected", "ResourceArn", "arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/my-alb/1234567890abcdef"]
        ],
        "period": 60,
        "stat": "Maximum",
        "region": "ap-northeast-2",
        "title": "DDoS Detection Status"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/DDoSProtection", "DDoSAttackBitsPerSecond", "ResourceArn", "arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/my-alb/1234567890abcdef"]
        ],
        "period": 60,
        "stat": "Average",
        "region": "ap-northeast-2",
        "title": "Attack Bandwidth"
      }
    }
  ]
}
```

### DRT 지원 요청

공격이 진행 중이라면 AWS Support 콘솔에서 케이스를 만든다. Type은 Technical, Category는 DDoS Protection으로 두고 Severity는 Urgent로 올린다. 본문에 공격을 받는 리소스 ARN, 시작 시각, 지금 보이는 증상(5xx 비율, Unhealthy 타깃 수)을 적으면 DRT가 트래픽을 분석하고 공격 패턴을 파악해 WAF 규칙을 추가하는 순서로 움직인다. 케이스를 열기 전에 DRT 역할 연결이 끝나 있어야 규칙 추가까지 이어진다.

### 공격 보고서

공격이 끝나면 Shield 콘솔의 Events 메뉴에서 이벤트를 선택해 공격 시작과 종료 시각, 유형, 규모, 취해진 완화 조치, 영향받은 리소스를 볼 수 있다. 비용 보호 크레딧을 신청할 때 이 보고서가 공격이 실제로 있었다는 근거가 된다.

## 비용과 약정

### Standard

무료다. 계정을 만들면 자동으로 적용된다.

### Advanced

월 구독료는 $3,000이고 약정 기간은 1년이다. 총액으로 보면 구독하는 순간 최소 $36,000가 묶인다. 약정 기간 중 해지해도 남은 기간의 구독료는 청구되는 구조라서, 한 달만 써 보려고 구독하는 용도로는 쓰지 못한다. 자동 갱신이 켜져 있으면 갱신 전에 해지 의사를 처리하지 않는 한 다음 1년이 이어진다. 해지 조건은 구독 전에 요금 페이지와 약관에서 확인한다.

구독료 외에 Shield Advanced로 보호하는 리소스에서 나가는 데이터 전송량에 대한 사용료가 따로 붙는다. 리소스마다 월 고정 요금이 붙는 구조가 아니다. 보호 리소스를 늘려도 구독료는 그대로이고, 데이터 전송 사용량만 늘어난다. 정확한 구간별 단가는 [Shield 요금](https://aws.amazon.com/shield/pricing/)에서 확인한다.

WAF 요금은 Advanced와 별도로 청구된다. Shield Advanced 보호 리소스에서 DDoS 완화 목적으로 쓰는 WAF 요금은 면제되는 조건이 있는데, 어떤 규칙이 면제 대상인지는 요금 페이지의 조건을 읽어야 한다. 자체 규칙(Rate-based, 관리형 Rule Group)은 대상이 아닐 수 있다.

### 조직 단위 구독

여러 계정을 운영하는 조직에서는 AWS Organizations의 통합 결제(consolidated billing)를 쓰면 구독료를 계정마다 내는 것이 아니라 조직에서 한 번만 낸다. 계정 10개에서 각각 구독하면 월 $30,000이 되는 것이 아니라, 같은 조직 안에서는 $3,000을 한 번 내는 방식이다. 단, 이 합산은 보호 리소스를 가진 계정이 각각 구독돼 있어야 성립한다. 한 계정에서만 구독하고 다른 계정의 리소스까지 보호받는다고 생각하면 안 된다. 구독하지 않은 계정의 리소스는 Standard 보호만 받는다.

구독 계정이 많아지면 계정마다 `create-subscription`과 `create-protection`을 반복하는 일이 현실적이지 않다. Firewall Manager 정책으로 조직 전체에 Shield Advanced 보호를 일괄 적용하고, 새 계정이 생길 때 자동으로 편입되도록 구성한다.

### 월 비용 감각

| 구성 | 월 비용 구성 |
|---|---|
| CloudFront와 Route 53 보호 | Shield Advanced $3,000 + 보호 리소스 데이터 전송 사용료 + WAF 요금 |
| 위에 ALB 3개 추가 | 구독료 동일, 데이터 전송 사용료와 WAF 규칙 요금만 증가 |
| Elastic IP 20개 추가 | 구독료 동일, 리소스 수에 비례하는 고정 요금은 없음 |

DDoS로 입을 예상 손실이 연간 $36,000(월 $3,000 × 12개월)을 넘기는지가 구독 판단의 첫 번째 기준이 된다. 공격 한 번에 몇 시간 서비스가 멈췄을 때의 매출 손실이 이 금액보다 작다면 Standard에 CloudFront와 WAF를 조합하는 쪽이 비용 대비 낫다. 24시간 DRT 지원이나 비용 보호가 필요한 서비스라면 구독 대상이 된다.

## 운영하면서 지키는 것

### WAF를 같이 쓴다

Shield만으로는 L7 공격을 막지 못한다. Advanced를 구독해도 사정은 같다. 평소에 걸어 두는 WAF 규칙은 AWS 관리형 Core Rule Set, Rate-based 규칙, 필요한 경우 Geo 차단 정도다. 공격을 맞은 뒤에 규칙을 처음 만들면 정상 트래픽이 막히는 지 확인할 시간이 없다.

### CloudFront를 앞에 둔다

CloudFront를 맨 앞에 두면 공격 트래픽이 엣지 로케이션에서 끝나고 오리진까지 내려가지 않는다. 오리진 ALB는 CloudFront 관리형 접두사 목록(prefix list)이나 비밀 헤더로 CloudFront에서 온 요청만 받게 막아 둔다. ALB 주소가 어디선가 노출되면 공격자는 CloudFront를 우회해 ALB로 직접 보낸다.

```mermaid
flowchart LR
    Client["클라이언트"] --> CF["CloudFront (Shield + WAF)"]
    CF --> ALB["ALB (CloudFront 접두사 목록만 허용)"]
    ALB --> Backend["EC2 / ECS"]
    Attacker["공격자 (ALB 주소 직접 접근)"] -. "보안 그룹에서 차단" .-> ALB
```

### Auto Scaling과 비용

Auto Scaling이 공격 트래픽에 맞춰 인스턴스를 늘리면 서비스는 버티지만 비용이 같이 늘어난다. Advanced의 비용 보호는 보호 리소스의 DDoS 급증분을 크레딧으로 신청할 수 있게 해 줄 뿐, 자동으로 환불하지는 않는다. Auto Scaling 최대 용량에 상한을 두는 것이 비용 폭주를 막는 첫 번째 장치다.

### DDoS 시뮬레이션 테스트

직접 트래픽을 쏴서 DDoS를 테스트하면 안 된다. AWS는 DDoS 시뮬레이션 테스트 정책에 따라 승인된 파트너 도구를 통한 테스트만 허용한다. 정책을 어기면 자기 계정이 AWS 약관 위반으로 처리될 수 있다. 시뮬레이션에서 확인할 것은 Shield가 공격을 탐지하는지, WAF 규칙이 동작하는지, Auto Scaling이 상한 안에서 버티는지, 알람이 온콜에게 도달하는지다.

## 참고

- [AWS Shield 개발자 문서](https://docs.aws.amazon.com/shield/)
- [Shield 요금](https://aws.amazon.com/shield/pricing/)
- [AWS DDoS 복원력 백서](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/)
- [Shield Advanced 기능](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
