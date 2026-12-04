---
title: SHA-256, bcrypt, PBKDF2 비교
tags: [security, encryption, auth, nodejs]
updated: 2026-12-04
---

# SHA-256, bcrypt, PBKDF2 비교

패스워드 저장 코드를 리뷰하다 보면 `sha256(password + salt)`, `pbkdf2Sync`, `bcrypt.hash` 가 한 저장소에 섞여 있는 경우가 있다. 이 셋은 같은 층위의 선택지가 아니다.

일반론은 [패스워드 해싱](Password_Hashing.md), [SHA](SHA.md), [HMAC](HMAC.md) 에 있다. 측정은 4코어 QEMU 가상 CPU, Node.js v20.20.2, `bcrypt` 6.0.0 에서 했다. 절대값보다 비율을 본다.

## 같은 층위의 알고리즘이 아니다

SHA-256 은 해시 함수다. 임의 길이 입력을 32바이트로 줄이고 빠를수록 좋다. 파일 체크섬, 서명, HMAC 의 재료로 쓴다.

bcrypt 와 PBKDF2 는 패스워드에서 해시나 키를 뽑는 KDF 로, 일부러 느리게 만든다. PBKDF2 는 해시 함수(보통 HMAC-SHA256)를 반복 호출하는 틀이고, bcrypt 는 Blowfish 키 스케줄을 반복하는 독립 알고리즘이다.

```mermaid
flowchart TD
    A["입력을 고정 길이 값으로 변환"] --> B["해시 함수"]
    A --> C["패스워드 KDF"]
    B --> B1["SHA-256<br/>빠를수록 좋다"]
    C --> D["연산 반복형"]
    C --> E["작은 메모리 접근형"]
    C --> F["메모리 하드"]
    D --> D1["PBKDF2<br/>HMAC 을 iterations 번"]
    E --> E1["bcrypt<br/>4KB 상태, 2^cost 번"]
    F --> F1["scrypt, Argon2id"]
    B1 -. "내부 부품으로 사용" .-> D1
```

점선이 핵심이다. SHA-256 은 PBKDF2 의 부품이고 bcrypt 는 계보가 다르다. "PBKDF2 와 SHA-256 중 뭐가 낫냐"는 "PBKDF2-HMAC-SHA256 과 순수 SHA-256" 의 비교다. OWASP 는 신규 시스템에 Argon2id 를 먼저 권하고 PBKDF2 는 FIPS 140 이 필요할 때 쓰라고 한다([OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)).

## PBKDF2 내부 구조

[RFC 8018](https://datatracker.ietf.org/doc/html/rfc8018) 의 정의는 이렇게 짧다.

```
U1 = HMAC(P, S || INT(i))
Uj = HMAC(P, U(j-1))          j = 2 .. c
Ti = U1 xor U2 xor ... xor Uc
DK = T1 || T2 || ...          앞에서 dkLen 바이트
```

P 는 패스워드, S 는 salt, c 는 반복 횟수, i 는 1 부터 시작하는 블록 번호다. 매 반복이 HMAC 한 번이고 결과를 XOR 로 누적한다. SHA-256 을 60만 번 겹친 것과 다르다.

```mermaid
flowchart TD
    S["salt 와 블록 번호 i 를 이어 붙인다<br/>S + INT_i"] --> U1["U1 = HMAC(P, S + INT_i)"]
    U1 --> T["T = U1"]
    T --> C{"j 가 c 에 도달했나"}
    C -- "아니오" --> UJ["Uj = HMAC(P, U(j-1))"]
    UJ --> X["T = T xor Uj"]
    X --> C
    C -- "예" --> TI["Ti 확정"]
    TI --> N{"dkLen 을 채웠나"}
    N -- "아니오" --> S2["i 를 1 올려 다음 블록"]
    S2 --> S
    N -- "예" --> DK["T1, T2 ... 를 이어 붙여 dkLen 으로 자른다"]
```

안쪽 루프가 반복 횟수 c, 바깥 루프(i 증가)가 출력 길이를 늘린다. 직접 구현한 결과가 `crypto.pbkdf2Sync` 와 바이트까지 같았다.

### dkLen 을 해시 길이보다 길게 잡으면 방어자만 손해다

SHA-256 은 출력이 32바이트라 `dkLen=64` 면 T1, T2 를 따로 계산한다. T1 은 P 와 S 로만 정해지므로(`dkLen=64` 결과의 앞 32바이트가 `dkLen=32` 결과와 같았다) 공격자는 T1 만 맞춰 보고 후보를 버린다. 서버만 두 배를 쓴다. 200,000회 기준 최솟값이 `dkLen=32` 145ms, `64` 351ms 였다. `dkLen` 은 해시 길이(SHA-256 32, SHA-512 64)에 맞춘다.

## bcrypt 내부 구조

bcrypt 는 Blowfish 키 설정을 비싸게 만든 eksblowfish 를 쓴다. 상태는 P 배열 72바이트와 S-box 4개(256 x 4바이트씩, 4KB)이고, 키 스케줄이 이 상태 전체를 다시 쓴다. 이걸 2^cost 번 반복한다.

```mermaid
flowchart LR
    I["패스워드 최대 72바이트<br/>salt 16바이트<br/>cost"] --> E["상태 초기화<br/>ExpandKey(salt, key)"]
    E --> L{"2^cost 번 반복"}
    L --> K1["ExpandKey(0, key)"]
    K1 --> K2["ExpandKey(0, salt)"]
    K2 --> L
    L -- "끝" --> O["OrpheanBeholderScryDoubt<br/>를 64번 암호화"]
    O --> R["$2b$12$ + salt 22자 + 해시 31자<br/>총 60자"]
```

반복 안에서 S-box 를 데이터 의존 주소로 읽고 쓴다. 후보 하나마다 4KB 상태가 따로 필요하다는 점이 PBKDF2 와 갈리는 지점이다. cost 가 1 오르면 시간은 두 배다.

### 72바이트에서 잘린다

키 스케줄이 72바이트(P 배열 크기)까지만 쓰므로 그 뒤는 반영되지 않는다. Node `bcrypt` 6.0.0 과 Python `bcrypt` 3.2.0 에서 `'a' * 80` 으로 만든 해시가 `'a' * 72` 로 검증됐다. 기준은 UTF-8 바이트다. 한글은 글자당 3바이트라 24자가 72바이트이고, 25자 패스워드가 앞 24자만 입력한 것과 일치했다.

### NUL 바이트는 구현마다 다르다

Node `bcrypt` 6.0.0 은 `abc\0def` 로 만든 해시에 `abc\0xyz` 가 불일치했다. NUL 뒤도 반영한다. Python `bcrypt` 3.2.0 은 NUL 이 든 입력에 `ValueError` 를 낸다. SHA-256 다이제스트 원본 바이트를 넘기면 현실이 된다. 임의 다이제스트 20,000개 중 11.6% 가 NUL 을 포함했다. base64(44자)나 hex(64자)로 바꿔 넘긴다.

## 공격자는 초당 몇 번 시도하나

수치는 hashcat 6.2.6 의 RTX 4090 공개 벤치마크([Chick3nman 벤치마크](https://gist.github.com/Chick3nman/32e662a5bb63bc4f51b847bb422222fd))에서 가져왔고, 환산 표시된 값은 반복 횟수에 반비례한다고 보고 계산했다.

| 알고리즘 | 파라미터 | 초당 시도 (RTX 4090) | 출처 |
|---|---|---|---|
| SHA-256 | 1회 | 약 219억 (21,975.5 MH/s) | 벤치마크 값 |
| PBKDF2-HMAC-SHA256 | 1,000회 | 약 887만 (8,865.7 kH/s) | 벤치마크 값 |
| PBKDF2-HMAC-SHA256 | 100,000회 | 약 8.9만 | 환산 |
| PBKDF2-HMAC-SHA256 | 600,000회 | 약 1.5만 | 환산 |
| bcrypt | cost 5 | 약 18.4만 (184.0 kH/s) | 벤치마크 값 |
| bcrypt | cost 10 | 약 5,750 | 환산 |
| bcrypt | cost 12 | 약 1,440 | 환산 |

SHA-256 은 초당 수백억 번 시도되니 8자리 소문자 공간(약 2,088억)이 10초 안팎이다. HMAC-SHA256 은 상태가 레지스터에 들어가는 순수 연산이라 GPU 코어 수천 개가 간섭 없이 돌아서 PBKDF2 는 반복 횟수만큼만 느려진다. bcrypt 는 후보마다 4KB S-box 를 들고 무작위 주소로 읽는다. GPU 는 코어당 빠른 메모리가 작아 이 상태를 동시에 많이 올리지 못한다. 이득이 줄 뿐 없어지지는 않아서 cost 12 도 4090 한 장이 초당 천 번 넘게 시도한다.

서버 CPU 시간이 같은 두 설정을 비교한다. 이 VM 에서 bcrypt cost 10 은 107ms, PBKDF2 100,000회는 117ms 로 로그인 지연이 비슷한데, GPU 환산으로는 약 5,750/s 와 약 8.9만/s 라서 15배쯤 차이가 난다. 서버 시간이 같아도 방어력은 다르다.

## Node.js 에서 해시 1회 소요 시간

```js
const crypto = require('crypto');
const bcrypt = require('bcrypt');

const pw = 'correct horse battery staple';
const salt = crypto.randomBytes(16);
const ms = (f) => { const s = process.hrtime.bigint(); f(); return Number(process.hrtime.bigint() - s) / 1e6; };
const best = (f, n) => { let m = Infinity; for (let i = 0; i < n; i++) m = Math.min(m, ms(f)); return m; };

const N = 300000;
const t = ms(() => { for (let i = 0; i < N; i++) crypto.createHash('sha256').update(pw).digest(); });
console.log('sha256', (t / N * 1000).toFixed(2), 'us');

for (const it of [100000, 210000, 600000]) {
  console.log('pbkdf2-sha256', it, best(() => crypto.pbkdf2Sync(pw, salt, it, 32, 'sha256'), 5).toFixed(0), 'ms');
}
for (const c of [10, 12, 14]) {
  console.log('bcrypt', c, best(() => bcrypt.hashSync(pw, c), 4).toFixed(0), 'ms');
}
```

반복 측정의 최솟값이다. 이 VM 은 편차가 두 배까지 났다.

| 알고리즘 | 파라미터 | 1회 소요 |
|---|---|---|
| SHA-256 (`createHash`) | - | 2.85µs (호출 오버헤드 포함) |
| PBKDF2-HMAC-SHA256 | 1,000회 | 약 1ms |
| PBKDF2-HMAC-SHA256 | 100,000회 | 117ms |
| PBKDF2-HMAC-SHA256 | 210,000회 | 232ms |
| PBKDF2-HMAC-SHA256 | 600,000회 | 737ms |
| PBKDF2-HMAC-SHA1 | 1,300,000회 | 1,046ms |
| PBKDF2-HMAC-SHA512 | 210,000회 | 316ms |
| bcrypt | cost 5 | 약 2ms |
| bcrypt | cost 10 | 107ms |
| bcrypt | cost 12 | 415ms |
| bcrypt | cost 14 | 1,697ms |

SHA-256 한 번과 PBKDF2 60만 회는 25만 배 안팎이다(호출 오버헤드 포함). `pbkdf2Sync` 는 700ms 넘게 이벤트 루프를 막는다. 비동기 `crypto.pbkdf2` 는 libuv 스레드 풀(기본 4개)에서 돌고, 풀이 차면 파일 I/O 와 DNS 조회까지 밀린다.

## 파라미터와 저장 포맷

| 항목 | PBKDF2 | bcrypt |
|---|---|---|
| 직접 저장할 값 | iterations, salt, dkLen, digest, 해시 | 없음 (문자열 하나에 전부 포함) |
| salt | 직접 생성해야 함 (16바이트 이상) | 라이브러리가 16바이트 생성 |
| 포맷 | 표준 없음, 직접 설계 | `$2b$12$<salt 22자><hash 31자>` 60자 |
| 비용 조절 | iterations (선형) | cost (지수) |
| 입력 길이 | 제한 없음 (64바이트 초과는 먼저 해시) | 72바이트에서 절단 |
| OWASP 하한 | SHA-256 600,000 / SHA-1 1,300,000 / SHA-512 210,000 | cost 10 이상 |

PBKDF2 는 포맷을 직접 만든다. Django 처럼 `pbkdf2_sha256$<iterations>$<salt>$<hash>` 로 알고리즘과 횟수를 넣어 두면 횟수를 올려도 기존 사용자가 안 깨진다.

```js
const crypto = require('crypto');

const ITER = 600000;

function hashPassword(pw) {
  const salt = crypto.randomBytes(16);
  const hash = crypto.pbkdf2Sync(pw, salt, ITER, 32, 'sha256');
  return ['pbkdf2_sha256', ITER, salt.toString('base64'), hash.toString('base64')].join('$');
}

function verifyPassword(pw, stored) {
  const [alg, iter, salt, hash] = stored.split('$');
  const expected = Buffer.from(hash, 'base64');
  const actual = crypto.pbkdf2Sync(pw, Buffer.from(salt, 'base64'), Number(iter), expected.length, alg.replace('pbkdf2_', ''));
  return crypto.timingSafeEqual(actual, expected);
}
```

검증은 `ITER` 상수가 아니라 저장된 값을 읽는다. 상수를 쓰면 횟수를 올리는 순간 전원이 실패한다. bcrypt 는 `bcrypt.compare` 한 줄이고, `bcrypt.getRounds(stored)` 가 현재 설정보다 낮으면 로그인 성공 시 재해시한다.

## 실무 함정

### digest 가 sha1 인 PBKDF2 레거시

예전 Node 는 `digest` 를 생략하면 sha1 이 기본이었고, 지금은 `ERR_INVALID_ARG_TYPE` 가 난다. 그 시절 해시는 digest 를 기록하지 않았고 횟수도 1,000~10,000 인 경우가 많다. 로그인 성공 시점에 기존 파라미터로 검증하고 sha256 600,000회로 덮어쓴다. `digest` 컬럼을 두고 구버전 행 수를 센다.

### bcrypt 72바이트와 프리해시

긴 패스프레이즈를 허용하면 bcrypt 앞에 SHA-256 을 한 겹 두고, raw 바이트가 아니라 base64 로 넘긴다.

```js
const crypto = require('crypto');
const bcrypt = require('bcrypt');

const pre = (pw) => crypto.createHash('sha256').update(pw, 'utf8').digest('base64');

const stored = await bcrypt.hash(pre(password), 12);
const ok = await bcrypt.compare(pre(input), stored);
```

저장 방식이 둘로 갈리므로 컬럼에 `scheme` 값을 둔다. bcrypt 입력이 SHA-256 다이제스트가 되면 같은 다이제스트를 가진 다른 서비스의 유출 데이터가 바로 후보가 된다(password shucking). 서버 비밀키를 쓰는 HMAC-SHA256 으로 막는다.

### 소금 없는 SHA-256 을 bcrypt 로 감싸 옮기기

사용자가 로그인할 때까지 기다리면 안 옮겨지는 행이 남는다. 먼저 DB 전체를 `bcrypt(기존 sha256 hex)` 로 일괄 변환하고, 로그인 때 `bcrypt(평문)` 으로 다시 만든다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as API
    participant D as DB
    Note over D: 배치로 모든 행을 bcrypt(sha256hex) 로 변환, scheme=wrapped
    U->>A: 이메일, 평문 패스워드
    A->>D: 행 조회
    D-->>A: hash, scheme
    alt scheme 이 wrapped
        A->>A: bcrypt.compare(sha256hex(평문), hash)
        opt 일치
            A->>D: bcrypt(평문) 으로 교체, scheme=bcrypt
        end
    else scheme 이 bcrypt
        A->>A: bcrypt.compare(평문, hash)
    end
    A-->>U: 로그인 결과
```

배치 이후 새 DB 덤프가 유출돼도 SHA-256 레인보우 테이블이 안 통한다. 하지만 소금 없는 SHA-256 값이 이미 유출됐다면 막지 못한다. 공격자가 가진 hex 가 곧 bcrypt 입력이라 `bcrypt.compare(유출된 hex, 래핑된 해시)` 가 true 가 나온다(실제로 돌려 확인했다). 래핑은 임시 단계고, 오래 로그인하지 않은 계정은 재설정을 강제하는 쪽이 낫다.

### FIPS 140 요구

FIPS 140 검증 모듈 안에서 저장해야 하면 사실상 PBKDF2 다. NIST SP 800-132 가 PBKDF2 를 다루고 bcrypt 는 승인 알고리즘이 아니다. 지연이 부담이면 횟수를 낮추지 말고 서버 CPU 를 늘린다.

## 무엇을 쓸까

```mermaid
flowchart TD
    A["패스워드 저장 방식 선택"] --> L{"기존 DB 에 소금 없는 SHA-256 이 있나"}
    L -- "예" --> M["bcrypt 래핑, 로그인 때 재해시"]
    M --> B
    L -- "아니오" --> B{"FIPS 140 검증이 필요한가"}
    B -- "예" --> P["PBKDF2-HMAC-SHA256<br/>600,000회 이상, dkLen 32"]
    B -- "아니오" --> C{"Argon2id 라이브러리를 쓸 수 있나"}
    C -- "예" --> G["Argon2id"]
    C -- "아니오" --> D{"패스워드가 72바이트를 넘을 수 있나"}
    D -- "예" --> H["base64 프리해시 후 bcrypt cost 12"]
    D -- "아니오" --> E["bcrypt cost 12"]
```

| 상황 | 선택 | 이유 |
|---|---|---|
| 신규 서비스 | Argon2id, 쓸 수 없으면 bcrypt cost 12 | 같은 서버 시간에서 GPU 효율이 PBKDF2 보다 낮다 |
| FIPS 환경 | PBKDF2-HMAC-SHA256 600,000회 이상 | 승인된 알고리즘이 PBKDF2 뿐이다 |
| 소금 없는 SHA-256 레거시 | bcrypt 래핑 후 로그인 때 재해시 | 사용자 개입 없이 DB 를 바로 덮을 수 있다 |
| 레거시 PBKDF2-SHA1 | 로그인 때 SHA-256 으로 재해시 | digest 컬럼을 추가하고 구버전 행 수를 센다 |
| 한글 긴 패스프레이즈 허용 | 프리해시 후 bcrypt 또는 PBKDF2 | bcrypt 는 24자 초과분이 무시된다 |

SHA-256 단독으로 패스워드를 저장하는 선택지는 표에 없다. 소금을 붙여도 초당 수백억 번 시도되는 속도는 그대로다.
