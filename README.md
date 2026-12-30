### 안녕하세요, 백엔드 개발자 조성홍입니다.

외국어 교육 플랫폼에서 예약, 결제, 로그인 서버를 개발하고 운영합니다. 개인 프로젝트로는 장애 대응 시뮬레이션 게임 개연시와 개발자 영어 학습 앱 데블링을 만들어 운영하고 있습니다.

<br/>

## 기술 스택

| 분야 | 기술 |
|:---:|:---|
| **Backend** | <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS"/> <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP"/> <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel"/> |
| **Database** | <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/> |
| **Infra · DevOps** | <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/> <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare"/> <img src="https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white" alt="Datadog"/> |
| **Frontend · App** | <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/> <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue.js"/> <img src="https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift"/> <img src="https://img.shields.io/badge/Android-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Android"/> <img src="https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white" alt="Capacitor"/> |
| **Tools** | <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/> <img src="https://img.shields.io/badge/Orca-1F2937?style=for-the-badge" alt="Orca"/> <img src="https://img.shields.io/badge/ego_lite-4B5563?style=for-the-badge" alt="ego lite"/> <img src="https://img.shields.io/badge/DataGrip-000000?style=for-the-badge&logo=datagrip&logoColor=white" alt="DataGrip"/> <img src="https://img.shields.io/badge/Xcode-147EFB?style=for-the-badge&logo=xcode&logoColor=white" alt="Xcode"/> <img src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white" alt="Tailscale"/> <img src="https://img.shields.io/badge/Caffeine_(macOS)-6F4E37?style=for-the-badge" alt="Caffeine (macOS)"/> |

<br/>

## 회사에서 하는 일

- **서버 버전 전환**: PHP와 Laravel을 최신 버전으로 올렸습니다. 코드를 다 읽는 대신, 옛 버전과 새 버전에 같은 요청을 보내 응답이 달라진 곳을 찾아 고쳤습니다. PHP API 일부는 Kotlin과 Spring Boot로 옮겼습니다.
- **회원 로그인 통합**: 서비스마다 따로 있던 회원 로그인을 JWT로 합치고 있습니다. 지금 필요한 것은 회원 로그인뿐이라, 인증 서버를 새로 띄우지 않고 기존 서버가 토큰을 발급하도록 설계했습니다.
- **AI 모델 선택**: 새 모델이 나오면 작업 단계마다 결과가 나빠질 위험과 요금을 비교합니다. 영상 학습 서비스는 모델을 바꿔 AI 비용을 17분의 1로 줄였습니다.

<br/>

## 개연시

장애 대응 시뮬레이션 게임 · [gaeyeonsi.com](https://gaeyeonsi.com) · [App Store](https://apps.apple.com/kr/app/id6832839828)

장애 알림이 울리면 로그와 지표에서 단서를 찾고, 대응을 골라 서비스를 복구하는 게임입니다. Kubernetes와 Terraform을 직접 운영해 보려고 시작했고, 기획부터 개발, 웹과 iOS 출시, 운영까지 단독으로 맡고 있습니다. 코드는 비공개 레포에 있어서 구조와 풀었던 문제를 여기에 정리했습니다.

<p>
  <img src="assets/gaeyeonsi-play.jpg" width="32%" alt="단서를 보고 장애 원인을 고르는 게임 화면"/>
  <img src="assets/gaeyeonsi-report.jpg" width="32%" alt="원인 분석, 복구 전략 등을 채점한 결과 리포트"/>
  <img src="assets/gaeyeonsi-battle.jpg" width="32%" alt="여러 명이 같은 에피소드로 겨루는 대결 방"/>
</p>

누적 플레이 **2,400회 이상**

Go · PostgreSQL · React · Capacitor · k3s · Terraform · AWS · Cloudflare

### 주요 기능

- **에피소드**: 백엔드, 프론트엔드, 인프라, 보안, 데이터 등 직무와 연차별 장애 상황 150편 이상. 선택에 따라 엔딩이 갈리고, 끝나면 원인 분석과 복구 전략 등 5개 항목을 채점합니다.
- **대결 방**: 2~8명이 같은 에피소드를 동시에 시작해 결과를 겨룹니다.
- **학습**: CS와 직무별 개념 퀴즈 2,000문제, 면접 예상 질문 120개, 쿠버네티스와 카프카 영상 강의

### 구조

```mermaid
flowchart LR
    user(["사용자<br/>웹 · iOS 앱"]) --> cf["Cloudflare<br/>DNS · 정적 호스팅 · 프록시"]
    cf <-. "Cloudflare Tunnel<br/>서버가 먼저 맺은 연결" .-> tunnel
    subgraph ec2 ["AWS EC2 1대 · 인바운드 포트 0개 · Terraform으로 구성"]
        subgraph k3s ["k3s"]
            tunnel["cloudflared<br/>터널마다 2개"] --> api["개연시 API · Go"]
            tunnel --> dev["데블링 API · Go"]
        end
        api --> db[("PostgreSQL · 앱마다 DB 분리<br/>별도 EBS · 매일 스냅샷")]
        dev --> db
    end
    gha["GitHub Actions"] -- "OIDC · 커밋 SHA 이미지" --> ecr[("Amazon ECR")]
    ecr -. "이미지 pull" .-> api
    gha -- "SSM Run Command 배포" --> k3s
    gha -- "wrangler deploy" --> cf
```

비용을 줄이려고 EKS와 RDS 대신 EC2 한 대에 k3s와 PostgreSQL을 올려 데블링과 같이 씁니다. DB와 계정은 앱마다 나누고, 데이터는 별도 디스크에 두고 매일 스냅샷을 저장합니다.

### 운영하면서 푼 문제

**API가 2초, 8초, 33초씩 늦어지던 장애**<br/>
서버 CPU는 7%였고 서버 안에서는 0.035초 안에 응답했습니다. 구간을 나눠 보니 Cloudflare 홍콩 PoP를 거친 요청만 느렸고, 서버에서 tcpdump로 보니 같은 패킷을 최대 8번 다시 보내고 있었습니다. 2초, 8초, 33초는 재전송 대기 시간이 늘어나는 간격과 맞았습니다. 같은 홍콩 PoP를 거쳐도 Cloudflare Tunnel로 들어온 요청은 0.5초 안팎인 것을 비교해 보고 경로를 바꿨습니다. 그 뒤 190번 연속으로 정상 응답했고, 가장 느린 것이 0.43초였습니다.

**Kotlin에서 Go로 바꾼 백엔드**<br/>
처음에는 Kotlin과 Spring Boot로 만들었고 지금은 Go로 운영합니다. Go 서버를 앞에 두고, 옮긴 API는 Go가 처리하고 나머지는 기존 서버로 넘기면서 묶음별로 옮겼습니다. 같은 요청을 두 서버에 보내 응답과 DB에 남은 기록까지 비교했고, 마지막 3,168건에서 설명하지 못하는 차이가 없는 것을 확인한 뒤 기존 서버를 내렸습니다. 백엔드 메모리는 422MB에서 65MB로 줄었고, 그 뒤 데블링과 서버를 합쳤습니다.

### 만들면서 정한 것

- **시나리오는 데이터로**: 시나리오는 DB 테이블과 1:1인 JSON이고 엔진은 해석만 합니다. 백엔드를 Go로 바꿀 때도 에피소드는 고치지 않았습니다. 콘텐츠를 고친 PR에서는 모든 선택 경로를 끝까지 플레이하는 검증기가 돌고, 막다른 길이나 도달할 수 없는 엔딩이 있으면 CI가 실패합니다.
- **대결 방은 폴링으로**: 실시간 연결 대신 폴링과 서버 시각 보정을 씁니다. 방 상태는 요청이 올 때마다 방 행을 잠그고 맞춰서, 상태를 바꾸는 배치를 따로 두지 않았습니다.

Claude Code와 함께 개발합니다. 결정은 버린 안과 받아들인 대가까지 문서에 먼저 쓰고, 구현은 에이전트에 맡기되 검증은 검증기와 테스트, CI로 합니다. 에피소드도 작성, 오답 검토, 번역을 에이전트가 나눠 맡고, 다룰 사건과 애매한 판정은 직접 정합니다.

<br/>

## 데블링

개발자 영어 학습 앱 · [App Store](https://apps.apple.com/kr/app/id6850031175) · [레벨 테스트](https://devling.projecthomelabs.com/test)(가입 없음)

영어를 처음 시작하는 개발자가 매일 정해진 순서대로 따라가며 배우는 iOS 앱입니다. 학습 순서와 콘텐츠를 기획했고, App Store에 출시해 운영하고 있습니다. 단어만 외워서는 문장에서 어떻게 쓰이는지 알기 어려워, 품사부터 배우는 순서로 바꿨습니다.

<p>
  <img src="assets/devling-today.jpg" width="32%" alt="그날 할 일을 순서대로 보여 주는 첫 화면"/>
  <img src="assets/devling-lesson.jpg" width="32%" alt="be동사를 주어별로 설명하는 문법 화면"/>
  <img src="assets/devling-speak.jpg" width="32%" alt="문장을 듣고 따라 말하는 화면"/>
</p>

Go · PostgreSQL · React · Capacitor · Swift · k3s · Terraform · AWS

- **발음은 미리 만들어 둠**: 단어와 예문이 정해져 있어 그때그때 만들 필요가 없다고 보고, 서버의 음성 생성(TTS)을 없애고 미리 만든 파일을 씁니다. 2GB 서버의 여유 메모리가 337MB에서 976MB로 늘었습니다.
- **구독은 서버에서 확인**: 앱이 알려 준 결제 결과만 믿지 않고, 서버에서 Apple의 서명과 결제한 회원을 확인한 뒤 적용합니다.
- **연결이 끊겨도 기록은 남김**: 푼 기록을 기기에 먼저 적어 두고, 연결이 돌아오면 다시 보냅니다. 서버는 기록마다 붙은 번호를 보고 한 번만 셉니다.

<br/>

## 요즘 관심 있는 것

- 사람이 무언가를 배우는 과정: 매일 30분씩 영어를 공부합니다. 데블링은 제가 기획자이자 첫 사용자라, 직접 써 보며 막히는 곳부터 고칩니다.
- Kubernetes로 서비스 운영하기: 두 앱을 k3s에 올려 배포, 장애 대응, 리소스 관리를 직접 해 보고 있습니다.
- AI가 만든 결과 검증하기: 개연시 퀴즈는 정답을 모르는 다른 에이전트가 먼저 풀어 보게 합니다. 이렇게 2,000문제를 검토해 애매한 문장과 틀린 해설 등 89건을 찾아 고쳤습니다.
- 서비스 보안: 두 앱이 쓰는 서버는 인바운드 포트를 모두 닫고 Cloudflare Tunnel로만 요청을 받습니다. 런타임과 서버 취약점이 공개되면 영향이 있는지 직접 확인합니다.

<br/>

## 연락처

[Email](mailto:seonghong_jo-dev@naver.com) · [LinkedIn](https://www.linkedin.com/in/seonghong-jo) · [개연시](https://gaeyeonsi.com) · [데블링](https://apps.apple.com/kr/app/id6850031175)
