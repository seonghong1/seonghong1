### 안녕하세요, 백엔드 개발자 조성홍입니다.

외국어 교육 플랫폼에서 수업, 예약, B2B 서비스를 개발하고 운영합니다. 개인적으로는 장애 대응 시뮬레이션 게임 개연시를 만들어 Kubernetes와 Terraform으로 운영하고 있습니다.

<br/>

## 기술 스택

| 분야 | 기술 |
|:---:|:---|
| **Backend** | <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP"/> <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS"/> |
| **Database** | <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/> |
| **Infra · DevOps** | <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/> <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare"/> <img src="https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white" alt="Datadog"/> |
| **Frontend · App** | <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/> <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue.js"/> <img src="https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift"/> <img src="https://img.shields.io/badge/Android-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Android"/> <img src="https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white" alt="Capacitor"/> |
| **Tools** | <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/> <img src="https://img.shields.io/badge/Orca-1F2937?style=for-the-badge" alt="Orca"/> <img src="https://img.shields.io/badge/ego_lite-4B5563?style=for-the-badge" alt="ego lite"/> <img src="https://img.shields.io/badge/DataGrip-000000?style=for-the-badge&logo=datagrip&logoColor=white" alt="DataGrip"/> <img src="https://img.shields.io/badge/Xcode-147EFB?style=for-the-badge&logo=xcode&logoColor=white" alt="Xcode"/> <img src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white" alt="Tailscale"/> <img src="https://img.shields.io/badge/Caffeine_(macOS)-6F4E37?style=for-the-badge" alt="Caffeine (macOS)"/> |

<br/>

## 회사에서 하는 일

- **레거시 서버 전환**: PHP와 Laravel을 최신 버전으로 올리고, API를 Kotlin과 Spring Boot로 옮기고 있습니다. 테스트가 거의 없는 서버라 옛 버전과 새 버전에 같은 요청을 보내 응답을 비교하는 검증 환경부터 만들었습니다.
- **통합 인증 설계**: 서비스마다 따로 있는 로그인을 OAuth 2.0 기반 인증 서버 하나로 모으는 설계를 하고 있습니다.
- **AI 모델 선택**: 새 모델이 나오면 작업 단계별로 성능과 요금을 비교합니다. 영상 학습 서비스는 모델을 바꿔 AI 비용을 17분의 1로 줄였습니다.

<br/>

## 개연시

장애 대응 시뮬레이션 게임 · [gaeyeonsi.com](https://gaeyeonsi.com) · [App Store](https://apps.apple.com/kr/app/id6832839828)

장애 알림이 울리면 로그와 지표에서 단서를 찾고, 대응을 골라 서비스를 복구하는 게임입니다. Kubernetes와 Terraform을 직접 운영해 보려고 시작했고, 기획부터 개발, 웹과 iOS 출시, 운영까지 단독으로 맡고 있습니다. 코드는 비공개 레포에 있어서 구조와 풀었던 문제를 여기에 정리했습니다.

<p>
  <img src="assets/gaeyeonsi-play.jpg" width="32%" alt="단서를 보고 장애 원인을 고르는 게임 화면"/>
  <img src="assets/gaeyeonsi-report.jpg" width="32%" alt="원인 분석, 복구 전략 등을 채점한 결과 리포트"/>
  <img src="assets/gaeyeonsi-battle.jpg" width="32%" alt="여러 명이 같은 에피소드로 겨루는 대결 방"/>
</p>

최근 30일 플레이 **1,780회 이상** (비회원 포함, 2026.12.04 기준)

Kotlin · Spring Boot · PostgreSQL · React · Capacitor · k3s · Terraform · AWS · Cloudflare

### 주요 기능

- **에피소드**: 백엔드, 프론트엔드, 인프라, 보안, 데이터 등 직무와 연차별 장애 상황 141편. 선택에 따라 엔딩이 갈리고, 끝나면 원인 분석과 복구 전략 등 5개 항목을 채점합니다.
- **대결 방**: 2~8명이 같은 에피소드를 동시에 시작해 결과를 겨룹니다.
- **학습**: CS와 직무별 개념 퀴즈 1,705문제, 면접 예상 질문 120개, 쿠버네티스 영상 강의 30편

### 구조

```mermaid
flowchart LR
    user(["사용자<br/>웹 · iOS 앱"]) --> cf["Cloudflare<br/>DNS · 정적 호스팅 · 프록시"]
    cf <-. "Cloudflare Tunnel<br/>서버가 먼저 맺은 연결" .-> tunnel
    subgraph ec2 ["AWS EC2 1대 · 인바운드 포트 0개 · Terraform으로 구성"]
        subgraph k3s ["k3s"]
            tunnel["cloudflared 2개"] --> api["Spring Boot · Kotlin"]
        end
        api --> db[("PostgreSQL<br/>별도 EBS · 매일 스냅샷")]
    end
    gha["GitHub Actions"] -- "OIDC · 커밋 SHA 이미지" --> ecr[("Amazon ECR")]
    ecr -. "이미지 pull" .-> api
    gha -- "SSM Run Command 배포" --> k3s
    gha -- "wrangler deploy" --> cf
```

비용을 낮추려고 EKS, RDS, ALB, NAT 없이 EC2 1대로 운영합니다. 서버가 죽으면 API와 DB가 함께 멈추는 건 받아들였고, DB 데이터는 별도 EBS와 매일 스냅샷으로 지킵니다.

### 운영하면서 푼 문제

**API가 2초, 8초, 33초씩 늦어지던 장애**<br/>
서버 CPU는 7%였고 서버 안에서는 0.035초 안에 응답했습니다. 구간을 나눠 보니 Cloudflare 홍콩 PoP를 거친 요청만 느렸고, 서버에서 tcpdump로 보니 같은 패킷을 최대 8번 다시 보내고 있었습니다. 2초, 8초, 33초는 재전송 대기 시간이 늘어나는 간격과 맞았습니다. 서버를 키우는 대신 Cloudflare Tunnel로 경로를 바꿨고, 그 뒤 190회 연속 성공에 가장 느린 응답이 0.43초였습니다.

**배포할 때마다 모자라던 메모리**<br/>
새 JVM과 옛 JVM이 겹치는 동안 2GB가 부족해 서버를 한 단계 올린 적이 있습니다. CPU는 평균 6~8%라 트래픽 문제가 아니라고 보고 k3s와 JVM의 메모리 상한을 낮추고 쓰지 않는 Traefik을 껐습니다. 1,506MB가 1,006MB로 줄어 t4g.small로 되돌렸고, 월 비용 예상은 $43.4에서 $26.6이 됐습니다.

### 만들면서 정한 것

- **시나리오는 데이터로**: 시나리오는 DB 테이블과 1:1인 JSON이고 엔진은 해석만 합니다. 모든 선택 경로를 끝까지 플레이하는 검증기가 PR마다 돌아, 막다른 길이나 도달할 수 없는 엔딩이 있으면 병합을 막습니다.
- **대결 방은 폴링으로**: 실시간 연결 대신 폴링과 서버 시각 보정을 쓰고, 요청마다 방 행을 잠가 상태를 맞춥니다. 방을 정리하는 배치가 따로 없습니다.
- **인앱 결제는 서버에서 검증**: StoreKit 2 거래 서명을 Apple 루트 인증서까지 확인하고, 같은 거래가 여러 번 와도 거래 ID로 한 번만 기록합니다.

Claude Code와 함께 개발합니다. 결정은 버린 안과 받아들인 대가까지 문서에 먼저 쓰고, 구현은 에이전트에 맡기되 검증은 검증기와 테스트, CI로 합니다. 에피소드도 작성, 오답 검토, 번역을 에이전트가 나눠 맡고, 다룰 사건과 애매한 판정은 직접 정합니다.

<br/>

## 요즘 관심 있는 것

- Kubernetes로 서비스 운영하기: 개연시를 k3s에 올려 배포, 장애 대응, 리소스 관리를 직접 해 보고 있습니다.
- AI가 만든 결과 검증하기: 개연시 퀴즈는 정답을 모르는 다른 에이전트가 먼저 풀어 보게 합니다. 이렇게 1,705문제를 검토해 애매한 문장과 틀린 해설 등 81건을 찾아 고쳤습니다.
- 서비스 보안: 개연시 서버는 인바운드 포트를 모두 닫고 Cloudflare Tunnel로만 요청을 받습니다. 런타임과 서버 취약점이 공개되면 영향이 있는지 직접 확인합니다.

<br/>

## 연락처

[Email](mailto:seonghong_jo-dev@naver.com) · [LinkedIn](https://www.linkedin.com/in/seonghong-jo-ba611a306) · [개연시](https://gaeyeonsi.com)
