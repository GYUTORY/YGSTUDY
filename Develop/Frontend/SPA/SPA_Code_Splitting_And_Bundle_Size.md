---
title: 코드 스플리팅과 번들 크기
tags: [frontend, performance, javascript, architecture]
updated: 2026-12-09
---

# 코드 스플리팅과 번들 크기

SPA 번들은 어느 날 갑자기 커지지 않는다. 라우트가 하나 늘 때마다 import 한 줄이 붙고, 그 import 한 줄이 라이브러리 하나를 통째로 끌고 들어온다. 빌드는 계속 통과하고 화면도 잘 뜨니 아무도 크기를 보지 않다가, 어느 순간 Vite 가 `Some chunks are larger than 500 kB` 경고를 띄우고, 그 경고도 `chunkSizeWarningLimit` 을 올려서 끈다. 이 문서는 그 과정을 작은 앱으로 재현하고, 분석 도구로 원인을 찾아 분할하는 순서를 실제 빌드 결과와 함께 적는다.

분할은 크기를 줄이는 작업이 아니라 **어떤 바이트를 언제 받을지 정하는 작업**이다. 청크를 잘게 나누기만 하면 번들 총량은 그대로이고 요청 수만 늘어난다. 뒤쪽 절에서 청크를 너무 잘게 나눴을 때 첫 화면이 오히려 느려지는 것을 측정해서 보인다.

실험 환경은 Vite 5.4.21, React 18, Node 20.20.2, Chromium 158 헤드리스다. 서버는 정적 파일을 응답 전에 일정 시간 붙잡아 두는 Node 스크립트이고 대역폭 제한은 걸지 않았다. 지연 시간 항목은 전부 이 조건의 값이다. 모바일 회선이나 실제 CDN 에서는 숫자가 달라지고, 달라지는 방향(요청 왕복이 많을수록 불리)만 같다.

## 번들이 커지는 과정을 재현한다

라우트 4개(Home, Dashboard, Report, Settings)짜리 앱을 만들었다. 각 페이지는 일부러 흔한 실수를 하나씩 갖고 있다.

```jsx
// Dashboard.jsx - lodash 전체 import
import _ from 'lodash';
const rows = _.chunk(_.range(100), 10).map((r) => _.sum(r));

// Report.jsx - moment
import moment from 'moment';
moment('2026-12-09').format('YYYY년 M월 D일');

// Settings.jsx - 아이콘 네임스페이스 import 후 이름으로 꺼내 쓰기
import * as Fa from 'react-icons/fa';
const names = ['FaUser', 'FaCog', 'FaBell'];
names.map((n) => { const I = Fa[n]; return <I key={n} />; });
```

`main.jsx` 는 네 페이지를 전부 정적 import 하고 `<Routes>` 에 넣는다. 가장 흔한 시작 모양이다. 빌드 결과는 이렇다.

```
dist/assets/index-BsYb1eMU.js  1,588.62 kB │ gzip: 527.77 kB

(!) Some chunks are larger than 500 kB after minification.
```

파일 하나에 1,588KB(gzip 528KB)다. 화면에 "Home" 한 줄만 그리는 첫 방문에도 이 파일 전체를 받고 파싱한다. 누가 이만큼 차지하는지는 번들 분석에서 본다.

## 번들 분석에서 원인을 찾는다

`vite-bundle-visualizer` 는 `rollup-plugin-visualizer` 를 감싼 CLI 다(npm 패키지 의존성에 들어 있다). `npx vite-bundle-visualizer` 로 treemap 을 바로 열 수 있다. webpack 쪽 `webpack-bundle-analyzer` 도 같은 종류의 도구인데 이 저장소의 실험은 Vite 로만 돌렸고 webpack 에서는 확인하지 않았다.

treemap 은 한눈에 크기를 보여주지만 "어느 패키지가 합계 얼마인가"는 눈으로 더해야 한다. 플러그인을 `template: 'raw-data'` 로 쓰면 JSON 이 나오고, 패키지별로 합산하는 스크립트는 20줄이면 된다.

```js
// vite.config.js
import { visualizer } from 'rollup-plugin-visualizer';
plugins: [react(), visualizer({ filename: 'stats.json', template: 'raw-data', gzipSize: true })]
```

```js
// attr.mjs  - node attr.mjs stats.json
import fs from 'fs';
const s = JSON.parse(fs.readFileSync(process.argv[2]));
const agg = {};
for (const meta of Object.values(s.nodeMetas)) {
  const m = meta.id.match(/node_modules\/((?:@[^/]+\/)?[^/]+)/);
  const key = m ? m[1] : 'app(src)';
  for (const pu of Object.values(meta.moduleParts)) {
    const p = s.nodeParts[pu];
    agg[key] ??= { rendered: 0, gz: 0 };
    agg[key].rendered += p.renderedLength;
    agg[key].gz += p.gzipLength;
  }
}
Object.entries(agg).sort((a, b) => b[1].rendered - a[1].rendered).slice(0, 8)
  .forEach(([k, v]) => console.log(k.padEnd(20), (v.rendered / 1024).toFixed(1), 'KB', (v.gz / 1024).toFixed(1), 'KB gz'));
```

1,588KB 번들의 결과다.

| 패키지 | 렌더 크기 | gzip |
|---|---|---|
| react-icons | 1303.7 KB | 414.1 KB |
| lodash | 548.9 KB | 95.4 KB |
| moment | 158.7 KB | 36.3 KB |
| react-dom | 130.7 KB | 41.9 KB |
| @remix-run/router | 28.5 KB | 9.4 KB |
| react-router | 19.2 KB | 4.4 KB |

이 표의 크기는 minify 전 값이라 합계(약 2.2MB)가 실제 산출물 1,588KB 보다 크다. 비율을 보는 용도로만 쓰고, 최종 크기는 빌드 출력의 숫자를 인용한다.

세 가지 원인이 다 나왔다.

**react-icons.** 앱 코드는 아이콘 세 개를 쓰는데 1.3MB 가 들어왔다. `Fa[n]` 처럼 문자열로 접근하면 번들러가 어떤 export 를 쓰는지 정적으로 알 수 없어서 `react-icons/fa` 의 모든 아이콘이 남는다. 아이콘 이름을 설정 파일이나 API 응답에서 받아 이런 식으로 꺼내 쓰는 코드는 실무에서 자주 본다. 이름을 동적으로 받아야 한다면 필요한 아이콘만 모은 객체를 직접 만들어 쓴다.

**lodash 전체 import.** `import _ from 'lodash'` 는 CommonJS 패키지 전체를 `_` 하나로 받는다. 쓴 함수는 세 개인데 548.9KB 가 남았다. `lodash-es` 에서 이름으로 가져오면 번들러가 쓰는 함수만 남긴다.

**moment.** 날짜 포맷 한 줄에 158.7KB(gzip 36.3KB)다. moment 는 유지보수 모드 프로젝트다. 이 앱처럼 포맷·파싱 정도만 쓰면 dayjs 로 바꾼다. 다만 dayjs 는 불변 객체이고 moment 와 API 가 100% 같지 않아서, 파싱 포맷 지정이나 로케일을 쓰는 곳은 플러그인을 확인하며 바꿔야 한다.

세 곳을 고쳤다.

```jsx
import { chunk, range, sum } from 'lodash-es';
import dayjs from 'dayjs';
import { FaUser, FaCog, FaBell } from 'react-icons/fa';
```

```
dist/assets/index-CCFt0iFP.js  178.63 kB │ gzip: 59.46 kB
```

라우트 구조는 그대로인데 1,588KB 가 178KB 가 됐다. 분할을 시작하기 전에 이 단계가 먼저다. 무거운 의존성을 가볍게 하지 않고 분할부터 하면, 무거운 청크를 사용자가 누르는 순간 받게 될 뿐이다.

## 단일 번들과 라우트별 청크

고친 뒤에도 178KB 는 한 파일에 모든 라우트가 들어 있다. 앱이 커져서 라우트가 30개가 되면 이 파일이 라우트 수에 비례해서 늘어난다. 분할 전후의 로딩 흐름은 이렇게 달라진다.

```mermaid
flowchart LR
  subgraph before["분할 전"]
    direction LR
    A1["index.html"] --> A2["index.js 전체 라우트 포함"]
    A2 --> A3["파싱 후 Home 렌더"]
  end
  subgraph after["분할 후"]
    direction LR
    B1["index.html"] --> B2["index.js 진입점"]
    B2 --> B3["vendor-react"]
    B3 --> B4["Home 렌더"]
    B4 -. "사용자가 이동" .-> B5["Report.js"]
    B4 -. "사용자가 이동" .-> B6["Dashboard.js"]
    B4 -. "사용자가 이동" .-> B7["Settings.js"]
  end
```

왼쪽은 첫 방문에 모든 라우트를 받는다. 오른쪽은 점선 이후의 청크가 해당 라우트로 이동할 때만 내려간다. 첫 화면 비용은 실선 경로까지다.

## 라우트 단위 dynamic import

React 에서는 `React.lazy` 와 `import()` 를 쓴다. Home 은 첫 화면이라 정적으로 두고, 나머지 세 개만 분리했다.

```jsx
import { lazy, Suspense } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home from './pages/Home';

const Dashboard = lazy(() => import('./pages/Dashboard'));
const Report = lazy(() => import('./pages/Report'));
const Settings = lazy(() => import('./pages/Settings'));

<BrowserRouter>
  <Suspense fallback={<p>loading</p>}>
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/dashboard" element={<Dashboard />} />
      <Route path="/report" element={<Report />} />
      <Route path="/settings" element={<Settings />} />
    </Routes>
  </Suspense>
</BrowserRouter>
```

```
dist/assets/Dashboard-ByDhDpH6.js    3.05 kB │ gzip:  1.43 kB
dist/assets/Settings-DZRhba62.js     4.33 kB │ gzip:  2.02 kB
dist/assets/Report-DU4adelw.js       7.20 kB │ gzip:  3.17 kB
dist/assets/index-CZLyc31-.js      165.20 kB │ gzip: 53.96 kB
```

라우트 세 개가 각각 3~7KB 청크로 빠졌다. 그런데 `index` 가 여전히 165KB 다. 라우트 코드는 작았고 큰 쪽은 react-dom 과 react-router 였다. 그 두 개는 앱 코드와 한 파일에 묶여 있어서, 앱 코드를 한 줄만 고쳐도 `index` 해시가 바뀌고 사용자는 165KB 를 다시 받는다. 배포는 하루에도 몇 번씩 하는데 react-dom 은 몇 달 동안 안 바뀐다.

## vendor 청크를 분리한다

`manualChunks` 로 거의 바뀌지 않는 라이브러리를 별도 파일로 뺀다. 해시가 안 바뀌면 브라우저 캐시에서 그대로 쓴다.

```js
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (/node_modules\/(react|react-dom|scheduler|react-router|react-router-dom|@remix-run)\//.test(id)) {
            return 'vendor-react';
          }
        },
      },
    },
  },
});
```

```
dist/assets/index-DWMpN2e3.js           2.83 kB │ gzip:  1.29 kB
dist/assets/Dashboard-B2Rz8iuc.js       3.06 kB │ gzip:  1.43 kB
dist/assets/Settings-Bqu9CO-6.js        4.33 kB │ gzip:  2.02 kB
dist/assets/Report-Do-ibqnw.js          7.20 kB │ gzip:  3.17 kB
dist/assets/vendor-react-BUPr39V8.js  162.73 kB │ gzip: 52.99 kB
```

앱 코드가 담긴 `index` 는 2.8KB 로 줄고, 배포할 때마다 새로 받는 것은 이 파일과 바뀐 라우트 청크뿐이다. 빌드된 `index.html` 에는 Vite 가 `<link rel="modulepreload" href="/assets/vendor-react-BUPr39V8.js">` 를 자동으로 붙였다. 진입 스크립트가 vendor 를 정적 import 한다는 걸 빌드 때 알기 때문이다.

### 함수가 `return` 하는 범위를 좁게 쓴다

`manualChunks` 를 처음 쓸 때 가장 흔한 형태는 `node_modules` 를 전부 `vendor` 로 보내는 것이다.

```js
manualChunks(id) {
  if (id.includes('node_modules')) return 'vendor';
}
```

같은 앱에서 이렇게 빌드해 봤다.

```
dist/assets/Report-CociIf-t.js       0.15 kB │ gzip:  0.17 kB
dist/assets/Dashboard-DtxD_CgI.js    0.17 kB │ gzip:  0.16 kB
dist/assets/Settings-D37_y4VI.js     0.18 kB │ gzip:  0.16 kB
dist/assets/index-Doaq16eU.js        2.82 kB │ gzip:  1.29 kB
dist/assets/vendor-B9SOymqJ.js     177.20 kB │ gzip: 58.95 kB
```

라우트 청크가 0.15KB 로 사라지다시피 했다. lodash-es, dayjs, react-icons 가 전부 `vendor` 로 들어갔고, `vendor` 는 진입 스크립트가 정적으로 import 하는 파일이라 Home 만 열어도 받는다. gzip 으로 54.28KB(index 1.29 + vendor-react 52.99) 이던 첫 방문이 60.24KB 가 됐다. 이 앱은 lodash-es 에서 함수 세 개만 쓰는 탓에 차이가 6KB 에 그쳤다. 차트 라이브러리나 에디터가 라우트 한 곳에만 있는 앱이라면 그 크기가 그대로 얹힌다.

`manualChunks` 는 "이 모듈을 이 파일에 넣는다"는 지시이지 "필요할 때 받는다"가 아니다. 라우트 전용 라이브러리를 `manualChunks` 에 이름으로 올리면 그 순간부터 첫 화면 경로에 들어갈 수 있다. 라우트 전용 라이브러리는 건드리지 않고 두면 Rollup 이 알아서 해당 라우트 청크(또는 여러 라우트가 공유하면 공유 청크)에 넣는다.

## 첫 화면 청크에 라우트를 넣는 기준

모든 라우트를 lazy 로 바꾸는 게 답은 아니다. lazy 라우트는 이동 순간에 요청 왕복 한 번이 생긴다. 청크가 1.4KB 짜리면 왕복 시간이 전송 시간보다 훨씬 크다. 이 앱의 Dashboard 청크는 gzip 1.43KB 라서 분리한 이득이 거의 없다. 실제로 값이 있는 쪽은 **한 라우트에서만 쓰는 무거운 의존성**이 있을 때다.

| 라우트 성격 | 판단 |
|---|---|
| 로그인 직후 거의 모든 사용자가 가는 홈·대시보드 | 첫 화면 청크에 둔다. 어차피 곧바로 받는다 |
| 일부 사용자만 가는 설정·관리자·리포트 | 분리한다 |
| 차트·에디터·PDF 뷰어처럼 큰 의존성이 한 라우트에만 있음 | 크기와 무관하게 분리한다 |
| 의존성이 없는 3KB 안팎 라우트 | 분리해도 이득이 작다. 인접 라우트와 묶는 편이 낫다 |
| 모달·탭 안의 무거운 컴포넌트 | 라우트가 아니어도 `lazy` 로 분리한다 |

판단 기준은 "이 라우트의 청크를 아무도 안 받는 사용자가 있는가"와 "그 청크가 요청 왕복 하나 값을 하는 크기인가" 두 가지다. 크기 기준을 수치로 못 박을 만큼 측정하지는 않았다. 이 앱에서 확인한 것은 gzip 1.4KB 짜리를 분리해도 얻는 것이 없다는 점까지다.

## 청크를 잘게 나누면 waterfall 이 생긴다

라우트 분할의 부작용은 청크 안에서 또 `lazy` 를 쓰는 순간 시작된다. Dashboard 안에서 Chart 를 lazy 로 받고, Chart 안에서 Table 을 lazy 로 받는 구조를 만들었다. 컴포넌트 단위로 "무거워 보이는 건 다 lazy" 로 짜면 자연스럽게 나오는 모양이다.

```jsx
// pages/Dashboard.jsx
const Chart = lazy(() => import('../widgets/Chart'));
export default function Dashboard() {
  return <Suspense fallback={<p>chart...</p>}><Chart /></Suspense>;
}

// widgets/Chart.jsx
const Table = lazy(() => import('./Table'));
export default function Chart() {
  return <section><Suspense fallback={<p>table...</p>}><Table /></Suspense></section>;
}
```

각 청크는 자기가 실행되고 나서야 다음 청크의 존재를 안다. Vite 는 `import()` 로 가져오는 청크의 **정적 의존성**(예: `Table` 이 쓰는 `dayjs.min`)은 병렬로 미리 받게 `__vite__mapDeps` 를 심어 주지만, 그 청크 안의 또 다른 `import()` 는 모른다. 빌드된 `Dashboard-*.js` 를 열어 보면 확인할 수 있다.

```js
const __vite__mapDeps=(i,m=__vite__mapDeps,d=(m.f||(m.f=["assets/Chart-O-nNXLSs.js","assets/index-DW-qo8xL.js","assets/vendor-react-DktjlfL-.js"])))=>i.map(i=>d[i]);
```

Dashboard 는 `Chart`, `index`, `vendor-react` 까지만 안다. `Table` 은 목록에 없다.

`/dashboard` 로 직접 접속해서 `<table id="table">` 이 DOM 에 나타나는 시간을 쟀다. 응답마다 100ms 지연을 걸었고, 청크 구성별로 요청 타임라인을 찍었다. 아래 도식은 1회차 요청 타임라인이다.

```mermaid
sequenceDiagram
  participant B as 브라우저
  participant S as 서버
  B->>S: index.js, vendor-react.js 요청 (199ms)
  S-->>B: 응답 (373ms)
  Note over B: 라우트 매칭 후 Dashboard import 시작
  B->>S: Dashboard.js 요청 (477ms)
  S-->>B: 응답 (582ms)
  Note over B: Dashboard 실행 후 Chart import 시작
  B->>S: Chart.js 요청 (585ms)
  S-->>B: 응답 (687ms)
  Note over B: Chart 실행 후 Table import 시작
  B->>S: Table.js, dayjs.min.js 요청 (691ms)
  S-->>B: 응답 (796ms)
  Note over B: Table 표시 805ms
```

요청이 한 줄로 이어진다. 앞 청크가 실행돼야 다음 요청이 시작되므로 각 단계가 응답 시간 100ms 를 따로 낸다. 같은 구조에서 이 사슬을 끊어 모든 청크를 첫 요청에 같이 보내면 이렇게 된다.

```mermaid
sequenceDiagram
  participant B as 브라우저
  participant S as 서버
  B->>S: index.js, vendor-react, Dashboard, Chart, Table, dayjs.min 6개 동시 요청 (114ms)
  S-->>B: 응답 (231ms ~ 287ms)
  Note over B: 모듈이 모두 준비된 상태에서 실행
  Note over B: Table 표시 375ms
```

첫 번째 도식은 청크 사이사이에 브라우저가 놀고 있는 구간이 보이고, 두 번째는 요청이 한 지점에서 겹친다. 청크 크기는 두 경우가 같다. 달라진 것은 요청 시작 시점뿐이다.

5회씩 돌린 `Table 표시` 시간의 중앙값이다.

| 구성 | 지연 100ms | 지연 0ms |
|---|---|---|
| 중첩 lazy (Dashboard → Chart → Table) | 737ms | 317ms |
| 중첩 lazy + `index.html` 에 modulepreload | 329ms | 304ms |
| Chart·Table 을 Dashboard 에 정적 import (청크 하나) | 455ms | 295ms |

지연이 0ms 인 로컬에서는 세 구성이 구분되지 않는다. 개발 중 로컬이나 사내망에서 확인하면 이 문제는 보이지 않고, 모바일 회선에서 처음 문제가 된다. 왕복이 길수록 단계 수에 비례해서 늘어난다.

합친 쪽(455ms)이 modulepreload(329ms)보다 느린 이유는 Dashboard 청크 자체가 진입 스크립트가 실행된 뒤에야 요청되기 때문이다. `index → Dashboard` 왕복 하나가 남아 있다. 중첩 lazy 보다는 단계가 2개 적다.

## modulepreload 와 prefetch 를 쓰는 시점

`<link rel="modulepreload">` 는 이번 내비게이션에서 곧 쓸 모듈을 미리 받고 파싱까지 해 둔다. 위 실험에서 파일들이 한 번에 요청된 건 `index.html` 에 이 태그를 넣었기 때문이다. Vite 가 자동으로 넣는 것은 진입점의 정적 의존성뿐이라, 라우트 청크를 넣으려면 직접 해야 한다. 아래는 실험에 쓴 플러그인이다.

```js
const preloadAll = () => ({
  name: 'preload-route-chunks',
  transformIndexHtml: {
    order: 'post',
    handler(html, ctx) {
      if (!ctx.bundle) return html;
      const tags = Object.values(ctx.bundle)
        .filter((c) => c.type === 'chunk' && !c.isEntry
          && /^assets\/(Dashboard|Chart|Table|dayjs.min)-/.test(c.fileName))
        .map((c) => ({
          tag: 'link',
          attrs: { rel: 'modulepreload', crossorigin: true, href: '/' + c.fileName },
          injectTo: 'head',
        }));
      return { html, tags };
    },
  },
});
```

정규식에 `dayjs.min` 을 처음에는 빠뜨렸다. Table 과 Report 가 같이 쓰는 dayjs 가 공유 청크로 따로 빠졌는데, 목록에 없으면 Table 이 실행된 뒤에야 받는다. 공유 청크 이름은 빌드해 봐야 알 수 있고, 의존성이 바뀌면 같이 바뀐다. 파일 이름을 정규식으로 쓰는 방식은 이 실험용으로만 적당하다. 실제 앱에서는 `build.manifest: true` 로 만든 `manifest.json` 에서 라우트 엔트리의 `imports` 를 따라가며 목록을 만드는 편이 낫다.

이 플러그인은 모든 페이지에 태그를 넣는다. `/` 로 들어온 사용자도 Dashboard, Chart, Table 을 받는다. 이 방식이 맞는 때는 대부분 사용자가 로그인 후 곧바로 대시보드로 가는 앱처럼 **도착 라우트가 거의 고정된 경우**다. 도착 라우트가 제각각이면 분할로 얻은 이득을 preload 로 되돌려 쓰는 셈이다.

도착 라우트를 모를 때는 사용자 행동을 신호로 쓴다.

```jsx
const loaders = {
  '/dashboard': () => import('./pages/Dashboard'),
  '/report': () => import('./pages/Report'),
};

function NavLink({ to, children }) {
  return (
    <Link to={to} onMouseEnter={() => loaders[to]?.()} onFocus={() => loaders[to]?.()}>
      {children}
    </Link>
  );
}
```

링크에 마우스를 올리거나 포커스가 갈 때 `import()` 를 미리 불러 두면 클릭 시점에는 이미 모듈 캐시에 있다. 이 방식은 이 실험에서 측정하지 않았다. 확인된 한계는 하나 있다. `loaders['/dashboard']` 가 받는 것은 Dashboard 청크와 그 정적 의존성이고, 그 안의 `lazy(() => import('../widgets/Chart'))` 는 렌더 때에야 시작한다. 위의 중첩 사슬은 hover preload 로도 그대로 남는다.

`<link rel="prefetch">` 는 지금 쓰지 않는 파일을 브라우저가 한가할 때 낮은 우선순위로 받아 HTTP 캐시에 넣는다. "다음에 갈 것 같은 라우트"에 쓰지만, 모바일 데이터 환경에서 받을 필요 없는 바이트를 쓰게 되고 이번 실험에서도 측정하지 않았다. 어느 라우트로 갈지 분석 데이터로 확신할 수 있을 때만 쓴다.

## 사슬을 끊는 방법

중첩 lazy 는 세 가지 방법으로 끊는다.

```mermaid
flowchart LR
  A["중첩 lazy 사슬"] --> B["하위 컴포넌트를 상위 청크에 정적 import"]
  A --> C["index.html 에 청크 전체 modulepreload"]
  A --> D["라우트 진입 시 필요한 import 를 Promise.all 로 동시 호출"]
  B --> E["왕복 감소 / 청크 크기 증가"]
  C --> F["왕복 병렬화 / 안 쓰는 라우트의 바이트 낭비"]
  D --> G["코드 변경 필요 / 사용 의도가 코드에 남음"]
```

세 방법 모두 왕복을 줄이는 대신 어딘가에 비용을 치른다. 위 실험의 두 번째와 세 번째 행이 각각 C 와 B 에 해당한다. 가장 먼저 시도할 것은 B 다. 컴포넌트가 항상 같이 쓰이면 따로 받을 이유가 없다. Chart 와 Table 은 Dashboard 에서 항상 같이 그려지므로 lazy 를 걷어내는 것이 맞다. lazy 는 "조건부로만 쓰이는" 컴포넌트(탭을 눌러야 보이는 패널, 모달)에 남긴다.

청크 수를 점검하는 방법은 단순하다. 빌드 결과에서 라우트 하나가 요구하는 파일 개수와, 그 사이 의존 깊이를 센다. 깊이가 3을 넘는 라우트가 있으면 사슬을 의심한다. DevTools Network 탭의 Waterfall 열에서 청크가 계단 모양으로 늘어서 있으면 바로 보인다.

## 작업 순서

분할은 대형 의존성의 import 방식을 보는 것부터 시작한다. 이번 앱은 이것만으로 1,588KB 가 178KB 가 됐고, 라우트 분할은 그 뒤의 일이다. `manualChunks` 에는 거의 바뀌지 않는 `react`, `react-dom`, 라우터만 이름으로 올린다. 라우트 전용 라이브러리를 올리면 첫 화면 경로로 끌려 들어온다.

분할한 뒤에는 청크가 안에서 또 `lazy` 를 부르는지 본다. 로컬에서는 드러나지 않고 지연이 큰 환경에서 처음 보이므로, 빌드 출력의 파일 이름을 훑는 것보다 DevTools Network 의 Waterfall 열에서 계단 모양이 있는지 확인하는 편이 빠르다. 분석 도구가 보여 주는 크기는 minify 전 값이라 최종 크기와 다르니, 크기를 말할 때는 빌드 출력의 숫자를 쓴다. `chunkSizeWarningLimit` 은 올려서 경고를 끄지 않는다. 그 경고가 이 문서의 첫 단계를 시작하라는 신호다.
