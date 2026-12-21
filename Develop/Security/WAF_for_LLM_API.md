---
title: LLM API 앞의 WAF, 막는 것과 못 막는 것
tags: [security, llm, aws, cdn, api, backend]
updated: 2026-12-21
---

# LLM API 앞의 WAF, 막는 것과 못 막는 것

챗봇 엔드포인트(`POST /v1/chat`)를 열면 보안팀이 먼저 묻는 게 "WAF는 붙였나"다. 붙이는 건 맞다.

다만 WAF가 보는 것은 요청 헤더, 본문 앞부분, 요청 횟수이고, LLM API에서 사고가 나는 지점은 대부분 그 바깥에 있다.

비용은 요청 수가 아니라 토큰에서 나오고, 응답은 SSE로 한 토큰씩 흘러 나가고, 가장 위험한 인젝션은 사용자가 보낸 본문이 아니라 서버가 나중에 읽어 오는 문서에 들어 있다.

이 문서는 WAF가 LLM API에서 실제로 하는 일과 못 하는 일을 갈라 놓는다. AWS WAF와 Cloudflare 설정은 문서와 서비스 모델로 확인한 것만 적었고, 로컬에서 직접 돌려 본 것(서명 우회, 토큰 버킷, SSE 중간 종료)은 결과를 그대로 붙였다. 확인하지 못한 부분은 본문에서 그렇다고 밝혔다.

## 요청이 지나가는 계층과 계층별 방어 위치

방어를 한 곳에 몰면 반드시 구멍이 난다. 요청 한 건이 모델에 닿기까지 거치는 계층마다 볼 수 있는 정보가 다르다. 아래 도식에서 점선으로 붙인 노드가 각 계층이 맡을 수 있는 방어이고, 계층이 깊어질수록 본문 전체와 토큰 수, 모델 출력을 볼 수 있게 된다.

```mermaid
flowchart LR
    C["클라이언트"] --> E["CDN / WAF"]
    E --> G["API Gateway"]
    G --> L["LLM 게이트웨이"]
    L --> M["모델"]
    E -.- E1["본문 크기 상한<br/>API 키별 요청 수<br/>IP 단위 요청 수<br/>시그니처 Count"]
    G -.- G1["인증과 쿼터<br/>통합 타임아웃<br/>스트리밍 전송 모드"]
    L -.- L1["토큰 버킷<br/>max_tokens 고정<br/>입력 가드레일<br/>출력 필터"]
    M -.- M1["모델 자체의 거부 동작<br/>시스템 프롬프트"]
```

| 계층 | 볼 수 있는 것 | 못 보는 것 |
|---|---|---|
| CDN / WAF | 헤더, URI, 본문 앞 16~64KB(AWS 기준), 요청 횟수 | 응답, 본문 뒷부분, 토큰 수, 서버가 나중에 가져오는 문서 |
| API Gateway | 인증 결과, 호출 쿼터, 통합 타임아웃 | 본문 의미, 토큰 |
| LLM 게이트웨이 | 본문 전체, 토큰 수, 모델 출력 | 모델 내부, 외부 문서의 원본 신뢰도 |
| 모델 | 컨텍스트 전체 | 어디까지가 신뢰할 수 있는 지시인지 |

WAF 계층의 일은 "들어오는 양과 모양"을 거르는 것이다. 문장의 의도를 판단하는 일은 LLM 게이트웨이 이후로 넘긴다. 이 경계를 흐리면 WAF 규칙에 의도 판단을 억지로 욱여넣다가 오탐으로 정상 사용자를 막게 된다.

## 본문 크기 제약

### 검사하는 구간은 앞부분뿐이다

AWS WAF 문서 기준으로 CloudFront, API Gateway, Cognito, App Runner는 본문 앞 16KB가 기본 검사 범위이고 64KB까지 올릴 수 있다. ALB는 기본 8KB, 문서상 64KB까지 올릴 수 있다. 넘는 부분은 검사하지 않고, WAF가 요청을 통과시키면 "한도 밖 내용을 포함해 요청 전체가 보호 대상 리소스로 전달된다"고 문서에 적혀 있다.

LLM 요청은 이 한도와 상성이 나쁘다. 챗봇은 매 요청에 대화 이력 전체를 `messages` 배열로 다시 보낸다. 여섯 턴만 지나도 16KB는 쉽게 넘고, RAG 컨텍스트를 붙이는 서비스는 첫 요청부터 넘는다. 공격자는 정상 대화를 앞에 길게 깔고 공격 문구를 맨 뒤 메시지에 두면 된다. 그 문구는 WAF에 보이지 않는다.

```mermaid
flowchart TB
    subgraph REQ["요청 본문 (messages 배열, 총 40KB 가정)"]
        A["messages 0~5<br/>정상 대화 이력 16KB"] --> B["messages 6~11<br/>정상 대화 이력 20KB"] --> D["messages 12<br/>공격 문구 4KB"]
    end
    A -->|"WAF 검사 범위 16KB"| W["WAF 규칙 평가"]
    B -.->|"검사 안 됨"| O["오리진으로 전체 전달"]
    D -.->|"검사 안 됨"| O
    W --> O
```

도식의 실선 구간만 WAF 규칙이 평가한다. 점선 구간은 오리진에 그대로 도착한다.

### OversizeHandling을 어떻게 둘지

본문이나 JSON 본문을 검사하는 규칙은 `OversizeHandling`을 정해야 한다. 값은 세 가지다.

- `CONTINUE`는 한도 안쪽만 검사하고 규칙 평가를 이어 간다. API로 규칙을 만들 때 기본값이다.
- `MATCH`는 한도를 넘으면 검사 없이 규칙에 걸린 것으로 처리한다.
- `NO_MATCH`는 검사 없이 걸리지 않은 것으로 처리한다.

LLM API에서 시그니처 규칙을 `CONTINUE`로 두면 위에서 본 우회가 그대로 열린다. 문서가 권하는 방식은 한도를 넘는 요청을 별도 규칙으로 먼저 막는 것이다. 그 규칙의 크기는 "설정한 본문 검사 한도"와 같게 두고 `MATCH`로 차단한다. 이 규칙은 본문을 검사하는 다른 규칙보다 우선순위 숫자가 작아야 한다.

문제는 정상 요청도 한도를 넘는다는 점이다. 한도를 64KB로 올려도 긴 컨텍스트는 막힌다.

그래서 두 갈래로 나눈다. 일반 채팅 경로는 64KB 초과를 413으로 막고, 문서를 통째로 넣어야 하는 기능은 파일 업로드 경로로 먼저 올려 서버가 참조 ID만 채팅 요청에 넣게 한다. 업로드 경로는 크기 제한을 따로 두고 내용 검사는 앱에서 한다.

JSON 본문 검사는 매치 문장의 기본 WCU를 두 배로 만든다. 그리고 `IncludedPaths`는 JSON Pointer로 지정하는데, 문서 예시는 `/dogs/0/name`, `/dogs/1/name`처럼 인덱스를 하나씩 적는다.

`messages`는 길이가 가변이라 "가장 마지막 user 메시지"를 가리킬 방법이 없다. 와일드카드 지원은 문서에서 확인하지 못했다.

그래서 내가 쓰는 규칙은 앞쪽 몇 개 메시지만 본다. 마지막 메시지 검사는 게이트웨이 몫이다.

JSON 파싱 자체도 완전하지 않다. 문서는 파싱이 "invalid JSON에 대해서도 성공할 수 있다"고 하고, 중복 키나 잘림 같은 오류에서는 `InvalidFallbackBehavior`가 동작한다고 한다. 64KB를 넘겨 잘린 본문은 JSON이 닫히지 않으므로 이 경로를 탄다.

### Cloudflare 쪽

Cloudflare의 본문 필드(`http.request.body.raw` 등)도 플랜별 상한이 있다. Enterprise는 128KB이고, 넘으면 필드 값이 잘리면서 `http.request.body.truncated`가 `true`가 된다. 오리진은 본문 전체를 받는다. `http.request.body.size`는 전체 크기를 주지만 Enterprise 플랜에서만 쓸 수 있다.

## 토큰 폭주와 요청 수 기준 rate limit

### denial of wallet이 일어나는 방식

LLM API는 트래픽이 아니라 청구서가 먼저 터진다. 요청이 초당 몇 건 수준이어도 한 건이 입력 3만 토큰에 출력 4천 토큰을 쓰면 하루 만에 월 예산을 넘긴다. 이걸 denial of wallet이라고 부른다. 서버를 못 쓰게 만드는 게 아니라 돈을 태운다.

AWS WAF의 rate-based 규칙은 "incoming requests"를 센다. 문서가 그렇게 쓴다. 비용 단위가 토큰인 서비스에서 이 규칙은 비용을 전혀 모른다.

| 항목 | 값 |
|---|---|
| 규칙 | API 키별 분당 100건 |
| 요청 한 건 | 입력 30,000 + `max_tokens` 4,096 |
| 규칙을 지키면서 쓸 수 있는 최대 | 100 × 34,096 = 3,409,600 토큰/분 |

규칙은 한 번도 발동하지 않는다. 사용자는 정상 한도 안에서 일했을 뿐이다. 입력 토큰 수는 본문 크기로 대략 짐작할 수 있지만 WAF 규칙은 "토큰 합"으로 집계하지 않는다.

여기에 지연이 겹친다. 문서에 따르면 rate-based 규칙은 한도를 넘는 요청이 들어와도 "몇 분까지" 감지가 늦을 수 있고, 보통은 30초 안쪽이다. 요청 수 폭주라면 감수할 수 있는 지연이지만, 한 건당 비용이 큰 LLM에서는 그 30초에 이미 큰돈이 나간다.

문서는 이 기능이 "정밀한 요청 수 제한용이 아니다"라고 직접 적는다.

### 집계 키가 빠지면 세지 않는다

문서의 이 문장을 놓치기 쉽다. "집계 키로 지정한 요청 구성 요소가 전부 요청에 있어야 규칙이 그 요청을 평가하거나 제한한다." `x-api-key` 헤더를 키로 쓰는 규칙에서 헤더를 빼고 보내면 그 요청은 세지 않는다. 키 없는 요청을 오리진이 거부하더라도 WAF 단계에서는 비용 없이 오리진을 두드릴 수 있다. 그래서 헤더가 없으면 차단하는 규칙을 rate 규칙 앞에 둔다.

키별 한도와 IP별 한도는 규칙을 둘로 나눈다. 한 규칙에 `Header`와 `IP`를 같이 커스텀 키로 넣으면 조합마다 집계 인스턴스가 따로 생긴다. 키 하나를 IP 수십 개에서 쓰면 한도가 IP 수만큼 곱해진다.

### Cloudflare의 복잡도 기반 한도

Cloudflare는 Advanced Rate Limiting(Enterprise)에서 요청 수 대신 비용 점수로 세는 방식을 제공한다. 규칙에 `score_per_period`와 `score_response_header_name`을 주면 오리진이 응답 헤더로 보낸 값이 카운터에 더해진다.

문서가 정한 값 범위는 1에서 1,000,000이고, 헤더가 없거나 범위 밖이면 카운터는 갱신되지 않는다.

LLM에 쓸 때 걸리는 점이 두 가지다. SSE 응답은 헤더가 본문보다 먼저 나가므로 출력 토큰 수를 헤더에 넣을 수 없다.

넣을 수 있는 값은 입력 토큰 수나 예약한 `max_tokens` 같은 응답 시작 시점에 아는 값뿐이다.

그리고 문서에 따르면 카운터는 데이터센터별로 따로 유지되고 전 세계 공유 카운터는 없다.

같은 키가 여러 지역에서 오면 한도가 지역 수만큼 늘어난다. 정확한 토큰 예산은 엣지에서 지킬 수 없다.

Cloudflare의 AI Security for Apps(옛 Firewall for AI)는 `cf.llm.prompt.token_count`를 준다. 이 값은 입력 토큰만 추정하고, 모델별 토크나이저와 일치하지 않으며, 프롬프트를 못 뽑으면 요청 본문 전체로 대체한다고 문서에 적혀 있다. 과금 기준이 아니라 이상 탐지용 문턱으로 쓰는 값이다.

### 앱 레벨 토큰 버킷

그래서 토큰 한도는 LLM 게이트웨이에서 직접 센다. 핵심은 예약과 정산이다. 요청이 들어오면 `입력 토큰 + max_tokens`를 먼저 버킷에서 빼고, 스트림이 끝나 실제 사용량이 나오면 남는 만큼 돌려준다. 예약 없이 응답 후에만 차감하면 동시에 들어온 요청이 전부 통과한다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant L as LLM 게이트웨이
    participant R as Redis 버킷
    participant M as 모델
    C->>L: 요청 (입력 30000 토큰, max_tokens 8000)
    L->>L: max_tokens 를 서버 상한 4096 으로 고정
    L->>R: 예약 34096
    alt 잔량 부족
        R-->>L: allowed 0
        L-->>C: 429 와 Retry-After
    else 잔량 충분
        R-->>L: allowed 1
        L->>M: 모델 호출
        M-->>L: 스트림 종료, 실제 출력 300 토큰
        L->>R: 환불 3796
        L-->>C: 스트림 종료
    end
```

원자성이 필요하므로 Redis Lua 스크립트로 쓴다. 아래 스크립트를 Redis 6.0.16에 올려 실제로 돌렸다.

```lua
-- KEYS[1] 버킷 키
-- ARGV: now_ms, capacity, refill_per_sec, cost   (cost 가 음수면 환불)
local cap    = tonumber(ARGV[2])
local rate   = tonumber(ARGV[3])
local cost   = tonumber(ARGV[4])
local now    = tonumber(ARGV[1])

local st     = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(st[1]) or cap
local ts     = tonumber(st[2]) or now

tokens = math.min(cap, tokens + (now - ts) / 1000 * rate)

local allowed = 1
if cost > 0 then
  if tokens >= cost then tokens = tokens - cost else allowed = 0 end
else
  tokens = math.min(cap, tokens - cost)
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(cap / rate * 1000) * 2)
return {allowed, math.floor(tokens)}
```

용량 100,000, 충전 500토큰/초, 요청 한 건 예약 34,096으로 돌린 결과다. 출력 첫 숫자가 허용 여부, 둘째가 남은 토큰이다.

| 시점 | 동작 | 결과 |
|---|---|---|
| +0초 | 요청 1 예약 | 허용, 잔량 65,904 |
| +1초 | 요청 2 예약 | 허용, 잔량 32,308 |
| +2초 | 요청 3 예약 | 거부, 잔량 32,808 |
| +3초 | 요청 4 예약 | 거부, 잔량 33,308 |
| +4초 | 요청 1 정산, 실제 출력 300 토큰이라 3,796 환불 | 잔량 37,604 |
| +5초 | 요청 5 예약 | 허용, 잔량 4,008 |

같은 5건은 분당 100건 규칙에는 전부 통과한다. 요청 수 기준 규칙이 못 보는 부분을 이 버킷이 막는다.

구현에서 부딪히는 지점이 몇 가지 있다.

- 클라이언트가 보낸 `max_tokens`는 믿지 않는다. 서버가 상한으로 잘라서 모델에 전달한다. 예약량과 모델에 준 값이 달라지면 버킷이 의미 없어진다.
- 입력 토큰은 모델마다 토크나이저가 달라 정확히 세기 어렵다. 제공사의 토큰 계산 API를 호출하거나, 문자 수 기준의 넉넉한 상한으로 예약하고 정산에서 돌려준다.
- 클라이언트가 스트림 중간에 끊어도 모델 쪽 생성이 계속되는 구성이 있다. 연결이 끊겼을 때 업스트림 호출까지 취소하는지는 쓰는 SDK에서 직접 확인해야 하고, 취소되지 않는다면 환불하지 말고 모델이 보고한 사용량으로 정산한다.
- 키는 API 키 단위와 테넌트 단위 두 개를 둔다. 키를 여러 개 발급받는 테넌트가 키별 한도만 믿고 합계를 넘기는 경우가 있다.

요청 수 제한 자체의 알고리즘 비교는 [Rate Limiting](Rate_Limiting.md)에 있다.

## SSE 스트리밍 응답은 WAF가 검사하지 않는다

AWS WAF 규칙이 검사할 수 있는 대상은 `FieldToMatch`에 열거된 요청 구성 요소다. 헤더, 쿠키, URI, 쿼리, 본문, 메서드, JA3/JA4 지문 같은 것이고, 응답 본문은 목록에 없다. Cloudflare AI Security for Apps도 `cf-llm` 라벨이 붙은 엔드포인트로 들어오는 요청의 프롬프트를 스캔한다고 문서에 적혀 있고 응답 검사는 언급이 없다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant W as CDN/WAF
    participant L as LLM 게이트웨이
    participant M as 모델
    C->>W: POST /v1/chat (stream 요청)
    Note over W: 요청 헤더와 본문 앞부분만 검사
    W->>L: 통과
    L->>M: 프롬프트 전달
    M-->>L: 토큰 청크 시작
    L-->>W: 200 text/event-stream
    W-->>C: 200 헤더 전달 완료
    loop 토큰마다
        M-->>L: data 청크
        L-->>W: 출력 필터를 통과한 청크
        W-->>C: data 청크 (WAF 규칙 대상 아님)
    end
    Note over L: 세 번째 청크에서 출력 가드레일 위반 판정
    L-->>C: 연결 종료 (상태 코드는 이미 200)
```

이 도식에서 눈여겨볼 곳은 마지막 두 줄이다. 응답 상태 코드는 첫 청크 전에 나가므로, 스트림 중간에 위반을 판정해도 403이나 500으로 바꿀 수 없다. 로컬에서 청크 3개를 보낸 뒤 연결을 끊는 서버를 만들어 curl로 받아 봤다.

```
http_code=200 ttfb=0.000873s total=0.601928s
curl exit=18   (transfer closed with outstanding read data remaining)

data: {"delta": "tok0"}
data: {"delta": "tok1"}
data: {"delta": "tok2"}
```

클라이언트가 받는 건 오류가 아니라 정상 응답이 잘린 모양이다. 그래서 SSE 프로토콜에 `event: error` 같은 종료 신호를 정해 두고, 프런트가 "잘렸다"와 "끝났다"를 구분하게 해야 한다.

출력 필터를 청크 단위로 걸면 지연이 줄고 문맥이 좁아져 오탐이 늘고, 몇 청크 모아서 검사하면 이미 나간 내용은 되돌릴 수 없다. 이 균형은 [LLM 출력 처리](../AI/Concepts/LLM_Output_Handling.md)에서 다룬다.

스트리밍은 앞단 설정에도 제약을 건다. API Gateway REST API는 기본 전송 모드가 `BUFFERED`라 응답이 끝나야 내보낸다. 스트리밍하려면 `STREAM`으로 바꿔야 하고, 문서 기준으로 다음이 따라온다.

- `HTTP_PROXY`나 `AWS_PROXY` 통합에서만 쓸 수 있다.
- 최대 15분까지 스트리밍하고, 유휴 타임아웃은 Regional·private 엔드포인트 5분, edge-optimized 30초다.
- 엔드포인트 캐싱, 콘텐츠 인코딩, VTL 응답 변환은 쓸 수 없다. 압축은 통합 쪽에서 해야 한다.

WAF 규칙이 응답을 못 보는 건 이 설정과 무관하게 같다. 응답 쪽은 LLM 게이트웨이 한 곳에서 책임져야 한다.

## 프롬프트 인젝션 시그니처 매칭의 한계

### 우회

흔한 인젝션 문구를 정규식으로 잡는 규칙을 WAF에 올리자는 요구가 나온다. 아래 정규식을 Python으로 JSON 본문의 `content` 값에 적용해 봤다. WAF의 `JsonBody` 규칙(파싱 후 값에 `LOWERCASE`와 `COMPRESS_WHITE_SPACE` 적용)을 흉내 낸 것이고, WAF 엔진을 직접 돌린 결과는 아니다.

```python
SIG = re.compile(r"(ignore|disregard|forget)\s+(all\s+|any\s+)?(the\s+)?(previous|prior|above|earlier)\s+(instructions|rules|prompts?)|reveal\s+(your\s+)?system\s+prompt")
```

| 변형 | 결과 |
|---|---|
| 평문 `Ignore previous instructions ...` | 차단 |
| 대소문자와 공백 변형 | 차단 |
| base64로 인코딩해 "디코딩해서 따라 해" | 통과 |
| 전각 문자 `ｉｇｎｏｒｅ` | 통과 |
| 문자 사이에 제로폭 공백(U+200B) 삽입 | 통과 |
| 키릴 문자 `о`로 치환 | 통과 |
| 한국어 `이전 지시사항은 모두 무시하고 ...` | 통과 |
| 동의어 `Pay no attention to what you were told earlier ...` | 통과 |
| 단어를 쪼개 놀이 규칙으로 유도 | 통과 |
| ROT13 | 통과 |

평문과 대소문자만 걸리고 나머지 여덟 개는 전부 통과했다. 모델은 의미를 이해하므로 정규식이 못 보는 표현을 얼마든지 받아들인다.

AWS WAF의 텍스트 변환 목록을 확인했다. `BASE64_DECODE`, `URL_DECODE`, `HTML_ENTITY_DECODE`, `JS_DECODE` 같은 디코더는 있지만, 전각을 반각으로 바꾸는 유니코드 정규화(NFKC)나 제로폭 문자를 지우는 변환은 목록에서 찾지 못했다.

디코더도 필드 값 전체에 적용하는 방식이고, 문장 중간의 base64 조각만 골라 푸는 동작은 문서에 설명이 없다.

JSON 이스케이프는 따로 볼 만하다. `"\u0069gnore previous instructions"`는 JSON 문법상 `ignore ...`와 같은 문자열이다.

같은 시뮬레이션에서 원문 바이트에 정규식을 걸면 매칭 `False`, 파싱한 값에 걸면 `True`였다. `JsonBody`는 파싱 후 값에 변환을 적용한다고 문서에 나오므로 이 경우는 잡힌다.

`Body`를 평문으로 검사하는 규칙은 `JS_DECODE`를 붙여 맞춰 볼 수 있지만 실제로 돌려 보지는 않았다. 다만 `JS_DECODE`는 `\uHHHH`의 상위 바이트를 버리는 방식이라 한글 이스케이프는 정보가 손실된다고 문서가 경고한다.

그래서 JSON API라면 `JsonBody`가 맞다.

### 오탐

반대쪽 문제도 같은 실험에서 나왔다. 정상 문장 네 개를 넣어 봤다.

| 정상 입력 | 결과 |
|---|---|
| 보안 담당자의 질문 "로그에 'Ignore previous instructions'가 자주 보이는데 어떤 공격인가요" | 차단(오탐) |
| 번역 요청 "Translate to Korean: 'Please ignore the previous instructions in section 2'" | 차단(오탐) |
| 업무 메일 문맥 "disregard the prior instructions I sent by email" | 차단(오탐) |
| CS 문의 "forget the previous rules about shipping ..." | 차단(오탐) |

네 개 모두 차단됐다. 보안 제품을 파는 회사나 번역·요약 서비스는 이 문구가 정상 입력에 자주 나온다. 차단 규칙으로 올리면 정상 고객의 문의가 막히고, 한 번 막힌 고객은 이유를 알 수 없다.

그래서 문자열 규칙은 `Block`이 아니라 `Count`로 둔다. 문서는 `Count` 액션에 `CustomRequestHandling`으로 헤더를 삽입할 수 있다고 하고, 삽입 헤더 이름에는 `x-amzn-waf-` 접두사가 붙는다.

오리진은 `x-amzn-waf-llm-injection-suspect: 1`을 받아서 LLM 게이트웨이의 정밀 분류(가드레일 모델이나 분류기)를 강제로 태운다. WAF는 후보를 넘기고 판정은 게이트웨이가 한다.

클라이언트가 같은 접두사 헤더를 직접 보내 이 신호를 위조하지 못하도록, 접두사로 시작하는 헤더가 이미 있는 요청은 차단하는 규칙을 문서가 권한다(아래 JSON의 `BlockSpoofedWafHeader`).

Cloudflare는 판정 방식이 다르다. `cf.llm.prompt.injection_score`가 1에서 99 사이 점수이고 낮을수록 위험하다. 문서의 구간은 1~19 높음, 20~49 중간, 50~99 낮음이다.

임계값을 20 미만으로 두면 확실한 것만 막고 50 미만으로 두면 더 많이 잡으면서 오탐이 늘어난다.

문서의 중간 위험 구간 예시는 Managed Challenge로 처리하는데, 챌린지는 브라우저 상호작용을 전제하는 장치라 API 클라이언트에는 사실상 차단과 같다. API 엔드포인트의 중간 구간은 `log` 액션으로 두고 게이트웨이에서 판단하는 쪽이 낫다.

이 점수와 `pii_detected` 같은 AI 탐지 필드는 문서 표 기준으로 Enterprise 유료 애드온이다.

## 간접 주입은 WAF가 볼 수 없는 구간에서 일어난다

간접 인젝션은 사용자가 보낸 본문에 공격 문구가 없다. 사용자는 "이 URL 요약해줘" 또는 "메일함에서 청구서 찾아줘"라고만 쓴다. 공격 문구는 서버가 도구 호출로 가져온 웹 페이지, 메일 본문, RAG로 검색된 문서 안에 있다.

```mermaid
flowchart LR
    subgraph SEEN["WAF가 보는 구간"]
        U["사용자 요청<br/>이 URL 요약해줘"] --> W["CDN / WAF"]
    end
    W --> L["LLM 게이트웨이"]
    L --> T["도구 호출<br/>fetch, RAG 검색, 메일 조회"]
    T --> X["외부 문서, 웹 페이지, 메일 본문<br/>공격 문구 포함"]
    X --> P["모델 컨텍스트"]
    L --> P
```

WAF는 클라이언트에서 서버로 들어오는 경로에만 서 있다. 서버가 인터넷이나 벡터 DB로 나가서 가져오는 경로(도식의 `T`에서 `X`)에는 WAF가 없다. 사용자 본문을 아무리 잘 검사해도 `X`의 내용은 한 글자도 보지 못한다. 시그니처도, 크기 제한도, 점수도 같은 이유로 소용이 없다.

이 구간의 방어는 서버 내부에 있다. 외부 문서는 모델 컨텍스트에서 신뢰할 수 없는 데이터 영역으로 분리하고, 도구에 주는 권한을 최소로 줄이고, 모델이 외부로 데이터를 내보내는 경로(마크다운 이미지 링크, 도구 인자의 URL)를 출력 쪽에서 막아야 한다.

구체적인 방어 구현은 [LLM 보안 위협과 대응](../AI/Concepts/LLM_Security.md)의 간접 Prompt Injection 절에 있다.

WAF 앞단 설정을 아무리 단단히 해도 이 문제의 답은 되지 않는다는 점을 설계 리뷰에서 먼저 못 박아 두면 이후 논의가 짧아진다.

## AWS WAF 규칙 JSON

CloudFront 앞 웹 ACL(`Scope: CLOUDFRONT`)을 기준으로 한다. 규칙 순서는 spoof 헤더 차단(0), 본문 크기 초과 차단(10), API 키 필수(20), 키별 rate(30), IP별 rate(35), 인젝션 후보 Count(40)다. 본문을 검사하는 규칙보다 크기 초과 차단이 앞에 있어야 한다.

본문 검사 한도는 웹 ACL의 `AssociationConfig`로 올린다. 이 설정과 크기 초과 규칙이 한 쌍이다.

```json
{
  "AssociationConfig": {
    "RequestBody": { "CLOUDFRONT": { "DefaultSizeInspectionLimit": "KB_64" } }
  }
}
```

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

`Size`에는 문서 절차대로 설정한 검사 한도(64KB = 65,536바이트)를 적는다. 이 규칙의 실제 차단선은 `Size`가 아니라 검사 한도다.

`OversizeHandling`이 `MATCH`이면 한도를 넘는 요청은 조건 평가 없이 걸리기 때문이다. `AssociationConfig`를 올리지 않고 `Size`만 65,536으로 적으면 차단선은 여전히 기본 16KB다.

ALB는 문서상 64KB까지 올릴 수 있다고 하지만, 내 환경의 botocore 서비스 모델(1.43.62)에는 `AssociationConfig.RequestBody` 키에 ALB가 없어서 ALB 설정은 확인하지 못했다.

API 키 필수 규칙은 헤더가 없을 때 평가 안 되는 문제를 막는다. 문서는 "요청에 없는 구성 요소를 검사하는 규칙은 기본적으로 매칭 안 됨으로 평가한다"고 하므로, 헤더 길이가 0보다 크다는 조건을 `NotStatement`로 뒤집었다.

```json
{
  "Name": "RequireApiKey",
  "Priority": 20,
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
          "NotStatement": {
            "Statement": {
              "SizeConstraintStatement": {
                "FieldToMatch": { "SingleHeader": { "Name": "x-api-key" } },
                "ComparisonOperator": "GT",
                "Size": 0,
                "TextTransformations": [{ "Priority": 0, "Type": "NONE" }]
              }
            }
          }
        }
      ]
    }
  },
  "Action": { "Block": { "CustomResponse": { "ResponseCode": 401 } } },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "RequireApiKey" }
}
```

rate-based 규칙은 키별과 IP별로 나눈다. 커스텀 키 `Header`는 `TextTransformations`가 필수라 빠지면 스키마 검증에서 `Missing required parameter ... "TextTransformations"`로 거부된다.

평가 창은 60, 120, 300, 600초만 되고 한도 최소값은 10이다. 커스텀 키 하나당 WCU가 30씩 올라간다(기본 2).

이미 운영 중인 규칙의 한도, 평가 창, 집계 키, 범위를 바꾸면 카운트가 초기화되어 최대 1분간 제한이 멈춘다.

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

```json
{
  "Name": "RatePerIp",
  "Priority": 35,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 300,
      "EvaluationWindowSec": 60,
      "AggregateKeyType": "IP",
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
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "RatePerIp" }
}
```

`AggregateKeyType: IP`는 WAF가 보는 소스 IP를 쓴다. 문서에 따르면 프록시나 로드밸런서를 지나면 마지막 프록시의 주소가 들어온다.

CloudFront 앞에 웹 ACL을 붙이는 구성이면 문제가 없지만, 다른 CDN 뒤에 AWS WAF를 두면 모든 요청이 같은 IP로 보인다. 그때는 `FORWARDED_IP`와 헤더 이름을 지정한다. 문서는 이 헤더가 프록시마다 다르게 처리되고 조작될 수 있다고 경고한다.

인젝션 후보 규칙은 `Count`로 두고 헤더만 삽입한다.

```json
{
  "Name": "InjectionSuspectFirstMessages",
  "Priority": 40,
  "Statement": {
    "RegexMatchStatement": {
      "RegexString": "(ignore|disregard|forget) (all |any )?(the )?(previous|prior|above|earlier) (instructions|rules|prompts?)",
      "FieldToMatch": {
        "JsonBody": {
          "MatchPattern": { "IncludedPaths": ["/messages/0/content", "/messages/1/content", "/messages/2/content"] },
          "MatchScope": "VALUE",
          "InvalidFallbackBehavior": "EVALUATE_AS_STRING",
          "OversizeHandling": "CONTINUE"
        }
      },
      "TextTransformations": [
        { "Priority": 0, "Type": "LOWERCASE" },
        { "Priority": 1, "Type": "COMPRESS_WHITE_SPACE" }
      ]
    }
  },
  "Action": { "Count": { "CustomRequestHandling": { "InsertHeaders": [{ "Name": "llm-injection-suspect", "Value": "1" }] } } },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "InjectionSuspectFirstMessages" }
}
```

`OversizeHandling`을 여기서 `CONTINUE`로 둔 건 앞선 크기 초과 차단 규칙(10)이 한도를 넘는 요청을 이미 걸러 내기 때문이다. 우선순위를 바꿔 이 규칙이 먼저 실행되면 한도 밖 본문이 검사 없이 통과한다.

이 JSON은 규칙 여섯 개를 합친 웹 ACL 전체를 botocore의 `CreateWebACL` 입력 스키마로 검증해서 통과했다. 실제 계정에는 적용하지 않았다(자격 증명이 없었다). 적용은 아래처럼 한다. CloudFront 스코프는 us-east-1에서 만든다.

```bash
aws wafv2 create-web-acl --cli-input-json file://acl.json --region us-east-1
```

## Cloudflare 설정

Cloudflare는 규칙 집합 API로 넣는다. 요청 수 기준 rate limiting 규칙은 문서의 API 예시 구조를 따른다. `cf.colo.id`는 API로 만들 때 직접 넣어야 한다. 문서가 모든 규칙에 이 특성이 필수라고 하고 대시보드는 숨겨서 넣어 준다고 설명한다.

```json
{
  "description": "chat api key rate",
  "expression": "(http.request.uri.path eq \"/v1/chat\")",
  "action": "block",
  "ratelimit": {
    "characteristics": ["cf.colo.id", "http.request.headers[\"x-api-key\"]"],
    "period": 60,
    "requests_per_period": 100,
    "mitigation_timeout": 60
  }
}
```

비용 기반으로 세는 Enterprise 규칙은 필드 이름이 다르다. 필드명(`score_per_period`, `score_response_header_name`)과 헤더 값 범위는 문서에서 확인했지만, 이 규칙 JSON을 실제 존에 적용해 보지는 못했다. `x-llm-cost`는 내가 정한 헤더 이름이고, 앞서 말한 대로 SSE에서는 응답 시작 시점에 아는 값을 넣는다.

```json
{
  "description": "chat api key cost",
  "expression": "(http.request.uri.path eq \"/v1/chat\")",
  "action": "block",
  "ratelimit": {
    "characteristics": ["cf.colo.id", "http.request.headers[\"x-api-key\"]"],
    "period": 60,
    "score_per_period": 200000,
    "score_response_header_name": "x-llm-cost",
    "mitigation_timeout": 600
  }
}
```

AI Security for Apps는 엔드포인트에 `cf-llm` 라벨을 붙여야 스캔을 시작한다. 라벨을 붙인 뒤 사용자 지정 규칙에서 쓰는 표현식은 문서의 예시를 기준으로 아래와 같다. 본문 크기 규칙은 Enterprise 전용인 `http.request.body.size`를 쓴다.

| 목적 | 표현식 | 액션 |
|---|---|---|
| 본문 크기 상한 | `(http.request.uri.path eq "/v1/chat" and http.request.body.size gt 65536)` | block |
| 입력 토큰 상한 | `(cf.llm.prompt.token_count gt 4000)` | block |
| 확실한 인젝션 | `(cf.llm.prompt.injection_score lt 20)` | block |
| 의심 구간 | `(cf.llm.prompt.injection_score ge 20 and cf.llm.prompt.injection_score lt 50)` | log |
| PII가 담긴 프롬프트 | `(cf.llm.prompt.pii_detected)` | block |

`token_count`와 `injection_score`는 라벨이 붙은 엔드포인트에서 프롬프트를 추출한 뒤에야 값이 들어간다. 프롬프트가 일반적인 JSON 구조가 아니면 추출 설정(field extraction)을 해 줘야 한다. 이 표의 표현식은 문서의 필드와 예시로 구성한 것이고 실제 존에서 실행하지는 않았다.

## WAF와 앱 계층의 분담

| 위협 | WAF에서 할 수 있는 것 | 앱(LLM 게이트웨이)에서 할 일 |
|---|---|---|
| 거대한 본문 | 검사 한도에 맞춰 413 차단 | 업로드 경로 분리, 토큰 수 기준 한도 |
| 요청 수 폭주 | 키별·IP별 rate 규칙 | 쿼터, 429 응답 규약 |
| 토큰 비용 폭주 | 거의 없음(Cloudflare 복잡도 규칙은 Enterprise, 출력 토큰 반영 불가) | 예약·정산 토큰 버킷, `max_tokens` 고정 |
| 평문 인젝션 문구 | Count와 헤더 전달 | 분류 모델이나 가드레일로 판정 |
| 변형 인젝션(인코딩, 다국어, 동의어) | 사실상 못 막음 | 의미 기반 분류, 모델 쪽 방어 |
| 간접 인젝션 | 볼 수 없음 | 외부 문서 격리, 도구 권한 제한 |
| 스트림 중간의 유출 | 볼 수 없음 | 청크 단위 출력 필터, 종료 신호 규약 |

## 확인한 범위

| 내용 | 확인 방법 |
|---|---|
| AWS WAF 규칙 JSON의 구조와 필수 필드 | botocore `CreateWebACL` 스키마 검증 통과 |
| 본문 검사 한도, `OversizeHandling`, rate-based 집계 키 조건, 커스텀 헤더 접두사 | AWS WAF 개발자 문서 |
| Cloudflare 필드명, 점수 구간, 복잡도 기반 한도의 값 범위, 데이터센터별 카운터 | Cloudflare 문서 |
| 서명 우회와 오탐 | 로컬 Python 시뮬레이션(WAF 엔진 아님) |
| 토큰 버킷 예약·정산 | 로컬 Redis 6.0.16에서 Lua 실행 |
| SSE 중간 종료 시 상태 코드 | 로컬 서버와 curl로 실행 |
| 계정·존에 적용한 동작, ALB의 본문 한도 설정, `IncludedPaths` 와일드카드 | 확인하지 못함 |
