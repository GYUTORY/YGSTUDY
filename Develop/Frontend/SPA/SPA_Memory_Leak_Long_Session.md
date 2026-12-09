---
title: SPA 장시간 사용 시 메모리 누수
tags: [frontend, javascript, performance, testing]
updated: 2026-12-09
---

# SPA 장시간 사용 시 메모리 누수

관리자 콘솔이나 트레이딩 화면처럼 탭을 아침에 열어 두고 퇴근할 때까지 쓰는 SPA 에서 나오는 신고는 거의 같다. 오전에는 멀쩡한데 오후가 되면 탭이 버벅거리고, 어느 시점에 "Aw, Snap!" 으로 죽는다. 새로고침하면 다시 멀쩡하다. 개발 중에는 아무도 눈치채지 못한다. 페이지를 몇 분 쓰고 닫는 습관이면 힙이 100MB 늘어도 모르고 지나가기 때문이다.

멀티 페이지 사이트는 이동할 때마다 문서가 통째로 버려지니 브라우저가 알아서 정리한다. SPA 는 문서가 하나라서 정리 책임이 전부 앱 코드에 있다. 라우트를 바꿔도 `window`, `document`, 타이머, 소켓은 그대로 살아 있고, 컴포넌트가 이것들에 걸어 둔 것을 스스로 풀지 않으면 컴포넌트가 만든 객체가 전부 같이 남는다. 라우팅 자체는 [클라이언트 라우팅과 History API](Client_Side_Routing_History_API.md) 에서 다뤘고, 이 문서는 라우트 이동 뒤에 무엇이 남는지를 다룬다.

## 라우트를 떠날 때 무엇이 남는가

GC 는 "쓰이지 않는 것" 을 치우지 않는다. 루트(`window`, 활성 타이머, 열린 소켓, 실행 중인 스택)에서 참조로 닿는 객체는 살리고, 닿지 않는 객체만 치운다. 컴포넌트를 언마운트해서 DOM 에서 뗀 노드라도 다른 곳에서 참조를 들고 있으면 메모리에 남는다. 이런 노드를 DevTools 는 detached 라고 부른다. 화면에는 없는데 힙에는 있는 DOM 이다.

아래 flowchart 에서 "정상 해제" 는 cleanup 이 참조를 모두 끊어 GC 가 회수하는 경로이고, "누수" 는 세 군데의 참조가 남아 노드가 detached 로 살아남는 경로다. 두 경로가 갈라지는 지점은 언마운트 때 cleanup 이 실행되느냐 하나뿐이다.

```mermaid
flowchart LR
    subgraph OK["정상 해제"]
        direction TB
        A1["/chart 언마운트"] --> A2["cleanup 실행"]
        A2 --> A3["removeEventListener, clearInterval, cache.delete"]
        A3 --> A4["canvas 로 오는 참조 0개"]
        A4 --> A5["GC 가 canvas 회수"]
    end
    subgraph LEAK["누수"]
        direction TB
        B1["/chart 언마운트"] --> B2["DOM 에서만 제거, cleanup 없음"]
        B2 --> B3["window resize 리스너"]
        B2 --> B4["setInterval 타이머"]
        B2 --> B5["전역 cache Map"]
        B3 --> B6["onResize 클로저"]
        B4 --> B7["타이머 콜백 클로저"]
        B5 --> B8["캐시 항목 객체"]
        B6 --> B9["canvas 가 detached 로 생존"]
        B7 --> B9
        B8 --> B9
        B9 --> B10["/chart 에 들어올 때마다 1개씩 누적"]
    end
```

참조 경로가 세 개 겹쳐 있다는 점이 디버깅을 어렵게 만든다. 리스너를 고쳐도 타이머가 붙잡고 있으면 노드는 그대로이고, "고쳤는데 안 줄어든다" 가 된다. 누수 하나를 잡았다고 끝내지 말고 측정으로 0 이 될 때까지 확인해야 한다.

## 누수를 만드는 다섯 가지 패턴

재현용으로 해시 라우터 하나짜리 바닐라 앱을 만들었다. `/chart` 에 들어가면 200KB 짜리 데이터를 가진 DOM 노드를 만들고, 나오면 `innerHTML = ''` 로 지운다. 프레임워크를 빼고 쓴 이유는 프레임워크가 일부 누수를 가려 주기 때문이다. 원리가 그대로 보이는 쪽이 낫다.

```javascript
const cache = new Map();           // 컴포넌트 밖 전역 캐시
let cleanup = null;

function mountChart(root) {
  const canvas = document.createElement('div');
  canvas.className = 'chart';
  canvas.dataset.payload = 'x'.repeat(200 * 1024);
  root.appendChild(canvas);

  // 1. 리스너: onResize 클로저가 canvas 를 잡고, window 가 클로저를 잡는다
  const onResize = () => { canvas.dataset.w = innerWidth; };
  window.addEventListener('resize', onResize);

  // 2. 타이머: 콜백이 canvas 를 잡고, 타이머는 clear 전까지 살아 있다
  const timer = setInterval(() => { canvas.dataset.tick = Date.now(); }, 1000);

  // 3. 전역 캐시: 항목이 canvas 를 들고 있고, 키를 지우는 곳이 없다
  const key = 'chart-' + Math.random();
  cache.set(key, new Array(20000).fill(0).map((_, i) => ({ i, canvas })));

  return () => {
    window.removeEventListener('resize', onResize);
    clearInterval(timer);
    cache.delete(key);
  };
}
```

반환하는 함수가 정리 담당이다. 누수 버전은 이 함수가 비어 있다. 라우트가 바뀔 때 호출하는 쪽도 빠뜨리기 쉽다.

```javascript
function render() {
  if (cleanup) cleanup();          // 이 줄이 없으면 위의 정리 함수가 있어도 소용없다
  cleanup = null;
  view.innerHTML = '';
  if (location.hash === '#/chart') cleanup = mountChart(view);
  else view.textContent = 'home';
}
```

### 이벤트 리스너

`window`, `document`, `body` 에 건 리스너가 가장 흔하다. 대상이 컴포넌트보다 오래 사는 객체이기 때문이다. 컴포넌트 안의 `<button>` 에 건 리스너는 버튼이 사라질 때 같이 사라진다. `resize`, `scroll`, `keydown`, `visibilitychange`, `storage`, `popstate` 를 전역에 거는 경우가 문제다.

제거할 때 같은 함수 참조를 넘겨야 한다는 점도 자주 틀린다. 브라우저에서 확인한 결과다.

```javascript
window.addEventListener('resize', () => count++);
window.removeEventListener('resize', () => count++);   // 다른 함수라서 안 지워진다
```

두 화살표 함수는 모양이 같아도 서로 다른 객체다. 위 코드를 실행하고 resize 를 한 번 발생시키면 `count` 가 올라간다. 참조를 변수에 저장하지 않을 거면 `signal` 옵션을 쓰는 편이 안전하다.

```javascript
const ac = new AbortController();
window.addEventListener('resize', onResize, { signal: ac.signal });
window.addEventListener('keydown', onKey, { signal: ac.signal });
// 정리할 때
ac.abort();    // 두 리스너가 한 번에 제거된다
```

리스너 여러 개를 하나의 컨트롤러로 묶으면 `removeEventListener` 짝을 맞추는 실수가 없어진다. 같은 컨트롤러의 `signal` 을 `fetch` 에도 넘길 수 있다. 뒤의 React 절에서 같이 쓴다.

### setInterval 과 setTimeout

`setInterval` 은 `clearInterval` 하기 전까지 콜백을 붙잡는다. 콜백이 컴포넌트의 변수를 하나라도 쓰면 그 스코프 전체가 같이 산다. 폴링을 거는 화면에서 특히 잘 샌다. 라우트를 이탈해도 타이머는 계속 돌면서 API 를 호출하고, 응답 처리 코드가 이미 사라진 DOM 을 갱신한다. 메모리뿐 아니라 서버로 나가는 요청도 늘어서, 백엔드 로그에서 먼저 발견되는 경우가 있다.

`setTimeout` 은 한 번 실행되고 끝나서 안전해 보이지만, 재귀적으로 다시 `setTimeout` 을 거는 폴링 구조는 `setInterval` 과 같다. 정리는 마지막에 걸린 타이머 ID 를 `clearTimeout` 해야 한다.

### WebSocket·SSE 구독

열려 있는 WebSocket 은 브라우저가 연결을 유지하는 동안 객체를 살려 둔다. `onmessage` 에 컴포넌트 상태를 쓰는 콜백을 달았다면 그 상태도 같이 산다. 라우트를 이탈하면서 `close()` 를 안 하면 연결이 하나씩 쌓이고, 서버에서는 같은 사용자의 소켓이 수십 개로 보인다.

```javascript
function subscribe(channel, onMessage) {
  const ws = new WebSocket(`wss://example.com/ws?channel=${channel}`);
  ws.onmessage = (e) => onMessage(JSON.parse(e.data));
  return () => {
    ws.onmessage = null;
    ws.close();
  };
}
```

구독 함수가 해제 함수를 반환하게 만들어 두면 호출하는 쪽에서 반환값을 버리는 실수가 눈에 띈다. 반환값 없이 `subscribe(...)` 만 호출하는 줄은 리뷰에서 바로 잡힌다. 재연결 로직이 있다면 재연결 타이머도 같이 해제해야 한다. `close()` 만 하고 `setTimeout(connect, 3000)` 이 남아 있으면 소켓이 되살아난다.

### 컴포넌트 밖 전역 캐시

모듈 최상위의 `Map`, 배열, 객체는 라우트와 무관하게 앱 수명만큼 산다. "한 번 받은 응답은 다시 안 받으려고" 넣은 캐시가 상한 없이 자라는 경우가 많다. 검색어마다 키가 생기는 자동완성 캐시, 상세 화면의 id 별 응답 캐시가 전형이다. 캐시 자체는 필요하니 상한을 둔다.

```javascript
class LruCache {
  #map = new Map();
  constructor(max) { this.max = max; }
  get(key) {
    if (!this.#map.has(key)) return undefined;
    const v = this.#map.get(key);
    this.#map.delete(key);
    this.#map.set(key, v);        // 최근 사용으로 이동
    return v;
  }
  set(key, value) {
    this.#map.delete(key);
    this.#map.set(key, value);
    if (this.#map.size > this.max) this.#map.delete(this.#map.keys().next().value);
  }
}
```

`Map` 은 삽입 순서를 유지하므로 `keys().next()` 가 가장 오래 쓰이지 않은 항목이다. 3칸 캐시에 a, b, c 를 넣고 a 를 읽은 뒤 d 를 넣으면 b 가 밀려난다. 직접 돌려서 확인했다.

DOM 노드를 키로 쓰는 캐시라면 `WeakMap` 이 맞다. 노드가 다른 곳에서 해제되면 항목도 사라진다. 다만 `WeakMap` 은 키가 객체여야 하고 순회·크기 조회가 안 되어서, 문자열 id 로 캐시하는 경우에는 못 쓴다. 이럴 땐 LRU 가 답이다.

### 클로저가 붙잡는 DOM 참조

위의 세 가지(리스너, 타이머, 캐시)가 전부 "클로저가 DOM 노드를 잡는" 형태다. 눈에 띄지 않는 변형이 하나 더 있다. 라이브러리 인스턴스다. 차트, 에디터, 지도 라이브러리는 `new Chart(canvas)` 로 인스턴스를 만들고, 내부에서 `window` 리스너와 `ResizeObserver` 를 건다. 인스턴스의 `destroy()` 를 부르지 않으면 우리 코드에는 리스너가 없어도 라이브러리가 건 것이 남는다. 서드파티를 쓸 때는 마운트하는 코드와 짝으로 `destroy`, `dispose`, `unmount`, `disconnect` 중 무엇이 있는지 먼저 찾는다.

`ResizeObserver`, `IntersectionObserver`, `MutationObserver` 도 같다. `observe()` 한 쪽에 `disconnect()` 가 짝이다.

## 힙이 늘어나는지 스크립트로 확인

직접 눌러 보는 것은 재현율이 낮다. 라우트를 수십 번 오가고 매번 GC 를 강제한 뒤 힙 크기를 재는 스크립트를 CI 나 로컬에서 돌리면 누수 유무를 숫자로 본다. 핵심은 측정 직전에 GC 를 두 번 돌리는 것이다. GC 를 안 돌리면 쓰레기가 아직 안 치워진 상태를 누수로 오해한다.

```javascript
import puppeteer from 'puppeteer';

const [url, rounds = '30'] = process.argv.slice(2);
const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto(url, { waitUntil: 'networkidle0' });
const cdp = await page.createCDPSession();

async function heapMB() {
  await cdp.send('HeapProfiler.collectGarbage');
  await cdp.send('HeapProfiler.collectGarbage');
  const { usedSize } = await cdp.send('Runtime.getHeapUsage');
  return usedSize / 1024 / 1024;
}

async function go(selector) {
  await page.click(selector);
  await new Promise((r) => setTimeout(r, 50));
}

async function roundTrip() {
  await go('a[data-route="chart"]');
  await go('a[data-route="home"]');
}

for (let i = 0; i < 3; i++) await roundTrip();      // 지연 로딩·캐시 초기화를 흡수
const base = await heapMB();
console.log(`warm-up   ${base.toFixed(1)} MB`);

for (let i = 1; i <= Number(rounds); i++) {
  await roundTrip();
  if (i % 10 === 0) {
    const now = await heapMB();
    const { Nodes, JSEventListeners } = await page.metrics();
    console.log(`${i}회 이동  ${now.toFixed(1)} MB  (${(now - base).toFixed(1)})  nodes=${Nodes} listeners=${JSEventListeners}`);
  }
}
await browser.close();
```

몇 가지 이유가 있어서 이런 형태가 되었다.

- warm-up 3회를 먼저 돌린다. 첫 진입에서는 청크 로딩, 폰트, 캐시 채우기 때문에 힙이 한 번 올라간다. 이걸 누수로 세면 안 된다. 기준점은 warm-up 이후에 잡는다.
- `Runtime.getHeapUsage` 는 JS 힙만 본다. `page.metrics()` 의 `Nodes` 는 detached 를 포함한 전체 DOM 노드 수고 `JSEventListeners` 는 등록된 리스너 수다. 힙은 오르락내리락해도 노드와 리스너 수는 누수에서 단조 증가해서, 이 둘이 더 안정적인 신호다.
- 이동 사이에 50ms 를 둔다. 라우트 전환 후 effect 와 비동기 정리가 끝날 틈이 필요하다. 앱이 이동 직후에 무거운 작업을 한다면 고정 대기 대신 특정 요소를 `waitForSelector` 로 기다린다.
- 클릭 대신 `location.hash` 를 바꾸거나 `history.pushState` 를 부르면 링크 컴포넌트를 거치지 않아 실제 사용과 달라진다. 실제 사용자 경로를 따라 `<a>` 를 누른다.

위 앱에 이 스크립트를 돌렸다(누수 버전과 정리 버전을 같은 스크립트로 비교했고, 환경은 headless Chromium).

| 시점 | 누수 버전 힙 | 기준 대비 | 누수 버전 DOM 노드 | 누수 버전 리스너 | 정리 버전 힙 | 정리 버전 노드 · 리스너 |
|---|---|---|---|---|---|---|
| warm-up (3회) | 2.1 MB | 기준 | - | - | 0.7 MB | - |
| 10회 이동 | 6.7 MB | +4.6 | 33 | 14 | 0.7 MB | 20 · 1 |
| 20회 이동 | 11.3 MB | +9.2 | 43 | 24 | 0.7 MB | 20 · 1 |
| 30회 이동 | 15.8 MB | +13.7 | 53 | 34 | 0.7 MB | 20 · 1 |

이동 10회마다 힙 +4.6MB, 노드 +10, 리스너 +10 이 정확히 선형으로 쌓인다. 한 번 들어갔다 나올 때 `canvas` 하나와 캐시 항목 20,000개가 남고 리스너가 하나 남는 것과 일치한다. 정리 버전은 노드와 리스너가 처음부터 평평하다. 누수 버전의 warm-up 힙이 더 높은 것은 warm-up 3회 동안 이미 1.4MB 가 쌓였기 때문이다.

이 숫자는 한 번 이동에 0.46MB 새는 합성 앱이다. 실제 화면에서 한 번에 새는 양은 보통 이보다 훨씬 작다. 그래서 오래 걸리는 것이다. 한 번 이동에 0.46MB 가 새고 하루 500번 오간다면 230MB 로 계산된다. 한 번에 50KB 라도 라우트를 수천 번 오가는 대시보드에서는 몇 시간 뒤 탭이 죽는다.

## DevTools 에서 원인을 찾는 절차

스크립트로 누수가 확인되면 어떤 객체가 남는지 본다. Chrome DevTools 의 Memory 탭에서 힙 스냅샷 두 개를 비교하는 것이 가장 빠르다. 메뉴 이름은 Chrome 버전에 따라 조금 다르다.

```mermaid
flowchart TD
    S1["홈 화면에서 시작, 휴지통 아이콘으로 GC"] --> S2["스냅샷 1 촬영"]
    S2 --> S3["의심 라우트에 들어갔다 나오기를 5회 반복"]
    S3 --> S4["다시 GC 후 스냅샷 2 촬영"]
    S4 --> S5["스냅샷 2 에서 Comparison 보기, 기준을 스냅샷 1 로 선택"]
    S5 --> S6["Delta 와 Size Delta 가 양수인 항목 정렬"]
    S6 --> S7{"반복 횟수와 같은 개수인가"}
    S7 -- "예, 5개" --> S8["해당 항목 선택, 하단 Retainers 열기"]
    S7 -- "아니오" --> S9["warm-up 이 덜 끝났거나 정상 캐시, 반복 횟수를 바꿔 재촬영"]
    S8 --> S10["루트까지의 참조 경로에서 끊을 지점 확인"]
```

1. 앱을 홈 화면에 두고 Memory 탭에서 휴지통 아이콘(Collect garbage)을 누른 뒤 "Heap snapshot" 을 선택해 첫 스냅샷을 찍는다. 의심하는 라우트에 들어갔다 나오는 동작을 5번 한다. 다시 휴지통을 누르고 두 번째 스냅샷을 찍는다.
2. 두 번째 스냅샷을 선택하고 상단의 보기를 Summary 에서 Comparison 으로 바꾸고, 비교 대상으로 Snapshot 1 을 고른다. `# Delta` 열이 양수인 생성자를 `# Delta` 로 정렬한다.
3. 반복 횟수가 곧 판별 기준이다. 5번 반복했을 때 Delta 가 정확히 +5 인 항목이 후보다. 특정 컴포넌트의 인스턴스, `HTMLDivElement`, 클로저 `(closure)` 가 +5 로 같이 늘어나면 한 번 이동에 하나씩 새는 구조다. 반복 횟수와 무관하게 늘어나는 항목(문자열, 배열)은 그 항목을 가진 객체를 따라간다.
4. 스냅샷 1 개만 보는 Summary 보기에서는 클래스 필터에 `Detached` 를 입력한다. detached 상태의 DOM 노드만 남는다. 노드를 클릭하면 하단에 Retainers 가 열리고, 이 노드를 붙잡는 참조 경로가 루트부터 나열된다.

Retainers 를 읽을 때 핵심은 맨 아래에서 위로 읽는 것이다. 위의 앱에서는 이런 경로들이 나온다.

```mermaid
flowchart BT
    N["detached div.chart"] --> C1["context in onResize"]
    C1 --> F1["onResize 함수"]
    F1 --> L1["EventListener, resize"]
    L1 --> W["Window, GC 루트"]
    N --> C2["context in 타이머 콜백"]
    C2 --> T["Timer, GC 루트"]
    N --> I["캐시 항목 객체 20000개"]
    I --> M["Map, cache"]
    M --> G["모듈 스코프, GC 루트"]
```

화살표는 노드에서 그 노드를 붙잡는 쪽으로 향한다. 따라서 `window` 에서 시작해 `resize` 리스너, `onResize` 함수, 그 함수의 컨텍스트(클로저가 캡처한 변수들)를 거쳐 `canvas` 에 닿는다. 이 경로의 아무 고리나 하나 끊으면 그 경로는 사라진다. 위 그림처럼 경로가 여럿이면 노드를 선택한 뒤 Retainers 를 한 단계씩 펼쳐서 여러 가지 중 어느 것이 남았는지 하나씩 지워 가며 확인한다. Retainers 에는 `(closure)`, `context`, `system / Context` 같은 항목이 나오는데, 클로저가 변수를 붙잡았다는 뜻이다. 변수명이 같이 보이므로 코드에서 바로 찾을 수 있다.

DevTools 가 없는 환경이나 CI 에서는 스냅샷을 CDP 로 받아 detached 노드를 세는 방법도 있다. 스냅샷 노드 필드에 `detachedness` 가 있고 값이 2 이면 detached 다.

```javascript
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto(process.argv[2], { waitUntil: 'networkidle0' });
const cdp = await page.createCDPSession();

for (let i = 0; i < 10; i++) {
  await page.evaluate(() => { location.hash = '#/chart'; });
  await page.evaluate(() => { location.hash = '#/home'; });
}

let raw = '';
cdp.on('HeapProfiler.addHeapSnapshotChunk', ({ chunk }) => { raw += chunk; });
await cdp.send('HeapProfiler.collectGarbage');
await cdp.send('HeapProfiler.takeHeapSnapshot', { reportProgress: false });

const snap = JSON.parse(raw);
const { node_fields } = snap.snapshot.meta;
const stride = node_fields.length;
const iDetach = node_fields.indexOf('detachedness');
const iName = node_fields.indexOf('name');
const counts = {};
for (let i = 0; i < snap.nodes.length; i += stride) {
  if (snap.nodes[i + iDetach] !== 2) continue;
  const name = snap.strings[snap.nodes[i + iName]].slice(0, 24);
  counts[name] = (counts[name] ?? 0) + 1;
}
console.log(counts);
await browser.close();
```

노드 이름을 24자로 자른 이유가 있다. 스냅샷에서는 DOM 노드 이름이 `<div class="chart" data-payload="xxxx...` 처럼 속성값까지 붙은 문자열로 나온다. 자르지 않고 출력하면 200KB 짜리 속성이 그대로 찍혀 터미널이 멈춘다. 위 앱에서 이동 10회 뒤 누수 버전은 `{ '<div class="chart" data-': 10 }`, 정리 버전은 `{}` 가 나왔다. 앱이 커서 스냅샷이 수백 MB 면 `JSON.parse` 가 느리거나 메모리를 많이 쓴다. 이때는 DevTools 쪽이 낫다.

스냅샷을 찍기 전에 한 가지 짚을 것이 있다. 스냅샷을 찍는 것 자체가 힙을 크게 쓴다. 이미 메모리가 빠듯한 상태에서 찍으면 탭이 죽을 수 있다. 의심 구간을 좁혀서 짧은 세션으로 찍는다. DevTools 의 Performance monitor 패널(JS heap size, DOM Nodes, JS event listeners 그래프)은 스냅샷 없이 값을 계속 보여 주므로 먼저 이걸로 라우트별 증가를 훑는다.

## React 에서 정리를 빠뜨리는 자리

React 컴포넌트에서 정리 담당은 `useEffect` 가 반환하는 함수다. 컴포넌트가 언마운트될 때와, 의존성이 바뀌어 effect 가 다시 실행되기 직전에 호출된다.

```jsx
// 누수
function Ticker() {
  const [price, setPrice] = useState(null);
  useEffect(() => {
    const ws = new WebSocket('wss://example.com/ticker');
    ws.onmessage = (e) => setPrice(JSON.parse(e.data).price);
    window.addEventListener('resize', () => console.log(innerWidth));
    const t = setInterval(() => ws.send('ping'), 10000);
  }, []);
  return <b>{price}</b>;
}
```

위 effect 에는 세 가지 문제가 한꺼번에 있다. 소켓을 안 닫고, 익명 함수 리스너는 어차피 못 지우고(위에서 본 대로), 타이머도 안 멈춘다. 이 컴포넌트를 마운트할 때마다 소켓 하나, 리스너 하나, 타이머 하나가 남는다.

```jsx
function Ticker() {
  const [price, setPrice] = useState(null);
  useEffect(() => {
    const ac = new AbortController();
    const ws = new WebSocket('wss://example.com/ticker');
    ws.onmessage = (e) => setPrice(JSON.parse(e.data).price);
    window.addEventListener('resize', () => console.log(innerWidth), { signal: ac.signal });
    const t = setInterval(() => ws.send('ping'), 10000);

    return () => {
      ac.abort();
      clearInterval(t);
      ws.onmessage = null;
      ws.close();
    };
  }, []);
  return <b>{price}</b>;
}
```

`signal` 로 리스너를 등록하면 익명 함수라도 지울 수 있다. 정리 함수 안 순서에는 의미가 없지만, 하나라도 빠지면 위 flowchart 의 누수 경로가 생긴다. effect 를 작성할 때 "이 effect 가 바깥에 만든 것이 무엇인가" 를 먼저 세고 반환 함수에서 같은 개수를 지운다.

### StrictMode 는 정리 누락을 개발 중에 드러낸다

React 18 은 개발 모드의 StrictMode 에서 마운트 직후 effect 를 실행하고, 곧바로 정리 함수를 부르고, 다시 effect 를 실행한다. 직접 확인해 보면 마운트 한 번에 effect 2회, cleanup 1회가 찍힌다(StrictMode 를 끈 경우는 effect 1회, cleanup 0회). 정리가 빠진 컴포넌트는 개발 중에 소켓이 두 개 열리고 리스너가 두 번 불리므로 이때 눈에 띈다. "개발 모드에서만 두 번 불린다" 며 StrictMode 를 끄면 누수가 든 채로 배포된다. 두 번 불려도 문제가 없게 쓰는 것이 맞다.

### 언마운트 후 setState

비동기 작업이 컴포넌트가 사라진 뒤 끝나서 `setState` 를 부르는 경우가 있다. React 17 까지는 이때 콘솔에 `Can't perform a React state update on an unmounted component` 경고가 떴다. 직접 17 에서 돌려 보면 이 경고가 나오고, React 18 에서는 같은 코드를 돌려도 경고가 나오지 않는다. 18 에서 이 경고를 없앴다.

경고가 없어졌다고 문제가 사라진 것은 아니다. 경고는 증상 중 하나였을 뿐이고, 원인은 사라진 컴포넌트를 위해 요청이 계속 돌고 있다는 점이다. 응답을 기다리는 `fetch` 의 `.then` 콜백이 컴포넌트 변수를 잡고 있어서 응답이 올 때까지 메모리에 남고, 느린 API 라면 그동안 쌓이는 요청이 늘어난다. 더 큰 문제는 순서 꼬임이다. 사용자가 상세 화면 id=1 에서 id=2 로 빠르게 넘기면, 느린 id=1 응답이 id=2 응답 뒤에 도착해서 화면이 id=1 데이터로 덮인다. 언마운트 때만이 아니라 의존성이 바뀔 때도 이전 요청을 취소해야 하는 이유다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant C as UserPage 컴포넌트
    participant N as 네트워크
    U->>C: id=1 진입
    C->>N: fetch /users/1 (signal A)
    U->>C: id=2 로 이동
    C->>C: cleanup 실행, A.abort()
    N-->>C: id=1 요청이 AbortError 로 reject
    C->>C: AbortError 무시, setState 호출 안 함
    C->>N: fetch /users/2 (signal B)
    N-->>C: id=2 응답
    C->>C: setState 로 id=2 데이터 반영
```

`AbortController` 로 이전 요청을 취소하는 훅은 이렇다.

```jsx
function useUser(id) {
  const [state, setState] = useState({ status: 'loading' });

  useEffect(() => {
    const ac = new AbortController();
    setState({ status: 'loading' });

    fetch(`/api/users/${id}`, { signal: ac.signal })
      .then((r) => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json();
      })
      .then((data) => setState({ status: 'ok', data }))
      .catch((err) => {
        if (err.name === 'AbortError') return;
        setState({ status: 'error', error: err });
      });

    return () => ac.abort();
  }, [id]);

  return state;
}
```

`abort()` 를 부르면 대기 중인 `fetch` 프로미스가 `AbortError` 로 reject 된다. Node 20 에서 확인한 결과 `err.name` 은 `AbortError` 였다. 이 에러를 일반 에러로 처리하면 사용자에게 "요청 실패" 가 뜨므로 `catch` 에서 반드시 걸러야 한다. `AbortSignal.timeout(ms)` 로 만든 신호는 `TimeoutError` 로 끝난다. 타임아웃과 취소를 구분해서 처리한다면 둘의 이름이 다르다는 점을 알고 있어야 한다.

취소는 응답 본문을 읽는 중간에도 먹는다. `r.json()` 이 진행 중일 때 abort 하면 그 프로미스도 reject 된다. 반대로 `fetch` 를 쓰지 않는 라이브러리(axios 등)는 버전별로 `signal` 지원 여부가 다르니 쓰는 버전에서 확인한다.

## 고쳤는데도 힙이 늘어난다면

측정 결과가 애매할 때 확인할 것들이다.

- 정상적인 캐시 성장이다. 데이터 라이브러리(React Query, SWR)의 캐시는 의도적으로 응답을 일정 시간 들고 있다. 계속 오르는 것이 아니라 일정 크기에서 멈추는지 본다. 라우트를 100회 돌려도 평평해지면 누수가 아니다.
- 개발 서버에서 측정했다. HMR 클라이언트, StrictMode 이중 실행, 소스맵 때문에 프로덕션 번들보다 힙이 크다. 최종 판정은 프로덕션 빌드를 `vite preview` 같은 것으로 서빙해서 한다.
- 브라우저 확장 프로그램이 낀 상태다. 확장이 페이지에 스크립트를 주입해서 힙을 늘릴 수 있다. 시크릿 창에서 확장을 끄고 다시 잰다.
- `Runtime.getHeapUsage` 는 JS 힙만 본다. 이미지 디코딩 메모리, 캔버스 백버퍼, WebGL 텍스처, `Blob`/`ObjectURL` 은 JS 힙 밖에 있다. `URL.createObjectURL` 로 만든 URL 을 `revokeObjectURL` 하지 않으면 JS 힙에는 안 보이는데 탭 전체 메모리(Chrome 작업 관리자의 "메모리 사용 공간")만 오른다. 힙이 평평한데 탭 메모리가 오르면 이쪽을 의심한다.
- 배포 중에 오래 열려 있던 탭이다. 새 버전으로 배포된 뒤 낡은 탭이 청크를 못 받는 문제는 [배포 후 청크 로딩 실패](SPA_Deployment_Stale_Chunk_Error.md) 에서 다뤘다. 장시간 세션에서 메모리 누수와 함께 자주 만나는 짝이라, 오래 켜 둔 탭에서만 생기는 문제라면 둘 다 의심한다.

누수를 막는 근본 방법은 결국 "만든 곳에서 지운다" 이다. 리스너, 타이머, 소켓, 옵저버, 요청, 라이브러리 인스턴스를 만든 함수(마운트 지점)가 지우는 방법도 같이 반환하게 짜면 짝이 맞는지 한눈에 보인다. 그래도 놓치므로, 라우트 이동 반복 스크립트를 CI 에 하나 올려 두면 누수가 들어오는 PR 에서 노드 수와 리스너 수가 늘어나는 것을 바로 알 수 있다.
