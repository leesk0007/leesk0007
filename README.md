<div align="center">

<img src="assets/banner.svg" width="100%" alt="Lee Seonggyu, Infrastructure Engineer" />

[![Email](https://img.shields.io/badge/Email-leesk000107%40naver.com-2f81f7?style=flat-square&logo=naver&logoColor=white)](mailto:leesk000107@naver.com)
[![GitHub](https://img.shields.io/badge/GitHub-leesk0007-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/leesk0007)

</div>

## 소개

한성대학교 컴퓨터공학부 4학년이고 2027년 2월에 졸업합니다. 하드웨어와 네트워크, 리눅스부터 모니터링, 클라우드와 데브옵스까지 인프라 전반에 관심이 있습니다. 장애가 난 뒤에 고치는 운영보다 지표를 먼저 보고 판단하는 운영을 지향합니다.

## 기술 스택

| 구분 | 사용 기술 |
| :--- | :--- |
| **Cloud** | <img src="assets/badges/aws.svg"/> <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white"/> <img src="assets/badges/oci.svg"/> <img src="assets/badges/cafe24.svg"/> |
| **OS** | <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/> |
| **Infrastructure as Code** | <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white"/> <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white"/> <img src="https://img.shields.io/badge/Packer-02A8EF?style=flat-square&logo=packer&logoColor=white"/> |
| **Container** | <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/> |
| **CI CD and GitOps** | <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white"/> <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/> |
| **Observability** | <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/> <img src="https://img.shields.io/badge/Alertmanager-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> <img src="https://img.shields.io/badge/Node_Exporter-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> |
| **FinOps and Security** | <img src="https://img.shields.io/badge/KRR-2496ED?style=flat-square&logo=kubernetes&logoColor=white"/> <img src="https://img.shields.io/badge/Infracost-0D1117?style=flat-square&logo=infracost&logoColor=white"/> <img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=trivy&logoColor=white"/> |
| **Data** | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/> <img src="assets/badges/valkey.svg"/> <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white"/> <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/> |
| **Language** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white"/> <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white"/> <img src="https://img.shields.io/badge/YAML-CB171E?style=flat-square&logo=yaml&logoColor=white"/> |
| **AI Tools** | <img src="assets/badges/codex.svg"/> <img src="assets/badges/antigravity.svg"/> |

## 주요 프로젝트

### Fundit, 라이브 커머스형 리워드 펀딩 인프라

`2026.09 ~ 2026.10` `KT 클라우드 인프라 과정 팀 6` `인프라 담당`

- VPC, EKS, CloudFront, WAF, S3, ECR을 Terraform 모듈로 나누고 dev, staging, prod 환경을 폴더로 분리
- NAT 인스턴스 장애에 대비해 고정 ENI와 Lambda, Lifecycle Hook으로 AZ별 ASG를 자동 전환
- 서비스별 IRSA 최소 권한 정책과 IVS 녹화 완료 이벤트를 SQS와 DLQ로 처리하는 파이프라인 구성
- KEDA Kafka lag 기반 오토스케일링, CNPG PgBouncer Pooler, PR마다 terraform plan을 실행하는 CI

[Infra 저장소](https://github.com/KT-Cloud-Tech-Up-team6/Fundit-Infra) / [GitOps 저장소](https://github.com/KT-Cloud-Tech-Up-team6/Fundit-GitOps)

### MAK/MGPZZ, EKS 기반 애플리케이션 인프라

`2026.08 ~ 진행 중` `2인 팀`

- App, Infra, GitOps 세 저장소로 애플리케이션과 인프라, 배포 선언을 분리
- Terraform 상태 잠금을 S3 잠금 파일로 처리하고 백업 버킷으로 상태 파일을 보호
- Karpenter spot 노드와 KEDA ScaledObject로 노드와 파드를 함께 확장하고 Gateway API HTTPRoute로 ALB 라우팅
- KRR 권장값을 Grafana FinOps 대시보드와 텔레그램 승인으로 GitOps에 반영하는 순환 구조
- NAT 인스턴스 장애를 감지해 우회 경로로 자동 전환하는 nat-failover 모듈

[Infra 저장소](https://github.com/MGPZZ/Infra) / [GitOps 저장소](https://github.com/MGPZZ/GitOps)

### InfraBoys, 하이브리드 클라우드 운영 자동화

`2026.06` `한성대학교 심화 프로젝트 4팀` `팀장, Cloud Infra`

- 온프레미스 제어 노드와 AWS를 연결한 하이브리드 환경에서 VPC, ALB, ASG, EC2를 Terraform으로 코드화하고 tfstate를 S3로 중앙화
- Ansible 런북으로 서버 초기 구성과 디스크 정리, WAS 재시작 같은 운영 작업 자동화
- Prometheus 예측 함수와 일정 기반 스케일링을 조합하고 AIOps 분석 결과를 Discord로 받는 구조
- GitHub Actions에 Infracost와 Trivy를 붙여 비용과 보안을 배포 전에 검증

[저장소](https://github.com/leesk0007/InfraBoys)

### p01_dream_team, KT 테크업 클라우드 인프라 1차 프로젝트

`2026.05 ~ 2026.07` `4조 드림팀` `모니터링과 오토스케일링 담당`

- Public과 Private 서브넷을 나눈 VPC에 Bastion, ALB, WAS, PostgreSQL 구성
- Prometheus, Grafana, Node Exporter로 메트릭을 모으고 Alert Rule과 Auto Scaling 정책 설계
- WAS AMI를 만들고 GitHub Actions와 Ansible로 롤링 업데이트 배포

[저장소](https://github.com/leesk0007/p01_dream_team)

## GitHub 활동

<div align="center">

<img src="assets/neofetch.svg" width="860" alt="leesk0007@infra profile card" />

<img src="https://streak-stats.demolab.com?user=leesk0007&theme=tokyonight&hide_border=true" height="165" alt="GitHub Streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leesk0007/leesk0007/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/leesk0007/leesk0007/output/github-contribution-grid-snake.svg" />
  <img src="https://raw.githubusercontent.com/leesk0007/leesk0007/output/github-contribution-grid-snake.svg" width="860" alt="GitHub contribution snake" />
</picture>

<img src="./profile-3d-contrib/profile-night-view.svg" width="860" alt="3D contribution graph" />

</div>

## 자격과 수상

| 구분 | 내용 | 시기 |
| :--- | :--- | :--- |
| 자격 | 정보처리기사 | 2026.06 |
| 자격 | 1급 소방안전관리자 | 2020.11 |
| 수상 | 2026 데이터+AI 크리에이터 캠프 대학부 장려상, 과학기술정보통신부와 한국지능정보사회진흥원 주관 | 2026 |
| 수상 | 한성대학교 SW중심대학 페스티벌 장려상 | 2025.11 |
| 교육 | kt cloud 클라우드 인프라 과정 3회차 수료 | 2026.03 ~ 2026.10 |
| 어학 | TOEIC Speaking IM3 130점 | 2026.11 |
| 준비 중 | CKA | 2027.01 응시 예정 |

<img src="assets/footer.svg" width="100%" alt="footer" />
