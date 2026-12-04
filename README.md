<div align="center">



# NOVA AI — Production-Grade Multi-Agent AI Platform

**One Platform. Every AI Specialist.**

Seamlessly orchestrate 8 specialized AI agents for real-time web search, full-stack code generation, Qdrant document RAG, presentation decks, and visual AI image synthesis — all backed by a containerized microservices architecture deployed on AWS.

[![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-FF6B6B?style=flat-square)](https://langchain-ai.github.io/langgraph)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestrated-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=flat-square&logo=terraform&logoColor=white)](https://terraform.io)
[![AWS](https://img.shields.io/badge/AWS-Deployed-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://mongodb.com)
[![Redis](https://img.shields.io/badge/Redis-Session-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io)
[![License](https://img.shields.io/badge/License-MIT-7c3aed?style=flat-square)](LICENSE)

[Overview](#-overview) • [Screenshots](#-screenshots) • [Agents](#-specialist-agents) • [Architecture](#-architecture) • [Docker](#-docker) • [Kubernetes](#-kubernetes) • [Terraform & AWS](#-terraform--aws) • [CI/CD](#-cicd-pipeline) • [DevSecOps](#-devsecops) • [Getting Started](#-getting-started)

</div>

---

## Overview

NOVA AI is a full-stack, production-grade AI workspace built with the MERN stack and LangGraph. Every message is automatically classified by an LLM router and dispatched to one of **8 specialist AI agents**. The entire platform is containerized with Docker, orchestrated with Kubernetes, provisioned on AWS via Terraform, and deployed through a 4-stage GitHub Actions CI/CD pipeline.

---

## Screenshots

### Landing Page

<img src="imgs/homepage_1.png" alt="NOVA AI Homepage" width="100%"/>

<br/>

<img src="imgs/homepage_2.png" alt="NOVA AI Specialist Agents Section" width="100%"/>

<br/>

<img src="imgs/homepage_3.png" alt="NOVA AI Homepage Features" width="100%"/>

---

### Google Sign In

<img src="imgs/login_1.png" alt="Google Sign In" width="100%"/>

---

### Workspace — Chat & Live Code Preview
<img src="imgs/startingpage_1.png" alt="NOVA AI Banner" width="100%"/>

<img src="imgs/chat_1.png" alt="NOVA AI Chat with Live Code Preview" width="100%"/>

---

### Chat History

<img src="imgs/chat_history.png" alt="NOVA AI Chat History Sidebar" width="100%"/>

---

### Dark & Light Theme

<img src="imgs/dual_theme.png" alt="NOVA AI Dual Theme" width="100%"/>

---

### Pricing & Credits

<img src="imgs/free_tire.png" alt="NOVA AI Free Tier" width="100%"/>
<img src="imgs/payment.png" alt="NOVA AI Payment" width="100%"/>

---

### Footer

<img src="imgs/footer_1.png" alt="NOVA AI Footer" width="100%"/>

---

## Specialist Agents

| Agent | Trigger | Model | Capability |
|---|---|---|---|
| **Chat** | Auto / Chat chip | Groq `gpt-oss-20b` | Conversational AI with Redis memory |
| **Search** | Auto / Search chip | Tavily Search API | Live web search with citations |
| **Coding** | Auto / Coding chip | Groq `gpt-oss-120b` | Code rendered in Monaco Editor sandbox |
| **PDF Generator** | PDF chip | Groq + PDFKit | Writes & exports styled PDF reports |
| **Presentation** | PPT chip | Gemini + pptxgenjs | Designs & exports `.pptx` slide decks |
| **Image Generator** | Image chip | Pollinations.ai | High-res image synthesis from text |
| **Image Analyzer** | Image file upload | Gemini Vision | OCR, scene analysis, visual comprehension |
| **PDF RAG** | PDF file upload | Gemini + Qdrant | Semantic vector search over documents |

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     React Frontend                            │
│            Vite · Redux Toolkit · Tailwind CSS v4             │
└──────────────────────────┬───────────────────────────────────┘
                           │  HTTPS + HttpOnly Cookie
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                      API Gateway  :8000                       │
│         verifySession() ──► Redis (7-day session)             │
│         Inject x-user-id + x-internal-secret headers         │
└────────┬──────────────┬──────────────┬────────────┬──────────┘
         │              │              │            │
         ▼              ▼              ▼            ▼
    Auth :8001     Chat :8002    Agent :8003   Billing :8004
    Firebase       MongoDB       LangGraph      Razorpay
    + MongoDB      History       Router         + Credits
    + Redis                         │
                              ┌─────┴──────┐
                              ▼            ▼
                         Credit Check   8 Agents
                           Node         (Groq · Gemini
                                         Tavily · Qdrant
                                         Pollinations)
```

**Request Lifecycle:**
1. Client sends request with HttpOnly session cookie
2. Gateway validates session against Redis — invalid → 401 immediately
3. Gateway injects `x-user-id` + `x-internal-secret`, proxies to service
4. Agent service loads conversation history from MongoDB
5. LangGraph router (LLM) classifies intent → picks one of 8 agents
6. Credit check node validates + deducts atomically before execution
7. Selected agent runs — calls LLMs, searches web, queries Qdrant, generates files
8. Result saved to MongoDB via Chat service, returned to frontend

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite, Redux Toolkit, Tailwind CSS v4, Monaco Editor, Framer Motion, Lucide Icons |
| **Backend** | Node.js 20, Express.js 5 — 5 independent microservices |
| **AI & Orchestration** | LangGraph, LangChain, Groq, Google Gemini 2.5 Flash, Tavily API, Pollinations.ai |
| **Databases** | MongoDB Atlas, Redis (sessions + memory cache), Qdrant Cloud (vector embeddings) |
| **Auth & Payments** | Firebase Admin SDK (Google OAuth), Razorpay Node SDK |
| **File Generation** | PDFKit, pptxgenjs, pdf-parse |
| **Containerization** | Docker, Docker Compose (5 Dockerfiles, shared root build context) |
| **Orchestration** | Kubernetes — HPA, StatefulSet, Secrets, ConfigMaps, Ingress |
| **Infrastructure** | Terraform — AWS EC2, S3, ASG, CloudWatch, Elastic IP |
| **CI/CD** | GitHub Actions — 4-stage pipeline (Lint → Build → Security → Deploy) |
| **Security** | Trivy, GitLeaks, npm audit, HttpOnly cookies, timing-safe crypto, atomic ops |

---

## Docker

NOVA AI runs as **6 Docker containers** — one per microservice plus Redis. All service images are built from the `backend/` root context because services share `backend/shared/` (Redis client module).

### Container Map

```
docker compose up
│
├── redis              redis:7-alpine        :6379  (StatefulSet with volume)
├── nova-auth          node:20-alpine        :8001
├── nova-chat          node:20-alpine        :8002
├── nova-agent         node:20-alpine        :8003
├── nova-billing       node:20-alpine        :8004
└── nova-gateway       node:20-alpine        :8000
```

### Key Design Decisions

- **Shared build context** — `context: .` in docker-compose so all services can import from `shared/`
- **Health checks** — every service has a `/health` endpoint; gateway waits for `service_healthy` before starting
- **Dependency chain** — `redis → auth/chat/billing → agent → gateway` (strict startup order)
- **Named volumes** — `redis-data` persists session data across container restarts

### Commands

```bash
cd backend

# Start all 6 containers
docker compose up -d

# Build from scratch (no cache)
docker compose build --no-cache

# Rebuild one service after code change
docker compose up -d --build --no-deps agent-service

# View live logs
docker compose logs -f agent-service

# Stop everything
docker compose down
```

---

## Kubernetes

NOVA AI is fully configured for Kubernetes with **self-healing deployments**, encrypted secrets, persistent Redis storage, and **Horizontal Pod Autoscaling**.

### Cluster Setup

```
Namespace: nova-ai

Workloads:
├── gateway         Deployment   (HPA: 1-3 pods, CPU target 70%)
├── auth-service    Deployment   (1 pod, 256Mi/200m)
├── chat-service    Deployment   (HPA: 1-3 pods, CPU target 70%)
├── agent-service   Deployment   (HPA: 1-5 pods, CPU target 70%)
├── billing-service Deployment   (1 pod, 256Mi/200m)
└── redis           StatefulSet  (1 pod, PVC 1Gi, session data persists)
```

### Apply All Manifests

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secrets.yaml
kubectl apply -f k8s/redis.yaml
kubectl apply -f k8s/auth.yaml
kubectl apply -f k8s/chat.yaml
kubectl apply -f k8s/billing.yaml
kubectl apply -f k8s/agent.yaml
kubectl apply -f k8s/gateway.yaml
kubectl apply -f k8s/ingress.yaml
kubectl apply -f k8s/hpa.yaml
```

### Verify

```bash
kubectl get pods -n nova-ai
# NAME                               READY   STATUS
# agent-service-c88698894-gs68w      1/1     Running
# auth-service-7b4b49f565-jk95g      1/1     Running
# billing-service-7c8846c5d7-9m47k   1/1     Running
# chat-service-df7cc6c77-gfjws       1/1     Running
# gateway-8dd87fb7d-f69t4            1/1     Running
# redis-0                            1/1     Running

kubectl get hpa -n nova-ai
# NAME          TARGETS       MINPODS   MAXPODS
# agent-hpa     cpu: 0%/70%   1         5
# chat-hpa      cpu: 4%/70%   1         3
# gateway-hpa   cpu: 2%/70%   1         3
```

### Self-Healing Demo

```bash
# Kill the agent pod — K8s restarts it in ~10 seconds automatically
kubectl delete pod -l app=agent-service -n nova-ai
kubectl get pods -n nova-ai -w
```

### Two-Level Autoscaling

| Level | What Scales | Trigger | Speed |
|---|---|---|---|
| **K8s HPA** | Pods inside one EC2 | CPU > 70% | ~20 seconds (free) |
| **AWS ASG** | Entire EC2 instances | EC2 CPU > 70% for 2 min | 3–5 minutes |

HPA handles typical traffic spikes at zero extra cost. ASG launches new EC2s only under sustained extreme load.

---

## Terraform & AWS

The entire AWS infrastructure is defined as code in `terraform/` and provisioned with a single command. Running `terraform apply` creates **14 AWS resources** in Mumbai (ap-south-1) in ~3 minutes.

### Infrastructure Map

```
AWS ap-south-1 (Mumbai)
│
├── EC2 t3.micro (nova-ai-server)
│   └── Runs all 6 Docker containers via docker-compose
│
├── Elastic IP (fixed public IP)
│   └── Survives EC2 stop/start — URL never changes
│
├── Security Group (nova-ai-sg)
│   └── Inbound: 22 (SSH), 80 (HTTP), 8000-8004 (services)
│
├── S3 Bucket
│   └── React frontend static website hosting
│
├── Launch Template
│   └── Blueprint for ASG-created instances
│
├── Auto Scaling Group (nova-ai-asg)
│   └── Min: 1, Max: 2 instances
│
├── CloudWatch Alarm (cpu-high)
│   └── EC2 CPU > 70% for 2 min → scale out
│
└── CloudWatch Alarm (cpu-low)
    └── EC2 CPU < 30% for 10 min → scale in
```

### Commands

```bash
cd terraform

terraform init      # Download AWS provider (one-time)
terraform plan      # Preview all changes — nothing created yet
terraform apply     # Provision all 14 resources on AWS
terraform output    # Print EC2 IP, SSH command, URLs
terraform destroy   # Tear down everything
```

### Zero-Touch EC2 Boot

The `user_data.sh` script runs automatically on first EC2 boot:

```bash
# Installs Docker, clones the repo, starts all containers
# A bare Ubuntu server goes from zero → fully running in ~5 minutes
```

No manual SSH required. `terraform apply` → wait 5 minutes → app is live.

---

## CI/CD Pipeline

Every `git push` to `main` triggers a **4-stage GitHub Actions pipeline**. Each stage must pass before the next begins — bad code never reaches the server.

```
git push origin main
        │
        ▼
┌───────────────────────┐
│  Stage 1: Code Quality │
│  · ESLint (frontend)   │
│  · .env commit check   │
└──────────┬────────────┘
           │ ✅ PASS
┌──────────▼────────────┐
│  Stage 2: Docker Build │
│  · Build 5 images      │
│  · GitHub layer cache  │
└──────────┬────────────┘
           │ ✅ PASS
┌──────────▼────────────────┐
│  Stage 3: Security Scan    │
│  · GitLeaks (secrets)      │
│  · npm audit (3 services)  │
│  · Trivy (CVE scan)        │
└──────────┬────────────────┘
           │ ✅ PASS
┌──────────▼────────────────────────────┐
│  Stage 4: Deploy to AWS EC2            │
│  · Build React (Vite)                  │
│  · scp dist/* → EC2 Nginx root         │
│  · Upload + reload Nginx config        │
│  · git pull + docker compose up        │
└────────────────────────────────────────┘
        ~5 minutes: push → live on AWS
```

### GitHub Secrets Required

| Secret | Purpose |
|---|---|
| `EC2_HOST` | EC2 public IP or domain |
| `EC2_USER` | SSH username (`ubuntu`) |
| `EC2_SSH_KEY` | Private key for SSH access |
| `GH_PAT` | GitHub Personal Access Token for repo pull on EC2 |
| `VITE_FIREBASE_API_KEY` | Injected at build time (never committed) |

---

## DevSecOps

Security is built into every layer, not bolted on at the end.

### Security Layers

| Layer | Tool / Pattern | What It Catches |
|---|---|---|
| **Git** | `.gitignore` + CI check | `.env` files, `*.pem` keys, `tfstate` never committed |
| **Secret scanning** | GitLeaks | API keys, tokens, private keys in any file or commit |
| **Dependency audit** | npm audit | CVEs in Node.js packages |
| **Image scanning** | Trivy | OS + npm CVEs in Docker image layers |
| **Session security** | HttpOnly cookies | Session token unreachable by JavaScript (XSS-safe) |
| **Service isolation** | `x-internal-secret` header | Direct access to microservices without Gateway → rejected |
| **Payment integrity** | `crypto.timingSafeEqual` | Timing attacks on Razorpay HMAC signature |
| **Credit safety** | Atomic MongoDB ops | Race condition overdraft on credit deduction |

### Secure Code Patterns

```js
// HttpOnly session cookie — JS cannot read it
cookie: { httpOnly: true, secure: true, sameSite: "lax", maxAge: SEVEN_DAYS_MS }

// Timing-safe Razorpay verification
crypto.timingSafeEqual(expectedBuffer, receivedBuffer)

// Atomic credit deduction — prevents overdraft
User.findOneAndUpdate(
  { _id: userId, credits: { $gte: cost } },   // fails if insufficient
  { $inc: { credits: -cost } },
  { new: true }
)
```

---

## Getting Started

### Prerequisites

- **Docker Desktop** (running)
- **Node.js** v20+

### 1. Clone

```bash
git clone https://github.com/DharmPatel2302/NOVA-AI.git
cd NOVA-AI
```

### 2. Configure `.env` files

| File | Required Keys |
|---|---|
| `backend/gateway/.env` | `SESSION_SECRET`, `INTERNAL_SERVICE_SECRET`, `REDIS_URL` |
| `backend/services/auth/.env` | `MONGODB_URI`, `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` |
| `backend/services/agent/.env` | `GROQ_API_KEY`, `GOOGLE_API_KEY`, `TAVILY_API_KEY`, `QDRANT_ENDPOINT`, `QDRANT_API_KEY` |
| `backend/services/billing/.env` | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `MONGODB_URI` |
| `frontend/.env` | `VITE_SERVER_URL=http://localhost:8000`, `VITE_FIREBASE_*` |

### 3. Start the backend

```bash
cd backend
docker compose up --build -d
docker compose ps        # all 6 should show "healthy"
```

### 4. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

### 5. Open `http://localhost:5173`

Sign in with Google → all 8 agents are live immediately.

### Daily Commands

```bash
cd backend && docker compose up -d        # start
cd backend && docker compose down         # stop
docker compose logs -f agent-service      # debug
```

---

## Project Structure

```
nova-ai/
├── .github/workflows/deploy.yml   # 4-stage CI/CD pipeline
├── backend/
│   ├── gateway/                   # API Gateway — session verify + proxy
│   └── services/
│       ├── agent/                 # LangGraph engine — all 8 AI agents
│       │   ├── agents/            # Individual agent implementations
│       │   ├── graph/             # LangGraph state machine
│       │   └── config/            # LLM clients, vector DB, multer
│       ├── auth/                  # Firebase auth + user profiles + credits
│       ├── chat/                  # Conversation persistence
│       └── billing/               # Razorpay + credit management
├── frontend/src/
│   ├── components/                # Chat, Monaco, Sidebar, Artifacts
│   ├── pages/                     # Landing + Workspace
│   └── redux/                     # State slices
├── k8s/                           # Kubernetes manifests (HPA, StatefulSet)
├── terraform/                     # AWS IaC (EC2, S3, ASG, CloudWatch)
├── nginx/                         # Reverse proxy config
└── imgs/                          # Project screenshots
```

---

## Author

**Dharm Patel** — 23BCE224, Nirma University

[![GitHub](https://img.shields.io/badge/GitHub-DharmPatel2302-181717?style=for-the-badge&logo=github)](https://github.com/DharmPatel2302)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dharm_Patel-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/dharm-patel-2aa66427b/)

---

## License

[MIT](LICENSE) © 2026 Dharm Patel
