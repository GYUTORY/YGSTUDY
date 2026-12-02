---
title: NestJS Server-Sent Events (SSE)
tags: [nodejs, backend, api, architecture]
updated: 2026-12-02
---

# NestJS Server-Sent Events

SSE는 서버에서 클라이언트로 단방향 실시간 데이터를 푸시하는 HTTP 기반 프로토콜이다. WebSocket과 달리 일반 HTTP 연결을 그대로 쓰고, 브라우저가 자동 재연결을 처리한다.

NestJS에서는 `@Sse()` 데코레이터와 RxJS `Observable`을 조합해 구현한다. 컨트롤러에서 Observable을 반환하면 프레임워크가 `text/event-stream` 응답으로 변환해준다.

이 문서의 재현 결과는 NestJS 12.6.3(Express 어댑터), compression 1.8.2, Node 20, headless Chromium 158에서 직접 돌려서 얻은 값이다. 소스 확인이 필요한 부분은 9.4.3, 10.0.0, 10.3.0의 `sse-stream.js`도 열어봤고, 버전 차이가 있으면 본문에 적었다.

## 기본 구조

```typescript
import { Controller, Sse, MessageEvent } from '@nestjs/common';
import { Observable, interval } from 'rxjs';
import { map } from 'rxjs/operators';

@Controller('events')
export class EventsController {
  @Sse('stream')
  stream(): Observable<MessageEvent> {
    return interval(1000).pipe(
      map(() => ({
        data: { timestamp: new Date().toISOString() },
      })),
    );
  }
}
```

`MessageEvent`는 `data`, `id`, `type`, `retry` 필드를 가진다. `data`에 객체를 넣으면 NestJS가 자동으로 JSON 직렬화한다.

클라이언트에서는 `EventSource`로 연결한다.

```javascript
const source = new EventSource('/events/stream');
source.onmessage = (event) => {
  const payload = JSON.parse(event.data);
  console.log(payload);
};
```

## 구독 생명주기

SSE 핸들러에서 가장 헷갈리는 부분은 "누가 언제 구독하고 언제 해제하는가"다. 핸들러는 Observable을 돌려주기만 하고, 구독은 NestJS 라우터가 한다. 클라이언트가 연결을 끊으면 라우터가 구독을 취소하고, 이때 `finalize`가 실행된다.

```mermaid
sequenceDiagram
    participant Browser as EventSource
    participant Router as NestJS 라우터
    participant Handler as Sse 핸들러
    participant Stream as Observable

    Browser->>Router: GET /events/stream
    Router->>Handler: 핸들러 호출
    Handler-->>Router: Observable 반환
    Router->>Stream: subscribe
    Router-->>Browser: 200 text/event-stream
    loop 이벤트 발생마다
        Stream-->>Router: next
        Router-->>Browser: id, data 프레임
    end
    Browser-->>Router: 연결 종료
    Router->>Stream: unsubscribe
    Stream->>Stream: finalize 실행
```

핸들러 본문은 접속 한 번에 한 번씩 실행되고, 접속을 끊으면 `finalize`가 한 번 실행된다. 로그를 찍어서 확인하면 이렇다.

```
subscribe        <- 핸들러 본문 (curl 로 접속)
finalize         <- curl 종료 직후
```

연결이 열린 직후 클라이언트가 가장 먼저 받는 건 데이터가 아니라 빈 줄(`\n`) 1바이트다. NestJS가 헤더를 보내고 나서 바로 쓰는 값이라서, 첫 이벤트가 오기 전에도 `onopen`이 호출된다. 이벤트가 30분에 한 번 나오는 스트림이라도 연결 자체는 즉시 열린 것으로 보인다.

`finalize`는 정상 종료, 에러, 구독 취소 어디서든 호출된다. 구독 상태를 Map에 쌓는 코드라면 정리는 전부 여기에 건다. 컨트롤러에 `req.on('close')`를 따로 붙이는 방식은 `finalize`와 중복 실행되기 쉬워서 쓰지 않는다.

## EventEmitter와 결합

실제 서비스에서는 1초마다 데이터를 보내는 게 아니라, 특정 이벤트가 발생했을 때 연결된 클라이언트에 데이터를 보내야 한다. `Subject`를 써서 이벤트 기반으로 만든다.

```typescript
import { Injectable } from '@nestjs/common';
import { OnEvent } from '@nestjs/event-emitter';
import { Subject } from 'rxjs';
import { MessageEvent } from '@nestjs/common';

@Injectable()
export class NotificationService {
  private subjects = new Map<string, Subject<MessageEvent>>();

  getStream(userId: string): Subject<MessageEvent> {
    if (!this.subjects.has(userId)) {
      this.subjects.set(userId, new Subject<MessageEvent>());
    }
    return this.subjects.get(userId);
  }

  removeStream(userId: string): void {
    const subject = this.subjects.get(userId);
    if (subject) {
      subject.complete();
      this.subjects.delete(userId);
    }
  }

  @OnEvent('order.created')
  handleOrderCreated(payload: { userId: string; orderId: string }) {
    const subject = this.subjects.get(payload.userId);
    if (subject) {
      subject.next({
        data: {
          type: 'ORDER_CREATED',
          orderId: payload.orderId,
        },
      });
    }
  }
}
```

컨트롤러에서는 Subject를 Observable로 노출한다.

```typescript
@Controller('notifications')
export class NotificationsController {
  constructor(private readonly notificationService: NotificationService) {}

  @Sse('stream')
  @UseGuards(JwtAuthGuard)
  stream(@Request() req): Observable<MessageEvent> {
    const userId = req.user.id;
    return this.notificationService.getStream(userId).asObservable();
  }
}
```

이벤트가 클라이언트에 닿기까지 거치는 단계는 네 개다. 도메인 코드가 `EventEmitter2`로 이벤트를 던지면 `@OnEvent` 핸들러가 받아 `Subject`에 `next`를 호출하고, `Subject`를 구독 중인 Observable마다 클라이언트별 스트림으로 흘러간다.

```mermaid
flowchart LR
    A["EventEmitter2 emit order.created"] --> B["@OnEvent 핸들러"]
    B --> C["Subject.next"]
    C --> D1["Observable 구독 1<br/>userId u1, 탭 A"]
    C --> D2["Observable 구독 2<br/>userId u1, 탭 B"]
    C --> D3["Observable 구독 3<br/>userId u2"]
    D1 --> E1["클라이언트 A 응답 스트림"]
    D2 --> E2["클라이언트 B 응답 스트림"]
    D3 --> E3["클라이언트 C 응답 스트림"]
```

위 코드는 사용자마다 `Subject`를 하나씩 만드는 구조(Map)다. 사용자 수만큼 Subject가 생기고 접속과 종료마다 생성과 삭제를 관리해야 하는데, 이 관리가 다음 절의 버그를 만든다. Subject를 하나만 두고 구독 쪽에서 `filter`로 거르는 구조도 있고, 이 방식은 뒤에서 비교한다.

## 클라이언트 연결 관리와 cleanup

연결이 끊겼을 때 Subject를 Map에서 제거하지 않으면 메모리 누수가 생긴다. `Observable`의 `finalize` 연산자로 cleanup을 처리한다.

```typescript
import { finalize } from 'rxjs/operators';

@Sse('stream')
@UseGuards(JwtAuthGuard)
stream(@Request() req): Observable<MessageEvent> {
  const userId = req.user.id;
  const subject = this.notificationService.getStream(userId);

  return subject.asObservable().pipe(
    finalize(() => {
      this.notificationService.removeStream(userId);
    }),
  );
}
```

`finalize`는 Observable이 완료되거나 에러가 발생하거나 구독이 취소될 때 실행된다. 클라이언트가 탭을 닫으면 NestJS가 구독을 취소하고 `finalize`가 호출된다.

같은 userId로 중복 연결이 들어오는 경우도 고려해야 한다. 위 코드에서 `getStream`은 기존 Subject를 재사용하므로, 이전 연결이 cleanup되면 새 연결도 Subject가 삭제되어버린다. 같은 사용자가 탭 두 개(A, B)로 접속한 상태에서 A를 닫았을 때 로그다.

```
  65 ms  A data "\n"
 315 ms  B data "\n"
 615 ms  A data "id: 1\ndata: {"orderId":"100"}\n\n"
 615 ms  B data "id: 1\ndata: {"orderId":"100"}\n\n"
-- A 연결 종료
 824 ms  B RESPONSE ENDED by server
```

A만 닫았는데 B의 응답이 서버 쪽에서 끝난다. A의 `finalize`가 `subject.complete()`를 부르고, 같은 Subject를 구독하던 B의 스트림도 같이 완료되기 때문이다. 브라우저는 자동으로 재연결하니 화면에서는 티가 안 나지만, 끊겼다가 붙는 사이에 발생한 이벤트는 B가 못 받는다. 탭을 여러 개 쓰는 사용자가 많은 서비스일수록 자주 터진다.

참조 카운트로 해결하는 방법이 있다.

```typescript
private subjects = new Map<string, { subject: Subject<MessageEvent>; count: number }>();

getStream(userId: string): Subject<MessageEvent> {
  if (!this.subjects.has(userId)) {
    this.subjects.set(userId, { subject: new Subject(), count: 0 });
  }
  const entry = this.subjects.get(userId);
  entry.count++;
  return entry.subject;
}

removeStream(userId: string): void {
  const entry = this.subjects.get(userId);
  if (!entry) return;

  entry.count--;
  if (entry.count <= 0) {
    entry.subject.complete();
    this.subjects.delete(userId);
  }
}
```

카운트를 직접 관리하는 대신, 관리할 상태 자체를 없애는 쪽이 더 낫다. Subject를 하나만 두고 구독마다 `filter`로 자기 userId만 통과시키면 접속과 종료가 서로 영향을 주지 않는다.

```typescript
@Injectable()
export class NotificationHub {
  readonly events$ = new Subject<{ userId: string; payload: object }>();

  @OnEvent('order.created')
  onOrderCreated(p: { userId: string; orderId: string }) {
    this.events$.next({ userId: p.userId, payload: { orderId: p.orderId } });
  }
}

@Sse('stream')
stream(@Req() req): Observable<MessageEvent> {
  const userId = req.user.id;
  return this.hub.events$.pipe(
    filter((e) => e.userId === userId),
    map((e) => ({ data: e.payload })),
  );
}
```

같은 재현 시나리오(탭 A, B 접속 후 A 종료)를 이 구조로 돌리면 A가 끊긴 뒤에도 B는 `orderId 101`을 받는다. 대가는 이벤트 한 건마다 접속자 N명 전부에 대해 `filter`를 한 번씩 도는 것이다. Map 구조는 userId로 바로 찾아가므로 접속자가 아주 많으면 그쪽이 유리하다. 이 비용은 재보지 않았다.

## 인증

`EventSource`는 커스텀 헤더를 지정할 수 없다. 생성자에 URL과 `withCredentials` 옵션만 받는다. API 호출은 `Authorization: Bearer ...`로 인증하는 앱에서 SSE만 붙이려고 하면 여기서 막힌다.

헤더 없이 접속하면 가드가 401을 돌려주는데, 브라우저 동작이 중요하다. 200이 아닌 응답을 받은 `EventSource`는 재연결하지 않고 닫는다. Chromium에서 확인한 결과다.

```
헤더 없는 EventSource  ->  ["error readyState=2"]    // 2 = CLOSED, 재시도 없음
```

네트워크가 끊겨서 나는 에러는 `readyState`가 0(CONNECTING)으로 돌아가며 재시도하지만, HTTP 상태 코드가 틀리면 그대로 끝난다. 401을 받고 조용히 멈춘 SSE는 화면에 아무 표시도 없어서 눈치채기 어렵다. `onerror`에서 `readyState === EventSource.CLOSED`를 반드시 확인해야 한다.

### 선택지

쓸 수 있는 방법은 세 가지다. 쿠키, 쿼리스트링의 JWT, 단명 ticket.

```mermaid
flowchart TD
    Start["SSE 접속에 인증이 필요하다"] --> Q1{"프론트와 API가<br/>같은 사이트인가"}
    Q1 -->|예| Cookie["HttpOnly 쿠키<br/>withCredentials"]
    Q1 -->|아니오| Q2{"토큰이 로그,<br/>Referer에 남아도 되는가"}
    Q2 -->|예, 수명이 짧다| Query["쿼리 토큰"]
    Q2 -->|아니오| Ticket["단명 ticket 발급<br/>POST로 받고 쿼리로 전달"]
    Cookie --> Note1["CSRF 고려: GET 이라 상태 변경 금지"]
    Ticket --> Note2["재연결 때 ticket 재사용 문제 처리"]
```

| 방식 | 장점 | 문제 |
|------|------|------|
| HttpOnly 쿠키 | 토큰이 URL에 안 남는다. 재연결 때도 자동으로 따라간다 | 다른 사이트 간 요청이면 SameSite, CORS 설정이 얽힌다. 이 문서의 실험은 same-origin 기준이다 |
| 쿼리 JWT | 구현이 가장 단순하다 | 액세스 로그, 프록시 로그, Referer에 토큰이 남는다. 재연결 때 만료된 토큰으로 접속한다 |
| 단명 ticket | 로그에 남아도 몇 십 초 뒤 쓸모없다 | 서버가 ticket 저장소를 들고 있어야 하고, 자동 재연결과 충돌한다 |

### 가드 하나로 세 방식 받기

세 방식을 한 가드에서 처리하면 컨트롤러는 인증 방식을 몰라도 된다. 이 가드는 `Authorization` 헤더, 쿠키, ticket 순으로 본다.

```typescript
@Injectable()
export class SseAuthGuard implements CanActivate {
  constructor(
    private readonly jwt: JwtService,
    private readonly tickets: SseTicketService,
  ) {}

  async canActivate(ctx: ExecutionContext): Promise<boolean> {
    const req = ctx.switchToHttp().getRequest();

    const ticket = req.query.ticket as string | undefined;
    if (ticket) {
      const userId = this.tickets.consume(ticket); // 한 번 쓰면 삭제
      if (!userId) throw new UnauthorizedException('invalid ticket');
      req.user = { id: userId };
      return true;
    }

    const bearer = req.headers.authorization?.replace(/^Bearer /, '');
    const token = bearer ?? req.cookies?.access_token;
    if (!token) throw new UnauthorizedException();

    const payload = await this.jwt.verifyAsync(token).catch(() => null);
    if (!payload) throw new UnauthorizedException();
    req.user = { id: payload.sub };
    return true;
  }
}
```

쿠키를 읽으려면 `cookie-parser` 미들웨어가 필요하다. 없으면 `req.cookies`가 `undefined`라서 쿠키 방식만 조용히 401이 난다.

ticket 발급은 일반 API다. 평소처럼 Bearer 헤더로 인증하고 ticket을 돌려준다.

```typescript
@Injectable()
export class SseTicketService {
  private readonly tickets = new Map<string, { userId: string; exp: number }>();

  issue(userId: string): string {
    const id = randomUUID();
    this.tickets.set(id, { userId, exp: Date.now() + 30_000 });
    return id;
  }

  consume(id: string): string | null {
    const t = this.tickets.get(id);
    this.tickets.delete(id);
    return t && t.exp > Date.now() ? t.userId : null;
  }
}

@Post('sse-ticket')
@UseGuards(JwtAuthGuard)
issue(@Req() req) {
  return { ticket: this.tickets.issue(req.user.id) };
}
```

실제로 돌려본 결과는 이렇다. Bearer 헤더만 가진 `fetch('/ticket')`로 ticket을 받고, 그 값을 쿼리에 실어 `EventSource`를 만들었다.

```
쿼리 ticket           ->  ["open", "msg id=1 ...", "msg id=2 ..."]
같은 ticket 재사용     ->  ["error readyState=2"]
쿠키(same-origin)      ->  ["open", "msg id=1 ...", "msg id=2 ..."]
```

ticket 저장소가 프로세스 메모리(Map)면 인스턴스가 여러 개일 때 발급받은 인스턴스와 접속하는 인스턴스가 달라서 401이 난다. 다중 프로세스에서는 Redis에 `SET ticket userId EX 30`으로 넣고 소비할 때 지운다. `GETDEL`은 Redis 6.2부터라서 그 아래 버전이면 `MULTI` 안에서 `GET`과 `DEL`을 묶는다.

### ticket과 자동 재연결의 충돌

단명 ticket은 보안상 한 번만 쓰게 만드는 게 맞는데, `EventSource`의 자동 재연결과 정면으로 부딪힌다. 브라우저는 재연결할 때 처음 만든 URL을 그대로 다시 호출한다. ticket은 이미 소비됐으니 401이 나고, 위 실험에서 본 대로 `EventSource`는 그대로 닫혀 버린다. 네트워크가 한 번만 흔들려도 SSE가 영구히 죽는다.

두 가지로 풀 수 있다. 하나는 ticket을 TTL 안에서는 여러 번 쓸 수 있게 두는 것이다. 30초 안에 같은 ticket으로 접속하는 건 허용하고 시간이 지나면 폐기한다. 재연결은 보통 몇 초 안에 일어나지만 장시간 끊긴 뒤에는 막힌다는 한계가 있다. 다른 하나는 닫힌 걸 감지해서 클라이언트가 새 ticket으로 `EventSource`를 다시 만드는 것이다.

```javascript
function connect(lastId) {
  return fetch('/sse-ticket', { method: 'POST', headers: { Authorization: `Bearer ${getToken()}` } })
    .then((r) => r.json())
    .then(({ ticket }) => {
      const qs = new URLSearchParams({ ticket });
      if (lastId) qs.set('lastEventId', lastId);
      const es = new EventSource(`/notifications/stream?${qs}`);
      let last = lastId;
      es.onmessage = (e) => { last = e.lastEventId; handle(e); };
      es.onerror = () => {
        if (es.readyState === EventSource.CLOSED) {
          setTimeout(() => connect(last), 1000);
        }
      };
      return es;
    });
}
```

새로 만든 `EventSource`는 `Last-Event-ID` 헤더를 보내지 않는다. 헤더는 브라우저가 "자동 재연결"을 할 때만 붙이기 때문이다. 그래서 위 코드는 마지막으로 받은 id를 쿼리(`lastEventId`)로 넘기고, 서버는 헤더와 쿼리 둘 다 읽어야 한다. 다음 절에서 이어진다.

헤더를 꼭 써야 하는 환경이면 `fetch`로 스트림을 읽는 클라이언트 라이브러리(`@microsoft/fetch-event-source` 등)가 헤더를 보낼 수 있다. 이 문서에서는 돌려보지 않았다.

### CORS

`EventSource`는 쿠키를 기본으로 보내지 않는다. 인증 쿠키가 필요한 경우 `withCredentials` 옵션을 써야 한다.

```javascript
const source = new EventSource('/notifications/stream', {
  withCredentials: true,
});
```

서버에서는 CORS 설정에 `credentials: true`를 추가한다.

```typescript
// main.ts
app.enableCors({
  origin: 'https://your-frontend.com',
  credentials: true,
});
```

`origin: '*'`과 `credentials: true`는 함께 쓸 수 없다. 브라우저가 차단한다. 명시적인 origin을 지정해야 한다.

가드는 접속할 때 한 번만 실행된다. 토큰이 15분짜리인데 SSE 연결이 두 시간 유지되면 만료된 토큰으로 두 시간 동안 이벤트를 받는다. 권한 회수가 즉시 반영돼야 하는 서비스라면 서버가 주기적으로 토큰 만료를 확인해서 스트림을 `complete`시키거나, 연결 수명을 제한하고 재접속 때 다시 인증하게 해야 한다.

## Last-Event-ID와 재연결 복구

SSE의 장점으로 "자동 재연결"을 꼽지만, 재연결이 되어도 끊겨 있던 동안의 이벤트는 사라진다. 이걸 메우는 장치가 `id` 필드와 `Last-Event-ID` 헤더다. 서버가 이벤트마다 `id`를 붙여서 보내면, 브라우저는 마지막으로 받은 id를 기억했다가 재연결할 때 `Last-Event-ID` 요청 헤더에 담아 보낸다. 서버가 이 값을 읽고 그 뒤의 이벤트를 먼저 다시 보내주면 된다.

```mermaid
sequenceDiagram
    participant Browser as EventSource
    participant Server as NestJS
    participant Buffer as 이벤트 버퍼

    Browser->>Server: GET /stream
    Server-->>Browser: id 7, id 8
    Note over Browser,Server: 네트워크 끊김
    Buffer->>Buffer: id 9, id 10 적재
    Browser->>Server: GET /stream, Last-Event-ID 8
    Server->>Buffer: id 8 이후 조회
    Buffer-->>Server: id 9, id 10
    Server-->>Browser: id 9, id 10 재전송
    Server-->>Browser: 이후 실시간 이벤트
```

### id를 직접 붙여야 하는 이유

`id`를 생략하면 NestJS가 알아서 붙인다. `sse-stream.js`를 보면 `message.id`가 비어 있을 때 스트림 객체 안의 카운터를 올려서 `"1"`, `"2"` 순으로 채운다. curl로 받아보면 실제로 `id: 1`부터 찍힌다.

문제는 이 카운터가 연결마다 새로 시작한다는 점이다. 재연결하면 서버는 새 스트림이고 카운터는 1로 돌아간다. 브라우저가 보낸 `Last-Event-ID: 8`은 새 연결의 `id: 3`과 아무 관계도 없다. 복구를 하려면 서버 전체에서 순서가 맞는 id를 직접 만들어서 `MessageEvent.id`에 넣어야 한다.

### 단일 프로세스 구현

링 버퍼에 최근 이벤트를 쌓고, 접속할 때 `Last-Event-ID` 이후 것을 먼저 흘려보낸 다음 실시간 스트림으로 이어붙인다.

```typescript
@Injectable()
export class EventHub {
  private readonly subject = new Subject<MessageEvent>();
  private buffer: MessageEvent[] = [];
  private seq = 0;

  publish(data: object) {
    const event: MessageEvent = { id: String(++this.seq), data, retry: 500 };
    this.buffer.push(event);
    if (this.buffer.length > 100) this.buffer.shift();
    this.subject.next(event);
  }

  stream(lastId?: string): Observable<MessageEvent> {
    return defer(() => {
      const missed = lastId
        ? this.buffer.filter((e) => Number(e.id) > Number(lastId))
        : [];
      return concat(from(missed), this.subject.asObservable());
    });
  }
}

@Sse('stream')
@UseGuards(SseAuthGuard)
stream(
  @Headers('last-event-id') header?: string,
  @Query('lastEventId') query?: string,
): Observable<MessageEvent> {
  return this.hub.stream(header ?? query);
}
```

`defer`로 감싸는 이유는 접속 시점에 버퍼를 읽기 위해서다. `concat(from(missed), subject)`는 `missed`를 동기적으로 전부 흘린 뒤에 `subject`를 구독한다. Node는 싱글 스레드라 그 사이에 `publish`가 끼어들 수 없고, 재전송분과 실시간분 사이에 누락이나 중복이 생기지 않는다.

`lastId`가 없을 때를 `0`으로 취급하면 안 된다. 처음 짠 버전이 `Number(lastId ?? 0)`으로 비교했는데, 그러면 헤더 없이 처음 접속한 클라이언트에게도 버퍼에 있던 이벤트 13건이 한꺼번에 쏟아졌다. 첫 접속에는 재전송이 없어야 하므로 위 코드는 `lastId`가 있을 때만 필터한다.

### 브라우저에서 확인한 동작

이벤트를 0.3초마다 발행하는 서버에 접속하고, 1.2초 뒤에 서버가 연결을 모두 강제로 끊게 한 결과다. 숫자는 받은 이벤트의 `lastEventId`다.

```
open 5 6 7 8 ERR(0) open 9 10 11 12 13 14 15 16
```

서버 로그는 이렇다.

```
[stream] user user-1 Last-Event-ID = undefined
[hub] replay after undefined -> 0 events
[stream] finalize user-1
[stream] user user-1 Last-Event-ID = 8
[hub] replay after 8 -> 2 events
```

`ERR(0)`은 `onerror`가 호출됐고 `readyState`가 0(CONNECTING)이라는 뜻이다. 브라우저가 알아서 다시 붙고 있는 상태라 에러지만 에러가 아니다. 재접속 때 헤더에 `8`이 실렸고 끊긴 동안 발행된 9, 10을 먼저 받은 뒤 11부터 실시간으로 이어졌다. 이벤트 id가 5부터 시작하는 건 클라이언트가 접속하기 전에 이미 4건이 발행돼 있었기 때문이다.

`retry` 필드는 재접속 간격(ms)을 서버가 지정하는 값이다. 위 실험에서는 500을 줬다. 배포 직후처럼 모든 클라이언트가 동시에 끊겼다 붙는 상황에서는 이 값이 전부 같아 요청이 한꺼번에 몰린다. 서비스 규모가 크면 `retry`에 랜덤 지터를 섞어서 내려보낸다.

### 버퍼 한계

링 버퍼는 크기를 넘으면 오래된 이벤트부터 버린다. 클라이언트가 버퍼 크기보다 많은 이벤트가 쌓일 만큼 오래 끊겨 있었다면 `Last-Event-ID`에 해당하는 이벤트를 찾을 수 없다. 이때 조용히 최신부터 보내면 클라이언트는 이벤트가 빠진 걸 모른다. 찾지 못했을 때 "snapshot을 다시 받아가라"는 이벤트(`type: 'RESYNC'` 등)를 내려보내고, 클라이언트가 REST로 현재 상태를 다시 읽게 하는 방식이 안전하다.

## Redis로 다중 프로세스 브로드캐스트

Subject는 프로세스 메모리에 있다. PM2 cluster 모드나 Kubernetes 파드 여러 개로 띄우면 사용자가 접속한 프로세스와 이벤트가 발생한 프로세스가 다를 수 있다. 이벤트를 처리하는 프로세스에는 구독자가 없어서 이벤트가 버려진다. 로컬에서 프로세스 하나로 테스트할 때는 전혀 드러나지 않다가 `instances: 'max'`로 올리는 순간 일부 알림이 사라진다.

해결책은 프로세스 사이에 메시지 버스를 하나 두는 것이다. 모든 프로세스가 같은 Redis 채널을 구독하고, 이벤트를 발행하는 쪽은 자기 프로세스의 Subject가 아니라 Redis에 발행한다.

```mermaid
flowchart LR
    Domain["도메인 코드<br/>프로세스 B"] -->|"XADD + PUBLISH"| Redis[("Redis")]
    Redis -->|"sse:live 구독"| P1["프로세스 A<br/>live Subject"]
    Redis -->|"sse:live 구독"| P2["프로세스 B<br/>live Subject"]
    P1 --> C1["클라이언트 1"]
    P1 --> C2["클라이언트 2"]
    P2 --> C3["클라이언트 3"]
    Redis -.->|"재접속 시 XRANGE"| P1
```

이벤트를 다른 프로세스에 전달하는 일은 Pub/Sub이 한다. 하지만 Pub/Sub은 발행 순간 구독하고 있던 쪽에만 전달하고 아무것도 저장하지 않는다. 앞 절의 `Last-Event-ID` 복구까지 하려면 이벤트를 어딘가 남겨야 하는데, 프로세스마다 가진 링 버퍼는 서로 달라서 쓸 수 없다. Redis Streams에 `XADD`로 적재하면 이 문제가 풀리고, Stream 엔트리 ID(`1796203289372-0`)를 그대로 SSE `id`로 쓰면 순서가 보장되는 전역 id가 된다.

```typescript
const CHANNEL = 'sse:live';
const STREAM = 'sse:log';

interface SseEvent { id: string; data: object }

// Stream ID 는 "밀리초-순번" 이라 문자열 비교로는 순서가 안 맞는다
const isAfter = (a: string, b: string) => {
  const [am, as] = a.split('-').map(Number);
  const [bm, bs] = b.split('-').map(Number);
  return am > bm || (am === bm && as > bs);
};

@Injectable()
export class SseHub implements OnModuleInit, OnModuleDestroy {
  private readonly redis = new Redis();
  private readonly subscriber = new Redis(); // subscribe 모드 연결은 다른 명령을 못 쓴다
  private readonly live = new Subject<SseEvent>();

  async onModuleInit() {
    await this.subscriber.subscribe(CHANNEL);
    this.subscriber.on('message', (_ch, raw) => this.live.next(JSON.parse(raw)));
  }

  onModuleDestroy() {
    this.redis.disconnect();
    this.subscriber.disconnect();
  }

  async publish(data: object) {
    const id = await this.redis.xadd(STREAM, 'MAXLEN', '~', 1000, '*', 'd', JSON.stringify(data));
    await this.redis.publish(CHANNEL, JSON.stringify({ id, data }));
  }

  stream(lastId?: string): Observable<MessageEvent> {
    return defer(() => {
      const buffered = new ReplaySubject<SseEvent>();
      const liveSub = this.live.subscribe(buffered);
      let cursor = lastId ?? '0-0';

      const replay$ = lastId
        ? defer(() => this.redis.xrange(STREAM, lastId, '+')).pipe(
            mergeMap((rows) => from(rows.map(([id, f]) => ({ id, data: JSON.parse(f[1]) })))),
            filter((e) => isAfter(e.id, lastId)),
            tap((e) => (cursor = e.id)),
          )
        : EMPTY;

      return concat(replay$, defer(() => buffered.pipe(filter((e) => isAfter(e.id, cursor))))).pipe(
        finalize(() => liveSub.unsubscribe()),
      );
    });
  }
}
```

`stream`에서 가장 신경 쓴 곳은 재전송과 실시간 사이의 틈이다. `XRANGE` 응답을 기다리는 동안에도 Pub/Sub 이벤트는 계속 도착한다. 그래서 `XRANGE` 호출보다 먼저 `live`를 `ReplaySubject`로 받아두고, 재전송이 끝난 뒤 `cursor`보다 새로운 것만 통과시킨다. 이 순서를 뒤집어서 재전송을 먼저 하고 나중에 구독하면 그 틈에 발행된 이벤트가 사라진다.

`XRANGE key start end`의 `start`는 기본이 포함 범위다. 이미 받은 마지막 이벤트가 한 번 더 오지 않게 `(lastId`처럼 배타 범위를 쓰고 싶지만, 그 문법은 Redis 6.2부터다. 이 테스트를 돌린 서버는 6.0.16이어서 `(`를 쓰면 에러가 났다. 위 코드는 `lastId`부터 조회하고 `isAfter`로 같은 id를 걸러내서 버전과 관계없이 동작한다.

두 프로세스(3101, 3102)를 띄우고 확인한 결과다. 3101에 접속한 클라이언트가 있고, 발행은 3102에서 한다.

```
317 ms  client@3101  id: 1796203289372-0  data: {"n":"A"}   <- 3102에서 발행
521 ms  client@3101  id: 1796203289578-0  data: {"n":"B"}   <- 3101에서 발행
-- 클라이언트 끊김, 그 사이 3102에서 C, D 발행 + 3101에서 E 발행
-- Last-Event-ID: A 의 id 로 3101에 재접속
id: ...578-0  {"n":"B"}
id: ...782-0  {"n":"C"}
id: ...783-0  {"n":"D"}
id: ...986-0  {"n":"E"}
id: ...544-0  {"n":"LIVE"}     <- 재접속 후 발행한 실시간 이벤트
```

다른 프로세스에서 발행한 이벤트가 도착하고, 끊긴 동안의 이벤트가 순서대로 재전송된 뒤 실시간으로 이어진다. `XADD`의 `MAXLEN ~ 1000`은 대략 1000건을 넘으면 오래된 것을 지우므로, 앞 절에서 말한 "버퍼 한계" 처리는 여기서도 필요하다.

Sticky Session으로 같은 사용자를 항상 같은 인스턴스에 붙이는 방법도 있다. 접속한 인스턴스와 이벤트 발생 인스턴스가 다른 문제는 여전히 남는다. 사용자의 이벤트가 어느 인스턴스에서 생길지 모르는 구조라면 Redis 브로드캐스트가 필요하고, 그러면 Sticky가 있어도 이득이 크지 않다.

## WebSocket과 SSE 선택 기준

두 기술의 차이는 통신 방향에서 나온다.

| 항목 | SSE | WebSocket |
|------|-----|-----------|
| 방향 | 서버 → 클라이언트 | 양방향 |
| 프로토콜 | HTTP/1.1, HTTP/2 | WS/WSS (업그레이드) |
| 재연결 | 브라우저 자동 처리 | 수동 구현 필요 |
| 인증 | 쿠키 사용 가능, 커스텀 헤더는 불가 | 핸드셰이크 시 별도 처리 |
| 프록시 | 일반 HTTP 프록시 통과 | 별도 설정 필요 |

서버에서 클라이언트로 알림만 보내면 되는 경우라면 SSE가 적합하다. 주문 상태 변경, 배치 작업 진행률, 실시간 로그 스트리밍, 알림 센터 같은 케이스다.

클라이언트가 서버로도 데이터를 보내야 하거나, 지연 시간이 극도로 중요하거나, 바이너리 데이터를 전송해야 한다면 WebSocket을 쓴다. 채팅, 게임, 실시간 협업 편집기 같은 케이스다.

아래 흐름도는 위 표와 문단을 판단 순서로 바꾼 것이다. 양방향이 필요한지부터 갈린다는 점을 보면 된다.

```mermaid
flowchart TD
    Start["실시간 통신이 필요하다"] --> Q1{"클라이언트가 서버로도<br/>자주 데이터를 보내는가"}
    Q1 -->|예| WS["WebSocket<br/>채팅, 게임, 협업 편집"]
    Q1 -->|아니오| Q2{"바이너리 전송이나<br/>극단적인 저지연이 필요한가"}
    Q2 -->|예| WS
    Q2 -->|아니오| SSE["SSE<br/>알림, 진행률, 로그 스트리밍"]
```

HTTP/2 환경에서는 하나의 TCP 연결에서 멀티플렉싱이 되므로 HTTP/1.1처럼 연결 수 제한에 걸리지 않는다. 제한이 실제로 어떻게 나타나는지는 주의사항 절에서 다룬다.

## Nginx 프록시 설정

Nginx를 앞단에 두면 SSE가 작동하지 않는 경우가 있다. Nginx가 기본적으로 응답을 버퍼링하기 때문이다. 버퍼링이 활성화되면 NestJS가 데이터를 보내도 Nginx가 쌓아두다가 한꺼번에 보낸다.

아래 시퀀스는 `proxy_buffering`이 켜졌을 때와 꺼졌을 때 같은 이벤트가 클라이언트에 닿는 시점이 어떻게 달라지는지 보여준다.

```mermaid
sequenceDiagram
    participant Client as 브라우저
    participant Nginx as Nginx
    participant Nest as NestJS

    alt proxy_buffering on (기본값)
        Nest->>Nginx: 이벤트 1
        Nest->>Nginx: 이벤트 2
        Nest->>Nginx: 이벤트 3
        Note over Nginx: 버퍼가 찰 때까지 보관
        Nginx->>Client: 이벤트 1, 2, 3 한꺼번에
    else proxy_buffering off
        Nest->>Nginx: 이벤트 1
        Nginx->>Client: 이벤트 1 즉시
        Nest->>Nginx: 이벤트 2
        Nginx->>Client: 이벤트 2 즉시
    end
```

```nginx
location /notifications/stream {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Connection '';

    proxy_buffering off;
    proxy_cache off;

    # SSE는 장시간 연결을 유지한다
    proxy_read_timeout 86400s;
    proxy_send_timeout 86400s;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

`proxy_set_header X-Accel-Buffering no;`를 넣는 예제가 많은데, 이 지시어는 업스트림으로 가는 요청 헤더를 만든다. `X-Accel-Buffering`은 업스트림이 돌려주는 응답 헤더를 Nginx가 읽는 용도라서, 요청 쪽에 넣어도 버퍼링에는 영향이 없다. 위 설정에서 뺐다.

NestJS 쪽에서는 따로 할 일이 없다. `@Sse()` 응답은 `X-Accel-Buffering: no`를 직접 붙여서 나간다. 9.4.3, 10.0.0, 10.3.0, 12.6.3의 `sse-stream.js`에서 모두 확인했고, 실제 응답 헤더도 같다.

```
HTTP/1.1 200 OK
Content-Type: text/event-stream
Connection: keep-alive
Cache-Control: private, no-cache, no-store, must-revalidate, max-age=0, no-transform
Pragma: no-cache
Expires: 0
X-Accel-Buffering: no
Transfer-Encoding: chunked
```

그래서 인터셉터에서 `response.setHeader('X-Accel-Buffering', 'no')`나 `Cache-Control`을 넣는 코드는 필요 없다. 넣어도 `commitHeaders()`가 같은 이름의 헤더를 걸러내고 자기 값을 쓴다. 12.6.3 기준으로 `Cache-Control`을 다르게 주고 싶어도 `@Sse()`로는 바꿀 수 없다.

`proxy_read_timeout` 기본값은 60초다. SSE는 연결을 오래 유지하므로 타임아웃을 늘려야 한다. 그렇지 않으면 60초마다 연결이 끊기고 브라우저가 재연결을 시도하는 패턴이 반복된다. 이벤트가 드문 스트림은 하트비트가 이 타임아웃도 막아준다.

## 하트비트

네트워크 장비(로드 밸런서, 방화벽)는 일정 시간 동안 트래픽이 없으면 연결을 끊기도 한다. 주기적으로 더미 이벤트를 보내는 하트비트로 연결을 유지한다.

```typescript
import { merge, interval } from 'rxjs';
import { map, filter } from 'rxjs/operators';

@Sse('stream')
stream(@Request() req): Observable<MessageEvent> {
  const userId = req.user.id;
  const events$ = this.notificationService.getStream(userId).asObservable();

  const heartbeat$ = interval(30000).pipe(
    map(() => ({ data: { type: 'PING' } } as MessageEvent)),
  );

  return merge(events$, heartbeat$).pipe(
    finalize(() => {
      this.notificationService.removeStream(userId);
    }),
  );
}
```

클라이언트에서 `PING` 타입은 무시하도록 처리한다.

```javascript
source.onmessage = (event) => {
  const payload = JSON.parse(event.data);
  if (payload.type === 'PING') return;
  // 실제 이벤트 처리
};
```

`Last-Event-ID` 복구를 같이 쓰면 하트비트가 함정이 된다. `PING`에 `id`를 안 넣으면 NestJS가 연결 카운터 값(`1`, `2`, ...)을 자동으로 붙이고, 브라우저는 `id`가 있는 이벤트를 받을 때마다 그 값을 마지막 id로 기억한다. 실제 이벤트 id가 `1796203289372-0` 같은 값인데 `PING` 때문에 마지막 id가 `3`으로 덮이면, 재접속 때 서버는 엉뚱한 지점부터 재전송하거나 id를 해석하지 못한다. 하트비트 이벤트에는 직전에 보낸 실제 이벤트의 id를 클로저에 들고 있다가 그대로 넣어준다.

아래 시퀀스는 `PING`에 `id`를 넣지 않았을 때 브라우저가 기억하는 마지막 id가 덮이는 과정이다. 재접속 요청의 `Last-Event-ID` 값에 주목한다.

```mermaid
sequenceDiagram
    participant Browser as EventSource
    participant Server as NestJS

    Server-->>Browser: id 1796203289372-0, 실제 이벤트
    Note over Browser: 마지막 id = 1796203289372-0
    Server-->>Browser: id 3, PING (id 미지정, 자동 부여)
    Note over Browser: 마지막 id = 3 으로 덮임
    Note over Browser,Server: 네트워크 끊김
    Browser->>Server: GET /stream, Last-Event-ID 3
    Note over Server: 해석 불가 또는 엉뚱한 지점부터 재전송
```

## 주의사항

Node.js의 기본 HTTP 서버는 연결당 하나의 스레드가 아니라 이벤트 루프에서 처리하므로, SSE 연결이 많아도 WebSocket처럼 연결 자체의 오버헤드는 크지 않다. 하지만 Subject를 Map으로 관리하는 구조는 메모리를 직접 관리하는 것이므로 cleanup 로직을 꼼꼼히 짜야 한다.

### compression 미들웨어와 버퍼링

SSE가 안 온다는 문의 중에 `compression()` 미들웨어를 의심하는 경우가 많아서 직접 돌려봤다. 결과는 `@Sse()`를 쓰는지에 따라 갈린다.

`@Sse()` 핸들러는 `compression()`을 전역으로 걸어도 정상이다. 응답에 `no-transform`이 들어가 있고 compression이 이 값을 보고 압축을 건너뛰기 때문이다. `Accept-Encoding: gzip`을 보내도 `Content-Encoding`이 붙지 않고 이벤트는 0.5초 간격으로 그대로 도착한다.

```
// @Sse() + app.use(compression())
status 200  content-encoding undefined  content-type text/event-stream
 27 ms chunk 1 bytes
524 ms chunk 21 bytes
1023 ms chunk 21 bytes
```

버퍼링이 실제로 터지는 건 `@Res()`로 응답 객체를 받아 직접 `res.write()`하는 핸들러다. 이 경우 `Cache-Control`을 직접 지정해야 하는데 `no-cache`만 넣고 `no-transform`을 빼먹으면 compression이 gzip을 적용한다.

```typescript
@Get('manual')
manual(@Res() res: Response) {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.flushHeaders();
  let i = 0;
  const t = setInterval(() => res.write(`data: ${i++}\n\n`), 500);
  res.on('close', () => clearInterval(t));
}
```

0.5초마다 `write`를 호출하는데, 클라이언트가 4초 동안 받은 데이터는 이게 전부였다.

```
encoding: gzip
  601 ms 10 bytes        <- gzip 헤더뿐이다. 이후 4초 동안 데이터가 오지 않는다
```

compression이 압축 블록을 채우거나 응답이 끝날 때까지 쌓아두기 때문이다. 해결은 세 가지가 있고 모두 직접 돌려봤다.

| 조치 | 결과 |
|------|------|
| 아무것도 안 함 | gzip 적용, 4초 동안 10바이트(헤더)만 도착 |
| `write` 뒤에 `res.flush()` 호출 | gzip 유지, 0.5초마다 15바이트씩 즉시 도착 |
| `Cache-Control: no-cache, no-transform` | 압축 건너뜀, 0.5초마다 9바이트씩 도착 |

`res.flush()`는 compression이 응답 객체에 붙여주는 메서드다. compression이 없는 환경에서는 존재하지 않아서 `res.flush?.()`로 방어해야 한다. SSE는 이벤트당 수십 바이트라 압축 이득이 거의 없으므로, 직접 쓰는 경우에도 `no-transform`을 넣어서 압축을 건너뛰게 하는 쪽이 낫다. 가능하면 `@Sse()`를 쓴다.

위 실험 결과를 응답이 나가는 경로로 정리하면 `no-transform` 헤더가 갈림길이다.

```mermaid
flowchart TD
    Req["SSE 응답 생성"] --> H{"핸들러 종류"}
    H -->|"@Sse()"| NT["Cache-Control에<br/>no-transform 자동 포함"]
    H -->|"@Res() + res.write"| Q{"no-transform<br/>직접 지정했는가"}
    Q -->|예| NT
    Q -->|아니오| GZ["compression이 gzip 적용"]
    NT --> Skip["압축 건너뜀<br/>이벤트 즉시 도착"]
    GZ --> F{"write 뒤에<br/>res.flush 호출"}
    F -->|예| Now["gzip 유지, 즉시 도착"]
    F -->|아니오| Hold["블록이 찰 때까지 보관<br/>이벤트 지연"]
```

### 브라우저 연결 수 제한

HTTP/1.1에서 브라우저는 같은 도메인으로 동시에 6개까지만 연결한다. SSE는 연결 하나를 계속 점유하므로 이 한도에 곧바로 걸린다. 한 페이지에서 `EventSource` 8개를 연달아 만들어봤다.

```
2초 뒤 open 된 것       [0, 1, 2, 3, 4, 5]
list[0] 을 close 한 뒤  [0, 1, 2, 3, 4, 5, 6]
```

여섯 개만 열리고 나머지 둘은 대기한다. 하나를 닫자 그 자리에 일곱 번째가 열렸다. `onerror`도 `onopen`도 호출되지 않아서 "이벤트가 안 온다"는 증상 말고는 단서가 없다. 한도는 탭이 아니라 브라우저의 도메인 단위로 걸린다고 알려져 있고, 이 실험은 한 탭 기준이다. 사용자가 탭 여섯 개를 열어두면 같은 서비스의 일반 API 요청까지 막힐 수 있다.

서버 쪽 대응은 HTTP/2로 올리는 것이다. 연결 하나에 스트림을 다중화해서 한도가 사실상 없어진다. 클라이언트 쪽에서는 한 페이지에서 `EventSource`를 하나만 만들고 이벤트 `type`으로 구분하는 구조가 낫다. 도메인 샤딩으로 피하는 방법도 있지만 인증 쿠키가 도메인마다 따로 필요해서 번거롭다.

### 중복 접속에서 complete가 전파되는 문제

앞의 "클라이언트 연결 관리와 cleanup" 절에 재현 로그가 있다. 사용자별 Subject를 공유하는 구조에서 탭 하나를 닫으면 같은 사용자의 다른 탭 스트림도 서버가 끝낸다. 재연결로 겉보기에는 복구되니 놓치기 쉽다. 배포 후 알림이 간헐적으로 빠진다는 증상이 나오면 가장 먼저 의심한다.

### 자동 부여 id와 복구

`id`를 안 넣으면 NestJS가 연결 안의 카운터로 `1, 2, 3...`을 붙인다. 이 id는 재연결마다 1부터 다시 시작해서, 복구 로직이 `Last-Event-ID`를 믿고 이벤트를 찾으면 엉뚱한 구간을 재전송하거나 아무것도 못 찾는다. 복구가 필요한 스트림은 반드시 `id`를 직접 넣는다.

### ticket과 재연결

단명 ticket을 쓰면 `EventSource`가 자동 재연결 때 이미 쓴 ticket으로 접속해 401을 받고 영구히 닫힌다. 네트워크가 잠깐 끊겼을 뿐인데 SSE가 사라지는 증상이 나온다. 재생성 코드를 두거나 TTL 안에서는 ticket을 재사용하게 해야 한다.

### 수평 확장

수평 확장 환경에서는 Subject가 프로세스 메모리에 있으므로 문제가 생긴다. 사용자가 인스턴스 A에 SSE로 연결하고, 이벤트가 인스턴스 B에서 발생하면 해당 이벤트가 클라이언트에 전달되지 않는다. Redis로 인스턴스 간 이벤트를 브로드캐스트하는 방법은 앞 절에 정리했다. 로컬에서 프로세스 하나로 테스트하면 문제가 드러나지 않으므로, PM2 `instances`를 2 이상으로 올려서 한 번은 확인해야 한다.
