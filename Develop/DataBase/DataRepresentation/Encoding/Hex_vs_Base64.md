---
title: hex와 Base64의 차이
tags: [database, backend, encryption, api]
updated: 2026-12-15
---

# hex와 Base64의 차이

바이너리를 텍스트로 바꾸는 방법은 둘 다 "바이트열을 정해진 크기로 잘라 글자 하나에 대응시킨다"는 점에서 같다. 차이는 자르는 크기와 그 크기가 만드는 부작용이다. 해시 하나를 DB에 넣고, 로그에 찍고, 헤더에 싣고, URL에 붙이는 일을 몇 년 하다 보면 두 인코딩을 섞어 쓰다가 한 번쯤은 사고가 난다. 이 문서는 그 사고들을 기준으로 둘을 비교한다. Base64 자체의 동작은 [Base64 인코딩](Base64.md), 2진수와 16진수 변환은 [2진수와 16진수 변환 심화](../Binary_Hex_Conversion_Deep_Dive.md)에 있다.

## 길이 차이는 자르는 단위에서 나온다

hex(Base16)는 4비트마다 글자 하나를 쓴다. 1바이트가 정확히 2글자가 된다. Base64는 6비트마다 글자 하나를 쓴다. 6과 8의 최소공배수가 24라서 3바이트(24비트)가 4글자가 되고, 3바이트 단위로 딱 떨어지지 않는 입력은 `=`로 채운다.

| 항목 | hex (Base16) | Base64 |
|---|---|---|
| 글자당 비트 | 4 | 6 |
| 변환 단위 | 1바이트 → 2글자 | 3바이트 → 4글자 |
| 알파벳 | `0-9a-f` (16개) | `A-Za-z0-9+/` (64개) + 패딩 `=` |
| 크기 증가율 | 2배 (+100%) | 약 1.33배 (+33%) |
| n바이트 길이 | `2n` | `4 * ceil(n/3)` |
| 대소문자 | 구분하지 않음 | 구분함 |

n에 따른 길이를 실제로 계산하면 이렇다.

| 원본 | hex | Base64 (패딩 포함) |
|---|---|---|
| 1바이트 | 2 | 4 |
| 2바이트 | 4 | 4 |
| 3바이트 | 6 | 4 |
| 32바이트 (SHA-256) | 64 | 44 |
| 48바이트 | 96 | 64 |
| 64바이트 (SHA-512) | 128 | 88 |

1바이트나 2바이트에서는 Base64가 hex와 같거나 오히려 길다. 패딩 때문이다. 이득이 생기는 건 3바이트 이상부터이고, 해시나 키 같은 32바이트 이상 값에서야 차이가 제대로 벌어진다.

## Man 세 글자를 비트로 나란히 보기

ASCII `Man`은 `0x4D 0x61 0x6E` 세 바이트다. 같은 24비트를 4비트씩 자르면 hex, 6비트씩 자르면 Base64다.

```mermaid
flowchart TB
    A["3바이트 Man<br/>4D 61 6E"] --> B["24비트<br/>01001101 01100001 01101110"]
    B --> C["4비트씩 6조각"]
    B --> D["6비트씩 4조각"]
    C --> C1["0100 1101 0110 0001 0110 1110"]
    C1 --> C2["hex 6글자 = 4d616e"]
    D --> D1["010011 010110 000101 101110"]
    D1 --> D2["10진수 19 22 5 46"]
    D2 --> D3["Base64 4글자 = TWFu"]
```

비트열은 한 줄이고, 어디에 칸막이를 치느냐만 다르다. hex는 칸막이가 바이트 경계(8비트)와 절반 지점에서 맞는다. Base64는 6비트 칸이 바이트 경계를 넘나든다. 같은 입력의 두 인코딩을 나란히 놓으면 이렇다.

| 바이트 | `M` (0x4D) | `a` (0x61) | `n` (0x6E) |
|---|---|---|---|
| 비트 | `01001101` | `01100001` | `01101110` |
| hex 4비트 칸 | `0100` `1101` | `0110` `0001` | `0110` `1110` |
| hex 글자 | `4` `d` | `6` `1` | `6` `e` |

| Base64 6비트 칸 | `010011` | `010110` | `000101` | `101110` |
|---|---|---|---|---|
| 값 | 19 | 22 | 5 | 46 |
| 글자 | `T` | `W` | `F` | `u` |

터미널에서 확인한 결과다.

```bash
$ printf 'Man' | xxd -b -c 3
00000000: 01001101 01100001 01101110  Man
$ printf 'Man' | xxd -p
4d616e
$ printf 'Man' | base64
TWFu
```

Base64의 두 번째 글자 `W`(010110)는 `M`의 마지막 2비트(`01`)와 `a`의 앞 4비트(`0110`)를 이어 붙인 값이다. 글자 하나가 두 바이트에 걸친다. 이 사실이 뒤에서 나오는 "눈으로 위치를 못 찾는다"는 문제의 전부다.

## 눈으로 읽는 값과 많이 담는 값

hex는 글자 두 개가 정확히 한 바이트다. 그래서 몇 가지가 공짜로 따라온다.

- 문자열의 `2n`, `2n+1`번째 글자가 n번째 바이트다. 덤프에서 오프셋을 계산할 수 있다.
- 바이트 하나가 바뀌면 정확히 2글자만 바뀐다.
- 각 글자가 니블(4비트) 하나라서 머릿속으로 비트로 풀 수 있다. `f`는 `1111`, `8`은 `1000`이다.

해시값, UUID(16바이트를 32자 hex로 쓰고 하이픈을 끼운 것), 색상코드 `#RRGGBB`, MAC 주소(6바이트 = 12자), 메모리 덤프에 hex가 쓰이는 이유가 이거다. 사람이 두 값을 눈으로 대조하고, 몇 번째 바이트가 다른지 짚는 일이 잦은 자리다.

Base64에서는 이게 안 된다. SHA-256 값의 5번째 바이트(인덱스 4)를 `0xff`와 XOR해서 바꿔 보면 hex는 인덱스 8, 9 두 글자가 바뀌고 Base64는 인덱스 5, 6 두 글자가 바뀐다.

```python
>>> ha, hb = a.hex(), b.hex()
>>> [i for i in range(64) if ha[i] != hb[i]]
[8, 9]
>>> ba, bb = base64.b64encode(a).decode(), base64.b64encode(b).decode()
>>> [i for i in range(44) if ba[i] != bb[i]]
[5, 6]
```

hex는 `4 * 2 = 8`로 위치가 바로 나온다. Base64는 `4 * 8 / 6 = 5.33`을 내림해서 5번째 글자부터라는 식으로 비트 계산을 해야 하고, 그 5번째 글자에는 이웃 바이트의 비트도 섞여 있다. 로그에서 두 값이 어디서 갈라지는지 보려면 hex가 낫다.

반대로 같은 바이트를 더 짧게 싣는 쪽은 Base64다. JSON 필드, HTTP 헤더, 이메일 본문처럼 텍스트만 지나가는 길에 바이너리를 실을 때, 크기가 2배와 1.33배면 원본 1,000바이트마다 667바이트 차이가 난다. 이미지를 data URI로 박거나 JWT를 쓰는 곳이 전부 Base64인 이유다.

## 같은 입력이 얼마나 커지는가

32바이트(SHA-256) 하나가 세 가지 표현에서 얼마를 차지하는지 비교한 것이다.

```mermaid
flowchart LR
    R["raw 바이너리<br/>32B"] -->|"4비트씩, x2"| H["hex<br/>64자 (+100%)"]
    R -->|"6비트씩, 4*ceil(32/3)"| B["Base64<br/>44자 (+37.5%, 패딩 1개)"]
    B -->|"패딩 제거"| BU["Base64URL 무패딩<br/>43자"]
```

32바이트는 3으로 나누면 2가 남아서 패딩 `=`이 정확히 하나 붙는다. 그래서 증가율이 이론값 33%가 아니라 44/32 = 1.375배, 37.5%다. 패딩을 떼면 43자다. SHA-256 Base64 값은 항상 `=` 하나로 끝나므로, 끝이 `=`가 아닌 44자 문자열이 오면 다른 알고리즘이거나 잘린 값이다.

## 대소문자 문제

hex의 알파벳 `a-f`는 `A-F`로 써도 같은 값이다. `ABCD`와 `abcd`는 같은 두 바이트다. 이 때문에 구현체마다 출력 케이스가 다르다. Python `bytes.hex()`와 Node `toString('hex')`, `xxd -p`는 소문자, Java `HexFormat.of().withUpperCase()`나 .NET `Convert.ToHexString`, Oracle `RAWTOHEX`는 대문자다.

문제는 문자열 그대로 비교할 때 생긴다. 서명을 `===`로 비교하는데 한쪽은 대문자 hex를 내보내는 시스템이면, 값은 같은데 불일치가 난다. 캐시 키에 hex 해시를 넣는 곳에서도 같다. 한 서비스는 소문자, 다른 서비스는 대문자로 만들면 같은 데이터에 키가 둘이 생기고 히트율만 떨어진다. 비교 전에 한쪽을 정규화(`lower()`)하거나, 아예 바이트로 되돌려서 비교해야 한다.

```python
bytes.fromhex("ABCD") == bytes.fromhex("abcd")   # True
```

Base64는 반대다. 대소문자가 서로 다른 값이다. `A`는 0이고 `a`는 26이다. 소문자로 정규화하면 값이 깨진다. 방금 만든 `TWFu`를 소문자로 바꿔 디코딩해 보면 오류도 없이 다른 바이트가 나온다.

```javascript
Buffer.from('TWFu', 'base64').toString('hex')   // '4d616e'
Buffer.from('twfu', 'base64').toString('hex')   // 'b707ee'
```

예외가 나지 않는다는 점이 위험하다. hex를 정규화하던 습관대로 Base64 값에도 `lower()`를 걸어 두면, 가끔 값이 달라져도 조용히 지나간다.

DB 컬럼 collation이 대소문자를 구분하지 않으면 한 단계 더 나빠진다. MySQL 8.0의 기본 collation(`utf8mb4_0900_ai_ci`)이 `_ci`다. 이 컬럼에 Base64 값을 넣고 UNIQUE를 걸면 서로 다른 값이 같은 값으로 취급된다. `TWFu`(`Man`)와 `twfu`(`0xb707ee`)는 다른 바이트열인데 이렇게 부딪친다. SQLite의 `COLLATE NOCASE`로 재현한 결과다.

```python
c.execute("create table t(k text collate nocase primary key)")
c.execute("insert into t values('TWFu')")
c.execute("insert into t values('twfu')")
# sqlite3.IntegrityError: UNIQUE constraint failed: t.k
c.execute("select count(*) from t where k='twfu'").fetchone()
# (1,)   TWFu 행이 조회된다
```

Base64 값을 컬럼에 문자열로 저장해야 한다면 `utf8mb4_bin`이나 `ascii_bin`처럼 binary collation을 지정한다. collation이 비교에 어떻게 관여하는지는 [Collation](Collation.md)에 정리돼 있다.

## 사고 사례

### 해시를 Base64로 보내고 hex로 비교한 경우

파일 업로드에서 클라이언트가 SHA-256 체크섬을 Base64로 보내고, 서버는 저장해 둔 값(hex)과 비교하는 구조였다. 두 값이 한 번도 일치하지 않았다. 둘 다 같은 파일의 같은 SHA-256인데 문자열이 달랐다. 눈으로 보면 길이부터 다르다(44자와 64자). 그런데 그 서비스는 길이 검사를 `>= 32`로 해 놓아서 둘 다 통과했다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버
    participant D as DB
    C->>S: 업로드 (checksum = Base64 44자)
    S->>D: 등록된 checksum 조회
    D-->>S: hex 64자
    S->>S: 문자열 비교 44자 vs 64자
    alt 문자열 그대로 비교
        S-->>C: 400 checksum mismatch
    else 둘 다 바이트로 디코딩해서 비교
        S->>S: Base64 디코딩 32B, hex 디코딩 32B
        S-->>C: 200 OK
    end
```

서버가 문자열을 그대로 비교하는 경로가 400을 만든다. 해결은 표현을 하나로 통일하는 것이다. 외부에서 받는 값은 형식을 정해 두고(명세에 Base64인지 hex인지 박는다), 내부에서는 바이트(`Buffer`, `bytes`)로 디코딩한 뒤 비교한다. 디코딩해서 32바이트가 아니면 그 자리에서 400으로 자른다.

### 64자와 44자를 혼동한 경우

위와 같은 뿌리로, SHA-256 hex가 64자이고 Base64가 44자라는 걸 몰라서 생기는 문제도 있다. 컬럼을 `VARCHAR(44)`로 잡아 놓은 테이블에 hex 해시를 넣으면 strict 모드가 아닌 MySQL에서는 64자 중 44자만 잘려서 들어간다. 저장된 값이 해시의 앞 22바이트와 같고, 이 값으로 조회하면 아무것도 안 나온다. 반대로 `CHAR(64)`에 Base64를 넣으면 에러는 안 나고 공간만 20자 낭비한다.

hex와 Base64의 길이로 형식을 추정해 분기하는 코드도 있다. 이건 쓰지 않는 게 낫다. 길이 64가 hex라고 단정할 수 있는 건 SHA-256에 한해서고, 48바이트 값의 Base64는 정확히 64자라서 SHA-384의 Base64와 SHA-256의 hex가 같은 길이가 된다.

### +와 /가 URL에서 깨지는 경우

표준 Base64 알파벳의 `+`는 쿼리스트링에서 공백으로 해석된다. `/`는 경로 구분자와 겹친다. 바이트 `fb ff fe`를 인코딩하면 정확히 이 문자가 나온다.

```bash
$ printf '\xfb\xff\xfe' | base64
+//+
$ printf '\xfb\xff\xfe' | base64 | tr '+/' '-_' | tr -d '='
-__-
```

서명을 쿼리스트링으로 받는 콜백 URL에서 이게 터진다. 파싱 결과를 보면 `+`가 공백이 되어 있다.

```python
>>> parse_qs('sig=ab+cd/ef==')
{'sig': ['ab cd/ef==']}
>>> parse_qs('sig=ab%2Bcd%2Fef%3D%3D')
{'sig': ['ab+cd/ef==']}
```

서명 검증이 간헐적으로 실패한다. 44자 서명 중 앞 43글자에 `+`가 하나라도 있을 확률이 약 49%라서 두 번에 한 번꼴로 실패한다. 해결은 두 가지다. 값을 URL에 넣을 때 `encodeURIComponent`나 `urllib.parse.quote(sig, safe='')`로 퍼센트 인코딩한다. 아니면 처음부터 Base64URL(`+` → `-`, `/` → `_`)을 쓴다. 퍼센트 인코딩은 [URL 인코딩](URL_Encoding.md) 문서에 있다.

Base64URL을 일반 디코더에 넣을 때의 동작은 언어마다 다르다. 같은 입력 `-__-`에 대한 결과다.

| 디코더 | 결과 |
|---|---|
| Python `base64.b64decode('-__-')` | 예외 없이 `b''` (알파벳 밖 글자를 버린다) |
| Java `Base64.getDecoder()` | `IllegalArgumentException: Illegal base64 character 2d` |
| Node `Buffer.from(s, 'base64')` | `fbfffe` (두 알파벳을 모두 받는다) |

Python은 세 바이트가 통째로 사라지는데 오류가 없다. `base64.urlsafe_b64decode`를 쓰거나 `validate=True`를 줘야 한다.

### 패딩 =가 쿼리스트링에서 잘리는 경우

`=`는 쿼리스트링에서 키와 값의 구분자다. 직접 파싱하는 코드에서 `split('=')`로 쪼개면 값 끝의 패딩이 사라진다.

```python
>>> 'sig=ab+cd=='.split('=')[1]
'ab+cd'
```

패딩이 없는 Base64를 디코더가 받아주는지도 언어마다 다르다. Python은 `Incorrect padding`으로 거부하고, Java와 Node는 받아준다.

```python
>>> base64.b64decode('TWE')
binascii.Error: Incorrect padding
>>> base64.urlsafe_b64decode('TWE=')
b'Ma'
```

패딩 없이 오는 값은 디코딩 전에 `'=' * (-len(s) % 4)`로 채운다. 아예 패딩을 안 쓰기로 했다면 Base64URL 무패딩 형식으로 명세를 고정하는 편이 편하다. JWT가 그렇게 한다.

## 컬럼 길이 산정

같은 SHA-256을 저장하는 세 가지 방법이다.

| 저장 형식 | 컬럼 | 값 길이 | 비고 |
|---|---|---|---|
| raw | `BINARY(32)` | 32바이트 | 가장 작다. 로그나 쿼리 결과가 사람이 못 읽는다 |
| Base64 | `CHAR(44)` | 44자 | collation이 binary여야 한다 |
| hex | `CHAR(64)` | 64자 | 소문자로 통일. 대소문자 collation 영향 없음 |

```mermaid
flowchart LR
    S["SHA-256 결과 32B"] --> A["BINARY(32)<br/>32B, 인덱스도 가장 작음"]
    S --> B["CHAR(44) ascii_bin<br/>44B"]
    S --> C["CHAR(64) ascii<br/>64B"]
```

문자열 컬럼은 charset에 따라 바이트 수도 달라진다. `CHAR(64)`를 `utf8mb4`로 잡으면 최대 길이가 256바이트로 계산되어 인덱스 길이 제한이나 메모리 임시 테이블 크기에 영향을 준다. hex나 Base64는 ASCII만 쓰니 `CHARACTER SET ascii`를 명시하는 편이 낫다. 인덱스에 올라가는 값이라면 `BINARY(32)`가 가장 작고, 직접 비교도 바이트 단위라서 대소문자 문제가 아예 없다. 조회 편의 때문에 hex를 쓰고 싶다면 MySQL의 `HEX()`와 `UNHEX()`, PostgreSQL의 `encode(col, 'hex')`로 쿼리 시점에 변환하면 된다.

```sql
-- 저장은 raw, 조회할 때만 hex
SELECT HEX(checksum) FROM files WHERE checksum = UNHEX('ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad');
```

## 언어별 변환 코드

아래 코드는 전부 실행해서 출력을 확인했다. Node 20, Python 3.10, OpenJDK 17, GNU coreutils 기준이다. 입력은 SHA-256(`abc`) = `ba7816bf...0015ad`다.

### 같은 변환을 가장 흔한 실수와 함께

hex 문자열을 Base64로 바꾸고 싶을 때 가장 자주 하는 실수는 그 문자열 자체를 UTF-8 바이트로 읽어서 인코딩하는 것이다. `'ba78...'`는 64글자 텍스트이므로, 64바이트로 읽혀서 두 배 길이의 엉뚱한 값이 나온다. 올바른 방법은 hex를 먼저 32바이트로 디코딩하고 그 바이트를 인코딩하는 것이다.

```mermaid
flowchart LR
    X["hex 문자열 64자"] --> W1["UTF-8로 읽음 (잘못)"]
    W1 --> W2["64바이트"]
    W2 --> W3["Base64 88자"]
    X --> R1["hex 디코딩 (올바름)"]
    R1 --> R2["32바이트"]
    R2 --> R3["Base64 44자"]
```

### Node.js

```javascript
const h = 'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad';

const b = Buffer.from('Man');
console.log(b.toString('hex'), b.toString('base64'));
// 4d616e TWFu

const raw = Buffer.from(h, 'hex');                  // hex를 바이트로
console.log(raw.length, raw.toString('base64'));
// 32 ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=

console.log(Buffer.from(h).toString('base64'));     // 잘못된 방식 (UTF-8 바이트로 읽음)
// YmE3ODE2YmY4ZjAxY2ZlYTQxNDE0MGRlNWRhZTIyMjNiMDAzNjFhMzk2MTc3YTljYjQxMGZmNjFmMjAwMTVhZA==   (88자)

console.log(Buffer.from([0xfb, 0xff, 0xfe]).toString('base64'));     // +//+
console.log(Buffer.from([0xfb, 0xff, 0xfe]).toString('base64url'));  // -__-
```

Node의 `Buffer.from(s, 'hex')`는 잘못된 입력에 관대하다. 홀수 길이나 비 hex 글자를 만나면 예외 없이 앞부분까지만 변환한다.

```javascript
Buffer.from('zz', 'hex').length    // 0
Buffer.from('abc', 'hex').length   // 1  ('ab'만 변환, 'c'는 버림)
```

외부 입력을 받는 자리에서는 정규식(`/^[0-9a-fA-F]{64}$/`)으로 먼저 검사하고 변환한다. 변환 후 길이가 기대와 같은지 확인하는 것도 방법이다.

### Python

```python
import base64, binascii, hashlib

h = 'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad'
b = b'Man'
print(b.hex(), base64.b64encode(b).decode(), binascii.hexlify(b))
# 4d616e TWFu b'4d616e'

raw = bytes.fromhex(h)
print(len(raw), base64.b64encode(raw).decode())
# 32 ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=

wrong = base64.b64encode(h.encode())          # 잘못된 방식
print(wrong.decode(), len(wrong))
# YmE3ODE2Yg... 로 시작해서 ...MTVhZA== 로 끝나는 88자

print(base64.urlsafe_b64encode(bytes([0xfb, 0xff, 0xfe])))   # b'-__-'
print(hashlib.sha256(b'abc').digest().hex() == h)             # True

bytes.fromhex('abc')
# ValueError: non-hexadecimal number found in fromhex() arg at position 3
```

`binascii.hexlify`는 `bytes`를 돌려주고 `bytes.hex()`는 `str`을 돌려준다. 새 코드에서는 `.hex()`가 낫다. Python의 `bytes.fromhex`는 Node와 달리 홀수 길이를 `ValueError`로 거부한다.

### Java

`HexFormat`은 Java 17부터 있다. 그 전 버전에서는 `String.format("%02x", b)` 루프나 Apache Commons Codec의 `Hex`를 썼다.

```java
import java.util.*;
import java.security.*;
import java.nio.charset.StandardCharsets;

String h = "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad";
byte[] man = "Man".getBytes(StandardCharsets.UTF_8);
System.out.println(HexFormat.of().formatHex(man) + " " + Base64.getEncoder().encodeToString(man));
// 4d616e TWFu

byte[] raw = HexFormat.of().parseHex(h);
System.out.println(raw.length + " " + Base64.getEncoder().encodeToString(raw));
// 32 ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=

String wrong = Base64.getEncoder().encodeToString(h.getBytes(StandardCharsets.UTF_8));
System.out.println(wrong.length());   // 88

byte[] d = MessageDigest.getInstance("SHA-256").digest("abc".getBytes(StandardCharsets.UTF_8));
System.out.println(HexFormat.of().withUpperCase().formatHex(d).substring(0, 8));   // BA7816BF

byte[] u = {(byte) 0xfb, (byte) 0xff, (byte) 0xfe};
System.out.println(Base64.getEncoder().encodeToString(u));                           // +//+
System.out.println(Base64.getUrlEncoder().withoutPadding().encodeToString(u));      // -__-

HexFormat.of().parseHex("abc");
// IllegalArgumentException: string length not even: 3
```

Java는 hex 파싱을 엄격하게 막고, 대소문자를 모두 받는다(`parseHex("ABCD")`와 `parseHex("abcd")`의 결과가 같다). 출력 케이스는 `withUpperCase()`를 명시하지 않으면 소문자다.

### 셸

```bash
$ printf 'Man' | xxd -p
4d616e
$ printf 'Man' | base64
TWFu

# 해시를 hex로
$ printf 'abc' | openssl dgst -sha256 -binary | xxd -p -c 64
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad

# 같은 해시를 Base64로 (-binary로 raw 바이트를 넘긴다)
$ printf 'abc' | openssl dgst -sha256 -binary | base64
ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=

# hex를 Base64로
$ echo ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad | xxd -r -p | base64
ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=

# Base64를 hex로
$ echo 'ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=' | base64 -d | xxd -p -c 64
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

셸에서 실수가 가장 많이 나오는 자리는 `-binary`를 빼먹는 것이다. `openssl dgst -sha256`은 기본으로 `SHA2-256(stdin)= ba78...` 같은 hex 텍스트를 내보내고, 이걸 `base64`에 넘기면 위에서 본 "hex 문자열을 UTF-8로 읽는" 실수를 셸에서 똑같이 한다. 결과도 88자가 나온다.

```bash
$ printf 'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad' | base64 | tr -d '\n' | wc -c
88
```

GNU `base64`는 기본으로 76글자마다 줄바꿈을 넣는다. 긴 값을 변수에 담을 때는 `base64 -w0`을 쓴다. macOS의 `base64`는 줄바꿈 옵션이 달라서(`-b 0`), 스크립트를 두 환경에서 돌리면 이 부분이 깨진다. `xxd -p`도 기본은 60글자(30바이트) 줄바꿈이라 `-c 64`처럼 열 수를 늘려 줘야 한다.

## 선택 기준

```mermaid
flowchart TD
    A["바이너리를 텍스트로 표현해야 한다"] --> B{"사람이 읽거나<br/>눈으로 대조하는가"}
    B -->|"예"| H["hex 소문자로 통일"]
    B -->|"아니오"| C{"URL, 파일명, 쿠키에<br/>들어가는가"}
    C -->|"예"| U["Base64URL 무패딩"]
    C -->|"아니오"| D{"전송 크기가<br/>중요한가"}
    D -->|"예"| E{"텍스트만 지나가는<br/>경로인가"}
    D -->|"아니오"| H
    E -->|"예"| S["Base64 표준"]
    E -->|"아니오 (DB, 바이너리 프로토콜)"| R["raw 바이트 그대로"]
```

위 흐름은 이 표로 요약된다.

| 상황 | 선택 | 이유 |
|---|---|---|
| 로그, 에러 메시지, 해시 표시 | hex | 위치 계산이 되고 diff로 대조가 쉽다 |
| UUID, MAC, 색상코드 | hex | 관례가 굳어 있다 |
| 메모리 덤프, 패킷 캡처 | hex | 바이트 경계가 글자 경계와 맞는다 |
| JSON 필드, HTTP 헤더에 바이너리 | Base64 | 증가율이 hex(100%)의 3분의 1 수준(33%) |
| 이메일 첨부, data URI | Base64 | MIME와 URI 표준이 정해 놓았다 |
| URL 경로, 쿼리, 파일명, 쿠키 | Base64URL | `+`, `/`, `=`가 없다 |
| JWT, 토큰 | Base64URL 무패딩 | 표준이 그렇게 정해져 있다 |
| DB 저장 | `BINARY(n)` | 가장 작고 대소문자 문제가 없다 |

크기보다 중요한 건 한 시스템 안에서 하나로 통일하는 것이다. API 명세에 "checksum은 소문자 hex 64자", "서명은 Base64URL 무패딩 43자"처럼 형식과 길이를 박아 두면, 앞에서 본 사고들은 대부분 요청이 들어오는 순간 정규식이나 길이 검사에서 걸린다.

## 참고

- [RFC 4648 - The Base16, Base32, and Base64 Data Encodings](https://datatracker.ietf.org/doc/html/rfc4648)
- [Base64 인코딩](Base64.md)
- [URL 인코딩 (Percent Encoding) 심화](URL_Encoding.md)
- [Collation](Collation.md)
- [2진수와 16진수 변환 심화](../Binary_Hex_Conversion_Deep_Dive.md)
