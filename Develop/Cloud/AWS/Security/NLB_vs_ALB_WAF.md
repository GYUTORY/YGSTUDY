---
title: NLB WAF와 ALB WAF의 차이
tags: [aws, security, load-balancer, network, cloud]
updated: 2026-12-09
---

# NLB WAF와 ALB WAF의 차이

NLB에는 WAFv2 Web ACL을 연결할 수 없다. "NLB WAF"라는 제품은 없고, NLB 앞이나 뒤에 WAF가 붙는 다른 리소스를 두는 방식으로 우회한다. ALB는 `associate-web-acl` 한 줄로 끝난다. 그래서 NLB로 서비스를 운영하다 보안 점검에서 "WAF 붙었나요"라는 질문을 받으면 구성을 바꿔야 하는 경우가 생긴다.

이 문서는 왜 안 되는지를 계층 구조로 설명하고, NLB를 유지하면서 웹 공격 방어를 확보하는 구성 네 가지와 각각의 함정을 정리한다. WAF 규칙 문법과 매니지드 룰 선택은 [WAF.md](./WAF.md), [WAF_Advanced_Rules.md](./WAF_Advanced_Rules.md)에 있다. 여기서는 규칙 내용보다 "어디에 붙고 무엇이 보이는가"를 다룬다.

## 검사 계층이 다르다

WAF가 하는 일은 HTTP 요청을 파싱해서 메서드, URI, 쿼리 문자열, 헤더, 바디를 규칙에 대조하는 것이다. SQL Injection 패턴을 찾으려면 쿼리 문자열이나 바디를 문자열로 읽어야 하고, Rate-based 규칙으로 로그인 경로만 세려면 URI를 알아야 한다. HTTP 메시지 경계를 이해하는 장치에서만 가능한 일이다.

ALB는 L7 장치다. 클라이언트와 TCP·TLS 연결을 맺고 HTTP 요청을 하나씩 읽어서 리스너 규칙으로 라우팅한다. 요청을 이미 파싱하고 있으니 파싱 결과를 WAF에 넘기는 지점이 자연스럽게 생긴다. NLB는 L4 장치다. 5-튜플로 플로우를 만들고 타겟을 골라 TCP 세그먼트나 UDP 데이터그램을 그대로 넘긴다. TLS 리스너로 종료해도 복호화한 바이트 스트림을 타겟에 넘길 뿐 그 안에서 `GET /login HTTP/1.1`을 찾지 않는다.

```mermaid
flowchart LR
    subgraph L7["ALB 구성"]
        direction LR
        C1["Client"] --> A1["ALB 리스너<br/>TLS 종료 + HTTP 파싱"]
        W1["WAF Web ACL<br/>REGIONAL"] -. "요청 평가" .-> A1
        A1 --> T1["Target"]
    end
    subgraph L4["NLB 구성"]
        direction LR
        C2["Client"] --> N1["NLB 리스너<br/>TCP/UDP/TLS, 플로우 해시"]
        W2["WAF Web ACL"] -. "연결 불가" .-> N1
        N1 --> T2["Target"]
    end
```

왼쪽 ALB 구성은 리스너가 HTTP를 파싱하는 지점에 WAF가 물린다. 오른쪽 NLB 구성에는 HTTP를 파싱하는 지점이 없어서 WAF가 물릴 자리가 없다. 이 차이는 설정으로 풀리는 문제가 아니라 장치가 하는 일의 차이다.

### TCP 패스스루에서는 보이는 것이 없다

TCP 리스너로 443을 받아 타겟의 443으로 넘기면 NLB는 TLS 핸드셰이크에도 끼지 않는다. 암호화된 바이트가 흘러갈 뿐이라 NLB가 볼 수 있는 정보는 소스·목적지 IP와 포트, 플로우의 시작과 끝 정도다. TLS 리스너로 NLB에서 종료하는 경우는 복호화가 일어나지만, 앞에서 말했듯 그 결과를 HTTP로 해석하는 단계가 없다.

## ALB에서 WAF가 붙는 방식

### 연결

Web ACL은 `REGIONAL` 스코프로 만들고 ALB와 같은 리전에 있어야 한다. 연결은 Web ACL ARN과 ALB ARN을 넘기면 된다.

```bash
aws wafv2 associate-web-acl \
  --web-acl-arn arn:aws:wafv2:ap-northeast-2:123456789012:regional/webacl/api-acl/a1b2c3d4-5678-90ab-cdef-111122223333 \
  --resource-arn arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/api-alb/50dc6c495c0c9188 \
  --region ap-northeast-2
```

성공하면 출력이 없다. 연결 상태는 반대 방향으로 조회한다.

```bash
aws wafv2 get-web-acl-for-resource \
  --resource-arn arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/api-alb/50dc6c495c0c9188 \
  --region ap-northeast-2 \
  --query 'WebACL.Name'
```

ALB 하나에 붙는 Web ACL은 하나다. 이미 다른 Web ACL이 붙은 ALB에 `associate-web-acl`을 다시 실행하면 교체된다. 한 Web ACL을 여러 ALB에 붙이는 것은 된다. Web ACL을 만든 직후에 바로 연결하면 전파가 안 끝나 "Web ACL을 아직 쓸 수 없다"는 취지의 예외가 나는 경우가 있다. CLI 도움말에도 생성·변경 후 전파에 수 초에서 수 분이 걸릴 수 있다고 적혀 있다.

### 요청 흐름과 차단 응답

WAF 평가는 ALB가 리스너 규칙으로 라우팅하기 전에 일어난다. 차단된 요청은 타겟에 도달하지 않는다.

```mermaid
sequenceDiagram
    participant Client
    participant ALB as ALB 리스너
    participant WAF as Web ACL
    participant Target
    Client->>ALB: HTTPS 요청 (TLS 종료)
    ALB->>WAF: 메서드, URI, 헤더, 바디 전달
    alt 규칙 결과 Block
        WAF-->>ALB: Block
        ALB-->>Client: 403 Forbidden
    else 규칙 결과 Allow 또는 Count
        WAF-->>ALB: Allow
        ALB->>Target: 리스너 규칙에 따라 전달
        Target-->>ALB: 응답
        ALB-->>Client: 응답
    end
```

Block 시 클라이언트가 받는 응답은 기본 403이다. 규칙 액션에 `CustomResponse`를 지정하면 상태 코드, 본문, 헤더를 바꿀 수 있다. 프런트엔드에서 403을 "권한 없음"으로 해석하는 앱이면 차단 응답에 구분용 헤더를 하나 넣어 두면 장애 분석할 때 편하다.

ALB 액세스 로그에서는 차단된 요청이 `elb_status_code` 403, `target_status_code` `-`로 남고 `actions_executed` 필드에 `waf`가 찍힌다. 타겟 앱 로그에는 아무것도 없다. "클라이언트는 403을 받았다는데 앱 로그에 요청이 없다"는 상황의 첫 번째 용의자가 WAF다.

### WAF 로그에 남는 것

로그 대상은 Firehose, S3, CloudWatch Logs 중에서 고른다. Firehose 스트림 이름은 `aws-waf-logs-`로 시작해야 한다. 로그 한 건에는 `action`, `terminatingRuleId`, `httpRequest` 아래의 `clientIp`, `uri`, `args`, `httpMethod`, `headers`(이름·값 배열)가 들어 있다. 로그 설정에서 `RedactedFields`로 `Authorization` 헤더나 쿠키를 가릴 수 있고, 안 가리면 토큰이 그대로 로그에 쌓인다. 로그 필터로 Block만 남기면 비용은 줄지만 Count 모드 검증 기록이 사라진다.

ALB 액세스 로그와 WAF 로그는 별개다. 액세스 로그는 "ALB가 처리한 요청 결과"이고 WAF 로그는 "어느 규칙이 왜 그렇게 판정했는가"다. 둘을 `httpRequest.requestId`와 액세스 로그의 `trace_id`(`X-Amzn-Trace-Id`)로 맞춰 볼 수 있다. WAF 로그의 `httpSourceName`이 `ALB`이고 `httpSourceId`가 로드밸런서 식별자라서 여러 ALB가 같은 Web ACL을 쓸 때 출처를 구분한다.

## NLB에 연결하려 하면

콘솔에서 Web ACL의 Associated AWS resources 화면을 열면 연결 가능한 리소스 유형 목록에 NLB가 없다. CLI로 NLB ARN을 넣으면 요청이 거절된다.

```bash
aws wafv2 associate-web-acl \
  --web-acl-arn arn:aws:wafv2:ap-northeast-2:123456789012:regional/webacl/api-acl/a1b2c3d4-5678-90ab-cdef-111122223333 \
  --resource-arn arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/net/tcp-nlb/6d0ecf831eec9f09 \
  --region ap-northeast-2
```

```text
An error occurred (WAFInvalidParameterException) when calling the AssociateWebACL operation: <사유 문구>
```

예외 이름과 사유 문구는 이 문서를 쓰는 환경에서 계정 없이 확인하지 못했다. 위는 파라미터 검증 오류 형태를 적은 것이고, 실제 문구는 호출해서 확인해야 한다. 확실한 것은 CLI 도움말이다. `--resource-arn`에 허용되는 형식으로 ALB(`loadbalancer/app/...`), API Gateway REST API, AppSync GraphQL API, Cognito 사용자 풀, App Runner 서비스, Verified Access 인스턴스, Amplify 앱이 나열돼 있고 `loadbalancer/net/...` 형식은 없다. ARN 가운데에 `/net/`이 들어 있으면 연결 대상이 아니다. CloudFront는 `associate-web-acl`을 쓰지 않고 `UpdateDistribution`에 Web ACL ARN을 넣는다.

증상은 두 가지로 온다. 하나는 위처럼 연결 시도가 거절되는 것이고, 다른 하나는 더 위험한 쪽이다. Terraform 등으로 ALB에는 Web ACL을 붙여 놓고 NLB 경로는 잊은 채 "서비스에 WAF 적용 완료"로 보고되는 경우다. 같은 서비스에 NLB 도메인과 ALB 도메인이 함께 열려 있으면 공격자는 WAF가 없는 쪽으로 들어온다.

## 대안 구성 네 가지

NLB에서 웹 공격 방어가 필요한 이유는 보통 셋 중 하나다. 비HTTP 트래픽이 섞여 있거나, 고정 IP가 필요하거나, PrivateLink로 서비스를 노출한다. 어느 이유인지에 따라 고르는 구성이 달라진다.

```mermaid
flowchart TD
    S["NLB 구간에 웹 공격 방어가 필요하다"] --> Q1{"트래픽이 HTTP(S)인가"}
    Q1 -- "아니오 (TCP/UDP)" --> R1["WAF 대상이 아니다<br/>SG, NACL, Shield, 필요하면 GWLB 검사"]
    Q1 -- "예" --> Q2{"NLB 고정 IP가 필요한가"}
    Q2 -- "예" --> Q3{"PrivateLink로 노출하는가"}
    Q3 -- "예" --> R2["NLB 뒤에 ALB 타입 타겟 그룹<br/>WAF는 ALB에 연결"]
    Q3 -- "아니오" --> R3["NLB 뒤에 ALB<br/>또는 Global Accelerator 앞에 ALB"]
    Q2 -- "아니오" --> Q4{"TLS를 인스턴스까지<br/>유지해야 하는가"}
    Q4 -- "예" --> R4["인스턴스·사이드카에 소프트웨어 WAF"]
    Q4 -- "아니오" --> R5["CloudFront + WAF를 앞에 둔다<br/>또는 NLB를 ALB로 교체"]
```

위 트리의 끝 노드가 아래 네 구성과 대응한다. 세 번째 질문(PrivateLink)에서 "예"일 때 ALB가 필요한 것은 엔드포인트 서비스의 프런트엔드로 NLB만 받을 수 있기 때문이다. [PrivateLink.md](../Network/PrivateLink.md)와 [NLB.md](../Load_Balancer/NLB.md)에 그 제약이 있다.

| 구성 | WAF 위치 | 장점 | 단점 |
|---|---|---|---|
| CloudFront + WAF → NLB | CloudFront | 엣지에서 차단, Rate-based를 뷰어 IP 기준으로 건다, 바디 검사 한계를 최대 64KB까지 올릴 수 있다 | HTTP(S)만 가능, 원본 직접 접근 차단을 따로 해야 한다, 고정 IP 요구와 충돌 |
| NLB → ALB 타입 타겟 + ALB WAF | ALB | NLB 고정 IP·PrivateLink를 그대로 쓰면서 WAF 확보 | LB 두 대 요금, 홉 하나 추가, 클라이언트 IP 보존 설정을 놓치면 규칙이 틀어짐 |
| 인스턴스·컨테이너에 ModSecurity/Nginx | 타겟 | 종단간 TLS 유지, NLB·TCP 패스스루 구조를 안 바꾼다 | 룰 업데이트·오탐 튜닝을 직접 한다, 서비스 CPU를 쓴다, 인스턴스마다 설정 일치 필요 |
| GWLB + Network Firewall/어플라이언스 | 검사 VPC | L3/L4, 도메인·SNI 필터링, 비HTTP 포함 | WAF가 아니다. HTTP 바디·SQLi 패턴 검사는 TLS 검사 설정과 어플라이언스 기능에 좌우됨 |

### CloudFront 앞단 + WAF

CloudFront는 HTTP(S) 프록시라서 오리진이 NLB여도 된다. 공개 NLB를 쓰거나, 프라이빗 서브넷의 NLB를 CloudFront VPC origin으로 연결한다([CDN.md](../Network/CDN.md)에 VPC origin 설명이 있다). 요청 흐름은 이렇다.

```mermaid
sequenceDiagram
    participant Client
    participant CF as CloudFront
    participant WAF as Web ACL (CLOUDFRONT 스코프)
    participant NLB
    participant Target
    Client->>CF: HTTPS 요청
    CF->>WAF: 요청 평가
    alt Block
        WAF-->>CF: Block
        CF-->>Client: 403
    else Allow
        WAF-->>CF: Allow
        CF->>NLB: 오리진 요청 (X-Forwarded-For에 뷰어 IP 추가)
        NLB->>Target: TCP 전달
        Target-->>Client: 응답 (NLB, CloudFront 경유)
    end
```

검사는 CloudFront에서 끝나고 NLB와 타겟은 이미 걸러진 요청만 받는다. Web ACL 스코프는 `CLOUDFRONT`이고 us-east-1 리전에서 만든다.

문제는 NLB를 직접 부르는 경로다. NLB DNS 이름이나 IP를 알아낸 공격자가 CloudFront를 건너뛰어 NLB로 오면 WAF가 무의미하다. 막는 방법은 두 가지다. 공개 NLB라면 NLB 보안 그룹의 인바운드를 CloudFront 관리형 프리픽스 리스트(`com.amazonaws.global.cloudfront.origin-facing`)로 좁힌다. 이 방식은 NLB에 보안 그룹이 있어야 하므로 2023년 8월 이후에 보안 그룹을 지정해서 만든 NLB에서만 쓸 수 있다. 기존 NLB는 재생성이 필요하다. 다른 방법은 VPC origin으로 NLB를 프라이빗에 두는 것이다.

ALB였다면 CloudFront가 붙이는 커스텀 헤더(시크릿 값)를 리스너 규칙에서 검증해 우회를 막을 수 있다. NLB는 헤더를 못 본다. 같은 검증을 하려면 타겟 앱이나 Nginx가 헤더를 확인해야 한다. 프리픽스 리스트는 CloudFront 전체 사용자가 공유하는 대역이라, 남의 배포판이 내 NLB를 오리진으로 지정해도 SG를 통과한다는 점도 알아 둔다. 이 경우 시크릿 헤더 검증이 보완책이다.

### NLB 뒤에 ALB를 두는 구성

NLB는 2021년부터 ALB를 타겟으로 받는다(`target_type = alb`). 클라이언트는 NLB의 고정 IP(EIP)나 PrivateLink 엔드포인트로 들어오고, 실제 L7 처리와 WAF는 ALB가 맡는다. 구성 비교는 [LB.md](../Load_Balancer/LB.md)에서도 짧게 다룬다.

```mermaid
sequenceDiagram
    participant Client
    participant NLB as NLB (TCP 443)
    participant ALB as ALB 리스너
    participant WAF as Web ACL (REGIONAL)
    participant Target
    Client->>NLB: TCP 연결 (고정 IP 또는 PrivateLink)
    NLB->>ALB: ALB 타입 타겟 그룹으로 전달 (TLS 그대로)
    ALB->>WAF: TLS 종료 후 HTTP 요청 평가
    alt Block
        WAF-->>ALB: Block
        ALB-->>Client: 403 (NLB가 그대로 중계)
    else Allow
        WAF-->>ALB: Allow
        ALB->>Target: 리스너 규칙에 따라 전달
        Target-->>Client: 응답 (ALB, NLB 경유)
    end
```

Terraform으로는 이렇다. ALB를 타겟으로 등록할 때 `target_id`에 ALB ARN을 넣고, ALB 리스너가 먼저 존재해야 하므로 `depends_on`을 건다.

```hcl
resource "aws_lb" "nlb" {
  name               = "edge-nlb"
  load_balancer_type = "network"
  internal           = false
  subnets            = var.public_subnet_ids
  security_groups    = [aws_security_group.nlb.id]
}

resource "aws_lb_target_group" "to_alb" {
  name        = "nlb-to-alb"
  target_type = "alb"
  protocol    = "TCP"
  port        = 443
  vpc_id      = var.vpc_id

  health_check {
    protocol = "HTTPS"
    path     = "/healthz"
    matcher  = "200"
  }
}

resource "aws_lb_target_group_attachment" "alb" {
  target_group_arn = aws_lb_target_group.to_alb.arn
  target_id        = aws_lb.alb.arn
  port             = 443

  depends_on = [aws_lb_listener.alb_https]
}

resource "aws_lb_listener" "nlb_443" {
  load_balancer_arn = aws_lb.nlb.arn
  port              = 443
  protocol          = "TCP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.to_alb.arn
  }
}

resource "aws_wafv2_web_acl_association" "alb" {
  resource_arn = aws_lb.alb.arn
  web_acl_arn  = aws_wafv2_web_acl.api.arn
}
```

ALB 쪽 보안 그룹은 NLB 보안 그룹에서 오는 443 인바운드를 열어야 한다. NLB에 보안 그룹이 없다면 NLB의 서브넷 대역을 열어야 한다.

이 구성에서 가장 흔하게 틀어지는 것이 클라이언트 IP다. ALB가 보는 소스 IP가 NLB 노드의 사설 IP라면 WAF의 IP 기반 규칙과 Rate-based 규칙이 전부 NLB IP 한두 개를 기준으로 동작한다. 동시 접속자 전체가 한 키로 집계돼서 Rate-based 규칙에 모든 사용자가 같이 걸리는 장애가 나온다. ALB 타입 타겟 그룹의 클라이언트 IP 보존 속성을 `aws elbv2 describe-target-group-attributes`로 확인하고, 켜져 있어 ALB가 실제 클라이언트 IP를 보는지 로그의 `httpRequest.clientIp`로 확인한다. 꺼져 있는데 클라이언트 IP가 필요하다면 이 구성은 맞지 않는다. ALB는 Proxy Protocol v2를 읽지 않기 때문이다.

아래 도식은 클라이언트 IP 보존 속성에 따라 ALB와 WAF가 보는 소스 IP가 어떻게 갈리는지 보여준다.

```mermaid
flowchart LR
    C["Client"] --> N["NLB"]
    N --> Q{"ALB 타입 타겟 그룹의<br/>클라이언트 IP 보존"}
    Q -- "켜짐" --> A1["ALB 소스 IP = 클라이언트 IP<br/>IP 기반·Rate-based 규칙이 사용자별로 동작"]
    Q -- "꺼짐" --> A2["ALB 소스 IP = NLB 노드 사설 IP<br/>Rate-based 규칙이 한 키로 집계"]
```

NLB가 TLS 리스너로 종료하고 ALB의 80으로 넘기는 변형도 가능하다. 이때 WAF는 정상 동작한다. 복호화 위치가 NLB든 ALB든 HTTP를 파싱하는 곳은 ALB이기 때문이다. 단 ALB가 HTTP로 요청을 받으므로 `X-Forwarded-Proto`가 `http`가 되고, ALB 리스너 80에 HTTPS 리다이렉트 규칙이 있으면 무한 리다이렉트가 생긴다. 이 변형을 쓰려면 리스너 80은 리다이렉트 없이 바로 전달하도록 둔다.

비용은 NLB 시간·LCU와 ALB 시간·LCU가 따로 붙는다. 지연은 홉 하나만큼 늘고, 장애 지점도 하나 늘어난다. NLB 헬스체크는 ALB 자체가 응답하는지를 보고 ALB 뒤 타겟의 건강은 ALB의 헬스체크가 본다. 타겟이 전부 죽어도 NLB 입장에서는 ALB가 살아 있으니 NLB 헬스는 정상으로 나온다.

### 인스턴스·컨테이너의 소프트웨어 WAF

TCP 패스스루로 TLS를 인스턴스까지 유지해야 하는 요구(규제, mTLS 등)가 있으면 앞단에서 복호화하는 WAF를 못 쓴다. 이 경우 Nginx에 ModSecurity와 OWASP CRS를 올리거나, 쿠버네티스라면 사이드카·인그레스 컨트롤러에 넣는다. NLB는 그대로 두고 인스턴스에서 복호화한 뒤 규칙을 돌린다.

처음에는 `SecRuleEngine DetectionOnly`로 두고 감사 로그에서 오탐을 본다. AWS WAF의 Count 모드와 같은 역할이다. CRS의 편집증 수준(paranoia level)을 올릴수록 오탐이 급격히 늘어서, 1에서 시작해 서비스별 예외 규칙을 쌓는 식으로 간다. 인스턴스가 여러 대면 설정이 어긋나기 쉬우므로 룰 세트를 이미지나 컨피그맵으로 배포한다. WAF가 서비스와 CPU를 나눠 쓰므로 부하 시험은 WAF를 켠 상태로 해야 한다. 바디가 큰 업로드는 검사 한도를 정하지 않으면 메모리를 먹는다.

### GWLB와 Network Firewall

GWLB 엔드포인트를 NLB 앞 경로에 끼워 넣으면 모든 트래픽이 검사 VPC의 어플라이언스를 지난다. 라우트 테이블로 인터넷 게이트웨이에서 들어오는 트래픽을 GWLB 엔드포인트로 돌리는 구조다([GWLB.md](../Load_Balancer/GWLB.md), [Network_Firewall_Architecture.md](../../../Network/Security/Network_Firewall_Architecture.md)). 이 방식은 IP·포트·프로토콜 필터, 도메인 허용 목록, TLS SNI 기반 차단처럼 L3/L4에 가까운 검사가 중심이다. HTTP 바디의 SQL Injection 패턴을 찾으려면 TLS 검사를 켜 복호화해야 하고 그 설정과 어플라이언스 기능에 따라 가능 범위가 갈린다. AWS WAF의 매니지드 룰을 대체하는 구성이 아니다. 비HTTP 프로토콜이 섞인 NLB에서 L4 검사가 필요할 때 쓴다.

## NLB에서 쓸 수 있는 방어 수단

WAF 대신 NLB 구간에 걸 수 있는 것은 L3/L4 단위의 제어다. 아래 도식은 요청 경로에서 각 수단이 걸리는 지점이다.

```mermaid
flowchart LR
    I["Internet"] --> SH["Shield<br/>L3/L4 DDoS 완화"]
    SH --> NA["NACL<br/>서브넷 단위"]
    NA --> NS["NLB 보안 그룹"]
    NS --> NLB["NLB"]
    NLB --> TS["타겟 SG"]
    TS --> T["Target"]
    W["ALB WAF"] -. "NLB에는 연결 불가" .-> NLB
```

| 수단 | 할 수 있는 것 | 못 하는 것 |
|---|---|---|
| NLB 보안 그룹 (2023-08 이후 생성분) | 소스 IP·포트 허용 목록, 백엔드 SG를 NLB SG로 체이닝 | 기존 NLB 소급 적용, 요청 내용 검사 |
| NACL | 서브넷 단위 IP 차단·허용(상태 비저장) | 규칙 수 제한, 요청 내용 검사 |
| 타겟 SG를 NLB 대역·NLB SG로 제한 | NLB를 우회한 직접 접근 차단 | 클라이언트 IP 보존 시 소스가 클라이언트 IP로 보여 대역 제한이 안 먹음 |
| Shield Standard | SYN/UDP Flood 등 흔한 L3/L4 공격 자동 완화 | 앱 계층 공격, 가시성 |
| Shield Advanced | NLB ARN을 등록한 경우 L3/L4 보호, 공격 가시성, DRT 지원 | ARN에 등록하지 않은 EIP로 직접 오는 트래픽 |
| ALB WAF | URI·헤더·바디·Rate-based·Managed Rule·Bot Control | NLB에는 연결 불가 |

타겟 인스턴스 SG를 좁히는 방법은 NLB에 보안 그룹이 있느냐에 달렸다. NLB에 SG가 있으면 백엔드 SG의 인바운드 소스로 NLB의 SG를 지정한다. NLB에 SG가 없고 인스턴스 타입 타겟에서 클라이언트 IP 보존이 켜져 있으면 인스턴스는 클라이언트의 원본 IP를 본다. 이 경우 백엔드 SG는 서비스 포트를 0.0.0.0/0으로 열어야 해서 인스턴스가 사실상 직접 노출된다. NLB 보안 그룹 도입 이전부터 있던 문제이고, 상세는 [NLB.md](../Load_Balancer/NLB.md)에 있다. NLB 보안 그룹을 설정할 때는 PrivateLink 트래픽에 인바운드 규칙을 적용할지 정하는 속성이 있으니, 잠그기 전에 헬스체크와 PrivateLink 소비자 경로를 같이 확인한다.

Shield Advanced는 구독만으로 보호되지 않고 보호 대상 리소스를 등록해야 한다. NLB를 등록해도 인스턴스에 붙은 EIP로 들어오는 트래픽은 별개다. 이 우회 문제는 [Shield.md](./Shield.md)의 "Elastic IP와 NLB를 같이 쓰는 경우"에 있다. Shield Advanced의 애플리케이션 계층 자동 완화는 CloudFront와 ALB에 적용되는 기능이라 NLB에서는 쓸 수 없다. 자세한 조건은 [Shield_Automatic_Application_Layer_Mitigation.md](./Shield_Automatic_Application_Layer_Mitigation.md)를 본다.

## ALB WAF와 NLB 구성 비교

| 항목 | ALB + WAF | NLB |
|---|---|---|
| 검사 계층 | L7 (HTTP/HTTPS) | L4 (TCP, UDP, TLS) |
| WAFv2 연결 | `associate-web-acl`, REGIONAL 스코프 | 불가. CloudFront·ALB 등 다른 리소스에 붙인다 |
| 규칙 종류 | URI, 쿼리, 헤더, 바디, Rate-based, Managed Rule, Bot Control | 해당 없음. SG·NACL·Shield 수준 |
| 클라이언트 IP 확인 | 소스 IP 또는 `X-Forwarded-For` | 소스 IP 보존(타입별 기본값 다름) 또는 Proxy Protocol v2 |
| Rate-based 집계 키 | IP, `X-Forwarded-For` 등 전달 IP, 커스텀 키(헤더·쿠키·URI 등) | 해당 없음 |
| 차단 응답 | ALB가 403(또는 커스텀 응답) 반환 | 해당 없음. SG에서 막히면 타임아웃 |
| 비용 | Web ACL 월정액 + 규칙당 월정액 + 요청 100만 건당, ALB 요금과 별도 | NLB 요금만. SG·NACL은 무료 |
| 로깅 | Firehose, S3, CloudWatch Logs | VPC Flow Logs, NLB 액세스 로그(TLS 리스너만) |

WAF 비용은 공개 가격표 기준으로 Web ACL 하나당 월 $5, 규칙당 월 $1, 요청 100만 건당 $0.60 수준이다(미국 리전 기준, 변동 가능). 매니지드 룰 그룹과 Bot Control은 별도 요금이 붙는다. 요금은 가격 페이지에서 확인하고, 예산 산정은 요청량 로그를 한 달 모은 뒤 한다.

클라이언트 IP 처리 방식이 다르다는 점은 구성을 결정할 때 자주 놓친다. ALB는 항상 소스 IP를 NLB나 CloudFront 같은 직전 홉으로 보고 원본은 헤더로만 알려 준다. NLB는 타겟 타입과 설정에 따라 원본 IP를 그대로 보존하거나 Proxy Protocol v2 헤더에 실어 보낸다. 두 방식은 섞이지 않는다. NLB 뒤에 ALB가 오면 ALB는 Proxy Protocol v2를 읽지 못하므로 IP 보존 방식으로만 가야 한다.

## 실무에서 겪는 문제

### CloudFront를 거친 ALB WAF의 IP 기준 오류

CloudFront → ALB 구성에서 ALB에 WAF를 붙이면 ALB가 보는 소스 IP는 CloudFront 엣지 IP다. IP 기준 Rate-based 규칙은 엣지 IP별로 센다. 같은 사용자가 요청마다 다른 엣지를 타면 한도 근처에 못 가고, 반대로 한 엣지를 쓰는 많은 사용자가 한 키로 뭉쳐 한도를 넘는다. 그래서 `X-Forwarded-For`를 집계 키로 쓰게 되는데 여기서 두 번 틀린다. 아래 도식에서 헤더에 값이 쌓이는 순서를 보면 맨 앞 값이 왜 믿을 수 없는지 드러난다.

```mermaid
flowchart LR
    C["Client<br/>X-Forwarded-For: 위조값"] --> CF["CloudFront<br/>뒤에 뷰어 IP 추가"]
    CF --> ALB["ALB<br/>뒤에 CloudFront 엣지 IP 추가"]
    ALB --> H["최종 헤더<br/>위조값, 뷰어 IP, 엣지 IP"]
```

`X-Forwarded-For`는 `클라이언트가 보낸 값..., CloudFront가 본 뷰어 IP, ALB가 본 CloudFront 엣지 IP` 순으로 쌓인다. 맨 앞 값은 클라이언트가 원하는 대로 위조할 수 있다. IP Set 매치 규칙은 `ForwardedIPConfig`의 `Position`(`FIRST`, `LAST`, `ANY`)으로 위치를 고를 수 있지만, Rate-based 규칙의 `ForwardedIPConfig`는 헤더 이름과 `FallbackBehavior`만 받는다. 문서 기준으로 헤더의 첫 번째 IP를 쓰는 것으로 설명돼 있으므로, 위조한 `X-Forwarded-For` 값을 매 요청 바꿔 보내면 한도를 피한다. 로그의 `httpRequest.clientIp`와 `headers`를 Count 규칙으로 먼저 확인해 어떤 값이 키가 되는지 본다.

이 구성에서는 Rate-based 규칙을 CloudFront 쪽 Web ACL에 두고, ALB WAF는 Managed Rule 위주로 쓰는 편이 안전하다. CloudFront의 WAF는 뷰어 IP를 직접 본다.

### 바디 검사 크기

WAF가 검사하는 바디 크기는 리소스마다 다르다. ALB는 8KB 고정이고, CloudFront는 기본 16KB에서 설정으로 32·48·64KB까지 올릴 수 있다. 한도를 넘는 부분은 검사되지 않는다. 규칙의 `OversizeHandling`은 `CONTINUE`(보이는 부분만 검사), `MATCH`(초과를 매치로 간주), `NO_MATCH`(매치 아님) 중에서 고른다. 공격 페이로드를 8KB 뒤에 숨기는 우회가 실제 쓰이기 때문에 `CONTINUE`만으로는 부족하다. 정상 요청이 한도를 넘지 않는 엔드포인트라면 `MATCH`로 막고, 큰 업로드가 있는 경로는 WAF 검사에서 제외하고 앱 계층에서 검증한다. ALB 앞에서 8KB 제약을 풀 수 없으므로 바디 검사가 중요하면 CloudFront 쪽으로 옮기는 것도 이유가 된다.

### Count 모드로 먼저

Count로 시작해 Block으로 넘어가기까지의 절차는 아래와 같다.

```mermaid
flowchart LR
    A["로깅 설정 완료"] --> B["규칙을 Count로 배포"]
    B --> C["terminatingRuleId,<br/>nonTerminatingMatchingRules 확인"]
    C --> D{"오탐이 있는가"}
    D -- "예" --> E["예외 규칙·조건 조정"]
    E --> B
    D -- "아니오" --> F["Block으로 전환"]
```

새 Web ACL이나 매니지드 룰 그룹은 규칙 액션을 Count로 두고 며칠 돌린다. 그 다음에 `terminatingRuleId`와 `nonTerminatingMatchingRules`로 오탐을 본다. 매니지드 룰 그룹은 규칙 그룹 단위의 Override to Count로 한 번에 Count로 돌릴 수 있다. 바로 Block으로 켜서 API 파트너사의 정상 요청이 막히고 나서야 로그를 뒤지는 일이 잦다. Count도 로그에는 남으므로 로깅 대상 설정을 먼저 끝내야 한다.

### 연결 해제와 규칙 변경의 반영 지연

`disassociate-web-acl`로 연결을 풀거나 규칙을 바꾼 직후에는 일부 노드에서 이전 규칙이 남아 있을 수 있다. CLI 도움말에도 변경이 모든 영역에 전파되는 데 수 초에서 수 분이 걸린다고 적혀 있다. 장애 중에 규칙을 지웠는데 막힘이 풀리지 않는다고 규칙을 연달아 고치면 상태 파악이 더 어려워진다. 변경 후 몇 분을 두고, 로그의 `terminatingRuleId`가 바뀌는지로 반영을 판단한다.

### 같은 서비스에 NLB와 ALB 도메인이 같이 열려 있는 경우

NLB와 ALB가 DNS로 모두 노출돼 있으면 WAF는 ALB 경로에만 적용된다. 이관 중인 서비스에서 구 NLB 엔드포인트를 안 닫아서 WAF를 우회당하는 일이 있다. 구 경로의 보안 그룹과 DNS 레코드를 정리하고, 인터넷에서 접근 가능한 로드밸런서 목록을 `aws elbv2 describe-load-balancers`로 주기적으로 대조한다.
