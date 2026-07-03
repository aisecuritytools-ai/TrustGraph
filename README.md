<p align="center">
  <img src="https://img.shields.io/badge/🕸️_TrustGraph-Machine_Identity_Security-00C853?style=for-the-badge&labelColor=000000" alt="TrustGraph"/>
</p>

<p align="center">
  <strong>Discover, map, and secure every machine identity across your cloud — before attackers do</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"/>
  <img src="https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/AWS-IAM_Discovery-FF9900?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"/>
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="./SETUP.md">Full Setup Guide</a> •
  <a href="./docs/features.md">Features</a> •
  <a href="./docs/api-reference.md">API Reference</a> •
  <a href="#-enterprise-edition">Enterprise</a>
</p>

---

> 💡 **Free & open-source.** For the enterprise edition with multi-account discovery and advanced compliance, contact **ai.security.tools@gmail.com**

---

## What is TrustGraph?

Machine identities (IAM roles, service accounts, CI/CD tokens, OIDC federations) outnumber human identities by **45:1 to 82:1** in modern cloud environments. They are the #1 attack vector for cloud breaches — yet most organizations have zero visibility into them.

TrustGraph changes that. Point it at your AWS account, and it automatically:

1. **Discovers** every IAM role, OIDC federation, and CI/CD identity
2. **Maps** all trust relationships as a directed graph
3. **Scores** every identity 0–100 using six weighted risk factors
4. **Simulates** "what if compromised?" — full attack chain through the trust graph
5. **Quantifies** trust debt accumulated across your organization (graded A–F)
6. **Checks** 8 compliance policies with pass/fail evidence
7. **Generates** AI-powered remediation plans with exact CLI + Terraform commands
8. **Exports** any tab as PDF, Markdown, or Excel for audits

**One click. Full visibility. Actionable remediation.**

---

## ⚡ Quick Start

```bash
# Clone and configure
git clone https://github.com/YOUR_ORG/trustgraph.git
cd trustgraph
cp .env.example .env
# Edit .env with your AWS account ID and region

# Start everything
docker-compose up --build
docker-compose exec backend alembic upgrade head
```

```
Frontend  → http://localhost:3000
API Docs  → http://localhost:8000/docs
```

Click **"Run Discovery"** in the UI to scan your AWS account.

> For production deployment (AWS EC2 + S3 + CloudFront), see the [Full Setup Guide](./SETUP.md).

### With AI Features (optional — smarter remediation)

```bash
# Add to .env
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxx   # ~$0.001 per call
OPENAI_MODEL=gpt-4o-mini

# Or use Ollama (free, local)
OPENAI_API_KEY=not-needed
OPENAI_MODEL=llama3.1
OPENAI_BASE_URL=http://localhost:11434/v1
```

AI adds: **plain-English risk explanations**, **step-by-step remediation plans**, **exact AWS CLI commands**, **Terraform code snippets**.

---

## 🔍 What It Finds

### Seven security engines run automatically:

<table>
<tr>
<td width="33%">

**🔍 Identity Discovery**
- IAM roles & policies
- OIDC federations
- CI/CD tokens (GitLab/GitHub)
- Cross-account trust
- Service accounts
- Unused identities (90+ days)

</td>
<td width="33%">

**📊 Risk Scoring**
- Admin privilege detection
- Production access analysis
- Trust chain depth
- Cross-account exposure
- Staleness scoring
- Unused permission analysis

</td>
<td width="33%">

**⚠️ Security Findings**
- Admin on OIDC roles (Critical)
- Wildcard trust policies (Critical)
- Missing branch restrictions (High)
- Cross-account without ExternalId (High)
- Stale identities (Medium)
- Production without MFA (Medium)

</td>
</tr>
</table>

Every finding includes: **severity**, **blast radius**, **affected identity**, and **copy-paste remediation commands**.

---

## 🎯 Features

| Feature | Description |
|---------|-------------|
| 🔍 **Discovery** | Auto-discovers every IAM role, OIDC federation, and CI/CD identity across AWS and GitLab/GitHub |
| 🕸️ **Trust Mapping** | Builds a directed graph of all trust relationships, revealing hidden lateral movement paths |
| 📊 **Risk Scoring** | Scores every identity 0–100 using six weighted factors |
| 💥 **Blast Path Simulation** | "What if compromised?" — traces the full attack chain through the trust graph |
| 📈 **Trust Debt** | Quantifies accumulated unnecessary trust, graded A–F, with specific reduction actions |
| ✅ **Compliance** | 8 automated policy checks with pass/fail evidence and compliance score |
| 🤖 **AI Remediation** | OpenAI-powered fix plans with exact AWS CLI commands and Terraform code |
| 📥 **Report Export** | Download any tab as PDF, Markdown, or Excel — ready for audits |

---

## 📋 Usage

### Running with Docker Compose

```bash
# Start all services
docker-compose up --build

# Run database migrations
docker-compose exec backend alembic upgrade head

# Trigger discovery scan
curl -X POST http://localhost:8000/api/v1/discovery/run
```

### Manual Development Setup

```bash
# Backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000

# Frontend
cd frontend
npm install && npm run dev
```

### Production Deployment (AWS)

```bash
cd infra
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your values
terraform init && terraform apply
```

See the [Full Setup Guide](./SETUP.md) for detailed instructions.

---

## 🏗️ Architecture

```
trustgraph/
├── frontend/                   # React 18 + TypeScript + Tailwind
│   └── src/
│       ├── pages/              # Overview, Identities, Findings, Compliance
│       │                       # Trust Debt, Blast Path, Trust Graph
│       ├── components/         # Shared UI components
│       └── hooks/              # TanStack Query hooks
├── backend/                    # FastAPI + Python 3.11
│   └── app/
│       ├── collectors/         # AWS IAM, GitLab, GitHub collectors
│       ├── engines/            # Risk, Graph, Findings, Compliance,
│       │                       # Trust Debt, Blast Path engines
│       ├── models/             # SQLAlchemy models
│       ├── routes/             # REST API endpoints
│       └── services/           # AI Advisor (OpenAI)
├── infra/                      # Terraform (EC2, S3, CloudFront)
└── docker-compose.yml          # Local development stack
```

### Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, React Flow, TanStack Query, Tailwind CSS |
| Backend | FastAPI, Python 3.11, SQLAlchemy 2.0, Pydantic v2 |
| Database | PostgreSQL 15 (async via asyncpg) |
| Graph Engine | NetworkX (in-memory directed graph) |
| AI | OpenAI-compatible API (GPT-4o-mini, Ollama, Azure, any proxy) |
| Infrastructure | AWS (EC2, S3, CloudFront), Terraform |
| CI/CD | GitHub Actions (GitLab CI/CD also supported) |

---

## 🔐 Security Principles

| Principle | Detail |
|-----------|--------|
| **Read-only** | Only read permissions for AWS and GitLab/GitHub — no mutations |
| **No source code** | Never reads, stores, or processes application source code |
| **No secrets** | Stores only identity metadata — never credential values |
| **No customer data** | Only identity relationships and access metadata |
| **AI guardrails** | AI receives only metadata — never credentials or PII |

---

## 🔌 CI/CD Integration

<details>
<summary><strong>GitHub Actions</strong></summary>

```yaml
name: Deploy TrustGraph
on:
  push:
    branches: [main]

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/build-push-action@v5
        with:
          context: ./backend
          push: true
          tags: ghcr.io/${{ github.repository }}/backend:latest

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: cd frontend && npm ci && npm run build
      - run: aws s3 sync frontend/dist/ s3://${{ secrets.S3_BUCKET_NAME }} --delete
```

</details>

<details>
<summary><strong>GitLab CI/CD</strong></summary>

```yaml
stages:
  - test
  - build
  - deploy

backend:build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker build -t $CI_REGISTRY_IMAGE/backend:latest ./backend
    - docker push $CI_REGISTRY_IMAGE/backend:latest
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

frontend:deploy:
  stage: deploy
  image: node:20-slim
  script:
    - cd frontend && npm ci && npm run build
    - aws s3 sync dist/ s3://$S3_BUCKET_NAME --delete
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

</details>

<details>
<summary><strong>Docker</strong></summary>

```bash
# Local development
docker-compose up --build

# Production backend only
docker build -t trustgraph-backend ./backend
docker run -p 8000:8000 --env-file .env trustgraph-backend
```

</details>

---

## ⚙️ Supported AI Providers

TrustGraph uses the **OpenAI-compatible API standard** — any provider that speaks this protocol works:

| Provider | Model | Cost | Setup |
|----------|-------|------|-------|
| **Ollama** | llama3.1 | Free | `brew install ollama && ollama pull llama3.1` |
| **OpenAI** | gpt-4o-mini | ~$0.001/call | `OPENAI_API_KEY=sk-...` |
| **Azure OpenAI** | gpt-4o-mini | ~$0.001/call | Set `OPENAI_BASE_URL` to your endpoint |
| **Any Proxy** | Any model | Varies | LiteLLM, vLLM, Together, Groq, Fireworks |

The platform works **fully without AI** — AI features are optional enhancements.

---

## 📊 How TrustGraph Compares

| | Existing Tools | TrustGraph |
|---|---------------|-----|
| Focus | Human identities | **Machine identities only** |
| Visibility | List permissions | **Map trust chains end-to-end** |
| Risk | Static scores | **Blast path simulation** |
| Debt | No tracking | **Trust debt score (A–F)** |
| Remediation | Manual | **AI-generated CLI + Terraform** |
| Scope | Single platform | **Unified AWS + GitLab/GitHub** |

---

## 📚 Documentation

| Doc | Description |
|-----|-------------|
| [Full Setup Guide](./SETUP.md) | Step-by-step installation and configuration |
| [Architecture](./docs/architecture.md) | System design and data flow |
| [Features Guide](./docs/features.md) | Detailed feature documentation |
| [API Reference](./docs/api-reference.md) | REST API endpoints |
| [Risk Scoring](./docs/risk-scoring.md) | How risk scores are calculated |
| [Trust Debt](./docs/trust-debt.md) | Trust debt methodology |
| [Blast Path](./docs/blast-path.md) | Attack simulation details |
| [Deployment](./docs/deployment.md) | Production deployment guide |
| [Configuration](./docs/configuration.md) | Environment variables reference |
| [Contributing](./CONTRIBUTING.md) | How to contribute |

---

## 🗺️ Roadmap

- [x] Identity discovery (AWS IAM roles, OIDC, trust policies)
- [x] Trust graph visualization (React Flow)
- [x] Risk scoring engine (6 weighted factors)
- [x] Blast path simulation
- [x] Trust debt scoring (A–F grading)
- [x] Compliance engine (8 policy checks)
- [x] AI remediation (OpenAI-compatible)
- [x] Report export (PDF, Markdown, Excel)
- [x] Docker Compose local development
- [x] Terraform infrastructure (AWS)
- [x] GitHub Actions / GitLab CI/CD
- [x] GitLab CI/CD identity discovery
- [ ] GitHub Actions identity discovery
- [ ] Azure AD / Entra ID support
- [ ] GCP IAM support
- [ ] Scheduled discovery (cron)
- [ ] Slack/Teams notifications
- [ ] Historical trend tracking
- [ ] JIRA/ServiceNow ticket creation
- [ ] Multi-tenant support
- [ ] SSO integration (OIDC/SAML)

---

## 💼 Enterprise Edition

The open-source version is a **fully functional** machine identity security platform. The Enterprise Edition adds production-grade capabilities for security teams managing 100+ AWS accounts:

| | Open Source | Enterprise |
|---|:---:|:---:|
| AWS IAM identity discovery | ✅ | ✅ |
| Trust graph visualization | ✅ | ✅ |
| Risk scoring (6 factors) | ✅ | ✅ |
| Blast path simulation | ✅ | ✅ |
| Trust debt scoring (A–F) | ✅ | ✅ |
| Compliance (8 policy checks) | ✅ | ✅ |
| AI remediation (OpenAI/Ollama) | ✅ | ✅ |
| Report export (PDF/MD/Excel) | ✅ | ✅ |
| Docker + Terraform deployment | ✅ | ✅ |
| GitLab/GitHub CI/CD discovery | ✅ | ✅ |
| AWS Organizations auto-discovery (100+ accounts) | — | ✅ |
| Azure AD / Entra ID support | — | ✅ |
| GCP IAM support | — | ✅ |
| Kubernetes service account discovery | — | ✅ |
| Scheduled discovery (cron/webhook) | — | ✅ |
| Historical trend analysis | — | ✅ |
| Drift detection & alerting | — | ✅ |
| Slack/Teams/PagerDuty notifications | — | ✅ |
| JIRA/ServiceNow integration | — | ✅ |
| Custom compliance policies (YAML) | — | ✅ |
| SOC2/ISO27001/CIS compliance mapping | — | ✅ |
| Multi-tenant support | — | ✅ |
| SSO integration (OIDC/SAML) | — | ✅ |
| Role-based access control | — | ✅ |
| Approval workflows for remediation | — | ✅ |
| Executive PDF reports | — | ✅ |
| On-premise deployment | — | ✅ |
| Priority support & SLA | — | ✅ |

<p align="center">
  <br/>
  📧 <strong>ai.security.tools@gmail.com</strong><br/>
  Custom deployment • On-premise • Volume licensing • Integration support
</p>

---

<p align="center">
  <sub>MIT License • Built for security engineers, by security engineers</sub>
</p>
