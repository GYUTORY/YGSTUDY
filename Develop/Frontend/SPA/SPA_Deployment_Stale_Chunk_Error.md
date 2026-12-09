---
title: 배포 후 청크 로딩 실패
tags: [frontend, javascript, cdn, cache, devops]
updated: 2026-12-09
---

# 배포 후 청크 로딩 실패

배포한 직후에 "화면이 하얘졌다", "메뉴를 눌렀는데 아무 반응이 없다"는 제보가 들어온다. 새로고침하면 멀쩡하다. 로그를 열어 보면 `Failed to fetch dynamically imported module` 이나 `ChunkLoadError` 가 몇십 건씩 찍혀 있다. 코드는 바뀐 게 없고 재현도 안 된다. 개발자 PC 에서는 탭을 새로 열어 확인하니 당연히 안 보인다.

원인은 코드가 아니라 **배포 시점에 열려 있던 탭**이다. 그 탭은 옛 버전의 JS 를 메모리에 들고 있고, 서버에는 이미 옛 버전 파일이 없다. SPA 는 라우트를 처음 방문할 때 그 라우트의 청크를 받아 오는데, 탭이 열린 뒤에 배포가 끼면 그 요청이 404 를 맞는다. 이 문서는 이 상황을 실제 빌드로 재현하고, 서버 설정, 배포 순서, 클라이언트 복구 코드, 새 버전 안내까지 순서대로 정리한다.

재현은 Vite 5.4.21, Node 20.20.2, 헤드리스 Chromium(Playwright)으로 했다. 서버는 정적 파일을 내주는 Node 스크립트와 nginx 를 번갈아 썼다. 브라우저별 에러 메시지는 Chromium 에서만 직접 확인했고, Firefox 와 Safari 는 알려진 문구를 적었다.

## 에러가 어떻게 생겼는지

같은 사건이 번들러와 브라우저에 따라 다른 문구로 나온다. 로그 수집 쪽에서 필터를 걸 때 이 문구를 알아야 한다.

| 환경 | 에러 |
|---|---|
| Vite + Chrome/Edge | `TypeError: Failed to fetch dynamically imported module: https://.../assets/report-9VSeuCjx.js` |
| Vite + Firefox | `TypeError: error loading dynamically imported module` |
| Vite + Safari | `TypeError: Importing a module script failed.` |
| webpack | `ChunkLoadError: Loading chunk 123 failed.` (`name` 이 `ChunkLoadError`) |

Chrome 의 문구가 파일이 없는 경우와 MIME 이 틀린 경우에 똑같다는 점이 뒤에서 문제가 된다. 구분은 콘솔의 별도 줄에서 한다. 404 면 `Failed to load resource: ... 404`, HTML 이 대신 내려왔으면 `Expected a JavaScript-or-Wasm module script but the server responded with a MIME type of "text/html"` 이다.

## 해시 파일명과 삭제된 청크

번들러는 파일 내용으로 해시를 만들어 `report-9VSeuCjx.js` 처럼 이름을 붙인다. 내용이 바뀌면 이름이 바뀐다. 그래서 파일마다 `max-age=1년` 을 걸어도 안전하다. 이 구조 자체는 맞다.

문제는 배포 스크립트가 "새 빌드 결과물로 서버 디렉터리를 통째로 교체"하는 경우다. `rsync --delete`, `aws s3 sync --delete`, 컨테이너 이미지 교체가 다 여기에 속한다. 옛 해시 이름의 파일이 사라진다. 사용자가 열어 둔 탭의 진입 파일(`index-UxLDxCi5.js`)은 이미 메모리에 올라가 있고, 그 안에는 `import('./report-9VSeuCjx.js')` 라는 문자열이 박혀 있다. 라우트를 이동하는 순간 그 이름으로 요청이 나간다.

도식은 시간 순서다. 탭이 열린 뒤 배포가 끼고, 그 다음 이동할 때 실패한다.

```mermaid
sequenceDiagram
    participant U as 사용자 탭
    participant C as CDN
    participant O as 오리진
    U->>C: GET /
    C-->>U: index.html (v1)
    U->>C: GET /assets/index-v1.js
    C-->>U: 진입 번들 v1
    Note over U: 홈 화면 표시, 탭은 열린 채로 둔다
    Note over O: 배포 실행, assets 를 v2 로 교체, v1 청크 삭제
    U->>C: 라우트 이동 (report)
    U->>C: GET /assets/report-v1.js
    C->>O: 캐시 미스, 오리진 조회
    O-->>C: 404
    C-->>U: 404
    Note over U: Failed to fetch dynamically imported module
```

핵심은 탭이 v1 의 `index-v1.js` 를 이미 갖고 있다는 점이다. 서버에 새 index.html 이 올라가도 이 탭은 그걸 다시 받을 이유가 없다. SPA 는 페이지 이동에 문서를 새로 받지 않는다.

## 재현 절차

버튼 두 개로 `report`, `settings` 라우트를 동적 import 하는 앱을 만들었다. 각 모듈은 `report v1` 같은 문자열 하나만 내보낸다.

```js
// src/main.js
const view = document.getElementById('view');
const routes = {
  report: () => import('./report.js'),
  settings: () => import('./settings.js'),
};
window.__nav = async (name) => {
  try {
    const m = await routes[name]();
    view.textContent = m.render();
    return 'ok';
  } catch (e) {
    view.textContent = 'ERR';
    return e.name + ': ' + e.message;
  }
};
```

v1, v2 를 각각 빌드하면 해시가 전부 다르게 나온다.

```
v1/assets  index-UxLDxCi5.js  report-9VSeuCjx.js  settings-CWLjGPIU.js
v2/assets  index-gmhQAg-V.js  report-CIRq5jrS.js  settings-D1nVXYi0.js
```

절차는 이렇다. 서버 디렉터리에 v1 을 올리고 탭을 연다. 서버 디렉터리를 지우고 v2 를 복사한다. 열려 있는 탭에서 `report` 로 이동한다.

서버가 없는 파일에 404 를 주는 경우:

```
nav result: TypeError: Failed to fetch dynamically imported module: http://127.0.0.1:9300/assets/report-9VSeuCjx.js
server log: 200 / | 200 /assets/index-UxLDxCi5.js | 404 /assets/report-9VSeuCjx.js
fresh tab:  ok report v2
```

새 탭은 정상이다. 같은 서버, 같은 시각에 탭 하나만 깨진다. "재현이 안 된다"는 말이 나오는 이유가 이것이다. 재현하려면 **배포 전에 연 탭**이 있어야 한다.

SPA fallback(`try_files $uri /index.html`)이 없는 파일에도 `index.html` 을 200 으로 주는 서버에서는 같은 에러가 다른 모양으로 나온다.

```
nav result: TypeError: Failed to fetch dynamically imported module: http://127.0.0.1:9300/assets/report-9VSeuCjx.js
console: Failed to load module script: Expected a JavaScript-or-Wasm module script but the server responded with a MIME type of "text/html".
server log: 200 / | 200 /assets/index-UxLDxCi5.js | 200 /assets/report-9VSeuCjx.js
```

서버 로그에는 200 만 남는다. 모니터링에서 404 비율을 보고 있으면 이 장애가 안 잡힌다. 나는 한동안 "서버는 에러가 없는데 클라이언트만 에러가 난다"는 상황을 이걸로 겪었다. `/assets/` 아래는 fallback 을 타지 않게 404 를 그대로 돌려줘야 원인 추적이 된다.

## CDN 이 index.html 을 붙들고 있을 때

탭이 열려 있지 않아도 같은 일이 생긴다. CDN 이 `index.html` 을 캐시하고 있으면, 배포가 끝난 뒤에도 엣지는 한동안 v1 의 index.html 을 내준다. 그 문서는 v1 의 진입 파일을 가리킨다.

1. 엣지가 v1 index.html 을 캐시한다 (TTL 이 남아 있다)
2. 배포로 오리진의 v1 자산이 삭제된다
3. 새로 방문한 사용자가 엣지에서 v1 index.html 을 받는다
4. 브라우저가 `index-UxLDxCi5.js` 를 요청한다. 엣지에 없으면 오리진 404

같은 시나리오를 로컬에서 만들면 이렇다. 서버가 `/` 에 v1 index.html 을 고정해서 내주고 자산은 v2 만 있는 상태다.

```
log: 404 /assets/report-9VSeuCjx.js | 200 / (stale) | 404 /assets/index-B1BsVP7r.js
```

진입 파일 자체가 404 라서 화면이 비어 있고 복구 코드가 돌 자리도 없다. 이 경우는 클라이언트에서 고칠 수 없다. 서버와 CDN 의 캐시 설정 문제라서 다음 절로 간다.

반대 조합도 있다. 새 index.html 이 CDN 에 올라갔는데 새 청크가 아직 업로드 중인 상태다. 이건 배포 순서로 막는다.

## Cache-Control 을 파일 종류별로 나눈다

파일 종류는 세 가지다.

| 파일 | Cache-Control | 이유 |
|---|---|---|
| `index.html` | `no-cache` | 매번 서버에 재검증(ETag). 바뀌지 않았으면 304 |
| `/assets/*` 해시 파일 | `public, max-age=31536000, immutable` | 이름이 내용이다. 같은 이름은 영원히 같은 바이트 |
| `version.json` | `no-store` | 폴링 대상이다. 어떤 계층에도 남기지 않는다 |

`no-cache` 는 "캐시하지 마라"가 아니라 "쓰기 전에 재검증하라"는 뜻이다. 저장은 하되 매번 `If-None-Match` 로 확인한다. 304 만 오가니 비용은 작다. `no-store` 와 헷갈려서 index.html 에 `no-store` 를 걸면 매번 본문 전체를 받는다.

nginx 설정은 이렇게 된다. 실제로 `nginx -t` 와 curl 로 헤더를 확인했다.

```nginx
server {
  listen 80;
  root /var/www/app;

  location /assets/ {
    add_header Cache-Control "public, max-age=31536000, immutable";
    try_files $uri =404;
  }

  location = /version.json {
    add_header Cache-Control "no-store";
  }

  location / {
    add_header Cache-Control "no-cache";
    try_files $uri /index.html;
  }
}
```

```
GET /                      200 text/html        Cache-Control: no-cache
GET /report                200 text/html        Cache-Control: no-cache
GET /assets/app-abc123.js  200 text/javascript  Cache-Control: public, max-age=31536000, immutable
GET /assets/gone-zzz.js    404
GET /version.json          200 application/json Cache-Control: no-store
```

`/assets/` 블록의 `=404` 가 앞 절에서 말한 HTML 200 응답을 막는다. `location /` 의 fallback 과 분리하는 것이 핵심이다.

S3 + CloudFront 라면 업로드 시점에 헤더를 지정한다.

```bash
aws s3 sync dist/assets s3://my-spa-bucket/assets \
  --cache-control "public,max-age=31536000,immutable"

aws s3 cp dist/index.html s3://my-spa-bucket/index.html \
  --cache-control "no-cache" --content-type "text/html"

aws s3 cp dist/version.json s3://my-spa-bucket/version.json \
  --cache-control "no-store" --content-type "application/json"
```

CloudFront 는 오리진의 `Cache-Control` 을 기본 TTL 계산에 쓰되, 캐시 정책의 Min TTL 이 0 보다 크면 `no-cache` 를 무시하고 그만큼 붙든다. 배포 후에도 옛 index.html 이 나온다면 캐시 정책의 Min TTL 부터 본다. 이 값을 0 으로 두거나 index.html 경로만 별도 동작(behavior)으로 빼는 편이 안전하다. 비상용으로는 배포 마지막에 `/index.html`, `/version.json` 두 경로만 무효화한다. `/*` 무효화는 immutable 자산까지 날려 오리진 부하만 만든다.

## 옛 자산을 일정 기간 남긴다

헤더를 맞춰도 열려 있는 탭 문제는 그대로다. 탭은 v1 청크를 요청하고, v1 청크가 오리진에 없으면 404 다. 해법은 옛 자산을 지우지 않는 것이다. 해시 이름은 충돌이 없으니 v1 과 v2 가 같은 디렉터리에 공존해도 문제가 없다.

배포 순서도 중요하다. index.html 이 새 자산보다 먼저 올라가면 그 사이 도착한 사용자가 아직 없는 청크를 요청한다.

```mermaid
flowchart LR
    A["새 자산 업로드<br/>assets/ (삭제 없이 추가만)"] --> B["index.html 교체<br/>no-cache"]
    B --> C["version.json 교체<br/>no-store"]
    C --> D["CDN 무효화<br/>index.html, version.json 만"]
    D --> E["N 릴리스보다 오래된<br/>자산 정리 (별도 작업)"]
```

자산이 먼저, 진입점이 나중이다. `aws s3 sync` 에서 `--delete` 를 빼면 추가만 된다. 정리는 배포와 분리해서 따로 돌린다.

정리 기준을 "업로드 후 14일 지난 파일 삭제" 같은 수명 규칙(S3 lifecycle)으로 잡으면 사고가 난다. 내용이 안 바뀐 공용 청크(vendor 등)는 해시가 같아서 `sync` 가 다시 올리지 않는다. 마지막 수정 시각이 14일 전인데 현재 버전이 쓰고 있는 파일이 되고, 수명 규칙이 그 파일을 지운다. 새 방문자의 index.html 이 가리키는 청크가 사라진다. 그래서 기준은 "나이"가 아니라 "최근 N 개 릴리스가 참조하는지"여야 한다.

릴리스마다 파일 목록을 남겨 두고, 최근 N 개의 합집합에 없는 것만 지운다.

```bash
#!/usr/bin/env bash
set -euo pipefail
BUCKET=s3://my-spa-bucket
KEEP=5

# 배포 때: 이번 릴리스가 쓰는 자산 목록 기록
(cd dist && find assets -type f | sort) > "releases/${GIT_SHA}.txt"
aws s3 cp "releases/${GIT_SHA}.txt" "${BUCKET}/releases/${GIT_SHA}.txt"

# 정리 때: 최근 KEEP 개 릴리스에 없는 자산만 삭제
ls -t releases/*.txt | head -n "$KEEP" | xargs cat | sort -u > keep.txt
aws s3 ls --recursive "${BUCKET}/assets/" | awk '{print $4}' | sort > all.txt
comm -23 all.txt keep.txt | xargs -r -I{} aws s3 rm "${BUCKET}/{}"
```

로컬에서 파일 목록으로 `comm` 부분을 확인했다. 릴리스 r1, r2, r3 가 공용 청크 `common-1.js` 를 같이 쓰고 KEEP=2 일 때, 삭제 대상은 `a-1.js` 와 목록에 없던 `old-0.js` 뿐이고 `common-1.js` 는 남았다. `aws` 호출 부분은 실제 버킷에서 돌려 보지 않았다. `rm` 을 처음 실행하기 전에 `comm` 출력만 먼저 찍어서 목록을 눈으로 확인하는 편이 좋다.

몇 개를 남길지는 사용자가 탭을 얼마나 오래 열어 두는지로 정한다. 사내 업무 도구는 탭을 며칠씩 열어 둔다. 5 개 릴리스를 남겨도 하루에 여러 번 배포하면 이틀 전 탭은 못 구한다. 보존은 문제를 줄일 뿐 없애지 못한다. 그래서 클라이언트 복구 코드가 따로 필요하다.

## 에러를 잡고 한 번만 새로고침한다

탭이 옛 청크를 못 받으면 새로고침이 가장 확실하다. 새로고침하면 새 index.html 과 새 진입 파일을 받고, 그 안의 청크 이름은 서버에 있다. 그런데 무작정 `location.reload()` 를 호출하면 무한 루프가 생긴다. 새로고침 후에도 같은 에러가 나는 경우가 있기 때문이다.

- CDN 이 아직 옛 index.html 을 주는 경우
- 청크가 아니라 진짜 네트워크 단절인 경우 (오프라인)
- 새 배포 자체가 청크를 빠뜨린 경우

세 경우 모두 새로고침해도 낫지 않는다. 복구 흐름의 분기는 이렇다.

```mermaid
flowchart TD
    A["동적 import 실패"] --> B{"청크 로딩 에러인가<br/>(메시지, name 확인)"}
    B -- 아니오 --> X["일반 에러 처리<br/>로깅 후 에러 화면"]
    B -- 예 --> C{"최근 10초 안에<br/>이미 새로고침했는가<br/>(sessionStorage)"}
    C -- 예 --> D["새로고침 중단<br/>에러 화면 + 수동 새로고침 버튼"]
    C -- 아니오 --> E["시각을 기록하고<br/>location.reload()"]
    E --> F{"새 index.html 에서<br/>같은 청크 실패?"}
    F -- 아니오 --> G["새 버전으로 정상 동작"]
    F -- 예 --> C
```

F 에서 C 로 돌아가는 화살표가 루프다. sessionStorage 에 시각이 남아 있으니 두 번째는 D 로 빠진다. `sessionStorage` 는 새로고침 사이에 값이 유지되고 탭이 닫히면 사라진다. 탭 단위로 가드를 거는 데 맞다. `localStorage` 는 다른 탭의 기록까지 영향을 줘서 쓰지 않는다.

Vite 는 동적 import 의 프리로드 실패 때 `vite:preloadError` 이벤트를 `window` 로 보낸다. `preventDefault()` 를 부르지 않으면 에러가 그대로 다시 던져진다.

```js
// src/chunk-recovery.js
const KEY = 'chunk-reload-at';
const WINDOW_MS = 10_000;

export function isChunkLoadError(err) {
  const msg = String(err?.message ?? err);
  return (
    err?.name === 'ChunkLoadError' ||
    /Failed to fetch dynamically imported module/.test(msg) ||
    /error loading dynamically imported module/.test(msg) ||
    /Importing a module script failed/.test(msg) ||
    /Loading chunk [\w-]+ failed/.test(msg)
  );
}

export function reloadOnce() {
  const last = Number(sessionStorage.getItem(KEY) ?? 0);
  if (Date.now() - last < WINDOW_MS) return false;
  sessionStorage.setItem(KEY, String(Date.now()));
  location.reload();
  return true;
}

export function installChunkRecovery() {
  window.addEventListener('vite:preloadError', (event) => {
    event.preventDefault();
    reloadOnce();
  });
}
```

webpack 은 이 이벤트가 없다. 라우터의 에러 경계나 `unhandledrejection` 에서 `isChunkLoadError` 로 걸러 같은 함수를 부른다.

```js
// React Router 의 errorElement 컴포넌트 안
import { useRouteError } from 'react-router-dom';
import { isChunkLoadError, reloadOnce } from './chunk-recovery';

export function RouteError() {
  const error = useRouteError();
  if (isChunkLoadError(error) && reloadOnce()) return null;
  if (isChunkLoadError(error)) {
    return <button onClick={() => location.reload()}>새 버전을 불러오지 못했습니다. 새로고침</button>;
  }
  return <p>문제가 발생했습니다.</p>;
}
```

`reloadOnce()` 가 `false` 를 돌려주면 이미 한 번 시도했다는 뜻이니 사용자에게 수동 버튼을 보여 준다. 렌더 중에 `location.reload()` 를 부르는 건 보기 좋지 않지만, 어차피 페이지가 사라지는 순간이라 부작용은 거의 없다.

가드 효과는 숫자로 확인했다. 서버를 "옛 index.html + 옛 진입 파일은 있고 report 청크만 없는" 상태로 만들고, `#report` 해시로 진입하면 자동으로 report 를 import 하는 앱으로 3 초간 둔 결과다.

```
가드 없음: index.html 요청 29회
가드 있음: index.html 요청 2회
```

가드 없는 쪽은 3 초에 29 번 새로고침한다. 실제 서비스에서는 이게 서버로 쏟아지는 요청이고, 사용자 입장에서는 화면이 깜빡이며 멈춘다. 같은 조건에서 CDN 이 옛 index.html 을 주는 장애와 겹치면 사용자 수만큼 index.html 요청이 몇 배로 부풀어 오른다.

새로고침이 정상 복구하는 경우도 확인했다. v1 탭을 열고 v2 를 배포한 뒤 report 로 이동하면 `404 report-9VSeuCjx.js`, 이어서 `200 /`, `200 index-Bj5sUJVC.js` 가 나가고 v2 로 올라온다. 이 실험에서는 버튼으로 이동했기 때문에 새로고침 후 화면이 홈으로 돌아갔다. 실제 앱은 라우트가 URL 에 있어서 같은 주소로 다시 열리지만, 폼에 입력하던 값과 스크롤 위치, 메모리 상태는 사라진다.

## 새 버전이 나왔다고 먼저 알린다

에러가 난 뒤 새로고침하는 건 이미 사용자 흐름이 한 번 끊긴 뒤다. 입력 중이던 폼이 날아갈 수 있다. 에러 전에 새 버전을 감지해서 사용자가 원할 때 새로고침하게 하는 쪽이 낫다.

빌드할 때 버전 문자열을 번들에 박고, 같은 문자열을 `version.json` 으로도 내보낸다. 클라이언트는 번들에 박힌 값과 서버의 값을 비교한다.

```js
// vite.config.js
import { defineConfig } from 'vite';

const buildId = process.env.GIT_SHA ?? Date.now().toString(36);

export default defineConfig({
  define: { __BUILD_ID__: JSON.stringify(buildId) },
  plugins: [
    {
      name: 'emit-version',
      generateBundle() {
        this.emitFile({
          type: 'asset',
          fileName: 'version.json',
          source: JSON.stringify({ version: buildId }),
        });
      },
    },
  ],
});
```

`GIT_SHA=4f9c2ab` 로 빌드하니 `dist/version.json` 에 `{"version":"4f9c2ab"}` 가 나오고 진입 번들에도 같은 문자열이 들어갔다. 해시 이름이 붙는 건 `assets/` 아래 파일이고 `version.json` 은 이름이 고정이라 index.html 처럼 `no-store` 로 서빙한다.

폴링 코드다.

```js
// src/version-watch.js
const INTERVAL_MS = 5 * 60 * 1000;

export function watchVersion(onNewVersion) {
  let notified = false;

  async function check() {
    if (notified || document.visibilityState !== 'visible') return;
    try {
      const res = await fetch('/version.json', { cache: 'no-store' });
      if (!res.ok) return;
      const { version } = await res.json();
      if (version !== __BUILD_ID__) {
        notified = true;
        onNewVersion(version);
      }
    } catch {
      // 오프라인이면 다음 주기에 다시 본다
    }
  }

  const timer = setInterval(check, INTERVAL_MS);
  document.addEventListener('visibilitychange', check);
  return () => {
    clearInterval(timer);
    document.removeEventListener('visibilitychange', check);
  };
}
```

몇 가지 이유가 있다. `fetch` 에 `cache: 'no-store'` 를 주는 건 서버 헤더를 잘못 둬도 브라우저 HTTP 캐시를 타지 않게 하려는 이중 안전장치다. `visibilitychange` 를 같이 거는 이유는 백그라운드 탭의 타이머는 브라우저가 늦추기 때문이다. 코드도 숨겨진 탭에서는 확인을 건너뛰고, 탭으로 돌아오는 순간 바로 확인한다. `notified` 로 한 번만 알린다. 안 그러면 사용자가 배너를 닫아도 5 분마다 다시 뜬다.

폴링 로직만 Node 에서 `fetch` 를 가짜로 바꿔 확인했다. 버전이 같을 때 콜백이 0 번, 서버 값이 바뀐 뒤 `check` 를 두 번 불러도 1 번만 호출됐다.

배너는 강제 새로고침이 아니라 선택지로 둔다.

```jsx
// src/UpdateBanner.jsx
import { useEffect, useState } from 'react';
import { watchVersion } from './version-watch';

export function UpdateBanner() {
  const [next, setNext] = useState(null);
  useEffect(() => watchVersion(setNext), []);
  if (!next) return null;

  return (
    <div role="status" className="update-banner">
      새 버전이 배포되었습니다.
      <button onClick={() => location.reload()}>새로고침</button>
    </div>
  );
}
```

작성 중인 폼이 있으면 사용자가 알아서 저장하고 누르게 두는 게 맞다. 폼이 있는 화면에서만 배너를 숨기고 나중에 띄우는 정도의 정교함이 필요한 서비스도 있는데, 처음부터 넣기보다 불만이 나온 뒤 넣어도 늦지 않다.

## 알아 두면 시간을 아끼는 것들

- 배너가 있어도 청크 에러는 남는다. 5 분 주기 안에 배포되고 바로 이동한 탭은 폴링이 감지하기 전에 청크 요청이 나간다. 폴링은 불편을 줄이는 장치고, 안전장치는 에러 복구 쪽이다. 둘 다 둔다.
- 서비스 워커가 있으면 상황이 달라진다. 워커가 옛 index.html 을 캐시에서 내주면 `no-cache` 헤더가 의미가 없다. 워커의 업데이트 흐름(`skipWaiting`, `clients.claim`)을 따로 설계해야 하고, 이 문서의 설정만으로는 해결되지 않는다.
- 에러 수집 도구(Sentry 등)에는 청크 에러가 배포 직후 몇 분간 몰려 들어온다. 알림 임계값이 이 파동에 반응해 새벽에 호출이 온다. `isChunkLoadError` 로 분류해 별도 태그를 달고, 배포 시각 근처의 급증은 알림에서 빼 두는 설정이 필요하다.
- 청크가 많이 쪼개진 앱일수록 노출이 커진다. 라우트가 40 개면 탭이 열려 있는 동안 청크 40 번의 기회가 있다. 분할 정도와 이 위험은 같이 간다. 분할 기준은 [코드 스플리팅과 번들 크기](SPA_Code_Splitting_And_Bundle_Size.md) 에서 다룬다.
- 청크 에러가 배포와 상관없이 특정 사용자에게 계속 나면 배포 문제가 아니라 확장 프로그램, 사내 프록시, 광고 차단기가 `.js` 요청을 막는 경우다. 이때는 재시도하지 말고 에러 화면에서 원인 후보를 알려 주는 쪽이 낫다. 가드가 루프를 막아 주니 최소한 서버가 얻어맞지는 않는다.
