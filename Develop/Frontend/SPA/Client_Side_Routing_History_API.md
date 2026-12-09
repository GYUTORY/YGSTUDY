---
title: 클라이언트 라우팅과 History API
tags: [frontend, javascript, architecture]
updated: 2026-12-09
---

# 클라이언트 라우팅과 History API

클라이언트 라우팅은 주소창의 URL을 바꾸면서 문서는 새로 받지 않는 기법이다. 브라우저가 URL 변경을 "페이지 이동"으로 처리하지 않게 막고, 어떤 화면을 그릴지는 JavaScript가 URL을 읽어서 정한다. React Router, Vue Router 같은 라이브러리가 하는 일의 뼈대는 `history.pushState`, `history.replaceState`, `popstate` 이벤트 세 가지가 전부다.

라이브러리를 쓰다 보면 이 세 가지가 어떻게 맞물리는지 모른 채 지나가는데, 문제는 항상 그 틈에서 난다. 새 탭으로 열리지 않는 링크, 뒤로 갔더니 입력하던 폼이 비어 있는 화면, 새로고침하면 뜨는 404가 전부 여기서 나온다. 이 문서는 40줄짜리 라우터를 직접 만들어 보고, 그 라우터가 어디서 깨지는지 실험한 결과를 적는다. 구조 선택 문제는 [SPA 구조와 선택 기준](SPA_Architecture_And_Tradeoffs.md)에서 다뤘으니 여기서는 브라우저 동작에 집중한다.

실험은 Chromium 157(헤드리스)에서 돌렸다. 다른 브라우저에서 확인하지 않은 항목은 본문에 그렇게 적었다.

## History API가 하는 일

히스토리 스택에 항목을 넣거나 현재 항목을 덮어쓰는 것이 `pushState`와 `replaceState`다. 둘 다 URL과 state 객체를 받고, 화면에는 아무 영향이 없다. 주소창과 스택만 바뀐다. 화면을 바꾸는 것은 전적으로 우리 코드의 몫이다.

`popstate`는 사용자가 뒤로가기·앞으로가기로 스택 안의 다른 항목에 도착했을 때 발생한다. 이름과 달리 `pop`이 일어나는 게 아니라 스택 포인터가 움직이는 것이다.

가장 먼저 부딪히는 함정은 `pushState`가 `popstate`를 발생시키지 않는다는 점이다. 라우터를 처음 짤 때 "URL이 바뀌면 popstate가 오겠지" 하고 리스너 하나로 끝내려다 아무 일도 안 일어나는 경우가 많다. 호출별로 어떤 이벤트가 오는지 직접 찍어 봤다.

| 호출 | popstate | hashchange | 스택 길이 |
|---|---|---|---|
| `history.pushState(state, '', '/a')` | 안 옴 | 안 옴 | +1 |
| `history.replaceState(state, '', '/b')` | 안 옴 | 안 옴 | 그대로 |
| `history.pushState(null, '', '#y')` | 안 옴 | 안 옴 | +1 |
| 사용자가 뒤로가기 | 옴, `e.state`에 해당 항목의 state | 경로만 바뀌면 안 옴 | 그대로 |
| `location.hash = '#x'` | 옴, `e.state`는 `null` | 옴 (popstate 다음) | +1 |

마지막 줄은 의외다. `location.hash`를 대입하면 `popstate`가 먼저, `hashchange`가 그 뒤에 온다. 해시 라우팅과 history 라우팅을 섞어 쓰거나, 페이지 안 앵커(`#section`)를 라우터가 같이 처리하면 `popstate` 핸들러가 의도하지 않은 시점에 한 번 더 돈다.

결론은 단순하다. 우리가 `pushState`를 부르는 자리에서는 렌더링도 우리가 직접 불러야 하고, 사용자가 브라우저 버튼으로 움직이는 경우만 `popstate`가 대신 알려준다. 라우터의 `navigate` 함수가 "스택에 넣고 곧바로 렌더"를 한 묶음으로 갖는 이유다.

## 40줄짜리 미니 라우터

경로 매칭, 렌더링, 링크 가로채기, popstate 처리까지 들어 있다. 파라미터(`:id`)와 쿼리스트링을 지원하고, 매칭되는 경로가 없으면 404 화면을 그린다.

```js
const h = (tag, text) => Object.assign(document.createElement(tag), { textContent: text });
const routes = [
  { path: '/', view: () => h('h1', '홈') },
  { path: '/users/:id', view: (p) => h('h1', `유저 ${p.id}`) },
  { path: '/search', view: (p, q) => h('h1', `검색 ${q.get('q') ?? ''}`) },
].map((r) => {
  const keys = [];
  const src = r.path.replace(/:(\w+)/g, (_, k) => (keys.push(k), '([^/]+)'));
  return { ...r, keys, re: new RegExp(`^${src}/?$`) };
});

function match(pathname) {
  for (const r of routes) {
    const m = r.re.exec(pathname);
    if (m) return { r, params: Object.fromEntries(r.keys.map((k, i) => [k, decodeURIComponent(m[i + 1])])) };
  }
  return null;
}

function render() {
  const hit = match(location.pathname);
  const q = new URLSearchParams(location.search);
  document.getElementById('app').replaceChildren(hit ? hit.r.view(hit.params, q) : h('h1', '404'));
}

export function navigate(url, { replace = false } = {}) {
  history[replace ? 'replaceState' : 'pushState'](null, '', url);
  render();
}

document.addEventListener('click', (e) => {
  if (e.defaultPrevented || e.button !== 0 || e.metaKey || e.ctrlKey || e.shiftKey || e.altKey) return;
  const a = e.target.closest('a');
  if (!a || (a.target && a.target !== '_self') || a.hasAttribute('download')) return;
  if (a.origin !== location.origin) return;
  e.preventDefault();
  navigate(a.pathname + a.search + a.hash);
});
window.addEventListener('popstate', render);
render();
```

뷰가 문자열이 아니라 DOM 노드를 돌려주는 데는 이유가 있다. 경로 파라미터는 사용자가 주소창에 아무 값이나 넣을 수 있는 입력이라, `innerHTML`에 끼우면 `/users/<img src=x onerror=...>`가 그대로 실행된다. 처음에는 템플릿 문자열을 `innerHTML`로 넣는 형태로 짰다가 이 문제 때문에 `textContent`로 바꿨다. 프레임워크가 기본으로 이스케이프해 주는 부분을 직접 짜면 이런 곳에서 구멍이 난다.

링크를 눌렀을 때 일어나는 일을 순서대로 보면 이렇다. 클릭 핸들러가 브라우저의 기본 동작(문서 요청)을 막고, `pushState`로 주소만 바꾼 뒤, 라우터가 새 경로를 매칭해서 `#app` 요소의 내용을 갈아끼운다. 서버로 가는 요청은 없다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as a 태그
    participant H as 클릭 핸들러
    participant Hist as History
    participant R as 라우터
    participant D as DOM 앱 영역

    U->>A: 클릭
    A->>H: click 이벤트 버블링
    H->>H: 수정키, target, origin 검사
    H->>A: preventDefault
    H->>Hist: pushState(null, '', '/users/7')
    Note over Hist: 주소창 변경, 스택 +1, popstate 없음
    H->>R: navigate가 render 직접 호출
    R->>R: location.pathname 매칭
    R->>D: replaceChildren
    D-->>U: 유저 7 화면
```

위 흐름에서 `popstate`가 한 번도 등장하지 않는다는 점을 보면 된다. 앞으로 가는 이동은 전부 우리 코드가 시작하고 끝낸다.

반대로 뒤로가기는 브라우저가 시작한다. 사용자가 버튼을 누르면 스택 포인터가 이동하고, 주소창이 바뀌고, `popstate`가 오고, 그제서야 라우터가 화면을 맞춘다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant B as 브라우저
    participant Hist as History
    participant R as 라우터
    participant D as DOM 앱 영역

    U->>B: 뒤로가기 버튼
    B->>Hist: 스택 포인터 이동
    Note over Hist: 주소창이 이전 URL로 바뀜, 문서는 그대로
    B->>R: popstate 이벤트
    R->>R: location.pathname 매칭
    R->>D: replaceChildren
    B->>B: scrollRestoration이 auto면 저장된 스크롤 복원
    D-->>U: 이전 화면
```

두 흐름 모두 라우터 쪽 `render`는 똑같이 `location`만 읽는다. 어느 경로로 왔든 화면은 현재 URL의 함수여야 한다는 원칙이 여기서 나온다. 라우터 안에 "직전 화면" 같은 별도 상태를 두면 뒤로가기와 새로고침에서 화면이 갈라진다.

## hash 라우팅과 history 라우팅

해시 라우팅은 URL의 `#` 뒤를 경로로 쓴다. `https://example.com/#/users/7` 같은 형태다. 구현은 오히려 더 짧다.

```js
const path = () => location.hash.slice(1) || '/';   // render 안에서 location.pathname 대신 path()
window.addEventListener('hashchange', render);
// 링크는 <a href="#/users/7"> 로 쓴다. 클릭 가로채기 코드가 필요 없다.
```

`pushState`도 필요 없고 클릭 핸들러도 필요 없다. 브라우저가 해시 변경을 알아서 스택에 넣고 `hashchange`를 보내준다. ctrl 클릭으로 새 탭을 여는 동작도 기본 앵커 동작 그대로 살아 있다. 가로채는 코드가 없으니 깨질 것도 없다.

대신 URL의 프래그먼트는 HTTP 요청에 실리지 않는다. 서버는 `/#/users/7`을 요청해도 `/`만 본다. 이 한 줄이 두 방식의 차이를 대부분 설명한다.

| 항목 | hash 라우팅 | history 라우팅 |
|---|---|---|
| 서버가 보는 경로 | 항상 `/` | 실제 경로 (`/users/7`) |
| 새로고침, 직접 입력 | 서버 설정 불필요 | 서버가 모든 경로에 index.html을 줘야 함 |
| 페이지 안 앵커(`#section`) | 라우터와 충돌 | 그대로 사용 가능 |
| 링크 기본 동작 | 그대로 유지 | 가로채기 코드 필요, 깨지기 쉬움 |
| 서버 로그, 분석 도구 | 경로 구분 불가 | 경로별로 보임 |
| 검색 엔진 | 해시 뒤는 별개 문서로 취급 안 됨 | 일반 URL로 취급 |

정적 파일만 올릴 수 있는 환경(사내 문서 서버, 서버 설정을 못 건드리는 호스팅, `file://`로 여는 도구)에서는 hash가 편하다. 공개 서비스 URL이나 분석 도구 연동이 필요하면 history로 간다. 대부분의 서비스가 history를 쓰고, 그 대가로 다음 절의 문제를 서버 쪽에서 치른다.

## 새로고침하면 서버가 404를 준다

`pushState`로 만든 `/users/7`은 브라우저 안에서만 존재하는 URL이다. 서버에는 그런 파일이 없다. 사용자가 새로고침하거나, 북마크를 열거나, 링크를 복사해서 다른 사람에게 보내면 브라우저는 서버에 `GET /users/7`을 요청한다. 로컬 정적 서버(`python3 -m http.server`)로 확인해 보면 이 요청은 그냥 404다.

```mermaid
flowchart TD
    Req["브라우저가 GET /users/7 요청"] --> Q1{"서버에 그 경로의<br/>정적 파일이 있는가"}
    Q1 -- "있음" --> File["파일 응답 (js, css, 이미지)"]
    Q1 -- "없음" --> Q2{"SPA fallback이<br/>설정되어 있는가"}
    Q2 -- "아니오" --> E404["404 응답<br/>라우터는 실행조차 안 됨"]
    Q2 -- "예" --> Idx["index.html 응답"]
    Idx --> JS["번들 로드 후 라우터 실행"]
    JS --> Match["location.pathname 매칭"]
    Match --> Q3{"라우트 테이블에 있는가"}
    Q3 -- "있음" --> Page["해당 화면 렌더"]
    Q3 -- "없음" --> NF["클라이언트가 그리는 404 화면<br/>HTTP 상태는 200"]
```

마지막 분기가 놓치기 쉽다. fallback이 걸려 있으면 없는 URL도 HTTP 200으로 `index.html`이 나가고, "404" 화면은 JavaScript가 그린다. 서버 로그와 모니터링에는 전부 성공으로 찍히고, 크롤러는 soft 404로 본다. 이 부분은 [SPA 구조와 선택 기준](SPA_Architecture_And_Tradeoffs.md)에 정리해 두었다.

fallback 설정 자체는 여기서 반복하지 않는다. Nginx는 [Location 매칭 심화](../../WebServer/Nginx/Location_Matching_Deep_Dive.md)의 SPA fallback 항목, S3와 CloudFront는 [S3 정적 웹사이트 호스팅](../../Cloud/AWS/Network/S3_Static_Website_Hosting.md)의 SPA 라우팅 항목에 있다. 후자는 CloudFront에서 403과 404를 둘 다 등록해야 하는 이유까지 나온다.

클라이언트 쪽에서 신경 쓸 것이 하나 있다. 딥링크로 들어온 페이지의 `index.html`이 `/users/7` 기준으로 상대경로 자원을 풀면 엉뚱한 곳을 본다.

```js
new URL('app.js', 'https://x.com/users/7').href       // https://x.com/users/app.js
new URL('app.js', 'https://x.com/users/7/').href      // https://x.com/users/7/app.js
new URL('/assets/app.js', 'https://x.com/users/7').href // https://x.com/assets/app.js
```

`/`에서는 `src="app.js"`가 잘 로드되다가 `/users/7`로 직접 들어오면 `/users/app.js`를 요청한다. 번들러가 만든 `index.html`은 보통 절대경로(`/assets/...`)로 쓰지만, 하위 경로에 배포하는 사이트(`/YGSTUDY/` 같은)는 `<base href>`나 번들러의 base 옵션을 맞춰야 한다.

## 링크 가로채기가 깨뜨리는 것들

history 라우팅의 가장 흔한 버그는 `a` 태그 클릭 처리다. 초보적인 구현은 이렇게 생겼다.

```js
document.querySelectorAll('a').forEach((a) => {
  a.addEventListener('click', (e) => {
    e.preventDefault();
    navigate(a.getAttribute('href'));
  });
});
```

모든 클릭을 무조건 막는다. 브라우저가 앵커에 공짜로 주던 동작이 전부 사라진다.

- ctrl 클릭(Windows·Linux), cmd 클릭(macOS)으로 새 탭 열기
- shift 클릭으로 새 창 열기
- `target="_blank"`
- `download` 속성
- 다른 도메인으로 가는 링크

앞에서 만든 라우터에 합성 클릭 이벤트를 보내 `preventDefault`가 불리는지 확인했고, 초보 구현은 조건 없이 `preventDefault`를 부르므로 표의 모든 줄이 가로챔이 된다(ctrl 클릭은 직접 확인했다).

| 클릭 | 미니 라우터 | 초보 구현 |
|---|---|---|
| 일반 클릭 | 가로챔 | 가로챔 |
| ctrl 클릭 | 건드리지 않음 | 가로챔 (새 탭 안 열림) |
| cmd 클릭 | 건드리지 않음 | 가로챔 |
| shift 클릭 | 건드리지 않음 | 가로챔 |
| `target="_blank"` | 건드리지 않음 | 가로챔 |
| 다른 origin 링크 | 건드리지 않음 | `pushState`가 `SecurityError`를 던짐 |

마지막 줄은 라우터에서 `a.origin !== location.origin` 검사를 빼면 일어나는 일이다. `pushState`의 URL은 현재 문서와 같은 origin이어야 하고, 아니면 `SecurityError`가 난다. 외부 링크가 섞인 마크다운 본문이나 CMS 콘텐츠에서 "특정 링크만 누르면 아무 반응이 없다"는 제보가 오면 이 경우가 많다.

미니 라우터는 가로채기 전에 걸러내는 조건이 다섯 줄이다. 마우스 버튼이 왼쪽인지(`e.button !== 0`), 수정키가 눌렸는지, 앵커의 `target`이 `_self`가 아닌지, `download`인지, origin이 같은지. 하나라도 걸리면 브라우저에게 맡긴다.

이 조건 목록이 완전하지는 않다. 해시만 다른 같은 문서 내 이동(`href="#faq"`)을 `navigate`로 보내면 라우터가 `/users/7#faq`를 다시 렌더하고 스크롤 위치가 날아간다. 앵커 점프를 살리려면 `a.pathname === location.pathname && a.hash`인 경우를 따로 빼야 한다. 라우터 라이브러리가 이런 예외를 수십 개 들고 있는 이유가 여기에 있다.

`e.defaultPrevented` 검사는 다른 핸들러가 이미 처리한 클릭을 건드리지 않으려는 것이다. 카드 전체를 `a`로 감싸고 안쪽 버튼에서 `preventDefault`를 부르는 구조에서 이 줄이 없으면 버튼을 눌렀는데 페이지가 이동한다.

## 스크롤 위치

`history.scrollRestoration`은 `auto`와 `manual` 두 값이다. `auto`가 기본값이고, 이 값이면 브라우저가 히스토리 항목마다 스크롤 위치를 저장했다가 `popstate` 때 복원한다.

앞으로 가는 이동은 다른 문제다. `pushState`는 스크롤을 건드리지 않는다. 목록을 1500px까지 내린 상태에서 글 상세로 `pushState`하고 화면만 바꾸면 상세 화면이 1500px 아래에서 시작한다. 실험에서 `pushState` 후 렌더한 직후의 `scrollY`가 그대로 1500이었다. 링크 클릭으로 페이지가 바뀌면 맨 위부터 보여주는 전통적인 동작을 라우터가 직접 흉내내야 한다.

```js
export function navigate(url, { replace = false } = {}) {
  history.replaceState({ y: scrollY }, '');   // 떠나는 화면의 스크롤 위치를 현재 항목에 저장
  history[replace ? 'replaceState' : 'pushState'](null, '', url);
  render();
  scrollTo(0, 0);
}
```

뒤로가기 쪽은 브라우저 `auto`에 맡겨 보고, 안 되는 경우에만 `manual`로 바꾼다. 목록 화면을 1500px까지 내리고 상세로 갔다가 뒤로 돌아오는 실험을 렌더 지연 0, 200, 1000, 3000ms로 돌렸는데, Chromium은 모두 `auto`에서 1500px을 복원했다. 화면이 늦게 그려져도 콘텐츠 높이가 채워질 때까지 기다렸다가 복원하는 것으로 보인다. Safari와 Firefox에서는 확인하지 않았다. 브라우저마다 복원 시점이 다를 수 있어서, 데이터를 비동기로 가져오는 화면은 직접 복원하는 쪽이 동작을 예측하기 쉽다.

```js
history.scrollRestoration = 'manual';

window.addEventListener('popstate', async () => {
  await render();                                  // 데이터 fetch까지 끝나고 높이가 확보된 뒤
  scrollTo(0, history.state?.y ?? 0);
});
```

`manual`로 바꾸는 순간 복원은 전부 우리 책임이다. 위 코드는 `navigate`에서 `replaceState`로 저장한 `y`를 읽는 구조라서, 두 코드가 짝으로 있어야 한다. 저장 쪽을 빼먹으면 뒤로가기가 항상 맨 위로 간다. `manual`로 바꿔서 같은 실험을 3초 지연으로 돌렸을 때도 1500px로 복원됐다.

`render`가 Promise를 돌려주지 않으면 `await render()`는 아무것도 기다리지 않는다. 앞의 미니 라우터는 동기 렌더라서 괜찮지만, 라우트마다 `await fetch`가 들어가면 `render`를 `async`로 바꿔야 이 코드가 의미를 가진다.

## 뒤로가기 하면 폼 입력이 사라진다

일반 페이지에서는 뒤로가기로 돌아오면 브라우저가 입력하던 폼 값을 복원해 준다. SPA에서는 화면이 `replaceChildren`이나 `innerHTML`로 통째로 교체되기 때문에, 돌아왔을 때의 `input`은 새로 만든 요소다. 앞의 스크롤 실험에서 `input#f`에 값을 넣어 두고 상세 화면을 거쳐 뒤로 돌아오니 값이 빈 문자열이었다. 스크롤은 되살아나는데 폼은 안 되살아나서 더 이상하게 느껴진다.

해결은 두 방향이다.

하나는 화면을 파괴하지 않는 것이다. 목록처럼 되돌아올 일이 많은 화면은 DOM을 유지하고 `hidden`으로 가린다. 메모리는 더 쓰지만 스크롤, 폼 입력, 펼침 상태가 전부 그대로 남는다. 라이브러리의 keep-alive 계열 기능이 이 방식이다.

다른 하나는 값을 `history.state`에 저장하고 복원하는 것이다.

```js
// 입력이 바뀔 때마다 현재 히스토리 항목에 저장
input.addEventListener('input', () => {
  history.replaceState({ ...history.state, draft: input.value }, '');
});

// 화면을 만든 뒤 복원
input.value = history.state?.draft ?? '';
```

`history.state`는 항목에 붙어 있으니 뒤로가기·앞으로가기·새로고침에서 모두 살아 있다. 구조화된 복제(structured clone)가 가능한 값만 넣을 수 있어서 함수나 DOM 노드는 못 넣고, 큰 데이터를 넣으면 브라우저마다 크기 제한에 걸린다. 긴 글 작성 화면의 초안은 `state`가 아니라 `sessionStorage`나 서버 임시 저장에 두는 것이 낫다.

폼을 복원하는 코드를 짜기 전에 "이 화면에 정말 되돌아올 일이 있는가"를 먼저 따진다. 로그인 폼, 검색어 입력처럼 다시 쓰면 그만인 입력까지 복원하면 코드만 늘어난다. 주문서, 다단계 설문처럼 날아가면 사용자가 화를 내는 곳에 집중하는 편이 낫다.
