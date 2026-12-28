---
title: Anti-Corruption Layer
tags: [architecture, design-patterns, java, spring]
updated: 2026-12-28
---

# Anti-Corruption Layer

Anti-Corruption Layer(ACL)는 외부 시스템의 모델을 우리 도메인 모델로 번역하는 계층이다. 외부의 필드명, 코드값, 오류 체계가 이 계층 안쪽에서 멈춘다.

Context Map에서 ACL이 차지하는 자리와 짧은 결제 어댑터 예제는 [Bounded Context](Bounded_Context.md)에, 서비스 간 데이터 소유권 문제와 엮은 설명은 [서비스 분해 및 도메인 설계](../MSA/서비스_분해_및_도메인_설계.md)에 있다. 이 문서는 외부 배송사 연동을 예로 들어 계층 내부를 어떻게 나누는지, 어디서 조용히 깨지는지, 언제 걷어내는지를 다룬다.

예제 코드는 Java 17, Spring Boot 3.3.5에서 컴파일하고 테스트를 돌려 확인했다. import와 일부 단순한 record는 생략했다.

## Facade, Adapter, Translator가 맡는 일

세 이름을 섞어 쓰다 보면 `XxxAdapter` 한 클래스에 HTTP 호출, 토큰 처리, 코드 변환, 예외 처리가 다 들어간다. 클래스 하나로 시작해도 되지만, 바뀌는 이유가 서로 다르다는 점은 알고 있어야 나중에 나눌 수 있다.

| 역할 | 아는 것 | 모르는 것 | 바뀌는 때 |
|---|---|---|---|
| Facade | 외부 API의 URL, 호출 순서, 인증, 응답 봉투 | 우리 도메인 | 외부 호출 방식이 바뀔 때 |
| Adapter | 포트 인터페이스, Facade, Translator | 외부 필드의 의미 | 포트나 예외 정책이 바뀔 때 |
| Translator | 외부 DTO와 도메인 모델 양쪽 | 네트워크 | 코드표나 단위가 바뀔 때 |

Facade는 외부 언어로 말한다. 입력도 출력도 외부 DTO다. 배송 상태와 운임을 두 번에 나눠 조회해야 하는 API라면 그 두 번을 한 메서드로 묶는 곳이 Facade다. 외부 API가 호출 한 번으로 끝나고 단순하면 Facade 없이 HTTP 클라이언트를 Adapter가 직접 불러도 된다.

아래 그림에서 볼 것은 외부 DTO가 어디까지 들어오는지다. Translator를 지나면 도메인 타입만 남는다.

```mermaid
flowchart LR
    EXT["배송사 API"]
    subgraph ACL["infrastructure.carrier.fastship"]
        F["Facade<br/>호출 순서, 응답 봉투"]
        A["Adapter<br/>포트 구현, 예외 변환"]
        T["Translator<br/>코드, 시각, 단위 변환"]
    end
    subgraph DOM["domain"]
        P["CarrierGateway<br/>포트"]
        M["TrackingSnapshot<br/>Shipment"]
    end
    EXT -->|"JSON"| F
    F -->|"외부 DTO"| A
    A -->|"외부 DTO"| T
    T -->|"도메인 모델"| M
    A -.->|"implements"| P
```

### 패키지 배치

```text
com.shop.delivery
├── domain
│   ├── CarrierGateway.java              포트. public
│   ├── Shipment.java
│   ├── TrackingSnapshot.java
│   ├── DeliveryStatus.java
│   └── CarrierUnavailableException.java 외 도메인 예외
└── infrastructure
    └── carrier
        └── fastship                     배송사 하나당 패키지 하나
            ├── FastshipCarrierAdapter.java
            ├── FastshipFacade.java
            ├── FastshipTranslator.java
            ├── FastshipClientConfig.java
            └── TraceResponse.java 외 DTO
```

`fastship` 패키지의 클래스는 전부 package-private으로 둔다. 바깥에서 `TraceResponse`를 import하려고 하면 컴파일이 안 된다. Spring은 package-private 클래스도 빈으로 등록하고 Jackson도 package-private record를 역직렬화하므로 동작에는 지장이 없다.

패키지를 `dto`, `client`, `translator`로 다시 쪼개면 이 보호가 깨진다. Java의 package-private은 하위 패키지에 적용되지 않아서 클래스를 `public`으로 열어야 하기 때문이다. 배송사 하나를 평평한 패키지 하나에 담는 편이 낫다.

### 포트를 도메인에 두는 이유

```java
package com.shop.delivery.domain;

public interface CarrierGateway {
    TrackingSnapshot track(TrackingNumber number);
    TrackingNumber requestPickup(PickupRequest request);
}
```

인터페이스를 `infrastructure`에 두면 도메인이 `infrastructure`를 import하게 된다. 구현체를 숨겨도 의존 방향은 바깥을 향한다.

위치보다 자주 놓치는 건 시그니처다. 포트가 도메인 패키지에 있어도 `track(String invNo, String apiVersion)`처럼 생겼다면 외부 API를 옮겨 적은 것에 불과하다. 도메인이 필요로 하는 질문으로 메서드를 만들어야 한다. 배송사를 하나 더 붙인다고 가정했을 때 시그니처를 바꿔야 한다면 외부 모델이 이미 새어 들어온 상태다.

## 배송사 API를 연동하는 코드

연동 대상은 이런 API다. 가상의 배송사지만 특징은 국내 연동 규격서에서 흔히 만나는 것들로 골랐다.

- 오류도 HTTP 200으로 내려주고 본문의 `err_cd`로 구분한다
- 상태는 `"10"`, `"40"` 같은 문자열 코드다
- 시각은 `"20260314083000"`이고 타임존 표기가 없다. 규격서에 한국시간이라고 적혀 있다
- 운임은 전 단위 문자열이다. `"350000"`이 3,500원이다

### 외부 DTO

```java
record TraceResponse(
        @JsonProperty("err_cd") String errCd,
        @JsonProperty("inv_no") String invNo,
        @JsonProperty("stat_cd") String statCd,
        @JsonProperty("upd_dt") String updDt) {}

record FeeResponse(
        @JsonProperty("err_cd") String errCd,
        @JsonProperty("fee_amt") String feeAmt) {}

record TraceBundle(TraceResponse trace, FeeResponse fee) {}
```

DTO 필드는 전부 `String`으로 받는다. 여기서 `LocalDateTime`이나 enum으로 받으면 변환 규칙이 Jackson 설정과 Translator 두 군데로 갈라지고, 실패했을 때 원본 값을 로그에 남기기도 어렵다.

### Facade

```java
@Component
class FastshipFacade {

    private static final String OK = "0000";
    private final RestClient client;

    FastshipFacade(RestClient fastshipRestClient) {
        this.client = fastshipRestClient;
    }

    TraceBundle trace(String invNo) {
        TraceResponse trace = client.get().uri("/v2/trace?inv_no={no}", invNo)
                .retrieve().body(TraceResponse.class);
        requireOk(trace.errCd());
        FeeResponse fee = client.get().uri("/v2/fee?inv_no={no}", invNo)
                .retrieve().body(FeeResponse.class);
        requireOk(fee.errCd());
        return new TraceBundle(trace, fee);
    }

    PickupResponse pickup(PickupBody body, String idempotencyKey) {
        PickupResponse response = client.post().uri("/v2/pickup")
                .header("Idempotency-Key", idempotencyKey)
                .body(body)
                .retrieve().body(PickupResponse.class);
        requireOk(response.errCd());
        return response;
    }

    // HTTP 200 으로 오류를 내려주는 API 라 본문 코드를 봐야 한다
    private void requireOk(String errCd) {
        if (!OK.equals(errCd)) throw new FastshipErrorException(errCd);
    }
}
```

`FastshipErrorException`은 이 패키지 안에서만 쓰는 예외다. 성공 여부 판정이 호출부마다 흩어지지 않도록 Facade에서 끝낸다.

### Translator

```java
@Component
class FastshipTranslator {

    private static final Logger log = LoggerFactory.getLogger(FastshipTranslator.class);
    private static final ZoneId CARRIER_ZONE = ZoneId.of("Asia/Seoul");
    private static final DateTimeFormatter UPD_DT =
            DateTimeFormatter.ofPattern("uuuuMMddHHmmss").withResolverStyle(ResolverStyle.STRICT);

    private final MeterRegistry metrics;

    FastshipTranslator(MeterRegistry metrics) {
        this.metrics = metrics;
    }

    TrackingSnapshot toSnapshot(TraceBundle raw) {
        TraceResponse trace = raw.trace();
        return new TrackingSnapshot(
                new TrackingNumber(trace.invNo()),
                toStatus(trace.statCd()),
                toInstant(trace.updDt()),
                toWon(raw.fee().feeAmt()));
    }

    PickupBody toPickupBody(PickupRequest request) {
        return new PickupBody(request.receiverName(), request.address());
    }

    DeliveryStatus toStatus(String statCd) {
        return switch (statCd == null ? "" : statCd.trim()) {
            case "10" -> DeliveryStatus.ACCEPTED;
            case "20", "30" -> DeliveryStatus.IN_TRANSIT;
            case "40" -> DeliveryStatus.DELIVERED;
            case "91" -> DeliveryStatus.RETURNED;
            default -> {
                log.warn("fastship 미정의 stat_cd=[{}]", statCd);
                metrics.counter("acl.unmapped", "carrier", "fastship", "field", "stat_cd").increment();
                yield DeliveryStatus.UNDETERMINED;
            }
        };
    }

    Instant toInstant(String updDt) {
        return LocalDateTime.parse(updDt, UPD_DT).atZone(CARRIER_ZONE).toInstant();
    }

    // fee_amt 는 전 단위 문자열이다. "350000" = 3,500원
    Optional<BigDecimal> toWon(String feeAmt) {
        if (feeAmt == null || feeAmt.isBlank()) return Optional.empty();
        return Optional.of(new BigDecimal(feeAmt.trim()).movePointLeft(2));
    }
}
```

Translator에는 네트워크도 DB도 없다. 변환 중에 "이 코드는 회원 등급에 따라 다르게 해석한다" 같은 요구가 들어오면 그건 번역이 아니라 업무 규칙이므로 도메인으로 보낸다.

메트릭 태그에 미정의 코드 원본은 일부러 넣지 않았다. 외부에서 온 값을 태그로 쓰면 시계열 수를 우리가 통제하지 못한다. 원본 값은 로그에만 남긴다.

### 도메인 모델

```java
public enum DeliveryStatus { ACCEPTED, IN_TRANSIT, DELIVERED, RETURNED, UNDETERMINED }

public record TrackingSnapshot(
        TrackingNumber number,
        DeliveryStatus status,
        Instant changedAt,
        Optional<BigDecimal> feeInWon) {}

public class Shipment {
    private DeliveryStatus status = DeliveryStatus.ACCEPTED;
    private Instant changedAt = Instant.EPOCH;

    public boolean apply(TrackingSnapshot snapshot) {
        if (snapshot.status() == DeliveryStatus.UNDETERMINED) return false;
        if (!snapshot.changedAt().isAfter(changedAt)) return false;
        status = snapshot.status();
        changedAt = snapshot.changedAt();
        return true;
    }
}
```

`UNDETERMINED`는 "판정하지 못했다"는 도메인 상태다. 무엇을 할지는 `Shipment`가 정한다. 여기서는 기존 상태를 그대로 두고, `changedAt`도 건드리지 않는다. 코드표를 고친 뒤 같은 응답을 다시 받으면 그때 정상 반영된다.

### Adapter와 예외 변환

```java
@Component
class FastshipCarrierAdapter implements CarrierGateway {

    private final FastshipFacade facade;
    private final FastshipTranslator translator;

    FastshipCarrierAdapter(FastshipFacade facade, FastshipTranslator translator) {
        this.facade = facade;
        this.translator = translator;
    }

    @Override
    public TrackingSnapshot track(TrackingNumber number) {
        TraceBundle raw;
        try {
            raw = facade.trace(number.value());
        } catch (FastshipErrorException e) {
            if ("E404".equals(e.code)) throw new TrackingNotFoundException(number.value(), e);
            throw new CarrierContractException("조회 거절 " + e.code, e);
        } catch (ResourceAccessException | HttpServerErrorException e) {
            throw new CarrierUnavailableException("배송사 조회 불가", e);
        } catch (RestClientException e) {
            throw new CarrierContractException("배송사 응답을 해석할 수 없다", e);
        }
        try {
            return translator.toSnapshot(raw);
        } catch (RuntimeException e) {
            throw new CarrierContractException("배송사 응답 변환 실패 " + number.value(), e);
        }
    }
    // requestPickup 은 뒤에서 다룬다
}
```

예외는 호출한 쪽이 취할 행동을 기준으로 나눈다. 외부 오류 코드가 40개라고 도메인 예외를 40개 만들 필요는 없다.

| 도메인 예외 | 원인 | 호출한 쪽의 행동 |
|---|---|---|
| `TrackingNotFoundException` | 본문 `E404` | 운송장 번호를 확인한다 |
| `CarrierUnavailableException` | 타임아웃, 5xx, 연결 실패 | 나중에 다시 시도한다 |
| `CarrierContractException` | 4xx, 깨진 JSON, 없는 날짜, 모르는 오류 코드 | 재시도해도 같다. 사람이 본다 |
| `PickupResultUnknownException` | 요청 전송 후 응답 유실 | 실패로 단정하지 않고 결과를 확인한다 |

점검 시간에 HTTP 200과 HTML 점검 페이지를 함께 내려주는 곳이 있다. 이 응답은 `RestClientException`으로 떨어져 `CarrierContractException`이 된다. 점검이 정기적이라면 HTML 응답만 따로 골라 `CarrierUnavailableException`으로 돌리는 편이 알람 피로가 적다.

원인 예외는 `cause`로 넘긴다. 도메인 코드가 외부 타입을 import하지 않으면서 스택 트레이스에는 원래 오류가 남는다. 대신 `getCause()`를 꺼내 분기하는 코드가 도메인에 생기면 변환한 의미가 없어진다.

## 조용히 깨지는 지점

ACL에서 예외가 터지는 버그는 금방 잡힌다. 오래 가는 건 그럴듯한 값으로 잘못 번역되는 경우다.

### 모르는 코드를 실패로 처리하는 default

`default -> FAILED`는 안전해 보이지만 "모른다"를 "실패했다"로 바꾸는 코드다. [서비스 분해 및 도메인 설계](../MSA/서비스_분해_및_도메인_설계.md)의 결제 예제가 이 형태다. PG사가 부분 승인이나 간편결제 승인용 성공 코드를 하나 추가하면, 고객 카드에서는 돈이 빠졌는데 우리 주문은 결제 실패가 된다. 실패 처리에 재결제 안내나 재고 복구가 걸려 있으면 피해가 뒤로 번진다.

예외도 로그도 없으니 고객 문의나 정산 대사에서 발견된다. 반대로 `default -> SUCCESS`는 미결제 건을 출고시킨다. 어느 쪽이든 모르는 값을 확정 상태로 바꾸는 것이 문제다.

정상 코드와 미정의 코드가 갈라지는 지점은 Translator고, 그 뒤 상태를 바꿀지 말지는 `Shipment`가 정한다.

```mermaid
sequenceDiagram
    participant S as 배송 서비스
    participant A as Adapter
    participant F as Facade
    participant T as Translator
    participant X as 배송사 API
    participant D as Shipment

    S->>A: track(운송장 번호)
    A->>F: trace(inv_no)
    F->>X: GET /v2/trace, /v2/fee
    X-->>F: err_cd 0000, stat_cd
    F-->>A: TraceBundle
    A->>T: toSnapshot(TraceBundle)
    alt stat_cd 40 (정의된 코드)
        T-->>A: DELIVERED
        A-->>S: TrackingSnapshot
        S->>D: apply(snapshot)
        D-->>S: 배송 완료로 전이
    else stat_cd 41 (미정의 코드)
        T->>T: 원본 코드 로그, 카운터 증가
        T-->>A: UNDETERMINED
        A-->>S: TrackingSnapshot
        S->>D: apply(snapshot)
        D-->>S: 기존 상태 유지
    end
```

`UNDETERMINED`를 두는 것만으로는 부족하다. `acl.unmapped` 카운터에 알람을 걸지 않으면 배송이 영원히 "이동 중"에 머무는 다른 조용한 버그가 된다. 결제처럼 돈이 걸린 상태라면 미확정 건을 모아 재조회하는 배치도 필요하다.

도메인 enum에 `UNDETERMINED`를 넣기 싫다면 예외를 던지는 방법도 있다. 단건 조회에서는 괜찮지만, 운송장 500건을 한꺼번에 조회하는 API에서는 모르는 코드 한 건 때문에 나머지 499건까지 버리게 된다.

### 없는 필드가 0이 되는 경우

DTO에 `int`를 쓰면 필드가 응답에서 빠졌을 때 Jackson이 0을 채운다. 명시적인 `null`도 기본 설정에서는 0이다. record의 `int` 컴포넌트도 마찬가지다.

```java
public static class RawResponse {
    public String txn_id;
    public int rslt_cd;      // 0 = 성공
}

mapper.readValue("{\"txn_id\":\"T1\"}", RawResponse.class).rslt_cd;   // 0
mapper.readValue("{\"rslt_cd\":null}", RawResponse.class).rslt_cd;    // 0
```

0이 성공 코드인 API라면 결과 코드가 누락된 응답이 성공으로 읽힌다. [Bounded Context](Bounded_Context.md)의 결제 예제가 `int rslt_cd`에 `0=성공`인 조합이라 여기에 걸린다. `Integer`나 `String`으로 받아야 누락과 0을 구분할 수 있다.

### 시각

타임존 없는 문자열을 `LocalDateTime`으로 도메인까지 들고 가면, 어느 시점엔가 UTC로 도는 서버의 `LocalDateTime.now()`와 비교하게 되고 9시간이 어긋난다. ACL에서 `Instant`로 확정한다. 타임존은 상대 시스템의 속성이므로 Translator의 상수가 맞고, `ZoneId.systemDefault()`를 쓰면 로컬에서는 맞고 컨테이너에서는 틀린다.

패턴 문자열에도 함정이 있다. `ofPattern("yyyyMMddHHmmss")`의 기본 해석 방식은 `SMART`라서 존재하지 않는 날짜를 예외 없이 보정한다.

```java
LocalDateTime.parse("20260230120000", DateTimeFormatter.ofPattern("yyyyMMddHHmmss"));
// 2026-02-28T12:00  — 2월 30일이 28일로 바뀐다
```

`ResolverStyle.STRICT`를 걸면 거부한다. 이때 연도는 `yyyy`가 아니라 `uuuu`로 써야 한다. `yyyy`는 기원전/후 구분이 필요한 연호 기준 연도라 STRICT에서는 멀쩡한 날짜도 파싱에 실패한다.

레거시 DB는 "값 없음"을 `00000000`이나 `99991231`로 적어두는 경우가 많다. 앞의 것은 파싱에서 터지지만 뒤의 것은 유효한 날짜라 그대로 통과한다. "만료일 9999년"이 의미 있는 값인지 빈 값인지는 규격서로 알 수 없을 때가 많아서, 실제 데이터를 조회하고 담당자에게 물어본 뒤 Translator에 규칙으로 적는다.

### 금액과 null

금액 필드는 단위가 이름에 드러나지 않는다. `fee_amt`만 보고 원 단위라고 짐작하면 100배 틀린 운임이 들어가는데, 타입은 맞으니 아무 데서도 오류가 나지 않는다. 도메인 쪽 이름을 `feeInWon`으로 지어두면 적어도 우리 코드 안에서는 다시 헷갈리지 않는다. 통화가 둘 이상이면 금액과 통화를 묶은 `Money` 값 객체로 받는다.

운임이 비어 있을 때 `BigDecimal.ZERO`로 채우는 것도 피한다. "아직 계산되지 않음"이 "무료 배송"으로 바뀐다. `movePointLeft(2)`를 거친 값은 `3500.00`이라 `equals`로 `3500`과 비교하면 `false`가 나온다는 점도 기억해둔다. 비교는 `compareTo`로 한다.

### 레거시 주문 DB를 직접 읽을 때

상대가 API가 아니라 레거시 테이블이어도 구조는 같다. Facade 자리에 조회 쿼리가, 외부 DTO 자리에 행(row) record가 온다. JPA 엔티티로 매핑하면 변경 감지가 걸려 레거시 테이블에 UPDATE가 나갈 수 있으니, 읽기 전용 계정과 `JdbcTemplate`으로 행을 그대로 읽는 쪽이 안전하다.

| 레거시 컬럼 | 그대로 옮기면 | Translator에서 할 일 |
|---|---|---|
| `ORD_STAT CHAR(4)` = `'10  '` | DB와 드라이버에 따라 공백이 붙어 와 코드 비교가 어긋난다 | `trim()` 후 매핑 |
| `DEL_YN` = `'Y'`, `'N'`, `NULL`, `' '` | `"Y".equals()`가 null을 미삭제로 본다 | null과 공백의 의미를 확인해 명시 |
| `END_DT` = `'99991231'` | 유효한 날짜로 통과한다 | `Optional.empty()` 또는 무기한 |
| `ORD_AMT NUMBER` | 부가세 포함 여부를 알 수 없다 | 정산 데이터와 대조해 확정 |

### 외부 타입이 새는 통로

DTO를 package-private으로 막아도 다른 길이 남는다.

- `TrackingSnapshot`에 `Map<String, Object> raw`를 "혹시 몰라서" 넣는다. 몇 달 뒤 도메인 어딘가에 `raw.get("stat_cd")`가 생긴다. 원본이 필요하면 ACL에서 별도 테이블이나 로그로 보관한다
- 도메인 서비스가 `RestClientException`을 catch한다. HTTP 클라이언트를 바꾸는 순간 그 catch는 죽은 코드가 되고 컴파일러는 알려주지 않는다
- `DeliveryStatus.DELIVERED("40")`처럼 도메인 enum에 외부 코드를 넣는다. 두 번째 배송사에서는 `"40"`이 반송일 수 있다
- 외부 오류 메시지를 도메인 예외 메시지에 붙여 화면까지 내보낸다

## 타임아웃, 재시도, 멱등키의 위치

네트워크 관련 설정은 ACL 안에 두지만, 멱등키만은 바깥에서 만들어 들어와야 한다.

| 항목 | 위치 | 이유 |
|---|---|---|
| 타임아웃 | HTTP 클라이언트 설정 | 배송사마다 응답 특성이 다르다 |
| 조회 재시도 | Facade 또는 Adapter 중 한 곳 | 상태를 바꾸지 않는 호출이라 반복해도 된다 |
| 쓰기 재시도 | 애플리케이션 계층 | 결과 확인이 먼저인지는 업무가 정한다 |
| 멱등키 생성 | 도메인 또는 애플리케이션 계층 | 재시도와 프로세스 재시작을 넘어 같은 값이어야 한다 |
| 멱등키 전달 | Facade | 헤더 이름은 외부 규격이다 |

```java
@Bean
RestClient fastshipRestClient(@Value("${fastship.base-url}") String baseUrl) {
    HttpClient http = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(1))
            .build();
    JdkClientHttpRequestFactory factory = new JdkClientHttpRequestFactory(http);
    factory.setReadTimeout(Duration.ofSeconds(3));
    return RestClient.builder().baseUrl(baseUrl).requestFactory(factory).build();
}
```

### 쓰기 요청의 타임아웃은 실패가 아니다

집하 요청을 보내고 응답을 못 받았다면 배송사에는 접수됐을 수도 있다. 이걸 실패로 번역해 다시 요청하면 기사가 두 번 온다. 연결조차 못 한 경우와 보낸 뒤 끊긴 경우를 Adapter에서 갈라야 한다.

```java
@Override
public TrackingNumber requestPickup(PickupRequest request) {
    try {
        PickupResponse raw = facade.pickup(translator.toPickupBody(request), request.requestId());
        return new TrackingNumber(raw.invNo());
    } catch (FastshipErrorException | HttpClientErrorException e) {
        throw new CarrierContractException("집하 요청 거절", e);
    } catch (ResourceAccessException e) {
        if (neverSent(e)) throw new CarrierUnavailableException("배송사 연결 실패", e);
        throw new PickupResultUnknownException(request.requestId(), e);
    } catch (RuntimeException e) {
        throw new PickupResultUnknownException(request.requestId(), e);
    }
}

private boolean neverSent(ResourceAccessException e) {
    return e.getCause() instanceof ConnectException
            || e.getCause() instanceof HttpConnectTimeoutException;
}
```

이 구분은 HTTP 클라이언트에 의존한다. `JdkClientHttpRequestFactory`는 연결 타임아웃을 `HttpConnectTimeoutException`으로 던져서 타입으로 구분된다. `SimpleClientHttpRequestFactory`는 연결과 읽기 타임아웃이 둘 다 `SocketTimeoutException`이고 메시지만 `Connect timed out`, `Read timed out`으로 다르다. 요청 팩토리를 바꾸면 위 코드가 컴파일은 되면서 연결 실패까지 전부 불명으로 분류한다.

```mermaid
stateDiagram-v2
    [*] --> 요청생성: requestId 저장
    요청생성 --> 접수됨: 정상 응답
    요청생성 --> 거절됨: 4xx 또는 err_cd
    요청생성 --> 요청생성: 연결 실패, 같은 requestId로 재시도
    요청생성 --> 결과불명: 읽기 타임아웃, 5xx
    결과불명 --> 접수됨: 재조회로 확인
    결과불명 --> 요청생성: 미접수 확인
    접수됨 --> [*]
    거절됨 --> [*]
```

`requestId`는 호출 전에 DB에 저장한다. Facade에서 `UUID.randomUUID()`로 만들면 재시도할 때마다 새 키가 나가 멱등키 역할을 못 한다. 배송사가 멱등키를 지원하지 않는다면 "우리 주문번호로 접수 내역 조회" API라도 있는지 확인하고, 재요청 전에 그걸 먼저 부른다.

재시도를 여러 층에 두면 횟수가 곱해진다. Facade에서 3회, 서비스에서 3회면 장애 난 배송사에 요청 하나당 9번이 나간다. 한 층에만 둔다.

트랜잭션 안에서 외부 호출을 하면 응답을 기다리는 동안 DB 커넥션을 잡고 있게 된다. 요청 저장과 호출을 분리하는 방법은 [트랜잭셔널 아웃박스 패턴](../MSA/트랜잭셔널_아웃박스_패턴.md)에서 다룬다.

## 이벤트 컨슈머 쪽 ACL

동기 호출에는 Adapter를 잘 두면서 컨슈머에서는 외부 이벤트 클래스를 그대로 도메인 서비스에 넘기는 경우가 많다. 들어오는 방향만 다를 뿐 같은 외부 모델이다.

컨슈머에서는 리스너가 Adapter 역할을 한다. 포트를 구현하는 대신 애플리케이션 서비스를 호출하고, Translator는 동기 호출과 함께 쓴다.

```java
@KafkaListener(topics = "fastship.trace.v2", groupId = "delivery")
void onMessage(String payload) {
    TraceEvent event;
    TrackingSnapshot snapshot;
    try {
        event = mapper.readValue(payload, TraceEvent.class);
        snapshot = new TrackingSnapshot(
                new TrackingNumber(event.invNo()),
                translator.toStatus(event.statCd()),
                translator.toInstant(event.updDt()),
                Optional.empty());
    } catch (JsonProcessingException | RuntimeException e) {
        unmapped.save("fastship.trace.v2", payload, e.toString());
        return;
    }
    if (snapshot.status() == DeliveryStatus.UNDETERMINED) {
        unmapped.save("fastship.trace.v2", payload, "stat_cd=" + event.statCd());
        return;
    }
    applyTracking.handle(event.evtId(), snapshot);
}
```

동기 호출과 달라지는 부분은 번역 실패를 다루는 방식이다. 동기 조회는 다시 물어보면 되지만 이벤트는 오프셋을 커밋하면 지나간다. 그래서 원본을 저장해두고, 코드표를 고친 뒤 재처리한다. 반대로 예외를 그대로 던지면 에러 핸들러가 같은 메시지를 재시도하는 동안 그 파티션의 뒤 메시지가 밀린다. 번역 실패는 몇 번을 다시 해도 결과가 같으므로 재시도 대상이 아니다.

```mermaid
flowchart TD
    K["fastship.trace.v2"] --> P{"역직렬화와 변환"}
    P -->|"실패"| U["원본 보관 테이블"]
    P -->|"UNDETERMINED"| U
    P -->|"성공"| H["ApplyTracking"]
    H -->|"DB 장애 등 일시 오류"| R["예외 전파, 컨슈머 재시도"]
    H -->|"정상"| C["오프셋 커밋"]
    U --> C
    U -.->|"코드표 수정 후 재처리"| P
```

`try` 블록에 `applyTracking.handle()`을 넣지 않은 이유가 그림의 갈림길이다. 같이 묶으면 DB 순단도 번역 실패로 분류돼 보관 테이블로 빠지고, 재시도하면 끝났을 일이 수동 재처리가 된다.

중복과 순서는 `evtId`와 `changedAt`으로 거른다. 외부 시각이 초 단위라면 같은 초에 상태가 두 번 바뀔 때 `isAfter` 비교가 뒤의 것을 버린다. 배송사가 시퀀스 번호를 준다면 그쪽을 쓴다.

## 테스트

### 변환기 단위 테스트

Translator는 순수 변환이라 테스트가 싸다. 규격서의 코드표를 그대로 옮기고, 표에 없는 값을 반드시 넣는다.

```java
class FastshipTranslatorTest {

    private final SimpleMeterRegistry metrics = new SimpleMeterRegistry();
    private final FastshipTranslator translator = new FastshipTranslator(metrics);

    @ParameterizedTest
    @CsvSource({"10,ACCEPTED", "20,IN_TRANSIT", "30,IN_TRANSIT", "40,DELIVERED", "91,RETURNED"})
    void 문서에_있는_코드(String code, DeliveryStatus expected) {
        assertThat(translator.toStatus(code)).isEqualTo(expected);
        assertThat(metrics.find("acl.unmapped").counter()).isNull();
    }

    @ParameterizedTest
    @NullSource
    @ValueSource(strings = {"", "41", "DELIVERED"})
    void 모르는_코드는_판정을_보류하고_센다(String code) {
        assertThat(translator.toStatus(code)).isEqualTo(DeliveryStatus.UNDETERMINED);
        assertThat(metrics.counter("acl.unmapped", "carrier", "fastship", "field", "stat_cd").count())
                .isEqualTo(1.0);
    }

    @Test
    void 한국시간을_UTC로_바꾼다() {
        assertThat(translator.toInstant("20260314083000")).isEqualTo(Instant.parse("2026-03-13T23:30:00Z"));
    }

    @Test
    void 없는_날짜는_거부한다() {
        assertThatThrownBy(() -> translator.toInstant("20260230120000"))
                .isInstanceOf(DateTimeException.class);
    }
}
```

시각 테스트는 한국시간 오전 9시 이전 값으로 만든다. UTC로 바꾸면 날짜가 하루 앞으로 넘어가서, 타임존을 빼먹은 구현이 날짜까지 틀리는 걸 눈으로 볼 수 있다.

### Adapter와 계약 테스트

타임아웃과 예외 변환은 실제 소켓이 있어야 검증된다. `MockRestServiceServer`는 요청 팩토리를 바꿔치기해서 타임아웃 설정이 테스트를 타지 않는다. WireMock으로 지연을 준다.

```java
@Test
void 응답이_늦으면_집하_결과는_실패가_아니라_불명이다() {
    carrier.stubFor(post("/v2/pickup").willReturn(
            okJson("{\"err_cd\":\"0000\",\"inv_no\":\"A1\"}").withFixedDelay(4_000)));

    assertThatThrownBy(() -> gateway.requestPickup(new PickupRequest("REQ-1", "김수령", "서울")))
            .isInstanceOf(PickupResultUnknownException.class);

    carrier.verify(1, postRequestedFor(urlEqualTo("/v2/pickup"))
            .withHeader("Idempotency-Key", equalTo("REQ-1")));
}
```

WireMock 스텁은 우리가 이해한 규격일 뿐이다. 상대가 응답을 바꿔도 이 테스트는 계속 초록불이다. 계약이 지켜지는지는 상대 쪽을 실제로 건드려야 안다.

- 상대가 사내 팀이면 Pact 같은 소비자 주도 계약 테스트를 상대 CI에 건다. 상대가 검증을 돌려주지 않으면 의미가 없다
- 외부 업체면 샌드박스를 하루 한 번 호출해 필드 존재와 형식을 검사한다. 외부 장애로 우리 배포가 막히지 않도록 PR 빌드와 분리한다
- 샌드박스가 없으면 운영 응답을 개인정보를 지우고 저장해 스텁으로 쓴다. 규격서 예시보다 실제 응답이 훨씬 지저분하다

### ArchUnit 의존성 검사

```java
@AnalyzeClasses(packages = "com.shop.delivery", importOptions = ImportOption.DoNotIncludeTests.class)
class DeliveryArchitectureTest {

    @ArchTest
    static final ArchRule 도메인은_바깥을_모른다 = noClasses()
            .that().resideInAPackage("..delivery.domain..")
            .should().dependOnClassesThat().resideInAnyPackage(
                    "..infrastructure..", "org.springframework..", "com.fasterxml.jackson..");

    @ArchTest
    static final ArchRule ACL_내부는_공개하지_않는다 = classes()
            .that().resideInAPackage("..infrastructure.carrier.(*)..")
            .should().notBePublic();
}
```

첫 규칙에는 구멍이 있다. ArchUnit 1.3.0에서 도메인 클래스가 `RestClientException`을 catch만 하고 그 객체의 메서드를 부르지 않으면 위반으로 잡히지 않았다. `e.getMostSpecificCause()`처럼 메서드를 호출하면 잡힌다. 도메인을 별도 Gradle 모듈로 떼어 `spring-web` 의존성을 아예 빼면 import부터 컴파일이 안 된다.

두 번째 규칙은 누군가 IDE 자동 수정으로 DTO에 `public`을 붙였을 때 걸린다.

규칙을 쓸 때 패키지 이름 오타를 조심해야 한다. ArchUnit 1.3.0에서 `that()` 쪽 패키지를 틀리면 검사 대상이 없다며 실패하지만, `dependOnClassesThat()` 쪽을 `..infrastucture..`로 틀리면 그대로 통과한다. 규칙을 추가한 날 도메인 클래스에 일부러 `@Component`를 붙여보고 빨간불이 뜨는지 확인해두면 된다.

## 두지 않아도 되는 경우

ACL은 공짜가 아니다. 필드 하나를 추가하려면 외부 DTO, Translator, 도메인 모델, 테스트를 모두 고쳐야 한다. 상류 모델을 그대로 쓰는 Conformist와 비교하면 변경이 번지는 범위가 다르다.

```mermaid
flowchart LR
    subgraph CF["Conformist"]
        U1["상류 모델 변경"] --> S1["주문 서비스"]
        U1 --> S2["배송 도메인"]
        U1 --> S3["알림"]
        U1 --> S4["우리 DB 스키마"]
    end
    subgraph AC["ACL"]
        U2["상류 모델 변경"] --> T1["외부 DTO, Translator"]
        T1 -.->|"의미가 바뀔 때만"| D1["배송 도메인"]
    end
```

점선을 봐야 한다. 필드명이나 코드값이 바뀌면 ACL에서 막히지만, "배송 완료"가 문 앞 도착에서 수령 확인으로 바뀌는 식의 의미 변경은 ACL을 뚫고 들어온다. ACL이 있으니 상류 변경에 신경 쓰지 않아도 된다고 여기면 여기서 당한다.

이런 경우라면 두지 않는 쪽이 낫다.

- 지킬 도메인 규칙이 없다. 외부 데이터를 받아 화면에 뿌리거나 다른 곳으로 넘기는 기능이면 번역할 대상 모델이 없다
- 상류 모델이 이미 쓸 만하고 안정적이다. 표준 규격이거나 같은 팀이 관리하는 컨텍스트라면 Conformist로 충분하다
- 곧 버릴 코드다. 한 달짜리 행사용 연동에 네 계층을 만들 이유가 없다
- Translator가 같은 이름의 필드를 1:1로 복사하기만 한다. 두 모델이 실제로 같다는 신호다

마지막 항목은 판단이 갈린다. 지금은 같아도 상류를 우리가 통제하지 못한다면 얇은 Translator를 남겨둘 만하다. 상류도 우리 팀 것이라면 지운다. 애매하면 외부 호출을 클래스 하나로 모아두는 데서 멈추고, 외부 코드값을 해석하는 `if`가 두 번째 장소에 생길 때 Translator를 뽑아낸다.

## 레거시를 제거한 뒤 ACL 걷어내기

외부 업체 연동의 ACL은 계약이 끝날 때까지 간다. 레거시 이관용 ACL은 다르다. 끝이 정해진 코드인데도 레거시가 꺼진 뒤 몇 년씩 남아, 신규 시스템 응답을 레거시 형식으로 바꿨다가 다시 되돌리는 코드가 되기도 한다.

걷어낼 시점은 코드가 아니라 트래픽으로 판단한다. Adapter 호출 수를 메트릭으로 남겨두고, 월말 정산이나 분기 배치처럼 드물게 도는 작업의 주기를 한 번 넘길 때까지 0이 유지되는지 본다. 일주일 동안 호출이 없다고 지웠다가 월말 배치에서 터지는 경우가 있다.

```mermaid
flowchart TD
    A["신규 구현을 같은 포트에 추가"] --> B["설정으로 구현 전환"]
    B --> C{"레거시 Adapter 호출이<br/>가장 긴 배치 주기 동안 0인가"}
    C -->|"아니오"| D["호출자 추적 후 이전"]
    D --> C
    C -->|"예"| E["레거시 패키지 삭제"]
    E --> F{"포트 구현이 하나뿐이고<br/>같은 프로세스 안인가"}
    F -->|"예"| G["포트 제거 검토"]
    F -->|"아니오"| H["포트 유지"]
```

레거시 패키지를 지우는 일은 쉽다. 배송사마다 패키지를 하나로 묶어뒀다면 디렉터리 삭제와 설정 정리로 끝나고, 컴파일 오류가 나는 곳이 곧 새고 있던 곳이다.

흔적은 도메인 쪽에 남는다. 레거시에만 있던 상태값, 레거시 키를 담던 `legacyOrderNo` 컬럼, 레거시 때문에 `Optional`로 둔 필드를 같이 찾는다. 컬럼은 과거 주문 조회나 고객센터가 아직 쓰고 있을 수 있으니 코드보다 늦게 지운다.

포트까지 지울지는 따로 정한다. 신규 구현이 같은 프로세스 안의 모듈이고 모델 차이가 없다면 인터페이스를 거칠 이유가 없다. 네트워크 너머에 있다면 포트는 남긴다.
