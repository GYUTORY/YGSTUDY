---
title: AWS WAF 고급 규칙 운영 (CAPTCHA·라벨 체이닝·JSON 검사·Firewall Manager)
tags: [aws, security, cloud, api, llm]
updated: 2026-12-09
---

# AWS WAF 고급 규칙 운영

기본 Web ACL, SQLi/XSS, IP 차단은 [WAF.md](WAF.md)에, Bot Control 룰 그룹과 봇 방어 흐름은 [WAF_Bot_Control.md](WAF_Bot_Control.md)에 정리돼 있다. 이 문서는 그 두 문서를 운영하다 부딪히는 다음 단계 주제만 모았다. CAPTCHA/Challenge의 토큰 도메인과 면제 시간, 내 규칙이 라벨을 달고 뒤 규칙이 받는 체이닝, JSON 본문 검사와 본문 크기 한계, ATP 로그인 페이로드 매핑, Firewall Manager 다계정 배포, 오탐 추적과 로그 수집 구성, LLM API 앞에 두는 규칙을 다룬다.

## CAPTCHA와 Challenge — 토큰 도메인과 면제 시간

CAPTCHA와 Challenge의 동작 차이는 Bot Control 문서에 있다. 사람이 퍼즐을 푸는 게 CAPTCHA, 브라우저가 백그라운드에서 JS 연산을 푸는 게 Challenge다. 둘 다 토큰을 발급하기 때문에 운영에서 정할 값이 둘 생긴다. 토큰이 어느 도메인에서 유효한가(TokenDomains), 한 번 통과하면 얼마 동안 다시 안 묻는가(ImmunityTime)다.

### 면제 시간(ImmunityTime)

토큰을 받은 클라이언트는 면제 시간 동안 같은 액션을 다시 만나지 않는다. 기본값은 CAPTCHA, Challenge 모두 300초다. Web ACL 전체 기본값으로 둘 수도 있고 규칙 하나에만 다르게 줄 수도 있다.

```json
{
  "Name": "my-web-acl",
  "DefaultAction": { "Allow": {} },
  "CaptchaConfig": { "ImmunityTimeProperty": { "ImmunityTime": 600 } },
  "ChallengeConfig": { "ImmunityTimeProperty": { "ImmunityTime": 300 } }
}
```

결제 같은 민감한 경로만 규칙 단위로 면제 시간을 줄여 덮어쓴다.

```json
{
  "Name": "CaptchaOnCheckout",
  "Priority": 20,
  "Statement": {
    "ByteMatchStatement": {
      "SearchString": "/checkout",
      "FieldToMatch": { "UriPath": {} },
      "TextTransformations": [{ "Priority": 0, "Type": "NONE" }],
      "PositionalConstraint": "STARTS_WITH"
    }
  },
  "Action": { "Captcha": {} },
  "CaptchaConfig": { "ImmunityTimeProperty": { "ImmunityTime": 60 } },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "CaptchaOnCheckout"
  }
}
```

면제 시간이 길면 사용자 마찰은 줄지만 한 번 푼 토큰을 들고 다니는 시간이 늘어 토큰을 탈취당했을 때 악용 창이 커진다. 짧으면 정상 사용자가 페이지를 옮길 때마다 퍼즐을 만나 이탈한다. 로그인·결제는 60~120초, 일반 페이지는 기본 300초로 차등을 두는 편이 무난하다.

### 토큰 도메인(TokenDomains)

토큰은 `aws-waf-token` 쿠키에 담겨 발급되고, 기본적으로 발급한 정확한 호스트에서만 유효하다. 서비스가 `www.example.com`과 `api.example.com`으로 갈려 있으면 `www`에서 Challenge를 풀어 받은 토큰이 `api` 호출에는 실리지 않는다.

```mermaid
sequenceDiagram
    participant U as 브라우저
    participant W as www.example.com
    participant A as api.example.com
    U->>W: Challenge 통과
    W-->>U: aws-waf-token 쿠키 발급
    U->>A: fetch 요청 (TokenDomains 미설정)
    A-->>U: 쿠키가 안 실려 Challenge 응답
    Note over U,A: TokenDomains 에 example.com 이 있으면 같은 토큰으로 통과
```

Web ACL의 `TokenDomains`에 상위 도메인을 넣으면 그 도메인과 모든 서브도메인이 토큰을 공유한다. `www`에서 로드된 SPA가 `api`로 `fetch`를 보내는 구조에서 이 설정이 없으면 API 호출이 전부 CAPTCHA 응답을 받는다. 토큰이 안 실리는 오탐의 상당수가 도메인 불일치다.

```bash
aws wafv2 update-web-acl \
  --name my-web-acl --scope CLOUDFRONT --id 0123abcd-... \
  --lock-token <lock-token> \
  --default-action Allow={} \
  --token-domains example.com \
  --visibility-config ... --rules ...
```

`update-web-acl`은 전체 설정을 덮어쓴다. `--token-domains`만 바꾸려 해도 기존 `--rules`와 `--default-action`을 전부 다시 넘겨야 하고, 빼먹으면 규칙이 통째로 날아간다. 콘솔에서 바꾸거나 `get-web-acl`로 받은 설정에 토큰 도메인만 끼워 넣는 쪽이 안전하다. `lock-token`은 동시 수정 충돌을 막는 값이라 `get-web-acl`이 준 최신 값을 그대로 쓴다.

## 내가 만든 규칙으로 라벨 체이닝

Bot Control 문서의 라벨 체이닝은 매니지드 룰 그룹이 다는 `awswaf:managed:...` 라벨을 받는 구조였다. 커스텀 규칙도 라벨을 달 수 있다. 앞 규칙은 조건이 맞으면 라벨만 붙이고 통과시키고, 뒤 규칙이 `LabelMatchStatement`로 그 라벨을 읽어 최종 액션을 정한다.

한 요청을 여러 조건으로 판단할 때 쓴다. Statement 하나에 AND/OR/NOT을 길게 쌓으면 읽기 어렵고 재사용이 안 된다. "특정 경로", "한국 외 국가", "비로그인"을 라벨 세 개로 쪼개 달고 마지막에 조합으로 차단하면 조건마다 독립적으로 켜고 끌 수 있다.

```mermaid
flowchart TD
    R["요청: POST /admin/users, 해외 IP"] --> P10["Priority 10 TagAdminPath<br/>경로가 /admin 으로 시작하면 Count"]
    P10 -->|"매칭: 라벨 path:admin 부착"| P11
    P10 -->|"불일치"| P11
    P11["Priority 11 TagForeignIp<br/>국가가 KR 이 아니면 Count"] -->|"매칭: 라벨 geo:foreign 부착"| P12
    P11 -->|"불일치"| P12
    P12{"Priority 12 BlockForeignAdmin<br/>path:admin 과 geo:foreign 이 둘 다 있는가"}
    P12 -->|"둘 다 있음"| B["Block"]
    P12 -->|"하나라도 없음"| N["다음 규칙으로 평가 계속"]
```

도식의 10, 11번은 라벨만 붙이고 요청을 끝내지 않는다. Count 액션은 매칭돼도 다음 규칙으로 넘기기 때문이다. 12번이 라벨 두 개를 읽어 Block을 결정한다.

```json
[
  {
    "Name": "TagAdminPath",
    "Priority": 10,
    "Statement": {
      "ByteMatchStatement": {
        "SearchString": "/admin",
        "FieldToMatch": { "UriPath": {} },
        "TextTransformations": [{ "Priority": 0, "Type": "LOWERCASE" }],
        "PositionalConstraint": "STARTS_WITH"
      }
    },
    "Action": { "Count": {} },
    "RuleLabels": [{ "Name": "path:admin" }],
    "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "TagAdminPath" }
  },
  {
    "Name": "TagForeignIp",
    "Priority": 11,
    "Statement": {
      "NotStatement": { "Statement": { "GeoMatchStatement": { "CountryCodes": ["KR"] } } }
    },
    "Action": { "Count": {} },
    "RuleLabels": [{ "Name": "geo:foreign" }],
    "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "TagForeignIp" }
  },
  {
    "Name": "BlockForeignAdmin",
    "Priority": 12,
    "Statement": {
      "AndStatement": {
        "Statements": [
          { "LabelMatchStatement": { "Scope": "LABEL", "Key": "path:admin" } },
          { "LabelMatchStatement": { "Scope": "LABEL", "Key": "geo:foreign" } }
        ]
      }
    },
    "Action": { "Block": {} },
    "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "BlockForeignAdmin" }
  }
]
```

막히는 지점은 두 곳이다.

우선순위가 첫째다. 라벨은 그 라벨을 단 규칙이 실행된 뒤에야 매칭 대상이 된다. `BlockForeignAdmin`(12)이 `TagAdminPath`(10), `TagForeignIp`(11)보다 뒤에 있어야 한다. 라벨 매칭 규칙을 앞에 두면 아직 아무도 라벨을 안 단 상태라 항상 불일치다. 차단이 안 되면 우선순위 숫자부터 본다.

둘째는 라벨 이름이다. `RuleLabels`에 넣은 `path:admin`은 같은 Web ACL 안의 `LabelMatchStatement`에서 접두사 없이 그대로 읽힌다. 접두사를 안 쓴 매칭 문자열은 같은 컨텍스트에서 붙은 라벨만 찾기 때문이다. 하지만 요청에 실제로 붙는 이름은 `awswaf:<계정ID>:webacl:<ACL이름>:path:admin`처럼 접두사가 앞에 붙은 완전한 이름이고, 로그와 Sampled Requests에는 이 형태로 찍힌다. 룰 그룹이 단 라벨을 Web ACL 규칙이 읽을 때나 `LoggingFilter`의 `LabelNameCondition`에서는 완전한 이름이 필요하다. 라벨은 대소문자를 구분하고 구분자는 콜론이며, 문자는 영숫자, `_`, `-`, `:`만 허용된다. `Scope`는 라벨 전체를 볼 때 `LABEL`, 네임스페이스 접두사로 볼 때 `NAMESPACE`다. 손으로 추측하지 말고 Sampled Requests의 Labels 칸에서 복사한다.

## JSON 본문 검사 (GraphQL·REST)

기본 문자열·정규식 매칭은 본문을 통째로 평문으로 본다. GraphQL은 모든 요청이 `POST /graphql`로 오고 실제 쿼리는 본문의 `query` 필드에 들어간다. 본문 전체를 SQLi로 검사하면 정상 스키마 문자열이 패턴에 걸려 오탐이 난다. `JsonBody`를 `FieldToMatch`로 쓰면 WAF가 본문을 JSON으로 파싱하고 지정한 경로만 검사한다.

```json
{
  "Name": "SqliOnGraphqlVariables",
  "Priority": 30,
  "Statement": {
    "SqliMatchStatement": {
      "FieldToMatch": {
        "JsonBody": {
          "MatchPattern": { "IncludedPaths": ["/variables/id", "/variables/email"] },
          "MatchScope": "VALUE",
          "InvalidFallbackBehavior": "EVALUATE_AS_STRING",
          "OversizeHandling": "CONTINUE"
        }
      },
      "TextTransformations": [{ "Priority": 0, "Type": "URL_DECODE" }]
    }
  },
  "Action": { "Block": {} },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "SqliOnGraphqlVariables" }
}
```

| 필드 | 값 | 동작 |
|---|---|---|
| `MatchPattern` | `{"All": {}}` | 본문 전체를 JSON으로 보고 모든 키·값 검사 |
| `MatchPattern` | `IncludedPaths` | JSON 포인터 경로 배열만 검사. 위 예는 `variables`의 `id`, `email` |
| `MatchScope` | `KEY` / `VALUE` / `ALL` | SQLi는 값에 들어오므로 `VALUE`. 키까지 보면 정상 필드명이 걸릴 수 있다 |
| `InvalidFallbackBehavior` | `MATCH` | 깨진 JSON을 매칭으로 간주 |
| `InvalidFallbackBehavior` | `NO_MATCH` | 깨진 JSON을 통과시킨다. 일부러 깨뜨려 보내는 우회에 뚫린다 |
| `InvalidFallbackBehavior` | `EVALUATE_AS_STRING` | 파싱이 실패해도 평문으로 검사 |

### OversizeHandling과 본문 크기 한계

WAF가 검사하는 본문에는 상한이 있다. botocore 1.43.118 서비스 모델의 문서 기준으로 ALB와 AppSync는 8KB로 고정이다. CloudFront, API Gateway, Cognito, App Runner, Verified Access는 기본 16KB이고 Web ACL의 `AssociationConfig`로 올릴 수 있다. 한도를 넘는 부분은 WAF에 전달되지 않지만 요청은 오리진에 통째로 간다.

`OversizeHandling`은 초과했을 때의 처리를 정한다. 값은 `CONTINUE`(한도까지만 검사, 기본값), `MATCH`(매칭으로 간주), `NO_MATCH`(매칭 아님으로 간주)다. JSON 파싱 실패 처리와 한 흐름으로 이어진다.

```mermaid
flowchart TD
    REQ["요청 본문 도착"] --> SZ{"본문이 검사 한도를 넘는가"}
    SZ -->|"넘지 않음"| PARSE{"JSON 파싱 성공"}
    SZ -->|"넘음"| OH{"OversizeHandling"}
    OH -->|"CONTINUE"| CUT["한도까지만 검사<br/>초과분은 오리진으로 그대로 전달"]
    OH -->|"MATCH"| M["규칙에 매칭된 것으로 처리<br/>Block 규칙이면 차단"]
    OH -->|"NO_MATCH"| N["매칭 안 된 것으로 처리<br/>검사 건너뜀"]
    CUT --> PARSE
    PARSE -->|"성공"| EV["MatchPattern 경로만 검사"]
    PARSE -->|"실패"| IF{"InvalidFallbackBehavior"}
    IF -->|"MATCH"| M
    IF -->|"NO_MATCH"| N
    IF -->|"EVALUATE_AS_STRING"| STR["평문 문자열로 검사"]
```

`CONTINUE`에서 한도에 잘린 JSON은 닫히지 않아 파싱이 실패하는 경우가 많고, 그러면 `InvalidFallbackBehavior`가 최종 판정을 가른다. 큰 업로드나 GraphQL 배치 쿼리가 오는 API에서 `CONTINUE`와 `NO_MATCH`를 섞어 두면 공격 페이로드를 한도 뒤쪽에 숨기는 우회가 가능하다. `MATCH`로 두면 정상 큰 본문이 전부 걸리니, 정상 본문이 한도를 넘는다면 한도를 올리거나 경로를 나눠야 한다. CloudFront의 검사 한도는 64KB까지 올리고, 올린 만큼 WCU와 요청당 비용이 늘어난다.

```json
{
  "AssociationConfig": {
    "RequestBody": { "CLOUDFRONT": { "DefaultSizeInspectionLimit": "KB_64" } }
  }
}
```

`KB_16`, `KB_32`, `KB_48`, `KB_64` 중에서 고른다. 본문 검사가 안 먹는다는 신고는 대개 한도를 넘은 본문이거나 `NO_MATCH`다. 로그의 `requestBodySize`와 `requestBodySizeInspectedByWAF`를 비교하면 잘려서 검사됐는지 바로 나온다.

## ATP 로그인 페이로드 보호

ATP(`AWSManagedRulesATPRuleSet`) 룰 그룹과 라벨 체이닝은 [WAF_Bot_Control.md](WAF_Bot_Control.md)에서 다뤘다. 여기서는 ATP가 동작하려고 맞춰야 하는 페이로드 매핑만 본다. 로그인 경로, 본문의 username/password 위치, 응답이 성공인지 실패인지를 `ManagedRuleGroupConfigs`로 넘긴다.

```json
{
  "Name": "ATP",
  "Priority": 40,
  "Statement": {
    "ManagedRuleGroupStatement": {
      "VendorName": "AWS",
      "Name": "AWSManagedRulesATPRuleSet",
      "ManagedRuleGroupConfigs": [
        {
          "AWSManagedRulesATPRuleSet": {
            "LoginPath": "/api/login",
            "RequestInspection": {
              "PayloadType": "JSON",
              "UsernameField": { "Identifier": "/user/email" },
              "PasswordField": { "Identifier": "/user/password" }
            },
            "ResponseInspection": {
              "StatusCode": { "SuccessCodes": [200], "FailureCodes": [401, 403] }
            }
          }
        }
      ]
    }
  },
  "OverrideAction": { "Count": {} },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "ATP" }
}
```

`PayloadType`이 `JSON`이면 `Identifier`는 JSON 포인터(`/user/email`)다. 폼 인코딩이면 `FORM_ENCODED`로 바꾸고 폼 필드명(`email`)을 쓴다. 실제 본문 구조와 한 글자라도 다르면 ATP는 자격증명을 못 찾는다. 라벨이 하나도 안 붙으면 이 매핑부터 의심한다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant W as CloudFront Web ACL
    participant O as 로그인 API
    C->>W: POST /api/login
    W->>W: PayloadType 에 맞춰 username, password 추출
    W->>O: 요청 전달
    O-->>W: 401 응답
    W->>W: FailureCodes 에 있으므로 IP, 세션별 실패 횟수 증가
    W-->>C: 응답 전달. 실패가 쌓이면 이후 요청에 라벨 부착
```

`ResponseInspection`이 ATP의 핵심이다. 같은 IP가 로그인을 반복하며 계속 실패하면 크리덴셜 스터핑이고, 가끔 성공이 섞이면 유효한 자격증명이 있다는 신호다. 응답 판별을 거꾸로 설정하면 ATP는 정상 로그인(200)을 실패로 학습하고 정상 사용자를 공격자로 분류한다. 판별 요소는 `StatusCode`, `Header`, `BodyContains`, `Json` 중 하나만 설정할 수 있다. 상태 코드가 가장 단순하지만, 로그인 실패도 200으로 내려주는 SPA API라면 본문 문자열로 판별해야 한다.

응답 검사는 CloudFront를 보호하는 Web ACL에서만 동작한다. ALB에 붙인 Web ACL에서는 쓸 수 없고, 요청당 추가 비용도 붙는다.

## Firewall Manager로 다계정 일괄 배포

계정이 여러 개고 ALB·CloudFront가 수십 개로 늘면 Web ACL을 리소스마다 손으로 연결할 수 없다. 새 ALB 하나에 WAF 연결을 깜빡하면 그 ALB는 무방비다. Firewall Manager는 조직(AWS Organizations) 단위로 정책을 정의하고 조건에 맞는 리소스에 Web ACL을 자동으로 만들어 붙인다. 새로 생기는 리소스에도 적용된다.

전제는 세 가지다. AWS Organizations가 켜져 있어야 하고, Firewall Manager 관리자 계정을 지정해야 하며, 모든 멤버 계정에 AWS Config가 켜져 있어야 한다. Config가 리소스 변경을 감지해야 새 리소스에 정책이 적용된다.

```mermaid
flowchart TD
    ORG["Organizations 관리자 계정<br/>Firewall Manager 지정"] --> POL["fms put-policy<br/>IncludeMap 의 OU 에 적용"]
    CFG["멤버 계정 AWS Config<br/>리소스 변경 감지"] --> POL
    POL --> Q{"RemediationEnabled"}
    Q -->|"false"| REP["위반만 보고"]
    Q -->|"true"| C{"리소스에 기존 Web ACL 연결"}
    C -->|"없음"| NEW["Web ACL 생성 후 연결"]
    C -->|"있음, override false"| SK["건드리지 않음"]
    C -->|"있음, override true"| OV["정책의 Web ACL 로 교체"]
```

도식의 `RemediationEnabled`와 `overrideCustomerWebACLAssociation` 두 값이 영향 범위를 정한다. 처음에는 `RemediationEnabled=false`로 대상 리소스만 확인하고, `overrideCustomerWebACLAssociation=false`로 시작해 충돌을 본 뒤 켜는 순서가 안전하다.

```bash
aws fms put-policy --policy '{
  "PolicyName": "org-waf-baseline",
  "SecurityServicePolicyData": {
    "Type": "WAFV2",
    "ManagedServiceData": "{\"type\":\"WAFV2\",\"defaultAction\":{\"type\":\"ALLOW\"},\"preProcessRuleGroups\":[{\"managedRuleGroupIdentifier\":{\"vendorName\":\"AWS\",\"managedRuleGroupName\":\"AWSManagedRulesCommonRuleSet\"},\"overrideAction\":{\"type\":\"NONE\"},\"ruleGroupType\":\"ManagedRuleGroup\",\"excludeRules\":[]}],\"postProcessRuleGroups\":[],\"overrideCustomerWebACLAssociation\":false}"
  },
  "ResourceType": "AWS::ElasticLoadBalancingV2::LoadBalancer",
  "ResourceTypeList": ["AWS::ElasticLoadBalancingV2::LoadBalancer", "AWS::ApiGatewayV2::Api"],
  "ExcludeResourceTags": false,
  "RemediationEnabled": true,
  "IncludeMap": { "ORGUNIT": ["ou-xxxx-1a2b3c4d"] }
}'
```

`preProcessRuleGroups`와 `postProcessRuleGroups`는 계정 소유자가 추가한 규칙을 기준으로 앞뒤에 들어가는 룰 그룹이다. Firewall Manager의 베이스라인과 각 팀의 규칙이 한 Web ACL에 공존한다. `IncludeMap`과 `ExcludeMap`은 적용할 계정이나 OU를 정하며 `ORGUNIT`에는 OU ID를, `ACCOUNT`에는 계정 ID 배열을 넣는다.

함정은 `ManagedServiceData`가 JSON을 문자열로 다시 escape한 중첩 JSON이라는 점이다. 따옴표 escape를 틀리기 쉬우니 JSON 객체로 따로 작성해 변환해서 넣는다. Firewall Manager가 만든 Web ACL을 멤버 계정에서 직접 고치면 안 된다. 주기적으로 정책 상태로 되돌려(remediate) 변경이 사라진다. 멤버 계정이 규칙을 추가하려면 Firewall Manager 규칙이 들어간 pre/post 반대편에 넣어야 충돌하지 않는다.

## False Positive 디버깅 — 누가 막았는지 추적

정상 요청이 막혔다는 신고가 오면 순서를 지킨다. 막은 규칙을 특정하고, 그 규칙만 Count로 낮춰 영향을 멈추고, 로그로 원인을 확정한 다음 룰을 좁히거나 예외를 넣는다. 전체 규칙을 끄거나 Web ACL을 떼면 같은 시간 동안 공격도 통과한다.

```mermaid
flowchart LR
    A["신고 접수<br/>URI, IP, 시각"] --> B["Sampled Requests 로<br/>매칭 규칙 특정"]
    B --> C["그 규칙 하나만<br/>RuleActionOverrides Count"]
    C --> D["로그의 terminatingRuleId 와<br/>terminatingRuleMatchDetails 로 확정"]
    D --> E{"Count 로 며칠 돌려서<br/>정상 트래픽만 걸리는가"}
    E -->|"예"| F["ScopeDown 예외 또는 영구 Override"]
    E -->|"공격이 섞임"| G["룰은 유지하고 정상 쪽을 예외로 분리"]
```

### 1단계: SampledRequests로 매칭 규칙 찾기

콘솔 Sampled Requests나 `get-sampled-requests`로 최근 3시간의 검사 샘플을 받는다. 샘플마다 매칭된 규칙 이름과 붙은 라벨이 나온다. 신고된 요청의 URI, IP, User-Agent로 샘플을 찾아 어떤 규칙에 걸렸는지 확인한다.

```bash
aws wafv2 get-sampled-requests \
  --web-acl-arn arn:aws:wafv2:us-east-1:111122223333:global/webacl/my-web-acl/0123abcd-... \
  --rule-metric-name CommonRuleSet \
  --scope CLOUDFRONT \
  --time-window StartTime=2026-06-21T00:00:00Z,EndTime=2026-06-21T03:00:00Z \
  --max-items 100
```

오탐의 대부분은 매니지드 룰 그룹 안의 규칙 하나가 범인이다. Core Rule Set의 `SizeRestrictions_BODY`나 `CrossSiteScripting_BODY`가 정상 요청을 잡는 경우가 흔하다.

### 2단계: 그 규칙만 Count로 전환

룰 그룹 안의 개별 규칙 액션은 `RuleActionOverrides`로 덮어쓴다.

```json
{
  "Name": "CommonRuleSet",
  "Priority": 1,
  "Statement": {
    "ManagedRuleGroupStatement": {
      "VendorName": "AWS",
      "Name": "AWSManagedRulesCommonRuleSet",
      "RuleActionOverrides": [
        { "Name": "SizeRestrictions_BODY", "ActionToUse": { "Count": {} } }
      ]
    }
  },
  "OverrideAction": { "None": {} },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "CommonRuleSet" }
}
```

예전 API의 `ExcludedRules`는 규칙을 Count로 바꾸는 필드였다. `RuleActionOverrides`는 Count 말고 Challenge나 CAPTCHA로도 덮어쓸 수 있어 새로 짤 때는 이쪽을 쓴다. 룰 그룹 레벨의 `OverrideAction: Count`는 그룹 안 모든 규칙을 통째로 Count로 만든다. 오탐 디버깅에서 원하는 건 문제 규칙 하나뿐이므로 `OverrideAction`은 `None`으로 두고 `RuleActionOverrides`로 한 규칙만 지정한다.

### 3단계: 로그의 terminatingRuleId로 확정

WAF 로그에는 요청별로 어떤 규칙이 최종 처리했는지가 남는다. 핵심 필드는 `terminatingRuleId`로, Block이나 Allow로 요청을 끝낸 규칙의 ID가 들어간다. 매니지드 룰 그룹이 막았으면 그룹 이름이 찍히고 `terminatingRuleMatchDetails`에 그룹 안 어떤 규칙이 어느 필드에서 매칭됐는지 들어간다.

```sql
fields @timestamp, terminatingRuleId, action, httpRequest.uri, httpRequest.clientIp
| filter action = "BLOCK"
| stats count() as blocked by terminatingRuleId, httpRequest.uri
| sort blocked desc
| limit 20
```

`terminatingRuleId`가 `Default_Action`이면 매칭된 규칙이 없는데 Default Action이 Block이라 막힌 것이다. 규칙 이름이 찍히면 그 규칙이 범인이고, 매니지드 룰 그룹 이름이면 `ruleGroupList` 안의 `terminatingRule`에서 하위 규칙을 본다. 어떤 필드의 어떤 값 때문에 걸렸는지 나오므로 룰을 끄는 대신 `ScopeDownStatement`로 그 경로만 검사에서 빼는 쪽을 고를 수 있다. 확정한 뒤에는 Count로 며칠 더 돌리고 CloudWatch의 `CountedRequests`가 정상 사용량과 맞는지 본다.

### 로그 수집 구성 — Firehose에서 S3, Athena까지

Logs Insights 쿼리는 CloudWatch Logs로 보낸 로그에만 쓸 수 있고 보관 비용이 크다. 오탐 신고가 잦거나 몇 주 치를 거슬러 봐야 하면 Firehose로 S3에 쌓고 Athena로 조회한다. Web ACL 하나에 로깅 대상은 하나만 붙는다.

```mermaid
flowchart LR
    ACL["Web ACL<br/>CLOUDFRONT 는 us-east-1"] --> FLT["LoggingFilter<br/>BLOCK, COUNT 만 남김<br/>RedactedFields 로 헤더 마스킹"]
    FLT --> FH["Firehose<br/>aws-waf-logs-prod"]
    FH -->|"버퍼 단위로 gzip JSON 적재"| S3["S3 버킷<br/>waf/yyyy/MM/dd/ 접두사"]
    S3 --> ATH["Athena 테이블 waf_logs<br/>partition projection"]
    ATH --> Q["terminatingruleid, 라벨,<br/>본문 크기별 집계"]
```

Firehose 전송 스트림 이름은 `aws-waf-logs-`로 시작해야 로깅 대상으로 붙는다. S3 버킷과 CloudWatch 로그 그룹도 같은 접두사 규칙이다. 스트림은 Web ACL과 같은 리전에 만들고, CloudFront용 Web ACL이면 us-east-1이다. 로깅 설정에서 정할 것은 두 가지다.

- `LoggingFilter`: 허용 요청을 버리고 `BLOCK`, `COUNT`와 특정 라벨이 붙은 요청만 남긴다. 트래픽이 큰 서비스에서 로그 비용의 대부분이 ALLOW다.
- `RedactedFields`: `authorization`, `x-api-key` 같은 헤더는 `SingleHeader`로 마스킹한다. 안 하면 API 키가 S3에 평문으로 쌓인다.

Athena 테이블은 날짜 파티션을 projection으로 잡는다. 파티션을 `MSCK REPAIR`로 등록할 필요가 없다. 아래 DDL은 이 문서를 쓰면서 실제 계정에서 실행하지 않았고, 컬럼 이름은 WAF 로그 필드를 소문자로 옮긴 것이다. 버킷과 접두사는 바꿔서 쓴다.

```sql
CREATE EXTERNAL TABLE waf_logs (
  `timestamp` bigint,
  webaclid string,
  terminatingruleid string,
  action string,
  requestbodysize int,
  requestbodysizeinspectedbywaf int,
  httprequest struct<clientip:string, country:string, uri:string, httpmethod:string>,
  labels array<struct<name:string>>
)
PARTITIONED BY (day string)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://aws-waf-logs-prod-bucket/waf/'
TBLPROPERTIES (
  'projection.enabled' = 'true',
  'projection.day.type' = 'date',
  'projection.day.format' = 'yyyy/MM/dd',
  'projection.day.range' = '2026/01/01,NOW',
  'projection.day.interval' = '1',
  'projection.day.interval.unit' = 'DAYS',
  'storage.location.template' = 's3://aws-waf-logs-prod-bucket/waf/${day}/'
);
```

본문 검사가 잘렸는데 오리진까지 통과한 요청은 두 크기 컬럼 차이로 찾는다.

```sql
SELECT httprequest.uri AS uri, count(*) AS n
FROM waf_logs
WHERE day BETWEEN '2026/12/08' AND '2026/12/09'
  AND requestbodysize > requestbodysizeinspectedbywaf
  AND action = 'ALLOW'
GROUP BY 1 ORDER BY n DESC LIMIT 20;
```

## LLM API 앞에 두는 규칙 — 큰 본문, 경로별 rate, 커스텀 키

챗봇이나 임베딩 API를 CloudFront 앞 Web ACL로 보호할 때 쓰는 규칙은 앞서 다룬 기능의 조합이다. WAF가 LLM 트래픽에서 하지 못하는 일(토큰 단위 집계, SSE 응답 검사, 간접 프롬프트 인젝션)과 규칙 전체 JSON은 [LLM API 앞의 WAF, 막는 것과 못 막는 것](../../../Security/WAF_for_LLM_API.md)에 있다. 여기서는 규칙을 세울 때 걸리는 지점만 정리한다.

```mermaid
flowchart LR
    REQ["POST /v1/chat"] --> R0["0 spoof 헤더 차단"]
    R0 --> R10{"10 BlockOversizeChatBody<br/>본문이 검사 한도 초과"}
    R10 -->|"초과"| X413["413"]
    R10 -->|"이내"| R20{"20 RequireApiKey<br/>x-api-key 헤더 존재"}
    R20 -->|"없음"| X401["401"]
    R20 -->|"있음"| R30{"30 RatePerApiKey<br/>키별 분당 한도"}
    R30 -->|"초과"| X429["429"]
    R30 -->|"이내"| R35{"35 RatePerIp"}
    R35 -->|"초과"| X429
    R35 -->|"이내"| R40["40 인젝션 후보 Count<br/>헤더만 삽입"]
    R40 --> ORI["오리진"]
```

번호는 Priority다. 크기 초과 차단(10)이 본문을 검사하는 규칙보다 숫자가 작아야 하고, API 키 필수(20)가 rate 규칙(30)보다 앞서야 한다.

### 큰 본문 제한

챗봇은 매 요청에 대화 이력 전체를 `messages` 배열로 다시 보낸다. 여섯 턴만 지나도 16KB를 넘고 RAG 컨텍스트를 붙이면 첫 요청부터 넘는다. 이 상태에서 시그니처 규칙의 `OversizeHandling`이 `CONTINUE`면, 정상 대화를 앞에 길게 깔고 공격 문구를 마지막 메시지에 두는 우회가 열린다. 그래서 검사 한도를 넘는 요청을 먼저 막는 규칙을 둔다.

```json
{
  "Name": "BlockOversizeChatBody",
  "Priority": 10,
  "Statement": {
    "AndStatement": {
      "Statements": [
        {
          "ByteMatchStatement": {
            "SearchString": "/v1/chat",
            "FieldToMatch": { "UriPath": {} },
            "TextTransformations": [{ "Priority": 0, "Type": "NONE" }],
            "PositionalConstraint": "STARTS_WITH"
          }
        },
        {
          "SizeConstraintStatement": {
            "FieldToMatch": { "Body": { "OversizeHandling": "MATCH" } },
            "ComparisonOperator": "GT",
            "Size": 65536,
            "TextTransformations": [{ "Priority": 0, "Type": "NONE" }]
          }
        }
      ]
    }
  },
  "Action": { "Block": { "CustomResponse": { "ResponseCode": 413 } } },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "BlockOversizeChatBody" }
}
```

실제 차단선은 `Size`가 아니라 검사 한도다. `OversizeHandling: MATCH`이면 한도를 넘는 요청은 조건 평가 없이 걸리기 때문이다. `AssociationConfig`를 `KB_64`로 올리지 않고 `Size`만 65536으로 적으면 차단선은 기본 16KB 그대로다. ALB는 8KB 고정이라 이 규칙을 걸면 이력이 조금만 길어져도 정상 요청이 413을 받는다. ALB 앞 LLM API는 WAF에서 크기를 자르기보다 게이트웨이에서 `messages` 길이를 제한하는 쪽이 현실적이다.

### 경로별 레이트 기반 규칙

채팅 한 건과 임베딩 한 건은 비용이 다르다. 한도를 Web ACL 전체에 하나로 두면 가장 비싼 경로에 맞추거나 가장 싼 경로에 맞추게 되고, 어느 쪽이든 틀린다. `ScopeDownStatement`로 경로를 좁혀 규칙을 경로별로 따로 만든다.

| 규칙 | 경로 | 집계 키 | 한도 예시 | 이유 |
|---|---|---|---|---|
| RatePerApiKey | `/v1/chat` | `x-api-key` | 100건/60초 | 요청 한 건의 토큰이 커서 낮게 |
| RateEmbeddings | `/v1/embeddings` | `x-api-key` | 600건/60초 | 짧은 입력이 대량으로 오는 경로 |
| RatePerIp | `/v1/` 전체 | IP | 300건/60초 | 키를 돌려 쓰는 클라이언트의 안전망 |

한도 숫자는 설명용 예시다. 실제 값은 정상 사용자의 분당 요청 분포를 로그로 본 뒤 정한다. 평가 창은 60, 120, 300, 600초만 되고 한도 최소값은 10이다. 이미 돌고 있는 규칙의 한도, 평가 창, 집계 키, 범위를 바꾸면 카운트가 초기화되어 최대 1분간 제한이 멈춘다. 운영 중에 한도를 조정할 때는 공격이 몰리는 시간대를 피한다.

### 커스텀 키 집계

`AggregateKeyType: CUSTOM_KEYS`에 `Header`를 넣으면 API 키별로 센다. 헤더 값마다 집계 인스턴스가 따로 생기므로, 요청에 어떤 값이 오는지에 따라 같은 규칙이 전혀 다르게 동작한다.

```mermaid
flowchart LR
    A["x-api-key: key-A 100건"] --> IA["인스턴스 key-A<br/>100건, 한도 도달"]
    B["x-api-key 없음 50건"] --> IN["집계 대상 아님<br/>세지 않고 통과"]
    C["x-api-key 임의 값 1건씩 200번"] --> IC["인스턴스 200개<br/>각각 1건, 한도 안 걸림"]
    IA --> R["RatePerApiKey 한도 100"]
    IN --> R
    IC --> R
```

위쪽 가지만 의도한 대로 막히고, 헤더가 없거나 값을 계속 바꾸는 요청은 이 규칙을 피한다. 규칙 JSON은 아래와 같다.

```json
{
  "Name": "RatePerApiKey",
  "Priority": 30,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 100,
      "EvaluationWindowSec": 60,
      "AggregateKeyType": "CUSTOM_KEYS",
      "CustomKeys": [
        { "Header": { "Name": "x-api-key", "TextTransformations": [{ "Priority": 0, "Type": "NONE" }] } }
      ],
      "ScopeDownStatement": {
        "ByteMatchStatement": {
          "SearchString": "/v1/chat",
          "FieldToMatch": { "UriPath": {} },
          "TextTransformations": [{ "Priority": 0, "Type": "NONE" }],
          "PositionalConstraint": "STARTS_WITH"
        }
      }
    }
  },
  "Action": {
    "Block": { "CustomResponse": { "ResponseCode": 429, "ResponseHeaders": [{ "Name": "retry-after", "Value": "60" }] } }
  },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "RatePerApiKey" }
}
```

첫째, 집계 키로 지정한 요소가 요청에 없으면 그 요청은 세지 않는다. 헤더를 빼고 보내면 한도를 피한다. 그래서 `RequireApiKey`(20)를 rate 규칙 앞에 두고 헤더가 없으면 401로 끊는다. 헤더 길이가 0보다 큰지를 `NotStatement`로 뒤집어 쓰며, 헤더 형식이 정해져 있으면 `RegexMatchStatement`로 형식까지 본다.

둘째, WAF는 헤더 값이 유효한 키인지 모른다. 값마다 집계 인스턴스가 따로 생기므로 공격자가 `x-api-key`에 요청마다 다른 임의 문자열을 넣으면 인스턴스가 매번 새로 만들어지고 키별 한도는 한 번도 안 걸린다. 키의 유효성 검증은 게이트웨이 몫이고, WAF 쪽 안전망이 IP별 규칙(35)이다. 한 규칙에 `Header`와 `IP`를 함께 넣으면 조합마다 인스턴스가 생겨 한도가 오히려 IP 수만큼 곱해지므로 규칙을 둘로 나눈다. 커스텀 키는 하나당 WCU가 30씩 올라간다(기본 2).

## 참고

- JSON 본문 검사: https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-fields-list.html
- 본문 검사 크기 한계와 OversizeHandling: https://docs.aws.amazon.com/waf/latest/developerguide/waf-oversize-request-components.html
- 라벨과 규칙 체이닝: https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-label-match.html
- ATP 룰 그룹: https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-atp.html
- Firewall Manager WAF 정책: https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html
- WAF 로그 필드: https://docs.aws.amazon.com/waf/latest/developerguide/logging-fields.html
- WAF 로깅 대상 설정: https://docs.aws.amazon.com/waf/latest/developerguide/logging-destinations.html
- LLM API 앞의 WAF: [WAF_for_LLM_API.md](../../../Security/WAF_for_LLM_API.md)
