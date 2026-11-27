# Faizan Akbar

DevOps Engineer · Platform Engineering · Cloud Infrastructure

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/faizanakbar554)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/faiz425)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:faizanakbar554@gmail.com)

---

## 🏗️ What I Build

Production-grade cloud-native platforms on AWS. Infrastructure as code, GitOps delivery pipelines, Kubernetes security hardening, and observability stacks that developers actually use.

```yaml
focus_areas:
  - Cloud Infrastructure (AWS, Terraform, CDK)
  - Platform Engineering (EKS, Internal Developer Platforms)
  - GitOps & Progressive Delivery (ArgoCD, Flux)
  - Kubernetes Security (OPA/Gatekeeper, Kyverno, Pod Security Standards)
  - DevSecOps (Trivy, Checkov, Cosign, Supply Chain Security)
  - Observability (Prometheus, Grafana, Loki, Tempo)
  - FinOps & Cost Optimization
```

---

## 🛠️ Tech Stack

### ☁️ Cloud & Infrastructure
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-%237B42BC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![AWS CDK](https://img.shields.io/badge/AWS_CDK-%23326CE5.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)

### 🐳 Containers & Orchestration
![Kubernetes](https://img.shields.io/badge/Kubernetes-%23326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![EKS](https://img.shields.io/badge/EKS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![ECS](https://img.shields.io/badge/ECS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-%230F1689.svg?style=for-the-badge&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-%232496ED.svg?style=for-the-badge&logo=docker&logoColor=white)
![Containerd](https://img.shields.io/badge/Containerd-%23326CE5.svg?style=for-the-badge&logo=containerd&logoColor=white)

### 🔄 CI/CD & GitOps
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-%232671E5.svg?style=for-the-badge&logo=github-actions&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-%23EF7B4D.svg?style=for-the-badge&logo=argocd&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-%23FF6B6B.svg?style=for-the-badge&logo=git&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-%23D24939.svg?style=for-the-badge&logo=jenkins&logoColor=white)

### 📊 Observability & Security
![Prometheus](https://img.shields.io/badge/Prometheus-%23E6522C.svg?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-%23008080.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Tempo](https://img.shields.io/badge/Tempo-%23326CE5.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Checkov](https://img.shields.io/badge/Checkov-%23FF6B6B.svg?style=for-the-badge&logo=checkov&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-%23190482.svg?style=for-the-badge&logo=aquasecurity&logoColor=white)
![Cosign](https://img.shields.io/badge/Cosign-%23326CE5.svg?style=for-the-badge&logo=sigstore&logoColor=white)
![OPA](https://img.shields.io/badge/OPA-%23E6522C.svg?style=for-the-badge&logo=open-policy-agent&logoColor=white)

### 💻 Languages & Tools
![Python](https://img.shields.io/badge/Python-%233776AB.svg?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-%234EAA25.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![HCL](https://img.shields.io/badge/HCL-%23844FBA.svg?style=for-the-badge&logo=terraform&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-%23CB171E.svg?style=for-the-badge&logo=yaml&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-%23FCC624.svg?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-%23F05032.svg?style=for-the-badge&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-%23007ACC.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)

---

## 🚀 Featured Projects

### [FinGuard EKS Platform](https://github.com/faiz425/FinGuard-EKS)
**Production-grade cloud-native platform on Amazon EKS** — 12 Terraform modules, dual-pipeline GitHub Actions, ArgoCD GitOps, full observability stack.

| Capability | Implementation |
|------------|----------------|
| **Infrastructure as Code** | 12 reusable Terraform modules (VPC, EKS, IAM, ECR, Monitoring, CertManager, ExternalDNS, NGINX, ArgoCD) |
| **Secure Networking** | Private EKS nodes, VPC Endpoints (no NAT Gateway), least-privilege SGs, IRSA |
| **GitOps Delivery** | ArgoCD automated sync/prune/self-heal, Helm-based progressive rollouts |
| **CI/CD** | Pipeline 1: Terraform fmt/validate/Checkov/plan/apply/destroy · Pipeline 2: Trivy FS + image scan, Cosign keyless sign, Helm values update, ArgoCD verification |
| **Security** | Trivy image scanning, Cosign keyless signing, Checkov IaC scanning, Pod Security Standards, OIDC with audience/subject claims |
| **Observability** | kube-prometheus-stack, ServiceMonitors, custom app metrics (/health, /ready, /metrics), Grafana dashboards |
| **TLS & DNS** | CertManager self-signed ClusterIssuer, ExternalDNS → Route53 Private Zone |
| **Cost Optimization** | No NAT Gateway (~$45/mo saved), no ALB (~$22/mo saved), single t3.medium, ECR/S3 lifecycle policies |

**Stack:** `AWS • EKS 1.31 • Terraform 1.10 • Helm 3 • ArgoCD • GitHub Actions • Prometheus • Grafana • CertManager • ExternalDNS • NGINX Ingress • Python Flask • Trivy • Checkov • Cosign • OIDC`

---

### [ThreatLens Platform](https://github.com/faiz425/threatlens-platform)
**Security-focused platform** — Python-based threat intelligence and analysis platform with containerized deployment.

**Stack:** `Python • Docker • AWS • Security Tooling`

---

### [WordPress on Terraform](https://github.com/faiz425/wordpress-terraform)
**Infrastructure-as-Code for WordPress** — Terraform modules provisioning scalable WordPress infrastructure on AWS.

**Stack:** `Terraform • AWS • ECS/RDS • HCL`

---

### [EC2 Cloud-Init Assignment](https://github.com/faiz425/ec2-cloud-init-assignment)
**Automated EC2 provisioning** — Cloud-init configurations for repeatable, configurable EC2 instance initialization.

**Stack:** `HCL • Terraform • AWS EC2 • Cloud-init`

---

### [Docker Flask Redis App](https://github.com/faiz425/Docker-Flask-Redis-App)
**Containerized Python microservice** — Flask application with Redis backend, multi-stage Dockerfile, health checks.

**Stack:** `Python • Flask • Redis • Docker • Multi-stage builds`

---

## 📈 GitHub Activity

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=faiz425&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=faiz425&layout=compact&theme=tokyonight&hide_border=true&langs_count=10)
![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=faiz425&theme=tokyonight&hide_border=true)

---

## 🎯 Engineering Approach

- **Infrastructure as Software** — Terraform modules composed like libraries, versioned, tested, reusable
- **Security by Default** — Private networks, least-privilege IAM, signed artifacts, policy-as-code
- **GitOps Everything** — Desired state in Git, ArgoCD reconciles, drift detected and remediated
- **Observability-First** — Metrics, logs, traces instrumented before features ship
- **Cost-Aware Architecture** — Right-sized resources, lifecycle policies, no idle spend

---

## 🤝 Let's Connect

<p align="left">
  <a href="https://linkedin.com/in/faizanakbar554" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:faizanakbar554@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://github.com/faiz425" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=faiz425&style=for-the-badge&color=blueviolet&label=Profile+Views" alt="Profile views" />
</div>