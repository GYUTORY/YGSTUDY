---
title: 파일 권한 심화 — ACL·Capabilities
tags: [linux, security, docker, devops]
updated: 2026-12-28
---

# 파일 권한 심화 — ACL·Capabilities

## 개요

chmod/chown 기초만으로는 실제 운영에서 마주치는 권한 문제를 다 풀 수 없다. 특정 한 사람에게만 쓰기를 주고 싶을 때, 스크립트에 SetUID를 걸었는데 무시될 때, nginx가 80번 포트를 바인딩 못 할 때, 로그 파일이 갑자기 수정 불가가 될 때, 컨테이너가 mount를 못 할 때 — 이런 상황은 모두 기본 rwx 3비트 바깥 세계의 이야기다. 여기서는 ACL, Special Permissions의 내부 동작, Linux Capabilities, 확장 속성(xattr/chattr)을 실제로 디버깅할 수 있는 수준까지 다룬다.

rwx 9비트는 1970년대 Unix의 유산이다. 지금의 Linux는 그 위에 최소 네 개의 레이어가 얹혀 있다. ACL은 사용자/그룹을 더 세밀하게 나누고, Special Permissions는 프로세스의 UID/GID 전환을 다루고, Capabilities는 root 권한을 40여 개로 쪼개고, xattr은 파일 단위의 추가 메타데이터를 저장한다. 어떤 레이어에서 문제가 터졌는지 구분하는 것부터 시작해야 한다.

## ACL 심화 - mask, default ACL, chmod 충돌

아래 ACL 출력은 Ubuntu 22.04(커널 5.15, ext4, acl 2.3.1)에서 실행한 결과다. 경로만 읽기 쉽게 바꿨다.

### 커널이 ACL 항목을 고르는 순서

ACL은 걸린 권한을 전부 합산하는 구조가 아니다. 커널은 소유자, 명명된 사용자, 그룹, other 순으로 내려가다가 처음 맞는 단계에서 판정을 끝낸다. 아래 그림에서 mask를 거치는 경로와 안 거치는 경로를 구분해서 보면 된다.

```mermaid
flowchart TD
    A["접근 요청 (r, w, x)"] --> B{"파일 소유자인가"}
    B -->|예| B1["user:: 항목만 본다<br/>mask 적용 안 함"]
    B -->|아니오| C{"user:이름: 항목이 있는가"}
    C -->|예| C1["그 항목과 mask를 AND<br/>그룹 권한은 합치지 않음"]
    C -->|아니오| D{"소유 그룹이나 group:이름:<br/>항목 중 맞는 게 있는가"}
    D -->|예| D1{"요청한 권한을 한 항목이<br/>전부 담고 있는가"}
    D1 -->|예| D2["그 항목과 mask를 AND"]
    D1 -->|아니오| X["거부<br/>other로 내려가지 않음"]
    D -->|아니오| E["other:: 항목<br/>mask 적용 안 함"]
```

명명된 사용자 항목이 그룹보다 먼저라서, 권한을 더 주려고 건 ACL이 오히려 권한을 줄이기도 한다. john은 developers 그룹 소속이고 그룹에는 rw가 있다.

```bash
$ getfacl report.txt
# file: report.txt
# owner: alice
# group: developers
user::rw-
user:john:r--
group::rw-
mask::rw-
other::---

# john으로 실행
$ cat report.txt
secret
$ echo x >> report.txt
bash: report.txt: Permission denied
```

`user:john:r--`가 먼저 맞았으니 그룹의 `w`는 보지 않는다. 같은 그룹의 bob은 정상적으로 쓴다.

그룹끼리도 권한을 더하지 않는다. 소유 그룹에 `r--`, `group:ops`에 `-w-`를 주고 두 그룹에 모두 속한 john으로 열어 보면 `O_RDONLY`와 `O_WRONLY`는 각각 성공하고 `O_RDWR`는 EACCES로 실패한다. `rw`를 한 번에 담은 항목이 없어서다.

소유자도 예외가 아니다. `user::---`인 파일에 `user:alice:rw-`를 추가해도 소유자 alice는 여전히 못 읽는다. 첫 단계에서 판정이 끝난다.

단, root처럼 `CAP_DAC_OVERRIDE`를 가진 프로세스는 거부 판정이 나와도 읽기·쓰기가 통과한다. ACL 테스트를 root 셸에서 하면 전부 성공하니 반드시 해당 계정으로 확인한다.

### ACL mask의 역할

`getfacl` 결과에 나오는 `mask` 항목은 장식이 아니다. 명명된 사용자, 소유 그룹, 명명된 그룹 권한의 상한선이다. 소유자와 other에는 적용되지 않는다. mask가 `r--`이면 `u:john:rwx`로 권한을 줘도 john은 읽기만 가능하다.

mask는 `setfacl -m`을 실행할 때마다 다시 계산된다. 그래서 막 권한을 준 직후에는 줄어든 상태가 나오지 않는다.

```bash
$ setfacl -m u:john:rwx file.txt
$ getfacl file.txt
# file: file.txt
# owner: alice
# group: alice
user::rw-
user:john:rwx
group::r--
mask::rwx
other::r--
```

mask가 줄어드는 건 그 뒤에 누군가 chmod로 그룹 비트를 건드렸을 때다.

```bash
$ chmod g-x file.txt
$ getfacl file.txt
# file: file.txt
# owner: alice
# group: alice
user::rw-
user:john:rwx	#effective:rw-
group::r--
mask::rw-
other::r--
```

ACL 항목은 `rwx` 그대로인데 `#effective:rw-`가 실제 권한이다. "분명 rwx 줬는데 왜 x가 안 먹냐"는 문의가 오면 이 줄부터 본다.

mask 재계산을 끄는 `-n` 옵션을 써도 같은 상태가 된다. ACL이 없던 0644 파일에 `setfacl -n -m u:john:rwx`를 실행하면 mask가 기존 그룹 비트인 `r--`로 만들어지고, john의 effective는 `r--`가 된다. 반대로 mask를 일부러 좁혀 둔 파일에 `-n` 없이 항목을 추가하면 mask가 다시 넓어진다. 막아 둔 다른 사용자의 권한까지 같이 살아난다.

### chmod와 ACL의 충돌

POSIX ACL이 설정된 파일에서 chmod의 그룹 자리는 소유 그룹 항목이 아니라 **mask**를 바꾼다. `ls -l`의 그룹 비트도 mask 값이다.

```bash
$ setfacl -m u:john:rwx file.txt
$ ls -l file.txt
-rw-rwxr--+ 1 alice alice 0 Dec 28 16:12 file.txt

$ chmod 640 file.txt
$ getfacl file.txt
# file: file.txt
# owner: alice
# group: alice
user::rw-
user:john:rwx	#effective:r--
group::r--
mask::r--
other::---
```

`chmod 640` 한 번에 john의 rwx가 `r--`로 줄었다. ACL을 건 파일은 배포 스크립트의 `chmod -R` 대상에서 빼고, 이미 망가졌으면 `setfacl -m m::rwx file.txt`로 mask를 되돌린다.

mask를 `---`로 만들면 더 곤란한 일이 생긴다. 특정 사용자를 차단하려고 `user:john:---`를 걸어 둔 파일이다.

```bash
$ setfacl -m u:john:- notice.txt     # 0644 파일에서 john만 차단
# john으로 실행
$ cat notice.txt
cat: notice.txt: Permission denied

$ chmod g= notice.txt                # 소유자가 그룹 비트를 0으로
# john으로 실행
$ cat notice.txt
s
```

차단했던 john이 읽는다. 리눅스는 그룹 비트(ACL 파일에서는 mask)가 전부 0이면 ACL 평가를 건너뛰고 일반 모드 비트로 판정한다. john은 소유자도 소유 그룹도 아니니 other의 `r--`가 적용됐다. ACL로 사람을 차단했으면 other 권한도 같이 빼 둬야 한다.

`ls -l`에서 모드 끝의 `+`가 "이 파일에 ACL이 있다"는 표시다. `+`가 보이면 그룹 비트를 그대로 믿지 말고 `getfacl`로 확인한다.

### default ACL과 상속

디렉토리에 default ACL을 설정하면 그 아래 새로 생기는 파일과 디렉토리가 ACL을 물려받는다. 참조가 아니라 생성 시점의 복사다. 부모의 default ACL을 나중에 바꿔도 이미 있는 자식은 그대로다.

파일과 하위 디렉토리가 받는 것이 다르고, umask가 끼어드는 자리도 부모에 default ACL이 있느냐로 갈린다.

```mermaid
flowchart TD
    A["프로세스가 생성 모드를 넘김<br/>touch 0666, mkdir 0777"] --> B{"부모에 default ACL이 있는가"}
    B -->|없음| C["모드에서 umask 비트를 뺌<br/>ACL 없는 일반 파일이 됨"]
    B -->|있음| D["umask 무시<br/>default ACL을 access ACL로 복사"]
    D --> E["생성 모드와 AND<br/>user::, mask, other:: 항목이 대상"]
    E --> F{"무엇을 만들었나"}
    F -->|파일| G["access ACL만 가짐"]
    F -->|디렉토리| H["access ACL에 더해<br/>default ACL도 그대로 복사"]
    H --> I["다음 하위 항목도 같은 과정 반복"]
```

```bash
$ setfacl -d -m u:deploy:rwx /srv/app
$ getfacl /srv/app
# file: srv/app
# owner: alice
# group: alice
user::rwx
group::r-x
other::r-x
default:user::rwx
default:user:deploy:rwx
default:group::r-x
default:mask::rwx
default:other::r-x

$ touch /srv/app/new_file
$ getfacl /srv/app/new_file
# file: srv/app/new_file
# owner: alice
# group: alice
user::rw-
user:deploy:rwx	#effective:rw-
group::r-x	#effective:r--
mask::rw-
other::r--
```

`group::r-x`는 default ACL에서 그대로 복사됐고, 실행 비트는 mask에서 빠졌다. 원인은 umask가 아니라 touch가 넘긴 생성 모드 `0666`이다. 이 모드의 그룹 자리 `rw-`가 `mask::rwx`와 AND되어 `mask::rw-`가 됐다.

umask를 002, 022, 077로 바꿔 가며 같은 명령을 돌려도 세 결과가 똑같다. default ACL이 있으면 커널이 umask를 적용하지 않는다. 배포 계정의 umask를 002로 바꿔도 실행 비트는 돌아오지 않는다.

생성 모드에 `x`가 들어 있으면 결과가 달라진다. umask 077에서 `open(..., O_CREAT, 0777)`로 만든 파일은 `mask::rwx`가 되어 deploy가 rwx를 온전히 쓴다. `mkdir`도 0777을 넘기므로 하위 디렉토리에서는 이 문제가 안 보인다.

실행 비트가 필요한 파일은 만든 뒤에 붙인다. `chmod g+x`로 mask를 넓히거나 `setfacl -m u:deploy:rwx`를 다시 실행한다. 파일을 놓는 도구에 따라서도 결과가 갈린다.

| 0755 또는 0644 파일을 놓는 방법 | default ACL이 있는 디렉토리에서의 결과 |
|---|---|
| `cp` | 상속됨. mask는 원본 모드의 그룹 비트로 줄어듦(0755면 `r-x`) |
| `rsync -a` | 상속됨. 0644 원본이면 mask는 `r--` |
| `install -m 755` | 상속된 ACL이 사라짐 |
| `mv` (같은 파일시스템) | 상속 안 됨. inode를 옮길 뿐 새로 만들지 않음 |
| `cp -p` | 상속 안 됨. 원본의 권한을 그대로 복제 |

디렉토리 자신의 접근 권한에 default ACL이 관여하지 않는다는 점도 자주 놓친다. 위 `/srv/app`에서 deploy는 default 항목에만 있고 access 항목에는 없다. 그래서 deploy는 이 디렉토리에 파일을 만들지 못한다. access와 default를 둘 다 건다.

```bash
$ setfacl -m u:deploy:rwx /srv/app
$ setfacl -d -m u:deploy:rwx /srv/app
```

default ACL만 제거하려면 `setfacl -k`, access ACL까지 지우려면 `-b`다.

### 상위 디렉토리의 x 권한

파일에 ACL을 정확히 걸었는데 `Permission denied`가 나면 경로 중간을 의심한다. 파일을 열려면 루트부터 모든 상위 디렉토리에 `x`가 있어야 한다.

```bash
$ setfacl -m u:deploy:r /srv/app/config.yml
# deploy로 실행
$ cat /srv/app/config.yml
cat: /srv/app/config.yml: Permission denied

$ namei -l /srv/app/config.yml
f: /srv/app/config.yml
drwxr-xr-x root  root  /
drwxr-x--- alice alice srv
drwxr-xr-x alice alice app
-rw-r--r-- alice alice config.yml
```

`srv`의 other가 `---`라 deploy가 통과하지 못한다. 커널은 경로를 왼쪽부터 확인하다가 여기서 멈추고, 파일에 걸어 둔 ACL까지는 가지도 않는다.

```mermaid
flowchart LR
    A["/<br/>x 있음"] --> B["srv<br/>deploy에게 x 없음"]
    B -->|"x를 준 뒤"| C["app<br/>x 있음"]
    C --> D["config.yml<br/>user:deploy:r-- 평가"]
    B -->|"x가 없으면"| E["EACCES"]
```

필요한 건 `x`뿐이니 그것만 준다.

```bash
$ setfacl -m u:deploy:x /srv
# deploy로 실행
$ cat /srv/app/config.yml
c
$ ls /srv
ls: cannot open directory '/srv': Permission denied
```

경로는 통과하고 목록은 안 보인다. `namei -l`은 ACL을 표시하지 않고 `+`도 붙이지 않는다. `x`를 준 뒤에도 `srv` 줄은 `drwxr-x---`로 똑같이 나오니, 의심 가는 디렉토리는 `getfacl`로 다시 본다.

### setfacl -R과 대문자 X

기존 트리에 ACL을 한꺼번에 걸 때 `rwx`를 쓰면 설정 파일까지 실행 가능해진다. 대문자 `X`는 디렉토리이거나 이미 누군가에게 실행 권한이 있는 파일에만 `x`를 준다.

```bash
$ setfacl -R -m u:deploy:rX release/
$ getfacl release/a.conf release/bin/run.sh
# file: release/a.conf
# owner: root
# group: root
user::rw-
user:deploy:r--
group::r--
mask::r--
other::r--

# file: release/bin/run.sh
# owner: root
# group: root
user::rwx
user:deploy:r-x
group::r-x
mask::r-x
other::r-x
```

이미 `rwx`로 잘못 건 트리는 `rX`를 다시 걸어도 낫지 않는다. `a.conf`에 deploy의 `x`가 남아 있어 `X`가 실행 파일로 판단하고, 결과가 `user:deploy:r-x`로 나온다. `setfacl -R -b`로 지우고 다시 걸거나 파일과 디렉토리를 나눠 처리한다.

```bash
$ find release -type f -name '*.conf' -exec setfacl -m u:deploy:r {} +
```

`-R -m`은 이미 있는 항목에만 적용된다. 앞으로 생길 파일은 default ACL을 따로 걸어야 한다.

### ACL 백업과 복원

`setfacl -R`은 되돌리기가 없다. 실행 전에 덤프를 떠 둔다.

```bash
$ cd /srv/app
$ getfacl -R . > /root/app.acl

# 되돌릴 때 - 같은 디렉토리에서 실행
$ cd /srv/app
$ setfacl --restore=/root/app.acl
```

덤프에는 상대 경로가 들어간다. 절대 경로를 넘겨도 `getfacl`이 앞의 `/`를 떼므로 복원은 `/`에서 실행해야 맞는다. `-p`를 주면 절대 경로가 유지된다.

일반 모드 비트도 같이 복원된다. 덤프 뒤에 `setfacl -R -b`와 `chmod 600`을 실행한 트리를 복원하고 `getfacl -R`을 다시 떠서 비교하면 차이가 없다. 덤프에 없던 새 파일은 건드리지 않고, 그사이 지워진 파일은 `No such file or directory`를 내며 종료 코드 1이 된다. 나머지 파일은 복원된다.

### rsync와 tar로 옮길 때

`rsync -a`와 옵션 없는 tar는 ACL을 버린다. 에러도 경고도 없다. ACL이 걸린 트리를 옮겨 보고 `ls -l`의 `+`가 남는지로 확인했다.

| 명령 | ACL | file capability |
|---|---|---|
| `cp` | 버림 | 버림 |
| `cp -p` | 보존 | 버림 |
| `cp -a` | 보존 | 보존 |
| `rsync -a` | 버림 | 버림 |
| `rsync -aA` | 보존 | 버림 |
| `rsync -aX` | 버림 | 보존 |
| `tar --acls` | 보존 | 버림 |
| `tar --xattrs --xattrs-include='*'` | 보존 | 보존 |

capability 열은 root로 실행한 결과다. 둘 다 필요하면 `rsync -aAX`를 쓴다. tar는 만들 때와 풀 때 모두 옵션을 줘야 한다. `--acls`로 묶은 아카이브라도 그냥 `tar xf`로 풀면 ACL이 빠진다.

```bash
$ rsync -aAX /srv/app/ backup:/srv/app/

$ tar --acls -cf app.tar app
$ tar --acls -xf app.tar -C /restore

# 아카이브 안에 ACL이 들어 있는지 확인
$ tar --acls -tvvf app.tar
drwxr-xr-x+ root/root         0 2026-12-28 16:12 app/
  a: user::rwx,user:deploy:r-x,group::r-x,mask::r-x,other::r-x
```

### ACL이 먹히는지 확인

ACL은 파일시스템이 지원해야 한다. ext4는 슈퍼블록의 기본 마운트 옵션에서 확인한다.

```bash
$ findmnt -no OPTIONS /
rw,relatime,errors=remount-ro,stripe=32667

$ tune2fs -l /dev/mapper/ubuntu--vg-root | grep "Default mount options"
Default mount options:    user_xattr acl
```

기본값으로 켜진 `acl`은 마운트 옵션 목록에 안 나온다. 목록에 없다고 꺼진 게 아니다. `noacl`이 보이면 그때 `/etc/fstab`을 고친다. 오래된 배포판에서 기본값이 빠진 볼륨은 `acl`을 명시해야 한다.

### NFSv4 ACL은 다른 모델이다

NFSv4 ACL은 POSIX ACL과 이름만 비슷하고 판정 방식이 다르다. 호환되는 형식이 아니라서 서로 옮기려면 변환이 필요하다.

| | POSIX ACL | NFSv4 ACL |
|---|---|---|
| 항목 종류 | 허용만 | ALLOW와 DENY |
| 판정 | 정해진 단계에서 맞는 항목 선택 | 목록 순서대로 읽으며 요청 비트가 모두 정해질 때까지 진행 |
| 권한 단위 | r, w, x | 읽기, 추가, 삭제, ACL 변경, 소유자 변경 등으로 세분 |
| 상한 | mask | mask 없음 |
| 상속 | 디렉토리의 default ACL | 항목마다 붙는 상속 플래그 |
| 주체 표기 | 로컬 uid, gid | `user@domain`, `OWNER@`, `GROUP@`, `EVERYONE@` |
| 도구 | `getfacl`, `setfacl` | `nfs4_getfacl`, `nfs4_setfacl` |

NFSv4는 순서가 의미를 갖는다. 같은 DENY 항목도 ALLOW 뒤에 있으면 이미 허용된 비트를 막지 못한다. 반대로 여러 항목의 ALLOW는 누적되므로, 앞의 ops 예제처럼 `r`과 `w`가 다른 그룹 항목에 흩어져 있어도 `O_RDWR`가 허용된다.

서버가 리눅스 커널 NFS 서버이고 실제 저장소가 ext4나 xfs면 NFSv4 ACL은 POSIX ACL로 변환되어 저장된다. POSIX 쪽에 없는 DENY나 세부 권한은 변환 중에 바뀌거나 거절된다. 설정한 뒤에는 `nfs4_getfacl`로 되읽고, 서버에서도 `getfacl`로 결과를 본다. NFSv3에서 POSIX ACL을 쓰던 경로를 v4로 다시 마운트했다면 클라이언트의 `setfacl` 스크립트부터 점검한다.

## Special Permissions의 실제 동작

### SetUID가 스크립트에서 무시되는 이유

기초 문서에서 "SetUID를 걸면 파일 소유자 권한으로 실행된다"고 설명하지만, 이 규칙은 **바이너리에만 적용**된다. 스크립트(#!로 시작하는 파일)에는 SetUID가 무시된다.

```bash
$ cat /tmp/whoami.sh
#!/bin/bash
whoami
id

$ sudo chown root:root /tmp/whoami.sh
$ sudo chmod 4755 /tmp/whoami.sh
$ ls -l /tmp/whoami.sh
-rwsr-xr-x 1 root root 27 Apr 23 10:15 /tmp/whoami.sh

$ ./whoami.sh
alice
uid=1000(alice) gid=1000(alice) ...
```

분명 `s` 비트가 걸려 있는데 root로 실행되지 않는다. 이건 버그가 아니라 의도된 보안 정책이다. 리눅스 커널은 인터프리터 스크립트의 SetUID를 의도적으로 무시한다. 이유는 race condition 때문이다 — 커널이 shebang을 읽고 `/bin/bash`를 SetUID된 UID로 실행하려는 사이에 공격자가 스크립트 파일을 바꿔치기할 수 있다.

바이너리와 스크립트가 갈리는 지점은 exec 직후다.

```mermaid
flowchart TD
    A["SetUID 비트가 있는 파일을 exec"] --> B{"#!로 시작하는가"}
    B -->|아니오| C["effective UID를<br/>파일 소유자로 전환"]
    B -->|예| D["커널이 인터프리터를 대신 실행"]
    D --> E["스크립트의 SetUID 비트는 무시<br/>인터프리터 파일의 비트만 본다"]
    E --> F["호출한 사용자 권한으로 실행"]
```

그래서 "특정 명령만 다른 사용자로 실행시키고 싶다"는 요구는 세 가지 방법 중 하나로 풀어야 한다.

첫째, sudoers에 NOPASSWD로 등록한다. 가장 흔한 해법이다.

```
alice ALL=(root) NOPASSWD: /usr/local/bin/restart_app
```

둘째, C 래퍼를 만들어서 그걸 SetUID로 건다. 래퍼가 execve로 스크립트를 호출한다. 과거에 흔했지만 유지보수 부담 때문에 요즘은 잘 안 쓴다.

셋째, 스크립트가 특정 작업만 필요하면 Capability로 해결한다. 이게 다음 주제다.

### SetUID 대신 Capability로 가는 흐름

전통적으로 ping 명령은 ICMP 소켓을 열기 위해 root 권한이 필요했고, 그래서 `/bin/ping`은 SetUID root였다. 문제는 ping에 버그가 하나 터지면 전체 root 권한이 탈취된다는 점이다.

```bash
# 예전 방식 - 지금도 일부 배포판은 이렇다
$ ls -l /bin/ping
-rwsr-xr-x 1 root root ... /bin/ping

# 요즘 방식 - Ubuntu 22.04 이후
$ ls -l /bin/ping
-rwxr-xr-x 1 root root ... /bin/ping
$ getcap /bin/ping
/bin/ping cap_net_raw=ep
```

SetUID가 사라지고 대신 `cap_net_raw`라는 capability만 붙어 있다. ping은 ICMP 소켓 열 때 필요한 최소 권한만 갖고, 나머지는 일반 사용자 권한이다. 버그가 터져도 피해 범위가 줄어든다.

### SetGID 디렉토리와 group 상속의 함정

디렉토리에 SetGID를 걸면 그 아래 만들어지는 파일이 디렉토리의 그룹을 상속받는다. 공유 디렉토리에 흔히 쓴다.

```bash
$ sudo mkdir /shared/team
$ sudo chgrp developers /shared/team
$ sudo chmod 2775 /shared/team
$ ls -ld /shared/team
drwxrwsr-x 2 root developers 4096 Apr 23 /shared/team
```

여기서 자주 놓치는 건, SetGID는 **소유 그룹만 상속**한다는 점이다. 그룹 권한(rw나 rwx)은 물려주지 않는다. 그 권한을 무엇이 정하는지는 디렉토리에 default ACL이 있느냐로 갈린다. 2775 디렉토리에서 alice가 파일을 만들고 같은 그룹의 bob이 쓰기를 시도한 결과다.

| default ACL | alice의 umask | 새 파일 | 새 디렉토리 | bob의 쓰기 |
|---|---|---|---|---|
| 없음 | 022 | `-rw-r--r--` | `drwxr-sr-x` | 거부 |
| 없음 | 002 | `-rw-rw-r--` | `drwxrwsr-x` | 성공 |
| `default:group::rwx` | 022 | `-rw-rw-r--` | `drwxrwsr-x+` | 성공 |
| `default:group::rwx` | 002 | `-rw-rw-r--` | `drwxrwsr-x+` | 성공 |

default ACL이 없으면 umask 002가 필수다. 이 방식은 cron, CI 러너, SFTP처럼 셸 프로파일을 안 읽는 프로세스에서 하나만 빠져도 "A가 만든 파일을 B가 수정 못한다"는 문의로 돌아온다.

default ACL이 있으면 umask는 의미가 없다. 대신 `default:group::` 값이 맞아야 한다. 2755 상태에서 `setfacl -d -m u:deploy:rwx`를 먼저 걸면 `default:group::r-x`가 그대로 굳는다. 나중에 디렉토리를 2775로 바꾸고 umask를 002로 맞춰도 새 파일은 `group::r-x`로 만들어지고 bob의 쓰기는 거부된다.

공유 디렉토리는 SetGID에 default ACL을 더하는 조합으로 만든다. 사용자마다 umask를 관리할 필요가 없어진다.

```bash
$ sudo chmod 2775 /shared/team
$ sudo setfacl -d -m g::rwx /shared/team
```

이 설정도 생성 모드가 `0600`이거나 만든 뒤에 직접 chmod하는 프로그램은 못 막는다. `mktemp`로 만든 파일을 `mv`로 옮겨 넣는 스크립트가 대표적이다.

### Sticky Bit의 숨은 효과

`/tmp`의 Sticky bit(`+t`)는 "자기가 만든 파일만 삭제 가능"으로 알려져 있다. 정확하게는 "디렉토리 쓰기 권한이 있어도, 파일 소유자나 디렉토리 소유자나 root가 아니면 삭제/이름변경 불가"다. 실무에서 `/tmp`에 다른 사용자 파일을 rm 하려다 안 되면 이거다.

한 가지 덜 알려진 동작이 있다. Linux 커널에 `fs.protected_regular`, `fs.protected_symlinks`, `fs.protected_hardlinks`, `fs.protected_fifos` sysctl이 있는데, 이게 Sticky bit가 걸린 디렉토리에서 특정 파일 타입의 열기/따라가기를 제한한다. `/tmp`에서 심볼릭 링크 공격을 막는 기본 보호 장치다. 보통 활성돼 있지만 컨테이너나 오래된 시스템에선 꺼져 있을 수 있다.

```bash
$ sysctl fs.protected_symlinks fs.protected_hardlinks
fs.protected_symlinks = 1
fs.protected_hardlinks = 1
```

## Linux Capabilities

### 왜 필요한가

Unix 전통에서 "root냐 아니냐"는 이진 판단이다. 프로세스가 root면 뭐든 할 수 있고, 아니면 권한 검사에 걸린다. 이게 1999년 POSIX.1e 초안에서 쪼개지기 시작했다. 현재 리눅스는 root의 권한을 40여 개의 capability로 나눈다.

대표적인 것들:

- `cap_net_bind_service`: 1024 미만 포트 바인딩
- `cap_net_raw`: raw/ICMP 소켓 열기 (ping, nmap)
- `cap_net_admin`: 네트워크 설정 변경 (ip, iptables)
- `cap_sys_admin`: 거의 root에 가까운 만능 권한 (mount, quotactl 등)
- `cap_sys_ptrace`: 다른 프로세스 추적 (strace, gdb)
- `cap_chown`: 파일 소유자 변경
- `cap_dac_override`: 파일 권한 무시하고 읽기/쓰기
- `cap_kill`: 다른 사용자 프로세스에 시그널 보내기

`cap_sys_admin`은 별명이 "the new root"다. mount, swapon, 네임스페이스 생성 등 너무 많은 권한이 묶여 있어서 실질적으로 root와 다름없다. 그래서 "최소 권한"을 논할 때 `cap_sys_admin`을 drop하는 게 컨테이너 보안의 첫 단추다.

### setcap/getcap 기본

파일 capability는 xattr로 파일에 저장된다. setcap으로 붙이고 getcap으로 읽는다.

```bash
# nginx가 80번을 바인딩하되 root로 안 뜨고 싶다
$ sudo setcap 'cap_net_bind_service=+ep' /usr/sbin/nginx
$ getcap /usr/sbin/nginx
/usr/sbin/nginx cap_net_bind_service=ep

# 여러 개 동시에
$ sudo setcap 'cap_net_bind_service,cap_net_admin=+ep' /usr/local/bin/myapp

# 제거
$ sudo setcap -r /usr/sbin/nginx
```

`=ep`의 의미는 permitted + effective다. capability에는 플래그가 세 개 있다.

- **Permitted(P)**: 프로세스가 사용할 수 있는 권한의 상한
- **Effective(E)**: 현재 활성화된 권한 (실제 권한 검사에 쓰인다)
- **Inheritable(I)**: exec 시 자식에게 물려줄 권한

단순 바이너리는 `=ep`로 붙이면 대부분 동작한다. effective까지 올라가 있으니 실행하는 순간 권한이 활성화된다. `=p`만 붙이면 permitted만 있고 effective는 꺼져 있어서, 프로그램이 명시적으로 `cap_set_proc`로 올려야 한다. libcap을 이해하는 프로그램이 아니면 대부분 동작하지 않는다.

### ping의 cap_net_raw

ping은 raw socket이 필요하다. 보통 배포판은 두 가지 방식 중 하나를 쓴다.

```bash
# 방식 A: file capability
$ getcap /bin/ping
/bin/ping cap_net_raw=ep

# 방식 B: unprivileged ICMP
$ sysctl net.ipv4.ping_group_range
net.ipv4.ping_group_range = 0 2147483647
```

B 방식은 커널이 지정된 gid 범위의 사용자에게 ICMP echo 전용 소켓(IPPROTO_ICMP)을 허용한다. 이건 진짜 raw socket이 아니라 echo request/reply만 가능한 제한된 소켓이다. 일반 ping엔 충분하다. Ubuntu 22.04의 ping은 B를 먼저 시도하고 거부되면 A로 넘어간다.

```mermaid
flowchart LR
    A["ping 실행"] --> B{"gid가 ping_group_range<br/>안에 있는가"}
    B -->|예| C["ICMP echo 전용 소켓 사용"]
    B -->|아니오| D{"effective에<br/>cap_net_raw가 있는가"}
    D -->|예| E["raw socket 사용"]
    D -->|아니오| F["EPERM으로 실패"]
```

컨테이너에서 `ping: socket: Operation not permitted`가 나면 이 두 방식 모두 차단된 상황이다.

### nginx 80번 포트 바인딩

운영에서 가장 흔한 사례가 1024 미만 포트 바인딩이다. nginx, haproxy 같은 데몬이 80/443을 직접 열어야 할 때 root로 띄우고 나서 worker만 nobody로 내리는 전통 방식이 있었다. 요즘은 아예 처음부터 non-root로 띄우고 capability만 준다.

```bash
$ sudo useradd -r -s /sbin/nologin nginx
$ sudo setcap 'cap_net_bind_service=+ep' /usr/sbin/nginx
$ sudo -u nginx /usr/sbin/nginx
```

systemd를 쓰면 유닛 파일에 `AmbientCapabilities=CAP_NET_BIND_SERVICE`를 쓰는 방식이 더 깔끔하다. 파일에 capability를 박지 않아도 실행 시점에 주입된다.

```ini
[Service]
User=nginx
ExecStart=/usr/sbin/nginx
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
```

`CapabilityBoundingSet`은 상한이다. 이 프로세스 트리에서 아무리 exec해도 이 집합을 벗어나는 capability는 못 얻는다. 보안 강화 용도로 필수다.

### file capabilities vs ambient capabilities

여기서 헷갈리기 쉬운 부분이다. capability를 "어디에 저장하느냐"에 따라 구분한다.

**File capability**는 파일의 xattr(`security.capability`)에 박힌다. setcap으로 박고, 해당 바이너리를 exec하면 자동으로 프로세스에 얹힌다. 단점은 파일을 복사하면 capability가 빠진다(cp는 xattr을 기본으로 복사 안 한다. `cp -a`나 `cp --preserve=all`이 필요). 패키지 업데이트로 바이너리가 교체되면 setcap을 다시 해야 한다.

**Ambient capability**는 프로세스에 직접 얹힌다. 부모 프로세스가 `prctl(PR_CAP_AMBIENT, PR_CAP_AMBIENT_RAISE, ...)`로 설정하면, 그 프로세스가 exec할 때 자식에게 전달된다. file capability가 없는 바이너리도 ambient로 받을 수 있다. systemd의 `AmbientCapabilities`가 이 메커니즘이다.

셋째로 **inheritable**이 있는데, 이건 exec 시 permitted로 자동 승격되지 않는다. file capability에 설정된 inheritable과 프로세스의 inheritable이 AND 연산된다. 이름이 오해를 부르는데, 실제로는 "자동 상속"이 아니라 "상속 허용 후보"다. 대부분의 실무에서는 ambient로 대체해서 쓴다. 커널 4.3 이전에는 ambient가 없었기 때문에 inheritable을 쓸 수밖에 없었다.

exec 순간에 두 경로가 새 프로세스의 집합으로 합쳐지는 과정은 이렇다. 일반 사용자가 실행하는 경우이고, 파일에 capability가 붙어 있으면 ambient가 비워진다는 분기가 중요하다.

```mermaid
flowchart TD
    A["일반 사용자 프로세스가 exec"] --> B{"파일에 capability나<br/>SetUID, SetGID가 있는가"}
    B -->|없음| C["ambient 집합 유지"]
    C --> D["새 permitted = ambient"]
    D --> E["새 effective = ambient"]
    B -->|file capability| N{"no_new_privs가 켜졌는가"}
    N -->|예| N1["추가 권한 없이 실행"]
    N -->|아니오| F["ambient 집합을 비움"]
    F --> G["새 permitted =<br/>파일 permitted AND bounding<br/>+ 파일 inheritable AND 프로세스 inheritable"]
    G --> H{"파일의 effective 비트"}
    H -->|"켜짐 (=ep)"| I{"파일 permitted를<br/>전부 받았는가"}
    I -->|예| J["새 effective = 새 permitted"]
    I -->|아니오| K["exec 실패, EPERM"]
    H -->|"꺼짐 (=p)"| L["새 effective는 빈 집합<br/>프로그램이 직접 올려야 함"]
    B -->|SetUID, SetGID| M["ambient를 비우고<br/>UID, GID 전환 규칙 적용"]
```

`/proc/self/status`를 읽는 바이너리를 일반 사용자로 실행해 확인한 값이다. `0x400`은 `cap_net_bind_service`, `0x2000`은 `cap_net_raw`다.

| 실행 조건 | CapPrm | CapEff | CapAmb |
|---|---|---|---|
| 파일 `=ep` | 0x400 | 0x400 | 0 |
| 파일 `=p` | 0x400 | 0 | 0 |
| 파일에 없음, ambient에 net_raw | 0x2000 | 0x2000 | 0x2000 |
| 파일 `=ep`, ambient에 net_raw | 0x400 | 0x400 | 0 |
| 파일 `=ep`, no_new_privs | 0 | 0 | 0 |
| 파일 `=ep`, bounding에서 제외 | exec가 EPERM으로 실패 | | |

네 번째 줄이 운영에서 걸린다. systemd의 `AmbientCapabilities`로 권한을 잘 주던 서비스에 누가 `setcap`을 추가하면 ambient로 주던 나머지 권한이 사라진다. 한 바이너리에는 한 방식만 쓴다.

다섯 번째 줄은 `NoNewPrivileges=yes`를 켠 유닛에서 만난다. setcap으로 준 권한은 무시되고 ambient로 준 권한은 유지된다.

### 프로세스의 capability 확인

실행 중인 프로세스의 capability를 보려면 `getpcaps`나 `/proc/<pid>/status`를 본다.

```bash
$ pgrep nginx
1234
$ getpcaps 1234
1234: cap_net_bind_service=ep

$ cat /proc/1234/status | grep Cap
CapInh: 0000000000000000
CapPrm: 0000000000000400
CapEff: 0000000000000400
CapBnd: 0000000000000400
CapAmb: 0000000000000000
```

`CapBnd`(bounding set)는 이 프로세스가 얻을 수 있는 최대 집합이다. `CapEff`는 현재 활성화된 집합. 16진 비트맵을 읽으려면 `capsh --decode=0x400` 하면 된다.

```bash
$ capsh --decode=0000000000000400
0x0000000000000400=cap_net_bind_service
```

### capability 디버깅 - 실전

"왜 안 되지?"를 추적할 때 순서가 있다. 첫째, 프로세스가 가진 capability를 본다. 둘째, bounding set이 막고 있는지 본다. 셋째, SELinux/AppArmor가 추가로 막는지 본다.

```bash
# 바이너리에 뭐가 붙어 있는지
$ getcap /usr/sbin/nginx

# 시스템 전체에서 capability 붙은 파일 찾기
$ sudo getcap -r / 2>/dev/null

# 프로세스 상태
$ getpcaps $(pgrep -f nginx)
$ grep ^Cap /proc/$(pgrep -f nginx)/status

# 컨테이너 내부에서
$ capsh --print
```

`capsh --print`는 현재 셸이 가진 capability를 사람이 읽을 수 있게 덤프한다. 컨테이너 안에서 뭐가 켜져 있는지 확인할 때 가장 빠르다.

## Extended Attributes (xattr, chattr)

### xattr의 개념

xattr은 파일에 붙는 임의의 key-value 메타데이터다. 네임스페이스가 네 개 있다.

- `user.*`: 일반 사용자가 쓸 수 있는 메타데이터
- `trusted.*`: root만 접근 가능
- `security.*`: SELinux 라벨, file capability가 여기 저장된다
- `system.*`: ACL이 여기 저장된다

file capability(`security.capability`)와 POSIX ACL(`system.posix_acl_access`, `system.posix_acl_default`)이 모두 xattr이라는 걸 이해하면 "백업/복원 시 권한이 왜 사라지냐" 같은 질문이 풀린다. tar는 기본으로 xattr을 포함하지 않는다. `tar --xattrs --xattrs-include='*'`가 필요하다. 풀 때 `--xattrs-include`를 빼면 `security.capability`는 복원되지 않는다. rsync의 `-X`는 `system.*`을 건너뛰므로 ACL에는 `-A`가 따로 필요하다.

```bash
# 파일의 xattr 보기
$ getfattr -d -m - /usr/sbin/nginx
# file: usr/sbin/nginx
security.capability=0sAQAAAgAQAAAAAAAAAAAAAAAAAAAAAAAA

# user 네임스페이스에 직접 저장
$ setfattr -n user.comment -v "deployed by kevin" myfile.txt
$ getfattr -n user.comment myfile.txt
```

ACL과 capability를 직접 손댈 일은 드물지만, 백업/배포 파이프라인에서 xattr 보존을 빼먹어서 사고 나는 경우는 흔하다.

### chattr과 파일 속성

`chattr`는 ext4/xfs 고유의 파일 속성을 설정한다. xattr와는 다른 메커니즘이다 — 파일시스템 고유의 플래그를 inode에 직접 박는다.

가장 많이 쓰는 속성 두 개:

**`+i` (immutable)**: 파일을 수정/삭제/이름변경/링크 불가로 만든다. root도 막힌다(단, `CAP_LINUX_IMMUTABLE`을 가진 프로세스만 설정/해제 가능하니 root가 해제 후 수정은 가능).

```bash
$ sudo chattr +i /etc/resolv.conf
$ lsattr /etc/resolv.conf
----i---------e------- /etc/resolv.conf

$ sudo rm /etc/resolv.conf
rm: cannot remove '/etc/resolv.conf': Operation not permitted

$ sudo chattr -i /etc/resolv.conf   # 해제
```

`/etc/resolv.conf`가 systemd-resolved나 NetworkManager로 자꾸 덮어쓰이는 걸 막을 때 흔히 쓴다. 다만 이게 걸려 있으면 package update가 실패한다. "root로 설치하는데 중간에 Operation not permitted로 뻗는다"의 원인이 chattr +i인 경우가 종종 있다.

**`+a` (append-only)**: 쓰기는 append만 허용. 로그 파일에 쓴다.

```bash
$ sudo chattr +a /var/log/audit.log
$ echo "overwrite" > /var/log/audit.log    # 실패
-bash: /var/log/audit.log: Operation not permitted
$ echo "appended" >> /var/log/audit.log    # 성공
```

공격자가 침투해서 로그를 지우는 걸 막고 싶을 때 `+a`를 건다. 단, `CAP_LINUX_IMMUTABLE`을 탈취하면 해제 가능하니 만능은 아니다.

**`lsattr`**로 현재 속성을 본다. 사람이 읽을 수 있는 출력이 `------` 형태라 뭐가 뭔지 헷갈리는데, 자주 나오는 것만 기억해두면 된다:

- `i`: immutable
- `a`: append-only
- `A`: atime 업데이트 안 함
- `d`: dump 제외
- `e`: extent 사용 중 (ext4 기본, 무시)
- `c`: 압축
- `j`: 데이터 저널링

"파일을 못 지우겠다"고 할 때 `ls -l`에는 rwx가 멀쩡한데 `lsattr`에 `i`가 박혀 있는 경우가 꽤 있다. 권한 디버깅할 때 stat, getfacl, getcap, lsattr을 순서대로 확인하는 습관을 들이면 진단이 빨라진다.

## ACL, Capability 디버깅

### 한 파일에 뭐가 걸려 있는지 전부 보기

파일 하나에 대해 권한 관련 정보를 다 덤프하려면 네 개 명령을 조합한다.

```bash
$ stat /usr/sbin/nginx
$ getfacl /usr/sbin/nginx 2>/dev/null
$ getcap /usr/sbin/nginx
$ lsattr /usr/sbin/nginx
$ getfattr -d -m - /usr/sbin/nginx
```

stat은 모드, 소유자, atime/mtime/ctime을 본다. `ls -l`의 `+`가 있으면 getfacl을 본다. 실행 파일이면 getcap 반드시 확인. 설정 파일이면 lsattr. xattr 자체가 궁금하면 getfattr.

### 시스템 전체 audit

SetUID 바이너리 목록과 capability 붙은 바이너리 목록은 침해 분석의 기본이다.

```bash
# SetUID 바이너리 전수
$ sudo find / -xdev -type f -perm -4000 2>/dev/null

# SetGID 바이너리 전수
$ sudo find / -xdev -type f -perm -2000 2>/dev/null

# Capability 붙은 바이너리 전수
$ sudo getcap -r / 2>/dev/null

# immutable 속성이 걸린 파일 (ext4/xfs만)
$ sudo lsattr -R / 2>/dev/null | grep '^....i'

# 최근 변경된 SetUID 파일 (공격 후 뒷문 탐지)
$ sudo find / -xdev -type f -perm -4000 -newer /tmp/reference 2>/dev/null
```

`-xdev`는 다른 파일시스템으로 내려가지 않게 막는다. `/proc`, `/sys`, 네트워크 마운트로 내려가면 오래 걸리거나 뻗는다. `-newer /tmp/reference`는 기준 파일의 mtime보다 새로운 파일만 필터링한다. "지난주 설치 이후 추가된 SetUID 파일이 있는가"를 볼 때 쓴다.

### 운영 중 문제 진단 순서

권한 에러가 나면 먼저 어떤 시스템 콜이 어떤 errno로 실패했는지 본다.

```bash
$ strace -f -e trace=%file,%network <cmd> 2>&1 | grep -E 'EACCES|EPERM|EROFS'
```

일반 사용자로 strace를 붙이면 SetUID와 file capability가 적용되지 않는다. `=ep`가 붙은 바이너리를 strace로 실행하면 `CapEff`가 0으로 나온다. 원래 되던 동작까지 실패하니, 이런 바이너리는 root로 띄운 strace의 `-u 사용자` 옵션으로 추적한다.

errno가 나온 뒤의 분기는 이렇다.

```mermaid
flowchart TD
    A["strace로 실패한 시스템 콜 확인"] --> B{"errno"}
    B -->|EROFS| R["읽기 전용 마운트<br/>findmnt 확인"]
    B -->|EACCES| C{"어떤 호출인가"}
    B -->|EPERM| D{"어떤 호출인가"}
    C -->|"open, unlink, stat"| C1["namei -l로 상위 디렉토리 x 확인"]
    C1 --> C2["getfacl로 매칭 항목과 mask 확인"]
    C2 --> C3["여기까지 정상이면<br/>SELinux, AppArmor 로그"]
    C -->|execve| C4["실행 비트, noexec 마운트<br/>인터프리터 권한"]
    C -->|bind| C5["1024 미만 포트<br/>cap_net_bind_service"]
    D -->|"open, unlink"| D1["lsattr로 i, a 확인<br/>unlink는 Sticky bit도 확인"]
    D -->|"chmod, chown"| D2["파일 소유자인지<br/>cap_fowner, cap_chown"]
    D -->|"mount, raw socket, kill"| D3["getpcaps로 CapEff 확인<br/>컨테이너면 seccomp도 확인"]
    D -->|execve| D4["file capability가<br/>bounding set 밖인지 확인"]
```

EACCES는 대체로 파일 접근 검사(모드 비트, ACL)에서 거부됐다는 표시다. 권한 비트를 고치면 풀린다. EPERM은 작업 자체에 소유권이나 capability가 필요하거나 immutable 같은 속성이 막은 경우라, `chmod 777`을 해도 풀리지 않는다. 일반 사용자로 직접 실행해 얻은 값이다. immutable 항목은 root로 실행했다.

| 동작 | errno | 봐야 할 것 |
|---|---|---|
| 0600 남의 파일 열기 | EACCES | 모드, ACL, 상위 디렉토리 |
| 쓰기 권한 없는 디렉토리에서 삭제 | EACCES | 파일이 아니라 디렉토리의 `w`, `x` |
| 실행 비트 없는 파일, noexec 마운트에서 실행 | EACCES | 모드, `findmnt` |
| 1024 미만 포트 bind | EACCES | `cap_net_bind_service` |
| 남의 파일 chmod, chown | EPERM | 소유자, `cap_fowner`, `cap_chown` |
| Sticky 디렉토리에서 남의 파일 삭제 | EPERM | 디렉토리의 `t` 비트 |
| `chattr +i` 파일 쓰기, 삭제 | EPERM | `lsattr` |
| mount, raw socket, 남의 프로세스에 kill | EPERM | `CapEff`, seccomp |

포트 bind처럼 capability가 부족한데 EACCES를 내는 예외가 있다. 그래서 errno만 보지 말고 시스템 콜과 짝지어 읽는다. SELinux와 AppArmor의 거부도 대개 EACCES로 나오므로, 모드와 ACL이 멀쩡하면 `/var/log/audit/audit.log`나 `dmesg | grep -i apparmor`를 본다.

## 컨테이너 환경에서의 Capability

### Docker의 기본 capability set

Docker 컨테이너는 기본으로 14개의 capability만 남기고 나머지를 drop한다. 허용된 것들:

```
CAP_CHOWN, CAP_DAC_OVERRIDE, CAP_FSETID, CAP_FOWNER,
CAP_MKNOD, CAP_NET_RAW, CAP_SETGID, CAP_SETUID,
CAP_SETFCAP, CAP_SETPCAP, CAP_NET_BIND_SERVICE,
CAP_SYS_CHROOT, CAP_KILL, CAP_AUDIT_WRITE
```

여기서 빠진 대표적인 것들: `CAP_SYS_ADMIN`, `CAP_SYS_PTRACE`, `CAP_NET_ADMIN`, `CAP_SYS_MODULE`, `CAP_SYS_TIME`. 그래서 컨테이너 안에서 mount, iptables, strace(다른 프로세스), date 명령으로 시스템 시간 변경 등이 안 된다.

```bash
# 현재 컨테이너의 capability 보기
$ docker run --rm alpine sh -c 'apk add -q libcap && capsh --print'
Current: cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,
cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,cap_net_raw,
cap_sys_chroot,cap_mknod,cap_audit_write,cap_setfcap=ep
```

### --cap-add, --cap-drop

필요한 capability만 추가하거나 빼는 방식이 권장된다.

```bash
# 네트워크 관리 툴이 필요한 컨테이너
$ docker run --cap-add=NET_ADMIN --rm alpine ip addr add 10.0.0.1/24 dev eth0

# tcpdump를 위한 최소 권한
$ docker run --cap-add=NET_RAW --cap-add=NET_ADMIN --rm alpine tcpdump

# 모든 기본 capability 제거 후 필요한 것만 추가
$ docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE nginx
```

`--cap-drop=ALL --cap-add=<필요한 것>` 패턴을 쓰는 게 보안 기준이다. `--cap-drop=ALL`만 걸면 chown도 안 되고 setuid도 안 되니까, 컨테이너 내부에서 USER 지시어로 이미 non-root로 떨어졌다면 대부분 문제없다. nginx 공식 이미지처럼 entrypoint에서 내려가는 구조면 SETUID/SETGID는 남겨둬야 한다.

### --privileged와 --cap-add=SYS_ADMIN

두 개가 같은 줄 알고 혼용하는데 다르다. `--privileged`는 모든 capability를 켜고, device cgroup 제약을 풀고, AppArmor/SELinux 프로파일을 unconfined로 바꾸고, seccomp 필터도 해제한다. 호스트와 거의 같은 수준이다.

`--cap-add=SYS_ADMIN`은 그 중 capability 한 개만 추가한다. seccomp 필터는 그대로 유지된다. mount 같은 걸 하려면 SYS_ADMIN만으로 충분한 경우가 대부분이다. `--privileged`는 "임시 디버깅용"이다. 프로덕션에 절대 남기면 안 된다.

### Kubernetes securityContext

k8s는 같은 개념을 Pod/Container spec의 securityContext로 노출한다.

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  capabilities:
    drop:
      - ALL
    add:
      - NET_BIND_SERVICE
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
```

`allowPrivilegeEscalation: false`는 프로세스가 exec 시 capability를 더 얻을 수 없게 막는다. 커널의 `no_new_privs` 비트를 세팅하는 것과 같다. SetUID 바이너리가 컨테이너 내부에 있어도 권한 상승이 안 된다. 이게 켜져 있으면 `sudo`도 의미가 없다.

`readOnlyRootFilesystem`은 capability는 아니지만 세트로 쓴다. 루트 파일시스템이 읽기 전용이면 공격자가 바이너리를 쓸 곳이 없다. /tmp, /var/run 같은 쓰기 필요한 곳만 emptyDir로 마운트한다.

### rootless 컨테이너의 권한

Podman의 rootless 모드, Docker의 rootless 모드는 호스트의 일반 사용자 권한으로 컨테이너를 띄운다. 이때 컨테이너 내부의 root(uid 0)는 호스트의 어떤 uid에 매핑된다. 매핑은 `/etc/subuid`, `/etc/subgid`로 설정한다.

```
alice:100000:65536
```

alice가 띄운 컨테이너 안의 uid 0은 호스트의 uid 100000이다. 컨테이너에서 아무리 root라도 호스트의 alice 권한을 넘을 수 없다. 1024 미만 포트 바인딩이 기본으로 안 되는데, 이건 호스트에서 alice가 일반 사용자이기 때문이다. 해결은 `sysctl net.ipv4.ip_unprivileged_port_start=80`처럼 커널이 허용하는 비특권 포트 하한을 낮추는 것이다.

rootless 환경에서는 file capability도 제한이 있다. `security.capability` xattr을 쓰려면 user 네임스페이스 안에서 유효한 capability로 변환돼야 하는데, 커널 4.14 이후의 namespaced file capability가 필요하다. 구버전에서는 setcap이 컨테이너 내부에서 실패하거나 무시된다.

## 실무 정리

rwx 9비트 바깥 세계는 복잡해 보이지만 실제로 기억할 건 몇 개 안 된다.

ACL은 소유자, 명명된 사용자, 그룹, other 순으로 보고 처음 맞는 단계에서 끝난다. mask에서 막히고 chmod로 또 망가지니 `+` 기호가 보이면 getfacl부터. 공유 디렉토리는 SetGID + `default:group::rwx`. default ACL을 못 쓰는 곳에서만 umask 002로 맞춘다. Special permission은 스크립트에 안 먹고, 요즘은 capability로 대체되는 추세. SetUID 파일은 공격 표면이니 주기적으로 감사한다.

Capability는 root를 40조각으로 쪼갠 것. nginx/ping에 붙어 있는 게 전형적. file capability와 ambient capability는 "어디 저장하냐"의 차이고, `CAP_SYS_ADMIN`은 사실상 root니까 컨테이너에선 빼는 게 기본.

chattr +i는 rm도 막는다. 권한 멀쩡한데 삭제/수정 안 되면 lsattr 확인. tar/rsync/cp에서 보존 옵션 까먹으면 capability와 ACL이 증발한다. rsync는 `-aAX`.

컨테이너는 기본으로 capability가 drop된 상태. 필요한 것만 add. privileged는 디버깅용. k8s에서는 securityContext에 `drop: ALL`, `allowPrivilegeEscalation: false`가 시작점.

권한 문제는 strace로 시스템 콜과 errno부터 확인한다. EACCES면 namei → getfacl → 보안 모듈 로그, EPERM이면 lsattr → 소유자 → capability(컨테이너면 seccomp까지) 순이다.
