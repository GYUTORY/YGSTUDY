---
title: SPA 라우트 전환 시 접근성과 분석 이벤트
tags: [frontend, javascript, observability]
updated: 2026-12-09
---

# SPA 라우트 전환 시 접근성과 분석 이벤트

SPA 를 처음 배포하고 나서 받는 제보는 대개 두 종류다. 하나는 마케팅 쪽에서 오는 "GA 페이지뷰가 실제 방문보다 두 배로 찍힌다" 혹은 "페이지 제목이 전부 이전 페이지 제목으로 들어온다"는 말이다. 다른 하나는 접근성 점검에서 나오는 "스크린 리더로 메뉴를 눌렀는데 아무 소리도 안 난다"는 지적이다. 둘은 원인이 같다. 링크를 눌러 문서를 새로 받던 시절에는 브라우저가 해 주던 일이, 라우터가 `pushState` 로 화면만 바꾸는 순간부터 아무도 안 하게 된다.

[클라이언트 라우팅과 History API](Client_Side_Routing_History_API.md) 에서 라우터가 URL 과 화면을 바꾸는 부분을 만들었다. 이 문서는 그 뒤에 남는 일을 다룬다. 문서 제목, 포커스, 스크린 리더 안내, 페이지뷰 이벤트, 스크롤, 로딩 표시, View Transitions 다. 하나하나는 몇 줄짜리 코드인데, 실행 순서가 어긋나면 "제목은 새 페이지인데 분석 이벤트는 옛 제목으로 나간다" 같은 문제가 생긴다.

예제는 바닐라 JS 와 React Router 를 섞어 쓴다. 브라우저 동작을 확인한 부분은 Chromium 157(Playwright)에서 돌렸고, 스크린 리더(NVDA, VoiceOver)로는 직접 확인하지 못했다. 스크린 리더가 실제로 무엇을 읽는지는 DOM 상태에서 추정한 것이니 배포 전에 한 번은 직접 들어봐야 한다.

## 브라우저가 해 주던 일과 직접 해야 하는 일

일반 링크 이동에서 브라우저는 문서를 새로 로드하면서 아래 일을 부수적으로 처리한다. SPA 에서는 전부 사라진다.

| 항목 | 전통 페이지 이동 | SPA 라우트 전환 |
|---|---|---|
| 문서 제목 | 새 HTML 의 `<title>` 이 적용된다 | `document.title` 을 직접 바꿔야 한다. 안 바꾸면 첫 페이지 제목이 계속 남는다 |
| 스크린 리더 안내 | 문서 로드가 끝나면 페이지 제목을 읽어 준다 | 아무 일도 일어나지 않는다. 포커스 이동이나 live region 으로 알려야 한다 |
| 포커스 | 문서 시작점으로 리셋된다 | 클릭한 링크가 DOM 에서 사라지면 `body` 로 떨어지고, 안 사라지면 옛 위치에 그대로 남는다 |
| 스크롤 | 새 문서는 맨 위에서 시작한다 | `pushState` 는 스크롤을 건드리지 않는다. 앞 화면의 위치가 남는다 |
| 페이지뷰 | 분석 스크립트가 로드되면서 자동으로 한 번 보낸다 | 스크립트는 이미 로드되어 있다. 라우트 변경 시점에 직접 보내거나, 도구의 자동 감지에 맡겨야 한다 |
| 로딩 표시 | 탭의 스피너, 진행 막대 | 없다. 데이터를 기다리는 동안 옛 화면이 그대로 멈춰 있다 |
| 포커스 가능한 요소 초기화 | 새 문서라 이전 상태가 없다 | 이전 화면에서 열어 둔 모달, 드롭다운이 남을 수 있다 |

전환 한 번에 이 일들이 일어나는 순서는 시퀀스 다이어그램으로 그렸다. 눈여겨볼 곳은 `title` 이 `분석` 보다 앞이라는 점과, 포커스 이동이 렌더가 끝난 뒤라는 점이다. 이 순서가 바뀌면 뒤에서 다룰 문제가 그대로 나온다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant R as 라우터
    participant V as 화면 렌더
    participant T as document.title
    participant S as 스크롤
    participant F as 포커스
    participant L as live region
    participant A as 분석 이벤트

    U->>R: 링크 클릭
    R->>R: pushState 로 URL 변경
    R->>V: 새 라우트 렌더 요청
    V-->>R: 데이터 로딩 후 렌더 완료
    R->>T: 새 제목 설정
    R->>S: scrollTo(0, 0)
    R->>F: h1 에 focus (preventScroll)
    R->>L: 새 제목 문구 삽입
    R->>A: page_view 전송 (새 제목 기준)
```

## 스크린 리더는 화면이 바뀐 것을 모른다

스크린 리더는 문서 로드, 포커스 이동, live region 의 텍스트 변경 같은 이벤트에 반응해 읽는다. SPA 에서 `innerHTML` 로 본문을 갈아끼우는 것은 이 셋 어디에도 해당하지 않는다. 시각 사용자에게는 화면이 통째로 바뀐 사건이지만, 스크린 리더 사용자에게는 아무 일도 일어나지 않은 것과 같다. 메뉴 링크를 눌렀는데 침묵이 흐르고, 사용자는 링크가 먹통인지 페이지가 바뀐 건지 알 수 없다.

포커스가 어디 있는지부터 봐야 한다. 링크를 눌러 화면이 바뀌고 그 링크가 DOM 에서 사라지는 경우를 직접 돌려 봤다.

```js
const l = document.getElementById('l'); l.focus();
document.activeElement.id          // 'l'
l.remove();
document.activeElement.tagName     // 'BODY'
```

링크가 사라지면 포커스는 `body` 로 떨어진다. 키보드 사용자는 Tab 을 누르면 문서 맨 앞부터 다시 시작한다. 사이드바 링크처럼 라우트가 바뀌어도 살아 있는 요소를 눌렀다면 포커스가 그 링크에 그대로 남아서, 본문 내용을 읽으려면 Tab 을 수십 번 눌러야 한다. 어느 쪽이든 새 화면의 시작점에 포커스가 없다.

### 포커스를 h1 으로 옮긴다

전환이 끝나면 새 화면의 `h1` 로 포커스를 옮기는 방법이 가장 흔하다. 스크린 리더는 포커스가 이동한 요소를 읽으므로 새 페이지 제목이 들리고, 이후 Tab 은 본문에서 시작한다. 함정은 `h1` 이 기본적으로 포커스를 받을 수 없다는 점이다.

```js
const h = document.getElementById('h');
h.focus();
document.activeElement.tagName   // 'BODY' — 포커스가 안 옮겨졌다

h.setAttribute('tabindex', '-1');
h.focus();
document.activeElement.tagName   // 'H1'
```

`tabindex="-1"` 을 붙여야 스크립트로만 포커스를 줄 수 있는 요소가 된다. Tab 순서에는 끼지 않으니 키보드 사용자의 탭 흐름은 달라지지 않는다. 제목 요소가 없는 화면(대시보드의 카드 목록 등)에서는 `main` 에 같은 처리를 하고 `aria-label` 로 이름을 준다.

```ts
// focusAfterNavigation.ts
let first = true;

export function moveFocusToHeading() {
  if (first) { first = false; return; }          // 최초 로드는 건드리지 않는다

  const target =
    document.querySelector<HTMLElement>('main h1') ??
    document.querySelector<HTMLElement>('main');
  if (!target) return;

  if (!target.hasAttribute('tabindex')) target.setAttribute('tabindex', '-1');
  target.focus({ preventScroll: true });
}
```

최초 로드를 건너뛰는 이유는 첫 진입에서 포커스를 가로채면 안 되기 때문이다. 문서 맨 위의 "본문 바로가기" 링크나 `autofocus` 가 걸린 로그인 입력창이 있는데 `h1` 로 포커스를 뺏으면 오히려 접근성이 나빠진다.

`preventScroll: true` 는 필수에 가깝다. 이 옵션이 없으면 `focus()` 가 요소를 화면 안으로 스크롤한다. 뒤로가기로 목록에 돌아와 스크롤을 1500px 로 복원해 놓았는데 `h1` 이 맨 위에 있어서 포커스 이동이 스크롤을 다시 0 으로 끌어올리는 일이 생긴다.

포커스된 `h1` 에는 기본 포커스 링이 그려진다. 마우스 사용자가 링크를 눌렀는데 제목에 파란 테두리가 생기면 이상하다. `h1:focus { outline: none }` 으로 지우고 싶겠지만, 키보드 사용자는 포커스 위치를 눈으로 따라간다. `:focus-visible` 은 브라우저가 키보드 조작일 때만 매칭하는데, 스크립트가 `focus()` 를 부른 경우에는 직전 입력 방식에 따라 갈린다. 마우스 클릭 직후면 보통 링이 안 뜨고 키보드 조작 직후면 뜬다. 그래서 `outline: none` 대신 `:focus-visible` 만 스타일링하는 쪽이 안전하다.

```css
main h1[tabindex="-1"]:focus:not(:focus-visible) { outline: none; }
main h1[tabindex="-1"]:focus-visible { outline: 2px solid #3D7387; outline-offset: 4px; }
```

### 포커스를 못 옮기는 경우 aria-live 영역

포커스를 옮기기 어려운 화면이 있다. 검색 결과 목록처럼 같은 페이지 안에서 쿼리 파라미터만 바뀌는 전환, 입력창에 포커스를 유지해야 하는 화면이다. 이럴 때는 화면 밖에 안내 전용 영역을 두고 문구만 바꾼다.

```html
<!-- index.html, #root 바깥에 한 번만 둔다 -->
<div id="route-announcer" role="status" aria-live="polite" aria-atomic="true"
     style="position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap"></div>
```

```ts
export function announceRoute(title: string) {
  const el = document.getElementById('route-announcer');
  if (!el) return;
  el.textContent = '';
  setTimeout(() => { el.textContent = `${title} 페이지로 이동했습니다`; }, 100);
}
```

live region 은 **문구가 바뀌는 순간**을 읽는다. 그래서 영역 자체는 페이지 로드 때부터 DOM 에 있어야 한다. 전환할 때마다 `role="status"` 요소를 새로 만들어 문구와 함께 넣으면 스크린 리더가 등록하기 전에 내용이 채워져서 읽지 않는 경우가 있다. `display: none` 으로 숨겨도 접근성 트리에서 빠져 읽히지 않으니, 위처럼 화면 밖으로 밀어내는 방식을 쓴다.

비워 두었다가 100ms 뒤에 채우는 이유는 같은 문구가 연속으로 들어가는 경우 때문이다. `/users/1` 에서 `/users/2` 로 가면 제목이 둘 다 "사용자 상세" 일 수 있고, 같은 문자열을 다시 넣었을 때 읽어 주는지는 스크린 리더마다 다르다. 이 부분은 직접 확인하지 못해서 "읽히지 않을 수 있다"고만 적는다. 비웠다 채우는 방식은 어느 쪽이든 손해가 없다.

포커스 이동과 live region 을 **둘 다** 쓰면 같은 제목이 두 번 읽힌다. 하나만 고른다.

```mermaid
flowchart TD
    A["라우트 전환 완료"] --> B{"새 화면에 h1 이 있고<br/>포커스를 옮겨도 되는가"}
    B -->|"예"| C["h1 에 tabindex=-1 후 focus"]
    B -->|"아니오"| D{"입력창 포커스를 유지해야 하는가<br/>(검색, 필터)"}
    D -->|"예"| E["live region 에만 문구 삽입"]
    D -->|"아니오"| F["main 에 aria-label 후 focus"]
    C --> G["live region 은 쓰지 않는다"]
    F --> G
```

Next.js 는 이 문제를 프레임워크가 처리한다. 라우트 전환 때 화면 밖의 announcer 요소에 `document.title`, 없으면 `h1`, 그것도 없으면 경로를 넣는 방식이다. 직접 만든 SPA 나 Vite 기반 앱은 이런 장치가 없다. React Router 도 기본으로 포커스를 옮기지 않는다.

## document.title 은 렌더 전에 바뀌면 안 된다

제목 갱신은 간단해 보이지만 순서가 문제다. 라우트 컴포넌트가 데이터를 불러오는 중에 제목을 먼저 바꾸면 "사용자 상세" 라는 제목 아래 이전 목록 화면이 보이는 시간이 생긴다. 반대로 렌더 후에 바꾸면 분석 이벤트가 먼저 나가 옛 제목을 싣는다.

가장 단순한 규칙은 **제목을 설정하는 코드와 페이지뷰를 보내는 코드를 같은 곳에 둔다**는 것이다. 페이지 컴포넌트가 마운트되었다는 것은 그 라우트가 렌더되었다는 뜻이고, 거기서 제목을 바꾼 직후에 이벤트를 보내면 제목이 어긋날 수 없다.

```tsx
// usePageMeta.ts
import { useEffect, useRef } from 'react';
import { useLocation } from 'react-router-dom';

export function usePageMeta(title: string) {
  const { pathname, search } = useLocation();
  const lastSent = useRef<string | null>(null);

  useEffect(() => {
    document.title = `${title} | YG Console`;
  }, [title]);

  useEffect(() => {
    const key = pathname + search;
    if (lastSent.current === key) return;       // StrictMode 이중 실행, 재렌더 방어
    lastSent.current = key;

    window.gtag?.('event', 'page_view', {
      page_title: document.title,
      page_location: location.href,
      page_path: pathname,
    });
  }, [pathname, search]);
}
```

```tsx
function UserDetail() {
  const { id } = useParams();
  const { data } = useUser(id);
  usePageMeta(data ? `${data.name} 상세` : '사용자 상세');
  // ...
}
```

데이터를 받은 뒤에야 제목을 확정하는 화면(`data.name` 을 제목에 쓰는 경우)이 걸린다. 위 코드는 `data` 가 오기 전 "사용자 상세" 로 한 번 보내고 이름이 확정된 뒤에는 `pathname`, `search` 가 같아서 다시 보내지 않는다. 즉 페이지뷰에는 일반 제목이 실리고 `document.title` 만 나중에 갱신된다. 분석에 정확한 제목이 필요하면 데이터가 올 때까지 이벤트를 미루거나, 제목을 `page_title` 에 쓰지 않고 경로 패턴(`/users/:id`)으로 집계하는 쪽이 낫다. 사용자 이름을 분석 도구에 보내는 것은 개인정보 문제도 걸리므로 후자를 권한다.

effect 실행 순서도 알아 두어야 한다. React 에서 자식 컴포넌트의 effect 는 부모보다 먼저 실행된다. 루트 레이아웃에서 `useLocation` 을 구독해 페이지뷰를 보내고 각 페이지가 제목을 바꾸는 구조라면, 페이지 컴포넌트가 이미 마운트되어 있을 때는 우연히 순서가 맞는다. `React.lazy` 와 `Suspense` 로 청크를 늦게 받는 라우트는 레이아웃 effect 가 먼저 돌아 옛 제목을 싣는다. 순서에 기대는 구조는 코드 분할을 도입하는 날 조용히 깨진다.

## 페이지뷰를 누가 보내는가

분석 도구마다 방식이 다르지만 GA4 를 기준으로 한다. 페이지뷰를 보내는 주체가 최대 네 곳이고, 이들이 겹치면 중복이, 모두 빠지면 누락이 생긴다.

```mermaid
flowchart LR
    subgraph 발생원
        S1["gtag config<br/>(첫 로드 자동)"]
        S2["GA4 향상된 측정<br/>(history 변경 감지)"]
        S3["라우트 effect<br/>(직접 전송)"]
        S4["StrictMode 개발 모드<br/>(effect 2회)"]
    end
    S1 --> E["GA4 page_view"]
    S2 --> E
    S3 --> E
    S4 -->|"S3 를 두 번 실행"| S3
```

GA4 향상된 측정에는 "브라우저 기록 이벤트에 따른 페이지 변경" 옵션이 있다. 켜져 있으면 gtag.js 가 `pushState` 를 감지해 알아서 `page_view` 를 보낸다. 이때 직접 보내는 코드까지 넣으면 라우트마다 이벤트가 두 개 나간다. 자동 감지는 `pushState` 가 호출된 시점에 반응하는데 그 시점에는 아직 `document.title` 이 안 바뀌어 있다. 그래서 DebugView 에서 같은 경로에 이벤트가 둘 찍히고 하나의 `page_title` 이 이전 페이지의 것이라면 이 경우를 의심한다. 이 동작은 GA 관리 화면의 설정과 Debug 화면에서 확인할 항목이라, 코드만 보고 단정할 수 없다.

직접 보내기로 했다면 두 가지를 끈다.

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){ dataLayer.push(arguments); }
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXX', { send_page_view: false });
</script>
```

`send_page_view: false` 는 gtag 가 설정 시점에 자동으로 보내는 페이지뷰를 끈다. 향상된 측정의 history 감지는 GA 관리 화면(데이터 스트림, 향상된 측정 설정)에서 따로 꺼야 한다. 둘을 서로 대신하는 옵션이 아니다. 반대 방향으로 가도 된다. 향상된 측정에 맡기고 직접 전송 코드를 지우는 쪽이 구현은 가장 적다. 대신 제목 타이밍과 리다이렉트 처리를 통제할 수 없다.

위 스니펫이 `gtag` 를 `dataLayer.push` 로 정의한 이유도 있다. React effect 가 gtag.js 로드보다 먼저 실행되면 `window.gtag` 자체가 없어서 첫 페이지뷰가 조용히 사라진다. `window.gtag?.()` 의 옵셔널 체이닝은 에러를 막지만 이벤트가 사라진 것도 가린다. 인라인 스니펫으로 `gtag` 함수를 먼저 정의하면 스크립트가 늦게 와도 `dataLayer` 에 쌓였다가 한꺼번에 전송된다.

### 중복이 생기는 사례

- **개발 모드 StrictMode.** React 개발 모드는 마운트 때 effect 를 한 번 더 실행한다. 이벤트 하나가 둘 나간다. 위 `usePageMeta` 의 `lastSent` ref 는 StrictMode 의 이중 실행에서도 값이 유지되므로 두 번째가 걸러진다. 프로덕션에서는 안 생기니, "개발할 때만 두 배"라면 이 경우다.
- **`useLocation` 객체를 의존성에 넣은 경우.** `[location]` 으로 걸면 `location.key` 가 바뀔 때마다 실행된다. 같은 URL 로 `navigate` 를 다시 불러도, `state` 만 바꿔도 이벤트가 나간다. `pathname`, `search` 로 의존성을 쪼개 둔다.
- **리다이렉트.** `/` 로 들어오면 `<Navigate to="/dashboard" replace />` 로 보내는 앱은 라우트가 두 번 매칭된다. 레이아웃에서 위치 변경을 구독하면 `/` 와 `/dashboard` 로 이벤트가 두 개 나간다. 위 코드처럼 페이지 컴포넌트에서 보내면 리다이렉트 라우트는 `usePageMeta` 를 호출하지 않아 한 번만 나간다.
- **쿼리 파라미터 변경.** 목록 화면의 정렬, 필터를 URL 에 반영하면 클릭할 때마다 페이지뷰가 올라간다. 정렬 변경을 페이지뷰로 셀지는 팀이 정할 일이다. 세지 않기로 했다면 `search` 를 의존성에서 빼고 `pathname` 만 쓴다. 쓰는 쪽과 분석을 보는 쪽이 이 기준을 합의하지 않으면 숫자가 서로 안 맞는다.

### 누락이 생기는 사례

중복보다 누락이 찾기 어렵다. 숫자가 줄어도 눈에 안 띄기 때문이다.

- **첫 진입을 건너뛴 경우.** `send_page_view: false` 로 자동 전송을 끄고, "처음 한 번은 gtag 가 보내니까" 라는 생각에 effect 에서 최초 실행을 건너뛰면 아무도 안 보낸다. 포커스 이동에서는 최초 로드를 건너뛰어야 했지만 페이지뷰는 반대다. 최초 로드도 보내야 한다.
- **`gtag` 가 아직 없는 경우.** 위에서 다룬 로드 순서 문제다.
- **중복 방지 키를 너무 넓게 잡은 경우.** `lastSent` 를 레이아웃 같은 오래 사는 컴포넌트에 두고 `pathname` 만 비교하면, 목록의 정렬 파라미터만 바뀌는 이동이나 `/users` 에서 `/users` 로 다시 들어오는 이동이 전부 걸러진다. 막고 싶은 것은 같은 전환의 중복 실행이지 같은 경로로의 재방문이 아니다. 키는 페이지 컴포넌트가 마운트될 때마다 새로 만들어지는 곳(위 `usePageMeta` 의 ref)에 둔다.
- **동의 배너 이전의 이벤트.** 쿠키 동의를 받은 뒤에만 분석을 켜는 구조에서, 동의 전에 일어난 첫 페이지뷰는 버려진다. 동의 직후 현재 경로로 페이지뷰를 한 번 보내는 코드가 필요하다.

## 스크롤

스크롤 복원과 뒤로가기의 `history.scrollRestoration` 동작은 [클라이언트 라우팅과 History API](Client_Side_Routing_History_API.md) 의 "스크롤 위치" 절에서 다뤘다. 여기서는 라우트 전환 순서에서 걸리는 부분만 짚는다.

`window.scrollTo(0, 0)` 은 문서 스크롤만 맨 위로 보낸다. 레이아웃이 `main { overflow: auto; height: 100vh }` 처럼 본문 컨테이너에 스크롤을 둔 앱은 이 호출이 아무 일도 하지 않는다. 컨테이너 안쪽을 500px 스크롤한 뒤 `scrollTo(0, 0)` 을 불렀을 때 `scrollTop` 은 500 그대로였다. 관리자 콘솔은 사이드바를 고정하려고 이런 구조를 쓰는 경우가 많아서, 전환 후 상세 화면이 중간에서 시작하는 버그가 여기서 난다. 스크롤하는 요소를 직접 지정해야 한다.

```ts
export function resetScroll(hash: string) {
  if (hash) {
    document.getElementById(decodeURIComponent(hash.slice(1)))?.scrollIntoView();
    return;
  }
  window.scrollTo(0, 0);
  document.querySelector<HTMLElement>('[data-scroll-root]')?.scrollTo(0, 0);
}
```

URL 에 해시가 있으면 맨 위로 보내지 않고 해당 요소로 간다. 해시를 처리하지 않으면 `/docs#install` 같은 링크가 항상 맨 위에서 열린다. 한글 앵커가 `%EC%84%A4...` 로 인코딩되어 들어오므로 `decodeURIComponent` 가 필요하다.

포커스를 `preventScroll: true` 로 옮겼으니 스크롤과 포커스는 서로 간섭하지 않는다. 순서를 스크롤이 먼저, 포커스가 나중으로 둔 것은 습관적인 선택이다. 포커스가 먼저여도 문제가 없다.

## 전환 중 로딩 표시

라우트를 바꾸면서 코드 청크나 데이터를 기다리는 동안 화면은 옛 페이지 그대로다. 사용자는 클릭이 먹혔는지 알 수 없고 한 번 더 누른다. 위치 변경을 비동기로 처리하는 라우터에서는 전환 중 상태가 따로 있다.

```tsx
import { useNavigation } from 'react-router-dom';

function NavProgress() {
  const navigation = useNavigation();
  const busy = navigation.state !== 'idle';
  const [show, setShow] = useState(false);

  useEffect(() => {
    if (!busy) { setShow(false); return; }
    const t = setTimeout(() => setShow(true), 200);   // 200ms 안에 끝나면 안 보인다
    return () => clearTimeout(t);
  }, [busy]);

  return show ? <div className="nav-progress" role="progressbar" aria-label="페이지 로딩 중" /> : null;
}
```

바로 보여주지 않고 200ms 를 기다리는 이유는 대부분의 전환이 그 안에 끝나기 때문이다. 즉시 표시하면 진행 막대가 매 클릭마다 깜박이고, 오히려 느린 앱처럼 보인다. 지연 시간은 체감으로 정하되 100ms 미만이면 깜박임이 남고 500ms 를 넘으면 클릭이 먹혔는지 불안해진다.

`main` 에 `aria-busy="true"` 를 걸어 두는 방법도 있지만, 스크린 리더가 이 값으로 실제 무엇을 하는지는 구현에 따라 다르다. 접근성 목적이라면 시각 막대와 별개로 live region 에 "로딩 중" 문구를 넣는 쪽이 확실하다. 로딩 안내가 끝난 뒤의 "이동했습니다" 안내가 이어서 읽히므로 `polite` 로 두면 앞 안내가 끝날 때까지 기다렸다 읽는다.

로딩이 끝나면 포커스 이동과 안내 순서를 지켜야 한다. 위 시퀀스 다이어그램의 `V-->>R: 렌더 완료` 가 포커스 이동의 트리거다. `navigation.state` 가 `idle` 로 돌아온 시점이 아니라 새 라우트 컴포넌트가 DOM 에 붙은 뒤여야 한다. 라우터가 `idle` 을 알려도 `Suspense` 경계 안에서 아직 폴백이 보이는 경우가 있어서, 포커스 대상은 `useEffect` 안에서 `h1` 을 조회해 찾는다.

## View Transitions API 와 같이 쓸 때

`document.startViewTransition()` 은 화면 전환에 크로스페이드나 공유 요소 애니메이션을 붙인다. 위 항목들과 얽히는 지점이 있어서 따로 정리한다.

```mermaid
sequenceDiagram
    participant R as 라우터
    participant B as 브라우저
    participant C as 콜백(DOM 갱신)
    participant F as 포커스·안내

    R->>B: startViewTransition(callback)
    B->>B: 현재 화면 스냅샷
    B->>C: callback 호출 (비동기)
    C-->>B: DOM 갱신 완료(Promise 해결)
    B->>B: 새 화면 스냅샷
    B-->>R: updateCallbackDone
    R->>F: 포커스 이동, 안내, 페이지뷰
    B-->>R: ready (애니메이션 시작)
    B-->>R: finished (애니메이션 종료)
```

첫째, 콜백은 동기로 불리지 않는다. `startViewTransition` 직후에 변수를 확인했더니 콜백이 아직 호출되지 않은 상태였고, `updateCallbackDone` 을 기다린 뒤에야 호출되어 있었다. 이 직후에 `focus()` 나 `document.title` 설정을 쓰면 옛 화면을 상대로 실행된다. 포커스, 제목, 페이지뷰는 `await transition.updateCallbackDone` 뒤에 둔다. 애니메이션이 끝나는 `finished` 까지 기다릴 필요는 없다. 애니메이션이 300ms 면 그만큼 포커스 이동이 늦어서 스크린 리더 안내가 끊겨 들린다.

둘째, 콜백 안에서 DOM 이 실제로 바뀌어야 한다. React 상태 갱신은 배치되어 나중에 DOM 에 반영되므로, 콜백이 `navigate(to)` 만 부르고 바로 끝나면 브라우저는 "새 화면 스냅샷"을 옛 화면과 같은 상태에서 찍는다. 전환이 아무 변화 없는 크로스페이드가 되거나, 애니메이션이 끝난 뒤 갑자기 화면이 바뀐다. `flushSync` 로 동기 렌더시킨다.

```tsx
import { flushSync } from 'react-dom';

function go(to: string) {
  if (!document.startViewTransition) { navigate(to); return; }   // 미지원 브라우저

  const t = document.startViewTransition(() => {
    flushSync(() => navigate(to));
  });
  t.updateCallbackDone.then(() => {
    moveFocusToHeading();
    resetScroll(location.hash);
  });
}
```

그러나 데이터 로딩이나 `React.lazy` 를 쓰는 라우트는 `flushSync` 로도 새 화면 내용이 한 번에 안 나온다. 청크가 아직 안 와서 `Suspense` 폴백이 먼저 그려지기 때문이다. 이런 라우트에 View Transitions 를 억지로 붙이면 폴백 스피너로 전환되는 애니메이션이 되고, 진짜 화면은 애니메이션이 끝난 뒤에 나온다. 청크를 미리 받아 두거나(링크 hover 시 prefetch), 전환을 적용할 라우트를 골라서 쓴다. React Router 는 `Link` 에 `viewTransition` 속성을 제공한다(버전에 따라 `unstable_viewTransition`). 어떤 방식으로 감싸는지는 사용 중인 버전의 문서를 확인해야 한다.

셋째, 콜백이 느리면 전환이 버려진다. 콜백이 6초 걸리는 경우를 돌렸더니 `ready` 가 **4011ms 에 `TimeoutError`** 로 거부됐다. 그 뒤에도 콜백은 끝까지 실행되어 DOM 은 정상적으로 갱신되고 `finished` 도 정상 해결된다. 즉 화면은 바뀌지만 애니메이션만 없다. `ready` 를 `await` 하는 코드는 이때 예외를 받으므로, `ready` 에 `catch` 를 달지 않으면 unhandled rejection 이 콘솔에 남는다. 네트워크가 느린 환경의 사용자에게서만 보이는 에러라 재현이 어렵다. 포커스와 페이지뷰는 `ready` 가 아닌 `updateCallbackDone` 에 걸어 두면 이 예외와 무관하게 동작한다.

넷째, 연속 호출이다. 전환 중에 다른 링크를 누르면 앞 전환은 건너뛰어진다. 앞의 콜백은 그대로 끝까지 실행되므로 DOM 갱신은 사라지지 않는다. 다만 앞 전환의 `updateCallbackDone.then(...)` 이 두 번 실행되어 포커스 이동과 페이지뷰가 중복될 수 있다. 앞서 `lastSent` 같은 중복 방지 장치가 이 경우에도 유효하다.

다섯째, 움직임을 줄이는 사용자 설정을 따른다. 전정 장애가 있는 사용자는 화면 전환 애니메이션이 어지러움을 일으킬 수 있어서 OS 의 "동작 줄이기" 설정을 켠다. 이 설정은 `prefers-reduced-motion` 미디어 쿼리로 읽을 수 있고, View Transitions 는 자동으로 반영하지 않는다.

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none !important;
  }
}
```

## 한 곳에 모으기

지금까지의 항목을 라우트 변경 한 지점에서 순서대로 호출하면 이렇게 된다. 라우터 라이브러리가 달라도 형태는 같다.

```ts
// onRouteChange.ts — 새 라우트가 DOM 에 붙은 뒤 한 번 호출한다
export function onRouteChange({ title, pathname, hash }: {
  title: string; pathname: string; hash: string;
}) {
  document.title = `${title} | YG Console`;
  resetScroll(hash);
  moveFocusToHeading();
  announceRoute(title);          // 포커스를 옮기지 않은 화면에서만 호출한다
  sendPageView(pathname);        // 같은 경로가 직전과 같으면 내부에서 건너뛴다
}
```

개발 중에 확인해 볼 만한 것은 두 가지다. 마우스 없이 키보드만 써서 사이드바 링크를 눌러 본다. Enter 를 누른 뒤 Tab 한 번에 본문의 첫 요소로 가면 포커스 이동이 정상이다. 그리고 GA4 DebugView(또는 `dataLayer` 를 콘솔에서 출력)를 켜 두고 페이지를 세 번 이동해서 `page_view` 가 정확히 세 번 나오고 각각의 `page_title` 이 이동한 페이지의 것인지 본다. 이 두 가지가 맞으면 나머지 문제는 대부분 이 순서의 어느 지점이 어긋난 것이다.
