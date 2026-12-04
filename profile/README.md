# 🌙 Team Eclipse

**AWS × kt cloud 멀티클라우드 기반 제조 · 식품 기업을 위한 ERP · SaaS 플랫폼**

KT Cloud 클라우드 인프라 4기 실무 통합 프로젝트 · 2026.08 – 2026.12 (420시간)

---

## 🏆 수상

**KT Cloud 클라우드 인프라 4기 실무 통합 프로젝트 최우수팀** (2026.12.03)

<p align="center"><img src="./images/award.png" alt="실무 통합 프로젝트 최우수팀 수상" width="720"></p>

---

## 📌 프로젝트 소개

중소 제조 · 식품 기업은 비용과 인력 부담으로 ERP 도입이 쉽지 않고, <br>
기존 ERP로는 재고의 **수량**은 알 수 있어도 **상태**는 파악하기 어렵습니다. <br>
Team Eclipse는 이 문제에 주목하여,  <br>
도입 부담 없이 바로 사용할 수 있는 **ERP + 업종 특화 AI SaaS '이클립스'** 와 이를 운영하는 **멀티클라우드 인프라**를 <br>
직접 설계 · 구축 · 운영했습니다. <br>

| 대상 현장 | 제공 기능 |
|---|---|
| 식품 · 밀키트 가공 | 입출고 · 재고 관리, 이미지 기반 신선도 판별 보조 |
| PCB 제조 | AI 비전 기반 불량 탐지, 검사 결과 · 이력 조회 |
| 전력 다소비 공장 | 설비별 전력 현황 조회, 임계치 초과 가능성 예측 |

<!-- 서비스 화면 이미지 -->
<p align="center"><img src="./images/service.png" alt="이클립스 포털 화면" width="720"></p>

## 🏗 아키텍처

<p align="center"><img src="./images/architecture.png" alt="전체 인프라 아키텍처" width="900"></p>

- **서비스와 데이터 분리 배치** — 포털 · API는 AWS 도쿄 리전 EKS에서 운영하고, 업무 데이터는 kt cloud DX-M1에 저장합니다.
- **접근 제어** — 외부 요청은 AWS WAF가 검사하며, 허용된 플랫폼 API만 IPsec VPN을 통해 운영 DB에 접속합니다.
- **재해 복구(DR)** — 도쿄 장애 시 Route 53으로 서울 리전에 전환하고, DB는 DX-M1에서 DX-Central로 복제합니다.
- **멀티테넌시** — 고객사별 DB 스키마와 Kubernetes NetworkPolicy로 데이터와 통신을 격리합니다.

<details>
<summary><b>서비스 흐름도 · 상태 다이어그램 보기</b></summary>
<br>

**서비스 흐름** — 평시 · Enterprise 고객 환경 제공 · Free → Enterprise 이관 · DR

<p align="center"><img src="./images/service-flow.png" alt="서비스 흐름도" width="900"></p>

**상태 다이어그램** — 개발 · 배포 · 서비스 · DR · 고객 상태 전이

<p align="center"><img src="./images/state-diagram.png" alt="상태 다이어그램" width="900"></p>

</details>

## 📊 주요 성과

| 항목 | 결과 |
|---|---|
| 리전 전환 RTO | **2분 17초** (도쿄 → 서울, 동일 도메인 유지) |
| DB 복제 RPO | **3.291초** (복제 강제 중단 시험) |
| 7일 서비스 가용성 | **99.97%** (목표 99.5%) |
| 비용 추정 정확도 | OpenCost 추정 vs AWS 청구액 **97.5%** 일치 |
| 부하 시험 | k6 7분 47,103건 요청, 실패율 **0%** |

## 🛠 기술 스택

| 분류 | 기술 |
|---|---|
| Cloud | AWS (Tokyo · Seoul), kt cloud (DX-M1 · DX-Central) |
| IaC | Terraform (모듈 · 스택 분리, S3 원격 상태 및 잠금) |
| Network · Security | AWS WAF, Route 53, IPsec VPN, NetworkPolicy |
| Container · Deploy | Amazon EKS, Istio (mTLS), Helm, Argo CD (ApplicationSet), GitHub Actions (ARC), Harbor, ECR |
| Scaling | HPA, Karpenter, k6 |
| Backend | Python, FastAPI, PostgreSQL |
| Frontend | Next.js, TypeScript, Nginx |
| Observability · FinOps | Prometheus, Loki, Grafana, OpenCost, Slack 경보 |
| Collaboration | GitHub, Jira, Confluence, Slack, Discord |

## 👥 팀 구성 및 역할

<p align="center"><img src="./images/team.png" alt="팀 구성 및 역할" width="720"></p>

## 📂 저장소 구성

| 저장소 | 역할 |
|---|---|
| `ecl1-docs` | 아키텍처 설계 및 프로젝트 문서 |
| `ecl2-eclipse` | 서비스 프론트엔드 |
| `ecl2-portal` | 포털 프론트엔드 |
| `ecl3-api` | 백엔드 API |
| `ecl4-infra` | IaC / 프로비저닝 |
| `ecl5-gitops` | 컨테이너 플랫폼 / CI/CD |
| `ecl6-network` | 네트워크 / 보안 |
| `ecl7-observability` | 관측 / FinOps |

## 🔒 코드 공개 정책

본 조직의 저장소는 **비공개**로 운영하고 있습니다. <br>
실제 클라우드 계정과 연동된 인프라 구성 정보와 운영 설정이 포함되어 있어,  <br>
보안상 외부 공개를 제한하고 있습니다. <br>
<br>
채용 및 면접 과정에서 코드 열람이 필요하신 경우, <br>
아래 연락처로 요청해 주시면 열람 방법을 안내해 드리겠습니다. <br>

| 이름 | 연락처 |
|---|---|
| 유준형 (팀장) | 📧 ujun5190@gmail.com |
| 박성웅 (부팀장) | 📧 yeopoh13@gmail.com |

---

<p align="center"><b>Learn together. Build together. Grow together.</b><br>KT Cloud 클라우드 인프라 4기 · Team Eclipse</p>
