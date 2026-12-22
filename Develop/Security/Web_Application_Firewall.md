---
title: 웹 애플리케이션 방화벽 (WAF) 운영
tags: [security, backend, network]
updated: 2026-12-22
---

# 웹 애플리케이션 방화벽 (WAF) 운영

WAF는 HTTP 요청을 보고 SQL Injection, XSS, Path Traversal 같은 패턴을 차단하는 계층이다. 네트워크 방화벽이 IP·포트 단위로 막는다면 WAF는 요청 바디·헤더·쿼리스트링까지 들여다본다. L7에서 동작한다는 게 핵심이다.

실무에서 WAF를 처음 붙일 때 가장 많이 하는 착각이 "이거 켜면 보안 끝"이라는 생각이다. 그렇지 않다.

WAF는 정규식과 패턴 매칭으로 동작하기 때문에 우회가 가능하고, 정상 요청을 막는 false positive가 반드시 생긴다. WAF를 코드 레벨 입력 검증의 대체재로 보면 운영 중에 크게 데인다.

보완 계층으로 봐야 한다. 이 글은 그 관점에서 ModSecurity, AWS WAF, Cloudflare를 실제로 굴리면서 겪는 문제와 처리 방법을 정리한다.

## WAF가 막는 것과 못 막는 것

WAF는 요청 문자열에서 알려진 공격 패턴을 찾는다. `' OR 1=1--` 같은 SQL Injection 시그니처, `<script>` 같은 XSS 페이로드, `../../etc/passwd` 같은 경로 조작 문자열을 룰로 잡는다.

반대로 WAF가 못 잡는 영역이 분명하다. 비즈니스 로직 취약점은 패턴이 아니라 흐름의 문제라 WAF가 모른다.

예를 들어 사용자 A가 `/api/orders/123`을 조회할 때 그 주문이 A의 것인지 검증하는 건 애플리케이션 코드의 몫이다. WAF 입장에서는 그냥 정상적인 GET 요청이다.

IDOR(Insecure Direct Object Reference), 권한 상승, 결제 금액 조작 같은 건 WAF로 못 막는다.

그래서 WAF 도입을 검토할 때 기대치를 먼저 정해야 한다. WAF는 알려진 자동화 공격과 스캐너 트래픽을 걸러내는 1차 필터다. 패턴화되지 않는 로직 결함은 코드에서 막는 거고, WAF는 그 앞단에서 노이즈를 줄여주는 역할이다.

```mermaid
flowchart LR
    A[클라이언트] --> B[WAF<br/>패턴 차단]
    B --> C[애플리케이션<br/>입력 검증·인가]
    C --> D[DB]
    B -.차단.-> E[403 반환]
```

## 탐지 방식 비교

WAF가 "공격이다"라고 판단하는 근거는 세 갈래로 나뉜다. 룰 문자열을 맞춰보는 시그니처, 평소 트래픽에서 벗어난 정도를 보는 이상 탐지, 이미 공격 이력이 있는 출발지를 거르는 위협 인텔리전스다.

제품 하나가 세 가지를 다 하는 경우가 많아서 대시보드에서는 섞여 보이지만, 오탐이 나는 이유와 우회되는 방식이 전부 다르다. 로그에서 차단 사유를 읽을 때 어느 갈래에서 나온 판정인지 먼저 구분해야 튜닝 방향이 잡힌다.

| 구분 | 시그니처 | 이상 탐지 | 위협 인텔리전스 |
|---|---|---|---|
| 판단 근거 | 요청 문자열이 룰 패턴과 일치하는가 | 평소 요청 분포에서 벗어났는가 | 출발지 IP·ASN·지문이 블랙리스트에 있는가 |
| 대표 구현 | CRS, AWS 매니지드 룰 그룹 | CRS 점수 누적, ML 기반 모델 | IP Reputation 리스트, Bot Control |
| 강한 쪽 | 알려진 공격은 즉시, 이유가 명확하다 | 처음 보는 변형, 스캐너의 비정상 패턴 | 요청 내용을 안 봐도 걸러낸다, 비용이 싸다 |
| 약한 쪽 | 인코딩·파서 차이로 우회된다 | 학습 기간이 필요하고 배포 직후 오탐이 는다 | 클라우드 IP·프록시 뒤의 공격자는 못 거른다 |
| 오탐 양상 | 특정 파라미터가 특정 룰에 반복해서 걸린다 | 새 기능 배포 직후 정상 요청이 한꺼번에 걸린다 | NAT·회사 공용 IP의 정상 사용자가 막힌다 |
| 튜닝 방법 | 경로·파라미터 단위 예외 | 학습 윈도우 재설정, 임계값 조정 | 허용 목록, 룰을 Count로 전환 |

이상 탐지는 별도 문서로 다룬다. ML 모델을 붙여 오탐을 줄이는 구체적인 방법은 [ML_Based_WAF_Anomaly_Detection](ML_Based_WAF_Anomaly_Detection.md)에 있다.

여기서는 CRS의 anomaly scoring이 "점수 누적"일 뿐 학습형 이상 탐지와는 다르다는 점만 짚는다. 이름이 같아서 헷갈리지만 CRS 점수는 룰 매칭 결과를 더한 값이고, 평소 트래픽과 비교하는 과정은 없다.

```mermaid
flowchart TD
    A[요청 도착] --> B{위협 인텔<br/>IP 평판}
    B -->|블랙리스트| X[차단]
    B -->|통과| C{시그니처<br/>룰 매칭}
    C -->|critical 매칭| X
    C -->|매칭 없음·낮은 점수| D{이상 탐지<br/>점수}
    D -->|임계값 초과| X
    D -->|정상 범위| E[애플리케이션으로 전달]
```

위 흐름은 비용이 싼 판정을 앞에 두는 순서다. IP 평판은 요청 바디를 파싱하지 않아도 되고, 시그니처는 정규식 실행 비용이 들고, 이상 탐지는 요청 전체의 특징을 계산해야 한다. 제품마다 평가 순서는 다르지만 AWS WAF처럼 priority로 직접 정하는 경우에는 IP 평판 룰을 가장 낮은 숫자에 둔다.

## 배치 방식별 요청 경로

WAF가 어디에 놓이는지에 따라 막을 수 있는 시점과 놓치는 경로가 갈린다. 인라인은 요청이 WAF를 반드시 지나가고, Out-of-band는 복사본만 보고, CDN 엣지는 오리진 앞에서 먼저 걸러낸다.

```mermaid
flowchart LR
    subgraph INLINE[인라인 리버스 프록시]
        direction LR
        I1[클라이언트] --> I2[WAF]
        I2 -->|통과| I3[애플리케이션]
        I2 -.차단.-> I4[403]
    end
    subgraph OOB[Out-of-band 미러링]
        direction LR
        O1[클라이언트] --> O2[로드밸런서]
        O2 --> O3[애플리케이션]
        O2 -.트래픽 복사.-> O4[WAF 센서]
        O4 -.알림·사후 대응.-> O5[SIEM]
    end
    subgraph EDGE[CDN 엣지]
        direction LR
        E1[클라이언트] --> E2[엣지 WAF]
        E2 -->|통과| E3[오리진 LB]
        E3 --> E4[애플리케이션]
        E2 -.차단.-> E5[403]
        E6[공격자<br/>오리진 IP 직접 접근] -.우회.-> E3
    end
```

인라인은 ModSecurity를 Nginx에 붙이거나 ALB에 AWS WAF를 연결하는 형태다. 요청이 WAF를 거치지 않고는 애플리케이션에 닿을 수 없으니 차단이 확실하다. 대신 WAF가 죽거나 느려지면 서비스가 같이 영향을 받는다. `SecRequestBodyLimit` 근처의 큰 업로드가 지연되면 그 지연이 그대로 사용자 응답 시간에 얹힌다.

Out-of-band는 미러링된 복사본만 검사한다. 서비스 지연이 없고 WAF 장애가 서비스에 번지지 않지만, 차단이 아니라 탐지다.

공격 요청은 이미 애플리케이션에 도달했고, WAF 센서가 알림을 낸 뒤 사람이나 자동화가 별도 장비에서 IP를 막는다. SQL Injection이 한 번 성공하는 데는 요청 하나면 충분해서, 이 방식을 차단 용도로 기대하면 안 된다.

탐지 모드 운영 기간에 이 구조를 임시로 쓰는 팀이 있다.

CDN 엣지 WAF는 Cloudflare나 CloudFront에 붙은 AWS WAF가 해당된다. 공격 트래픽이 오리진 네트워크에 도달하기 전에 엣지에서 끊기므로 대역폭 부담도 줄어든다.

이 구조에서 가장 많이 나는 사고가 도면에 점선으로 그린 경로다. 오리진 IP를 알아낸 공격자가 CDN을 건너뛰고 오리진에 직접 요청하면 WAF를 한 번도 거치지 않는다.

인증서 투명성 로그, 과거 DNS 기록, 에러 페이지에 노출된 IP로 오리진 주소는 생각보다 쉽게 알려진다. 오리진 보안 그룹은 CDN 사업자의 IP 대역만 허용하고, 가능하면 CDN이 붙여주는 비밀 헤더나 mTLS(Authenticated Origin Pull)로 한 번 더 확인한다.

| 항목 | 인라인 | Out-of-band | CDN 엣지 |
|---|---|---|---|
| 차단 가능 여부 | 즉시 | 사후 대응만 | 즉시 |
| 서비스 지연 영향 | 있다 | 없다 | 엣지에서 흡수, 캐시 적중 시 줄어든다 |
| WAF 장애 시 | 서비스 영향 | 서비스 무관 | fail-open 여부를 제품 설정에서 확인 |
| 주요 사고 | 바디 크기 한도 초과, 지연 | 사후 대응이 늦음 | 오리진 직접 접근 |

## ModSecurity + OWASP CRS

자체 인프라에서 WAF를 운영한다면 ModSecurity가 사실상 표준이다. Apache 모듈로 시작했지만 지금은 Nginx, IIS에서도 동작하고, libmodsecurity(v3)부터는 엔진이 분리돼서 `ModSecurity-nginx` 커넥터로 붙인다.

ModSecurity 자체는 룰을 실행하는 엔진일 뿐 룰이 없으면 아무것도 안 막는다. 룰셋으로 OWASP Core Rule Set(CRS)을 쓴다. CRS는 SQLi, XSS, RCE, LFI 같은 공격 카테고리별 룰을 묶어둔 오픈소스 룰셋이다.

### 기본 구성

ModSecurity 설정에서 가장 먼저 정해야 하는 게 엔진 모드다.

```nginx
# /etc/nginx/modsec/modsecurity.conf

# On: 차단, DetectionOnly: 탐지만, Off: 비활성
SecRuleEngine DetectionOnly

# 요청 바디 검사 활성화
SecRequestBodyAccess On

# 바디 크기 제한 (이 이상은 검사 안 하거나 차단)
SecRequestBodyLimit 13107200
SecRequestBodyNoFilesLimit 131072

# 응답 바디 검사 (데이터 유출 탐지용, 성능 부담 큼)
SecResponseBodyAccess Off

# 감사 로그
SecAuditEngine RelevantOnly
SecAuditLogParts ABIJDEFHZ
SecAuditLog /var/log/modsec/audit.log
```

처음 붙일 때는 반드시 `SecRuleEngine DetectionOnly`로 시작한다. 바로 `On`으로 켜면 정상 트래픽이 무더기로 막히는 사고가 난다. 이 얘기는 뒤에서 다시 한다.

CRS는 보통 이렇게 포함한다.

```nginx
# CRS 설정 파일과 룰 로드
Include /etc/nginx/modsec/crs/crs-setup.conf
Include /etc/nginx/modsec/crs/rules/*.conf
```

### Paranoia Level과 Anomaly Scoring

CRS를 굴릴 때 알아야 하는 두 개념이 Paranoia Level(PL)과 anomaly scoring이다.

CRS는 룰 하나가 매칭됐다고 바로 차단하지 않는다. 각 룰이 점수를 더하고, 누적 점수가 임계값을 넘으면 차단한다. 이걸 anomaly scoring mode라고 한다. `crs-setup.conf`에서 임계값을 조정한다.

```nginx
# 인바운드 차단 임계값 (기본 5)
SecAction "id:900110, phase:1, pass, nolog, \
  setvar:tx.inbound_anomaly_score_threshold=5, \
  setvar:tx.outbound_anomaly_score_threshold=4"

# Paranoia Level (1~4, 높을수록 엄격하고 false positive 증가)
SecAction "id:900000, phase:1, pass, nolog, \
  setvar:tx.paranoia_level=1"
```

PL은 1부터 4까지 있다. PL1은 명백한 공격만 잡고 false positive가 적다. PL이 올라갈수록 의심스러운 패턴까지 잡지만 정상 요청도 같이 걸린다. 운영 시작은 PL1으로 하고, 트래픽 성격을 파악한 뒤에 특정 경로만 PL을 올리는 식으로 가는 게 안전하다. PL4를 전역으로 켜면 튜닝하다가 일주일이 간다.

임계값도 마찬가지다. 기본값 5는 룰 하나당 보통 5점(critical)을 더하므로 critical 룰 하나만 맞아도 차단된다는 뜻이다. 이걸 7이나 10으로 올리면 단일 룰 매칭은 통과시키고 여러 개가 겹칠 때만 막는다. 처음에는 임계값을 약간 높여서 false positive를 줄이고, 로그를 보며 조이는 방향이 현실적이다.

## False Positive 튜닝과 룰 예외 처리

WAF 운영의 90%는 false positive 튜닝이다. 룰을 켜는 건 한순간이고, 정상 트래픽이 막히는 걸 하나씩 풀어주는 게 본 업무다.

### 어떤 게 막혔는지부터 본다

감사 로그에서 차단된 요청과 매칭된 룰 ID를 확인한다. ModSecurity 감사 로그에는 어떤 룰(`id`)이 무슨 이유(`msg`)로 걸렸는지 다 남는다.

```
ModSecurity: Warning. Matched "Operator `Rx' with parameter ..."
[file "REQUEST-942-APPLICATION-ATTACK-SQLI.conf"] [id "942100"]
[msg "SQL Injection Attack Detected via libinjection"]
[data "Matched Data: ..."] [uri "/api/search"] ...
```

여기서 룰 ID(942100), 매칭된 데이터, URI를 보고 진짜 공격인지 정상 요청인지 판단한다. `/api/search`에 사용자가 `O'Brien` 같은 이름을 검색했는데 작은따옴표 때문에 SQLi 룰에 걸렸다면 전형적인 false positive다.

### 예외 처리 방법

예외를 거는 방법이 몇 가지 있다. 무작정 룰을 끄지 말고 범위를 좁혀서 푸는 게 원칙이다.

특정 경로에서 특정 룰만 끄기:

```nginx
# /api/search 경로에서 942100 룰만 제거
SecRule REQUEST_URI "@beginsWith /api/search" \
  "id:1001, phase:1, pass, nolog, \
   ctl:ruleRemoveById=942100"
```

특정 파라미터를 룰 검사에서 제외(가장 자주 쓰는 방식):

```nginx
# comment 파라미터는 942100 룰의 검사 대상에서 제외
SecRuleUpdateTargetById 942100 "!ARGS:comment"
```

CRS에는 이런 튜닝을 모아두는 곳이 정해져 있다. `crs-setup.conf` 로드 전에 `REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf`, 후에 `RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf`를 두고 여기에 예외를 모은다.

CRS를 업데이트해도 예외가 날아가지 않게 하려는 구조다. 룰 파일 본체를 직접 수정하면 업데이트할 때 충돌나고 변경 추적이 안 된다.

예외를 걸 때 주의할 점은 범위다. "이 룰이 자꾸 걸리니 전역에서 끈다"가 가장 위험하다. 942100을 전역으로 끄면 모든 경로에서 SQLi 탐지가 사라진다. 문제가 된 그 경로, 그 파라미터에서만 끄는 게 맞다. 예외 하나하나에 왜 풀었는지 주석을 남겨두면 나중에 본인이 본다.

## 차단 모드 vs 탐지 모드

WAF에는 두 가지 운영 모드가 있다. 요청을 막는 차단 모드(prevention/blocking)와, 막지 않고 로그만 남기는 탐지 모드(detection/audit-only)다.

ModSecurity에서는 `SecRuleEngine On`이 차단, `DetectionOnly`가 탐지다. AWS WAF는 룰 액션을 `Block`과 `Count`로 나누고, Cloudflare는 `Block`과 `Log`로 나눈다. 이름만 다르지 개념은 같다.

신규 도입이나 룰셋 대규모 변경 시에는 반드시 탐지 모드로 먼저 돌린다. 며칠에서 몇 주간 탐지 모드로 운영하면서 감사 로그를 본다. 어떤 정상 트래픽이 룰에 걸리는지 파악하고 예외를 다 걸어둔 다음에 차단 모드로 전환한다. 이 과정을 건너뛰고 처음부터 차단으로 켜면 배포 직후 정상 사용자가 403을 받는다.

```mermaid
flowchart TD
    A[WAF 신규 도입] --> B[탐지 모드<br/>로그만 수집]
    B --> C{false positive<br/>분석}
    C --> D[예외 룰 작성]
    D --> E{로그가<br/>깨끗한가}
    E -->|아니오| C
    E -->|예| F[차단 모드 전환]
    F --> G[지속 모니터링]
    G --> C
```

전환 후에도 모니터링은 끝나지 않는다. 새 기능을 배포하면 새로운 요청 패턴이 생기고, 그게 기존 룰에 걸릴 수 있다. 배포 후 한동안 차단 로그를 지켜보는 습관이 필요하다.

한 가지 현실적인 팁은 모드를 전역으로만 두지 말고 룰 단위로 섞는 거다. AWS WAF에서는 신뢰도 높은 룰만 `Block`으로 두고 새로 추가한 룰은 `Count`로 두면서 데이터를 모은다. 충분히 검증되면 `Block`으로 올린다. 이렇게 하면 전체를 탐지 모드로 되돌리지 않고도 개별 룰을 점진적으로 적용할 수 있다.

## AWS WAF 매니지드 룰

직접 ModSecurity를 운영하기 부담스러우면 클라우드 매니지드 WAF를 쓴다. AWS WAF는 CloudFront, ALB, API Gateway 앞에 붙는다.

AWS WAF는 Web ACL 안에 룰을 넣고, 룰은 매니지드 룰 그룹이나 직접 만든 룰로 구성한다. AWS가 제공하는 `AWSManagedRulesCommonRuleSet`, `AWSManagedRulesSQLiRuleSet`, `AWSManagedRulesKnownBadInputsRuleSet` 같은 그룹이 CRS와 비슷한 역할을 한다.

Terraform으로 구성하면 이런 모양이다.

```hcl
resource "aws_wafv2_web_acl" "main" {
  name  = "app-waf"
  scope = "REGIONAL"  # CloudFront면 CLOUDFRONT

  default_action {
    allow {}
  }

  rule {
    name     = "AWSManagedCommon"
    priority = 1

    override_action {
      none {}  # count {} 로 두면 그룹 전체를 Count 모드로
    }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesCommonRuleSet"
        vendor_name = "AWS"

        # 특정 룰만 Count로 빼서 false positive 회피
        rule_action_override {
          name = "SizeRestrictions_BODY"
          action_to_use {
            count {}
          }
        }
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "AWSManagedCommon"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "app-waf"
    sampled_requests_enabled   = true
  }
}
```

AWS WAF에서 false positive 튜닝은 `rule_action_override`로 한다. 매니지드 룰 그룹 전체를 끄지 않고 문제되는 개별 룰만 `count`로 빼는 방식이다. 위 예시의 `SizeRestrictions_BODY`는 바디 크기 제한 룰인데, 파일 업로드나 큰 JSON을 받는 API에서 자주 걸린다.

`sampled_requests_enabled`를 켜두면 콘솔에서 실제로 어떤 요청이 룰에 걸렸는지 샘플을 본다. 튜닝할 때 이게 없으면 깜깜이라 반드시 켠다.

AWS WAF의 제약도 알아야 한다. Web ACL 하나의 용량 단위(WCU)에 상한이 있어서 룰을 무한정 넣지 못한다. 기본 1500 WCU이고 매니지드 룰 그룹마다 WCU를 먹는다. 룰을 많이 붙이면 한도에 걸리니 정말 필요한 그룹만 넣는다.

## Cloudflare 매니지드 룰

Cloudflare는 DNS 프록시 앞단에서 WAF가 동작한다. Managed Ruleset(Cloudflare가 자체 관리하는 룰)과 OWASP Core Ruleset을 제공하고, 직접 만드는 Custom Rules를 추가할 수 있다.

Cloudflare WAF의 특징은 룰을 표현식으로 쓴다는 점이다. 특정 조건에 맞는 요청만 골라서 액션을 거는 게 직관적이다.

```
# 특정 경로 + 특정 국가 외 차단 (Custom Rule 표현식)
(http.request.uri.path contains "/admin" and ip.geoip.country ne "KR")
```

매니지드 룰의 false positive 처리는 두 가지로 한다. 하나는 특정 룰을 끄는 것(rule override), 다른 하나는 특정 요청을 룰 평가에서 제외하는 Exception(skip rule)이다. 관리자 IP나 내부 모니터링 봇이 룰에 걸리면 그 트래픽을 skip으로 빼는 식이다.

Cloudflare의 OWASP Core Ruleset도 ModSecurity의 CRS와 같은 anomaly scoring을 쓴다. Paranoia Level에 해당하는 민감도와 차단 임계값(score threshold)을 대시보드에서 조정한다. 개념이 ModSecurity CRS와 동일해서 한쪽을 이해하면 다른 쪽도 금방 적응한다.

## 정규식 룰의 한계와 우회

WAF의 근본 한계는 대부분의 룰이 정규식 기반이라는 점이다. 정규식은 "알려진 형태"만 잡는다. 공격자가 같은 의미를 다른 형태로 표현하면 룰을 빠져나간다. 이걸 WAF bypass라고 한다.

### 인코딩과 변형

가장 흔한 우회가 인코딩이다. `<script>`를 막는 룰이 있어도 다음은 다 같은 의미인데 형태가 다르다.

```
<script>           # 원본
%3Cscript%3E       # URL 인코딩
&#60;script&#62;    # HTML 엔티티
<ScRiPt>           # 대소문자 섞기
<scr<script>ipt>   # 부분 제거 우회
```

CRS는 이런 변형을 정규화(normalization)해서 잡으려고 transformation 함수(`t:urlDecode`, `t:lowercase`, `t:htmlEntityDecode` 등)를 룰에 건다. 하지만 정규화 순서나 다중 인코딩(이중 URL 인코딩 등)을 다 커버하지 못하는 경우가 있다.

SQLi 쪽은 libinjection이라는 별도 라이브러리로 토큰 단위 분석을 해서 단순 정규식보다 우회에 강하지만, 그래도 완벽하지 않다.

### 실제 우회 사례 유형

운영하면서 보는 우회는 대략 세 가지 패턴이다.

| 유형 | 수법 | WAF가 놓치는 이유 |
|---|---|---|
| SQL 주석·공백 변형 | `UNION SELECT` 대신 `UNION/**/SELECT`, `UNION%0aSELECT` | CRS가 많이 커버하지만 DB별 특수 문법까지는 못 따라가는 경우가 있다 |
| 청크 인코딩·콘텐츠 타입 조작 | `Content-Type`을 바꾸거나 바디를 청크로 쪼갠다 | WAF가 파싱한 결과와 애플리케이션이 파싱한 결과가 달라진다(parser differential) |
| 크기 제한 악용 | 페이로드 앞에 의미 없는 데이터를 채워 `SecRequestBodyLimit`을 넘긴다 | 한도를 넘는 바디는 검사를 못 하거나 통째로 통과해서 뒤에 붙은 공격 코드가 검사를 안 받는다 |

세 유형 모두 WAF만 믿으면 안 된다는 결론으로 간다. WAF를 뚫는 페이로드는 계속 나온다. 그래서 코드 레벨 방어가 본진이고 WAF는 외곽 방어선이다.

## WAF가 보지 못하는 영역

앞에서 비즈니스 로직 취약점을 짧게 언급했는데, LLM을 붙인 서비스가 늘면서 WAF가 구조적으로 못 보는 영역이 더 늘었다. 룰을 잘못 짜서 놓치는 게 아니다. 요청이 WAF를 지나가는 지점에 공격 신호가 아예 없거나, 있어도 읽을 수 없는 형태라서 못 본다.

```mermaid
flowchart TD
    A[WAF가 보는 것<br/>HTTP 요청의 평문 필드] --> B[URI·쿼리·헤더·바디]
    C[WAF가 못 보는 것] --> D[LLM 간접 프롬프트 인젝션<br/>페이로드가 요청 밖에서 들어옴]
    C --> E[비즈니스 로직 남용<br/>요청 하나하나는 정상]
    C --> F[암호화된 페이로드<br/>WAF가 복호화할 수 없음]
```

### LLM 간접 프롬프트 인젝션

사용자가 챗봇에 "이 URL 요약해줘"라고 보낸다. 이 HTTP 요청은 문자열 몇 개가 든 정상 POST다. 공격 문구는 요약 대상 웹 페이지의 숨겨진 텍스트, PDF 메타데이터, RAG가 가져오는 사내 문서 안에 들어 있고, 서버가 그 내용을 가져와 LLM 컨텍스트에 넣는 순간 작동한다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant W as WAF
    participant A as 애플리케이션
    participant R as 외부 페이지·RAG 문서
    participant L as LLM
    U->>W: POST /chat "이 URL 요약해줘"
    W->>A: 정상 요청으로 통과
    A->>R: 서버가 URL·문서를 직접 가져옴
    R-->>A: 본문에 숨겨진 지시문 포함
    A->>L: 사용자 질문 + 가져온 본문
    L-->>A: 숨겨진 지시를 따른 응답
```

도식에서 볼 것은 `R`에서 `A`로 들어오는 화살표다. 이 경로는 서버가 먼저 나가서 가져오는 아웃바운드 호출이라 WAF를 지나가지 않는다.

사용자 입력에 `ignore previous instructions` 같은 문구가 있는지 보는 룰은 직접 인젝션만 잡는다. 간접 인젝션은 가져온 콘텐츠를 LLM에 넣기 전에 애플리케이션이 검사하고, LLM이 호출할 수 있는 도구의 권한을 줄이는 쪽에서 막아야 한다.

입력과 출력을 LLM API 앞단에서 검사하는 구성은 [WAF_for_LLM_API](WAF_for_LLM_API.md)에 정리했다. 크롤러가 콘텐츠를 긁어가는 반대 방향의 문제는 [AI_Crawler_Control](AI_Crawler_Control.md)에서 다룬다.

### 비즈니스 로직 남용

쿠폰 코드를 하나씩 바꿔가며 대입하는 요청, 한정 수량 상품을 봇이 계정 수백 개로 장바구니에 넣는 요청, 환불 API를 정상 호출 순서 그대로 반복해서 금액을 빼내는 요청은 하나하나가 문법상 완벽하게 정상이다. 시그니처로 걸 문자열이 없고, 이상 탐지도 요청 모양이 평소와 같아서 점수가 오르지 않는다.

신호는 요청 안이 아니라 요청들의 관계에 있다. 같은 계정이 1분에 쿠폰 검증을 200번 호출했다거나, 결제 완료 전에 환불 API가 먼저 불렸다는 건 세션 상태와 주문 상태를 아는 쪽만 판단한다. WAF의 rate limit은 IP 단위라서 계정을 나눠 쓰는 분산 공격에 약하다. 계정·주문 단위 제한, 상태 전이 검증, 멱등 키는 애플리케이션 코드에 둬야 한다.

### 암호화된 페이로드

WAF는 TLS를 종료하는 지점에서 평문을 본다. CDN 엣지 WAF나 ALB에 인증서를 올린 구성은 이 조건을 만족한다. 못 보는 경우는 두 가지다.

하나는 TLS가 WAF 앞에서 끝나지 않는 구성이다. L4 로드밸런서가 TLS를 그대로 통과(passthrough)시키는 경우, WAF는 암호화된 바이트만 본다. mTLS 클라이언트 인증서를 애플리케이션이 직접 검증해야 해서 passthrough로 둔 서비스에서 흔하다.

다른 하나는 애플리케이션 레벨 암호화다. 모바일 앱이 바디를 AES로 암호화한 뒤 base64로 보내거나, JWE로 감싸 보내는 API가 있다.

WAF 입장에서는 `{"data":"gAAAAAB..."}` 한 줄이라 룰을 걸 수 없다. 복호화는 애플리케이션이 하므로 복호화 직후의 평문에 입력 검증을 건다.

WebSocket처럼 연결이 업그레이드된 뒤의 프레임 역시 핸드셰이크만 검사하는 제품이 많아서, 해당 제품의 문서에서 프레임 검사 여부를 확인해야 한다.

세 영역 모두 WAF를 끄라는 얘기가 아니다. WAF의 판단 근거가 되는 입력이 WAF에 도달하지 않거나 의미가 없는 지점이라서, 그 지점은 애플리케이션이 직접 책임진다.

## 코드 레벨 검증의 보완 계층으로서의 WAF

여기가 이 글의 핵심이다. WAF는 입력 검증을 대체하지 않는다.

SQL Injection을 예로 들면, 진짜 방어는 Prepared Statement(파라미터 바인딩)다. 쿼리 구조와 데이터를 분리하면 사용자 입력이 무슨 문자든 SQL 문법으로 해석되지 않는다. WAF가 `' OR 1=1`을 못 잡아도 Prepared Statement를 쓰면 공격이 성립하지 않는다.

```typescript
// WAF가 뚫려도 이건 안전하다 - 구조와 데이터 분리 (mysql2 예시)
import mysql from 'mysql2/promise';

const [rows] = await conn.execute(
  'SELECT * FROM users WHERE email = ?',
  [userEmail],  // userEmail이 무슨 값이든 데이터로만 취급
);
```

XSS도 마찬가지다. 출력 시 컨텍스트에 맞는 이스케이프(HTML, JS, URL)와 CSP(Content Security Policy)가 본진 방어다. WAF는 명백한 `<script>` 페이로드를 걸러주지만 그게 전부다.

그러면 WAF는 왜 두는가. 세 가지 이유가 있다.

첫째, 알려지지 않은 코드 취약점이 나왔을 때 시간을 번다. 라이브러리에 0-day가 터지면(Log4Shell 같은) 코드 패치를 배포하기 전에 WAF에 임시 룰을 넣어 막을 수 있다. 실제로 Log4Shell 때 많은 조직이 `${jndi:` 패턴을 WAF로 긴급 차단하고 그 사이에 패치를 했다. 이걸 가상 패치(virtual patching)라고 부른다.

둘째, 스캐너와 자동화 공격 노이즈 감소다. 인터넷에 서비스를 열면 끊임없이 자동 스캐너가 알려진 취약점을 찔러본다. WAF가 이 트래픽을 1차로 걷어내면 애플리케이션 로그와 모니터링이 깨끗해진다.

셋째, 심층 방어다. 코드에 실수로 검증이 빠진 엔드포인트가 생겨도 WAF가 한 겹 더 막아준다. 사람이 짜는 코드에는 빈틈이 생기기 마련이고 WAF는 그 빈틈을 일부 메운다.

정리하면 방어는 계층이다. WAF(외곽) → 입력 검증·인가(애플리케이션) → Prepared Statement·이스케이프(데이터 접근)로 겹친다. 어느 한 층도 단독으로 완전하지 않고, 그래서 겹쳐 쌓는다.

## WAF 로그 연동

WAF는 차단만 하고 끝나면 반쪽이다. 로그를 모아서 봐야 공격 추세도 보이고 false positive도 잡는다.

ModSecurity 감사 로그는 기본적으로 텍스트 포맷이지만 JSON으로 뽑을 수 있다(`SecAuditLogFormat JSON`). JSON으로 뽑아서 Fluent Bit이나 Filebeat로 수집하고 ELK나 OpenSearch로 보낸다. 룰 ID별 매칭 빈도, 차단된 URI 분포, 출발지 IP 분포를 대시보드로 만들면 운영이 편하다.

```
# ModSecurity JSON 로그 형태 (일부)
{
  "transaction": {
    "client_ip": "203.0.113.10",
    "request": { "uri": "/api/search", "method": "GET" },
    "messages": [
      {
        "message": "SQL Injection Attack Detected",
        "details": { "ruleId": "942100", "severity": "CRITICAL" }
      }
    ]
  }
}
```

AWS WAF는 로그를 Kinesis Data Firehose를 거쳐 S3나 CloudWatch Logs, OpenSearch로 보낸다. Cloudflare는 Logpush로 로그를 S3, GCS, 또는 SIEM으로 내보낸다. 어느 쪽이든 WAF 로그를 SIEM에 모으는 게 목표다.

로그를 SIEM에 연동하면 두 가지를 한다. 하나는 false positive 탐지다. 특정 룰 ID가 정상 사용자 IP에서 반복 매칭되면 false positive 의심 신호다. 다른 하나는 공격 탐지와 상관 분석이다. 한 IP가 여러 룰에 연속으로 걸리거나, 짧은 시간에 여러 종류의 페이로드를 시도하면 표적 공격일 가능성이 높다. 이런 패턴은 단일 로그가 아니라 모아서 봐야 보인다.

로그 자체의 보안과 보존은 [Security_Logging_and_Auditing](Security_Logging_and_Auditing.md)에서 다룬다. WAF 로그도 그 로깅 체계의 한 소스로 들어간다.

## 운영하면서 정리한 것들

WAF를 몇 번 붙여보고 남는 감각은 이렇다.

탐지 모드 없이 차단부터 켜면 사고난다. 신규 도입이든 룰셋 변경이든 탐지 모드로 데이터를 먼저 모은다.

예외는 좁게 건다. 룰을 전역으로 끄는 건 마지막 수단이다. 경로와 파라미터 단위로 푸는 게 기본이고, 왜 풀었는지 기록을 남긴다.

WAF는 코드 검증을 대체하지 않는다. Prepared Statement, 출력 이스케이프, 인가 로직이 본진이고 WAF는 보완이다. 이 순서를 뒤집으면 안 된다.

정규식 룰은 우회된다. 새 우회 기법은 계속 나온다는 걸 전제로 운영하고, 0-day 대응 같은 명확한 가치에 WAF를 활용한다.

로그를 안 보면 WAF가 아니라 그냥 가끔 사용자를 막는 장애물이다. SIEM 연동과 정기적인 룰 매칭 리뷰가 있어야 WAF가 제 역할을 한다.
