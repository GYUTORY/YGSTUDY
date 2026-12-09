---
title: AI 크롤러 제어, robots.txt와 WAF를 나눠 쓰는 방법
tags: [security, llm, aws, cdn, proxy, web-server, backend]
updated: 2026-12-09
---

# AI 크롤러 제어, robots.txt와 WAF를 나눠 쓰는 방법

액세스 로그에 `GPTBot`, `ClaudeBot`, `CCBot`, `PerplexityBot`이 보이기 시작하면 보통 "AI가 우리 글을 긁어 간다, 막자"는 요청이 먼저 나온다. 막는 것 자체는 쉽다. 문제는 이 이름들이 한 종류가 아니라는 점이다. 모델 학습용 크롤러가 있고, AI 검색 색인용 크롤러가 있고, 사용자가 챗봇에 URL을 던졌을 때 그 순간 페이지를 가져가는 페처가 있다. 셋을 한 정규식으로 묶어 막으면 학습만 막는 게 아니라 검색 노출과 사용자 요청까지 같이 막힌다.

이 문서는 robots.txt와 WAF가 각각 어디까지 통제하는지, UA 차단과 IP 검증이 어떻게 다른지, 그리고 크롤러 트래픽이 CDN 캐시 미스를 거쳐 오리진 비용으로 돌아오는 경로를 정리한다. 공식 문서로 확인한 것, 로컬에서 직접 돌려 본 것, 돌려 보지 못한 것은 마지막 절에서 구분했다.

## 이름이 같아 보여도 세 부류다

로그에서 보이는 AI 관련 UA는 운영사가 밝힌 용도에 따라 갈린다. 아래 표는 2026-12-09 기준 각 사 문서에서 확인한 내용이다.

| 운영사 | UA 토큰 | 용도 | robots.txt | 공개 IP 목록 |
|---|---|---|---|---|
| OpenAI | `GPTBot` | 생성형 모델 학습용 수집 | 따른다 | `openai.com/gptbot.json` |
| OpenAI | `OAI-SearchBot` | ChatGPT 검색 결과 노출 | 따른다 | `openai.com/searchbot.json` |
| OpenAI | `ChatGPT-User` | 사용자 요청으로 페이지를 가져오는 페처 | 적용되지 않을 수 있다고 문서에 적혀 있다 | `openai.com/chatgpt-user.json` |
| Anthropic | `ClaudeBot` | 학습 데이터 수집 | 따른다 | `claude.com/crawling/bots.json` |
| Anthropic | `Claude-SearchBot` | 검색 품질 개선용 색인 | 따른다 | 같은 목록 |
| Anthropic | `Claude-User` | 사용자 질문에 따른 페이지 조회 | 따른다 | 같은 목록 |
| Perplexity | `PerplexityBot` | Perplexity 검색 결과 노출. 학습용이 아니라고 밝힘 | 따른다 | `perplexity.ai/perplexitybot.json` |
| Perplexity | `Perplexity-User` | 사용자 질문에 따른 페이지 조회 | 일반적으로 무시한다고 문서에 적혀 있다 | `perplexity.ai/perplexity-user.json` |
| Common Crawl | `CCBot` | 공개 크롤 데이터셋 구축. 이 데이터셋을 여러 모델이 학습에 쓴다 | 따른다 | `index.commoncrawl.org/ccbot.json` |

Google과 Apple은 방식이 다르다. `Google-Extended`와 `Applebot-Extended`는 별도 UA 문자열로 요청을 보내지 않고, robots.txt 안에서만 의미가 있는 토큰이다. 실제 수집은 기존 `Googlebot`, `Applebot`이 하고, 그 결과를 AI 학습에 쓸지만 이 토큰으로 정한다. WAF에서 `Google-Extended`를 UA로 막으려 해도 로그에 그런 UA가 없으니 걸리는 요청이 없다.

```mermaid
flowchart LR
    A["학습용 크롤러<br/>GPTBot, ClaudeBot, CCBot"] --> A1["막으면<br/>이후 모델 학습 데이터에서 빠진다"]
    B["검색 색인 크롤러<br/>OAI-SearchBot, Claude-SearchBot, PerplexityBot"] --> B1["막으면<br/>AI 검색 답변에 사이트가 나오지 않는다"]
    C["사용자 요청 페처<br/>ChatGPT-User, Claude-User, Perplexity-User"] --> C1["막으면<br/>사용자가 준 URL을 읽지 못한다"]
```

도식은 세 부류를 막았을 때 서로 다른 곳에서 손실이 난다는 점을 보여준다. 학습용만 막는 건 콘텐츠를 모델에 안 넣겠다는 결정이고, 나머지 둘은 사이트가 AI 서비스 안에서 보이고 읽히느냐의 문제다. 사이트 성격에 따라 정책이 갈린다. 유료 콘텐츠나 저작권이 걸린 글이면 학습용만 막고 검색과 페처는 열어 두는 구성이 흔하다. 노출이 필요 없는 내부성 사이트면 셋 다 막아도 된다.

## robots.txt가 하는 일과 못 하는 일

robots.txt는 접근 제어가 아니라 요청이다. 크롤러가 먼저 파일을 읽고 스스로 지킨다. 운영사가 지키겠다고 밝힌 곳(OpenAI, Anthropic, Common Crawl)의 정직한 크롤러에는 충분하고, 지킬 의무가 없는 상대에게는 아무 효과가 없다. 스크래퍼는 robots.txt를 아예 읽지 않는다.

학습용만 막고 검색과 페처를 열어 두는 파일은 이렇게 쓴다.

```text
# 학습용
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: CCBot
Disallow: /

# 검색 색인과 사용자 요청은 허용
User-agent: OAI-SearchBot
User-agent: Claude-SearchBot
User-agent: PerplexityBot
User-agent: ChatGPT-User
User-agent: Claude-User
User-agent: Perplexity-User
Allow: /

User-agent: *
Disallow: /private/
Crawl-delay: 5
```

### 그룹 하나를 추가하면 `*` 규칙이 상속되지 않는다

robots.txt에서 크롤러는 자기 이름과 가장 구체적으로 맞는 그룹 하나만 읽는다. `*` 그룹의 규칙과 합쳐 읽지 않는다. 그래서 `/private/`를 막은 `*` 그룹이 있는 상태에서 `GPTBot` 그룹을 `Disallow: /admin/`으로 추가하면, GPTBot은 `/private/`를 다시 열린 경로로 본다. 표준 라이브러리 파서로 확인했다.

```python
from urllib.robotparser import RobotFileParser

txt = """User-agent: *
Disallow: /private/

User-agent: GPTBot
Disallow: /admin/
"""
r = RobotFileParser(); r.parse(txt.splitlines())
for ua in ["GPTBot", "OAI-SearchBot", "Googlebot"]:
    print(ua, "/private/x", r.can_fetch(ua, "/private/x"), "/admin/x", r.can_fetch(ua, "/admin/x"))
```

```text
GPTBot /private/x True /admin/x False
OAI-SearchBot /private/x False /admin/x True
Googlebot /private/x False /admin/x True
```

특정 봇 그룹을 만들면 `*`에 있던 `Disallow`를 그 그룹에도 복사해야 한다. AI 크롤러 줄을 추가하다가 기존 차단 경로가 해당 봇에게만 풀리는 사고가 이렇게 난다.

### robots.txt 자체를 막으면 규칙을 읽지 못한다

Anthropic 문서는 IP 차단 같은 방법으로 접근을 막으면 robots.txt를 읽는 것까지 막혀서 옵트아웃이 제대로 동작하지 않을 수 있다고 적고 있다. WAF에서 크롤러를 IP로 막는 동시에 robots.txt로 "Disallow"를 알리는 구성은 의미가 어긋난다. robots.txt 경로(`/robots.txt`)는 어떤 차단 규칙에서도 예외로 두는 편이 낫다.

### 반영 시점

OpenAI와 Perplexity 문서는 robots.txt를 바꾼 뒤 시스템에 반영되기까지 최대 24시간 정도 걸릴 수 있다고 적고 있다. 열었는데 바로 검색에 안 나온다고 판단하지 말고 하루는 지켜봐야 한다.

## UA 차단과 IP 검증은 다른 층이다

UA는 요청 헤더에 적힌 문자열이라 누구나 바꿀 수 있다. `curl -A "GPTBot"` 한 줄이면 위조 요청이 된다. Common Crawl은 자기 문서에서 CCBot을 사칭하는 크롤러가 있다고 직접 밝히고 있다. UA만 보고 "정상 크롤러"로 통과시키면, 스크래퍼가 허용된 UA를 달고 들어오는 순간 정책이 뚫린다.

차단 방향과 허용 방향에서 요구되는 확인 수준이 다르다.

- 학습용 크롤러를 막는 경우: UA만으로 충분하다. 진짜든 가짜든 막으면 된다. IP 검증은 필요 없다.
- 검색·페처를 허용하는 경우: UA만 믿으면 안 된다. 허용 UA를 단 스크래퍼가 통과한다. 이때 출발지 IP를 확인한다.

IP를 확인하는 방법은 둘이다.

| 방법 | 동작 | 쓰는 곳 | 약점 |
|---|---|---|---|
| 역방향 DNS(FCrDNS) | IP의 PTR 레코드를 조회하고, 나온 호스트명을 다시 조회해 원래 IP와 같은지 확인 | Googlebot, Bingbot, CCBot | DNS 조회 비용과 지연. 운영사가 PTR을 안 달아 주면 쓸 수 없음 |
| 공개 IP 대역 대조 | 운영사가 JSON으로 공개한 CIDR 목록에 출발지 IP가 들어 있는지 확인 | OpenAI, Anthropic, Perplexity, CCBot | 목록이 바뀌므로 주기적으로 갱신해야 함 |

### 어느 운영사가 어느 방법을 지원하는지 직접 조회했다

PTR이 있으면 FCrDNS가 가능하다. 각 운영사의 공개 대역에서 IP를 몇 개씩 뽑아 PTR을 조회해 봤다.

| 운영사 | 조회한 결과 |
|---|---|
| Google | `66.249.66.1` → `crawl-66-249-66-1.googlebot.com`, 정방향 조회도 일치 |
| Common Crawl | `18.97.14.84` → `18-97-14-84.crawl.commoncrawl.org`, 정방향 조회도 일치 |
| OpenAI (GPTBot, OAI-SearchBot) | 조회한 IP 모두 PTR 없음 |
| Anthropic | 일부는 PTR 없음, 일부는 `*.bc.googleusercontent.com` 형태의 클라우드 기본 호스트명 |
| Perplexity | `ec2-*.compute-1.amazonaws.com` 형태의 클라우드 기본 호스트명 |

OpenAI는 PTR이 없고, Anthropic과 Perplexity는 클라우드 사업자가 자동으로 붙이는 호스트명이다. 이 호스트명은 누구나 같은 클라우드에서 같은 형태로 받을 수 있어서 크롤러 신원을 증명하지 못한다. 이 세 곳은 공개 IP 목록 대조가 유일한 검증 수단이다. Googlebot과 CCBot은 FCrDNS가 되고 CCBot은 목록도 있다.

```mermaid
sequenceDiagram
    participant Req as 요청
    participant Chk as 검증 로직
    participant DNS as DNS
    Req->>Chk: 출발지 IP 66.249.66.1, UA Googlebot
    Chk->>DNS: PTR 조회 66.249.66.1
    DNS-->>Chk: crawl-66-249-66-1.googlebot.com
    Chk->>Chk: 접미사가 googlebot.com 또는 google.com 인가
    Chk->>DNS: A 조회 crawl-66-249-66-1.googlebot.com
    DNS-->>Chk: 66.249.66.1
    Chk->>Chk: 처음 IP와 같은가
    Chk-->>Req: 일치하면 검증됨, 아니면 위조 의심
```

PTR만 보고 끝내면 안 되는 이유가 도식 중간의 정방향 조회다. PTR은 IP 소유자가 설정하는 값이라, 공격자가 자기 IP의 PTR을 `googlebot.com`으로 달아 놓으면 첫 단계는 통과한다. 호스트명을 다시 A 레코드로 조회해 원래 IP가 나오는지 봐야 `googlebot.com` 도메인 소유자가 그 IP를 인정했다는 게 확인된다.

로컬에서 돌린 검증 코드다.

```python
import ipaddress, socket

def fcrdns(ip, suffixes):
    try:
        host = socket.gethostbyaddr(ip)[0].lower().rstrip(".")
    except OSError:
        return False, None
    if not any(host.endswith(s) for s in suffixes):
        return False, host
    try:
        addrs = {a[4][0] for a in socket.getaddrinfo(host, None)}
    except OSError:
        return False, host
    return ipaddress.ip_address(ip).compressed in addrs, host
```

`fcrdns("66.249.66.1", (".googlebot.com", ".google.com"))`는 `True`, `fcrdns("8.8.8.8", (".googlebot.com", ".google.com"))`는 PTR이 `dns.google`이라 `False`가 나온다. 요청 경로마다 DNS를 두 번씩 조회하면 느리므로 요청 처리 중에 하지 않고, 로그 후처리나 허용 IP를 캐시해 두는 별도 프로세스에서 한다.

## 판정 흐름

실제 규칙을 짜기 전에 요청이 지나가는 순서를 먼저 고정해 둔다. 아래 도식이 이 문서에서 만드는 WAF 규칙의 뼈대다.

```mermaid
flowchart TD
    R["요청 도착"] --> UA{"User-Agent에<br/>AI 크롤러 이름이 있는가"}
    UA -- "없음" --> G["일반 규칙<br/>rate limit, Bot Control 신호"]
    UA -- "있음" --> K{"용도"}
    K -- "학습용<br/>GPTBot, ClaudeBot, CCBot" --> B1["차단"]
    K -- "검색, 사용자 요청<br/>OAI-SearchBot, ChatGPT-User 등" --> IP{"출발지 IP가<br/>공개 대역과 일치하는가"}
    IP -- "일치" --> A["허용<br/>크롤러 이름 라벨로 집계"]
    IP -- "불일치" --> S{"규칙 도입 단계"}
    S -- "처음 1~2주" --> C["Count<br/>로그에서 오탐 확인"]
    S -- "확정 후" --> B2["차단"]
```

학습용은 IP 검증을 거치지 않고 바로 차단으로 간다. 검증이 필요한 쪽은 허용할 UA다. 불일치 요청은 처음부터 차단하지 않고 Count로 일정 기간 돌린다. 공개 대역 목록이 오래됐거나 프록시 때문에 출발지 IP가 다르게 보이는 경우에 정상 크롤러를 막는 사고가 나기 때문이다.

### 같은 크롤러에 방식별로 적용했을 때 우회 여부

같은 상대에 네 가지 방식을 적용했을 때 어디서 뚫리는지 비교한다. 상대는 네 가지로 나눴다. A는 이름을 밝히는 정상 크롤러, B는 UA를 브라우저로 바꾼 크롤러, C는 허용한 크롤러 UA를 사칭한 스크래퍼, D는 브라우저 엔진을 쓰는 헤드리스 스크래퍼다.

| 방식 | A 정상 크롤러 | B UA를 브라우저로 바꿈 | C 허용 UA 사칭 | D 헤드리스 브라우저 |
|---|---|---|---|---|
| robots.txt | 따른다 | 읽지 않거나 무시한다. 우회됨 | 해당 없음. 사칭하는 쪽이 지킬 이유가 없다 | 우회됨 |
| UA 차단 | 막힘 | 우회됨. 차단할 UA가 없다 | 허용 UA라 통과한다 | 우회됨 |
| IP 검증 차단(UA 주장 + 공개 대역 밖) | 막을 필요 없음. UA 차단으로 충분 | 우회됨. UA 주장이 없어 검증 대상이 아님 | 막힘 | 우회됨. UA 주장이 없음 |
| Challenge | 막힘. 정상 검색 크롤러도 같이 막힘 | 단순 HTTP 클라이언트면 막힘 | 막힘. 정상 페처도 같이 막힘 | 우회됨. 실제 브라우저 엔진이라 통과 |

아래 도식은 표를 뒤집어 상대별로 어떤 신호까지 내려가야 잡히는지를 보여준다.

```mermaid
flowchart LR
    A["A 정상 크롤러"] --> RU["robots.txt, UA 차단"]
    C["C 허용 UA 사칭"] --> IPV["IP 검증<br/>공개 대역 대조"]
    B["B UA를 브라우저로 바꿈"] --> BEH["행동 신호<br/>요청 빈도, 데이터센터 IP, 핑거프린트"]
    D["D 헤드리스 브라우저"] --> BEH
```

A와 C는 이름을 밝히는 쪽이라 UA와 IP 층에서 끝나고, B와 D는 이름이 없으니 행동 신호 층까지 가야 한다.

네 방식 중 어느 하나도 네 상대를 전부 막지 못한다. B와 D는 이름을 밝히지 않는 상대라 UA와 IP 신원에 기대는 방식으로는 못 잡는다. 이쪽은 요청 빈도, 데이터센터 IP 여부, TLS·브라우저 핑거프린트 같은 행동 신호로 잡아야 하고, AWS WAF에서는 Bot Control의 TARGETED 수준이, Cloudflare에서는 Bot Management가 이 영역이다. Anthropic 문서는 자사 크롤러가 CAPTCHA 같은 우회 방지 기술을 뚫으려 하지 않는다고 밝히고 있어서, 정직한 크롤러는 Challenge를 만나면 그냥 돌아간다.

Challenge를 학습용 외 모든 요청에 걸지 않는 이유가 표의 A와 C 열에 있다. 정상 페처와 정상 검색 크롤러는 JavaScript를 실행하지 못하므로 Challenge에서 똑같이 막힌다. 허용하려던 크롤러를 Challenge가 다시 막는 셈이라, Challenge는 신원을 밝히지 않는 트래픽에만 쓰고 허용 목록에 있는 크롤러는 그 앞에서 통과시킨다.

## 학습용과 페처를 구분하지 않고 막은 사례

"AI 크롤러 차단" 요청을 받았을 때 가장 빨리 끝나는 구현은 UA 정규식 하나다.

```nginx
map $http_user_agent $too_broad {
    default 0;
    ~*(gpt|claude|perplexity) 1;
}
```

로컬 nginx에 이 규칙을 올리고 UA별로 요청을 보내 봤다.

| 요청 UA | 결과 |
|---|---|
| `ChatGPT-User/1.0` | 403 |
| `Perplexity-User/1.0` | 403 |
| `MyGPTReader/1.0`(AI와 무관한 독서 앱) | 403 |

`gpt`가 `ChatGPT-User` 안에도 들어 있고 `perplexity`가 `PerplexityBot`과 `Perplexity-User` 둘 다에 들어 있기 때문이다. 학습용만 막으려던 규칙이 사용자 요청 페처와 AI와 무관한 클라이언트까지 막는다.

이런 구성이 운영에 올라가면 증상은 문서 사이트 밖에서 먼저 나온다. 마케팅은 "ChatGPT 검색에서 우리 문서가 안 나온다"고 하고, 고객지원은 "챗봇에게 우리 가격표 링크를 줬더니 못 읽는다는 답을 받았다"고 전한다. 서버에는 에러가 없다. 차단된 요청은 403이고 WAF 로그에 `BLOCK`으로 찍힐 뿐이라 가용성 알람에는 안 걸린다. 사용자 요청 페처가 못 읽는다는 사실은 보통 고객이 말해 줘야 안다.

OpenAI 문서는 OAI-SearchBot을 막은 사이트는 ChatGPT 검색 답변에 나오지 않고 링크 형태로만 노출될 수 있다고 적고 있다. 복구도 바로 되지 않는다. 규칙을 풀어도 검색 시스템이 반영하는 데 하루 안팎이 걸린다는 문서 기준을 감안하면, 차단 기간이 길었을수록 원복 후에도 한동안 노출이 돌아오지 않는다.

AWS WAF Bot Control을 켜기만 해도 같은 일이 난다. 공식 문서 기준으로 `CategoryAI` 규칙의 기본 액션은 Block이고, 이 규칙은 verified 여부와 관계없이 AI 봇 전체에 액션을 적용한다. `CategorySearchEngine`, `CategoryContentFetcher`, `CategoryHttpLibrary` 같은 다른 카테고리 규칙은 unverified 봇에만 Block을 적용하고 verified 봇은 라벨만 붙여 통과시키는데, 이 규칙만 예외다. 기본값으로 켜면 AI 검색과 페처까지 같이 막힌다. 반대로 검증 수단이 없어 unverified로 분류된 AI 페처는 `CategoryContentFetcher`나 `SignalNonBrowserUserAgent`의 기본 Block에 걸릴 수도 있다. 허용할 크롤러가 어느 규칙에 걸리는지는 Count로 돌린 로그의 `terminatingRuleId`와 라벨로 찾는다.

이미 막고 있는지 확인하는 쿼리는 이 문서의 로그 분석 절에 있다. 허용할 UA(`oai-searchbot`, `chatgpt-user`, `perplexitybot` 등)가 WAF 로그에서 `BLOCK`으로 나오는 건수가 0이 아니라면 의도치 않은 차단이다.

## AWS WAF Bot Control

Bot Control은 AWS 관리형 규칙 그룹(`AWSManagedRulesBotControlRuleSet`)이다. COMMON 수준은 UA와 IP로 자기 신원을 밝히는 봇을 분류하고, TARGETED 수준은 신원을 숨기는 봇을 행동 신호로 탐지한다. 이 문서에서는 COMMON만 쓴다.

### 카테고리와 라벨

COMMON 수준에는 `CategorySearchEngine`, `CategorySocialMedia`, `CategoryAI` 같은 카테고리 규칙과 `SignalNonBrowserUserAgent`, `SignalKnownBotDataCenter`, `SignalAutomatedBrowser` 같은 신호 규칙이 있다. 규칙이 매치하면 라벨이 붙고, 같은 Web ACL에서 우선순위가 뒤인 규칙이 이 라벨을 읽을 수 있다.

| 라벨 | 의미 |
|---|---|
| `awswaf:managed:aws:bot-control:bot:category:ai` | AI 봇 카테고리 |
| `awswaf:managed:aws:bot-control:bot:name:<이름>` | 봇 이름. `googlebot`, `slurp` 같은 값이 들어간다 |
| `awswaf:managed:aws:bot-control:bot:verified` | 자기 신원을 밝혔고 IP로 검증된 봇 |
| `awswaf:managed:aws:bot-control:bot:unverified` | 신원을 밝혔지만 검증 수단이 공개되지 않은 봇. 위조 가능한 서명으로 취급 |
| `awswaf:managed:aws:bot-control:signal:non_browser_user_agent` | 브라우저가 아닌 UA |

verified 판정은 요청의 출발지 IP를 쓴다. CDN이나 로드밸런서 뒤에 WAF가 있어 출발지 IP가 프록시 IP로 보이면 verified 봇이 제대로 판정되지 않는다. 문서는 이 경우 Bot Control보다 앞에서 forwarded IP 설정을 쓰는 규칙으로 verified 봇을 명시적으로 허용하라고 안내한다.

### 처음에는 CategoryAI를 Count로 돌린다

기본 액션이 Block이므로 규칙 액션 재정의(`RuleActionOverrides`)로 `CategoryAI`를 Count로 바꾼다. Count여도 라벨은 붙는다. 일주일쯤 돌린 뒤 WAF 로그에서 어떤 UA에 어떤 라벨이 붙는지 보고 정책을 정한다. OAI-SearchBot이 `bot:category:ai`에 들어가는지, `bot:verified`가 붙는지는 계정마다 로그로 확인해야 한다. 이 문서의 작성 환경에는 AWS 계정이 없어 직접 확인하지 못했다.

### 규칙 정의

아래 Web ACL은 Bot Control(CategoryAI는 Count), 학습용 UA 차단, 허용 UA 위조 차단(IP set 대조), 미검증 요청의 급증을 Challenge로 처리하는 네 규칙이다. AWS CLI의 파라미터 검증으로 스키마를 확인했고(없는 키를 넣으면 거부된다), 실제 배포는 해 보지 않았다.

아래 도식은 우선순위 숫자 순서대로 요청이 네 규칙을 지나가는 모습이다. Count는 요청을 끝내지 않고 다음 규칙으로 넘기고, Block과 Challenge만 그 자리에서 끝낸다.

```mermaid
flowchart TD
    R["요청 도착"] --> BC["10 bot-control<br/>라벨 부여, CategoryAI는 Count"]
    BC --> T{"20 block-ai-training-crawler<br/>UA가 gptbot, claudebot, ccbot인가"}
    T -- "일치" --> BL["Block"]
    T -- "불일치" --> SP{"30 block-spoofed-ai-fetcher<br/>허용 UA이면서 IP set 밖인가"}
    SP -- "일치" --> CN["Count 후 다음 규칙으로"]
    SP -- "불일치" --> CH
    CN --> CH{"40 challenge-unverified-burst<br/>/docs/ 요청이고 verified 라벨이 없고<br/>5분 300건을 넘는가"}
    CH -- "일치" --> CL["Challenge"]
    CH -- "불일치" --> AL["DefaultAction Allow"]
```

```json
{
  "Name": "web-acl-ai-crawler",
  "Scope": "CLOUDFRONT",
  "DefaultAction": { "Allow": {} },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "web-acl-ai-crawler" },
  "Rules": [
    {
      "Name": "bot-control",
      "Priority": 10,
      "Statement": {
        "ManagedRuleGroupStatement": {
          "VendorName": "AWS",
          "Name": "AWSManagedRulesBotControlRuleSet",
          "ManagedRuleGroupConfigs": [
            { "AWSManagedRulesBotControlRuleSet": { "InspectionLevel": "COMMON" } }
          ],
          "RuleActionOverrides": [
            { "Name": "CategoryAI", "ActionToUse": { "Count": {} } }
          ]
        }
      },
      "OverrideAction": { "None": {} },
      "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "bot-control" }
    },
    {
      "Name": "block-ai-training-crawler",
      "Priority": 20,
      "Statement": {
        "OrStatement": {
          "Statements": [
            { "ByteMatchStatement": { "SearchString": "gptbot", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } },
            { "ByteMatchStatement": { "SearchString": "claudebot", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } },
            { "ByteMatchStatement": { "SearchString": "ccbot", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } }
          ]
        }
      },
      "Action": { "Block": {} },
      "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "block-ai-training-crawler" }
    },
    {
      "Name": "block-spoofed-ai-fetcher",
      "Priority": 30,
      "Statement": {
        "AndStatement": {
          "Statements": [
            {
              "OrStatement": {
                "Statements": [
                  { "ByteMatchStatement": { "SearchString": "oai-searchbot", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } },
                  { "ByteMatchStatement": { "SearchString": "chatgpt-user", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } },
                  { "ByteMatchStatement": { "SearchString": "perplexitybot", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } },
                  { "ByteMatchStatement": { "SearchString": "perplexity-user", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } },
                  { "ByteMatchStatement": { "SearchString": "claude-searchbot", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } },
                  { "ByteMatchStatement": { "SearchString": "claude-user", "FieldToMatch": { "SingleHeader": { "Name": "user-agent" } }, "TextTransformations": [ { "Priority": 0, "Type": "LOWERCASE" } ], "PositionalConstraint": "CONTAINS" } }
                ]
              }
            },
            {
              "NotStatement": {
                "Statement": {
                  "OrStatement": {
                    "Statements": [
                      { "IPSetReferenceStatement": { "ARN": "arn:aws:wafv2:us-east-1:111122223333:global/ipset/ai-fetcher-v4/11111111-2222-3333-4444-555555555555" } },
                      { "IPSetReferenceStatement": { "ARN": "arn:aws:wafv2:us-east-1:111122223333:global/ipset/ai-fetcher-v6/66666666-7777-8888-9999-000000000000" } }
                    ]
                  }
                }
              }
            }
          ]
        }
      },
      "Action": { "Count": {} },
      "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "block-spoofed-ai-fetcher" }
    },
    {
      "Name": "challenge-unverified-burst",
      "Priority": 40,
      "Statement": {
        "RateBasedStatement": {
          "Limit": 300,
          "EvaluationWindowSec": 300,
          "AggregateKeyType": "IP",
          "ScopeDownStatement": {
            "AndStatement": {
              "Statements": [
                { "ByteMatchStatement": { "SearchString": "/docs/", "FieldToMatch": { "UriPath": {} }, "TextTransformations": [ { "Priority": 0, "Type": "NONE" } ], "PositionalConstraint": "STARTS_WITH" } },
                { "NotStatement": { "Statement": { "LabelMatchStatement": { "Scope": "LABEL", "Key": "awswaf:managed:aws:bot-control:bot:verified" } } } }
              ]
            }
          }
        }
      },
      "Action": { "Challenge": {} },
      "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "challenge-unverified-burst" }
    }
  ]
}
```

세 가지를 짚는다.

- `block-spoofed-ai-fetcher`의 액션을 Count로 두었다. 처음 1~2주는 Count로 돌려 로그에서 정상 크롤러가 잘못 걸리는지 보고, 문제가 없으면 Block으로 바꾼다. 판정 흐름 도식의 "처음 1~2주" 분기에 해당한다.
- Challenge 규칙은 라벨 `bot:verified`가 없는 요청만 센다. verified 크롤러가 이 규칙에 걸려 Challenge를 받으면 풀지 못하고 막히기 때문이다. 라벨 매치 규칙은 Bot Control 그룹보다 우선순위 숫자가 커야 라벨을 읽는다.
- IP set은 버전별로 따로 만들어야 한다. IPv4와 IPv6를 한 IP set에 섞을 수 없다. IP set 하나에 넣을 수 있는 주소도 최대 1만 개다. ChatGPT-User 목록이 현재 366개라 여유는 있다.

### IP set을 공개 목록과 맞춘다

각 운영사의 JSON은 수시로 바뀐다. OpenAI의 `chatgpt-user.json`은 이 문서를 쓰기 닷새 전에 갱신된 상태였다. 손으로 복사해 넣으면 몇 주 뒤 정상 크롤러가 위조로 분류된다. 목록을 내려받아 IP set에 반영하는 스크립트를 스케줄러(EventBridge + Lambda, 또는 cron)로 돌린다.

아래 도식은 동기화 한 번의 순서다. 반영 직전의 개수 비교가 마지막 문단에서 말하는 중단 조건 자리다.

```mermaid
sequenceDiagram
    participant S as 스케줄러
    participant P as 운영사 공개 JSON
    participant W as AWS WAF IP set
    S->>P: 소스별 prefixes 요청
    P-->>S: IPv4, IPv6 대역 목록
    S->>S: 합친 개수가 이전보다 급감했는가
    S->>W: get-ip-set
    W-->>S: LockToken
    S->>W: update-ip-set, 주소 통째로 교체
```

```python
#!/usr/bin/env python3
import json, subprocess, sys, urllib.request

SOURCES = {
    "openai-search":   "https://openai.com/searchbot.json",
    "openai-user":     "https://openai.com/chatgpt-user.json",
    "perplexity-bot":  "https://www.perplexity.ai/perplexitybot.json",
    "perplexity-user": "https://www.perplexity.ai/perplexity-user.json",
    "anthropic":       "https://claude.com/crawling/bots.json",
}
IPSETS = {
    "v4": ("ai-fetcher-v4", "11111111-2222-3333-4444-555555555555"),
    "v6": ("ai-fetcher-v6", "66666666-7777-8888-9999-000000000000"),
}

def fetch(url):
    req = urllib.request.Request(url, headers={"User-Agent": "ip-sync/1.0"})
    with urllib.request.urlopen(req, timeout=20) as r:
        return json.load(r)["prefixes"]

def collect():
    v4, v6 = set(), set()
    for url in SOURCES.values():
        for p in fetch(url):
            if "ipv4Prefix" in p:
                v4.add(p["ipv4Prefix"] if "/" in p["ipv4Prefix"] else p["ipv4Prefix"] + "/32")
            elif "ipv6Prefix" in p:
                v6.add(p["ipv6Prefix"])
    return sorted(v4), sorted(v6)

def update(version, addrs):
    name, id_ = IPSETS[version]
    base = ["aws", "wafv2", "--scope", "CLOUDFRONT", "--region", "us-east-1", "--name", name, "--id", id_]
    cur = json.loads(subprocess.check_output(base[:2] + ["get-ip-set"] + base[2:]))
    subprocess.check_call(base[:2] + ["update-ip-set"] + base[2:] +
                          ["--lock-token", cur["LockToken"], "--addresses", *addrs])

if __name__ == "__main__":
    v4, v6 = collect()
    print(f"v4={len(v4)} v6={len(v6)}")
    if "--apply" in sys.argv:
        update("v4", v4)
        if v6:
            update("v6", v6)
```

`--apply` 없이 돌리면 가져온 개수만 출력한다. 작성 시점에 이 모드로 돌려 IPv4 450개, IPv6 0개를 확인했다. `update-ip-set`은 이 환경에 AWS 자격 증명이 없어 실행하지 못했다. 한 가지 주의점이 있다. `update-ip-set`은 주소를 통째로 교체한다. 소스 하나가 일시적으로 빈 목록이나 오류를 돌려주면 그 소스의 대역이 IP set에서 빠진다. 가져온 개수가 이전보다 급격히 줄어들면 반영하지 않고 중단하는 조건을 스크립트에 넣어야 한다.

## Cloudflare

Cloudflare는 verified bot에 카테고리를 붙이고 WAF 커스텀 규칙에서 `cf.verified_bot_category` 필드로 읽는다. 공식 문서에 나온 AI 관련 값은 `AI Crawler`(학습용), `AI Assistant`(사용자 동작으로 움직이는 AI 봇, 예로 Perplexity-User), `AI Search`(예로 OAI-SearchBot)다. 2026-07-01에 분류 체계가 바뀌어 새 검색 크롤러는 `Search`로 분류되고, `AI Search` 값은 기존 규칙 호환을 위해 남아 있다고 문서에 적혀 있다. 카테고리 기반 규칙은 Cloudflare가 분류를 바꾸면 의미가 같이 움직이므로, 규칙을 만든 뒤 Security Events에서 어떤 봇이 걸리는지 주기적으로 확인한다.

학습용 크롤러를 카테고리 대신 UA로 막는 규칙은 이렇게 쓴다.

```text
(http.user_agent contains "GPTBot") or
(http.user_agent contains "ClaudeBot") or
(http.user_agent contains "CCBot")
```

CCBot을 이름으로 넣은 이유가 있다. Cloudflare 문서에서 CommonCrawl은 `Archiver` 카테고리의 예로 나온다. `AI Crawler` 카테고리 하나로 학습용을 막으려 하면 CCBot이 빠진다.

허용할 크롤러의 위조를 막는 규칙은 UA와 출발지 IP를 짝지어서 쓴다. Perplexity 문서가 Cloudflare 설정으로 안내하는 방식과 같다. 각 봇의 대역은 따로 두고 UA를 자기 대역과만 짝지어야 한다. 한 목록에 섞으면 PerplexityBot UA를 단 요청이 Perplexity-User 대역에서 와도 통과한다.

```text
(http.user_agent contains "PerplexityBot" and not ip.src in $perplexitybot) or
(http.user_agent contains "Perplexity-User" and not ip.src in $perplexity_user) or
(http.user_agent contains "OAI-SearchBot" and not ip.src in $openai_search) or
(http.user_agent contains "ChatGPT-User" and not ip.src in $openai_user)
```

액션은 Block이다. 위 목록 변수(`$perplexitybot` 등)는 유료 플랜에서 만들 수 있는 IP 리스트이고, Perplexity 문서는 무료 플랜은 커스텀 리스트가 하나뿐이라 봇별로 나눌 수 없다고 적고 있다. 무료 플랜에서는 대역을 식에 직접 `{192.0.2.0/24 198.51.100.7/32}` 형태로 넣어야 하고, 목록이 바뀔 때마다 규칙을 고쳐야 한다.

반대 방향도 있다. 허용 규칙을 위해 Skip 액션을 쓰는 경우 Perplexity 문서는 "Bot Fight Mode는 WAF 커스텀 규칙으로 건너뛸 수 없다"고 안내한다. Bot Fight Mode를 켜 둔 상태에서 크롤러가 Challenge를 받는 이유를 찾을 때 이 점을 먼저 본다. Cloudflare 설정은 이 환경에서 실행해 보지 못했고 공식 문서 내용만 옮겼다.

## Nginx UA 차단과 IP 검증

CDN이나 WAF가 없는 서버, 혹은 오리진에 한 겹 더 두고 싶을 때는 Nginx에서 같은 판정을 한다. 설정은 로컬 nginx에 올려 UA와 출발지 IP를 바꿔 가며 응답 코드를 확인했다.

```nginx
http {
    # 공개 IP 대역. 위 동기화 스크립트가 만든 "CIDR 1;" 줄을 모은 파일
    geo $remote_addr $in_ai_ranges {
        default 0;
        include /etc/nginx/ai_ips.conf;
    }

    # 학습용: IP 와 상관없이 차단
    map $http_user_agent $ai_training_ua {
        default 0;
        ~*(GPTBot|ClaudeBot|CCBot|Bytespider|Amazonbot|Meta-ExternalAgent) 1;
    }

    # 검색과 페처: 허용하되 공개 대역 밖이면 위조
    map $http_user_agent $ai_fetcher_ua {
        default 0;
        ~*(OAI-SearchBot|ChatGPT-User|Claude-SearchBot|Claude-User|PerplexityBot|Perplexity-User) 1;
    }

    map "$ai_fetcher_ua:$in_ai_ranges" $ai_spoofed {
        default 0;
        "1:0"   1;
    }

    server {
        listen 80;

        location / {
            if ($ai_training_ua) { return 403; }
            if ($ai_spoofed)     { return 403; }
            # ...
        }
    }
}
```

아래 도식은 위 설정에서 변수 세 개가 어떤 순서로 판정에 쓰이는지 보여준다.

```mermaid
flowchart TD
    R["요청"] --> TR{"ai_training_ua"}
    TR -- "1" --> D1["403"]
    TR -- "0" --> FE{"ai_fetcher_ua"}
    FE -- "0" --> OK1["200, 일반 요청"]
    FE -- "1" --> RG{"in_ai_ranges"}
    RG -- "1" --> OK2["200, 공개 대역 안"]
    RG -- "0" --> D2["403, ai_spoofed"]
```

아래 표가 이 경로를 UA와 IP 조합으로 실제 확인한 결과다.

| 요청 | 결과 |
|---|---|
| `GPTBot` UA | 403 |
| `ClaudeBot` UA | 403 |
| `CCBot` UA | 403 |
| `OAI-SearchBot` UA, 공개 대역 밖 IP | 403 |
| `OAI-SearchBot` UA, 대역 안 IP(테스트용으로 `127.0.0.2`를 목록에 추가) | 200 |
| 일반 브라우저 UA | 200 |

`nginx -t`도 통과했다. 이 설정에는 알아 둘 점이 둘 있다.

첫째, `$remote_addr`는 연결된 상대의 IP다. CloudFront나 로드밸런서 뒤에 Nginx가 있으면 모든 요청이 프록시 IP로 보인다. 이때 `geo`는 항상 `0`을 돌려주고 허용 UA가 전부 위조로 분류된다. `set_real_ip_from`과 `real_ip_header X-Forwarded-For`로 실제 클라이언트 IP를 복원한 뒤 `geo`가 그 값을 보게 해야 한다. 복원 대상 프록시 범위를 잘못 열면 `X-Forwarded-For`를 직접 보낸 스크래퍼가 공개 대역 IP를 흉내 낼 수 있다.

둘째, `Bytespider`, `Amazonbot`, `Meta-ExternalAgent`는 이 문서에서 직접 확인하지 않았다. 학습용 UA로 알려진 이름을 예시로 넣은 것이므로 운영 반영 전에 각 운영사 문서에서 현재 UA와 용도를 확인한다.

### UA 차단 응답 코드

학습용 크롤러에 403을 주든, 연결을 끊든(`return 444`) 정직한 크롤러는 같은 결과를 얻는다. 403은 로그에 응답이 남아 분석이 쉽다. 444는 응답을 안 보내서 대역폭은 아끼지만 로그에서 "차단됐는지 장애인지"를 구분하기 어렵다. 이 문서에서는 분석이 쉬운 403을 쓴다.

## 캐시 미스와 오리진 비용

크롤러 트래픽의 비용은 요청 수보다 캐시 적중 패턴에서 나온다. 사람 트래픽은 인기 있는 URL 일부에 몰려서 CDN 캐시 적중률이 높다. 크롤러는 사이트 전체를 순서대로 훑으므로 방문 빈도가 낮은 긴 꼬리 URL을 많이 요청하고, 그 URL은 캐시에 없다.

```mermaid
flowchart LR
    U["사용자 요청<br/>상위 URL에 집중"] --> E["CDN 엣지"]
    X["크롤러 요청<br/>전체 URL 순회, 쿼리스트링 변형"] --> E
    E -- "적중" --> HIT["엣지에서 응답"]
    E -- "미스" --> O["오리진<br/>ALB, 앱, DB"]
    O --> E
```

도식의 크롤러 화살표가 요청 수는 같아도 오리진까지 가는 비율을 높인다는 점이 핵심이다. 미스가 늘면 오리진에서 두 가지 비용이 생긴다.

- 오리진이 AWS 안에 있으면(ALB, EC2, S3) 오리진에서 CloudFront로 나가는 전송료는 붙지 않는다. 그 대신 앱 서버 CPU, DB 쿼리, ALB 처리량이 늘고 오토스케일링으로 인스턴스가 불어난다. 비용은 전송이 아니라 컴퓨트와 DB에서 나온다.
- 오리진이 온프레미스나 다른 클라우드에 있으면 그쪽 사업자가 부과하는 아웃바운드 전송료가 미스 요청 하나하나에 붙는다.

가정을 넣어 크기를 가늠해 본다. 이 숫자는 측정값이 아니라 계산 예다. 크롤러가 하루 200만 요청을 보내고, 평균 응답이 80KB이며, 그중 70%가 미스라고 하자. 미스는 140만 건이고 오리진에서 나가는 데이터는 하루 약 112GB다. 평균으로는 초당 16건이지만 크롤러는 몇 시간에 몰아서 훑는 경우가 많아 피크 초당 요청은 평균의 몇 배가 된다. 오토스케일링 임계값이 사람 트래픽 기준으로 잡혀 있으면 이 피크에서 인스턴스가 늘어난다.

미스율을 낮추는 방법은 크롤러를 막는 것 외에도 있다.

- 캐시 키에서 의미 없는 쿼리스트링을 뺀다. 추적 파라미터(`utm_*`, `ref`)가 붙은 변형 URL마다 미스가 난다. CloudFront 캐시 정책에서 쿼리스트링을 화이트리스트로 지정한다.
- 크롤러가 많이 가져가는 정적 성격의 문서 페이지는 TTL을 길게 둔다.
- 허용한 크롤러에는 `Crawl-delay`를 건다. Anthropic은 `Crawl-delay`를 지원한다고 문서에 적고 있다. Googlebot은 이 지시어를 무시하는 것으로 알려져 있으므로 모든 크롤러에 통하지는 않는다.
- Bot Control은 검사하는 요청 수에 따라 요금이 붙는다. 정적 자원 경로(`/static/*`, 이미지)를 스코프다운으로 제외하면 크롤러가 훑을 때 같이 오르는 검사 비용을 줄인다. 요금은 AWS WAF 요금 페이지에서 현재 기준으로 확인한다.

## 로그 분석

규칙을 넣기 전에 먼저 현재 트래픽을 본다. CloudFront 표준 로그(레거시 형식)를 Athena로, WAF 로그를 Athena나 CloudWatch Logs Insights로 조회하는 예다. SQL은 Trino 문법 파서로 구문을 확인했고(`sqlglot`), Athena에서 직접 실행하지는 못했다. 테이블명(`cloudfront_logs`, `waf_logs`)과 컬럼명은 AWS 문서의 기본 DDL을 따른다.

아래 도식은 이 절의 쿼리가 어떤 로그를 보고 무엇을 판단하게 하는지의 대응이다.

```mermaid
flowchart LR
    CF["CloudFront 표준 로그"] --> Q1["부류별 미스율과 전송량"]
    CF --> Q2["UA를 주장하는 IP 분포"]
    Q2 --> CMP["공개 대역과 대조"]
    WL["WAF 로그"] --> Q3["라벨과 액션 집계"]
    WL --> Q4["Logs Insights<br/>허용 UA의 BLOCK, 시간대별 추이"]
    Q1 --> J1["긴 꼬리 패턴이 실제로 있는가"]
    CMP --> J2["위조 의심 IP가 있는가"]
    Q3 --> J3["verified 봇이 막히고 있지 않은가"]
    Q4 --> J3
```

### 크롤러 부류별 미스율과 전송량

CloudFront 로그의 UA는 URL 인코딩되어 있다(`%20` 등). `url_decode`를 한 번 거치고, 대소문자를 맞추려고 `lower`로 낮춘 뒤 비교한다.

```sql
WITH classified AS (
  SELECT
    CASE
      WHEN regexp_like(ua, 'gptbot|claudebot|ccbot') THEN 'training'
      WHEN regexp_like(ua, 'oai-searchbot|claude-searchbot|perplexitybot') THEN 'search'
      WHEN regexp_like(ua, 'chatgpt-user|claude-user|perplexity-user') THEN 'user_fetch'
      WHEN regexp_like(ua, 'googlebot|bingbot') THEN 'search_engine'
      ELSE 'other'
    END AS bot_class,
    x_edge_result_type,
    sc_bytes
  FROM (
    SELECT lower(url_decode(cs_user_agent)) AS ua, x_edge_result_type, sc_bytes
    FROM cloudfront_logs
    WHERE "date" BETWEEN DATE '2026-12-01' AND DATE '2026-12-07'
  )
)
SELECT
  bot_class,
  count(*) AS requests,
  round(100.0 * count_if(x_edge_result_type = 'Miss') / count(*), 1) AS miss_pct,
  round(sum(sc_bytes) / 1e9, 2) AS gb_sent
FROM classified
GROUP BY 1
ORDER BY requests DESC;
```

`other` 행의 `miss_pct`와 나머지 행을 비교하면 크롤러가 평균보다 미스를 얼마나 더 내는지 본다. 크롤러 행의 `miss_pct`가 `other`보다 눈에 띄게 높으면 위 도식의 긴 꼬리 패턴이 실제로 일어나고 있는 것이다.

### UA를 주장하는 IP 분포

UA 주장과 IP의 짝을 뽑아 공개 대역과 대조한다. Athena에서 CIDR 포함 여부를 SQL로 직접 판정하기보다 상위 IP만 추려 스크립트로 확인하는 편이 간단하다.

```sql
SELECT
  regexp_extract(lower(url_decode(cs_user_agent)), '(gptbot|claudebot|ccbot|oai-searchbot|perplexitybot)', 1) AS claimed,
  c_ip,
  count(*) AS requests
FROM cloudfront_logs
WHERE "date" = DATE '2026-12-08'
  AND regexp_like(lower(url_decode(cs_user_agent)), 'gptbot|claudebot|ccbot|oai-searchbot|perplexitybot')
GROUP BY 1, 2
ORDER BY requests DESC
LIMIT 200;
```

결과를 `claimed,ip,requests` CSV(UA 열을 그대로 넣어도 된다)로 내려받아 공개 대역과 대조한다.

```python
import csv, ipaddress, json, sys

RANGES = {
    "oai-searchbot": ["searchbot.json"],
    "chatgpt-user":  ["chatgpt-user.json"],
    "gptbot":        ["gptbot.json"],
    "perplexitybot": ["perplexitybot.json"],
    "claudebot":     ["anthropic.json"],
    "ccbot":         ["ccbot.json"],
}

def load(files):
    nets = []
    for f in files:
        for p in json.load(open(f))["prefixes"]:
            nets.append(ipaddress.ip_network(p.get("ipv4Prefix") or p["ipv6Prefix"]))
    return nets

nets = {k: load(v) for k, v in RANGES.items()}

for ua, ip, n in csv.reader(open(sys.argv[1])):
    claimed = next((k for k in nets if k in ua.lower()), None)
    if not claimed:
        continue
    ok = any(ipaddress.ip_address(ip) in net for net in nets[claimed])
    print(f"{claimed:14} {ip:16} {n:>6}  {'범위 안' if ok else '범위 밖, 위조 의심'}")
```

임의로 만든 입력으로 돌려 본 결과다.

```text
gptbot         132.196.86.77      1200  범위 안
gptbot         45.13.2.9           830  범위 밖, 위조 의심
oai-searchbot  104.210.140.130      44  범위 안
ccbot          203.0.113.5        5000  범위 밖, 위조 의심
```

위조 의심 IP가 나와도 바로 IP 차단으로 가지 않고, 같은 IP가 UA를 바꿔 가며 요청하는지, 요청 경로가 크롤링 패턴인지 먼저 본다.

위조 의심 IP가 나온 뒤의 판단 순서는 아래 도식과 같다.

```mermaid
flowchart TD
    S["범위 밖, 위조 의심 IP"] --> U{"같은 IP가 UA를 바꿔 가며 요청하는가"}
    U -- "그렇다" --> P{"요청 경로가 크롤링 패턴인가"}
    U -- "아니다" --> W["Count로 두고 관찰"]
    P -- "그렇다" --> B["IP 차단 검토"]
    P -- "아니다" --> W
```

### WAF 로그에서 라벨과 액션 집계

WAF 로그가 S3에 쌓이고 Athena 테이블이 AWS 문서의 파티션 프로젝션 DDL(파티션 컬럼 `day`)로 만들어져 있다고 가정한다.

```sql
SELECT
  coalesce(element_at(filter(labels, l -> starts_with(l.name, 'awswaf:managed:aws:bot-control:bot:name:')), 1).name, '(name 라벨 없음)') AS bot_label,
  element_at(filter(labels, l -> l.name = 'awswaf:managed:aws:bot-control:bot:verified'), 1) IS NOT NULL AS verified,
  action,
  count(*) AS requests
FROM waf_logs
WHERE day >= '2026/12/02' AND day <= '2026/12/08'
GROUP BY 1, 2, 3
ORDER BY requests DESC
LIMIT 30;
```

어떤 봇 이름 라벨이 실제로 붙는지, `verified`가 `true`인 봇이 `BLOCK` 당하고 있지는 않은지가 이 쿼리의 목적이다. `labels` 배열이 비어 있어도 `element_at`은 오류 없이 `NULL`을 돌려준다. `labels[1]`처럼 인덱스로 직접 접근하면 빈 배열에서 쿼리가 실패한다.

### CloudWatch Logs Insights

WAF 로그를 CloudWatch Logs로 보내는 경우다. 로그 그룹 이름은 `aws-waf-logs-`로 시작해야 한다. 첫 쿼리는 허용하려던 UA가 차단되고 있는지 본다.

```text
fields @timestamp, action, terminatingRuleId, httpRequest.clientIp
| parse @message /"name":"[Uu]ser-[Aa]gent","value":"(?<ua>[^"]*)"/
| filter ua like /(?i)oai-searchbot|chatgpt-user|perplexity|claude-searchbot|claude-user/
| stats count(*) as requests by ua, action, terminatingRuleId
| sort requests desc
| limit 30
```

`action`이 `BLOCK`이고 `terminatingRuleId`가 UA 위조 규칙이 아니라 학습용 차단 규칙(`block-ai-training-crawler`)이거나 Bot Control 규칙으로 찍혀 있으면, 허용하려던 부류를 다른 규칙이 막고 있다는 뜻이다. 사례 절에서 만든 `gpt|claude|perplexity` 같은 넓은 정규식 규칙이 이 방식으로 드러난다.

둘째 쿼리는 시간대별 차단 추이를 본다. 규칙을 켠 시점에 `BLOCK`이 갑자기 늘면 의도한 크롤러인지 UA별로 확인한다.

```text
filter action = "BLOCK"
| stats count(*) as blocked by bin(1h), terminatingRuleId
| sort bin(1h) desc
```

WAF 로그의 `ua`를 추출하는 정규식은 로그가 한 줄 JSON이라는 전제로 쓴다. 이 환경에서 실제 CloudWatch에 올려 보지는 못했고, WAF가 남기는 형식과 같은 한 줄 JSON을 만들어 파이썬 정규식으로 추출만 확인했다.

## 정책 선택

정책은 사이트가 AI 서비스에서 어떻게 보이길 원하는지에 따라 정한다.

| 사이트 성격 | 학습용 | 검색 색인 | 사용자 요청 페처 |
|---|---|---|---|
| 공개 기술 블로그, 문서 사이트 | 선택(차단하거나 허용) | 허용 | 허용 |
| 유료 콘텐츠, 구독 기사 | 차단 | 서비스별로 결정 | 서비스별로 결정 |
| 내부용 도구, 로그인 뒤 서비스 | 차단 | 차단 | 차단 |
| 전자상거래 상품 페이지 | 차단 | 허용 | 허용 |

허용으로 두는 부류에는 IP 검증을 같이 건다. 이 표에서 "서비스별로 결정"은 검색 색인과 페처를 막으면 AI 서비스 안에서 사이트 노출이 사라진다는 대가를 받아들일지의 문제다.

## 확인한 범위

직접 실행해 확인한 것:

- robots.txt 그룹 상속 동작(`urllib.robotparser`)
- Nginx 설정 문법(`nginx -t`)과 UA·출발지 IP 조합별 응답 코드(`127.0.0.2` 소스 IP 사용)
- `gpt|claude|perplexity` 정규식이 `ChatGPT-User`, `Perplexity-User`, 무관한 `MyGPTReader`를 모두 403으로 막는 동작
- Googlebot과 CCBot의 FCrDNS 성공, 위조 IP의 실패
- OpenAI·Anthropic·Perplexity 공개 대역의 PTR 조회(PTR 없음 또는 클라우드 기본 호스트명)
- 공개 IP 목록 JSON 다운로드와 IP set 반영 스크립트의 조회 단계(v4 450개)
- 위조 의심 IP 대조 스크립트
- WAF Web ACL JSON의 파라미터 스키마(AWS CLI 클라이언트 검증)
- Athena SQL 3개의 Trino 구문 파싱

공식 문서로만 확인한 것:

- 각 운영사의 UA 토큰과 용도, robots.txt 준수 여부(OpenAI, Anthropic, Perplexity, Common Crawl 문서)
- Bot Control의 `CategoryAI` 기본 액션과 라벨 이름, verified 판정 방식
- Cloudflare의 `cf.verified_bot_category` 값과 2026-07-01 분류 체계 변경, Bot Fight Mode를 Skip으로 건너뛸 수 없다는 점

실행하지 못한 것:

- AWS WAF 배포와 `update-ip-set`, 실제 라벨 부여(OAI-SearchBot이 `bot:verified`로 찍히는지 포함)
- Cloudflare 규칙 동작
- Athena와 CloudWatch Logs Insights에서의 쿼리 실행
- 위 계산 예의 미스율과 응답 크기는 가정값이다

참고한 문서: [OpenAI 크롤러](https://platform.openai.com/docs/bots), [Anthropic 크롤러](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), [Perplexity 크롤러](https://docs.perplexity.ai/guides/bots), [CCBot](https://commoncrawl.org/ccbot), [AWS WAF Bot Control 규칙 목록](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-bot.html), [Cloudflare 검증된 봇 카테고리](https://developers.cloudflare.com/bots/concepts/bot/verified-bots/categories/).
