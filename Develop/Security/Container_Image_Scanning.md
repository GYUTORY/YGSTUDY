---
title: 컨테이너 이미지 취약점 스캔
tags: [security, docker, ci-cd]
updated: 2026-12-17
---

# 컨테이너 이미지 취약점 스캔

스캔 결과는 이미지의 속성이 아니다. 스캐너가 읽어낸 패키지 목록과 그날의 취약점 DB를 곱한 값이다. 이미지가 같아도 도구가 다르면 건수가 다르고, 도구가 같아도 DB가 하루 지나면 건수가 달라진다. 이 문서는 도구 사용법보다 이 곱셈이 어디서 어긋나는지를 다룬다. 도구 설치와 CI 연동 예시는 [Docker 컨테이너 보안](Container_Security.md)의 스캔 절에 있고, 스캔에서 나온 알림을 어떤 순서로 처리할지는 [의존성 취약점 알림 선별과 VEX](Dependency_Vulnerability_Triage.md)가 다룬다.

본문의 명령과 출력은 2026-12-17에 직접 돌린 값이다. Trivy 0.77.0, Grype 0.122.1, Syft 1.58.0, oras 1.5.0을 썼고 Trivy DB는 `UpdatedAt` 2026-12-17 07:10Z 판이다. 건수는 DB가 갱신되면 바뀐다. 건수 자체보다 건수가 갈리는 이유를 읽어가면 된다.

## 스캐너가 이미지에서 읽는 것

스캐너는 이미지를 실행하지 않는다. 레이어 tar를 풀어서 파일 몇 종류만 읽는다. OS 패키지는 `/var/lib/dpkg/status`(Debian 계열), `/lib/apk/db/installed`(Alpine), rpm DB(RHEL 계열)에서 읽고, 언어 패키지는 Python의 dist-info, jar, Go 바이너리에 박힌 빌드 정보 같은 파일에서 읽는다. 읽은 목록을 취약점 DB와 대조하는 것이 스캔의 전부다.

아래 흐름에서 눈여겨볼 곳은 맨 아래 점선이다. 읽을 파일이 하나도 없으면 스캐너는 오류를 내지 않고 빈 결과를 낸다.

```mermaid
flowchart TD
    IMG["이미지 tag 또는 digest"] --> LAYER["레이어 tar 풀기"]
    LAYER --> OS["OS 패키지 DB<br/>dpkg status, apk installed, rpm"]
    LAYER --> LANG["언어 패키지 파일<br/>dist-info, jar, Go buildinfo"]
    OS --> MATCH["취약점 DB 매칭"]
    LANG --> MATCH
    DB[("취약점 DB<br/>배포판 트래커, GHSA, NVD")] --> MATCH
    MATCH --> VER["설치 버전과 fixed 버전 비교"]
    VER --> REPORT["리포트<br/>severity, status, fixed version"]
    LAYER -.->|"읽을 파일이 없으면"| EMPTY["결과 없음<br/>깨끗하다는 뜻이 아님"]
```

캐시가 없는 상태에서 `debian:11`을 처음 스캔하면 DB부터 받는다. 같은 명령을 한 번 더 돌리면 DB를 받지 않는다.

```text
$ time trivy image --severity CRITICAL,HIGH debian:11     # 캐시 없음
INFO  [vulndb] Need to update DB
INFO  [vulndb] Downloading artifact...  repo="mirror.gcr.io/aquasec/trivy-db:2"
INFO  Detected OS  family="debian" version="11.11"
INFO  [debian] Detecting vulnerabilities...  os_version="11" pkg_num=96
INFO  Number of language-specific files  num=0
WARN  This OS version is no longer supported by the distribution  family="debian" version="11.11"
real    0m39.930s

$ time trivy image --severity CRITICAL,HIGH debian:11     # 두 번째
real    0m0.903s
```

로그에서 먼저 볼 줄은 `Detected OS`와 `pkg_num`이다. 스캐너가 OS를 무엇으로 판정했고 패키지를 몇 개 읽었는지가 거기 나온다. 이 두 값이 기대와 다르면 뒤의 건수를 볼 이유가 없다. `debian:11`의 96이라는 숫자는 `dpkg -l`로 센 값과 맞춰볼 수 있다.

DB는 OCI 아티팩트로 배포된다. Trivy 0.77은 `--db-repository`의 기본값이 `mirror.gcr.io/aquasec/trivy-db:2`, 그다음이 `ghcr.io/aquasecurity/trivy-db:2` 순서다. 내려받는 파일은 148.81 MiB(압축)이고 풀면 `trivy.db`가 2,006,900,736바이트다. 언어 패키지 중 jar를 읽을 때 쓰는 Java DB는 따로 970 MiB를 받고 풀면 1.5GB다. `metadata.json`의 `UpdatedAt`과 `NextUpdate`는 정확히 24시간 간격이었다.

```text
$ trivy --version
Vulnerability DB:
  Version: 2
  UpdatedAt: 2026-12-17 07:10:57 +0000 UTC
  NextUpdate: 2026-12-18 07:10:57 +0000 UTC
  DownloadedAt: 2026-12-17 09:33:18 +0000 UTC
```

CI 로그에서 "어제는 통과했는데"라는 말이 나오면 `UpdatedAt`부터 비교한다. 이미지가 같고 `UpdatedAt`이 다르면 원인은 이미 정해졌다.

Trivy의 JSON 결과에는 각 항목마다 어느 DB에서 나온 판정인지(`DataSource`)와 상태(`Status`)가 붙는다. `debian:11` 결과의 `DataSource`는 전부 `Debian Security Tracker`였다. 상태는 네 가지가 관측됐다.

| Status | 의미 | `debian:11` 건수 |
|---|---|---|
| fixed | 고쳐진 버전이 배포판에 있다 | 0 |
| affected | 영향은 받는데 고친 버전이 아직 없다 | 414 |
| fix_deferred | 배포판이 수정을 미뤘다 | 39 |
| will_not_fix | 배포판이 고치지 않기로 했다 | 18 |

`fixed`가 0이라는 점이 뒤에서 문제가 된다. Debian 11이 지원 종료라서 새 패치가 나오지 않는 이미지이기 때문이다.

## 못 읽는 것과 잘못 읽는 것

### 백포트 패치와 버전 비교

배포판은 업스트림 버전을 올리지 않고 패치만 가져와 붙인다. 이것을 백포트라고 부른다. 같은 `bookworm` 이미지에서 `libzstd1`을 보면 이렇게 나온다.

```text
Library   Vulnerability    Status   Installed Version    Fixed Version
libzstd1  CVE-2026-124851  fixed    1.5.4+dfsg2-5        1.5.4+dfsg2-5+deb12u1
```

설치 버전과 수정 버전이 둘 다 업스트림 1.5.4다. 차이는 `+deb12u1`이라는 Debian 쪽 리비전뿐이다. 이 비교는 Debian 트래커 데이터를 쓰는 스캐너라야 맞게 한다. 업스트림이 1.5.x 중 어느 버전에서 고쳤는지만 보는 방식(NVD의 CPE 범위)은 1.5.4+deb12u1을 여전히 취약하다고 읽을 수 있다. 빌드된 패키지 버전 문자열이 업스트림 번호와 일치하지 않기 때문이다.

이 어긋남은 Alpine 3.16에서 실제로 관측됐다. 같은 이미지를 두 도구에 돌렸더니 Trivy는 4건, Grype는 85건을 냈다. Grype의 85건 중 81건은 `nvd:cpe` 네임스페이스의 `cpe-match`였고 대상은 `libssl1.1`, `libcrypto1.1`(각 34건)이었다. 설치 버전은 `1.1.1w-r1`이다. 나머지 4건만 Alpine 보안 DB에서 나온 `exact-match`였고 Trivy의 4건과 같다. OpenSSL 1.1.1 계열은 업스트림 지원이 끝났으므로 NVD 쪽 범위에는 들어가는데, Alpine 3.16 보안 DB에는 이 항목이 올라와 있지 않다. 어느 쪽 건수가 "맞는지"는 건수만으로 판정할 수 없다. 배포판이 판단한 것을 신뢰할지, 업스트림 기준을 우선할지의 선택이다.

한 가지 더 확인한 것이 있다. 이 Debian 이미지에서 `/etc/os-release`와 `/etc/debian_version`을 지우고 스캔하면 도구마다 반응이 갈린다.

```text
$ docker run --rm --entrypoint ls t-bookworm-noos /etc/os-release /etc/debian_version
ls: cannot access '/etc/os-release': No such file or directory
ls: cannot access '/etc/debian_version': No such file or directory

$ grype docker:t-bookworm-noos ; echo "exit=$?"
No vulnerabilities found
WARN Unable to determine the OS distribution of some packages. This may result in missing vulnerabilities. You may specify a distro using: --distro <distro>:<version>
exit=0
```

원본 이미지에서는 Grype가 477건을 냈다. distro를 못 찾자 CPE로 넘어가 오탐이 늘 것이라 예상했는데 실제로는 0건이었고 종료 코드도 0이었다. 오탐이 아니라 조용한 미탐이다. Trivy는 같은 이미지를 `debian 12.15`로 인식해 원본과 같은 493건을 냈다. 하위 레이어에서 이미 읽은 OS 정보가 남은 것으로 보이는데 원인은 따로 파보지 않았다. 도구마다 distro 판별 방식이 다르다는 사실만 확인했다. `FROM` 뒤에서 `/etc/os-release`를 지우는 Dockerfile이 흔하지는 않지만, 직접 만든 base 이미지에서는 일어날 수 있다. 이럴 땐 `--distro`로 지정하라는 경고를 그대로 따르면 된다.

### 패키지 DB 밖에 있는 것

OS 패키지 매니저를 거치지 않은 파일은 스캐너가 읽을 수 있는 형태일 때만 잡힌다. 네 가지를 돌려봤다.

`busybox:1.35`는 `docker.io`의 공식 이미지인데 패키지 DB가 없다. Trivy는 아무것도 찾지 못하고 이렇게 끝난다.

```text
WARN  [report] Supported files for scanner(s) not found.  scanners=[vuln]
Report Summary
│ Target │ Type │ Vulnerabilities │
│   -    │  -   │        -        │
```

jar 파일은 이름이 결과를 좌우했다. `log4j-core-2.14.1.jar`를 scratch 이미지에 그대로 복사하면 `CVE-2021-44228`이 CRITICAL로 잡힌다(2건). 같은 파일을 `app.dat`로 이름만 바꿔 복사하면 0건이고 표에는 `-`만 찍혔다. Dockerfile에서 `COPY app.jar`가 아니라 `COPY build/libs/app-*.jar app.bin` 같은 식으로 확장자를 바꾸는 경우가 드물지만 있다. 또 이 jar 스캔은 Java DB가 있어야 동작해서 첫 실행이 1분 56초 걸렸다(DB 970 MiB 다운로드 포함).

Go 정적 바이너리는 반대다. scratch 이미지에 `CGO_ENABLED=0`으로 빌드한 바이너리 하나만 넣었는데도 잡혔다. 바이너리에 모듈 목록이 박혀 있기 때문이다(`go version -m`으로 볼 수 있는 그 정보다). `golang.org/x/net v0.17.0`을 쓰게 만든 바이너리의 결과는 다음과 같았다.

| 대상 | 건수 |
|---|---|
| golang.org/x/net | 23 |
| golang.org/x/text | 2 |
| stdlib (go1.22.12) | 72 |
| 합계 | 97 (HIGH 이상 44) |

앱 의존성보다 컴파일러 표준 라이브러리 쪽 건수가 3배 많다. Go 버전을 올려 다시 빌드하면 사라지는 부류이므로, 이런 결과가 나오면 `go.mod`보다 `golang:` 베이스 태그를 먼저 본다. 빌드 정보를 지운 바이너리나 Rust 바이너리는 이 문서에서 돌려보지 않았다.

Python은 Grype 쪽에서 차이가 났다. `python:3.9-slim`의 `/usr/local/bin/python3.9`는 소스에서 컴파일한 인터프리터라서 dpkg에 없다. Grype는 이 바이너리를 `python 3.9.25`로 식별해 NVD CPE로 55건을 냈고, Trivy는 이 파일을 읽지 않아 0건이었다. 어느 쪽이 맞는지가 아니라 Grype만 이 파일을 본다는 사실이 건수 차이의 일부가 된다.

## 같은 이미지에 도구 셋을 돌렸더니

같은 이미지를 Trivy와 Grype에 돌린 결과다. Snyk은 계정이 필요해서 돌리지 못했다.

| 이미지 | Trivy | Grype | 차이가 생긴 곳 |
|---|---|---|---|
| debian:11 (11.11, 지원 종료) | 471 | 211 | 패키지·CVE 쌍 기준 공통 208, Trivy만 263(전부 affected), Grype만 3(wont-fix) |
| python:3.9-slim (debian 13.1) | 594 | 631 | Grype에만 python 바이너리 55건. 쌍 기준 공통 565, Trivy만 28, Grype만 65 |
| alpine:3.16 | 4 | 85 | Grype 81건이 NVD CPE 매칭 |
| distroless static-debian12 | 4 | 0 | Trivy 4건이 전부 UNKNOWN |
| bookworm-slim + openssl, curl | 493 | 477 | |

건수가 갈리는 이유는 네 가지로 정리된다. 첫째는 판정에 쓰는 DB가 다르다. Alpine 사례처럼 배포판 DB만 쓰는 쪽과 NVD CPE까지 쓰는 쪽이 있다. 둘째는 같은 CVE의 상태 표기가 다르다. `bash`의 `CVE-2022-3715`를 Trivy는 `affected`로, Grype는 `wont-fix`로 적었다. 셋째는 읽는 파일의 범위다. Python 인터프리터 바이너리가 그 예다. 넷째는 지원이 끝난 배포판을 다루는 방식이다. `debian:11`에서 Trivy만 낸 263건은 전부 `affected`였고, 이 차이를 만든 정확한 규칙은 확인하지 못했다. Debian 보안 트래커의 현재 데이터에는 `bookworm`, `trixie`, `forky`, `sid`만 남아 있고 `bullseye`(11)가 없다. 트래커가 이미 버린 릴리스를 스캐너가 어떻게 다루는지에 따라 결과가 크게 갈린다고 볼 수밖에 없다.

도구를 고를 때 보는 항목은 건수가 아니라 아래 표 쪽이 더 쓸모 있다.

| 항목 | Trivy | Grype |
|---|---|---|
| OS 패키지 판정 | 배포판 트래커 데이터 | 배포판 데이터, 없으면 NVD CPE |
| 소스에서 빌드한 인터프리터 | 읽지 않음 | 식별해서 CPE로 매칭 |
| distro 판별 실패 | 하위 레이어 정보로 계속 진행 | 경고 후 0건, 종료 코드 0 |
| SBOM 입력 | 자기가 만든 SBOM은 이미지와 같은 건수 | Syft SBOM이 이미지와 같은 건수 |
| DB 반입(폐쇄망) | OCI 아티팩트라 `oras`로 가능 | 이 문서에서 확인 안 함 |

severity 는 건수보다 더 크게 갈린다. 이건 결과를 읽는 절에서 다룬다.

## 스캔 시점마다 입력이 다르다

스캔을 넣을 수 있는 자리는 네 곳이다. 자리마다 막을 수 있는 것이 다르다.

```mermaid
sequenceDiagram
    participant CI as CI 빌드
    participant REG as 레지스트리
    participant ADM as 배포 전 admission
    participant CRON as 정기 재스캔
    participant DB as 취약점 DB
    CI->>DB: 빌드 직후 스캔 (그날의 DB)
    DB-->>CI: 통과 또는 실패
    CI->>REG: push (digest 확정)
    REG->>DB: push 시 스캔 (레지스트리 내장 스캐너)
    ADM->>REG: digest 의 스캔 결과 조회
    REG-->>ADM: 허용 또는 차단
    CRON->>REG: 배포 중인 digest 목록 조회
    CRON->>DB: 같은 digest 를 갱신된 DB 로 재스캔
    DB-->>CRON: 어제 없던 결과
    CRON->>CI: 새 fixed 가 생기면 재빌드 요청
```

이 그림에서 DB와 이어지는 화살표가 매번 같은 DB가 아니라는 점이 요점이다. 빌드 직후와 재스캔 사이에 DB가 바뀐다.

| 시점 | 읽는 것 | 막는 것 | 못 막는 것 |
|---|---|---|---|
| 빌드 직후 | 방금 만든 이미지(로컬 데몬, `--input` tar) | 취약한 이미지가 레지스트리에 올라가는 것 | 빌드 이후에 공개되는 CVE |
| 레지스트리 push | 올라온 이미지 | 다른 팀이 그 이미지를 받아 쓰는 것 | 빌드 때와 같은 한계 |
| 배포 전 admission | 이미 기록된 스캔 결과 | 기준을 넘긴 이미지가 클러스터에 뜨는 것 | 결과가 없는 이미지는 판단 근거가 없다 |
| 배포 후 재스캔 | 실행 중인 digest 목록 | 새로 공개된 CVE의 발견 | 발견 후의 재빌드와 배포는 별도 |

레지스트리 쪽 구현은 서비스마다 다르다. Harbor는 push 시 자동 스캔과 "Prevent vulnerable images from running" 차단 임계치를 설정하는 식이고([컨테이너 레지스트리](../DevOps/Container_Registry/Container_Registry.md)), ECR은 `scanOnPush`와 Basic·Enhanced 스캔 모드를 쓴다([ECR](../Cloud/AWS/Containers/ECR.md)). 이 문서에서 admission 컨트롤러를 직접 띄워보지는 않았다. 다만 admission에서 이미지를 새로 스캔하는 구성은 피하는 쪽이 낫다. 쿠버네티스 admission webhook의 `timeoutSeconds`는 기본 10초에 최대 30초(문서 기준 값이고 여기서 재지 않았다)인데, 817MB짜리 `mysql:8.0-debian`을 `--scanners vuln`으로 캐시 없이 스캔하는 데 37.0초가 걸렸다. 요청 경로에서 돌리기엔 시간이 안 맞고, 스캔 결과를 레지스트리나 별도 저장소에 기록해 두고 admission은 그 기록을 조회하게 만드는 편이 현실적이다.

### 어제 통과한 이미지가 오늘 실패한다

이미지는 digest가 같으면 바이트가 같다. 바뀐 것은 DB뿐이다. 새 CVE가 공개되면 어제 `Total: 0`이던 이미지가 오늘 실패한다. 이때 이미지의 어느 패키지가 문제인지는 로그를 열어보면 되는데, 대응은 CVE에 `fixed` 버전이 있느냐에 따라 갈린다.

`fixed`가 있으면 base를 갱신하면 된다. `debian:bookworm-slim`에 `openssl`과 `curl`을 설치한 이미지를 스캔했을 때 493건이었고 그중 `fixed`가 53건, `--severity HIGH,CRITICAL --ignore-unfixed` 기준으로 18건이 게이트에 걸렸다. 같은 Dockerfile에 `apt-get upgrade`를 넣어 다시 빌드하면 `fixed`가 0건이 되고 전체는 440건으로 줄었다. 남은 440건은 전부 `affected`(318), `fix_deferred`(108), `will_not_fix`(14)라서 패키지 업그레이드로 줄일 방법이 없다.

```dockerfile
FROM debian:bookworm-slim
RUN apt-get update -qq && apt-get -y -qq upgrade \
 && apt-get install -y -qq --no-install-recommends openssl curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*
```

이 방식은 급할 때만 쓴다. 업그레이드된 패키지 파일이 새 레이어에 쌓이고 base 레이어의 옛 파일은 그대로 남아서 이미지가 134MB에서 173MB로 커졌다. 빌드를 다시 돌릴 때마다 결과도 달라진다. base 이미지 태그가 갱신되기를 기다릴 수 있다면 기다리고, 기다릴 수 없는 CRITICAL만 `apt-get upgrade`로 막는다.

`fixed`가 없으면 `--ignore-unfixed` 게이트는 통과한다. 통과하는 것이 맞다. 고칠 방법이 없는 항목으로 빌드를 막으면 팀이 게이트를 끈다. 대신 이 항목들은 리포트에 남겨 두고, 재스캔에서 `fixed`로 바뀌는 순간 게이트에 걸리게 만든다.

재스캔 비용은 SBOM으로 줄일 수 있다. Syft로 만든 SBOM을 DB와 다시 대조하면 이미지를 다시 풀 필요가 없다. 그런데 SBOM을 만든 도구와 읽는 도구가 다르면 결과가 틀어진다.

| SBOM 생성 | 스캔 | 건수 | 시간 |
|---|---|---|---|
| (이미지 직접) | trivy image | 493 | |
| trivy (cyclonedx) | trivy sbom | 493 | |
| syft (cyclonedx) | trivy sbom | 77 | 0.4초 |
| syft (cyclonedx) | grype sbom | 477 | 1분 15초 |
| (이미지 직접) | grype | 477 | 2분 15초 |

Syft가 만든 SBOM을 `trivy sbom`에 넣으면 77건밖에 안 나온다. 원인은 소스 패키지 정보로 보인다. Trivy가 만든 SBOM의 `libc6` 컴포넌트에는 `aquasecurity:trivy:SrcName=glibc` 속성이 들어 있는데, Syft의 SBOM에서 이 정보는 purl의 `upstream=glibc` 수식자로만 들어 있다. Debian 트래커는 소스 패키지 이름으로 색인되므로 이 이름이 없으면 매칭이 줄어든다는 설명이 맞아떨어지지만, 속성을 직접 넣어 대조하는 실험까지는 하지 않았다. 확실한 것은 건수가 6분의 1로 줄었는데 종료 코드는 0이라는 점이다. SBOM 재스캔을 쓰려면 생성 도구와 스캔 도구를 한 쌍으로 고정한다. 시간 열은 이 환경의 Grype DB가 첫 실행에 7분 22초가 걸린 영향이 섞여 있어서 도구 간 속도 비교로 읽으면 안 된다.

## 결과를 읽는 순서

### severity는 어느 DB의 것인가

Trivy 결과의 severity는 하나가 아니다. DB마다 값이 다르고, Trivy는 우선순위에 따라 그중 하나를 고른다. `bash`의 `CVE-2022-3715`로 확인했다.

| 소스 | severity | CVSS v3 |
|---|---|---|
| NVD (최종 표시값) | HIGH | 7.8, `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Red Hat | MEDIUM | 6.6, `AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:L/A:H` |
| Ubuntu, Alma, Amazon, Oracle, Rocky | MEDIUM | |

벡터 두 개를 비교하면 같은 취약점을 NVD는 기밀성·무결성·가용성이 모두 High로, Red Hat은 기밀성·무결성이 Low로 평가했다. 그 차이가 HIGH와 MEDIUM으로 갈렸다. `debian:11`에서 HIGH 이상으로 나온 131건 중 120건이 이렇게 소스마다 severity가 달랐다. Trivy는 이 상황에서 `Using severities from other vendors for some vulnerabilities`라는 경고를 낸다. 배포판 트래커가 severity를 붙이지 않은 항목에 NVD 값을 가져다 쓴다는 뜻이다. 자세한 규칙은 [Trivy 문서](https://trivy.dev/docs/v0.77/guide/scanner/vulnerability)에 있다.

CVSS는 취약점의 일반적 성질을 점수로 만든 것이라서, 우리 서비스에서 이 패키지가 실행되는지, 공격자가 입력을 넣을 수 있는지는 반영하지 않는다. `bash`의 `AV:L`(로컬)은 컨테이너에 쉘 접근이 이미 있어야 한다는 뜻이다. 이 판단은 [알림 선별 문서](Dependency_Vulnerability_Triage.md)의 질문 순서를 따른다.

### fixed version과 --ignore-unfixed

`--ignore-unfixed`는 `fixed` 상태인 것만 남긴다. 건수가 얼마나 줄어드는지는 이미지에 따라 극단적이다.

| 이미지 | 전체 | --ignore-unfixed |
|---|---|---|
| debian:11 | 471 | 0 |
| python:3.9-slim | 594 | 396 |
| alpine:3.16 | 4 | 4 |

`debian:11`이 0건이 된 것을 "깨끗하다"로 읽으면 안 된다. 지원이 끝난 배포판이라 패치가 나오지 않으니 `fixed`가 존재할 수 없을 뿐이다. 이 상태에서 `--exit-code 1 --ignore-unfixed`는 항상 통과한다. 이런 이미지는 `--exit-on-eol`로 따로 걸러야 한다.

```bash
$ trivy image -q --scanners vuln --skip-db-update --exit-on-eol 7 alpine:3.16 >/dev/null 2>&1; echo "exit=$?"
exit=7
```

지원 종료 배포판이면 7로 끝나서 일반 실패(`--exit-code`)와 구분된다. 다만 EOL 데이터는 스캐너가 알고 있는 배포판 일정에 의존하므로, 사내에서 쓰는 base 이미지의 EOL 날짜는 별도로 관리하는 쪽이 안전하다.

### base 이미지와 앱 레이어

결과는 대상(Target)별로 나뉘어 나온다. `python:3.9-slim`은 `python:3.9-slim (debian 13.1)` 대상이 582건, `Python` 대상(site-packages)이 12건이었다. 앞쪽은 이미지 교체나 `apt` 업그레이드로 풀고, 뒤쪽은 `requirements.txt`나 lockfile을 고쳐 풀어야 한다. 담당 팀이 다르기도 해서 JSON 결과에서 `Type`별로 먼저 나눠 본다.

```bash
python3 - <<'EOF'
import json, collections
d = json.load(open("report.json"))
c = collections.Counter()
for r in d["Results"]:
    c[(r["Target"][:30], r.get("Type"))] += len(r.get("Vulnerabilities") or [])
for k, v in c.most_common():
    print(v, k)
EOF
```

### 멀티스테이지 빌드는 최종 이미지만 본다

멀티스테이지 빌드에서 빌더 이미지에 있던 패키지는 최종 이미지 tar에 들어가지 않는다. 그래서 최종 이미지만 스캔해도 된다. 같은 Go 앱의 빌더(`golang:1.22`)는 12,362건(debian 10,994건과 `gobinary` 여러 개), scratch 최종 이미지는 97건이었다. 빌더를 스캔하면 컴파일러와 `apt` 패키지가 만든 수만 건짜리 목록이 나오고 그 중 어느 것도 실행되는 파일이 아니다.

예외 두 가지가 있다. `COPY --from=build`로 가져온 파일은 최종 이미지의 일부라서 그 안에 든 의존성은 그대로 스캔된다(위 Go 바이너리 97건이 그렇다). 그리고 최종 스테이지에서 `RUN`으로 시크릿을 쓰면 이미지 히스토리에 남는다. 이건 시크릿 스캔 절에서 다룬다.

### 선별 흐름

위 항목을 순서대로 걸러내면 아래 판단 흐름이 된다. 팀에서 항목을 처리할 때 이 순서를 썼다.

```mermaid
flowchart TD
    A["스캔 결과 1건"] --> B{"fixed version 이 있나"}
    B -->|"없음 affected, will_not_fix"| C["리포트에만 남김<br/>base 교체 가능성 검토"]
    B -->|"있음"| D{"해당 패키지가 실행 경로에 있나"}
    D -->|"있음 또는 모름"| E["재빌드<br/>base 갱신, 의존성 올림"]
    D -->|"없음"| F["예외 등록<br/>사유와 만료일"]
    F --> G["만료일에 재평가"]
    G --> B
    C --> H["재스캔 때 fixed 로 바뀌었는지 확인"]
    H --> B
```

"실행 경로에 있나"는 스캐너가 알려주지 않는다. `libzstd1`이 압축 해제 입력을 받는 코드에서 쓰이는지, 베이스에 딸려 와서 아무도 호출하지 않는지는 앱을 아는 사람이 판단한다. 판단이 서지 않으면 재빌드 쪽으로 보낸다.

## 게이트와 예외

CRITICAL은 막고 HIGH는 리포트만 남기는 구성을 돌려봤다. 종료 코드를 직접 확인한 결과다.

```bash
# 1) 차단: CRITICAL 이면서 fixed 가 있는 것
trivy image -q --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 "$IMAGE"

# 2) 리포트: HIGH 이상 전부 (차단하지 않음)
trivy image -q --scanners vuln --severity HIGH,CRITICAL --format json -o report.json "$IMAGE"
```

| 이미지 | CRITICAL + ignore-unfixed | HIGH,CRITICAL 전체 | HIGH,CRITICAL + ignore-unfixed |
|---|---|---|---|
| bookworm-slim + openssl, curl | exit 0 | exit 1 | exit 1 |
| 같은 이미지 + apt-get upgrade | exit 0 | exit 1 | exit 0 |

CRITICAL은 이 이미지에 1건이 있었지만 `affected`라서 `--ignore-unfixed` 게이트는 둘 다 통과한다. HIGH까지 `fixed`만 막는 게이트는 업그레이드 전에는 걸리고(18건), 업그레이드 후에 풀렸다. 처음부터 HIGH를 막으면 팀이 알림을 무시하기 시작해서 CRITICAL만 차단하고 HIGH는 주간 리뷰로 돌리는 구성으로 시작했다. 이 구성은 [Docker 컨테이너 보안](Container_Security.md)의 CI 예시와 같은 방향이다.

### .trivyignore와 만료일

예외 등록은 `.trivyignore`의 `exp:` 구문이 가장 가볍다.

```text
# libzstd, 2026-12-31 까지
CVE-2026-124851 exp:2026-12-31
# 이미 만료된 예외
CVE-2025-6020 exp:2026-01-31
# 만료일 없는 영구 예외
CVE-2026-136270
```

`--ignorefile .trivyignore`로 돌렸을 때 `Total`이 18에서 15로 줄었다. 사라진 3건은 만료 전 예외 1건(libzstd1)과 영구 예외 1건이 가리키는 패키지(libzstd1 1건, libc-bin과 libc6 2건)다. 만료된 `CVE-2025-6020`은 다시 결과에 나타났다(`libpam-modules`). 그런데 만료가 지났다는 경고는 어디에도 나오지 않았다. `-q` 없이 돌린 로그에도 `Some vulnerabilities have been ignored/suppressed`라는 안내만 있었다. 예외가 조용히 풀려서 어느 날 갑자기 게이트가 실패하는 모양이 된다. 예외 파일은 만료일 몇 주 전에 알려주는 별도 점검이 있어야 한다.

사유를 남기려면 YAML 형식이 낫다.

```yaml
# ignore2.yaml
vulnerabilities:
  - id: CVE-2026-124851
    statement: "zstd 는 서버에서 압축 해제 입력을 받지 않는다. 베이스 갱신 때 같이 제거"
    expired_at: 2026-12-31
  - id: CVE-2025-6020
    expired_at: 2026-01-31
```

`--show-suppressed`를 주면 예외로 숨긴 항목이 `Statement`, `Source`와 함께 나온다.

```text
Suppressed Vulnerabilities (Total: 1)
│ Library  │ Vulnerability   │ Severity │ Status  │ Statement                         │ Source       │
│ libzstd1 │ CVE-2026-124851 │ HIGH     │ ignored │ zstd 는 서버에서 압축 해제 입력을 …  │ ignore2.yaml │
```

이 YAML에서 걸린 함정이 하나 있다. 처음에는 `paths: ["usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4"]`를 넣어 파일 하나로 범위를 좁혔는데 예외가 적용되지 않았다(`Total` 18 그대로). `paths`를 빼자 17로 줄었다. OS 패키지 항목에는 `paths`가 매칭되지 않는 것으로 보이며, 오류도 경고도 없다. 예외를 넣은 뒤에는 `Total`이 실제로 줄었는지를 한 번 확인한다.

### digest 고정과 재스캔

`alpine@sha256:452e...`처럼 digest로 지정해 스캔하면 `alpine:3.16` 태그와 같은 4건이 나왔다. `docker save`한 tar를 `--input`으로 넘겨도 4건으로 같다. CI에서 데몬 없이 스캔할 때 후자를 쓴다.

digest 고정은 두 가지 효과가 있다. 스캔한 것과 배포한 것이 같은 바이트라는 보장이 생기고, 태그가 덮어씌워져도 결과가 바뀌지 않는다. 한 번 통과한 digest가 계속 안전하다는 보장은 아니다. DB가 바뀌면 같은 digest의 결과도 바뀌므로 배포 후 재스캔은 digest 목록을 대상으로 돌려야 한다.

base 이미지를 digest로 고정하면 반대 문제가 생긴다. 보안 패치가 들어간 새 base가 나와도 Dockerfile이 가리키는 digest는 그대로라서 패치가 자동으로 들어오지 않는다. 우리 팀은 Renovate가 base digest 갱신 PR을 주 1회 올리게 하고, CRITICAL `fixed`가 새로 생긴 경우에만 주중에 수동으로 당긴다. 이 갱신 도구의 운영은 [공급망 공격 방어](Supply_Chain_Security.md)의 Renovate/Dependabot 절에 있다.

## 폐쇄망과 DB 다운로드

DB 다운로드가 막히면 스캔이 실패하거나(첫 실행), 오래된 DB로 조용히 돌아간다(이후 실행). 둘 다 겪었다. [컨테이너 레지스트리](../DevOps/Container_Registry/Container_Registry.md)의 Harbor 절에서도 폐쇄망의 스캔 결과가 비거나 오래된 상태로 남는 문제를 언급한다.

외부망에서 받아 폐쇄망 캐시 디렉터리에 푸는 흐름이다.

```mermaid
flowchart LR
    subgraph EXT["외부망"]
        P1["oras pull trivy-db:2<br/>db.tar.gz"]
        P2["oras pull trivy-java-db:1<br/>javadb.tar.gz"]
    end
    EXT --> MEDIA["내부 레지스트리 또는 반입 매체"]
    subgraph INT["폐쇄망"]
        X1["cache/db 에 풀기<br/>trivy.db, metadata.json"]
        X2["cache/java-db 에 풀기<br/>trivy-java.db, metadata.json"]
        RUN["trivy image<br/>--skip-db-update<br/>--skip-java-db-update"]
    end
    MEDIA --> X1
    MEDIA --> X2
    X1 --> RUN
    X2 --> RUN
```

`oras`로 받으면 파일이 그대로 떨어진다. 취약점 DB는 11.8초에 `db.tar.gz` 156,042,037바이트였고 안에 `trivy.db`와 `metadata.json` 둘이 있다. Java DB는 45초에 `javadb.tar.gz` 1,016,980,157바이트이고 안은 `trivy-java.db`와 `metadata.json`이다.

```bash
oras pull mirror.gcr.io/aquasec/trivy-db:2          # db.tar.gz
oras pull mirror.gcr.io/aquasec/trivy-java-db:1     # javadb.tar.gz

mkdir -p "$TRIVY_CACHE_DIR/db" "$TRIVY_CACHE_DIR/java-db"
tar -xzf db.tar.gz     -C "$TRIVY_CACHE_DIR/db"
tar -xzf javadb.tar.gz -C "$TRIVY_CACHE_DIR/java-db"

trivy image --skip-db-update --skip-java-db-update --scanners vuln "$IMAGE"
```

실패하는 두 경우의 출력도 남긴다. 캐시가 비어 있는데 `--skip-db-update`를 주면 바로 죽는다.

```text
ERROR [vulndb] The first run cannot skip downloading DB
FATAL Fatal error  run error: init error: DB error: database error: --skip-db-update cannot be specified on the first run
```

더 걸리기 쉬운 쪽은 Java DB다. `--skip-db-update`만 주고 jar가 든 이미지를 스캔하면 Trivy가 Java DB 970 MiB를 내려받으려 한다. 폐쇄망이면 여기서 멈춘다. `--skip-java-db-update`를 같이 줘도 `java-db/`가 비어 있으면 `The first run cannot skip downloading Java DB`로 죽는다. 반대로 `java-db/`를 채워 두면 같은 jar 이미지가 0.3초에 끝났다(log4j `CVE-2021-44228` 2건).

내부 레지스트리에 미러를 두는 방법도 돌려봤다. 로컬 레지스트리(`registry:2`, 5001번)에 `oras copy`로 옮기고 `--db-repository`를 그쪽으로 돌렸다.

```bash
oras copy mirror.gcr.io/aquasec/trivy-db:2 localhost:5001/trivy-db:2 --to-plain-http   # 9.1초
trivy image --scanners vuln --db-repository localhost:5001/trivy-db:2 alpine:3.16
# INFO [vulndb] Downloading artifact...  repo="localhost:5001/trivy-db:2"            # 38.1초
```

호스트가 틀렸을 때는 이렇게 죽는다.

```text
$ trivy image --db-repository registry.invalid/trivy-db:2 alpine:3.16
FATAL Fatal error  run error: init error: DB error: failed to download vulnerability DB: OCI artifact error: failed to download vulnerability DB: failed to download artifact from registry.invalid/trivy-db:2 ...
```

다운로드 한도 문제는 이 환경에서 재현하지 못했다. 한도에 걸렸을 때의 로그를 지어내서 싣지는 않는다. 확인된 것은 기본값이 `mirror.gcr.io`, `ghcr.io` 순서의 목록이라는 점이고(`--db-repository` 도움말), 러너 여러 대가 같은 출구 IP로 매 빌드 DB를 받는 구조라면 내부 레지스트리에 미러를 두고 `--db-repository`를 그쪽으로 돌리는 것이 안전하다. CI 러너마다 캐시 디렉터리를 보존하면 DB(1.9GB)와 Java DB(1.5GB)를 합쳐 3.4GB를 캐시해야 하므로 캐시 크기 제한도 같이 본다.

폐쇄망에서 하나 더 조심할 것이 있다. `--image-src`의 기본값은 `docker,containerd,podman,remote` 순서다. 로컬에 이미지가 없으면 Trivy가 `remote`로 넘어가 레지스트리에서 직접 받아 스캔한다. `alpine:3.16`을 로컬에 두지 않은 상태에서도 스캔이 성공했다. 폐쇄망에서 외부 레지스트리 접근 시도가 로그에 남는 것이 문제라면 `--image-src docker`로 막는다.

## 느리거나 끊기는 스캔

817MB짜리 `mysql:8.0-debian`으로 시간을 쟀다. 스캔 캐시(`trivy clean --scan-cache`)를 지운 뒤 첫 실행과 곧바로 두 번째 실행의 차이다.

| 명령 | 첫 실행 | 두 번째 |
|---|---|---|
| `trivy image` (기본, vuln+secret) | 43.3초 | 1.4초 |
| `trivy image --scanners vuln` | 37.0초 | 1.5초 |
| `trivy image --scanners vuln --parallel 1` | 37.3초 | |
| `docker save` 만 (같은 이미지) | 24.4초 | |

시크릿 스캔을 끄면 6초 정도 줄었다. 로그도 `If your scanning is slow, please try '--scanners vuln'`라고 안내한다. `--parallel 1`로 줄여도 시간이 같았고, 전체 37초 중 24초가 데몬에서 이미지를 꺼내는 시간이었다. 스캐너 설정을 만지기 전에 `docker save` 시간부터 재는 편이 맞다. 두 번째 실행이 1.4초로 떨어지는 것은 레이어별 분석 결과가 캐시되기 때문이다. CI에서 러너를 매번 새로 띄우면 이 캐시를 못 쓰므로 캐시 디렉터리를 복원하는 단계가 있어야 한다.

대용량 이미지에서 타임아웃이 나면 이렇게 보인다.

```text
$ trivy image --timeout 3s --scanners vuln mysql:8.0-debian ; echo "exit=$?"
WARN  Provide a higher timeout value, see https://trivy.dev/docs/v0.77/guide/references/troubleshooting#timeout
FATAL Fatal error  run error: image scan error: scan error: scan failed: failed analysis: analyze error: pipeline error: failed to analyze layer (sha256:0da811fd...
exit=1
```

타임아웃도 종료 코드 1이다. 취약점이 있어서 실패한 것과 구분이 안 되므로, 게이트 스크립트에서 `--exit-code`를 취약점 판정에만 쓰고 싶으면 `--exit-code 10` 같은 별도 값을 주는 방법이 있다. 이 값은 이 문서에서 돌려보지 않았다.

## 결과가 비어 있을 때

빈 결과가 깨끗하다는 뜻이 아닌 경우가 세 번 나왔다. 앞에서 본 `busybox:1.35`(패키지 DB 없음), `app.dat`로 이름을 바꾼 jar, 그리고 scratch에 Go 바이너리만 넣은 이미지(이쪽은 `gobinary` 대상만 나오고 OS 대상이 없다)다. `gcr.io/distroless/static-debian12`는 또 다르다. Trivy는 `debian 12.15`로 인식하고 패키지 5개를 읽어서 UNKNOWN 4건을 냈고, Grype는 `No vulnerabilities found`였다. distroless는 `/var/lib/dpkg/status.d/`에 패키지별 파일을 따로 두는 구조인데, 두 도구가 이것을 읽는 것은 확인됐지만 건수가 갈린 규칙까지는 확인하지 못했다.

Trivy 출력의 범례가 이 구분을 해 준다.

```text
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)
```

`-`는 스캔하지 못한 것이고 `0`이 깨끗한 것이다. 사람이 읽을 때는 보이는데 CI에서는 둘 다 종료 코드 0이다. 그래서 JSON 결과에서 OS도 결과 대상도 없으면 실패시키는 가드를 게이트 앞에 둔다.

```python
import json, sys
d = json.load(open(sys.argv[1]))
if not (d.get("Metadata") or {}).get("OS") and not d.get("Results"):
    print("스캔 대상 패키지를 하나도 읽지 못했다:", d.get("ArtifactName"))
    sys.exit(2)
```

`busybox:1.35`에서는 종료 코드 2로 막히고 `alpine:3.16`은 0으로 통과했다. 이미지를 의도적으로 scratch나 busybox로 만드는 팀이라면 이 가드가 대신 막아 주는 것은 없다. 그 이미지는 다른 방식(SBOM 직접 작성, 바이너리 버전 기록)으로 관리해야 한다.

## 시크릿·설정 오류 스캔은 별개다

`trivy image`의 기본 스캐너는 `vuln`과 `secret`이다. 셋은 읽는 대상이 다르다.

| 스캐너 | 읽는 것 | 출력 대상(Target) |
|---|---|---|
| vuln | 패키지 목록과 버전 | OS 이름, 언어 패키지 파일 |
| secret | 이미지 파일 내용과 이미지 히스토리 | 파일 경로, 이미지 이름(`text`) |
| misconfig | Dockerfile, IaC 파일 | 파일 이름 |

시크릿을 일부러 넣은 이미지로 확인했다. AWS 공식 문서의 예제 키(`AKIAIOSFODNN7EXAMPLE`)는 탐지되지 않았다. 무작위로 보이게 만든 가짜 키로 바꾸자 CRITICAL 2건이 나왔다.

```text
$ trivy image --scanners secret,misconfig t-sec
│ t-sec (alpine 3.20.10) │ alpine │    -    │         -         │
│ /root/.env             │  text  │    2    │         -         │
│ t-sec                  │  text  │    2    │         -         │

CRITICAL: AWS (aws-access-key-id)
 /root/.env:1 (offset: 18 bytes) (added by 'RUN /bin/sh -c echo "AWS_ACCESS_KEY_ID=A')
   1 [ AWS_ACCESS_KEY_ID=********************
   2   GITHUB_TOKEN=****************************************
```

같은 시크릿이 두 번 잡혔다. 한 번은 `/root/.env` 파일이고 한 번은 이미지 히스토리의 `RUN` 줄이다. 파일을 지워도 히스토리에는 남는다는 뜻이다. 최종 스테이지에서 `RUN echo $TOKEN > .env && ... && rm .env`로 지웠다고 안심하는 경우가 있는데 이 결과가 그 반례다. 시크릿은 빌드 시점 마운트(`RUN --mount=type=secret`)로 다루고, 이미 이미지에 들어갔다면 이미지를 지우는 것과 키를 폐기하는 것을 같이 한다. 키 폐기 절차는 [시크릿 관리](Secrets_Management.md)와 [저장소에 커밋된 시크릿 대응](Git_Hub_Secret_Leak_Response.md)에 있다.
설정 오류는 이미지 스캔보다 Dockerfile을 직접 스캔하는 편이 결과가 잘 나왔다. 같은 이미지의 `trivy image --scanners misconfig`는 `-`(미스캔)만 냈고, Dockerfile에 `trivy config`를 돌렸을 때는 27개 검사 중 2건이 실패로 나왔다.

```text
$ trivy config Dockerfile
Tests: 27 (SUCCESSES: 25, FAILURES: 2)
DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user as argument
DS-0026 (LOW): Add HEALTHCHECK instruction in your Dockerfile
```

취약점 스캔이 통과해도 root로 도는 이미지는 그대로 올라간다. `DS-0002`를 게이트에 넣고 싶으면 `trivy config`를 CI의 별도 단계로 두는 것이 낫다. 런타임에서 root나 capability를 어떻게 제한하는지는 [Docker 컨테이너 보안](Container_Security.md)에서 다룬다.

## 이 문서에서 확인하지 못한 것

Snyk은 계정이 필요해서 돌리지 않았다. Trivy와 같은 이유로 건수가 갈릴 가능성이 높지만 이 문서에 수치를 적지 않는다. Rust 바이너리와 빌드 정보를 지운 Go 바이너리도 실험하지 않았다. ghcr나 mirror.gcr.io의 다운로드 한도에 실제로 걸린 상황은 재현하지 못했다. admission 컨트롤러가 스캔 결과를 조회하는 구성은 구현 방식이 제품마다 달라서 직접 띄우지 않았고 타임아웃 값만 쿠버네티스 문서 기준으로 적었다.

## 관련 문서

- [Docker 컨테이너 보안](Container_Security.md): Trivy·Snyk·Syft+Grype 설치와 CI(GitHub Actions, GitLab) 연동 예시
- [의존성 취약점 알림 선별과 VEX](Dependency_Vulnerability_Triage.md): 스캔 결과를 도달 가능성으로 걸러내고 VEX로 기록하는 방법
- [컨테이너 레지스트리](../DevOps/Container_Registry/Container_Registry.md): Harbor의 push 시 스캔, 배포 차단 임계치, 폐쇄망 DB
- [ECR](../Cloud/AWS/Containers/ECR.md): `scanOnPush`와 Basic·Enhanced 스캔
- [공급망 공격 방어](Supply_Chain_Security.md): SBOM, 서명, Renovate/Dependabot 운영
