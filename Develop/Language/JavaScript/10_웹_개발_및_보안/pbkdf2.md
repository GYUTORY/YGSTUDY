---
title: PBKDF2 — 비밀번호 키 유도 함수
tags: [language, javascript, nodejs, security, encryption]
updated: 2026-12-04
description: "비밀번호를 안전하게 저장하기 위한 키 유도 함수 PBKDF2의 원리와 실전 적용법"
---

# PBKDF2 — 비밀번호 키 유도 함수

## 비밀번호 저장 방식의 진화
PBKDF2(Password-Based Key Derivation Function 2)는 2000년 RFC 2898로 나온 키 유도 함수다. 해시를 솔트와 반복 횟수로 감싸 검사 비용을 올린다. 시간은 4코어 Linux VM, Node 20.20.2 실측이다.

### 비밀번호 저장의 역사적 문제

#### 평문 저장의 위험성
DB가 유출되면 비밀번호가 그대로 나간다.

#### 단순 해시의 한계
MD5, SHA-1 같은 해시는 같은 입력이 항상 같은 출력을 내서 미리 계산한 표와 대조할 수 있고, 너무 빨라서 후보를 전부 넣어 볼 수 있다.

### 레인보우 테이블 공격의 실체
레인보우 테이블은 흔한 비밀번호의 해시를 미리 계산해 둔 표다.

#### 공격 시나리오
| 비밀번호 | MD5 |
|---|---|
| password | 5f4dcc3b5aa765d61d8327deb882cf99 |
| 123456 | e10adc3949ba59abbe56e057f20f883e |
| qwerty | d8578edf8458ce06fbc5bb76a58c5ca4 |

유출된 해시를 표에서 찾으면 원문이 나온다. 체인으로 압축하는 시간-메모리 트레이드오프(Time-Memory Tradeoff) 덕에 표 크기는 줄고 조회는 빠르다.

### 솔트의 필요성과 작동 원리
#### 솔트가 없을 때의 문제
같은 "password123"을 쓰는 사용자는 해시도 같다. 한 명이 뚫리면 전부 뚫리고, 같은 해시를 세면 흔한 비밀번호도 짐작된다.

#### 솔트의 작동 원리
솔트는 사용자마다 뽑은 무작위 값을 해시 전에 섞는 것이다.

```
해시값 = Hash(비밀번호 + 솔트)
```

왼쪽은 해시 하나로 두 사용자가 함께 노출되고, 오른쪽은 솔트마다 표를 새로 만들어야 한다.

```mermaid
flowchart LR
    subgraph NOSALT["솔트 없음"]
        A1["사용자 A password123"] --> H1["Hash 결과 1개"]
        A2["사용자 B password123"] --> H1
        H1 --> R1["레인보우 테이블 1회 조회로 둘 다 노출"]
    end
    subgraph SALT["솔트 있음"]
        B1["사용자 A password123 + 솔트 a8f5c2d1"] --> H2["Hash 결과 1"]
        B2["사용자 B password123 + 솔트 7e3b9f42"] --> H3["Hash 결과 2"]
        H2 --> R2["솔트마다 표를 새로 계산해야 함"]
        H3 --> R2
    end
```

### 반복 해싱의 원리

#### 시간 복잡도를 공격자의 적으로
반복 해싱은 후보 하나를 검사하는 비용을 올려 공격 속도를 떨어뜨린다.

#### 작동 방식
`Hash(Hash(Hash(...)))` 체인이 아니라 HMAC을 c번 돌리며 U1~Uc를 XOR로 누적해 블록 T를 만든다. 블록을 이어 붙여 앞 dkLen 바이트를 키로 쓴다.

```mermaid
flowchart TD
    A["password, salt, c, dkLen"] --> B["블록 번호 i 선택"]
    B --> C["U1 = HMAC(password, salt ‖ INT(i))"]
    C --> D["T = U1"]
    D --> E["U2 = HMAC(password, U1)"]
    E --> F["T = T XOR U2"]
    F --> G["Uc = HMAC(password, Uc-1)"]
    G --> H["T = T XOR Uc, 이 값이 T_i"]
    H --> I{"dkLen 만큼 모였나"}
    I -->|아니오| B
    I -->|예| J["DK = T1 ‖ T2 ‖ ... 의 앞 dkLen 바이트"]
```

U1에서 Uc까지는 직렬이다.

#### 무차별 대입 공격(Brute Force)의 비용 증가
로그인은 한 번이라 0.3초여도 모르지만 공격자는 후보마다 같은 비용을 낸다. SHA-512 210,000회가 약 0.31초라 코어 하나로 후보 100만 개면 약 87시간이다. 횟수가 두 배면 공격 비용도 두 배다. 하한은 [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) 기준 SHA-256 600,000회, SHA-512 210,000회다.

### 키 유도 함수(Key Derivation Function)의 개념

#### 비밀번호와 암호화 키의 차이
비밀번호는 엔트로피가 낮고 암호화 키는 균일한 무작위 바이트여야 한다. 출력이 256비트여도 입력이 "123456"이면 탐색 공간은 그대로다.

#### 슬로우 해시(Slow Hash)의 철학
슬로우 해시는 계산 시간을 매개변수로 조절한다. 하드웨어가 빨라지면 횟수만 올린다.

## 반복 해시와 솔트로 무차별 대입 차단
### 1. 솔트(Salt)

#### 정의와 특징
사용자마다 뽑는 무작위 값이다.

#### 솔트의 암호학적 역할
`crypto.randomBytes`로 만든다. `Math.random()`은 예측할 수 있어 안 된다.

#### 솔트 길이의 중요성

| 길이 | 경우의 수 | 평가 |
|---|---|---|
| 8바이트 | 2^64 | 요즘 기준으로 부족하다 |
| 16바이트 | 2^128 | 실무 표준이자 최소선. NIST SP 800-132도 128비트 이상을 요구한다 |
| 32바이트 | 2^256 | 저장 공간만 늘고 얻는 것이 없다 |

#### 솔트 저장 방식
솔트는 비밀이 아니라 해시 옆에 평문으로 둔다. 횟수를 나중에 올릴 수 있게 iterations도 같이 저장한다.

```
users 테이블
- id
- email
- password_hash        PBKDF2 결과 (Base64)
- password_salt        솔트 (Base64)
- password_iterations  해시를 만들 때 쓴 반복 횟수
- created_at
```

```
$pbkdf2-sha512$210000$솔트값$해시값
```

#### 솔트 생성 예시
```javascript
const crypto = require('crypto');

const salt = crypto.randomBytes(16);
console.log(salt.length);                  // 16
console.log(salt.toString('hex').length);  // 32
console.log(salt.toString('base64').length); // 24
```

### 2. 반복 해싱(Iteration)

#### 정의와 목적
비용은 반복 횟수에 정비례한다.

#### 작업 증명(Proof of Work) 개념
계산을 건너뛸 수 없다는 점이 작업 증명과 닮았다. 목적은 공격자의 시간을 쓰게 하는 것이다.

#### 반복 횟수 선택 기준
0.5초 안쪽을 목표로 배포 서버에서 직접 재서 정한다. 로그인이 몰리면 CPU와 스레드 풀이 병목이다.

| 해시 | OWASP 하한 | 이 VM 소요 시간 |
|---|---|---|
| HMAC-SHA1 | 1,300,000회 | 약 1.0초(키 20바이트) |
| HMAC-SHA256 | 600,000회 | 약 0.7초(키 32바이트) |
| HMAC-SHA512 | 210,000회 | 약 0.31초(키 64바이트) |


#### GPU/ASIC 공격 대응
HMAC은 상태가 작아 GPU 코어 수천 개가 병렬로 돈다. 반복은 비용만 올릴 뿐 메모리 부담을 주지 못한다. GPU 저항이 필요하면 메모리 하드 함수를 쓴다.

#### 적응형 비용 함수
평문은 로그인 성공 때만 보이니, 그때 저장된 횟수가 현재보다 낮으면 다시 해시해 덮어쓴다.

#### 반복 횟수에 따른 시간 차이
```javascript
const crypto = require('crypto');

for (const iterations of [1000, 10000, 100000, 210000, 600000]) {
  const start = process.hrtime.bigint();
  crypto.pbkdf2Sync('password', 'salt', iterations, 64, 'sha512');
  const ms = Number(process.hrtime.bigint() - start) / 1e6;
  console.log(`${iterations}회: ${ms.toFixed(1)}ms`);
}
```

키 길이는 출력 길이(20, 32, 64바이트), 12회 중 가장 빠른 값(ms)이다.

| 반복 횟수 | SHA-1 | SHA-256 | SHA-512 |
|---|---|---|---|
| 1,000 | 1 미만 | 1 | 1 |
| 10,000 | 4 | 6 | 8 |
| 100,000 | 39 | 107 | 125 |
| 210,000 | 133 | 235 | 313 |
| 600,000 | 493 | 707 | 907 |
| 1,300,000 | 1,027 | 1,640 | 2,037 |

작은 횟수 값으로 큰 횟수를 환산하면 틀린다.

### 3. 키 길이(Key Length)

#### 정의와 선택 기준
최종 출력의 바이트 수(dkLen)다. 해시 출력 길이(hLen)와 같게 둔다.

#### 출력 길이와 내부 해시 함수의 관계

| digest | hLen | dkLen 64바이트일 때 계산하는 블록 수 |
|---|---|---|
| sha1 | 20바이트 | 4 |
| sha256 | 32바이트 | 2 |
| sha512 | 64바이트 | 1 |

dkLen이 hLen보다 크면 블록이 `ceil(dkLen / hLen)`개다. 공격자는 T1만 보면 되니 서버만 비용을 더 낸다.

```mermaid
flowchart LR
    P["password, salt"] --> T1["T1: HMAC-SHA256 c회, 32바이트"]
    P --> T2["T2: HMAC-SHA256 c회, 32바이트"]
    T1 --> DK["DK 64바이트 = T1 ‖ T2"]
    T2 --> DK
    T1 -.-> ATK["공격자는 T1만 계산해 대조"]
    DK --> SRV["서버는 T1, T2 모두 계산"]
```

32바이트 결과는 64바이트 결과의 앞부분과 같다.

#### 키 길이가 보안에 미치는 영향
솔트가 달라서 충돌은 문제가 안 된다. 공격 대상은 비밀번호의 엔트로피라서 hLen보다 길게 잡아도 얻는 것이 없다.

#### 저장 공간과 성능 고려사항

| 키 길이 | Base64 길이 |
|---|---|
| 32바이트 | 44자 |
| 64바이트 | 88자 |
| 128바이트 | 172자 |

`$pbkdf2-sha512$210000$솔트$해시` 형식은 135자쯤이라 `VARCHAR(255)`로 잡는다.

#### 실무 권장사항

| digest | 반복 횟수(OWASP 하한) | 키 길이 |
|---|---|---|
| sha256 | 600,000 | 32바이트 |
| sha512 | 210,000 | 64바이트 |
| sha1 | 1,300,000 | 20바이트, 기존 시스템 호환용 |

#### 키 길이별 비교
```javascript
const crypto = require('crypto');

for (const digest of ['sha256', 'sha512']) {
  for (const keylen of [32, 64, 128]) {
    const start = process.hrtime.bigint();
    const key = crypto.pbkdf2Sync('password', 'salt', 100000, keylen, digest);
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    console.log(digest, keylen, `${ms.toFixed(0)}ms`, key.toString('hex').slice(0, 16));
  }
}
```

반복 횟수 100,000회, 15회 중 가장 빠른 값(ms)이다.

| digest | 32바이트 | 64바이트 | 128바이트 |
|---|---|---|---|
| sha256 | 114 | 228 | 477 |
| sha512 | 128 | 126 | 297 |

시간이 블록 수에 비례한다. sha512의 32바이트와 64바이트는 둘 다 블록 1개라 같다.

## PBKDF2 실제 구현 코드
### 기본 PBKDF2 구현

#### 비밀번호 해싱 함수
```javascript
const crypto = require('crypto');
const { promisify } = require('util');
const pbkdf2 = promisify(crypto.pbkdf2);

const PARAMS = { iterations: 210000, keylen: 64, digest: 'sha512' };

async function hashPassword(password, params = PARAMS) {
  const salt = crypto.randomBytes(16);
  const key = await pbkdf2(password, salt, params.iterations, params.keylen, params.digest);
  return { salt: salt.toString('base64'), hash: key.toString('base64'), ...params };
}

(async () => {
  const a = await hashPassword('mySecurePassword123');
  const b = await hashPassword('mySecurePassword123');
  console.log(a.hash === b.hash);        // false
  console.log(a.iterations, a.digest);   // 210000 sha512
})();
```

iterations, keylen, digest도 같이 저장해야 파라미터를 바꾼 뒤에도 옛 해시를 검증한다.

#### 비밀번호 검증 함수
```javascript
async function verifyPassword(password, stored) {
  const salt = Buffer.from(stored.salt, 'base64');
  const expected = Buffer.from(stored.hash, 'base64');
  const actual = await pbkdf2(password, salt, stored.iterations, expected.length, stored.digest);
  return crypto.timingSafeEqual(actual, expected);
}

(async () => {
  const stored = await hashPassword('mySecurePassword123');
  console.log(await verifyPassword('mySecurePassword123', stored)); // true
  console.log(await verifyPassword('wrongPassword', stored));       // false
})();
```

검증은 현재 상수가 아니라 저장된 값으로 계산한다.

### 고급 설정 예제

#### 솔트 설정
해시를 만들 때마다 16바이트를 새로 뽑는다. 비밀번호를 바꿀 때도 마찬가지다.

#### 반복 횟수 설정
```javascript
function calibrate(targetMs, digest = 'sha512', keylen = 64) {
  let iterations = 100000;
  for (let i = 0; i < 3; i++) {
    const start = process.hrtime.bigint();
    crypto.pbkdf2Sync('calibrate', 'salt', iterations, keylen, digest);
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    iterations = Math.round(iterations * targetMs / ms);
  }
  return iterations;
}

console.log(calibrate(300)); // 이 VM에서는 20만 안팎
```

컨테이너 CPU 제한이 있으면 개발 PC 값이 맞지 않으니 배포 환경에서 돌린다.

#### 해시 알고리즘 선택
digest 인자는 Node 버전마다 처리가 다르다.

| Node 버전 | digest 생략 | digest `null` |
|---|---|---|
| 6.17, 7.10 | SHA-1로 계산하고 DeprecationWarning | 확인 안 함 |
| 8.17 | 에러(`"digest" argument is required`) | 확인 안 함 |
| 12.22 | `ERR_INVALID_ARG_TYPE` | SHA-1로 계산하고 DEP0009 경고 |
| 20.20 | `ERR_INVALID_ARG_TYPE` | `ERR_INVALID_ARG_TYPE` |

digest를 뺀 옛 코드는 SHA-1 해시를 만들었다. Node를 올릴 때 `'sha1'`을 명시해 확인한다.


```javascript
const configs = [
  ['sha1', 1300000, 20],
  ['sha256', 600000, 32],
  ['sha512', 210000, 64],
];

for (const [digest, iterations, keylen] of configs) {
  const start = process.hrtime.bigint();
  crypto.pbkdf2Sync('testPassword', crypto.randomBytes(16), iterations, keylen, digest);
  const ms = Number(process.hrtime.bigint() - start) / 1e6;
  console.log(`${digest} ${iterations}회: ${ms.toFixed(0)}ms`);
}
```

새로 만들면 SHA-256이나 SHA-512를 쓴다.

### 완전한 사용자 인증 시스템

#### 사용자 등록 및 로그인 시스템
가입은 salt, iterations, hash를 저장하고, 로그인은 세 값으로 다시 계산해 `crypto.timingSafeEqual`로 비교한다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버
    participant D as DB
    Note over C,D: 가입
    C->>S: email, password
    S->>S: salt = randomBytes(16)
    S->>S: hash = pbkdf2(password, salt, iterations, 64, sha512)
    S->>D: INSERT email, salt, iterations, hash
    D-->>S: OK
    S-->>C: 201 Created
    Note over C,D: 로그인
    C->>S: email, password
    S->>D: SELECT salt, iterations, hash WHERE email
    D-->>S: salt, iterations, hash
    S->>S: pbkdf2(password, salt, iterations, 64, sha512)
    S->>S: crypto.timingSafeEqual(계산값, 저장된 hash)
    alt 일치
        S-->>C: 200 세션 발급
    else 불일치
        S-->>C: 401 Unauthorized
    end
```

```javascript
const userStore = new Map(); // 실제로는 DB

async function registerUser(email, password) {
  if (userStore.has(email)) throw new Error('이미 가입된 이메일입니다.');
  userStore.set(email, { email, ...(await hashPassword(password)), lastLogin: null });
}

async function loginUser(email, password) {
  const user = userStore.get(email);
  if (!user) {
    // 없는 계정도 같은 시간을 쓰게 해서 계정 존재 여부가 시간으로 새지 않게 한다
    await pbkdf2(password, crypto.randomBytes(16), PARAMS.iterations, PARAMS.keylen, PARAMS.digest);
    throw new Error('이메일 또는 비밀번호가 올바르지 않습니다.');
  }
  if (!(await verifyPassword(password, user))) {
    throw new Error('이메일 또는 비밀번호가 올바르지 않습니다.');
  }
  if (user.iterations < PARAMS.iterations) {
    Object.assign(user, await hashPassword(password)); // 횟수를 올려 재해시
  }
  user.lastLogin = new Date();
  return user;
}

(async () => {
  await registerUser('test@example.com', 'password123');
  await loginUser('test@example.com', 'password123');
  for (const [email, pw] of [['test@example.com', 'wrong'], ['none@example.com', 'x']]) {
    try { await loginUser(email, pw); } catch (e) { console.log(e.message); }
  }
})();
```

메시지를 나누면 가입 여부가 새서 하나로 통일했다.

## 반복 횟수·알고리즘 선택 기준
### 보안 강화 방법

#### 솔트 관리
솔트를 재사용하면 같은 비밀번호가 같은 해시가 된다.

```javascript
const sharedSalt = crypto.randomBytes(16);
const h1 = crypto.pbkdf2Sync('password123', sharedSalt, 1000, 64, 'sha512').toString('hex');
const h2 = crypto.pbkdf2Sync('password123', sharedSalt, 1000, 64, 'sha512').toString('hex');
console.log(h1 === h2); // true. 사용자 A와 B의 해시가 똑같다
```

#### 반복 횟수 조정
`pbkdf2Sync`는 이벤트 루프를 막아 계산 중 10ms 타이머가 한 번도 안 돌았다. 비동기는 스레드 풀에서 돈다.

```javascript
let ticks = 0;
const timer = setInterval(() => ticks++, 10);

setImmediate(async () => {
  crypto.pbkdf2Sync('pw', 'salt', 210000, 64, 'sha512');
  console.log('sync 동안 tick:', ticks);   // 0

  ticks = 0;
  await pbkdf2('pw', 'salt', 210000, 64, 'sha512');
  console.log('async 동안 tick:', ticks);  // 0보다 크다
  clearInterval(timer);
});
```

풀은 기본 4개라 로그인이 5개 이상 겹치면 대기하고 파일 I/O와 DNS 조회도 밀린다. `UV_THREADPOOL_SIZE`를 올리거나 로그인 워커를 분리한다.

#### 에러 처리
```javascript
async function safeHashPassword(password) {
  if (typeof password !== 'string' || password.length === 0) {
    throw new Error('비밀번호가 입력되지 않았습니다.');
  }
  if (password.length < 8) throw new Error('비밀번호는 최소 8자 이상이어야 한다.');
  if (password.length > 1024) throw new Error('비밀번호가 너무 길다.');
  return hashPassword(password);
}
```

상한은 요청 크기를 막는 용도라 넉넉하게 둔다. 128자로 낮게 잡으면 패스프레이즈 사용자가 막힌다.

### 성능 최적화

#### 해싱 방법 비교
```javascript
function time(label, fn, runs = 20) {
  fn();
  const start = process.hrtime.bigint();
  for (let i = 0; i < runs; i++) fn();
  const ms = Number(process.hrtime.bigint() - start) / 1e6 / runs;
  console.log(`${label}: ${ms.toFixed(4)}ms`);
}

const password = 'myPassword123';
time('MD5', () => crypto.createHash('md5').update(password).digest('hex'));
time('SHA-256', () => crypto.createHash('sha256').update(password).digest('hex'));
time('PBKDF2 sha512 210000', () => crypto.pbkdf2Sync(password, crypto.randomBytes(16), 210000, 64, 'sha512'), 5);
time('PBKDF2 sha256 600000', () => crypto.pbkdf2Sync(password, crypto.randomBytes(16), 600000, 32, 'sha256'), 5);
```

| 방식 | 1회 소요 시간 |
|---|---|
| MD5 | 약 0.011ms |
| SHA-256 | 약 0.005ms |
| PBKDF2 sha512 210,000회 | 약 345ms |
| PBKDF2 sha256 600,000회 | 약 794ms |

SHA-256 한 번과 PBKDF2 sha512 210,000회는 약 7만 배 차이다. 마이크로초 단위 해시는 `Date.now()`로 재면 0ms로 찍혀서 `hrtime`을 쓴다.

## 참고

### 기존 해시에서 PBKDF2로 전환

#### 마이그레이션 전략
로그인 때 옛 해시로 검증하고 맞으면 PBKDF2로 덮어쓴다.

```javascript
async function loginWithMigration(user, password) {
  if (user.hashAlgorithm === 'md5') {
    const actual = crypto.createHash('md5').update(password).digest();
    if (!crypto.timingSafeEqual(actual, Buffer.from(user.hash, 'hex'))) return false;
    Object.assign(user, await hashPassword(password), {
      hashAlgorithm: 'pbkdf2',
      migratedAt: new Date(),
    });
    return true;
  }
  return verifyPassword(password, user);
}
```

로그인하지 않는 사용자의 MD5 해시는 남는다. `pbkdf2(md5hex, 솔트, 횟수)`로 일괄 감싸고 `hashAlgorithm`을 `pbkdf2(md5)`로 표시한다.

### PBKDF2와 다른 비밀번호 해싱 방법 비교
bcrypt·scrypt·Argon2 비교는 [패스워드 해싱](../../../Security/Password_Hashing.md)에 있다.

#### bcrypt
cost가 1 오르면 시간이 두 배고 비밀번호는 72바이트까지만 쓴다. Node에 내장돼 있지 않다.

#### scrypt
메모리 하드 함수이고 `crypto.scrypt`가 내장돼 있다. 요청당 메모리를 쓰므로 동시 로그인 시 서버 메모리를 같이 계산한다.

#### Argon2
OWASP가 신규 시스템에 가장 먼저 권한다. Node 20.20에는 `crypto.argon2`가 없다.

#### 실무 선택 기준
FIPS 140처럼 승인된 알고리즘만 허용되거나 네이티브 모듈을 못 넣는 환경이면 PBKDF2다. 제약이 없으면 Argon2id, scrypt, bcrypt 순으로 본다.

### PBKDF2의 내부 동작 원리

#### HMAC 기반 의사 난수 함수
HMAC이 PRF다. key는 비밀번호, message는 `솔트 ‖ 블록 번호`다.

```
HMAC(key, message) = Hash((key ⊕ opad) ‖ Hash((key ⊕ ipad) ‖ message))
```

비밀번호가 블록 크기보다 길면 HMAC이 먼저 해시해서 키로 쓴다. 200자 비밀번호와 그 SHA-256 해시값이 같은 결과를 낸다(SHA-256으로 확인).

#### 블록 생성 과정
```
DK = T1 ‖ T2 ‖ ... ‖ T_ceil(dkLen/hLen)

T_i = U1 ⊕ U2 ⊕ ... ⊕ Uc
U1  = PRF(Password, Salt ‖ INT_32_BE(i))
U2  = PRF(Password, U1)
...
Uc  = PRF(Password, Uc-1)
```

Node의 결과와 바이트까지 같은 직접 구현이다.

```javascript
function pbkdf2Manual(password, salt, c, dkLen, alg) {
  const hLen = crypto.createHash(alg).digest().length;
  const blocks = [];
  for (let i = 1; i <= Math.ceil(dkLen / hLen); i++) {
    const index = Buffer.alloc(4);
    index.writeUInt32BE(i);
    let u = crypto.createHmac(alg, password).update(Buffer.concat([salt, index])).digest();
    const t = Buffer.from(u);
    for (let j = 1; j < c; j++) {
      u = crypto.createHmac(alg, password).update(u).digest();
      for (let k = 0; k < t.length; k++) t[k] ^= u[k];
    }
    blocks.push(t);
  }
  return Buffer.concat(blocks).subarray(0, dkLen);
}

const salt = Buffer.from('saltsalt');
console.log(pbkdf2Manual('pw', salt, 2000, 100, 'sha512')
  .equals(crypto.pbkdf2Sync('pw', salt, 2000, 100, 'sha512'))); // true
```

#### 왜 단순 반복이 아닌가?
T_i가 U1~Uc의 XOR이라 중간 값을 건너뛸 수 없다. 블록끼리는 독립이라 병렬이고 직렬인 것은 한 블록 안의 c번 반복이다.

### 실전 보안 고려사항

#### 타이밍 공격(Timing Attack) 방어
```javascript
// hash1, hash2는 Base64 문자열
if (hash1 === hash2) { /* 첫 불일치 문자에서 비교가 끝난다 */ }

const ok = crypto.timingSafeEqual(Buffer.from(hash1, 'base64'), Buffer.from(hash2, 'base64'));
```

길이가 다르면 `ERR_CRYPTO_TIMING_SAFE_EQUAL_LENGTH`를 던진다. PBKDF2 출력은 공격자가 고를 수 없어 `===`도 악용하기 어렵지만 비용이 없어 `timingSafeEqual`을 쓴다.

#### 비밀번호 정책과의 관계
"123456"은 횟수와 상관없이 첫 시도에 뚫린다. 정책은 구성 규칙보다 길이와 유출 목록 대조에 둔다.

#### 레이트 리미팅(Rate Limiting)
해시 한 번이 CPU와 스레드 풀을 수백 ms 점유하므로 시도 제한은 서비스 거부도 막는다.

```javascript
const loginAttempts = new Map();

function checkRateLimit(ip) {
  const now = Date.now();
  const recent = (loginAttempts.get(ip) || []).filter(t => now - t < 3600000);
  if (recent.length >= 5) throw new Error('로그인 시도가 너무 많다. 1시간 후 다시 시도한다.');
  recent.push(now);
  loginAttempts.set(ip, recent);
}
```

프로세스 메모리라 인스턴스 수만큼 한도가 늘어난다. 서비스에서는 Redis 같은 공유 저장소에 둔다.

#### 페퍼(Pepper) 추가
모든 비밀번호에 같은 값을 쓰고 환경변수나 KMS에 둔다. DB만 유출되면 해시를 검증하지 못한다.

```javascript
const PEPPER = process.env.PASSWORD_PEPPER;
if (!PEPPER) throw new Error('PASSWORD_PEPPER 환경변수가 없다.');

function applyPepper(password) {
  return crypto.createHmac('sha256', PEPPER).update(password).digest();
}

const hashPasswordWithPepper = (password) => hashPassword(applyPepper(password));
const verifyPasswordWithPepper = (password, stored) => verifyPassword(applyPepper(password), stored);
```

HMAC을 거치면 길이와 관계없이 32바이트라 긴 비밀번호 문제도 피한다. 페퍼를 바꾸면 기존 해시가 전부 무효가 된다.

### 결론
FIPS 승인 알고리즘이라 규제 환경의 선택지다. GPU 공격에는 약하지만 횟수를 충분히 주면 지금도 쓸 만하다.

| 항목 | 값 |
|---|---|
| 솔트 | 사용자마다 CSPRNG로 16바이트 |
| 해시와 횟수 | sha512 210,000회 이상, 또는 sha256 600,000회 이상 |
| 키 길이 | hLen과 같게. sha512는 64바이트, sha256은 32바이트 |
| 저장 | salt, iterations, digest를 해시와 함께 |
| 비교 | `crypto.timingSafeEqual` |
| 추가 | 로그인 시도 제한, 필요하면 페퍼 |

### 참조 링크
- [SHA-256, bcrypt, PBKDF2 비교](../../../Security/SHA256_bcrypt_PBKDF2_비교.md)
