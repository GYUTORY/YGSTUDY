---
title: SPA 인증 토큰 처리
tags: [frontend, auth, security, jwt, javascript]
updated: 2026-12-09
---

# SPA 인증 토큰 처리

로그인한 상태에서 F5 를 누르면 로그인 화면으로 돌아간다. 액세스 토큰을 JS 변수에 두었으니 새로고침으로 날아간 것이고, 보안 얘기를 읽고 localStorage 에서 메모리로 옮긴 사람이 가장 먼저 겪는 증상이다. 이걸 고치려고 refresh 쿠키로 조용히 재발급을 붙이면 다음 문제가 줄줄이 나온다.

- 대시보드를 열면 API 가 동시에 5개 나가는데 토큰이 만료되어 있으면 401 이 5개 돌아오고, refresh 가 5번 호출된다. refresh 토큰을 1회용으로 돌리는 서버(rotation)에서는 첫 번째만 성공하고 나머지는 "재사용 탐지"로 걸려 **세션 전체가 폐기된다.** 사용자는 아무것도 안 했는데 로그아웃된다.
- 개발 모드에서만 가끔 로그아웃된다. React Strict Mode 가 effect 를 두 번 실행해 부팅 refresh 가 두 번 나가기 때문이다.
- 탭 A 에서 로그아웃했는데 탭 B 는 계속 로그인 상태로 보인다.
- 새로고침할 때 로그인 화면이 0.3초 보였다가 대시보드로 바뀐다.

OAuth 흐름 자체(인가 코드, PKCE, 토큰 교환)는 이 문서에서 다루지 않는다. [O_Auth2_PKCE](../../Backend/Authentication/O_Auth2_PKCE.md) 와 [Refresh_Token_Rotation](../../Backend/Authentication/Refresh_Token_Rotation.md) 이 서버 쪽 규칙을 설명하고, 이 문서는 그 규칙을 브라우저에서 어떻게 지키는지만 적는다. 토큰이 유효해진 이후, 브라우저가 그 토큰을 들고 있는 동안 생기는 문제들이다.

## 토큰을 어디에 둘 것인가

저장 위치는 세 가지이고, 둘을 섞은 조합이 하나 더 있다. 위치마다 노출되는 공격이 다르다. XSS 와 CSRF 중 어느 쪽 문을 열어 두느냐의 문제다.

| 저장 위치 | XSS 로 값을 읽을 수 있는가 | CSRF 에 노출되는가 | 새로고침 후 | 비고 |
|---|---|---|---|---|
| localStorage / sessionStorage | 읽힌다. 스크립트 한 줄로 유출 | 아니다. 자동 첨부가 안 된다 | 유지 | 유출된 토큰은 만료까지 공격자 서버에서 쓰인다 |
| JS 메모리(모듈 변수) | 변수에 직접 접근은 어렵지만, 같은 페이지에서 실행되는 스크립트가 `fetch` 를 부르거나 refresh 를 호출해 토큰을 다시 받아낼 수 있다 | 아니다 | 사라진다 | 부팅 재발급이 필수 |
| HttpOnly 쿠키(액세스 토큰) | 값은 못 읽는다. 요청은 보낼 수 있다 | 노출된다. SameSite 와 CSRF 방어가 필요하다 | 유지 | 서버가 쿠키에서 토큰을 읽는다 |
| 메모리(액세스) + HttpOnly 쿠키(refresh) | refresh 쿠키 값은 못 읽는다 | refresh 엔드포인트 하나만 노출된다 | 부팅 때 재발급 | 이 문서가 다루는 조합 |

표에서 놓치기 쉬운 부분은 메모리 칸이다. 메모리에 두면 XSS 에 안전하다는 설명을 자주 보는데, 정확하지 않다. XSS 로 스크립트가 실행되는 순간 공격자는 로그인한 사용자의 브라우저 안에서 `fetch('/api/...', { credentials: 'include' })` 를 그대로 호출할 수 있고, 같은 방식으로 `/auth/refresh` 를 호출해 새 액세스 토큰을 받아낼 수도 있다. 메모리 저장이 막는 것은 "토큰을 자기 서버로 가져가 XSS 가 고쳐진 뒤에도 쓰는" 시나리오다. 탭이 열려 있는 동안의 피해는 막지 못한다.

그래서 저장 위치를 고르는 기준은 "무엇이 안전한가"가 아니고 "털렸을 때 피해가 어디까지 가는가"다.

- localStorage 에 액세스 토큰만 두는 경우: 토큰 수명(보통 15분~1시간) 동안 어디서든 쓸 수 있다. refresh 토큰까지 두면 refresh 수명(수일~수주) 동안이다.
- 메모리에 액세스 토큰, HttpOnly 쿠키에 refresh 토큰: 유출 가능한 것이 액세스 토큰뿐이고, 그것도 탭이 열려 있을 때 XSS 가 직접 읽어 가야 한다. 공격이 성립해도 피해 시간이 가장 짧다.
- HttpOnly 쿠키에 액세스 토큰: XSS 로 값은 못 가져가지만 CSRF 방어를 API 전체에 걸어야 한다. 엔드포인트가 수십 개면 방어를 빠뜨리는 곳이 생긴다.

이 문서는 마지막 조합(메모리 + refresh 쿠키)을 기준으로 한다. CSRF 에 노출되는 면이 `/auth/refresh` 와 `/auth/logout` 두 개로 줄어서 방어를 빠짐없이 걸 수 있다.

### refresh 쿠키 속성

```http
Set-Cookie: refresh=eyJ...; HttpOnly; Secure; SameSite=Strict; Path=/auth; Max-Age=1209600
Set-Cookie: has_session=1; Secure; SameSite=Lax; Path=/; Max-Age=1209600
```

`Path=/auth` 는 refresh 쿠키가 `/auth/` 아래 요청에만 붙게 한다. `/auth/refresh` 로만 좁히면 로그아웃 때 `/auth/logout` 에 쿠키가 안 가서 서버가 어떤 refresh 토큰을 폐기해야 할지 모른다. 이 실수가 꽤 흔하다.

`has_session` 은 HttpOnly 가 아닌 힌트 쿠키다. 토큰이 아니라 "이 브라우저에 로그인 흔적이 있다"는 표시고, 이유는 뒤의 라우트 가드 절에서 나온다.

CSRF 쪽은 세 겹으로 막는다.

1. `SameSite=Strict` — 다른 사이트에서 시작된 요청에는 쿠키가 안 붙는다.
2. `/auth/refresh` 는 커스텀 헤더(`X-Requested-With: spa`)가 없으면 거부한다. 커스텀 헤더가 붙은 cross-origin 요청은 preflight 를 거치고, CORS 설정이 맞으면 공격자 사이트는 통과하지 못한다.
3. `Origin` 헤더가 허용 목록에 있는지 서버가 확인한다.

프런트와 API 가 서로 다른 사이트(`app.example.com` 과 `api.other.com`)면 `SameSite=Strict` 쿠키는 fetch 에 붙지 않는다. 이 경우 `SameSite=None; Secure` 로 가야 하는데, 방어가 위의 2, 3번으로 줄어든다. 가능하면 API 를 같은 등록 도메인(`api.example.com`) 아래 두는 편이 낫다.

## 부팅할 때 조용히 재발급하기

앱이 뜨면 메모리에는 토큰이 없다. 라우터가 첫 화면을 그리기 전에 `/auth/refresh` 를 한 번 호출해서 쿠키가 살아 있으면 액세스 토큰을 받고, 죽어 있으면 비로그인으로 판단한다.

```mermaid
sequenceDiagram
    participant U as 브라우저 탭
    participant App as SPA
    participant API as API 서버
    U->>App: index.html 과 JS 로드
    App->>App: status = unknown, has_session 힌트 확인
    App->>API: POST /auth/refresh (refresh 쿠키 자동 첨부)
    alt 쿠키 유효
        API-->>App: 200 accessToken 과 새 refresh 쿠키
        App->>App: 메모리에 토큰 저장, status = authenticated
        App->>API: GET /me
        API-->>App: 200 사용자 정보
    else 쿠키 없음 또는 만료
        API-->>App: 401
        App->>App: status = anonymous
        App->>U: 로그인 화면
    end
```

위 그림에서 `status = unknown` 구간이 중요하다. refresh 응답이 오기 전까지 앱은 사용자가 로그인했는지 모른다. 이 상태를 `false` 로 취급하면 뒤의 라우트 가드 절에서 설명할 깜빡임이 생긴다.

토큰 저장소와 refresh 함수는 모듈 하나에 둔다. 모듈 변수가 곧 메모리 저장소다.

```js
// auth/token.js
let accessToken = null;
let refreshing = null;

export class AuthError extends Error {
  constructor(status) {
    super(`auth failed ${status}`);
    this.status = status;
  }
}

export const getToken = () => accessToken;
export const setToken = (t) => { accessToken = t; };

export function refreshOnce() {
  if (!refreshing) {
    refreshing = fetch('/auth/refresh', {
      method: 'POST',
      credentials: 'include',
      headers: { 'X-Requested-With': 'spa' },
    })
      .then(async (res) => {
        if (!res.ok) throw new AuthError(res.status);
        const { accessToken: next } = await res.json();
        accessToken = next;
        return next;
      })
      .catch((e) => { accessToken = null; throw e; })
      .finally(() => { refreshing = null; });
  }
  return refreshing;
}
```

`refreshOnce` 가 호출될 때 이미 진행 중인 요청이 있으면 그 Promise 를 그대로 돌려준다. 이 한 줄(`if (!refreshing)`)이 부팅 refresh 의 중복과 뒤에 나올 동시 401 을 둘 다 막는다. 부팅 코드와 401 처리 코드가 같은 함수를 부르기만 하면 된다.

Strict Mode 의 이중 effect 는 이 구조에서 문제가 되지 않는다. 모의 서버(refresh 토큰 1회용, 재사용 시 폐기)에 `refreshOnce()` 를 두 번 동시에 불러 보면 서버 호출은 1번이고 두 호출이 같은 토큰을 받는다. 반대로 `fetch('/auth/refresh')` 를 컴포넌트 effect 안에 직접 쓰면 같은 서버에서 3번 연타했을 때 첫 번째만 200 이고 나머지는 401 이며 서버는 세션을 폐기 상태로 돌린다.

부팅 상태를 들고 있는 저장소는 React 에 묶이지 않게 구독 형태로 만든다.

```js
// auth/store.js
import { refreshOnce, AuthError } from './token';

let status = 'unknown'; // unknown | authenticated | anonymous | error
let booting = null;
const listeners = new Set();

export const setStatus = (s) => { status = s; listeners.forEach((l) => l()); };
export const getStatus = () => status;
export const subscribe = (l) => (listeners.add(l), () => listeners.delete(l));

const hasHint = () => document.cookie.includes('has_session=1');

export const resetBootstrap = () => { booting = null; };

export function bootstrap() {
  booting ??= (async () => {
    if (status === 'error') setStatus('unknown');
    if (!hasHint()) return setStatus('anonymous');
    try {
      await refreshOnce();
      setStatus('authenticated');
    } catch (e) {
      if (e instanceof AuthError) return setStatus('anonymous');
      booting = null;
      setStatus('error');
    }
  })();
  return booting;
}
```

`catch` 가 두 갈래인 이유가 있다. refresh 가 401 을 받으면 쿠키가 죽은 것이니 비로그인이 맞다. 네트워크가 끊겼거나 서버가 5xx 를 낸 경우는 쿠키가 멀쩡할 수 있는데, 이걸 비로그인으로 처리하면 와이파이가 순간 끊긴 사용자가 로그인 화면으로 쫓겨난다. `error` 상태로 두고 재시도 버튼을 보여 준다. `booting = null` 은 재시도할 때 같은 실패한 Promise 가 재사용되지 않게 하는 초기화다.

## 동시에 401을 받으면

액세스 토큰이 만료된 상태에서 요청이 여러 개 나가면 전부 401 을 받는다. 처리 방식은 두 가지다. 요청마다 각자 refresh 를 부르거나, 첫 401 이 refresh 를 시작하고 나머지는 그 결과를 기다리거나. 앞쪽은 rotation 서버에서 반드시 깨진다. 아래 그림은 뒤쪽이다.

```mermaid
sequenceDiagram
    participant A as 요청 A
    participant B as 요청 B
    participant C as 요청 C
    participant I as refreshOnce
    participant API as API 서버
    A->>API: GET /orders (토큰 t1)
    B->>API: GET /me (토큰 t1)
    C->>API: GET /cart (토큰 t1)
    API-->>A: 401
    API-->>B: 401
    API-->>C: 401
    A->>I: refreshOnce()
    I->>API: POST /auth/refresh
    B->>I: refreshOnce() 진행 중이라 같은 Promise
    C->>I: refreshOnce() 진행 중이라 같은 Promise
    API-->>I: 200 토큰 t2
    I-->>A: t2
    I-->>B: t2
    I-->>C: t2
    A->>API: GET /orders (토큰 t2)
    B->>API: GET /me (토큰 t2)
    C->>API: GET /cart (토큰 t2)
```

서버 호출은 `POST /auth/refresh` 한 번이고, B 와 C 는 A 가 시작한 같은 Promise 를 기다린다. 흔히 "큐"라고 부르는 구현(실패한 요청의 resolve 콜백을 배열에 쌓았다가 refresh 가 끝나면 순회)은 Promise 를 공유하는 이 방식과 결과가 같고 코드만 길다. 배열을 직접 관리하다 보면 refresh 가 실패했을 때 배열을 비우는 것을 빠뜨려서 대기 요청이 영원히 pending 으로 남는 버그가 생긴다. Promise 공유에서는 reject 가 대기 중인 전원에게 자동으로 전달된다.

### fetch 래퍼

```js
// auth/api.js
import { getToken, refreshOnce } from './token';

export async function apiFetch(path, init = {}) {
  const send = (token) =>
    fetch(path, {
      ...init,
      headers: { ...init.headers, ...(token && { Authorization: `Bearer ${token}` }) },
    });

  const used = getToken();
  let res = await send(used);
  if (res.status !== 401) return res;

  const current = getToken();
  const next = current && current !== used ? current : await refreshOnce();
  return send(next);
}
```

`current !== used` 분기가 이 코드에서 가장 놓치기 쉬운 부분이다. 요청 A 가 토큰 t1 으로 나가 서버에서 오래 걸리는 동안, 다른 요청이 401 을 받고 refresh 를 끝내서 메모리 토큰이 t2 로 바뀌었다고 하자. A 는 t1 로 나갔으니 나중에 401 을 받는다. 이때 A 가 무조건 `refreshOnce()` 를 호출하면 이미 갱신이 끝난 뒤에 refresh 를 한 번 더 부르게 되고, rotation 서버에서는 이것도 불필요한 회전이다. 요청을 보낼 때 쓴 토큰(`used`)을 기억해 두었다가, 지금 메모리 토큰이 다르면 refresh 없이 새 토큰으로 재시도만 한다. 모의 서버에서 느린 요청을 t1 로 보내고 중간에 토큰을 t2 로 바꿔 보면 refresh 호출 0번에 200 으로 끝난다.

401 을 받은 뒤의 분기는 아래와 같다. `used` 와 `current` 를 비교하는 마름모에서 refresh 를 부르는 쪽과 건너뛰는 쪽이 갈린다.

```mermaid
flowchart TD
    S["요청을 토큰 used 로 전송"] --> R{"응답이 401 인가"}
    R -- 아니오 --> OK["응답 반환"]
    R -- 예 --> C{"메모리 토큰 current 가 used 와 다른가"}
    C -- 예 --> N["refresh 없이 current 로 재시도"]
    C -- 아니오 --> F["refreshOnce 호출 후 새 토큰으로 재시도"]
    N --> E["재시도 결과를 호출자에게 반환"]
    F --> E
```

재시도는 한 번만 한다. 위 코드는 `send(next)` 의 결과를 그대로 돌려주므로 재시도 후에도 401 이면 호출자가 받는다. 루프가 생길 자리가 없다.

refresh 가 실패하면(`refreshOnce` 가 `AuthError` 로 reject) 대기 중이던 요청 A, B, C 가 전부 같은 에러로 reject 되고 메모리 토큰은 null 이 된다. 이때 `apiFetch` 를 쓰는 호출자들이 각자 에러 처리를 하게 두면 로그인 화면 이동이 세 번 일어난다. 에러를 한 곳에서 받아 `setStatus('anonymous')` 하는 편이 낫다. 라우트 가드가 status 를 구독하고 있으므로 한 번 바뀌면 가드가 알아서 로그인으로 보낸다.

### axios 인터셉터

axios 를 쓰면 같은 로직을 인터셉터로 건다. 주의할 점은 refresh 호출에 쓰는 클라이언트를 인터셉터가 없는 별도 인스턴스로 만들어야 한다는 것이다. 같은 인스턴스를 쓰면 refresh 가 401 을 받을 때 인터셉터가 다시 refresh 를 부르는 무한 루프가 된다.

```js
import axios from 'axios';
import { getToken, setToken, AuthError } from './token';

export const api = axios.create({ withCredentials: true });
const refreshClient = axios.create({ withCredentials: true });

let refreshing = null;
function refreshOnce() {
  refreshing ??= refreshClient
    .post('/auth/refresh', null, { headers: { 'X-Requested-With': 'spa' } })
    .then((res) => { setToken(res.data.accessToken); return res.data.accessToken; })
    .catch((e) => { setToken(null); throw new AuthError(e.response?.status); })
    .finally(() => { refreshing = null; });
  return refreshing;
}

api.interceptors.request.use((config) => {
  const token = getToken();
  config.metadata = { token };
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

api.interceptors.response.use(undefined, async (error) => {
  const { config, response } = error;
  if (response?.status !== 401 || config._retried) throw error;
  config._retried = true;

  const used = config.metadata?.token;
  const current = getToken();
  const next = current && current !== used ? current : await refreshOnce();
  config.headers.Authorization = `Bearer ${next}`;
  return api(config);
});
```

`config._retried` 플래그로 한 요청당 재시도를 한 번으로 제한하고, `config.metadata.token` 에 요청 시점의 토큰을 적어 두어 fetch 래퍼의 `used` 와 같은 역할을 하게 한다. axios 1.22.0 에서 동시 요청 3개가 401 을 받는 경우 refresh 1번에 세 요청 전부 200 이었고, 재시도 후에도 서버가 401 을 주면 에러가 호출자에게 그대로 올라가고 refresh 는 더 호출되지 않았다.

이 코드는 `refreshOnce` 가 `token.js` 의 것과 별개로 또 있다. 한 프로젝트에서 fetch 와 axios 를 섞어 쓴다면 `refreshOnce` 를 하나로 합쳐야 한다. 둘이 따로 있으면 각자 한 번씩, 동시에 두 번 호출된다.

## 탭이 여러 개일 때

refresh 쿠키는 탭이 공유하고 액세스 토큰은 탭마다 따로다. 이 비대칭에서 두 가지 문제가 나온다.

### 로그아웃 동기화

탭 A 에서 로그아웃하면 서버가 refresh 토큰을 폐기하고 쿠키를 지운다. 탭 B 의 메모리에는 아직 유효한 액세스 토큰이 남아 있어서 만료될 때까지 API 가 계속 성공한다. 사용자가 다른 탭에서 로그아웃했는데 이 탭은 데이터를 계속 보여 주는 상황이다.

`BroadcastChannel` 로 같은 오리진의 탭끼리 메시지를 주고받는다.

```js
// auth/sync.js
import { setToken } from './token';
import { setStatus, bootstrap, resetBootstrap } from './store';

const channel = new BroadcastChannel('auth');

export function announceLogout() {
  channel.postMessage({ type: 'logout' });
}

export function announceLogin() {
  channel.postMessage({ type: 'login' });
}

channel.onmessage = ({ data }) => {
  if (data.type === 'logout') {
    setToken(null);
    setStatus('anonymous');
  }
  if (data.type === 'login') {
    resetBootstrap();
    bootstrap();
  }
};
```

메시지를 보낸 탭 자신은 받지 않는다. 같은 이름 채널 두 개를 열고 한쪽에서 보내면 반대쪽에만 도착하는 것을 확인했다. 그래서 로그아웃을 시작한 탭은 `announceLogout()` 과 별개로 자기 상태를 직접 바꿔야 한다.

로그아웃 함수의 순서가 중요하다.

```js
export async function logout() {
  await fetch('/auth/logout', { method: 'POST', credentials: 'include',
    headers: { 'X-Requested-With': 'spa' } });
  setToken(null);
  setStatus('anonymous');
  announceLogout();
}
```

`announceLogout()` 을 서버 호출보다 먼저 보내면 사고가 난다. 탭 B 가 메시지를 받기 전에 이미 나간 요청이 401 을 받고 `refreshOnce()` 를 부르는데, 서버가 아직 refresh 토큰을 폐기하기 전이면 **refresh 가 성공해서 세션이 되살아난다.** 로그아웃 요청이 끝난 뒤에 알리고, 알림을 받은 쪽은 `anonymous` 상태에서 refresh 를 부르지 않게 막아 둔다.

아래 그림은 올바른 순서다. 서버가 refresh 토큰을 폐기한 응답을 받은 뒤에야 탭 B 로 메시지가 나간다.

```mermaid
sequenceDiagram
    participant A as 탭 A
    participant API as API 서버
    participant B as 탭 B
    A->>API: POST /auth/logout
    API-->>A: 200 refresh 토큰 폐기와 쿠키 삭제
    A->>A: setToken null, status = anonymous
    A->>B: BroadcastChannel logout
    B->>B: setToken null, status = anonymous
    Note over B: 이후 refreshOnce 는 서버를 부르지 않고 reject
```

```js
// token.js 의 refreshOnce 맨 앞에 추가
import { getStatus } from './store';
if (getStatus() === 'anonymous') return Promise.reject(new AuthError(401));
```

(store 와 token 이 서로 import 하게 되므로 실제로는 status 를 token.js 쪽으로 옮기거나 콜백으로 주입하는 편이 순환 참조를 피한다.)

`login` 메시지는 반대 방향이다. 탭 B 가 로그인 화면에 있는 동안 탭 A 에서 로그인하면 쿠키가 생기므로, B 는 `bootstrap()` 을 다시 불러 조용히 로그인 상태가 된다. `booting` 이 이미 `anonymous` 로 끝난 Promise 를 들고 있어서 그냥 `bootstrap()` 만 부르면 아무 일도 일어나지 않는다. 그래서 `resetBootstrap()` 으로 먼저 비운다.

### storage 이벤트로 대체하기

15.4 이전 Safari 에는 `BroadcastChannel` 이 없다. 그런 브라우저까지 지원해야 하면 localStorage 의 `storage` 이벤트로 같은 일을 한다. 토큰을 넣는 것이 아니라 신호만 쓴다.

```js
export function announceLogout() {
  localStorage.setItem('auth:logout', String(Date.now()));
}

window.addEventListener('storage', (e) => {
  if (e.key === 'auth:logout') {
    setToken(null);
    setStatus('anonymous');
  }
});
```

값에 `Date.now()` 를 넣는 이유는 `storage` 이벤트가 값이 실제로 바뀔 때만 발생하기 때문이다. 같은 문자열을 두 번 쓰면 두 번째 로그아웃은 이벤트가 안 난다. 이 이벤트도 `BroadcastChannel` 처럼 쓴 탭 자신에게는 발생하지 않는다.

### 동시 refresh

두 탭이 동시에 열려 있고 둘 다 액세스 토큰이 만료되면 탭마다 `refreshOnce()` 가 한 번씩, 합쳐서 두 번 `/auth/refresh` 가 나간다. 모듈 변수는 탭 안에서만 공유되기 때문이다. 브라우저를 재시작해서 탭 5개가 한꺼번에 복원되는 경우가 가장 심하다. 부팅 refresh 가 5개 동시에 나가고 rotation 서버에서는 하나만 살아남는다.

`navigator.locks`(Web Locks API)로 탭 간에 refresh 를 직렬화할 수 있다. 락을 받은 뒤에 "기다리는 동안 다른 탭이 이미 갱신했는지"를 확인하는 것이 핵심이다. 아래 그림에서 탭 2 가 락을 받은 뒤 refresh 를 건너뛰는 지점을 보면 된다.

```mermaid
sequenceDiagram
    participant T1 as 탭 1
    participant T2 as 탭 2
    participant L as navigator.locks
    participant API as API 서버
    T1->>L: request auth-refresh
    L-->>T1: 락 획득
    T2->>L: request auth-refresh
    Note over T2,L: 탭 1 이 끝날 때까지 대기
    T1->>API: POST /auth/refresh
    API-->>T1: 200 토큰 t2
    T1->>T2: BroadcastChannel token t2
    T1->>L: 락 해제
    L-->>T2: 락 획득
    T2->>T2: accessToken 이 seen 과 다르므로 refresh 생략
```

```js
const channel = new BroadcastChannel('auth');
channel.onmessage = ({ data }) => {
  if (data.type === 'token') accessToken = data.token;
};

export function refreshOnce() {
  if (!refreshing) {
    const seen = accessToken;
    refreshing = navigator.locks
      .request('auth-refresh', async () => {
        if (accessToken && accessToken !== seen) return accessToken;
        const res = await fetch('/auth/refresh', { method: 'POST', credentials: 'include',
          headers: { 'X-Requested-With': 'spa' } });
        if (!res.ok) throw new AuthError(res.status);
        const { accessToken: next } = await res.json();
        accessToken = next;
        channel.postMessage({ type: 'token', token: next });
        return next;
      })
      .catch((e) => { accessToken = null; throw e; })
      .finally(() => { refreshing = null; });
  }
  return refreshing;
}
```

두 탭이 같은 이름(`auth-refresh`)의 락을 요청하면 한쪽이 끝날 때까지 다른 쪽은 락 콜백에 들어가지 못한다. 락 로직 자체는 같은 프로세스 안에서 순서대로 실행하는 대역으로 시험해서, 동시에 두 번 요청해도 서버 호출이 1번으로 끝나는 것을 확인했다. 실제 브라우저의 탭 간 락 동작은 직접 확인하지 못했다.

이 방식에는 구멍이 하나 있다. `token` 메시지가 대기 중인 탭에 도착하는 시점과 그 탭이 락을 받는 시점의 순서는 보장되지 않는다. 메시지가 먼저 오면 `accessToken` 이 바뀌어 있어서 refresh 를 건너뛰지만, 락이 먼저 풀리고 메시지가 늦으면 대기하던 탭이 refresh 를 한 번 더 부른다. 락만으로 완전히 막을 수는 없고, 서버에서 방금 사용된 refresh 토큰을 짧은 시간 동안 한 번 더 받아 주는 유예 설정이 마지막 방어선이다. [Refresh_Token_Rotation](../../Backend/Authentication/Refresh_Token_Rotation.md) 이 이 유예 구간을 다룬다.

액세스 토큰을 `BroadcastChannel` 로 보내도 되는지 걱정할 수 있는데, 같은 오리진의 탭끼리만 오가는 메시지이고 이미 같은 오리진 스크립트는 `/auth/refresh` 로 토큰을 받아낼 수 있으니 새로 열리는 공격 면은 없다.

## 라우트 가드가 깜빡이는 문제

가드를 가장 단순하게 쓰면 이렇게 된다.

```jsx
// 깜빡임이 생기는 버전
function RequireAuth({ children }) {
  const isLoggedIn = !!getToken();
  return isLoggedIn ? children : <Navigate to="/login" replace />;
}
```

부팅 직후 메모리 토큰은 항상 null 이므로 `isLoggedIn` 이 false 다. 로그인한 사용자도 새로고침하면 이 가드를 먼저 지나면서 `/login` 으로 리다이렉트되고, refresh 가 끝나면 다시 원래 화면으로 돌아온다. `/login` 을 잠깐 그리는 것이 깜빡임이다. 더 나쁜 경우는 `/login` 에서 "이미 로그인했으면 홈으로" 로직이 같이 있을 때다. 원래 보던 `/orders/123` 이 아니라 홈으로 가버려서 새로고침할 때마다 사용자의 위치가 날아간다.

원인은 "로그인하지 않음"과 "아직 모름"을 하나의 `false` 로 합쳤기 때문이다. 상태를 세 개로 나눈다.

```mermaid
stateDiagram-v2
    [*] --> unknown
    unknown --> authenticated: refresh 성공
    unknown --> anonymous: 힌트 쿠키 없음 또는 401
    unknown --> error: 네트워크 오류 또는 5xx
    authenticated --> anonymous: 로그아웃 또는 refresh 실패
    anonymous --> authenticated: 로그인 성공
    error --> unknown: 재시도
```

`unknown` 은 부팅 refresh 가 끝나기 전의 상태다. 가드는 이 상태에서 리다이렉트도, 보호된 화면 렌더도 하지 않고 중립 화면만 그린다.

```jsx
import { useSyncExternalStore } from 'react';
import { Navigate, useLocation } from 'react-router-dom';
import { getStatus, subscribe, bootstrap } from './auth/store';

export function RequireAuth({ children }) {
  const status = useSyncExternalStore(subscribe, getStatus);
  const location = useLocation();

  if (status === 'unknown') return <AppSkeleton />;
  if (status === 'error') return <RetryScreen onRetry={bootstrap} />;
  if (status === 'anonymous') {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }
  return children;
}

export function LoginRoute({ children }) {
  const status = useSyncExternalStore(subscribe, getStatus);
  const location = useLocation();

  if (status === 'unknown') return <AppSkeleton />;
  if (status === 'authenticated') {
    return <Navigate to={location.state?.from?.pathname ?? '/'} replace />;
  }
  return children;
}
```

`/login` 쪽에도 같은 처리가 필요하다. 로그인한 사용자가 북마크한 `/login` 으로 들어왔을 때 `unknown` 동안 로그인 폼을 그리면 폼이 보였다가 사라지는 반대 방향 깜빡임이 생긴다. 리다이렉트할 때 `state.from` 으로 원래 가려던 경로를 넘겨 두었다가 `authenticated` 가 되면 거기로 돌려보낸다.

`<AppSkeleton />` 은 헤더 틀과 본문 영역을 흉내 낸 자리 표시다. 스피너만 두면 로그인한 사용자 대부분에게는 레이아웃이 한 번 더 바뀌는 느낌이 난다. refresh 응답이 빨리 오면 스켈레톤은 거의 보이지 않고 지나간다.

### 힌트 쿠키를 쓰는 이유

비로그인 방문자가 사이트에 처음 들어오면 refresh 쿠키가 없다. 그런데도 부팅 때 `/auth/refresh` 를 부르면 401 이 돌아오고, 개발자 도구 콘솔에 빨간 에러가 찍히며 모니터링 도구가 이걸 에러로 집계한다. 방문자 대부분이 비로그인인 서비스에서는 401 로그가 큰 비중을 차지하게 된다.

refresh 쿠키는 HttpOnly 라서 JS 가 존재 여부를 알 수 없다. 서버가 로그인 응답에서 `has_session=1` 이라는 별도 쿠키를 같이 내려 주고, 부팅 때 이게 없으면 refresh 를 건너뛰고 바로 `anonymous` 로 간다. 이 쿠키에는 비밀이 없고, 위조해도 refresh 가 401 로 돌아올 뿐이다. 서버가 refresh 쿠키를 만료·폐기할 때 힌트도 같이 지워야 하고, 둘의 `Max-Age` 가 어긋나면 힌트는 있는데 refresh 는 죽은 상태가 되어 결국 401 한 번을 맞는다. 그래도 정상 경로에서 불필요한 401 은 사라진다.

## 남는 문제

- 액세스 토큰 수명이 짧을수록 부팅과 401 재발급이 잦아진다. 15분 수명이면 한 시간 사용하는 동안 4번쯤 재발급이 일어나고, 그때마다 요청 하나는 왕복 시간이 두 배가 된다. 요청을 보내기 직전에 만료 시각(`exp`)을 보고 미리 갱신하는 방법도 있지만, 시계가 어긋난 클라이언트에서는 `exp` 판단이 틀리므로 401 처리는 반드시 남겨 둬야 한다. JWT 구조는 [JWT_Structure](../../Backend/Authentication/JWT_Structure.md) 에 있다.
- 로그아웃해도 이미 발급된 액세스 토큰은 만료까지 유효하다. 즉시 무효화가 필요하면 서버 쪽 폐기 목록이 필요하고, 이는 [Token_Revocation](../../Backend/Authentication/Token_Revocation.md) 의 범위다.
- SSR 이나 BFF 를 두는 구조에서는 토큰을 브라우저에 아예 내려보내지 않을 수 있다. SPA 를 순수 CSR 로 둘지 서버를 끼울지는 [SPA 구조와 선택 기준](SPA_Architecture_And_Tradeoffs.md) 에서 정한다.
