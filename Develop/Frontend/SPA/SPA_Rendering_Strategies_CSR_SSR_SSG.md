---
title: SPA 렌더링 방식과 SEO
tags: [frontend, javascript, architecture, performance]
updated: 2026-12-09
---

# SPA 렌더링 방식과 SEO

SPA 로 만든 상품 페이지 링크를 메신저에 붙였더니 어느 상품이든 "상점"이라는 같은 제목에 같은 이미지가 나온다. 브라우저에서 열면 `document.title` 도 `og:title` 도 상품 이름으로 잘 바뀌어 있어서, 코드를 아무리 봐도 틀린 곳이 없다. 이 현상은 코드 버그가 아니고 **누가 HTML 을 읽는지**의 문제다. 브라우저는 JS 를 실행한 뒤의 DOM 을 보고, 링크 미리보기 봇은 서버가 준 HTML 만 읽는다.

그래서 렌더링 방식을 고를 때는 "서버가 첫 응답에 무엇을 담아 보내는가"를 먼저 본다. CSR, SSR, SSG, ISR 은 결국 이 한 가지가 다르다. 이 문서는 같은 상품 페이지를 네 방식으로 띄워 `curl` 결과를 나란히 놓고, 거기서 파생되는 문제(크롤러, 링크 미리보기, hydration mismatch)와 일부 페이지만 프리렌더링하는 방법을 정리한다. SPA 를 아예 고를지 말지는 [SPA 구조와 선택 기준](SPA_Architecture_And_Tradeoffs.md)에서 다뤘으므로 여기서는 SPA 로 가기로 한 뒤의 렌더링 선택에 집중한다.

실험 환경은 React 18.3.1, Vite 5.4.21, Node 20.20.2 이고 ISR 은 Next 14.2.35 로 확인했다. 브라우저는 Playwright 의 헤드리스 Chromium 이다. SSR 과 SSG 는 프레임워크 없이 `react-dom/server` 의 `renderToString` 으로 직접 만들었다. 프레임워크가 감추는 부분이 곧 이 문서의 주제라서 일부러 그렇게 했다.

## 같은 페이지, 네 가지 응답

`/products/42` 하나를 놓고 서버가 돌려주는 HTML 을 `curl` 로 받았다. 브라우저를 거치지 않으므로 JS 를 실행하지 않는 클라이언트가 보는 것과 같다.

CSR 은 어떤 경로를 요청해도 빌드 산출물의 `index.html` 을 그대로 준다.

```html
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <title>상점</title>
    <meta property="og:title" content="상점" />
    <meta property="og:description" content="무엇이든 판다" />
    <script type="module" crossorigin src="/assets/index-LM8kSPom.js"></script>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

SSR 은 요청이 올 때마다 서버가 데이터를 조회하고 컴포넌트를 렌더해서 `#root` 안을 채운다. 제목과 OG 도 상품 값으로 바뀐다.

```html
<head>
    <title>무선 키보드</title>
    <meta property="og:title" content="무선 키보드" />
    <meta property="og:description" content="무엇이든 판다" />
    <script type="module" crossorigin src="/assets/index-LM8kSPom.js"></script>
</head>
<body>
    <div id="root"><main><h1>무선 키보드</h1><p>89,000<!-- -->원</p></main></div>
    <script>window.__INITIAL__={"id":42,"name":"무선 키보드","price":89000}</script>
</body>
```

SSG 는 같은 렌더를 빌드 시점에 한 번만 하고 파일로 저장해 둔다. 응답 내용은 SSR 과 바이트 단위로 같았다. 달라지는 건 이 HTML 을 **언제 만들었는가**뿐이다. ISR 은 SSG 와 같은 정적 HTML 인데 만료 시간이 있어서 일정 시간이 지나면 서버가 다시 만든다. 응답만 봐서는 SSG 와 구분이 안 되고 헤더에서 갈린다.

```
x-nextjs-cache: HIT
Cache-Control: s-maxage=5, stale-while-revalidate
```

네 응답을 표로 놓으면 이렇다.

| 항목 | CSR | SSR | SSG | ISR |
|---|---|---|---|---|
| 첫 응답의 `#root` | 비어 있음 | 본문 포함 | 본문 포함 | 본문 포함 |
| 응답 HTML 크기 (이 실험) | 359B | 531B | 531B | 해당 없음 (Next 로 따로 측정) |
| `<title>`, `og:title` | 고정값 | 상품별 | 상품별 | 상품별 |
| HTML 을 만드는 시점 | 빌드 때 껍데기만 | 요청마다 | 빌드 때 | 빌드 때, 이후 만료되면 재생성 |
| 서버가 필요한가 | 정적 호스팅이면 충분 | 렌더 서버 상시 | 정적 호스팅이면 충분 | 재생성을 맡을 서버 필요 |
| 없는 상품의 상태 코드 | 200 (껍데기) | 직접 404 를 줄 수 있음 | 파일이 없으면 404 | 서버 설정에 따름 |
| 내려받는 JS | 142,984B | 142,984B | 142,984B | 해당 없음 |

마지막 줄은 놓치기 쉽다. SSR 과 SSG 는 HTML 에 본문을 채워 줄 뿐 JS 번들은 그대로 내려받는다. 같은 컴포넌트를 hydration 하려면 브라우저에 코드가 있어야 하기 때문이다. 첫 화면은 빨리 보이지만 번들 크기가 줄지는 않는다.

CSR 행의 "없는 상품 200"은 `/nothing/here` 같은 경로도 `curl` 로 받으면 200 이 나왔다는 뜻이다. SSR 쪽 실험 서버는 없는 상품에 직접 404 를 내도록 짰기 때문에 404 가 나왔다. 상태 코드를 서버가 정하려면 서버가 데이터 존재 여부를 알아야 하고, 그게 렌더 서버를 두는 이유 중 하나다.

## 요청부터 화면까지

세 방식이 브라우저에 화면을 올리는 순서를 비교한다. 먼저 CSR 이다. 본문이 처음 보이는 시점이 JS 실행과 API 응답 뒤라는 점을 보면 된다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as 정적 서버
    participant A as API 서버

    B->>S: GET /products/42
    S-->>B: index.html 빈 root
    Note over B: 화면에는 아무것도 없다
    B->>S: GET index.js
    S-->>B: JS 번들
    Note over B: 파싱 후 createRoot 렌더, 로딩 중 표시
    B->>A: GET /api/products/42
    A-->>B: JSON
    Note over B: 여기서 처음 본문이 보인다
    Note over B: useEffect 로 title 과 og:title 변경
```

SSR 은 서버가 API 호출을 먼저 끝내고 HTML 을 채워 보낸다. 본문이 보이는 시점이 번들 도착보다 앞서고, 그 뒤에 hydration 이 이벤트를 붙인다. 사이에 "보이지만 눌러도 반응이 없는" 구간이 생긴다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant R as 렌더 서버
    participant A as API 서버

    B->>R: GET /products/42
    R->>A: 상품 조회
    A-->>R: JSON
    Note over R: renderToString 으로 HTML 생성
    R-->>B: 본문과 __INITIAL__ 이 들어간 HTML
    Note over B: 본문이 보인다, 클릭은 아직 안 먹는다
    B->>R: GET index.js
    R-->>B: JS 번들
    Note over B: hydrateRoot, 서버 DOM 과 첫 렌더 결과를 대조
    Note over B: 일치하면 DOM 은 그대로 두고 이벤트만 연결
```

SSG 는 같은 HTML 을 빌드 때 만들어 두고, 요청 시점에는 파일을 내려주기만 한다. 요청 경로에 API 서버도 렌더도 없다.

```mermaid
sequenceDiagram
    participant Bd as 빌드
    participant A as API 서버
    participant C as CDN
    participant B as 브라우저

    Bd->>A: 상품 목록과 상세 조회
    A-->>Bd: JSON
    Note over Bd: 상품마다 HTML 파일 생성
    Bd->>C: products/42/index.html 배포

    B->>C: GET /products/42
    C-->>B: 완성된 HTML 파일
    Note over B: 본문이 바로 보인다
    B->>C: GET index.js
    C-->>B: JS 번들
    Note over B: hydrateRoot 로 이벤트 연결
```

SSR 과 SSG 의 hydration 구간은 같다. 차이는 위쪽에서 HTML 이 만들어지는 비용을 요청마다 내는지 빌드 때 한 번 내는지다. SSR 은 렌더 시간이 첫 응답 지연에 그대로 얹힌다. SSG 는 응답이 파일 읽기 수준이라 서버 부하가 없는 대신 데이터가 바뀌어도 다음 빌드까지는 옛 HTML 이 나간다.

## ISR 은 정적 파일에 만료 시간을 단 것이다

SSG 의 낡은 데이터 문제를 줄이려고 나온 방식이다. Next 14 에서 `export const revalidate = 5` 를 걸어 두고 `next start` 로 띄운 뒤 `curl` 로 시간을 달리해 찔러 봤다. 페이지에는 HTML 을 만든 시각을 찍어 두었다.

| 요청 시점 | `x-nextjs-cache` | 본문의 생성 시각 |
|---|---|---|
| t=0 (서버를 띄운 직후) | STALE | 06:30:45 (빌드 때 만든 것) |
| t=2초 | HIT | 06:31:19 (직전 요청이 만들어 둔 것) |
| t=8초 (5초 지남) | STALE | 06:31:19 (옛 것이 그대로) |
| t=9초 | HIT | 06:31:27 (새로 만든 것) |

만료된 뒤 **첫 요청은 옛 HTML 을 받는다.** 그 요청이 재생성을 촉발하고, 재생성이 끝난 뒤의 요청부터 새 HTML 을 받는다. `stale-while-revalidate` 라는 이름 그대로다. 첫 행이 STALE 인 이유는 빌드가 끝나고 서버를 띄울 때까지 5초가 넘게 지났기 때문이다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant N as Next 서버
    participant K as 페이지 캐시

    B->>N: GET /products/42 만료 전
    N->>K: 조회
    K-->>N: 캐시된 HTML
    N-->>B: HIT
    Note over K: 5초가 지나 만료

    B->>N: GET /products/42 만료 후 첫 요청
    N->>K: 조회
    K-->>N: 만료된 HTML
    N-->>B: STALE, 옛 HTML 을 먼저 응답
    N->>N: 백그라운드에서 다시 렌더
    N->>K: 새 HTML 저장

    B->>N: GET /products/42 다음 요청
    N->>K: 조회
    K-->>N: 새 HTML
    N-->>B: HIT
```

`force-dynamic` 으로 SSR 처럼 돌린 페이지는 `Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate` 가 붙고 요청마다 생성 시각이 바뀌었다.

ISR 이 맞는 자리는 상품 상세처럼 페이지 수가 많고 변경이 잦지 않지만 가끔은 바뀌는 곳이다. 가격이 바뀌면 안 되는 화면(결제, 재고 수량)에는 맞지 않는다. 만료 후 첫 방문자가 옛 값을 본다는 사실은 설정으로 없앨 수 없다. 또 재생성을 서버가 맡으므로 정적 호스팅(S3, GitHub Pages)에는 올릴 수 없다.

## 크롤러가 JS 를 실행하는 범위

검색엔진 크롤러는 JS 를 실행하는 쪽과 안 하는 쪽이 섞여 있다. Google 은 크롤링과 렌더링을 별도 단계로 처리한다고 [공식 문서](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)에 설명한다. 그래서 CSR 페이지도 색인된다. 다만 직접 확인할 수 없는 부분이 있어서 내가 확인한 범위와 아닌 범위를 나눠 적는다.

확인한 것은 이 정도다. JS 를 실행하지 않는 클라이언트는 CSR 응답에서 본문을 한 글자도 얻지 못한다(`curl` 결과). 같은 URL 을 헤드리스 브라우저로 열면 `#root` 안에 `<main><h1>무선 키보드</h1>...` 가 들어 있고 `document.title` 도 바뀌어 있다. 두 결과가 갈리는 지점이 크롤러의 JS 지원 여부다.

실제로 걸리는 건 JS 를 실행하는 크롤러도 앱이 하는 일을 전부 재현하지는 않는다는 쪽이다. 아래 구조는 렌더링이 돌아도 빈 DOM 이 남을 수 있다.

- **사용자 동작 뒤에 나타나는 내용.** 탭을 눌러야 그려지는 상세 설명, "더 보기"를 눌러야 불러오는 목록은 렌더 단계에서 이벤트를 일으키지 않으므로 DOM 에 없다. 크롤러가 클릭이나 스크롤을 하지 않는다는 전제로 짜는 편이 안전하다.
- **API 호출이 실패하는 경우.** 렌더링 단계에서 API 가 느리거나 막히면 로딩 스피너만 있는 DOM 이 색인된다. 에러를 화면에 안 보여 주는 앱이라면 정상으로 보이는 빈 페이지가 된다.
- **해시 라우팅.** `/#/products/42` 는 서버 입장에서 URL 이 `/` 하나다. History API 라우팅으로 바꿔야 URL 마다 별도 문서로 다뤄진다. 라우팅 방식은 [클라이언트 라우팅과 History API](Client_Side_Routing_History_API.md)에서 다뤘다.
- **없는 페이지의 200.** CSR 은 없는 URL 에도 200 을 준다. 위 `curl` 결과가 그 증거다. 크롤러가 이걸 soft 404 로 보면 색인에서 빠지고, 못 알아채면 빈 페이지가 색인에 들어간다. 서버에서 존재 여부를 알 수 있는 구조(SSR, 혹은 SSG 에서 파일 부재로 404)가 아니면 이걸 직접 고치기 어렵다.

Google 이 렌더링해 주니 괜찮다는 판단은 Google 한 곳에 대한 가정이다. 다른 검색엔진과 외부 서비스의 크롤러는 JS 지원 수준을 따로 확인해야 하고, 서비스에 중요한 크롤러마다 실제 URL 을 넣어 보는 수밖에 없다.

## 메타 태그를 JS 로 바꿔도 링크 미리보기는 그대로다

위 CSR 서버에서 상품 페이지를 열면 `useEffect` 가 `document.title` 과 `og:title` 을 상품 이름으로 바꾼다. 같은 페이지를 `curl` 과 브라우저로 비교하면 이렇다.

| 읽는 쪽 | `<title>` | `og:title` |
|---|---|---|
| `curl` (JS 없음) | 상점 | 상점 |
| 헤드리스 Chromium (JS 실행 후) | 무선 키보드 | 무선 키보드 |

링크 미리보기를 만드는 봇(카카오톡, 슬랙 등)은 URL 을 받아 와서 `<meta property="og:...">` 를 읽는다. 이 봇들이 JS 를 실행하는지는 내가 봇을 직접 돌릴 수 없어서 확인하지 못했다. 확인한 것은 JS 를 실행하지 않는 클라이언트에는 고정값이 나간다는 사실까지다. 실제 봇의 동작은 카카오 공유 디버거로 URL 을 넣어 보거나 슬랙 메시지에 URL 을 붙여 보고 판단한다. 봇이 JS 를 실행하지 않는 쪽이라면 위 표의 첫 줄이 곧 미리보기가 된다.

미리보기를 봇이 URL 단위로 캐시하는 경우가 있다. 서버를 고친 뒤에도 옛 제목이 남아 있으면 코드 문제로 단정하지 말고, 해당 서비스의 디버거 도구에서 캐시를 갱신해 본다.

### 본문은 CSR 로 두고 OG 만 서버가 채우기

OG 하나 때문에 SSR 서버를 세우는 건 과하다. 정적 호스팅 앞에 얇은 서버(혹은 엣지 함수)를 두고, `index.html` 문자열의 `<title>` 과 OG 값만 바꿔 내보내는 방식이 있다. 본문은 그대로 CSR 이다. 실험한 코드다.

```js
const esc = (s) => s.replace(/&/g, '&amp;').replace(/</g, '&lt;')
  .replace(/>/g, '&gt;').replace(/"/g, '&quot;')

http.createServer((req, res) => {
  const m = new URL(req.url, 'http://x').pathname.match(/^\/products\/(\d+)$/)
  const product = m && products[m[1]]
  if (!product) { res.writeHead(404, { 'content-type': 'text/html; charset=utf-8' }); return res.end(tpl) }

  const name = esc(product.name)
  const html = tpl
    .replace('<title>상점</title>', `<title>${name}</title>`)
    .replace('content="상점"', `content="${name}"`)
  res.writeHead(200, { 'content-type': 'text/html; charset=utf-8' })
  res.end(html)
}).listen(4005)
```

`esc` 를 빼먹으면 안 된다. 상품 이름에 `"` 가 있으면 `content="..."` 속성이 거기서 끊기고, `<script>` 가 들어 있으면 그대로 실행된다. 상품 이름이 `무선 키보드 <script>alert(1)</script> "프로"` 일 때 이 서버가 낸 HTML 은 다음 형태였다.

```html
<title>무선 키보드 &lt;script&gt;alert(1)&lt;/script&gt; &quot;프로&quot;</title>
<meta property="og:title" content="무선 키보드 &lt;script&gt;alert(1)&lt;/script&gt; &quot;프로&quot;" />
```

존재하지 않는 상품은 404 를 받았고, 이 서버로 CSR 의 상태 코드 문제도 같이 풀린다. 단, 이 서버가 상품 데이터를 직접 조회해야 하므로 API 서버와 저장소를 알게 된다. 본문은 여전히 CSR 이라서 본문 색인은 해결되지 않는다.

User-Agent 로 봇을 가려 봇에게만 렌더된 HTML 을 주는 방식도 있다. 봇 목록을 계속 갱신해야 하고, 사용자와 봇이 다른 내용을 보게 되는 구조라 어긋나기 쉽다. Google 은 [동적 렌더링](https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering)을 장기 해법이 아닌 임시 방편으로 설명한다. 같은 HTML 을 모두에게 주는 쪽이 낫다.

## hydration mismatch

SSR 과 SSG 의 HTML 은 브라우저에서 hydration 을 거쳐야 SPA 가 된다. React 는 서버가 만든 DOM 을 버리지 않고, 클라이언트에서 컴포넌트를 한 번 렌더한 결과와 대조해 이벤트만 붙인다. **이 첫 렌더 결과가 서버 HTML 과 달라지면 mismatch** 다.

React 18.3.1 에서 mismatch 가 났을 때 일어난 일을 실제로 확인했다. 서버는 `TZ=UTC` 로 `renderToString` 하고, 브라우저는 `timezoneId: 'Asia/Seoul'` 로 열었다. 결과는 두 갈래다.

```mermaid
flowchart TD
    A["서버 HTML 과 첫 클라이언트 렌더 비교"] --> B{"차이가 있는가"}
    B -- "없음" --> C["DOM 유지, 이벤트만 연결"]
    B -- "텍스트가 다름" --> D["개발 빌드는 Text content did not match 경고"]
    D --> E["Suspense 경계가 없으면 root 전체를 클라이언트 렌더로 전환"]
    E --> F["화면은 클라이언트 값으로 바뀐다"]
    B -- "속성이 다름" --> G["개발 빌드만 Prop did not match 경고"]
    G --> H["서버 값이 그대로 남는다"]
```

텍스트가 다르면 React 는 서버 DOM 을 포기하고 클라이언트 값으로 다시 그린다. 운영 빌드에서 이 일은 `Minified React error #425` 와 `#423` 이라는 숫자로만 남는다. **속성이 다르면 React 는 고치지 않는다.** 서버가 `class="light"` 를 준 요소에 클라이언트가 `dark` 를 기대해도 화면에는 `light` 가 남고, 운영 빌드에서는 콘솔에 아무 로그도 없었다. 사용자는 다크 모드를 저장해 뒀는데 라이트로 나오는 이상 현상으로 접하게 되고, 재현해도 에러가 없어서 찾기 어렵다.

원인별로 각각 돌려 봤다. 서버는 `TZ=UTC`, 브라우저는 Asia/Seoul 이고 `localStorage.theme` 은 `dark` 로 미리 넣었다.

| 원인 | 서버 HTML | 브라우저 첫 렌더 | 결과 |
|---|---|---|---|
| `new Date(iso).toLocaleString('ko-KR')` | `2026. 12. 1. AM 12:30:00` | `2026. 12. 1. 오전 9:30:00` | 텍스트 mismatch, 클라이언트 값으로 교체 |
| `Math.random()` | 렌더마다 다른 값 | 서버와 다른 값 | 텍스트 mismatch |
| `typeof window === 'undefined' ? '서버' : '브라우저'` | `서버` | `브라우저` | 텍스트 mismatch |
| `localStorage` 를 `useState` 초기값으로 (텍스트) | `light` | `dark` | 텍스트 mismatch |
| 같은 값을 `className` 에 | `class="light"` | `dark` | 경고만, 서버 값 `light` 유지 |

### Date

시간대 차이가 원인이라고 생각하기 쉽지만 한 겹이 더 있다. 서버에서 `timeZone: 'Asia/Seoul'` 을 명시해도 mismatch 가 그대로였다. 서버가 `2026. 12. 1. AM 9:30:00` 을 냈고 브라우저는 `오전 9:30:00` 을 냈다. 시간은 맞췄는데 오전/오후 표기가 달랐다. 같은 `ko-KR` 이라도 Node 20.20.2(ICU 78.2)와 Chromium 의 로케일 데이터가 같지 않았다. 이 차이가 모든 Node 와 브라우저 조합에서 나는지는 확인하지 않았다. 내 환경에서 난다는 사실이 중요하고, 서버 런타임이 바뀌면(Node 업그레이드, 컨테이너 베이스 이미지 변경) 갑자기 터질 수 있다는 의미다.

`Intl` 이나 `toLocaleString` 의 출력 형식에 서버와 브라우저가 같은 결과를 낼 것이라는 기대를 걸지 않는 쪽이 편하다. 포맷을 직접 쓰면 양쪽이 같다.

```jsx
const pad = (n) => String(n).padStart(2, '0')

function formatKst(iso) {
  const d = new Date(new Date(iso).getTime() + 9 * 3600 * 1000)
  return `${d.getUTCFullYear()}-${pad(d.getUTCMonth() + 1)}-${pad(d.getUTCDate())} ${pad(d.getUTCHours())}:${pad(d.getUTCMinutes())}`
}

<p>{formatKst(updatedAt)}</p>
```

이 코드는 서버와 브라우저에서 모두 `2026-12-01 09:30` 이 나왔고 경고도 없었다. 사용자 시간대로 보여 줘야 한다면 서버 HTML 에는 고정 형식(또는 비워 둠)을 두고 `useEffect` 에서 로컬 포맷으로 바꾼다. 이때 첫 화면은 고정 형식이고, 이펙트 뒤에 바뀐다.

`new Date()` 로 현재 시각을 렌더하는 경우도 같다. 서버가 렌더한 시각과 브라우저가 hydration 하는 시각은 항상 다르다(네트워크와 번들 로딩 시간만큼). 초 단위까지 보여 주는 시계는 이펙트에서만 값을 채운다.

### Math.random

`Math.random()` 은 서버에서 한 번, 브라우저에서 한 번 호출되고 값이 다르다. 렌더 중에 쓰는 이유는 대부분 `id` 나 `key` 를 만들려는 것이다. React 18 의 `useId` 가 서버와 클라이언트에서 같은 값을 만든다. 실험에서 서버가 `:R0:`, 브라우저가 `:R0:` 로 일치했다.

```jsx
function Field({ label }) {
  const id = useId()
  return (<><label htmlFor={id}>{label}</label><input id={id} /></>)
}
```

표시용 무작위 값(추천 목록 섞기, 랜덤 배너)이라면 서버에서 결정해 props 로 내려주거나, 이펙트에서 정한다.

### window 와 document

서버에서 `window` 에 접근하면 `renderToString` 이 예외를 던진다. 실제 메시지는 이렇다.

```
window -> ReferenceError: window is not defined
localStorage -> ReferenceError: localStorage is not defined
document -> ReferenceError: document is not defined
navigator -> ReferenceError: navigator is not defined
```

이 에러는 바로 보이기 때문에 고치기 쉽다. 문제는 고치는 방법이다. `typeof window === 'undefined'` 로 감싸면 에러가 사라지는 대신 위 표처럼 mismatch 가 생긴다. 서버가 낸 값과 브라우저가 낸 값이 다르기 때문이다. 가드를 렌더 본문에 두지 말고 이펙트 안에 둔다. 이펙트는 서버에서 실행되지 않는다.

```jsx
function Width() {
  const [w, setW] = useState(null)
  useEffect(() => {
    const on = () => setW(window.innerWidth)
    on()
    window.addEventListener('resize', on)
    return () => window.removeEventListener('resize', on)
  }, [])
  return <p>{w === null ? '' : `${w}px`}</p>
}
```

Next 에서 `'use client'` 를 붙인 컴포넌트도 서버에서 한 번 렌더된다. `'use client'` 가 서버 렌더를 막는다는 오해로 `window` 를 렌더에서 쓰다가 빌드나 요청 때 터지는 경우가 있다.

### localStorage

서버에는 저장소가 없으니 `useState` 초기값에서 `localStorage` 를 읽으면 서버는 기본값을, 브라우저는 저장된 값을 렌더한다. 위 표에서 텍스트는 교체되고 속성은 서버 값이 남았다.

이펙트로 읽으면 mismatch 는 사라진다. 실험에서 서버 HTML 은 `class="light"`, 이펙트가 돈 뒤 `class="dark"` 가 됐고 경고는 없었다. 대가는 **첫 페인트가 `light` 라는 점**이다. 다크 모드 사용자는 라이트 화면이 한 프레임 보였다가 어두워진다. 이 깜빡임이 문제라면 렌더 전에 `<head>` 의 인라인 스크립트로 `html` 의 클래스를 먼저 정해야 한다. 이 경우 `<html>` 에는 서버와 클라이언트가 다른 값을 갖게 되므로 `suppressHydrationWarning` 이 필요한 대표적 자리다.

저장소 값을 hydration 중에도 일관되게 읽으려면 `useSyncExternalStore` 에 서버용 스냅샷을 따로 준다.

```jsx
const subscribe = () => () => {}

function ThemeBox() {
  const theme = useSyncExternalStore(
    subscribe,
    () => localStorage.getItem('theme') ?? 'light',
    () => 'light',
  )
  return <p className={theme}>본문</p>
}
```

hydration 동안은 세 번째 인자(서버 스냅샷)가 쓰이고, 끝난 뒤 클라이언트 값으로 바뀐다. 실험에서 서버가 `light`, 최종 DOM 이 `dark` 였고 경고는 없었다. 상태 저장소(Zustand 의 `persist`)에서 같은 문제가 어떻게 나타나고 `_hasHydrated` 로 어떻게 푸는지는 [Zustand 의 persist 와 hydration 타이밍](../State_Management/Zustand.md#persist-미들웨어와-hydration-타이밍)에 있어서 여기서는 반복하지 않는다.

### suppressHydrationWarning

경고를 끄는 속성이다. 시각이나 개발 환경에서만 다른 텍스트 한 노드에 쓰면 된다.

```jsx
<time suppressHydrationWarning>{new Date(updatedAt).toLocaleString('ko-KR')}</time>
```

이 속성을 붙인 `<p>` 에서 경고는 사라졌고 최종 텍스트는 클라이언트 값(`오전 9:30:00`)이었다. 경고가 사라졌다는 사실이 서버 HTML 과 일치한다는 뜻은 아니다. 서버가 UTC 로 만든 값이 먼저 보였다가 바뀐다. 이 속성은 한 단계(그 요소 자신의 텍스트와 속성)만 덮고 자식에는 적용되지 않는다. 컴포넌트 단위로 붙여서 mismatch 를 숨기기 시작하면 위에서 본 "속성은 고쳐지지 않는" 문제를 눈에 안 보이게 만들 뿐이다.

React 19 는 hydration 에러 메시지가 바뀌었다고 알려져 있는데 이번 실험에는 쓰지 않았다. 위 메시지는 18.3.1 기준이다.

## 프리렌더링으로 일부 페이지만 해결하기

서비스 전체가 SPA 인데 검색 유입이 필요한 페이지가 몇 개뿐이라면(상품 상세, 랜딩, 공지) SSR 서버를 도입하는 건 과하다. 그 페이지들만 **빌드 후에 브라우저로 열어 DOM 을 HTML 로 저장**하는 방법이 있다. 앱 코드는 바꾸지 않는다.

```js
import { chromium } from 'playwright-core'
import fs from 'node:fs'

const b = await chromium.launch()
fs.cpSync('dist', 'dist-pre', { recursive: true })

for (const route of ['/products/42']) {
  const p = await b.newPage()
  await p.goto(`http://localhost:4001${route}`, { waitUntil: 'networkidle' })
  fs.mkdirSync(`dist-pre${route}`, { recursive: true })
  fs.writeFileSync(
    `dist-pre${route}/index.html`,
    '<!doctype html>' + await p.evaluate(() => document.documentElement.outerHTML),
  )
}
await b.close()
```

CSR 서버(4001)를 띄워 두고 이 스크립트를 돌렸다. 결과 파일을 정적 서버로 서빙해 `curl` 하면 본문과 바뀐 `<title>`, `og:title` 이 HTML 에 들어 있었다.

```html
<title>무선 키보드</title>
<meta property="og:title" content="무선 키보드">
...
<div id="root"><main><h1>무선 키보드</h1><p>89,000원</p></main></div>
```

`useEffect` 로 바꾼 제목과 OG 도 그대로 저장된다. 브라우저가 이미 실행한 DOM 을 저장하기 때문이다. 이 방식의 제약은 직접 확인한 것만 적는다.

- **프리렌더하지 않은 경로는 그대로 CSR 이다.** `/products/43` 은 본문이 없는 껍데기였고 상태 코드는 200 이었다. 프리렌더 대상은 라우트 목록을 스크립트에 직접 넣어야 하므로, 상품이 수천 개면 목록을 API 에서 받아 와야 하고 빌드 시간이 페이지 수에 비례해 늘어난다.
- **데이터는 프리렌더 시점에 고정된다.** SSG 와 같은 문제다. 가격이 바뀌면 다시 돌려 배포해야 한다.
- **hydration 이 아니라 재렌더가 된다.** 위 앱은 `window.__INITIAL__` 이 없으면 `createRoot` 로 렌더하는 구조라서, 저장된 DOM 을 쓰지 않고 JS 가 로딩 뒤 `#root` 를 다시 그린다. 이 경우 mismatch 는 안 나지만 로딩 중 표시가 잠깐 보였다가 본문이 다시 그려질 수 있다. `hydrateRoot` 를 쓰려면 초기 데이터를 HTML 에 같이 심어야 하고, 그러면 위 hydration mismatch 규칙이 전부 적용된다.
- **번들 해시가 HTML 에 박힌다.** 저장된 HTML 의 `<script src="/assets/index-LM8kSPom.js">` 는 그 빌드의 파일명이다. 프리렌더 결과와 번들을 따로 배포하면 HTML 은 새것인데 청크는 옛것이 되는 불일치가 생긴다. 항상 한 번에 올려야 한다. 배포 중에 열려 있던 탭이 겪는 문제는 [배포 후 청크 로딩 실패](SPA_Deployment_Stale_Chunk_Error.md)에서 다뤘다.
- **인증이 필요한 화면은 대상이 아니다.** 로그인 상태에 따라 달라지는 DOM 을 저장하면 비로그인 상태의 화면이 모두에게 나간다.

이 스크립트를 도구로 감싼 라이브러리도 있지만 동작 원리는 같다. 라이브러리를 고르기 전에 위 제약이 서비스에 걸리는지 먼저 본다.

## 선택 기준

방식마다 비용을 내는 자리가 다르다. 어디서 비용을 내도 되는지로 가른다.

| 질문 | CSR | 프리렌더 | SSG | ISR | SSR |
|---|---|---|---|---|---|
| 본문이 검색과 링크 미리보기에 필요한가 | 아니오 | 일부 페이지만 | 예 | 예 | 예 |
| 페이지 수 | 제한 없음 | 적을 때 | 빌드 시간이 허용하는 만큼 | 많아도 됨 | 제한 없음 |
| 데이터 변경 주기 | 요청마다 | 배포마다 | 배포마다 | 수 초에서 수 분 단위 | 요청마다 |
| 사용자별로 달라지는가 | 예 | 아니오 | 아니오 | 아니오 | 예 (쿠키 기반) |
| 없는 URL 에 404 가 필요한가 | 어려움 | 어려움 | 파일 부재로 가능 | 서버 설정 필요 | 가능 |
| 서버 운영 | 불필요 | 불필요 | 불필요 | 필요 | 필요 |
| hydration mismatch 위험 | 없음 | 없음 (재렌더일 때) | 있음 | 있음 | 있음 |

흐름으로 정리하면 이렇다.

```mermaid
flowchart TD
    A["화면에 본문 노출이 필요한가"] -->|"아니오, 로그인 뒤 화면"| CSR["CSR"]
    A -->|"예"| B{"사용자별로 내용이 다른가"}
    B -->|"예"| SSR["SSR"]
    B -->|"아니오"| C{"데이터가 배포 주기보다 자주 바뀌는가"}
    C -->|"아니오"| D{"대상 페이지가 몇 개뿐인가"}
    D -->|"예"| PRE["프리렌더"]
    D -->|"아니오"| SSG["SSG"]
    C -->|"예"| E{"몇 초에서 몇 분 늦어도 되는가"}
    E -->|"예"| ISR["ISR"]
    E -->|"아니오"| SSR
```

로그인 뒤의 관리 화면이나 대시보드는 어떤 크롤러도 보지 않는다. 이런 화면에 SSR 을 쓰면 렌더 서버 비용과 hydration mismatch 위험만 생긴다. 한 서비스 안에서도 방식을 섞는 일이 흔하다. 랜딩과 상품 상세는 SSG 나 ISR 로, 마이페이지와 관리자는 CSR 로 가는 식이다.

방식을 정한 뒤에도 확인할 것은 같다. 배포한 URL 에 `curl` 을 날려 `#root` 안과 `<title>`, `og:title` 이 기대한 값인지 본다. 브라우저 개발자 도구의 Elements 탭은 JS 가 실행된 뒤의 DOM 이라서 이 확인에는 쓸 수 없다. 개발자 도구의 "페이지 소스 보기"나 `curl` 이 서버 응답에 해당한다.
