---
title: Security Groups vs NACLs
tags: [aws, security, vpc, network]
updated: 2026-12-28
---

# Security Groups vs NACLs

Security Group(SG)과 NACL(Network ACL)은 둘 다 VPC 안에서 IP, 프로토콜, 포트를 보고 트래픽을 거른다. 붙는 위치와 연결 상태를 기억하는지가 다르고, 장애도 대부분 이 두 가지를 헷갈려서 난다.

| 특징 | Security Group | NACL |
|------|----------------|------|
| 붙는 위치 | ENI | 서브넷 |
| 연결 추적 | Stateful | Stateless |
| 규칙 종류 | 허용만 | 허용과 거부 |
| 평가 방식 | 연결된 모든 규칙을 합쳐서 판단 | 번호가 낮은 규칙부터, 첫 매칭에서 종료 |
| 응답 트래픽 | 자동 허용 | 반대 방향 규칙이 따로 필요 |
| 같은 서브넷 내부 통신 | 적용됨 | 적용되지 않음 |
| 소스 지정 | CIDR, 다른 SG, Prefix List | CIDR만 |
| 새로 만들었을 때 | 인바운드 차단, 아웃바운드 허용 | 양방향 모두 차단 |
| 규칙 한도(기본값) | SG당 방향별 60개 | NACL당 방향별 20개 |

SG 한도는 IPv4와 IPv6 규칙을 따로 센다. ENI 하나에 붙일 수 있는 SG는 기본 5개다.

## 요청 하나가 평가되는 순서

외부 클라이언트가 퍼블릭 서브넷의 EC2에 HTTP 요청을 보내는 경우다. NACL은 요청과 응답에서 한 번씩 규칙을 확인하고, SG는 요청에서만 확인한다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant N as NACL
    participant S as Security Group
    participant E as EC2
    C->>N: 요청 (출발 50000, 목적지 80)
    Note over N: 인바운드 규칙에서 80 확인
    N->>S: 통과
    Note over S: 인바운드 규칙에서 80 확인 후 연결 기록
    S->>E: 전달
    E-->>S: 응답 (출발 80, 목적지 50000)
    Note over S: 기록된 연결이라 아웃바운드 규칙을 보지 않음
    S-->>N: 통과
    Note over N: 아웃바운드 규칙에서 50000 확인
    N-->>C: 허용 규칙이 있을 때만 전달
```

응답 패킷의 목적지는 80이 아니라 클라이언트가 고른 임시 포트 50000이다. NACL 아웃바운드에 80만 열어두면 응답은 여기서 버려진다.

EC2가 먼저 외부 API를 호출할 때는 방향이 뒤집힌다. SG는 아웃바운드 규칙만 확인하고, NACL은 아웃바운드 443과 인바운드 임시 포트를 모두 확인한다.

## Security Group

### 규칙 작성

인바운드 규칙 예시다.

```
Type        Protocol  Port Range  Source
HTTP        TCP       80          0.0.0.0/0
HTTPS       TCP       443         0.0.0.0/0
SSH         TCP       22          10.0.0.0/8
Custom TCP  TCP       3306        sg-12345678
```

거부 규칙은 만들 수 없다. 허용 규칙에 없으면 차단된다. ENI에 SG가 여러 개 붙어 있으면 규칙을 전부 합쳐서 보고, 하나라도 허용하면 통과한다. `sg-web`에서 SSH를 막아도 같이 붙은 `sg-ssh`가 22번을 `0.0.0.0/0`에 열어두었다면 SSH는 열려 있다. 콘솔에서 SG 하나만 보고 안전하다고 판단하면 틀리는 경우가 있다.

아웃바운드 기본값은 전체 허용이다. 인스턴스가 먼저 시작하는 연결이 어디로든 나간다. 들어온 요청의 응답은 이 규칙과 상관없이 나가므로, 웹 서버의 아웃바운드를 전부 지워도 응답은 정상이다. 대신 외부 API 호출과 패키지 설치가 막힌다.

SG가 보는 것은 IP, 프로토콜, 포트까지다. HTTP 경로나 헤더, 요청 본문은 보지 못한다. 특정 URL 차단이나 SQL 인젝션 탐지는 AWS WAF나 애플리케이션이 맡는다.

### Security Group 참조

소스에 다른 SG를 지정하면 IP를 적지 않아도 된다. 3티어 구성이면 계층마다 앞 계층의 SG만 허용한다.

```mermaid
flowchart LR
    I[인터넷] -->|80, 443| W[sg-web]
    W -->|8080| A[sg-app]
    A -->|3306| D[sg-db]
    I -.->|허용 규칙 없음| A
    I -.->|허용 규칙 없음| D
```

Auto Scaling으로 인스턴스가 늘거나 IP가 바뀌어도 규칙은 그대로다. 주의할 점이 두 가지 있다.

- SG 참조는 프라이빗 IP로 통신할 때만 매칭된다. 같은 VPC의 인스턴스를 퍼블릭 IP로 호출하면 SG 참조 규칙에 걸리지 않아 차단된다.
- 같은 SG에 속한 인스턴스끼리도 자동으로 통신이 열리지 않는다. 자기 자신을 소스로 둔 규칙이 필요하다. VPC가 기본으로 만드는 default SG에는 이 규칙이 들어 있지만 직접 만든 SG에는 없다.

### 규칙을 지워도 남는 연결

SG는 연결을 추적하기 때문에, 허용 규칙을 삭제해도 이미 추적 중인 연결은 바로 끊기지 않을 수 있다. 침해가 의심되는 세션을 즉시 끊어야 한다면 SG 규칙 삭제만으로는 부족하다. NACL은 패킷마다 규칙을 확인하므로 Deny를 추가하면 기존 연결의 패킷도 막는다.

## NACL

### 번호 순 평가

번호가 낮은 규칙부터 확인하고, 매칭되면 그 규칙의 허용 또는 거부를 적용한 뒤 끝낸다. 뒤에 더 구체적인 규칙이 있어도 보지 않는다.

```mermaid
flowchart TD
    P[패킷 도착] --> R1{가장 낮은 번호의<br/>규칙과 일치하는가}
    R1 -->|일치| X[그 규칙의 Allow 또는 Deny 적용<br/>평가 종료]
    R1 -->|불일치| R2{다음 번호의<br/>규칙과 일치하는가}
    R2 -->|일치| X
    R2 -->|불일치, 남은 규칙 있음| R2
    R2 -->|불일치, 남은 규칙 없음| Z[별표 규칙으로 Deny]
```

10.0.1.0/24의 SSH를 막으려고 규칙을 이렇게 넣었다고 하자.

```
100: Allow, TCP, 22, 10.0.0.0/16
110: Deny,  TCP, 22, 10.0.1.0/24
```

10.0.1.5의 접속은 100번에서 허용되고 110번은 확인조차 하지 않는다. Deny가 더 낮은 번호여야 한다.

```
100: Deny,  TCP, 22, 10.0.1.0/24
110: Allow, TCP, 22, 10.0.0.0/16
```

번호는 10이나 100 단위로 띄운다. 붙여서 매기면 나중에 중간에 끼울 자리가 없어 기존 규칙을 지우고 다시 만들게 된다.

### 퍼블릭 서브넷 규칙

웹 서버가 있고, 그 서버가 외부 HTTP/HTTPS도 호출하는 서브넷의 예시다.

```
Inbound
Rule  Protocol  Port Range  Source         Action
50    All       All         192.0.2.0/24   Deny
100   TCP       80          0.0.0.0/0      Allow
110   TCP       443         0.0.0.0/0      Allow
120   TCP       22          10.0.0.0/8     Allow
130   TCP       1024-65535  0.0.0.0/0      Allow
*     All       All         0.0.0.0/0      Deny

Outbound
Rule  Protocol  Port Range  Destination    Action
100   TCP       80          0.0.0.0/0      Allow
110   TCP       443         0.0.0.0/0      Allow
120   TCP       1024-65535  0.0.0.0/0      Allow
*     All       All         0.0.0.0/0      Deny
```

차단 대역은 50번에 있다. 이 Deny를 200번에 두면 192.0.2.0/24의 80, 443 요청이 100번과 110번에서 먼저 허용된다. 앞에서 허용되지 않은 나머지는 어차피 `*`가 막으므로 200번 Deny는 있으나 없으나 결과가 같다.

인바운드 130번은 서버가 외부로 보낸 요청의 응답을 받는 규칙이고, 아웃바운드 120번은 클라이언트에게 응답을 돌려주는 규칙이다. 번호가 비슷해서 자주 혼동한다.

### 임시 포트

임시 포트는 연결을 시작한 쪽이 고른다. 어느 방향에 열어야 하는지는 누가 먼저 연결했는지로 정해진다.

| 연결을 시작한 쪽 | 요청에 필요한 규칙 | 응답에 필요한 규칙 |
|------|------|------|
| 외부 클라이언트 → 서버 80 | 인바운드 80 | 아웃바운드 1024-65535 |
| 서버 → 외부 API 443 | 아웃바운드 443 | 인바운드 1024-65535 |

웹 서버 접속이 타임아웃 나는 전형적인 설정이다.

```
Inbound:   100 Allow TCP 80  0.0.0.0/0
Outbound:  100 Allow TCP 443 0.0.0.0/0
```

요청은 EC2까지 도착하고 애플리케이션도 연결을 받으려 한다. 응답이 아웃바운드 `*`에 막혀 클라이언트는 타임아웃을 본다. 이때 인바운드에 임시 포트를 추가해도 해결되지 않는다. 아웃바운드에 넣어야 한다.

```
Outbound:  110 Allow TCP 1024-65535 0.0.0.0/0
```

반대로 접속은 잘 되는데 서버에서 `curl https://...`만 멈춘다면 인바운드 임시 포트가 빠진 경우를 의심한다.

범위는 연결을 시작하는 쪽에 따라 다르다. 최근 Linux 커널 기본값은 32768-60999, Windows는 49152-65535이고 ELB와 NAT Gateway는 1024-65535를 쓴다. 불특정 클라이언트를 받는 서브넷이면 1024-65535로 연다.

이 범위에는 3306, 6379, 8080도 들어간다. 인바운드에 넓게 열면 NACL은 이 포트들을 막지 못하므로 SG에서 닫혀 있어야 한다. 앞 번호에 3306 Deny를 넣는 방법도 있지만, NAT Gateway나 ELB가 3306을 임시 포트로 고른 연결까지 버려져 가끔만 실패하는 장애가 생길 수 있다.

### 기본 NACL과 커스텀 NACL

VPC를 만들 때 딸려 오는 기본 NACL은 양방향에 같은 구성이 들어 있다.

```
100: Allow, All, All, 0.0.0.0/0
*:   Deny,  All, All, 0.0.0.0/0
```

모두 통과하는 이유는 100번 Allow가 먼저 매칭되기 때문이다. `*` Deny는 기본 NACL에도 있고 수정하거나 지울 수 없다. 100번을 지우면 그 서브넷의 외부 통신이 전부 막힌다.

커스텀 NACL은 `*` Deny만 있는 상태로 만들어진다. 규칙을 넣기 전에 서브넷에 연결하면 바로 장애다. 서브넷은 NACL을 하나만 가지므로 새 NACL을 연결하는 순간 기존 연결은 교체된다. 반대로 NACL 하나는 여러 서브넷에 붙일 수 있어서, 규칙을 고치기 전에 어떤 서브넷이 같이 쓰는지 확인해야 한다.

### 적용되지 않는 트래픽

NACL은 서브넷 경계를 넘는 트래픽에만 적용된다. 같은 서브넷의 인스턴스끼리 주고받는 패킷은 NACL을 거치지 않는다.

```mermaid
flowchart LR
    subgraph SA[서브넷 A]
        E1[EC2-1]
        E2[EC2-2]
    end
    subgraph SB[서브넷 B]
        E3[EC2-3]
    end
    E1 <-->|SG만 평가| E2
    E1 <-->|SG와 두 서브넷의 NACL 평가| E3
```

침해된 인스턴스가 옆 인스턴스로 번지는 것을 NACL로 막으려 해도, 둘이 같은 서브넷이면 효과가 없다. SG로 막거나 서브넷을 나눠야 한다. 서브넷이 다르면 양쪽 NACL이 모두 허용해야 통신된다.

Amazon 제공 DNS, DHCP, 인스턴스 메타데이터(169.254.169.254), Amazon Time Sync로 가는 트래픽도 NACL로 막을 수 없다. DNS를 VPC 리졸버 대신 외부 서버로 쓰고 있다면 그 트래픽은 NACL 대상이다. 이 경우 아웃바운드 UDP/TCP 53과 인바운드 임시 포트가 필요하고, 인바운드 규칙은 TCP와 UDP를 모두 허용해야 한다.

### IPv6 규칙 누락

`0.0.0.0/0`은 IPv4만 뜻한다. IPv6는 `::/0`으로 별도 규칙을 만들어야 하고, 이 사실은 SG와 NACL에 똑같이 적용된다.

듀얼스택으로 바꾼 뒤 AAAA 레코드를 추가했는데 IPv6 클라이언트만 접속이 안 된다면 80, 443의 `::/0` 규칙이 없는 경우가 많다. IPv4로 테스트하면 멀쩡해서 늦게 발견된다. `curl -6`으로 따로 확인한다.

차단할 때도 마찬가지다. IPv4 대역만 Deny로 막으면 같은 상대가 IPv6로 들어온다.

VPC에 IPv6 CIDR을 연결하면 기본 NACL에 IPv6 전체 허용 규칙이 자동으로 추가된다. 기본 NACL의 규칙을 한 번이라도 수정했다면 자동 추가가 일어나지 않으므로 직접 넣어야 한다.

## AWS CLI로 NACL 만들기

생성, 규칙 추가, 서브넷 연결 순서로 진행한다. 커스텀 NACL은 처음에 전부 차단하므로 연결은 반드시 마지막이다.

```bash
VPC_ID=vpc-0123456789abcdef0
SUBNET_ID=subnet-0123456789abcdef0

NACL_ID=$(aws ec2 create-network-acl --vpc-id "$VPC_ID" \
  --query 'NetworkAcl.NetworkAclId' --output text)

# 인바운드: 차단 대역을 앞 번호에 둔다
aws ec2 create-network-acl-entry --network-acl-id "$NACL_ID" --ingress \
  --rule-number 50 --protocol -1 --cidr-block 192.0.2.0/24 --rule-action deny

aws ec2 create-network-acl-entry --network-acl-id "$NACL_ID" --ingress \
  --rule-number 110 --protocol tcp --port-range From=443,To=443 \
  --cidr-block 0.0.0.0/0 --rule-action allow

aws ec2 create-network-acl-entry --network-acl-id "$NACL_ID" --ingress \
  --rule-number 111 --protocol tcp --port-range From=443,To=443 \
  --ipv6-cidr-block ::/0 --rule-action allow

# 아웃바운드: 클라이언트에게 돌아가는 응답
aws ec2 create-network-acl-entry --network-acl-id "$NACL_ID" --egress \
  --rule-number 120 --protocol tcp --port-range From=1024,To=65535 \
  --cidr-block 0.0.0.0/0 --rule-action allow

aws ec2 create-network-acl-entry --network-acl-id "$NACL_ID" --egress \
  --rule-number 121 --protocol tcp --port-range From=1024,To=65535 \
  --ipv6-cidr-block ::/0 --rule-action allow
```

이 예시는 443 요청을 받고 응답하는 규칙만 담았다. 서버가 외부를 호출한다면 아웃바운드 443과 인바운드 임시 포트도 넣는다.

서브넷 연결은 기존 연결을 교체하는 방식이라 현재 association ID가 필요하다.

```bash
ASSOC_ID=$(aws ec2 describe-network-acls \
  --filters Name=association.subnet-id,Values="$SUBNET_ID" \
  --query "NetworkAcls[0].Associations[?SubnetId=='$SUBNET_ID'].NetworkAclAssociationId" \
  --output text)

aws ec2 replace-network-acl-association \
  --association-id "$ASSOC_ID" --network-acl-id "$NACL_ID"
```

교체 전에 기존 NACL ID를 적어둔다. 문제가 생기면 같은 명령으로 되돌리는데, 교체할 때 association ID가 새로 발급되므로 다시 조회해야 한다.

## 어디에 어떤 규칙을 둘 것인가

평소 접근 제어는 SG로 하고 NACL은 기본 상태로 둔다. NACL까지 촘촘하게 관리하면 포트를 하나 열 때마다 양방향 규칙과 번호를 같이 맞춰야 하고, 빠뜨리면 타임아웃만 남는다.

NACL을 꺼내는 경우는 정해져 있다.

- **특정 IP 차단**: SG에는 Deny가 없다. 다만 NACL은 패킷의 출발지 IP만 본다. ALB 뒤에 있는 앱 서브넷에서는 출발지가 ALB의 IP라서 클라이언트 IP를 막아도 걸리지 않는다. ALB가 있는 서브넷의 NACL에 넣거나 WAF IP 세트를 쓴다.
- **서브넷 사이 격리**: DB 서브넷에 앱 서브넷 CIDR만 허용해 두면, 누군가 SG를 `0.0.0.0/0`으로 열어도 NACL이 한 번 더 막는다.
- **긴급 격리**: 낮은 번호에 전체 Deny를 넣어 서브넷을 외부와 끊는다. IPv6를 쓴다면 `::/0` Deny도 필요하고, 같은 서브넷 내부 통신은 여전히 남는다.

차단할 IP가 계속 늘어나는 상황에는 NACL이 맞지 않는다. 방향별 기본 20개는 금방 차고, 한도를 올려도 40개까지다.

## 연결이 안 될 때

VPC Flow Logs로 요청이 도착했는지, 응답이 나갔는지부터 본다. 외부에서 서버로 들어오는 연결의 진단 순서다.

```mermaid
flowchart TD
    S[연결 실패] --> Q1{Flow Logs에<br/>요청 기록이 있는가}
    Q1 -->|없음| A1[라우팅, 퍼블릭 IP, DNS,<br/>클라이언트 쪽 방화벽 확인]
    Q1 -->|REJECT| A2[SG 인바운드와<br/>NACL 인바운드를 둘 다 확인]
    Q1 -->|ACCEPT| Q2{응답 기록은<br/>어떤가}
    Q2 -->|REJECT| A3[NACL 아웃바운드<br/>임시 포트 규칙 확인]
    Q2 -->|없음| A4[프로세스 LISTEN 여부와<br/>OS 방화벽 확인]
    Q2 -->|ACCEPT| A5[돌아가는 경로와<br/>애플리케이션 로그 확인]
```

### Flow Logs 읽기

REJECT만 수집하면 요청이 허용됐는지 알 수 없다. 진단용이면 `ALL`로 켠다.

```bash
aws ec2 create-flow-logs \
  --resource-type NetworkInterface \
  --resource-ids eni-0123456789abcdef0 \
  --traffic-type ALL \
  --max-aggregation-interval 60 \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs \
  --deliver-logs-permission-arn arn:aws:iam::123456789012:role/flow-logs-role
```

`action` 필드에는 ACCEPT와 REJECT만 찍힌다. SG가 막았는지 NACL이 막았는지는 나오지 않는다. 요청과 응답 레코드를 짝지어 추정해야 한다. 기본 포맷에서 출발지, 목적지, 포트, action만 남기면 이런 모양이다.

```
srcaddr       dstaddr       srcport  dstport  action
203.0.113.10  10.0.1.20     50000    80       ACCEPT
10.0.1.20     203.0.113.10  80       50000    REJECT
```

요청이 ACCEPT라면 SG 인바운드와 NACL 인바운드를 모두 통과했다. SG는 추적 중인 연결의 응답을 자동으로 허용하므로, 응답의 REJECT는 NACL 아웃바운드로 좁혀진다.

| 연결 방향 | 요청 | 응답 | 의심할 곳 |
|------|------|------|------|
| 외부 → 서버 | ACCEPT | REJECT | NACL 아웃바운드 임시 포트 |
| 서버 → 외부 | ACCEPT | REJECT | NACL 인바운드 임시 포트 |
| 어느 쪽이든 | REJECT | 없음 | SG 또는 NACL. 로그만으로는 구분 불가 |

추정이라는 점은 기억해 둔다. 연결 추적이 만료된 뒤 늦게 도착한 패킷도 REJECT로 남을 수 있으니, 한두 건이 아니라 새 연결에서 반복되는지를 본다.

요청부터 REJECT라면 규칙을 직접 대조하거나 [VPC Reachability Analyzer](VPC_Reachability_Analyzer.md)를 돌린다. 이쪽은 경로를 막은 구성 요소를 짚어준다. 로그 필드와 쿼리 방법은 [VPC Flow Logs](VPC_Flow_Logs.md)에 정리되어 있다.

## 참고

- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Security group connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
