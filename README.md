<div align="center">

# 안녕하세요, IamLuckyguy 입니다 👋

**집에 쿠버네티스 클러스터를 직접 세우고, 그 위에서 여러 서비스를 혼자 만들어 운영합니다.**

기획, 개발, 배포, 장애 대응까지 한 사람이 끝까지 가져가는 방식을 좋아합니다.

[나일담](https://naildam.com) | [Corpbreak](https://corpbreak.com) | [유벤트](https://yuvent.co.kr) | [videojob](https://videojob.co.kr)

</div>

---

## 🚀 운영 중인 서비스

모두 아래 홈 클러스터에서 돌아갑니다.

| 서비스 | 하는 일 | 스택 |
|---|---|---|
| **[나일담](https://naildam.com)** | 오늘의 카드 한 장에서 시작하는 타로, 사주, 꿈 해몽 서비스. 무료 운세와 유료 풀이, 매일 발행하는 꿈 해몽 글 | Next.js, Prisma, MySQL, 토스페이먼츠 |
| **[Corpbreak](https://corpbreak.com)** | 필요할 때 바로 쓰는 생활 도구 모음. 아래 도구들이 한 도메인의 경로로 얹혀 있습니다 | Next.js 포털 + 서비스별 독립 배포 |
| ├ [환율 계산기](https://corpbreak.com/exchange) | 주요 통화 실시간 환율 계산과 기간별 변동 그래프 | Spring Boot, Thymeleaf SSR |
| ├ [연봉 실수령액](https://corpbreak.com/salary) | 연봉별 월 실수령액과 4대 보험, 소득세 공제액 계산 | Spring Boot, Thymeleaf SSR |
| ├ [임대주택 찾기](https://corpbreak.com/renthouse) | 조건으로 신청 가능한 임대주택 유형과 모집공고 찾기 | Spring Boot, Thymeleaf SSR |
| ├ [원룸 체크리스트](https://corpbreak.com/checklist) | 살펴방. 집 보러 갈 때 확인할 50가지 이상의 체크리스트 | React + Vite SPA, Spring Boot API |
| ├ [지원금 기준 계산기](https://corpbreak.com/benefit) | 가구원 수와 소득으로 기준중위소득 구간과 지원금 기준 확인 | Spring Boot, Thymeleaf SSR |
| └ [이사 견적 체크](https://corpbreak.com/moving) | 연락처 없이 포장이사 예상 비용과 받은 견적의 정상 범위 확인 | Next.js |
| **[유벤트](https://yuvent.co.kr)** | 여러 유튜브 채널에 흩어진 구독자 이벤트와 경품을 모아 보여주는 서비스 | Next.js, YouTube Data API 수집기 |
| **[videojob](https://videojob.co.kr)** | 유튜브 크리에이터와 편집자, 크루를 연결하는 구인구직 | Next.js, Auth.js |

**만들고 있는 것**: 여러 서비스가 함께 쓰는 공용 결제 플랫폼(Hosted Checkout), 두 사람이 함께 쓰는 가계부(Spring Boot + Expo), 단어 연상 암기장, 음성 생성 스튜디오

---

## 🏠 홈 클러스터

거실 한쪽의 미니 PC 6대로 만든 kubeadm 클러스터입니다. 개발 환경과 운영 환경이 같은 클러스터의 네임스페이스로 나뉘어 있습니다.

| 항목 | 구성 |
|---|---|
| 노드 | 미니 PC 6대 (Intel N100 4코어 16GB x 5, AMD Ryzen 7 4700U 8코어 32GB x 1) |
| 합계 | CPU 28코어, 메모리 약 107GiB |
| 컨트롤 플레인 | 3대 HA, stacked etcd, kube-vip |
| 네트워크 | Calico, MetalLB, ingress-nginx, cert-manager, external-dns + Cloudflare |
| 스토리지 | Longhorn |
| 데이터 | MySQL InnoDB Cluster(그룹 복제 3대), Kafka 3대, Redis, MongoDB |
| 관측 | Prometheus, Loki, Grafana, Alertmanager -> Discord 알림 |
| CI/CD | Jenkins(쿠버네티스 에이전트), BuildKit(맥 우선 빌드), Nexus 레지스트리 |

```mermaid
flowchart TB
  user(["사용자"]) --> cf["Cloudflare"]
  gh["GitHub"] --> jenkins

  subgraph cluster["홈 쿠버네티스 클러스터 (미니 PC 6대)"]
    ing["MetalLB + ingress-nginx"] --> apps["서비스 파드<br/>Spring Boot, Next.js"]
    jenkins["Jenkins"] -- "배포" --> apps
    nexus["Nexus 레지스트리"] --> apps
    apps --> mysql[("MySQL<br/>InnoDB Cluster")]
    apps --> redis[("Redis")]
    apps --> kafka[["Kafka"]]
    apps -. "지표, 로그" .-> obs["Prometheus<br/>Loki, Grafana"]
  end

  cf --> ing
  jenkins -. "이미지 빌드" .-> bk["BuildKit (맥)"]
  bk -. "push" .-> nexus
  obs --> discord["Discord 알림"]
```

### 운영하면서 지키는 것

- **배포 계약은 한곳에서.** 서비스 레포에는 `.deploy/deploy-config-{env}.yaml` 선언만 두고, 매니페스트 렌더링과 검증은 중앙 파이프라인 템플릿이 맡습니다. CronJob 60여 개도 같은 방식입니다.
- **집 와이파이 위의 etcd.** 공유 무선 위에서 리더 선출이 흔들리던 문제를 리더 임대 시간, etcd 타이밍 조정으로 버티게 했고, 그 근거와 되돌리는 법을 문서로 남겼습니다.
- **자원은 실측으로.** 메모리 requests 를 선언하지 않은 파드가 많아 스케줄러가 실사용의 절반만 보던 구조를 실측으로 찾아 선언 방침을 세웠고, kubelet 예약과 복제 수 조정으로 CPU requests 를 약 20% 줄였습니다.
- **경계는 네트워크 계층에서도.** 민감 서비스는 NetworkPolicy 로 허용된 호출자만 받고, DB 계정은 서비스마다 나누며, 스키마 변경은 전용 계정의 마이그레이션 Job 이 돌립니다.
- **장애는 기록으로.** MySQL 쿼럼 상실, 노드 스래싱, 인증서 만료 같은 사고마다 원인과 복구 절차를 남겨 같은 일을 두 번 조사하지 않습니다.

---

## 🤖 AI 에이전트와 일하는 방식

- 기획과 구현은 Claude Code, 커밋 전 리뷰는 다른 모델(Codex)에 읽기 전용으로 맡겨 서로 다른 눈으로 봅니다.
- 직접 만든 **PR 리뷰 봇**(Spring Boot)으로 org 의 PR 에 인라인 리뷰를 달아 왔습니다. GitHub App webhook 을 MySQL 기반 작업 큐에 쌓아 재시작에도 잃지 않고, 오탐으로 판정한 지적은 다음 리뷰 프롬프트에 사례로 들어갑니다.
- 에이전트가 무인으로 일할 때도 완료는 "끝난 것 같다"가 아니라 검증 명령의 출력으로 증명하게 규칙을 둡니다.

---

## 🛠 기술 스택

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
