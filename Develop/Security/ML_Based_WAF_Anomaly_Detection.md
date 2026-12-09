---
title: ML 기반 WAF 이상 탐지, 시그니처와 갈리는 지점과 운영에서 깨지는 곳
tags: [security, ai, aws, cdn, monitoring, observability, backend]
updated: 2026-12-09
---

# ML 기반 WAF 이상 탐지, 시그니처와 갈리는 지점과 운영에서 깨지는 곳

시그니처 기반 WAF는 틀려도 어디서 틀렸는지가 로그에 남는다. 룰 ID가 찍히고, 어느 파라미터의 어느 문자열에 매치됐는지 보인다. 오탐이면 그 룰을 Count로 내리거나 그 파라미터만 예외로 빼면 끝난다. ML 기반 판정은 이 구조가 없다. 로그에는 점수 하나나 라벨 몇 개가 남고, 그 숫자가 왜 그 값인지는 제품 밖에서 알 방법이 거의 없다. 정확도가 시그니처보다 높은지 낮은지는 두 번째 문제고, 틀렸을 때 고칠 손잡이가 다르다는 것이 운영에서는 더 크게 작용한다.

이 문서는 시그니처 방식과 ML 방식이 각각 무엇을 보는지 비교하고, ML을 붙인 뒤 실제로 문제가 되는 세 가지(학습 구간에 섞인 트래픽, 배포·이벤트 때 오탐 폭증, 판정 근거를 설명하지 못해 막히는 CS)를 다룬다. 이어서 차단 전에 Count/shadow 모드로 몇 주를 돌리는 절차, AWS Bot Control Targeted·ATP·ACFP와 Cloudflare bot score·attack score가 각각 무엇을 보는지, WAF 로그에서 직접 이상치를 뽑는 Python 예제와 그 한계를 정리한다. 제품 내부 동작은 공개된 문서와 내가 돌려 본 범위까지만 쓰고, 확인하지 못한 부분은 마지막 절에 따로 적었다.

## 시그니처 룰과 ML 점수가 보는 것

시그니처 룰은 요청 하나를 본다. 정규식이나 토큰 패턴이 요청의 특정 필드에 있는지만 판단하고, 앞뒤 요청은 보지 않는다. `' OR 1=1--`은 몇 번째 요청이든 똑같이 걸린다. 이미 알려진 공격 문자열에는 확실하고, 문자열을 바꾼 변형이나 문자열에 이상이 없는 공격(느린 스크래핑, 유출 자격증명으로 정상 형태의 로그인 시도)에는 약하다.

ML 기반 탐지는 보통 세 가지를 본다.

| 신호 | 보는 단위 | 잡으려는 것 | 약한 곳 |
|---|---|---|---|
| 요청 빈도 | 경로·IP·세션별 시간당 요청 수 | 스크래핑, 스터핑, 분산 트래픽 | 정상 트래픽이 갑자기 몰릴 때 구분이 안 된다 |
| 파라미터 분포 | 파라미터 이름, 값 길이, 문자 구성 | 시그니처에 없는 인젝션 변형, 비정상 페이로드 | 새 기능 배포로 분포가 바뀌면 오탐 |
| 세션 행위 | 한 세션 안의 경로 순서, 간격, 토큰 재사용 | 자동화 도구, 계정 탈취 | 클라이언트가 브라우저가 아니면 기준 자체가 맞지 않는다 |

시그니처는 결정적이고 ML은 확률적이라는 차이가 판정 구조에도 그대로 나온다. 시그니처는 매치되면 바로 액션을 정해도 되지만, ML 점수는 어디서 자를지 임계값을 사람이 정해야 한다. 그 임계값이 이 문서 대부분의 문제가 시작되는 자리다.

## 판정 파이프라인

실제 운영 구성은 시그니처와 ML을 번갈아 쓰지 않고 순서대로 겹친다. 시그니처가 확실한 공격을 먼저 걸러내고, 통과한 요청에 ML 점수나 라벨이 붙고, 임계값이 액션을 고른다. 도식에서 볼 것은 Count 노드다. Count는 통과 처리하는 액션이라 거기서 끝나지 않고 뒤따르는 규칙이 이어서 평가한다.

```mermaid
flowchart LR
    REQ["요청"] --> SIG{"시그니처 룰<br/>SQLi, XSS, 정규식"}
    SIG -- "매치" --> BLK1["Block<br/>룰 ID가 로그에 남는다"]
    SIG -- "불일치" --> ML["ML 점수 또는 라벨<br/>bot score, attack score,<br/>Targeted 라벨"]
    ML --> TH{"임계값"}
    TH -- "확실한 구간" --> BLK2["Block"]
    TH -- "중간 구간" --> CH["Challenge<br/>브라우저 경로만"]
    TH -- "경계 구간" --> CNT["Count<br/>로그만 남기고 다음 규칙으로"]
    TH -- "낮은 구간" --> ALW["Allow"]
    CNT --> NEXT["뒤따르는 규칙 평가"]
```

점수 방향이 제품마다 반대라는 점을 먼저 알아 둬야 한다. Cloudflare의 bot score와 attack score는 낮을수록 자동화·공격에 가깝다. 1이 가장 의심스럽고 99가 가장 정상이다. AWS는 점수가 아니라 라벨(`...:coordinated_activity:high`처럼 등급이 이름에 들어간다)을 붙이고, 그 라벨을 뒤따르는 규칙이 읽는다. 규칙을 쓸 때 부등호 방향을 거꾸로 쓰면 정상 사용자 전체를 차단하는 규칙이 되는데, 이런 실수는 Count로 먼저 돌렸다면 첫날 지표에서 드러난다.

## ML이 보는 세 가지 신호

### 요청 빈도

가장 단순하고 가장 많이 쓰이는 신호다. 경로별로 평소 몇 건이 오는지를 기준선으로 잡고 거기서 벗어난 정도를 본다. 로그인 경로가 평소 5분에 30건인데 300건이 오면 눈에 띈다. 문제는 정상 트래픽도 같은 모양으로 벗어난다는 점이다. 푸시 알림을 보내면 로그인·메인 API 호출이 수 분 안에 몰리고, 그래프로는 스터핑과 구분이 안 된다. 구분하는 것은 빈도가 아니라 실패율, 요청 간 간격의 규칙성, 계정 분포 같은 다른 신호다. 빈도 단독 임계값은 Challenge까지만 연결하는 것이 안전하다.

### 파라미터 분포

파라미터 이름 집합, 값의 길이, 문자 종류(영숫자 비율, 특수문자 비율)의 분포를 기준선으로 잡는다. 시그니처가 모르는 변형 페이로드는 길이나 문자 구성이 평소 값과 달라서 걸리는 경우가 많다. 반대로 정상 요청이 걸리는 대표 사례는 HTML 에디터, 코드 스니펫 입력창, SQL 비슷한 검색어(`select`, `union`이 들어간 기술 블로그 검색)다. 이런 엔드포인트는 기준선을 만들 때부터 값 분포가 넓어서 이상치와 정상의 경계가 흐릿하다. 이 경로들은 ML 점수 규칙에서 제외하거나 별도 임계값을 둔다.

### 세션 행위

한 세션이 어떤 순서로 어떤 경로를 부르는지 본다. 사람은 메인 페이지를 거쳐 목록, 상세로 가고 봇은 상세 API만 연속으로 부른다. 토큰 재사용, 브라우저 지문과 헤더 불일치도 여기에 속한다. 이 신호는 클라이언트에 토큰을 심어야 의미가 있다. 토큰이 없는 모바일 네이티브 앱, 서버 간 호출, 웹훅 수신 경로는 정상인데도 "브라우저가 아닌 클라이언트"로 분류될 수 있다. 세션 행위 기반 규칙은 적용 경로를 사람이 쓰는 웹 화면 쪽으로 좁혀서 걸어야 한다.

## 학습 기간에 섞인 트래픽

벤더가 제공하는 ML 모델이 우리 사이트의 트래픽을 기준선으로 쓰는지는 공개 문서만으로 확정하기 어렵다. 사이트별 기준선을 쓰는 구성 요소가 있다고 가정하고 계획하는 쪽이 비용이 낮다. 쓰지 않는다 해도 shadow 기간은 임계값을 정하는 데 필요하다. 그리고 직접 만든 이상 탐지(z-score, isolation forest 등)는 기준선이 전적으로 우리 로그에서 나온다.

기준선이 오염되는 경로는 네 가지다.

첫째는 상시 봇이다. 스크래퍼가 몇 주째 하루 일정량을 긁고 있으면 기준선은 그 양을 정상으로 포함한다. 그 뒤로는 같은 패턴이 이상치가 되지 않는다. 미탐이 생기는데, 기준선에 흡수됐다는 사실 자체가 대시보드에서는 보이지 않는다.

둘째는 기준선 구간에 낀 인시던트다. 스터핑이 한 번 지나간 구간이 기준선에 들어가면 표준편차가 커져서 임계값이 느슨해진다. 같은 공격이 두 번째로 오면 기준선이 넓어서 덜 튀어 보인다. 아래 Python 예제에서 이 현상을 숫자로 확인한다.

셋째는 캠페인 구간이다. 이벤트 주간 트래픽이 기준선에 들어가면 평소 수준이 높게 잡히고, 이벤트가 끝나 트래픽이 정상으로 돌아오면 이번에는 "급감"이 이상치로 올라온다. 이상 탐지를 쓰는 곳에서 의외로 자주 보는 알림이다.

넷째는 합성 트래픽이다. 로드 테스트, 외부 모니터링 서비스의 헬스체크, 보안팀의 취약점 스캔이 기준선 기간에 있었다면 전부 정상 패턴으로 학습된다. 로드 테스트 시각은 기록해 두고 기준선 계산에서 마스킹해야 한다.

대응은 단순하다. 기준선 구간을 정할 때 알려진 사건(인시던트, 캠페인, 로드 테스트)을 서비스 달력에서 뽑아 제외하고, 평균·표준편차 대신 중앙값·MAD처럼 이상치 한두 개에 덜 흔들리는 통계를 쓰고, 같은 요일 같은 시각끼리 비교한다. 수요일 오후를 일요일 새벽 기준선과 비교하면 매주 오탐이 나온다.

## 배포와 이벤트 때 터지는 오탐

기준선은 과거 트래픽의 모양이다. 배포는 그 모양을 바꾼다. 새 엔드포인트는 기준선에 경로 자체가 없고, 새 파라미터는 이름이 처음 보이는 값이고, 모바일 앱 새 버전은 TLS 지문과 헤더 조합이 달라질 수 있다. ML 판정에서 "처음 보는 것"은 대개 이상치 쪽으로 점수를 받는다.

```mermaid
flowchart TD
    DEP["배포<br/>새 엔드포인트, 새 파라미터,<br/>앱 새 버전"] --> NEW["기준선에 없는 패턴"]
    EVT["이벤트, 푸시 알림<br/>동시 접속 급증"] --> VOL["평소 대비 빈도 급등"]
    NEW --> SC["점수 하락 또는 이상 라벨"]
    VOL --> SC
    SC --> TH{"임계값 도달"}
    TH -- "Challenge 구간" --> API["API 호출에 HTML 인터스티셜 응답<br/>클라이언트 JSON 파싱 에러"]
    TH -- "Block 구간" --> CS["CS 문의 폭증"]
    API --> CS
```

도식의 중간 노드가 중요하다. Challenge는 브라우저에서 JS를 실행해 풀어야 하는 인터스티셜이라, `fetch`나 XHR로 부르는 API 경로에 걸리면 클라이언트는 JSON 대신 HTML을 받아 파싱에 실패한다. 화면에서는 "오류가 발생했습니다"로만 보인다. 오탐의 영향이 차단보다 더 지저분하게 퍼지는 경우다. API 경로에는 Challenge를 걸지 않거나, 걸더라도 클라이언트가 토큰을 먼저 받는 구조(JS SDK)로 만들어 놓은 다음에 켠다.

이벤트·배포 때 현실적으로 할 수 있는 방법은 세 가지다. 배포 일정과 마케팅 일정을 보안 쪽도 볼 수 있게 공유한다. 큰 이벤트 당일에는 Block 구간을 Challenge나 Count로 한 단계 내리는 변경을 미리 정해 두고 코드 리뷰를 거쳐 반영한다(콘솔에서 즉흥으로 바꾸면 이후에 원복을 잊는다). 배포 직후 몇 시간은 새 경로에 대한 Count 라벨 건수와 Block 건수를 같이 본다.

## 근거를 설명하지 못하는 판정

사용자가 "로그인이 안 된다"고 문의했고, 그 원인이 WAF Block이면 CS는 두 가지를 알고 싶어 한다. 정말 우리 쪽 차단이 맞는지, 왜 차단됐는지. 시그니처 룰이면 룰 ID로 "이 입력값에 SQL 구문 비슷한 문자열이 있었다"고 답할 수 있다. ML 점수는 "자동화 가능성이 높다고 판정됐다"가 전부이고, 어떤 특징이 영향을 줬는지는 대부분의 제품에서 노출되지 않는다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant W as WAF
    participant C as CS 담당
    participant D as 개발자
    U->>W: 로그인 요청
    W-->>U: 403 차단 페이지
    U->>C: 로그인이 안 된다고 문의
    C->>D: 시각, 계정, 스크린샷 전달
    D->>W: 요청 ID로 WAF 로그 조회
    W-->>D: 룰 ID 없이 점수 또는 라벨만 존재
    D-->>C: 자동화 의심 판정, 구체 사유 불명
    C-->>U: 원인을 설명하지 못하고 재시도 안내
```

이 흐름이 막히는 곳은 개발자가 로그를 찾는 단계다. 사용자의 차단 화면에 요청 식별자가 없으면 시각과 IP로 로그를 뒤져야 하는데, 모바일 통신사 CGNAT 뒤의 IP는 수천 명이 공유해서 특정이 안 된다. 그래서 먼저 응답에 식별자를 남긴다. Cloudflare는 응답 헤더 `cf-ray`의 Ray ID로 Security Events를 검색할 수 있고, AWS WAF는 사용자 정의 차단 응답(custom response)에 본문과 헤더를 넣을 수 있어서 차단 페이지에 요청 ID를 보여 주도록 만들 수 있다. CloudFront 앞이라면 응답의 `x-amz-cf-id`가 WAF 로그의 `httpRequest.requestId`와 이어지는 것으로 알고 있는데, 환경마다 한 번 직접 대조해 보고 쓴다.

설명 불가 문제를 줄이는 방식은 판정 구조에서 나온다. ML 점수 단독으로는 Block하지 않는다. 점수가 낮고 동시에 결정적인 근거(특정 시그니처 매치, 유출 자격증명 일치 같은 구체적인 라벨, 헤더 불일치)가 하나 더 있을 때만 Block하고, 점수만 걸리는 구간은 Challenge나 Count에 둔다. 이렇게 하면 차단된 건은 항상 "무엇 때문에"를 한 줄로 말할 수 있다. 점수만으로 걸린 사용자는 Challenge를 통과하면 되므로 CS 문의가 생기는 빈도 자체도 줄어든다.

CS가 쓸 임시 예외 절차도 필요하다. 사용자 계정이나 IP 하나를 일정 시간(예: 1시간) 허용하는 규칙을 개발자 요청 없이 운영 도구에서 만들 수 있게 하되, 만료 시간을 강제하고 누가 만들었는지 로그를 남긴다. 만료 없는 예외는 6개월 뒤에 공격자가 쓰는 우회로가 된다.

## Count 모드로 몇 주 돌리는 절차

차단 규칙을 켜기 전에 Count(AWS) 또는 Log(Cloudflare, 요금제에 따라 액션 지원 범위가 다르다)로 돌린다. 기간은 최소 2주 이상이고, 월말 정산·주말 피크·정기 배포가 한 번씩은 지나가는 길이로 잡는다. 서비스에 월 단위 주기가 있으면 한 달을 본다.

```mermaid
stateDiagram-v2
    state "Count 관찰" as C
    state "점수 분포 검토" as R
    state "Challenge" as H
    state "Block" as B
    [*] --> C
    C --> R : 로그 2주 이상 수집
    R --> C : 이벤트와 겹쳐 기간 연장
    R --> H : 중간 구간, 브라우저 경로만
    H --> B : 확실한 구간과 결정적 근거 동시 충족
    H --> C : 오탐 접수
    B --> C : 규칙 버전 변경 또는 대형 이벤트 전
```

주차별로 하는 일은 다음과 같다.

| 시기 | 하는 일 | 보는 것 |
|---|---|---|
| 0주차 | 전체 요청 로그 켜기, 서비스 달력 정리 | 로그에 점수·라벨이 실제로 남는지 |
| 1~2주 | Count로만 운영, 조치 없음 | 점수·라벨 분포, 경로별·클라이언트 종류별 비율 |
| 3주 | 상위 구간을 샘플링해 사람이 확인 | 정상 서버 간 호출, 파트너 API, 모니터링 도구가 섞였는지 |
| 3~4주 | 브라우저 경로에만 Challenge | Challenge 통과율, 통과 못 한 요청의 UA·경로 |
| 4주 이후 | 확실한 구간 + 결정적 근거에만 Block | Block 건수의 일별 추이, CS 문의 |

첫 주에 해 두는 일 중 놓치기 쉬운 것이 로그 수집이다. AWS WAF 콘솔의 샘플 요청 화면은 최근 일부 요청만 보여 주기 때문에 근거 자료로 쓸 수 없다. 로깅을 켜서 CloudWatch Logs, S3, Firehose 중 하나로 보내야 한다. 로그의 `nonTerminatingMatchingRules`에 Count로 매치된 규칙이, `labels`에 붙은 라벨이 남는다. 비용은 요청량에 비례하므로, 처음에는 전량 수집하고 분석이 끝나면 로깅 필터로 줄이는 순서가 낫다.

3주차의 사람 확인이 이 절차에서 가장 오래 걸린다. 점수가 가장 나쁜 상위 구간 몇백 건을 뽑아 UA, 경로, IP 대역, 요청 간격을 본다. 여기서 흔히 나오는 정상 트래픽은 파트너사 서버 호출, 결제 대행사 콜백, 외부 모니터링, 사내 배치다. 이들은 ML 점수 규칙 앞에 명시적 허용 규칙(IP 집합이나 헤더 기반)을 두고 점수 판정을 건너뛰게 한다.

Block으로 올린 뒤에도 Count로 되돌아가는 화살표를 지우면 안 된다. 벤더가 규칙 그룹 버전을 올리거나(버전을 고정할 수 있는 규칙 그룹이면 고정하고, 올릴 때마다 Count로 먼저 본다), 대형 이벤트가 잡혀 있으면 한 단계 내린다.

## AWS Bot Control Targeted, ATP, ACFP

세 가지 모두 AWS 관리형 규칙 그룹이고, 규칙 그룹이 라벨을 붙이고 뒤따르는 규칙이 액션을 정하는 구조는 같다. Bot Control의 Common 단계는 UA·IP 같은 요청 속성으로 봇 종류를 분류하는 시그니처 성격이라 이 문서의 대상이 아니다. 라벨 체이닝과 JSON 설정은 [WAF Bot Control](../Cloud/AWS/Security/WAF_Bot_Control.md)에 있다.

| 규칙 그룹 | 무엇을 보는가 | 오탐이 나는 곳 |
|---|---|---|
| Bot Control Targeted | 클라이언트 토큰, 세션 단위 요청량, 헤드리스 브라우저 신호, 여러 세션에 걸친 협조적 활동(coordinated activity)을 보는 ML 기반 규칙 | JS SDK·토큰 없이 켠 경우, 모바일 앱·서버 간 호출, 푸시 이후 동시 접속 |
| ATP | 로그인 경로의 자격증명 필드, 유출 자격증명 대조, 로그인 응답의 성공·실패 | 응답 검사 설정이 서비스 실제 응답과 다른 경우, 공용 IP 뒤의 정상 로그인 실패 |
| ACFP | 가입 경로의 이메일·전화·주소 필드, 가입 시도 빈도 | 이벤트로 가입이 몰릴 때, 제휴사 일괄 가입 API |

Targeted의 ML 규칙(`TGT_ML_CoordinatedActivityLow`, `Medium`, `High`처럼 등급이 이름에 들어간 규칙)은 단일 요청이 아니라 여러 세션의 행동이 맞아 떨어지는지를 본다. 서로 다른 IP의 세션이 같은 순서로 같은 경로를 부르면 의심한다는 개념이다. 그래서 푸시 알림을 받은 수만 명이 동시에 같은 화면을 여는 상황이 협조적 활동과 겉모양이 비슷해진다. 실제로 오탐이 나는지는 서비스마다 다르고, 내가 직접 재현한 것은 아니다. Count로 이벤트 시간대의 라벨 분포를 보는 것이 가장 확실한 확인 방법이다. 판정에 쓰이는 정확한 특징과 임계값은 공개되어 있지 않다. 또 ML 분석에는 트래픽을 모으는 시간이 필요하고 모으는 동안은 라벨이 늦게 붙을 수 있다는 점을 전제로, 첫 요청들이 라벨 없이 통과한다고 보고 설계한다. 정확한 지연 시간은 확인하지 못했다.

관리형 규칙 그룹과 내 규칙이 어떻게 이어지는지 보여 주는 도식이다. 규칙 그룹은 Count로 라벨만 붙이고, 액션은 뒤따르는 규칙이 라벨을 읽어 정한다.

```mermaid
flowchart LR
    REQ["요청"] --> GRP["관리형 규칙 그룹<br/>Targeted, ATP, ACFP"]
    GRP --> LBL["라벨 부착<br/>예: coordinated_activity:high"]
    LBL --> MY["내 규칙<br/>라벨 매치 + 경로 조건"]
    MY --> ACT{"액션"}
    ACT --> CNT["Count"]
    ACT --> CHL["Challenge"]
    ACT --> BLK["Block"]
    LBL -.-> LOG["WAF 로그 labels 필드"]
    CNT -.-> LOG2["nonTerminatingMatchingRules"]
```

ATP는 [WAF Bot Control](../Cloud/AWS/Security/WAF_Bot_Control.md#atp-account-takeover-prevention)에서 다룬 것처럼 응답 검사 설정이 어긋나면 ATP가 보는 성공·실패가 현실과 달라진다. 상태 코드 200에 본문으로 실패를 알리는 API라면 `SuccessCodes`만 맞춰서는 안 되고 본문 조건을 같이 써야 한다. ML 점수 문제라기보다 입력이 틀린 경우라서, ATP에서 오탐·미탐이 나면 모델보다 `RequestInspection`과 `ResponseInspection` 값을 먼저 의심한다.

ACFP는 가입 경로에 대해 ATP와 비슷한 구조로 동작한다. 가입 경로와 이메일·전화 필드의 위치를 알려 줘야 하고, 그 필드로 가입 시도의 패턴을 본다. 라벨 이름과 각 라벨의 판정 근거는 규칙 그룹 설명을 읽는 것이 정확하다. 기억에 의존하지 않고 현재 계정에서 쓸 수 있는 규칙과 라벨 목록을 CLI로 뽑아 확인한다.

```bash
aws wafv2 describe-managed-rule-group \
  --vendor-name AWS \
  --name AWSManagedRulesACFPRuleSet \
  --scope REGIONAL
```

응답의 `Rules`와 `AvailableLabels`가 이 계정·리전에서 실제로 쓸 수 있는 규칙과 라벨이다. 이 목록을 Count 기간의 로그 분석에서 `labels` 필드와 대조하면 어떤 라벨이 얼마나 붙는지 보인다.

## Cloudflare bot score와 attack score

Cloudflare는 AWS와 달리 숫자 점수를 규칙 표현식에 직접 노출한다. 임계값을 우리가 정하는 구조라 오탐도 임계값에서 나온다.

bot score(`cf.bot_management.score`)는 1~99 범위이고 1이 자동화, 99가 사람에 가깝다. 문서는 1을 자동화로 확정된 경우, 2~29를 자동화 가능성이 높은 구간, 30 이상을 사람일 가능성이 높은 구간으로 나눈다. 판정에는 휴리스틱, 머신러닝 모델, 행위 분석 등 여러 엔진이 쓰이고, 어떤 엔진이 걸렸는지는 `cf.bot_management.detection_ids`로 일부 확인할 수 있다. 검증된 봇(검색엔진 등)은 점수와 별도 필드(`cf.bot_management.verified_bot`)로 분리되어 있어서 규칙에서 따로 제외해야 한다. 흔히 쓰는 형태는 다음과 같다.

```text
(cf.bot_management.score lt 30
 and not cf.bot_management.verified_bot
 and not cf.bot_management.static_resource)
```

이 임계값에서 오탐이 나는 대표 경우는 브라우저가 아닌 정상 클라이언트다. 네이티브 모바일 앱, 파트너 서버, cURL로 호출하는 사내 도구는 자동화가 본업이라 낮은 점수를 받는 일이 많다. 그 경로까지 같은 규칙으로 묶으면 정상 호출이 차단된다. API 경로와 웹 화면 경로의 규칙을 나누고, API 쪽은 API 키·mTLS 같은 다른 신원 수단으로 허용 규칙을 앞에 둔다. 점수가 계산되지 않은 요청에 어떤 값이 들어가는지(0으로 들어간다는 내용을 본 적이 있다)도 규칙을 쓰기 전에 Security Events에서 직접 확인한다. 0이 `lt 30`에 포함되기 때문에, 점수 없는 요청이 전부 걸릴 수 있다.

attack score(`cf.waf.score`)도 1~99이고 낮을수록 공격에 가깝다. 하위 점수 `cf.waf.score.sqli`, `cf.waf.score.xss`, `cf.waf.score.rce`가 따로 있고, `cf.waf.score.class`는 점수를 `attack`, `likely_attack`, `likely_clean`, `clean` 네 구간으로 묶은 값이다. 문서의 예시 구간은 1~20이 attack, 21~50이 likely attack이다. 규칙은 `cf.waf.score le 20`처럼 쓴다. 20 이하는 시그니처가 놓치는 변형 페이로드를 잡는 데 쓰고, 21~50 구간은 오탐이 늘어나는 곳이라 Log나 Challenge에 둔다.

오탐은 시그니처와 같은 곳에서 난다. 입력 자체가 코드나 마크업인 경로다. 댓글에 `<script>` 예제를 붙여 넣는 기술 블로그, SQL을 입력받는 관리자 쿼리 도구, 템플릿 에디터가 그렇다. attack score 규칙을 전역에 걸지 않고 이 경로들을 표현식에서 제외하거나 별도 임계값을 쓴다.

두 점수의 공통 한계는 설명이다. 점수가 왜 그 값인지의 개별 특징은 노출되지 않는다. 그래서 앞에서 정한 대로 점수 단독으로 Block하지 않고, Security Events에서 한 건을 열어 점수와 걸린 엔진을 같이 기록해 두는 정도가 CS 대응에서 말할 수 있는 최대치다.

두 점수의 구간을 나란히 놓은 도식이다. 둘 다 1에 가까울수록 자동화·공격이고, 본문에서 인용한 구간 경계(30, 20, 50)만 적었다.

```mermaid
flowchart LR
    subgraph BOT["bot score"]
        direction TB
        B1["1<br/>자동화로 확정"]
        B2["2~29<br/>자동화 가능성 높음"]
        B3["30 이상<br/>사람일 가능성 높음"]
        B1 --> B2 --> B3
    end
    subgraph ATK["attack score"]
        direction TB
        A1["1~20<br/>attack"]
        A2["21~50<br/>likely attack"]
        A3["51 이상<br/>likely clean, clean"]
        A1 --> A2 --> A3
    end
    BOT -.-> ACT1["verified_bot 제외 후<br/>Challenge 또는 Block 후보"]
    ATK -.-> ACT2["20 이하만 Block 후보<br/>21~50은 Log나 Challenge"]
```

## 오탐과 미탐이 나는 지점

시그니처와 ML은 틀리는 곳이 서로 다르다. 둘을 겹쳐 쓰는 이유도 여기에 있다.

| 상황 | 시그니처 | ML 점수 |
|---|---|---|
| 알려진 공격 문자열 | 걸린다 | 대개 걸린다 |
| 문자열만 바꾼 변형 | 놓칠 수 있다 | 분포가 다르면 걸린다 |
| 정상 형태로 느리게 하는 스크래핑 | 놓친다 | 세션 행위·빈도 신호에 따라 다르다 |
| 코드·SQL을 입력받는 정상 경로 | 오탐 | 오탐 |
| 푸시·이벤트로 인한 동시 접속 | 영향 없음 | 빈도·협조적 활동 신호에서 오탐 |
| 새 배포로 바뀐 파라미터 | 영향 없음 | 분포 변화로 오탐 |
| 기준선에 섞인 상시 봇 | 영향 없음 | 정상으로 학습되어 미탐 |
| 브라우저가 아닌 정상 클라이언트 | 영향 없음 | 낮은 점수로 오탐 |
| 오탐 발생 시 대응 | 룰 ID로 예외 | 임계값 조정, 경로 제외 |

표에서 보듯 시그니처의 약점은 알려지지 않은 변형과 정상 형태의 공격이고, ML의 약점은 환경이 바뀌는 순간과 기준선이 오염된 상태다. 시그니처는 환경이 바뀌어도 판정이 그대로이고, ML은 환경이 바뀔 때마다 판정이 흔들린다. 그래서 파이프라인의 앞쪽(시그니처)이 확실한 공격을 책임지고, ML은 시그니처가 못 보는 구간을 Count·Challenge로 채우는 역할을 맡기는 것이 안전하다.

## WAF 로그로 직접 이상치 뽑기

벤더 점수와 별개로 로그에서 경로별 요청 빈도의 이상치를 직접 뽑아 보면 두 가지를 얻는다. Count 기간에 벤더 라벨이 붙은 시각과 내 이상치가 겹치는지 대조할 수 있고, 벤더 점수가 모르는 사이트 고유의 패턴(특정 경로만 몰림)을 볼 수 있다.

입력은 AWS WAF 로그의 JSON Lines(`timestamp`는 밀리초, `httpRequest.uri`에 경로)다. 숫자와 UUID는 `{id}`로 치환해서 `/orders/12345`와 `/orders/67890`이 하나의 경로로 합쳐지게 한다. 5분 창으로 경로별 건수를 세고, 직전 2시간(24개 창)을 기준선으로 z-score를 구한다. 평균·표준편차 기반의 일반 z-score와 중앙값·MAD 기반의 robust z-score를 같이 계산해서 기준선 오염의 영향을 비교한다.

아래 도식은 스크립트가 로그 한 줄을 이상치 판정까지 끌고 가는 순서다. 마름모 두 개가 판정에서 제외되는 조건이고, 마지막 분기에서 두 z-score 중 하나라도 넘으면 출력된다.

```mermaid
flowchart TD
    LOG["WAF 로그 JSON Lines"] --> NORM["경로 정규화<br/>숫자와 UUID를 id 자리표시자로 치환"]
    NORM --> WIN["5분 창으로 경로별 건수 집계"]
    WIN --> BASE["직전 24개 창을 기준선으로 선택"]
    BASE --> FILL{"기준선 창 중 절반 이상에<br/>요청이 있는가"}
    FILL -- "아니오" --> SKIP1["판정 제외"]
    FILL -- "예" --> MEAN{"기준선 평균이 MIN_MEAN 이상인가"}
    MEAN -- "아니오" --> SKIP2["판정 제외"]
    MEAN -- "예" --> Z["classic z와 robust z 계산"]
    Z --> LIM{"둘 중 하나가 Z_LIMIT 초과"}
    LIM -- "예" --> OUT["이상치로 출력"]
    LIM -- "아니오" --> PASS["정상"]
```

```python
import json, re, sys, statistics
from collections import defaultdict

WINDOW_MS = 5 * 60 * 1000
BASELINE_WINDOWS = 24      # 직전 2시간
MIN_MEAN = 20              # 평균 요청 수가 이보다 작은 경로는 판정하지 않는다
Z_LIMIT = 4.0

ID_SEG = re.compile(r"/(\d+|[0-9a-f]{8}-[0-9a-f-]{27})(?=/|$)")

def normalize(uri):
    return ID_SEG.sub("/{id}", uri.split("?", 1)[0])

def load(path):
    buckets = defaultdict(lambda: defaultdict(int))   # path -> window -> count
    for ln in open(path):
        r = json.loads(ln)
        w = r["timestamp"] // WINDOW_MS
        buckets[normalize(r["httpRequest"]["uri"])][w] += 1
    return buckets

def robust_z(x, history):
    med = statistics.median(history)
    mad = statistics.median(abs(h - med) for h in history) or 1.0
    return 0.6745 * (x - med) / mad

def classic_z(x, history):
    sd = statistics.pstdev(history) or 1.0
    return (x - statistics.fmean(history)) / sd

def scan(buckets):
    out = []
    for p, wins in buckets.items():
        keys = sorted(wins)
        for i, w in enumerate(keys):
            hist = [wins.get(k, 0) for k in range(w - BASELINE_WINDOWS, w)]
            if sum(1 for k in range(w - BASELINE_WINDOWS, w) if k in wins) < BASELINE_WINDOWS // 2:
                continue
            if statistics.fmean(hist) < MIN_MEAN:
                continue
            x = wins[w]
            zc, zr = classic_z(x, hist), robust_z(x, hist)
            if zc > Z_LIMIT or zr > Z_LIMIT:
                out.append((w, p, x, round(statistics.fmean(hist)), round(zc, 1), round(zr, 1)))
    return sorted(out)

if __name__ == "__main__":
    buckets = load(sys.argv[1])
    t0 = min(w for wins in buckets.values() for w in wins)
    for w, p, x, mean, zc, zr in scan(buckets):
        print(f"+{(w - t0) * 5:>3}분  {p:<18} count={x:<4} base_mean={mean:<4} z={zc:<5} robust_z={zr}")
```

`python3 zscan.py waf.log`로 돌린다. 실제 로그가 아니라 직접 만든 합성 데이터로 실행한 결과다. 4개 경로(`/api/orders/{id}`, `/api/login`, `/api/search`, `/healthz`)를 6시간 동안 5분 창마다 평균 30~120건 정도로 생성하고, `/api/search`에 100~110분 구간 3개 창 동안 300건씩 추가(이벤트 트래픽 가정), `/api/login`에 300분 시점 한 창에 400건 추가(스터핑 가정)했다. 총 22,100건이다.

```text
+100분  /api/search        count=284  base_mean=67   z=6.6   robust_z=11.0
+105분  /api/search        count=398  base_mean=79   z=6.1   robust_z=17.2
+110분  /api/search        count=356  base_mean=96   z=3.3   robust_z=16.1
+115분  /api/search        count=185  base_mean=111  z=0.8   robust_z=6.9
+300분  /api/login         count=288  base_mean=32   z=41.9  robust_z=28.8
+305분  /api/login         count=175  base_mean=42   z=2.6   robust_z=16.1
```

이 출력에서 읽을 것은 세 가지다. 첫째, 이벤트 트래픽(`/api/search`)과 스터핑(`/api/login`)이 똑같이 이상치로 올라온다. 이 코드는 빈도만 보기 때문에 둘을 구분하지 못한다. 구분은 실패율이나 계정 분포 같은 별도 신호로 해야 한다. 둘째, `+115분`의 일반 z-score는 0.8이다. 앞 세 창의 이벤트 트래픽이 기준선에 들어가 평균(111)과 표준편차를 모두 키웠기 때문이고, 같은 창의 robust z는 6.9로 여전히 높다. 기준선 오염이 일반 z-score를 어떻게 무디게 만드는지가 그대로 보인다. 셋째, 스터핑 400건이 창 경계에 걸려 288건과 175건으로 나뉘었다. 두 번째 창의 일반 z-score는 2.6이라 임계값 4.0 밑이지만 robust z는 16.1이다. 창 정렬이 어긋나면 한 번의 공격이 두 개의 중간 크기 이상치로 쪼개져서, 임계값이 높은 규칙은 두 번째 창을 놓친다.

이 코드의 한계는 분명하다. 새 경로나 평소 트래픽이 적은 경로(`MIN_MEAN` 미만)는 판정에서 빠지므로 소수 요청으로 하는 공격은 못 잡는다. 시간대·요일 주기를 반영하지 않아서 월요일 아침 피크도 이상치로 뜬다. 한 사이트의 한 서비스를 가정하고 짠 것이라 서비스가 여럿이면 경로 정규화 규칙이 서비스별로 달라진다. 정규화가 틀어지면(예: `/users/me/orders`처럼 숫자가 아닌 ID, 해시 ID) 경로가 무한히 늘거나 합쳐져서 건수가 흩어진다. 실제로 쓰려면 시간대별 기준선, 알려진 이벤트 구간의 마스킹, 경로별 최소 표본, 알림 중복 제거를 붙여야 한다. 이 스크립트는 Count 기간에 벤더 라벨과 사이트 고유 패턴을 맞춰 보는 용도의 출발점이다.

## 확인한 범위

직접 실행해서 확인한 것은 Python 예제와 그 출력이다. Python 3.10.12, 표준 라이브러리만 썼고 합성 로그 22,100건으로 돌렸다. 실제 운영 로그로는 돌려 보지 않았다.

공개 문서와 이 저장소의 기존 문서를 근거로 쓴 것은 다음과 같다. AWS Bot Control Targeted가 토큰과 JS SDK에 의존한다는 점, ATP·ACFP가 경로와 필드 위치를 설정으로 받는다는 점, Cloudflare bot score·attack score의 범위와 방향(낮을수록 자동화·공격), 구간 기준 30·20·50, `verified_bot`·`static_resource` 필드의 존재는 문서 내용으로 알고 있는 것이고 실제 계정에서 설정해 재현하지는 않았다.

단정하지 않은 것은 다음과 같다. 벤더 ML 모델이 사이트별 기준선을 쓰는지와 그 학습 기간, Targeted ML 규칙이 라벨을 붙이기까지의 지연 시간, 각 점수와 라벨에 영향을 주는 입력 특징, ACFP의 세부 라벨 목록은 확인하지 못했다. 푸시 알림이나 이벤트 때 협조적 활동 라벨이 실제로 오탐을 내는지, 점수 미계산 요청이 0으로 들어가는지, CloudFront의 `x-amz-cf-id`와 WAF 로그 `requestId`가 일치하는지는 설정을 켠 환경에서 Count 기간 동안 직접 대조해야 하는 항목이다. 이 문서의 표와 도식에서 ML 쪽 동작은 점수 방식 탐지의 일반적인 성질에서 추론한 것이므로, 제품별 실제 값은 자기 로그로 확인한 뒤에 규칙에 반영한다.

공식 문서:

- AWS WAF Bot Control 규칙 그룹: https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-bot.html
- AWS WAF ATP 규칙 그룹: https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-atp.html
- AWS WAF ACFP 규칙 그룹: https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-acfp.html
- Cloudflare Bot Management 점수: https://developers.cloudflare.com/bots/concepts/bot-score/
- Cloudflare WAF attack score: https://developers.cloudflare.com/waf/detections/attack-score/
