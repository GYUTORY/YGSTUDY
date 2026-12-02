---
title: Spring SSE (Server-Sent Events)
tags: [spring, web-server, language, java]
updated: 2026-12-02
---

# Spring SSE (Server-Sent Events)

## SSE가 필요한 상황

서버에서 클라이언트로 데이터를 단방향으로 밀어야 할 때 선택지는 세 가지다. 폴링, WebSocket, SSE.

폴링은 클라이언트가 주기적으로 요청을 보내는 방식이라 지연이 생긴다. WebSocket은 양방향이 필요 없는데도 연결 유지 코드를 전부 작성해야 한다. SSE는 HTTP 위에서 동작하고, 클라이언트(브라우저)가 자동 재연결을 처리하며, 단방향 스트림이라 구현이 단순하다.

알림 시스템, 실시간 로그 스트리밍, 주식 시세, 진행률 표시 같은 용도에서 실제로 많이 쓴다. 양방향이 필요하지 않은 이상 WebSocket보다 SSE가 구현과 운영 모두 덜 복잡하다.

SSE는 `text/event-stream` 콘텐츠 타입으로 HTTP 응답을 열어두고, 아래 형식으로 데이터를 흘려보낸다.

```
id: 1
event: message
data: {"type":"notification","content":"새 댓글이 달렸습니다"}

id: 2
event: heartbeat
data: ping

```

각 이벤트는 빈 줄 두 개로 구분된다. 브라우저는 `EventSource` API로 이 스트림을 소비한다.

## Spring MVC: SseEmitter

### 기본 구조

Spring MVC에서는 `SseEmitter`를 반환하면 된다. 컨트롤러가 `SseEmitter`를 반환하는 순간 HTTP 응답은 열린 상태로 유지되고, 다른 스레드에서 `emitter.send()`를 호출할 때마다 데이터가 나간다.

```java
@RestController
@RequestMapping("/api/sse")
public class SseController {

    private final SseEmitterService sseEmitterService;

    @GetMapping(value = "/subscribe/{userId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter subscribe(@PathVariable String userId) {
        // 타임아웃 0L = 무한 대기 (주의사항은 아래 참조)
        SseEmitter emitter = new SseEmitter(30_000L);
        sseEmitterService.register(userId, emitter);
        return emitter;
    }
}
```

```java
@Service
public class SseEmitterService {

    // ConcurrentHashMap 사용 필수. HashMap 쓰면 동시성 문제 발생
    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();

    public void register(String userId, SseEmitter emitter) {
        // remove(key, value) 형태여야 한다. remove(key) 는 재연결한 새 emitter 까지 지운다
        emitter.onCompletion(() -> emitters.remove(userId, emitter));
        emitter.onTimeout(() -> emitters.remove(userId, emitter));
        emitter.onError(e -> emitters.remove(userId, emitter));

        emitters.put(userId, emitter);

        // 구독 직후 초기 이벤트 전송 (연결 확인용)
        try {
            emitter.send(SseEmitter.event()
                    .id("0")
                    .name("connect")
                    .data("connected"));
        } catch (IOException e) {
            emitters.remove(userId, emitter);
        }
    }

    public void sendToUser(String userId, Object data) {
        SseEmitter emitter = emitters.get(userId);
        if (emitter == null) return;

        try {
            emitter.send(SseEmitter.event()
                    .id(String.valueOf(System.currentTimeMillis()))
                    .name("notification")
                    .data(data, MediaType.APPLICATION_JSON));
        } catch (IOException e) {
            emitters.remove(userId, emitter);
            emitter.completeWithError(e);
        }
    }
}
```

### 연결 하나가 지나가는 경로

아래 시퀀스는 구독, 이벤트 전송, 클라이언트 단절 순서다. 스레드가 세 종류 나오는 점을 보면 된다. 요청을 받는 Tomcat exec 스레드, `send()`를 호출하는 별도 풀 스레드, 콜백을 실행하는 Tomcat 스레드다.

```mermaid
sequenceDiagram
    participant C as 브라우저 EventSource
    participant T as Tomcat exec 스레드
    participant M as emitters 맵
    participant P as broadcastExecutor 스레드

    C->>T: GET /api/sse/subscribe/u1
    T->>M: register(u1, emitter)
    T-->>C: 200 text/event-stream, id 0 connect
    Note over T: SseEmitter 를 반환하면 exec 스레드는 풀로 돌아간다. 소켓은 열려 있다
    P->>M: get(u1)
    P-->>C: send() id 1 notification
    Note over C: 브라우저 종료 또는 네트워크 단절
    Note over M: 이 시점에는 아무 콜백도 호출되지 않는다
    P->>M: get(u1)
    P-->>C: send() 실패, Broken pipe
    T->>M: onError, onCompletion 콜백이 remove(u1, emitter)
```

Spring Boot 3.3.5(Tomcat 10.1.31, Java 17)에서 로그를 찍어 확인한 내용이다.

- 컨트롤러 진입부터 `SseEmitter` 반환까지 5ms였다. 이후 `send()`는 풀 스레드(`sse-pool-*`)에서 실행됐다.
- `curl`을 강제 종료하고 8초를 기다려도 `onError`, `onCompletion`, `onTimeout` 어느 것도 호출되지 않았고 emitters 맵 크기는 1 그대로였다. 서버는 쓰기를 시도해야 끊김을 안다.
- 끊긴 뒤 첫 `send()`가 `AsyncRequestNotUsableException`(Spring 6.1.14 기준 `IOException`의 하위 클래스)으로 실패했고, 그 직후 `onError` → `onCompletion`이 호출됐다. 두 콜백은 풀 스레드가 아니라 Tomcat exec 스레드에서 실행됐다.
- 이벤트를 안 보내는 구독자는 끊겨도 맵에 남는다. 아래 Heartbeat 절이 이벤트 전송 외에 끊긴 연결을 찾아내는 역할도 하는 이유다.

콜백에서 `emitters.remove(userId)`로 키만 넘기면 재연결 때 문제가 생긴다. 같은 userId로 재연결하면 새 emitter가 맵에 들어가는데, 서버는 옛 연결이 끊긴 걸 아직 모른다. 옛 emitter가 타임아웃되는 순간 `onCompletion`이 실행되고, 키만 보고 지우면 새 emitter가 사라진다. 실험에서 옛 emitter(타임아웃 4초)가 끝난 뒤 맵 크기가 0이 됐고 `push` 결과가 `none`이었다. 로그에는 `bad onCompletion A -> remove(u1)`만 남고 오류는 없다. `remove(userId, emitter)`로 값까지 비교하면 이 문제가 없다.

### 타임아웃 설정 주의사항

`new SseEmitter(Long timeout)` 생성자에 넘기는 값이 실제로 어디서 동작하는지 이해하지 못하면 설정이 의미 없어진다.

Spring MVC는 기본적으로 비동기 처리를 서블릿 컨테이너(Tomcat)에 위임한다. `SseEmitter`를 반환하면 내부적으로 `AsyncContext`를 시작하고, 타임아웃은 이 `AsyncContext`에 걸린다. 타임아웃이 지나면 Tomcat이 `onTimeout` 콜백을 호출한다.

```java
new SseEmitter();          // 값을 안 넘기면 컨테이너 기본값을 쓴다
new SseEmitter(30_000L);   // 30초
new SseEmitter(0L);        // 타임아웃 없음
new SseEmitter(-1L);       // 이것도 타임아웃 없음. 기본값을 쓰는 게 아니다
```

생성자 값과 설정 프로퍼티가 어떻게 겹치는지 직접 재봤다. 환경은 Spring Boot 3.3.5, Tomcat 10.1.31이고, `curl -N -m 40`으로 연결해 서버가 스트림을 닫기까지 걸린 시간을 쟀다.

| 생성자 | 설정 | 서버가 연결을 닫은 시점 |
|---|---|---|
| `new SseEmitter()` | 없음 | 30.5초 |
| `new SseEmitter()` | `spring.mvc.async.request-timeout=5000` | 5.3초 |
| `new SseEmitter()` | `server.servlet.async.timeout=5000` | 30.8초 (설정이 먹지 않음) |
| `new SseEmitter(3000L)` | 없음 | 4.0초 |
| `new SseEmitter(0L)` | 없음 | 40초 동안 유지 (curl 이 `-m` 으로 끊음) |
| `new SseEmitter(-1L)` | 없음 | 40초 동안 유지 |

기본값은 10초가 아니라 30초였다. 인터넷에 도는 `server.servlet.async.timeout` 설정은 Spring Boot 3.3.5에서 아무 영향이 없었다. 값을 안 넘긴 `SseEmitter`의 타임아웃은 `spring.mvc.async.request-timeout`으로 바꾼다. 생성자에 값을 넘기면 프로퍼티보다 생성자가 우선한다. 3000L이 4.0초에 닫힌 것처럼 설정한 시각에 딱 맞춰 닫히지는 않는다.

```yaml
spring:
  mvc:
    async:
      request-timeout: 60000  # 밀리초. new SseEmitter() 에만 적용된다
```

`onTimeout`에서 `complete()`를 부르지 않으면 어떻게 되는지도 확인했다. 결과는 초기 이벤트를 보냈느냐에 따라 갈린다.

| 상태 | onTimeout 에서 complete() | 클라이언트가 받은 것 |
|---|---|---|
| 초기 이벤트를 이미 보냄 | 호출 안 함 | 정상 종료. `onTimeout` 뒤 `onCompletion`이 호출됨 |
| 아무 이벤트도 안 보냄 | 호출 안 함 | `503` JSON 응답 (`Service Unavailable`) |
| 아무 이벤트도 안 보냄 | 호출함 | `200`, `Content-Type: text/event-stream`, 본문 없음 |

초기 이벤트를 구독 직후 항상 보내는 이 문서의 예제는 `complete()`가 없어도 닫힌다. 이벤트를 하나도 안 보낸 채 타임아웃이 오는 엔드포인트(조건이 맞을 때만 이벤트를 보내는 구독 API 등)는 `503`이 나가므로 `complete()`를 명시해야 한다.

```java
emitter.onTimeout(() -> {
    emitters.remove(userId, emitter);
    emitter.complete();
});
```

### 다중 구독자 브로드캐스트와 스레드 격리

모든 구독자에게 같은 이벤트를 보내는 브로드캐스트는 단순해 보이지만 스레드 문제가 숨어 있다.

`emitter.send()`는 내부적으로 `HttpServletResponse`의 `OutputStream`에 쓰는 작업이다. 이 작업이 느린 클라이언트(네트워크 지연, 버퍼 꽉 참)를 만나면 블로킹된다. 루프에서 순서대로 send를 호출하면 느린 구독자 하나가 전체 브로드캐스트를 지연시킨다.

```java
// 잘못된 방법: 느린 클라이언트가 전체를 블로킹
public void broadcast(Object data) {
    for (Map.Entry<String, SseEmitter> entry : emitters.entrySet()) {
        try {
            entry.getValue().send(data);  // 여기서 블로킹 발생 가능
        } catch (IOException e) {
            emitters.remove(entry.getKey());
        }
    }
}
```

각 `send()`를 별도 스레드에서 실행하면 격리된다.

```java
@Service
public class SseEmitterService {

    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();
    // 브로드캐스트 전용 스레드 풀. 무한정 생성 막기 위해 크기 제한
    private final Executor broadcastExecutor = Executors.newFixedThreadPool(10);

    public void broadcast(String eventName, Object data) {
        emitters.forEach((userId, emitter) ->
            broadcastExecutor.execute(() -> {
                try {
                    emitter.send(SseEmitter.event()
                            .name(eventName)
                            .data(data, MediaType.APPLICATION_JSON));
                } catch (IOException e) {
                    // 전송이 실패하면 Spring 이 onError, onCompletion 콜백을 호출하고
                    // register() 에서 등록한 콜백이 맵에서 제거한다
                }
            })
        );
    }
}
```

이 예제의 이전 버전은 실패한 userId를 `ArrayList`에 모았다가 루프 뒤에서 `emitters::remove`로 지웠다. `execute()`는 작업을 큐에 넣고 바로 돌아오므로 루프 직후에는 리스트가 비어 있다. 정리 코드가 아무것도 지우지 못하고, 풀 스레드 여러 개가 같은 `ArrayList`에 쓰기 때문에 동시성 문제도 생긴다. 앞 절의 실험에서 `send()` 실패 뒤 콜백이 맵에서 제거하는 것을 확인했으므로 별도 정리 목록은 필요 없다.

구독자가 수백 명을 넘어가면 고정 크기 스레드 풀도 병목이 된다. 이 경우 Spring WebFlux로 전환하거나, Virtual Thread(Java 21+)를 쓰는 편이 낫다.

```java
// Java 21: Virtual Thread 기반 Executor
private final Executor broadcastExecutor = Executors.newVirtualThreadPerTaskExecutor();
```

### 스레드와 커넥션 점유 계산

SSE 연결 하나가 잡고 있는 것은 Tomcat 스레드가 아니라 소켓이다. 컨트롤러가 `SseEmitter`를 반환하면 exec 스레드는 풀로 돌아가고, 연결은 `send()`가 호출될 때만 풀 스레드를 잠깐 쓴다. `server.tomcat.threads.max=4`로 서버를 띄우고 SSE 연결 200개를 붙여 확인했다.

| 항목 | 결과 |
|---|---|
| 연 SSE 연결 | 200개 |
| connect 이벤트를 받은 연결 | 200개 |
| Tomcat exec 스레드 | 4개 (설정한 최대치) |
| 연결 200개가 열린 상태에서 일반 요청 응답 | 0.02초 |
| 서버 프로세스의 fd 수 | 44 → 244 (연결 하나당 1개) |

스레드 4개로 연결 200개를 유지하고도 일반 요청이 막히지 않았다. 병목은 스레드가 아니라 연결 한도다. `server.tomcat.max-connections=20`, `accept-count=2`로 낮추고 연결 40개를 붙이면 정확히 20개만 이벤트를 받았다. 이후 일반 API 요청(`GET /threads`)은 응답이 없어서 `curl`이 타임아웃(rc=28)으로 끝났다. SSE 연결이 한도를 채우면 같은 Tomcat이 받는 일반 API도 함께 막힌다.

Spring Boot 3.3.5의 `ServerProperties`를 `javap`로 열어 확인한 기본값은 `threads.max` 200, `max-connections` 8192, `accept-count` 100이다.

용량은 아래 순서로 계산한다.

1. 동시 SSE 연결 수 = 접속 사용자 수 × 사용자당 평균 탭(기기) 수
2. `max-connections` ≥ SSE 연결 수 + 일반 API 동시 연결 수(keep-alive 포함) + 여유분
3. 프로세스 fd 한도(`ulimit -n`) ≥ `max-connections` + 파일·DB 커넥션 등 기존 사용량
4. exec 스레드는 일반 API 처리량 기준으로 잡는다. SSE 연결 수에는 비례하지 않는다
5. 브로드캐스트 한 번에 걸리는 시간 ≈ 구독자 수 × `send()` 평균 소요 ÷ 풀 크기

예를 들어 접속 사용자 5,000명, 평균 1.4탭이면 SSE 연결이 7,000개다. 일반 API가 피크에 1,500개 연결을 쓰면 합이 8,500으로 기본 `max-connections` 8192를 넘는다. 한도를 올리거나, SSE를 별도 서비스로 분리해 일반 API가 연결 한도를 공유하지 않게 한다. 인스턴스를 3대로 나누면 인스턴스당 SSE 연결은 약 2,300개가 되는데, `ip_hash` 같은 sticky 방식은 인스턴스 간 연결 수가 고르지 않을 수 있어 대수만큼 선형으로 줄지 않는다.

5번 식은 느린 클라이언트가 병목이 되는 이유를 보여준다. `send()` 평균이 50ms로 늘어난 구독자가 1,000명이고 풀이 10개라면 한 번의 브로드캐스트가 끝나기까지 약 5초가 걸린다(50ms × 1,000 ÷ 10). 이 값은 계산 예시이고 직접 측정한 수치가 아니다.

## Spring WebFlux: Flux<ServerSentEvent>

### 기본 구조

WebFlux에서는 `Flux<ServerSentEvent<T>>`를 반환한다. 논블로킹이기 때문에 SseEmitter처럼 별도 스레드 관리를 직접 하지 않아도 된다.

```java
@RestController
@RequestMapping("/api/sse")
public class SseController {

    private final SseFluxService sseFluxService;

    @GetMapping(value = "/subscribe/{userId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> subscribe(@PathVariable String userId) {
        return sseFluxService.getStream(userId);
    }
}
```

```java
@Service
public class SseFluxService {

    // Sinks.Many: WebFlux에서 프로그래밍 방식으로 Flux에 데이터를 밀어넣는 API
    private final Map<String, Sinks.Many<String>> sinks = new ConcurrentHashMap<>();

    public Flux<ServerSentEvent<String>> getStream(String userId) {
        Sinks.Many<String> sink = sinks.computeIfAbsent(userId,
                id -> Sinks.many().multicast().onBackpressureBuffer());

        return sink.asFlux()
                .map(data -> ServerSentEvent.<String>builder()
                        .id(String.valueOf(System.currentTimeMillis()))
                        .event("notification")
                        .data(data)
                        .build())
                .doOnCancel(() -> sinks.remove(userId))
                .doOnTerminate(() -> sinks.remove(userId));
    }

    public void sendToUser(String userId, String data) {
        Sinks.Many<String> sink = sinks.get(userId);
        if (sink == null) return;

        Sinks.EmitResult result = sink.tryEmitNext(data);
        if (result.isFailure()) {
            sinks.remove(userId);
        }
    }
}
```

### Heartbeat 처리

네트워크 중간 장비(로드밸런서, Nginx)가 유휴 연결을 끊는 문제를 막으려면 주기적으로 heartbeat를 보내야 한다. 끊긴 클라이언트를 찾는 것도 heartbeat의 일이다. 서버는 쓰기가 실패해야 단절을 알아채므로, 이벤트가 드문 구독자는 heartbeat가 없으면 맵에 오래 남는다.

```java
// MVC: 스케줄러로 heartbeat 전송
@Scheduled(fixedDelay = 15_000)
public void sendHeartbeat() {
    emitters.forEach((userId, emitter) -> {
        try {
            emitter.send(SseEmitter.event().name("heartbeat").data("ping"));
        } catch (IOException e) {
            emitters.remove(userId);
        }
    });
}

// WebFlux: Flux.interval로 heartbeat 병합
public Flux<ServerSentEvent<String>> getStream(String userId) {
    Flux<ServerSentEvent<String>> heartbeat = Flux.interval(Duration.ofSeconds(15))
            .map(tick -> ServerSentEvent.<String>builder()
                    .event("heartbeat")
                    .data("ping")
                    .build());

    Flux<ServerSentEvent<String>> dataStream = sink.asFlux()
            .map(data -> ServerSentEvent.<String>builder()
                    .event("notification")
                    .data(data)
                    .build());

    return Flux.merge(dataStream, heartbeat);
}
```

## 수평 확장: Redis Pub/Sub 연동

단일 서버에서는 `ConcurrentHashMap`으로 emitter를 관리하면 된다. 서버를 여러 대 띄우면 문제가 생긴다. A 서버에 연결된 사용자에게 B 서버에서 이벤트를 보내려 해도, B 서버의 Map에 그 emitter가 없다.

Redis Pub/Sub으로 서버 간 이벤트를 중계하면 해결된다. 아래 도식에서 Redis는 메시지를 모든 인스턴스에 뿌리고, 각 인스턴스는 자기 `emitters` 맵에 해당 userId가 있을 때만 `send()`한다.

```mermaid
flowchart LR
    PUB["이벤트 발생 서버 B<br>publish u1 메시지"] --> RD[("Redis Pub/Sub<br>채널 sse-events")]
    RD --> SA["서버 A<br>emitters 맵 u1"]
    RD --> SB["서버 B<br>emitters 맵 u2"]
    SA -->|"맵에 u1 있음, send"| BR["u1 브라우저"]
    SB -->|"맵에 u1 없음, 버림"| NO["전달 없음"]
```

인스턴스 2대(8081, 8082)를 Redis 6.0.16에 붙여 구독자 u1은 8081에, u2는 8082에 연결하고 `redis-cli publish sse-events 'u1:to-user1'`을 실행했다.

| 발행 메시지 | `publish` 반환값 | 8081 | 8082 |
|---|---|---|---|
| `u1:to-user1` | 2 | 수신, 로컬 emitter 있음, 전송 | 수신, 로컬 emitter 없음, 버림 |
| `u2:to-user2` | 2 | 수신, 로컬 emitter 없음, 버림 | 수신, 로컬 emitter 있음, 전송 |
| `u9:to-nobody` | 2 | 수신, 버림 | 수신, 버림 |

`publish`가 2를 반환했다. 어느 인스턴스에 연결돼 있든 모든 인스턴스가 모든 메시지를 받는다. 사용자가 어디 붙어 있는지 모르는 채로 보낼 수 있다는 장점이 있고, 인스턴스가 N대면 메시지 하나가 N번 역직렬화된다는 비용이 있다. 메시지가 초당 수천 건이면 이 비용이 먼저 눈에 들어온다. 이 실험의 구독 코드는 JDK 소켓으로 RESP를 직접 읽는 임시 구현이었고, 아래의 `RedisMessageListenerContainer` 예제는 이 글에서 실행하지 않았다.

```java
// 이벤트 발행 (어느 서버에서든 호출)
@Service
public class SseEventPublisher {

    private final RedisTemplate<String, String> redisTemplate;
    private final ObjectMapper objectMapper;

    public void publish(String userId, Object event) {
        try {
            SseEvent sseEvent = new SseEvent(userId, objectMapper.writeValueAsString(event));
            redisTemplate.convertAndSend("sse-events", objectMapper.writeValueAsString(sseEvent));
        } catch (JsonProcessingException e) {
            throw new RuntimeException("SSE 이벤트 직렬화 실패", e);
        }
    }
}
```

```java
// Redis 메시지 수신 및 로컬 emitter로 전달
@Component
public class SseRedisSubscriber {

    private final SseEmitterService sseEmitterService;
    private final ObjectMapper objectMapper;

    @Bean
    public MessageListenerAdapter messageListenerAdapter() {
        return new MessageListenerAdapter(this, "onMessage");
    }

    @Bean
    public RedisMessageListenerContainer container(
            RedisConnectionFactory connectionFactory,
            MessageListenerAdapter listenerAdapter) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(connectionFactory);
        container.addMessageListener(listenerAdapter, new PatternTopic("sse-events"));
        return container;
    }

    public void onMessage(String message, String pattern) {
        try {
            SseEvent event = objectMapper.readValue(message, SseEvent.class);
            // 이 서버에 해당 userId의 emitter가 있을 때만 전송
            sseEmitterService.sendToUser(event.getUserId(), event.getData());
        } catch (JsonProcessingException e) {
            log.error("SSE Redis 메시지 파싱 실패", e);
        }
    }
}
```

Redis Pub/Sub은 메시지를 영속하지 않는다. 구독자가 없을 때 발행된 메시지는 사라진다. 수신 보장이 필요하면 Redis Stream이나 Kafka를 써야 한다. 단순 실시간 알림 정도라면 Pub/Sub으로 충분하다.

## Last-Event-ID 재연결과 이벤트 재전송

`EventSource`는 연결이 끊기면 자동으로 다시 붙는다. 이때 마지막으로 받은 이벤트의 `id`를 `Last-Event-ID` 요청 헤더에 실어 보낸다(HTML 스펙에 정의된 동작이다. 이 글의 실험은 브라우저 대신 `curl -H "Last-Event-ID: 2"`로 같은 헤더를 직접 넣었다). 서버가 이 헤더를 읽지 않으면 끊겨 있던 동안의 이벤트는 그대로 사라진다. Pub/Sub은 구독자가 없는 동안의 메시지를 버리기 때문에, 재연결 구간을 메우려면 이벤트를 어딘가에 보관해야 한다.

```mermaid
flowchart TD
    RQ["재연결 요청 도착"] --> H{"Last-Event-ID 헤더가 있는가"}
    H -->|없음| REG["재전송 없이 emitter 등록"]
    H -->|있음| G{"lastId가 보관된 첫 id보다 작은가"}
    G -->|예| RS["event resync 전송, 클라이언트가 전체 조회"]
    G -->|아니오| AF["lastId보다 큰 이벤트만 재전송"]
    RS --> ALL["보관된 이벤트 전부 재전송"]
    ALL --> REG
    AF --> REG
```

분기는 두 번이다. 헤더 유무로 첫 연결과 재연결을 가르고, 재연결이면 요청한 id가 아직 보관 범위 안에 있는지를 본다. 범위 밖이면 중간 이벤트가 이미 지워졌다는 뜻이라 클라이언트에게 알려야 한다.

### 보관 범위를 벗어난 경우

보관 이벤트를 최근 5개로 제한한 인메모리 저장소로 이 경우를 재현했다. id 1~9를 발행해 5~9만 남은 상태에서 `Last-Event-ID: 2`로 재연결하면, 단순 재전송 버전은 `id:5`부터 `id:9`까지만 보낸다. 3번과 4번은 어디에도 없고 클라이언트는 빠졌다는 사실을 알 방법이 없다.

범위 판정과 `resync` 이벤트를 넣은 버전의 결과는 이렇다. 보관 상태는 5~9다.

| Last-Event-ID | 서버 응답 |
|---|---|
| 2 | `event:resync`, 이어서 5~9 재전송 |
| 4 | `event:resync`, 이어서 5~9 재전송 |
| 6 | 7~9 재전송 |
| 9 | 재전송 없음 |

4번은 실제로 유실이 없다(보관 첫 id 5의 바로 앞 id). 그런데도 `resync`가 나간다. 보관 id가 연속된다는 보장이 없는 저장소(아래 Redis Stream)에서는 `lastId`가 보관 첫 id보다 작으면 유실 여부를 알 수 없으므로, 불필요한 `resync`를 감수하고 항상 알린다.

```java
@GetMapping(value = "/replay/{userId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter replay(@PathVariable String userId,
        @RequestHeader(value = "Last-Event-ID", required = false) String lastEventId) throws IOException {
    SseEmitter emitter = new SseEmitter(0L);
    emitter.onCompletion(() -> emitters.remove(userId, emitter));

    synchronized (eventLog) {
        if (lastEventId != null && !eventLog.isEmpty()) {
            long lastId = Long.parseLong(lastEventId);
            if (lastId < eventLog.getFirst().id()) {
                emitter.send(SseEmitter.event().name("resync").data("gap"));
            }
            for (LoggedEvent e : eventLog) {
                if (e.id() > lastId) {
                    emitter.send(SseEmitter.event().id(String.valueOf(e.id())).data(e.data()));
                }
            }
        }
        emitters.put(userId, emitter);
    }
    return emitter;
}
```

재전송과 등록을 같은 락 안에서 한다. 코드를 읽으면 락 없이 재전송을 먼저 하고 등록을 나중에 할 때 그 사이에 발행된 이벤트가 재전송 목록에도 live 전송에도 안 들어간다. 반대로 등록을 먼저 하면 같은 이벤트가 두 번 나갈 수 있다. 이 두 경우는 실행해 보지 않은 추론이다. 인스턴스 사이에서는 락을 공유할 수 없으므로 클라이언트가 이미 처리한 `id` 이하의 이벤트를 무시하게 만들어 두는 편이 안전하다.

### 서버가 여러 대일 때: Redis Stream

인스턴스가 여러 대면 `eventLog`를 인스턴스 메모리에 둘 수 없다. 재연결한 클라이언트가 다른 인스턴스에 붙기 때문이다. 사용자별 Redis Stream에 보관하고, Stream이 만드는 ID(`밀리초-순번`)를 그대로 SSE `id`로 쓰면 별도 카운터가 필요 없다. 아래는 Redis 6.0.16에서 `redis-cli`로 돌린 결과다. Spring에서 이 명령을 호출하는 코드는 이 글에서 실행하지 않았다.

```bash
# 이벤트 발행: 사용자별 키, 최근 100개만 유지, 반환된 ID를 SSE id 로 사용
XADD sse:events:u1 MAXLEN 100 * data '{"type":"comment"}'
# "1796201542992-0"

# 재연결: Last-Event-ID 보다 뒤의 것만 읽는다 (해당 ID 자체는 제외)
XREAD COUNT 100 STREAMS sse:events:u1 1796201542996-0
```

실행하며 걸린 것들이다.

- **XREAD는 지정한 ID를 제외하고 그 뒤부터 읽는다.** msg3~msg7이 남은 Stream에서 두 번째 항목(msg4)의 ID로 읽으니 msg5~msg7만 돌아왔다. `XRANGE key (id +`처럼 `(`로 제외 범위를 쓰는 문법은 Redis 6.0.16에서 `ERR Invalid stream ID specified as stream command argument`로 실패했다. 6.2 이상에서 지원하는 문법이라 버전이 낮은 환경에서는 `XREAD`를 써야 한다.
- **`MAXLEN ~`는 작은 값에서 줄이지 않는다.** `XADD ... MAXLEN ~ 5`로 7개를 넣었는데 `XLEN`이 7이었다. `~`는 내부 노드 단위로만 지우기 때문이다. 정확히 N개로 자르려면 `MAXLEN 100`처럼 `~` 없이 쓴다. 같은 7개를 `MAXLEN 5`로 넣었을 때는 `XLEN`이 5였다.
- **보관 범위를 벗어난 ID로 읽어도 에러가 없다.** 3~7번이 남은 Stream을 `0-1`로 읽으니 에러 없이 3~7번이 돌아왔다. 유실이 있었는지는 Redis가 알려주지 않는다. 앞 절의 `resync` 판정을 서버가 직접 해야 한다. 첫 항목은 `XRANGE sse:events:u1 - + COUNT 1`로 얻는다.
- **`XADD`는 TTL을 갱신하지 않는다.** `EXPIRE`로 3초를 걸고 1초 뒤 `XADD`를 했더니 `TTL`이 2였다. 3초 지나자 키가 사라졌고 `XREAD`는 빈 결과를 돌려줬다. 보관 기간을 "마지막 이벤트로부터 N초"로 하려면 `XADD`마다 `EXPIRE`를 다시 호출한다. 파이프라인으로 묶어 왕복을 한 번으로 줄인다.

### 보관 크기와 기간

크기는 이벤트 수와 페이로드로 정한다. 같은 방식으로 재봤다.

| 구성 | 측정값 |
|---|---|
| 한 키에 200B 페이로드 1,000개 | `MEMORY USAGE` 240,686B (항목당 약 240B) |
| 한 키에 1B 페이로드 1,000개 | 16,178B (항목당 약 16B) |
| 사용자 1,000명, 키당 200B 페이로드 10개 | Redis `used_memory` 3.68MB (기본 사용량 포함) |

항목당 오버헤드가 약 40B이므로 페이로드가 크면 페이로드가 크기를 좌우한다. 사용자 10만 명이 키당 100개씩, 페이로드 200B를 보관하면 대략 240B × 100 × 100,000 = 2.4GB다. 알림 JSON 전체를 넣지 말고 알림 ID만 넣은 뒤 재연결 때 DB에서 조회하는 구성이 이 계산을 크게 줄인다.

보관 기간은 `EXPIRE`로 정한다. 기준은 클라이언트가 끊겼다가 돌아오는 데 걸리는 시간 가운데 서비스가 이벤트로 메워주기로 한 범위다. 그보다 오래 끊긴 클라이언트는 키가 사라져 `XREAD`가 빈 결과를 돌려주므로, 이 경우도 `resync`로 전체를 다시 조회하게 한다. 키가 없는 것과 이벤트가 없는 것을 구분하려면 재연결 시점에 `EXISTS`로 키를 확인한다.

## Spring Security 환경에서 인증 처리

SSE 엔드포인트에 인증을 붙이는 건 일반 REST API보다 까다롭다. 브라우저의 `EventSource`는 커스텀 헤더를 설정하는 API를 제공하지 않는다. Authorization 헤더로 JWT를 전달하는 방식이 동작하지 않는다.

선택지는 두 가지다: 쿠키에 담거나, 쿼리 파라미터로 넘기거나.

### 쿠키 방식

`HttpOnly` 쿠키에 JWT를 담으면 `EventSource` 연결 시 브라우저가 자동으로 쿠키를 전송한다. CSRF 토큰과 함께 쓰거나 SameSite 설정을 맞추면 보안 측면에서 더 낫다.

```java
// Spring Security 설정에서 쿠키 기반 JWT 필터 추가
@Component
public class CookieJwtAuthFilter extends OncePerRequestFilter {

    private final JwtProvider jwtProvider;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        // 쿠키에서 JWT 추출
        String token = Arrays.stream(
                Optional.ofNullable(request.getCookies()).orElse(new Cookie[0]))
                .filter(c -> "access_token".equals(c.getName()))
                .findFirst()
                .map(Cookie::getValue)
                .orElse(null);

        if (token != null && jwtProvider.validate(token)) {
            Authentication auth = jwtProvider.getAuthentication(token);
            SecurityContextHolder.getContext().setAuthentication(auth);
        }

        filterChain.doFilter(request, response);
    }
}
```

### 쿼리 파라미터 방식

쿠키를 쓸 수 없는 환경(모바일 앱, 서버-서버 통신)에서는 쿼리 파라미터로 토큰을 받는다.

```
GET /api/sse/subscribe/user123?token=eyJhbGciOiJIUzI1NiJ9...
```

로그에 토큰이 남는다는 단점이 있다. 토큰 유효기간을 짧게 잡고, SSE 연결 전용 단기 토큰을 별도 발급하는 식으로 보완한다.

```java
@Component
public class QueryParamJwtAuthFilter extends OncePerRequestFilter {

    private final JwtProvider jwtProvider;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        // SSE 엔드포인트에만 쿼리 파라미터 인증 적용
        if (request.getRequestURI().startsWith("/api/sse/")) {
            String token = request.getParameter("token");
            if (token != null && jwtProvider.validate(token)) {
                Authentication auth = jwtProvider.getAuthentication(token);
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

```java
// Security 설정
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf
                // SSE 엔드포인트는 CSRF 비활성화 (EventSource는 CSRF 토큰 전송 불가)
                .ignoringRequestMatchers("/api/sse/**"))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/sse/**").authenticated()
                .anyRequest().authenticated())
            .addFilterBefore(cookieJwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .addFilterBefore(queryParamJwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

WebFlux 환경에서는 `SecurityContextHolder` 대신 `ReactiveSecurityContextHolder`를 사용하고, 필터는 `WebFilter`를 구현한다.

## Nginx 프록시 설정

SSE는 HTTP/1.1의 chunked transfer encoding을 사용한다. Nginx 앞단에서 이벤트가 안 오는 문제는 SSE 디버깅에서 자주 만나지만, 원인이 항상 `proxy_buffering`은 아니었다. nginx 1.18.0에 Spring 서버를 물리고, 3초 동안 1초 간격으로 이벤트 3개를 보내며 클라이언트가 받는 시각을 쟀다.

| nginx 설정 | 클라이언트가 이벤트를 받은 시각 |
|---|---|
| 기본값(`proxy_buffering on`) + `proxy_http_version 1.1` | 푸시 직후 (1.01초, 2.01초, 3.02초) |
| `proxy_buffering off` | 푸시 직후 |
| `proxy_http_version 1.0` | 15.02초에 응답 헤더 170B만 도착, 이벤트는 오지 않음 |
| `gzip on` + `gzip_types text/event-stream`, 클라이언트가 `Accept-Encoding: gzip` 전송 | 15.02초에 압축된 265B가 한꺼번에 도착 |
| 위와 같은 gzip 설정이지만 `Accept-Encoding` 없음 | 푸시 직후 |
| 위와 같은 gzip 설정 + `proxy_buffering off` | 푸시 직후 |
| 위와 같은 gzip 설정 + 백엔드가 `X-Accel-Buffering: no` 응답 헤더 전송 | 푸시 직후 |

기본값과 HTTP/1.1 업스트림에서는 `proxy_buffering on`이어도 이벤트가 바로 나갔다. 지연이 생긴 건 업스트림을 HTTP/1.0으로 붙일 때와 gzip이 걸릴 때였다. 15.02초는 마지막 푸시(3초)에 `proxy_read_timeout 12s`를 더한 값이다. 이벤트가 nginx 안에 묶여 있다가 read timeout으로 연결이 끊길 때 처리됐다는 뜻이다. nginx는 `proxy_http_version`을 지정하지 않으면 업스트림에 1.0으로 붙는다(nginx 문서 기준이며, 이번 실험은 1.0을 명시해서 확인했다).

```mermaid
flowchart TD
    SP["Spring send 호출마다 flush"] --> NG["nginx가 업스트림 응답을 읽음"]
    NG --> V{"업스트림 HTTP 버전이 1.0인가"}
    V -->|예| BUF["nginx 버퍼에 쌓임"]
    V -->|아니오| GZ{"gzip on 이고 클라이언트가 Accept-Encoding gzip 을 보냈는가"}
    GZ -->|아니오| OUT["이벤트마다 클라이언트로 전달"]
    GZ -->|예| PB{"proxy_buffering off 이거나 X-Accel-Buffering no 인가"}
    PB -->|예| OUT
    PB -->|아니오| BUF
    BUF --> TMO["proxy_read_timeout 에 연결이 끊길 때까지 클라이언트에 못 간다"]
```

위 도식의 분기 순서대로 확인하면 된다. 브라우저는 `Accept-Encoding: gzip`을 기본으로 보내지만 `curl`은 `--compressed`를 주지 않으면 안 보낸다. 그래서 `curl`로 재현하면 멀쩡한데 브라우저에서만 이벤트가 늦게 오는 일이 생긴다. 이 경우 해당 location에 `gzip off;`를 두거나 `proxy_buffering off`로 바꾼다.

```nginx
upstream spring_backend {
    server 127.0.0.1:8080;
    keepalive 32;
}

server {
    listen 80;
    server_name example.com;

    location /api/sse/ {
        proxy_pass http://spring_backend;

        # SSE 핵심 설정
        proxy_buffering off;              # gzip 이 걸리는 서버에서는 필수
        gzip off;                         # 서버 전역에 gzip on 이 있으면 SSE location 에서 끈다
        proxy_cache off;                  # 캐시 비활성화
        proxy_http_version 1.1;           # 지정하지 않으면 업스트림에 1.0 으로 붙는다
        proxy_set_header Connection '';   # keep-alive 연결 유지

        # 타임아웃 설정
        proxy_read_timeout 3600s;         # 1시간. 기본값 60s면 연결이 끊김
        proxy_send_timeout 3600s;
        proxy_connect_timeout 75s;

        # 헤더 전달
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # CORS (필요한 경우)
        add_header 'Access-Control-Allow-Origin' '$http_origin' always;
        add_header 'Access-Control-Allow-Credentials' 'true' always;
    }

    location / {
        proxy_pass http://spring_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

`proxy_buffering off`는 gzip이 걸리거나 업스트림 버전이 어긋난 환경에서 안전장치가 된다. SSE 디버깅에서는 이 설정 하나만 보지 말고 위 도식의 순서대로 `proxy_http_version`, `gzip`, 클라이언트의 `Accept-Encoding`을 같이 확인한다.

`proxy_read_timeout`의 기본값은 60초다. Heartbeat 간격보다 길게 설정해야 한다. 예를 들어 15초마다 heartbeat를 보내면 `proxy_read_timeout`은 최소 30~60초 이상으로 잡아야 한다. 이 타임아웃은 직접 확인했다. `proxy_read_timeout 5s`에서 마지막 이벤트 3.01초 뒤 5초가 지난 8.0초에 nginx가 연결을 끊었다. 이벤트도 heartbeat도 오지 않으면 SSE 연결도 유휴 연결로 취급된다.

로드밸런서 뒤에 여러 서버를 둘 때는 SSE 연결이 같은 서버에 유지되도록 sticky session을 설정하거나, Redis Pub/Sub으로 서버 간 이벤트를 중계해야 한다.

```nginx
# sticky session: IP 해시 방식
upstream spring_backend {
    ip_hash;
    server 127.0.0.1:8080;
    server 127.0.0.1:8081;
    keepalive 64;
}
```

## 실제 운영에서 자주 만나는 문제

**클라이언트가 재연결을 무한 반복한다**

서버가 `complete()` 없이 연결만 끊으면 브라우저 `EventSource`가 즉시 재연결을 시도한다. 타임아웃 시 `emitter.complete()`를 명시적으로 호출해야 한다. 재연결 간격은 `retry:` 필드로 조정할 수 있다.

```java
emitter.send(SseEmitter.event().reconnectTime(3000L).data(""));  // 3초 후 재연결
```

**메모리 누수**

연결이 끊겼는데 `emitters` Map에서 제거되지 않으면 메모리가 계속 쌓인다. `onCompletion`, `onTimeout`, `onError` 콜백 세 개를 모두 등록해야 한다. `send()` 실패 시에도 Map에서 제거하는 코드가 있어야 한다.

**첫 이벤트가 바로 안 온다**

브라우저가 응답을 완전히 수신했다고 판단하기 전까지 이벤트를 렌더링하지 않는 경우가 있다. 구독 즉시 더미 이벤트를 하나 보내면 연결이 열렸음을 확인할 수 있고, 첫 데이터 수신이 빨라진다.

**HTTP/2 환경**

HTTP/2는 단일 연결로 다중 스트림을 지원한다. SSE와 HTTP/2를 함께 쓰면 브라우저당 동시 SSE 연결 수 제한(HTTP/1.1은 도메인당 6개)이 사라진다. Nginx에서 HTTP/2를 활성화하면 별도 작업 없이 적용된다. 단, HTTP/2 환경에서 `Connection: keep-alive` 헤더는 무시되므로 Nginx 설정에서 `proxy_http_version 1.1`이 백엔드 통신에는 여전히 필요하다.
