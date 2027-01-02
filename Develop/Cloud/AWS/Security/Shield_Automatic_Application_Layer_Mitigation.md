---
title: Shield Advanced L7 자동 완화
tags: [aws, security, network, cdn, load-balancer]
updated: 2027-01-02
---

# Shield Advanced L7 자동 완화

[Shield](Shield.md) 문서는 L7 자동 완화를 "WAF 규칙을 Shield가 알아서 만들어 준다" 정도로만 쓴다. 켜는 명령은 한 줄인데, 켠 뒤에 웹 ACL 안에서 무슨 일이 벌어지는지 모르고 운영하면 두 가지로 사고가 난다.

하나는 이벤트 트래픽이 공격으로 분류돼 정상 사용자가 403을 받는 경우고, 다른 하나는 공격이 왔는데 웹 ACL 용량이 모자라 규칙이 들어가지 못하는 경우다.

이 문서는 자동 완화가 규칙을 넣고 빼는 과정, 켜기 위한 조건, 오탐이 났을 때 대응, 검증 방법을 순서대로 정리한다.

DRT가 공격 중에 사람 손으로 WAF 규칙을 얹어 주는 것과 이 기능은 별개다. 자동 완화는 사람이 붙기 전에 시스템이 돌리는 부분이고, 켜 두면 DRT도 같은 웹 ACL을 보고 일한다.

## 자동 완화가 하는 일

### 베이스라인과 규칙 삽입

Shield Advanced는 보호 리소스로 들어오는 트래픽의 평소 모양을 베이스라인으로 학습한다. 초당 요청 수뿐 아니라 어떤 경로, 어떤 헤더 조합, 어떤 클라이언트 특징이 평소에 얼마나 섞여 들어오는지를 본다.

이 베이스라인에서 크게 벗어난 트래픽이 감지되면, 이상 트래픽에는 많고 평소 트래픽에는 드문 요청 특징을 골라 WAF 규칙으로 만든다.

규칙의 내용은 사용자가 정하지 못한다. 규칙 그룹 안에 무엇이 들어갔는지는 사후에 WAF 로그와 규칙별 메트릭으로 확인할 수 있을 뿐이다.

베이스라인이 쌓이는 데는 시간이 걸린다. 새로 만든 서비스를 구독 직후 켜면 평소 모양 자체가 없어서 감지 감도가 낮은 상태로 시작한다. 트래픽이 거의 없던 서비스가 갑자기 오픈하는 날에도 같은 이유로 판단이 흔들린다.

시퀀스는 평상시 학습부터 공격 종료 후 규칙 제거까지의 한 사이클이다. 규칙이 들어가는 시점과 빠지는 시점이 모두 Shield 쪽에서 일어난다는 점을 보면 된다.

```mermaid
sequenceDiagram
    participant C as 정상 클라이언트
    participant A as 공격 트래픽
    participant L as ALB 또는 CloudFront
    participant W as 웹 ACL
    participant S as Shield Advanced

    loop 평상시
        C->>L: 요청
        L->>W: 규칙 평가
        W-->>L: Allow
        L-->>S: 트래픽 통계 (베이스라인 학습)
    end

    A->>L: 요청 급증
    L-->>S: 트래픽 통계
    S->>S: 베이스라인과 비교해 이상 감지
    S->>W: ShieldMitigationRuleGroup에 규칙 추가

    alt Block 모드
        A->>W: 공격 요청
        W-->>A: 403 Block
        C->>W: 정상 요청
        W-->>C: Allow
    else Count 모드
        A->>W: 공격 요청
        W-->>L: 집계만 하고 통과
        Note over W,L: 규칙은 일치 횟수만 센다. 오리진은 공격을 그대로 받는다
    end

    A--xL: 공격 종료
    S->>S: 이상 해소 판단
    S->>W: 추가했던 규칙 제거
```

규칙이 빠질 때 규칙 그룹 자체가 웹 ACL에서 사라지는 것은 아니다. 규칙 그룹은 활성화한 뒤로 웹 ACL에 계속 붙어 있고, 공격 때 그 안에 규칙이 생겼다가 없어진다. 자동 완화를 끄면(`disable-application-layer-automatic-response`) 그룹도 같이 정리된다.

### 규칙 그룹과 WCU

Shield가 웹 ACL에 넣는 것은 개별 규칙이 아니라 `ShieldMitigationRuleGroup_<계정ID>_<웹ACL ID>_<UUID>` 형태 이름의 규칙 그룹이다. 사용자가 직접 만든 게 아니라서 콘솔 규칙 목록에 처음 보이면 누가 넣었는지 헷갈린다. 이름이 `ShieldMitigationRuleGroup`으로 시작하면 이 기능이 넣은 것이다.

이 그룹은 웹 ACL 용량(WCU)을 쓴다. AWS 문서는 그룹이 150 WCU를 차지한다고 설명한다. 웹 ACL 하나의 기본 상한이 5,000 WCU이므로 전체로 보면 작은 몫이지만, 관리형 규칙 그룹을 여러 개 얹은 웹 ACL은 이야기가 다르다. 관리형 규칙 그룹 하나가 수백 WCU를 쓰는 경우가 흔해서, 규칙을 계속 붙이다 보면 웹 ACL 용량이 한도 근처까지 차 있는 일이 생긴다.

### Count와 Block 중 고르는 기준

`--action`에 줄 수 있는 값은 둘이다.

| 모드 | 규칙이 일치하면 | 언제 쓰나 |
|---|---|---|
| Count | 일치 횟수만 세고 요청은 통과시킨다 | 처음 켤 때, 트래픽 패턴이 들쭉날쭉한 서비스 |
| Block | 요청을 차단한다 (기본 403) | 오리진이 공격 트래픽을 못 버티는 서비스, 관찰이 끝난 뒤 |

Count를 고를 때 놓치기 쉬운 점이 있다. Count 모드는 공격이 감지되지 않으면 아무 정보도 주지 않는다.

한 주 동안 Count로 돌렸는데 공격이 없었으면 그 한 주로는 오탐 여부를 전혀 알 수 없다.

반대로 Count 기간에 진짜 공격이 오면 규칙은 판정만 하고 오리진은 공격을 그대로 받는다. Count가 "안전한 선택"이 아니라 "방어를 잠시 끄고 관찰하는 선택"이라는 점을 알고 골라야 한다.

그래서 관찰 기간은 날짜가 아니라 이벤트를 기준으로 잡는 편이 낫다. 프로모션, 푸시 발송, 배포 직후 앱 업데이트 같이 트래픽이 실제로 튀는 일을 한 번 이상 지나야 오탐 후보가 Count 집계에 나타난다.

### 웹 ACL 용량이 가득 찬 경우

Shield가 규칙 그룹을 넣으려면 웹 ACL에 그만큼 빈 용량이 있어야 한다. 문제가 되는 시점은 두 군데다.

활성화 시점에 용량이 모자라면 `enable-application-layer-automatic-response` 호출이 에러를 낸다. 이쪽은 바로 보이니 오히려 낫다. 관리형 규칙 그룹을 정리하거나 웹 ACL 용량 상한을 올려 달라는 요청(Support)으로 해결한다.

더 위험한 쪽은 활성화한 뒤다. 켠 뒤에 팀원이 웹 ACL에 규칙을 추가해 용량을 한도까지 채우면, 다음 공격 때 Shield가 넣을 자리가 없을 수 있다. 활성화에 성공한 웹 ACL이라도 용량이 가득 차면 자동 완화가 조용히 실패하는 경우가 생기고, 이 사실은 공격이 올 때까지 아무도 모른다. 웹 ACL 용량은 아래처럼 직접 확인한다.

```bash
aws wafv2 get-web-acl \
  --name app-web-acl --scope REGIONAL --id <웹 ACL ID> \
  --region ap-northeast-2 \
  --query 'WebACL.Capacity'
```

웹 ACL을 Terraform으로 관리하는 경우 규칙 추가 PR에서 이 수치를 같이 보는 습관이 필요하다. 여유가 150 WCU 아래로 내려가는 변경은 머지 전에 걸러내는 편이 낫다.

## 켜기 전에 맞춰야 하는 조건

켜지는 대상은 정해져 있다. 조건이 하나라도 빠지면 활성화가 에러로 끝나거나, 켜진 것처럼 보이는데 규칙이 들어가지 못한다.

```mermaid
flowchart TB
    SUB["Shield Advanced 구독"] --> PROT["보호 리소스로 등록"]
    PROT --> TYPE{"리소스 종류"}
    TYPE -->|"CloudFront, ALB"| ACL{"웹 ACL 연결됨 (WAFv2)"}
    TYPE -->|"NLB, Elastic IP, Route 53 등"| NO["대상 아님. L7 자동 완화 불가"]
    ACL -->|"아니오"| ATTACH["웹 ACL 연결 먼저"]
    ATTACH --> CAP
    ACL -->|"예"| CAP{"웹 ACL에 150 WCU 이상 여유"}
    CAP -->|"아니오"| FREE["용량 확보"]
    FREE --> ENABLE
    CAP -->|"예"| ENABLE["enable-application-layer-automatic-response"]
```

구독, 보호 리소스 등록, 웹 ACL 연결, 용량 여유 네 가지다. 실수가 나는 자리는 대개 웹 ACL 쪽이다.

- WAF Classic이 아니라 WAFv2 웹 ACL이어야 한다.
- ALB는 REGIONAL 스코프 웹 ACL을 같은 리전에 만들어 연결한다. CloudFront는 CLOUDFRONT 스코프이고 us-east-1에서 만든다.
- 보호 리소스로 등록하지 않은 ALB에 웹 ACL만 붙여 놓고 활성화를 시도하는 경우가 있다. 구독이 있어도 ARN마다 `create-protection`이 따로 필요하다.

### CLI

ALB 기준 순서다. 보호 등록, 웹 ACL 연결, 자동 완화 활성화 순으로 한다.

```bash
ALB_ARN=arn:aws:elasticloadbalancing:ap-northeast-2:123456789012:loadbalancer/app/my-alb/1234567890abcdef
WEB_ACL_ARN=arn:aws:wafv2:ap-northeast-2:123456789012:regional/webacl/app-web-acl/aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

# 1. 보호 리소스 등록
aws shield create-protection --name app-alb --resource-arn "$ALB_ARN"

# 2. 웹 ACL 연결
aws wafv2 associate-web-acl \
  --web-acl-arn "$WEB_ACL_ARN" \
  --resource-arn "$ALB_ARN" \
  --region ap-northeast-2

# 3. 자동 완화 활성화. 처음에는 Count
aws shield enable-application-layer-automatic-response \
  --resource-arn "$ALB_ARN" \
  --action Count={}

# 4. 상태 확인
aws shield describe-protection \
  --resource-arn "$ALB_ARN" \
  --query 'Protection.ApplicationLayerAutomaticResponseConfiguration'
```

`describe-protection`은 `Status`가 `ENABLED`이고 `Action`에 `Count`나 `Block`이 찍혀 있어야 정상이다. 관찰이 끝나서 모드를 바꿀 때는 활성화를 다시 호출하지 않고 갱신 API를 쓴다.

```bash
aws shield update-application-layer-automatic-response \
  --resource-arn "$ALB_ARN" \
  --action Block={}
```

CloudFront 배포를 대상으로 할 때는 ARN이 `arn:aws:cloudfront::123456789012:distribution/E1ABCDEFGHIJKL` 형태이고, 웹 ACL 연결은 `associate-web-acl`이 아니라 배포 설정의 웹 ACL ID 항목으로 한다.

### Terraform

같은 구성을 Terraform으로 쓴 예다. 순서 의존성을 `depends_on`으로 명시하는 것이 핵심이다. 의존성을 안 걸면 `plan`은 통과하는데 `apply`에서 웹 ACL 연결보다 활성화가 먼저 실행돼 실패하는 경우가 있다.

```hcl
resource "aws_wafv2_web_acl" "app" {
  name  = "app-web-acl"
  scope = "REGIONAL"

  default_action {
    allow {}
  }

  rule {
    name     = "per-ip-rate"
    priority = 100

    action {
      block {}
    }

    statement {
      rate_based_statement {
        limit              = 2000
        aggregate_key_type = "IP"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "per-ip-rate"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "app-web-acl"
    sampled_requests_enabled   = true
  }
}

resource "aws_wafv2_web_acl_association" "alb" {
  resource_arn = aws_lb.app.arn
  web_acl_arn  = aws_wafv2_web_acl.app.arn
}

resource "aws_shield_protection" "alb" {
  name         = "app-alb"
  resource_arn = aws_lb.app.arn
}

resource "aws_shield_application_layer_automatic_response" "alb" {
  resource_arn = aws_lb.app.arn
  action       = "COUNT"

  depends_on = [
    aws_shield_protection.alb,
    aws_wafv2_web_acl_association.alb,
  ]
}
```

`action`에는 `COUNT` 또는 `BLOCK`을 쓴다. 이 리소스는 provider 버전이 낮으면 없다. `unknown resource type` 에러가 나면 provider를 올리기 전에 먼저 이 점을 의심한다.

Terraform으로 웹 ACL을 관리할 때 걸리는 문제가 하나 있다. WAF의 웹 ACL 갱신은 규칙 목록 전체를 덮어쓰는 방식이다.

Shield가 웹 ACL에 직접 넣은 규칙 그룹은 Terraform 코드에 없으므로, 이후 `plan`에서 이 그룹이 제거 대상으로 보일 수 있다.

웹 ACL을 건드리는 `apply`를 하기 전에는 `plan` 출력에 `ShieldMitigationRuleGroup`이 사라지는 diff가 있는지 먼저 보고, 적용 뒤에는 `get-web-acl`로 그룹이 남았는지 확인한다.

그룹이 빠졌을 때 Shield가 다음 감지 때 다시 넣는지는 직접 확인하지 못했다. 활성화를 다시 호출해야 할 수 있으니 빠진 걸 발견하면 `describe-protection` 상태부터 본다.

### 켠 뒤에 확인하는 것

활성화가 끝나면 웹 ACL 규칙 목록에 `ShieldMitigationRuleGroup`으로 시작하는 항목이 보여야 한다. 보이는 위치가 곧 평가 순서이니 이때 priority 값을 같이 적어 둔다. 오탐 대응에서 허용 규칙을 어디에 넣을지 정하는 기준이 이 값이다.

```bash
aws wafv2 get-web-acl \
  --name app-web-acl --scope REGIONAL --id <웹 ACL ID> \
  --region ap-northeast-2 \
  --query 'WebACL.Rules[].{Name:Name,Priority:Priority}'
```

## 정상 트래픽이 막힌 경우

자동 완화의 판정 기준은 "평소와 얼마나 다른가"이다. 공격인지 아닌지가 아니라 평소와 다른지를 본다. 그래서 사람이 의도한 급증도 같은 모양으로 걸린다.

### 프로모션 시작 시각

시작 시각이 정해진 프로모션에 푸시 알림을 한꺼번에 보내면, 알림을 받은 사용자가 같은 시각에 같은 경로(`/v1/event/entry` 같은)를 한꺼번에 두드린다. 평소에는 분당 수십 건이던 경로가 수만 건이 된다.

요청 모양도 거의 같다. 같은 앱 버전, 같은 헤더 조합, 같은 경로다.

베이스라인 입장에서는 "특정 경로로 특징이 같은 요청이 갑자기 몰렸다"라서 HTTP Flood와 구분되는 지점이 거의 없다.

Block 모드로 켜 둔 상태에서 이 일이 나면 증상은 이렇게 나타난다. 이벤트 시작 직후 오리진 쪽 에러율은 오히려 낮은데 앱에서는 이벤트 참여 실패가 올라온다.

오리진 로그에는 요청이 없는데 사용자는 실패라고 말한다. ALB 액세스 로그에서 찾으면 아무것도 없고, WAF 로그나 `BlockedRequests` 메트릭의 규칙 이름이 `ShieldMitigationRuleGroup`으로 시작하는 쪽에서 찾아야 나온다.

오리진이 건강하다는 점이 오히려 원인을 늦게 찾게 만든다.

### 모바일 앱의 일괄 폴링

앱이 켜지거나 포그라운드로 돌아올 때 설정을 가져오는 폴링이 있는 서비스에서 비슷한 일이 난다. 백그라운드 푸시로 앱이 일제히 깨어나거나, 점검 종료 후 앱 사용자가 한꺼번에 복귀하면 `/v1/config` 같은 경로로 요청이 쏠린다.

이 요청은 같은 User-Agent 형태, 같은 커스텀 헤더, 같은 본문 크기를 가진다. 사람이 쓰는 웹 트래픽보다 오히려 기계적으로 보여서 공격 시그니처와 더 닮았다.

폴링 쪽은 해법이 둘로 나뉜다. 앱에서 폴링 시각에 지터(랜덤 지연)를 넣어 요청을 퍼뜨리는 것이 근본 해결이고, 앱 배포가 필요하니 시간이 걸린다. 당장은 WAF 쪽에서 허용 규칙을 앞에 두는 방법을 쓴다.

### Count로 관찰하고 허용 규칙을 앞에 두기

오탐 대응은 두 단계다. 먼저 Count로 돌려서 어떤 요청이 걸리는지 모은다. 규칙 이름별 `CountedRequests`와 WAF 로그에서 경로, 헤더, 클라이언트 특징을 뽑아 정상 트래픽과 겹치는 부분을 찾는다. 그 다음 겹치는 부분에 한정한 허용 규칙을 자동 완화 그룹보다 먼저 평가되도록 둔다.

WAF는 priority 숫자가 작은 규칙부터 평가하고, Allow나 Block에 일치하면 평가를 끝낸다. 사용자 규칙이 Shield 그룹보다 앞 번호면 허용된 요청은 Shield 그룹까지 가지 않는다. 아래 흐름에서 요청이 어디서 걸러지는지 본다.

```mermaid
flowchart TB
    REQ["요청 도착"] --> R0{"priority 0\nIP 차단 목록"}
    R0 -->|"일치"| B0["Block"]
    R0 -->|"불일치"| R10{"priority 10\n/v1/config 상한 초과"}
    R10 -->|"초과"| B10["Block"]
    R10 -->|"이하"| R20{"priority 20\n앱 허용 규칙 일치"}
    R20 -->|"일치"| ALLOW["Allow\n평가 종료"]
    R20 -->|"불일치"| R100{"priority 100\nIP당 rate-based"}
    R100 -->|"초과"| B100["Block"]
    R100 -->|"이하"| SH{"ShieldMitigationRuleGroup\n번호가 가장 큰 쪽"}
    SH -->|"일치, Block 모드"| BS["Block"]
    SH -->|"일치, Count 모드 또는 불일치"| DEF["기본 동작 Allow"]
```

허용 규칙만 두면 문제가 하나 생긴다. 허용된 경로는 Shield도 rate-based도 못 본다.

공격자가 그 경로와 헤더를 베껴서 쏘면 그대로 오리진까지 들어간다.

그래서 허용 규칙 앞에 같은 경로의 상한(위 그림의 priority 10)을 따로 둔다. 정상 폴링이 낼 수 있는 최대치보다 넉넉하게 잡고, 그걸 넘는 IP만 막는다.

허용 규칙은 경로와 헤더를 AND로 묶어 범위를 좁힌다. 헤더 하나로만 허용하면 헤더를 복사한 공격이 전부 통과한다.

```hcl
rule {
  name     = "config-endpoint-ceiling"
  priority = 10

  action {
    block {}
  }

  statement {
    rate_based_statement {
      limit              = 20000
      aggregate_key_type = "IP"

      scope_down_statement {
        byte_match_statement {
          search_string         = "/v1/config"
          positional_constraint = "STARTS_WITH"

          field_to_match {
            uri_path {}
          }

          text_transformation {
            priority = 0
            type     = "NONE"
          }
        }
      }
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "config-endpoint-ceiling"
    sampled_requests_enabled   = true
  }
}

rule {
  name     = "allow-app-config"
  priority = 20

  action {
    allow {}
  }

  statement {
    and_statement {
      statement {
        byte_match_statement {
          search_string         = "/v1/config"
          positional_constraint = "STARTS_WITH"

          field_to_match {
            uri_path {}
          }

          text_transformation {
            priority = 0
            type     = "NONE"
          }
        }
      }

      statement {
        byte_match_statement {
          search_string         = "my-app-android"
          positional_constraint = "CONTAINS"

          field_to_match {
            single_header {
              name = "x-app-client"
            }
          }

          text_transformation {
            priority = 0
            type     = "LOWERCASE"
          }
        }
      }
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "allow-app-config"
    sampled_requests_enabled   = true
  }
}
```

이 방식이 먹히는 조건은 Shield 그룹의 priority가 허용 규칙보다 크다는 것이다. 앞 절에서 적어 둔 `get-web-acl` 출력으로 직접 비교한다. Shield 그룹은 Shield가 관리하는 항목이라 번호를 바꿀 수 없으니, 번호가 겹치면 바꿀 수 있는 쪽(내 규칙)을 앞으로 당긴다.

허용 규칙을 넣고 나서도 Count 모드에서 한 번은 같은 이벤트를 다시 지나 보는 편이 안전하다. 허용 규칙이 의도한 요청만 잡았는지는 규칙별 `AllowedRequests` 증가량과 이전 Count 집계의 감소량을 비교하면 확인된다.

## 수동 rate-based 규칙과의 관계

WAF의 rate-based 규칙(IP당 임계값)과 Shield 자동 완화는 같은 웹 ACL에서 같이 돈다. 둘 다 있으면 대부분의 공격은 rate-based가 먼저 막고, 그 규칙을 피해 가는 공격에 자동 완화가 반응한다. 어느 한쪽이 다른 쪽을 대체하지 않는다.

| 항목 | 수동 rate-based 규칙 | 자동 완화 |
|---|---|---|
| 규칙을 만드는 주체 | 사람이 사전에 작성 | Shield가 감지 후 생성 |
| 판단 기준 | 고정 임계값 (구간 안 요청 수) | 학습한 베이스라인과의 차이 |
| 집계 단위 | IP, 헤더·쿠키 등 사용자가 정한 키 | Shield가 정하며 사용자가 못 고른다 |
| 반응 시점 | 임계값을 넘는 즉시 (집계 지연은 수십 초 안팎) | 감지, 규칙 생성, 적용까지 분 단위로 걸리는 경우가 있다 |
| 규칙 수명 | 삭제하기 전까지 유지 | 공격이 끝나면 Shield가 제거 |
| 필요한 것 | WAF만 있으면 된다 | Shield Advanced 구독, 보호 등록, 150 WCU |
| 오탐 시 조정 | 한도 상향, 키 변경 | Count 전환, 앞 우선순위의 허용 규칙 |
| 잘 막는 것 | 단일 IP의 폭주 | 여러 IP에 분산된, 요청 모양이 공통인 공격 |

평소에 미치는 영향도 다르다. rate-based는 항상 켜져 있어 오탐이 나면 평소에도 사용자를 막는다. 자동 완화는 공격으로 판단되는 때만 규칙이 있으니 평소 영향은 없지만, 오탐이 나는 순간이 하필 트래픽이 가장 많은 시점인 이벤트 때라서 영향이 크다.

### NAT 뒤의 사용자가 한 IP로 보일 때

rate-based 규칙이 놓치는 대표적인 경우가 NAT다. 회사, 학교, 통신사 CGNAT 뒤의 다수 사용자는 외부에서 보면 IP 하나다.

```mermaid
flowchart LR
    U1["사용자 A"] --> NAT["회사 NAT\n공인 IP 하나"]
    U2["사용자 B"] --> NAT
    U3["사용자 C"] --> NAT
    NAT --> W["웹 ACL\nIP 단위로 집계"]
    ATT["공격자 한 명"] --> W
    W --> RES["IP 하나는 합산 요청 수로 평가\n정상 다수는 한 몫으로 묶인다"]
```

IP당 2,000건 한도를 걸면, 사무실 한 곳에서 이벤트에 동시에 접속한 정상 사용자들이 합산 때문에 한도를 넘어 같이 막힌다. 한도를 올리면 이번엔 IP 한 개로 쏘는 소규모 공격이 통과한다. IP를 키로 쓰는 한 둘을 동시에 만족시키는 값은 없다.

대응은 집계 키를 바꾸는 쪽이다. rate-based 규칙은 IP 외에 헤더, 쿠키, 쿼리 인자 같은 값을 집계 키로 쓰는 사용자 지정 키 방식을 지원한다.

로그인한 사용자 대상 API라면 세션 토큰이나 사용자 식별 헤더를 키로 삼으면 NAT 뒤 사용자가 서로 분리된다.

로그인 전 엔드포인트는 이 방법이 안 통한다. 공격자가 쿠키 값을 요청마다 바꾸면 키가 계속 새로 만들어져 한도에 도달하지 않는다.

비인증 구간은 IP 키 한도를 높게 두고, 나머지는 자동 완화와 앞의 허용 규칙으로 보완하는 식으로 역할을 나눈다.

자동 완화가 이 문제를 풀어 주는 것은 아니다. Shield는 요청 특징 조합까지 보기 때문에 IP 하나로 합쳐진 정상 트래픽을 IP 때문에 막지는 않는다. 다만 NAT 뒤에서 동시에 같은 행동을 하는 사용자들은 앞서 본 프로모션 사례처럼 요청 모양이 같아서 이상으로 분류될 수 있다. 문제의 원인이 IP 집계에서 요청 모양의 유사성으로 바뀔 뿐이다.

## 검증 방법

규칙이 실제로 들어가고 빠지는지 확인하려고 자기 서비스에 직접 부하를 거는 일은 하지 않는다. AWS DDoS 시뮬레이션 테스트 정책은 승인된 파트너 도구로 하는 테스트만 허용하고, 사전에 신청해서 일정을 확정해야 한다.

정책을 벗어난 트래픽은 AWS 입장에서 공격과 구분되지 않으며, 계정이 약관 위반으로 처리될 수 있다.

부하 테스트 도구(k6, JMeter, Locust)로 ALB 앞에 대량 요청을 쏘는 것도 같은 범주다. 같은 계정의 다른 서비스까지 영향을 받는다.

시뮬레이션 일정이 잡히기 전에 평소에 해 둘 수 있는 확인은 설정 상태를 보는 것이다.

- `describe-protection`으로 `Status`와 `Action`이 의도한 값인지 본다.
- `get-web-acl`로 규칙 그룹이 목록에 있는지, 용량 여유가 150 WCU 이상인지 본다.
- 허용 규칙이 Shield 그룹보다 앞 priority인지 비교한다.
- 웹 ACL 로깅이 켜져 있는지 본다. 켜 두지 않으면 Count 기간에 무엇이 걸렸는지 되짚을 방법이 없다.

파트너 시뮬레이션을 받을 때는 이 설정에서 아래를 관찰한다. 감지까지 걸린 시간, 규칙 그룹에 규칙이 생겼다가 사라지는 시점, 시뮬레이션 트래픽의 차단 비율, 같은 시간대 정상 트래픽(합성 모니터링 요청 등)이 막히지 않았는지다.

시뮬레이션이 끝났는데 규칙이 남아 있다면 공격 종료 판단이 늦은 것이니 그 지연 시간을 기록한다.

시뮬레이션은 Block 모드로 켜 둔 상태와 Count 모드 두 번을 따로 받아야 오탐 대응 절차까지 같이 시험된다. 한 번에 모두 얻으려 하면 둘 중 하나가 빠진다.

## 참고

- [Shield Advanced 자동 L7 DDoS 완화](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-automatic-app-layer-response.html)
- [AWS WAF rate-based 규칙](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)
- [AWS DDoS 시뮬레이션 테스트 정책](https://aws.amazon.com/security/ddos-simulation-testing/)
- [Shield Advanced 구독 이후 운영](Shield_Advanced_Operations.md)
