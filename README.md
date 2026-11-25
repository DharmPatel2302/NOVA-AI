# NOVA AI — Production-Grade Multi-Agent AI Platform

<div align="center">

![NOVA AI](https://img.shields.io/badge/NOVA%20AI-Multi--Agent%20Platform-7c3aed?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?style=flat-square&logo=node.js)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-FF6B6B?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat-square&logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestrated-326CE5?style=flat-square&logo=kubernetes)
![AWS](https://img.shields.io/badge/AWS-Deployed-FF9900?style=flat-square&logo=amazonaws)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**An enterprise-grade, microservices-powered AI workspace featuring dynamic multi-agent orchestration, live code execution, real-time web intelligence, multimodal vision analysis, and vector-backed document RAG.**

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running Locally](#running-locally)
- [Docker Setup](#docker-setup)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Infrastructure as Code (Terraform)](#infrastructure-as-code-terraform)
- [CI/CD Pipeline](#cicd-pipeline)
- [DevSecOps Security Layers](#devsecops-security-layers)
- [Cloud Deployment (AWS)](#cloud-deployment-aws)
- [Live URLs](#live-urls)
- [Author](#author)

---

## Overview

NOVA AI is a full-stack, distributed conversational intelligence platform engineered with the MERN stack and LangGraph. It intelligently classifies and routes user queries across **8 specialized AI agents** — spanning live web research, interactive coding, document synthesis, multimodal image analysis, and vector-embedded PDF search.

A user signs in with Google, opens the workspace, and types a request. The system automatically identifies their intent and routes it to the right AI specialist — no manual selection needed. Every action is credit-gated, billed atomically, and secured at every layer from the cookie to the database operation.

Built with microservice isolation, credit-based usage governance, and stateful session caching, NOVA AI bridges high-performance AI orchestration with a responsive, developer-centric user experience.

---

## Features

### Authentication & Session Management

- **Firebase Google Sign-In** — streamlined OAuth flow via Firebase Authentication
- **Redis-Backed 7-Day Sessions** — high-speed stateful session verification at the API Gateway with automatic expiration
- **Secure Microservice Propagation** — Gateway enforces authentication and injects verified user identity (`x-user-id`) and an internal service secret into downstream calls, preventing unauthorized direct access

### Multi-Agent AI System (8 Specialized Agents)

Orchestrated via a centralized **LangGraph** state machine with LLM-powered intent classification:

#### User-Selectable Agents

| Agent | Description | Models / Services |
|---|---|---|
| **Chat Agent** | Conversational general assistant with memory | Groq, Google Gemini + Redis memory + MongoDB persistence |
| **Search Agent** | Real-time web intelligence with source citations | Tavily Search API |
| **Coding Agent** | Generates HTML/CSS/JS rendered in a live Monaco Editor sandbox | Groq + OpenRouter (DeepSeek) |
| **PDF Generation Agent** | Synthesizes styled, downloadable PDF reports | PDFKit |
| **Presentation Agent** | Designs and exports `.pptx` slide decks | pptxgenjs |
| **Image Generation Agent** | High-resolution image synthesis with prompt enhancement | Pollinations.ai |

#### Auto-Routed Agents (triggered by file uploads)

| Agent | Trigger | Description |
|---|---|---|
| **Image Analyzer Agent** | Image attachment uploaded | Multi-modal scene analysis, text extraction (OCR), visual comprehension |
| **PDF RAG Agent** | PDF document uploaded | Chunks text, generates vector embeddings, performs semantic similarity search |

### Credit & Billing Governance

- **Razorpay Payment Integration** — checkout for purchasing credit packs with HMAC signature verification
- **Atomic Credit Deduction** — MongoDB `findOneAndUpdate` validates and decrements balance in a single atomic operation before any expensive AI workflow runs
- **Transaction History** — audit logs for purchases and usage tracked in MongoDB

### Document Handling & Vector RAG

- **Vector Embedding Pipeline** — uploaded PDFs are chunked and indexed into Qdrant for semantic retrieval-augmented generation
- **Cascading Cleanup** — deleting a conversation cascades across MongoDB (chat history), Redis (memory cache), and Qdrant (vector points)

### Frontend Workspace

- **Split-Screen Workspace** — chat panel on the left, live-preview code artifact panel (Monaco Editor) on the right
- **Theme Engine** — dark/light modes with automatic OS preference detection
- **Voice Input** — speech-to-text via the native Web Speech API
- **Responsive Design** — React 19, Redux Toolkit, Tailwind CSS, Framer Motion animations

---

## Architecture

NOVA AI employs an isolated microservices architecture fronted by a reverse-proxy API Gateway. All client requests undergo Redis session authentication before being routed via secure internal headers to specialized downstream services.

```
                              ┌─────────────────────────┐
                              │      React Frontend      │
                              │  (Vite + Redux + Tailwind)│
                              └────────────┬────────────┘
                                           │  HTTPS / HttpOnly Cookies
                                           ▼
                              ┌─────────────────────────┐
                              │       API Gateway        │
                              │        (Port 8000)       │
                              │   ┌──────────────────┐   │
                              │   │  verifySession() │   │  ← Redis session check
                              │   └──────────────────┘   │
                              └──┬──────┬────────┬───────┘
                                 │      │        │
                 ┌───────────────┘      │        └─────────────────┐
                 ▼                      ▼                           ▼
     ┌────────────────────┐  ┌─────────────────────┐  ┌────────────────────┐
     │    Auth Service    │  │    Chat Service      │  │  Billing Service   │
     │     (Port 8001)    │  │     (Port 8002)      │  │    (Port 8004)     │
     │  Firebase + Mongo  │  │  Conversation Mgmt   │  │ Razorpay + Credits │
     └────────────────────┘  └──────────┬──────────┘  └────────────────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │    Agent Service     │
                              │     (Port 8003)      │
                              │  ┌───────────────┐   │
                              │  │  LangGraph    │   │
                              │  │  Router Node  │   │
                              │  └──────┬────────┘   │
                              └─────────┼────────────┘
                                        │
        ┌──────────┬───────────┬────────┼────────┬──────────┐
        ▼          ▼           ▼        ▼        ▼          ▼
   [Chat Agent] [Search]  [Coding] [PDF/PPT] [Image Gen] [RAG/Vision]
   Groq/Gemini  Tavily   Groq+DS  PDFKit/   Pollinations  Qdrant +
                                  pptxgenjs    .ai        Gemini Vision
```

### Request Lifecycle

1. **Client** sends request with HTTP-only session cookie to the Gateway on port `8000`.
2. **Gateway** calls `verifySession()` against Redis. Invalid sessions get a 401 immediately.
3. **Gateway** injects `x-user-id` and `x-internal-secret` headers, then proxies to the correct service:
   - `/api/auth` → Auth Service `:8001` — Firebase token validation, user profiles, credit balance
   - `/api/chat` → Chat Service `:8002` — conversation persistence and thread management
   - `/api/agent` → Agent Service `:8003` — LangGraph graph execution, LLM calls, file processing
   - `/api/billing` → Billing Service `:8004` — Razorpay orders and atomic credit updates
4. **Agent Service** loads chat history from MongoDB and runs the LangGraph graph.
5. **Router Node** (LLM-powered) classifies intent and selects one of 8 agents.
6. **Credit Check Node** validates and deducts credits atomically before running the agent.
7. The selected **agent** executes — calls LLMs, searches the web, generates files, or queries Qdrant.
8. Response is saved to MongoDB via the Chat Service and returned to the frontend.

---

## Tech Stack

| Domain | Technologies |
|---|---|
| **Frontend** | React 19 (Vite), Redux Toolkit, Tailwind CSS v4, Monaco Editor, Framer Motion, Lucide Icons, Web Speech API |
| **Backend** | Node.js v20, Express.js v5 (5 independent microservices) |
| **AI & Orchestration** | LangGraph, LangChain, Groq, Google Gemini (Flash + Vision), OpenRouter (DeepSeek), Tavily API, Pollinations.ai |
| **Vector Database** | Qdrant Cloud |
| **Databases & Caching** | MongoDB Atlas (Mongoose), Redis (ioredis), connect-redis |
| **Authentication** | Firebase Admin SDK (Google OAuth), express-session |
| **Payments** | Razorpay Node SDK |
| **File Generation** | PDFKit, pptxgenjs, pdf-parse |
| **Containerization** | Docker, Docker Compose (5 service Dockerfiles with shared root context) |
| **Orchestration** | Kubernetes (K8s) with HPA, StatefulSet, Secrets, ConfigMaps, Ingress |
| **Infrastructure as Code** | Terraform (AWS EC2, S3, ASG, CloudWatch, Elastic IP) |
| **CI/CD** | GitHub Actions (4-stage pipeline: Lint → Build → Security → Deploy) |
| **Security** | Trivy, GitLeaks, npm audit, httpOnly cookies, `crypto.timingSafeEqual`, atomic MongoDB ops |
| **Cloud** | AWS ap-south-1 (Mumbai) — EC2, S3, ASG, CloudWatch |

---

## Project Structure

```
nova-ai/
├── .github/
│   └── workflows/
│       └── deploy.yml          # 4-stage CI/CD pipeline
│
├── backend/
│   ├── gateway/                # API Gateway — session verification, CORS, reverse proxy
│   │   ├── middleware/
│   │   │   └── verifySession.js
│   │   ├── utils/
│   │   │   └── proxyWithHeader.js
│   │   └── index.js
│   │
│   ├── services/
│   │   ├── agent/              # LangGraph engine — all 8 AI agents
│   │   │   ├── agents/         # Individual agent implementations
│   │   │   ├── graph/          # LangGraph state machine (graph, router, credit check)
│   │   │   ├── config/         # LLM clients, vector DB, multer, Tavily
│   │   │   └── utils/          # PDF gen, PPT gen, message formatting
│   │   │
│   │   ├── auth/               # Firebase auth, user profiles, credit balance
│   │   │   ├── config/         # Firebase admin, DB, credit costs
│   │   │   ├── controllers/
│   │   │   ├── middlewares/    # internalAuth, requireAuth
│   │   │   └── models/
│   │   │
│   │   ├── billing/            # Razorpay integration, payment verification
│   │   └── chat/               # Conversation persistence, message history
│   │
│   ├── shared/
│   │   ├── redis/              # Shared Redis client module
│   │   └── s3/                 # Storage helper (migration in progress)
│   │
│   └── docker-compose.yml      # Local Redis + all 5 services
│
├── frontend/
│   └── src/
│       ├── components/         # UI components (Chat, Artifacts, Monaco, Sidebar)
│       ├── pages/              # Home page (main workspace)
│       ├── redux/              # Redux Toolkit state slices
│       ├── features/           # API client calls
│       └── utils/              # Firebase client, helpers
│
├── k8s/                        # Kubernetes manifests
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secrets.yaml
│   ├── redis.yaml              # StatefulSet with PVC
│   ├── auth.yaml / chat.yaml / agent.yaml / billing.yaml / gateway.yaml
│   ├── hpa.yaml                # HPA for agent (1-5 pods), gateway (1-3), chat (1-3)
│   └── ingress.yaml
│
├── terraform/                  # Infrastructure as Code
│   ├── main.tf / variables.tf / outputs.tf
│   ├── ec2.tf                  # EC2 + Security Group + Elastic IP
│   ├── s3.tf                   # S3 static website hosting
│   ├── asg.tf                  # Auto Scaling Group + CloudWatch alarms
│   └── user_data.sh            # EC2 self-configuration boot script
│
├── nginx/
│   └── nova-ai.conf            # Nginx reverse proxy config
│
├── docs/
│   ├── KUBERNETES.md
│   ├── CICD.md
│   ├── DEPLOYMENT.md
│   └── TERRAFORM.md
│
├── Makefile                    # Shortcuts: make up / down / build / logs
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** `v20.x` or higher
- **npm** `v10.x` or higher
- **Docker** and **Docker Compose**
- **MongoDB** Atlas URI (or local MongoDB instance)
- **Redis** (local via Docker Compose or Redis Cloud)

### Clone the Repository

```bash
git clone https://github.com/DharmPatel2302/NOVA-AI.git
cd NOVA-AI
```

---

## Environment Variables

Create a `.env` file in each service directory. The variable names are listed below — fill in your actual values.

#### `backend/gateway/.env`

```env
PORT=8000
AUTH_SERVICE=http://localhost:8001
CHAT_SERVICE=http://localhost:8002
AGENT_SERVICE=http://localhost:8003
BILLING_SERVICE=http://localhost:8004
FRONTEND_URL=http://localhost:5173
REDIS_URL=redis://localhost:6379
SESSION_SECRET=your_session_secret_key
INTERNAL_SERVICE_SECRET=your_internal_service_secret
```

#### `backend/services/auth/.env`

```env
PORT=8001
MONGODB_URI=your_mongodb_connection_string
FRONTEND_URL=http://localhost:5173
SESSION_SECRET=your_session_secret_key
REDIS_URL=redis://localhost:6379
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_firebase_client_email
FIREBASE_PRIVATE_KEY=your_firebase_private_key
INTERNAL_SERVICE_SECRET=your_internal_service_secret
```

#### `backend/services/chat/.env`

```env
PORT=8002
MONGODB_URI=your_mongodb_connection_string
INTERNAL_SERVICE_SECRET=your_internal_service_secret
```

#### `backend/services/agent/.env`

```env
PORT=8003
REDIS_URL=redis://localhost:6379
INTERNAL_SERVICE_SECRET=your_internal_service_secret
AUTH_SERVICE_URL=http://localhost:8001
CHAT_SERVICE_URL=http://localhost:8002

# AI Model & Search Providers
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_gemini_api_key
OPENROUTER_API_KEY=your_openrouter_key
TAVILY_API_KEY=your_tavily_api_key

# Vector Database (PDF RAG)
QDRANT_ENDPOINT=your_qdrant_endpoint
QDRANT_API_KEY=your_qdrant_api_key
```

#### `backend/services/billing/.env`

```env
PORT=8004
MONGODB_URI=your_mongodb_connection_string
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
AUTH_SERVICE_URL=http://localhost:8001
INTERNAL_SERVICE_SECRET=your_internal_service_secret
```

#### `frontend/.env`

```env
VITE_SERVER_URL=http://localhost:8000
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

---

## Running Locally

### Option A: Manual (separate terminals)

**Step 1 — Start Redis:**

```bash
cd backend
docker compose up -d redis
```

**Step 2 — Start each backend service** (run `npm install && npm run dev` in separate terminals):

```bash
# Terminal 1
cd backend/gateway && npm install && npm run dev

# Terminal 2
cd backend/services/auth && npm install && npm run dev

# Terminal 3
cd backend/services/chat && npm install && npm run dev

# Terminal 4
cd backend/services/agent && npm install && npm run dev

# Terminal 5
cd backend/services/billing && npm install && npm run dev
```

**Step 3 — Start the frontend:**

```bash
# Terminal 6
cd frontend && npm install && npm run dev
```

Open `http://localhost:5173` in your browser.

### Option B: Makefile shortcuts (Docker)

```bash
cd backend

make build      # Build all Docker images
make up         # Start all 6 containers
make ps         # Check status
make logs       # Tail all logs
make down       # Stop everything
make restart    # Rebuild and restart
```

---

## Docker Setup

Each microservice has a dedicated `Dockerfile`. Because services share `backend/shared/` (Redis client), all images must be built from the `backend/` root directory context:

```bash
cd backend

docker build -t nova-gateway    -f gateway/Dockerfile .
docker build -t nova-auth       -f services/auth/Dockerfile .
docker build -t nova-chat       -f services/chat/Dockerfile .
docker build -t nova-agent      -f services/agent/Dockerfile .
docker build -t nova-billing    -f services/billing/Dockerfile .
```

Or start everything in one command:

```bash
docker compose up --build
```

The `docker-compose.yml` sets `context: .` for all services and handles the shared module resolution automatically.

---

## Kubernetes Deployment

NOVA AI runs on Kubernetes with self-healing deployments, encrypted secrets, and Horizontal Pod Autoscaling.

**Cluster:** Docker Desktop Kubernetes (local) or K3s on EC2 (cloud)  
**Namespace:** `nova-ai`

### Apply all manifests

```bash
# Apply in order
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

# Or apply everything at once
kubectl apply -f k8s/
```

### Verify the deployment

```bash
kubectl get pods -n nova-ai
# NAME                               READY   STATUS    RESTARTS
# agent-service-c88698894-gs68w      1/1     Running   0
# auth-service-7b4b49f565-jk95g      1/1     Running   0
# billing-service-7c8846c5d7-9m47k   1/1     Running   0
# chat-service-df7cc6c77-gfjws       1/1     Running   0
# gateway-8dd87fb7d-f69t4            1/1     Running   0
# redis-0                            1/1     Running   0

kubectl get hpa -n nova-ai
# NAME          TARGETS       MINPODS   MAXPODS   REPLICAS
# agent-hpa     cpu: 0%/70%   1         5         1
# chat-hpa      cpu: 4%/70%   1         3         1
# gateway-hpa   cpu: 2%/70%   1         3         1
```

### Self-Healing Demo

```bash
# Kill the agent pod — simulates a crash
kubectl delete pod -l app=agent-service -n nova-ai

# Watch Kubernetes automatically restart it (~10 seconds)
kubectl get pods -n nova-ai -w
```

### Key Kubernetes Features

| Feature | Implementation |
|---|---|
| Self-healing | Deployment controllers — crashed pods restart in ~10 seconds automatically |
| Secret management | K8s Secrets — API keys stored base64-encoded, never visible in `kubectl describe` |
| Autoscaling | HPA on agent (1-5 pods), gateway (1-3), chat (1-3) — scales at 70% CPU |
| Persistent storage | Redis uses a StatefulSet with a 1Gi PVC — session data survives pod restarts |
| Resource isolation | CPU/memory limits per service — agent gets 512Mi/500m; others 256Mi/200m |

---

## Infrastructure as Code (Terraform)

Running `terraform apply` provisions **14 AWS resources** in Mumbai (ap-south-1) in ~3 minutes:

```
AWS ap-south-1 (Mumbai)
├── EC2 t3.micro (nova-ai-server)         → Runs all Docker containers
├── Elastic IP (65.2.232.188)             → Fixed public IP
├── Security Group (nova-ai-sg)           → Firewall: ports 22, 80, 8000-8004
├── S3 Bucket (nova-ai-frontend-19d45e08) → React static website hosting
├── Launch Template                       → Blueprint for ASG-created EC2s
├── Auto Scaling Group (nova-ai-asg)      → Min: 1, Max: 2 instances
├── CloudWatch Alarm (nova-ai-cpu-high)   → CPU > 70% for 2 min → scale out
└── CloudWatch Alarm (nova-ai-cpu-low)    → CPU < 30% for 10 min → scale in
```

### Commands

```bash
cd terraform

terraform init      # Download AWS provider (one-time)
terraform plan      # Preview what will be created — no changes made
terraform apply     # Provision everything on AWS
terraform output    # Print EC2 IP, SSH command, and all URLs
terraform destroy   # Tear down all resources
```

The `user_data.sh` boot script runs automatically on EC2's first start — it installs Docker, clones the GitHub repo, and runs `docker compose up`. A fresh Ubuntu server goes from bare OS to fully running in ~5 minutes with zero manual SSH.

---

## CI/CD Pipeline

Every `git push` to `main` triggers a **4-stage GitHub Actions pipeline**:

```
git push origin main
        ↓
┌──────────────────────────┐
│  Stage 1: Code Quality   │
│  · ESLint on frontend    │
│  · .env commit check     │
└──────────┬───────────────┘
           │ PASS ✅
┌──────────▼───────────────┐
│  Stage 2: Build          │
│  · Build 5 Docker images │
│  · GitHub layer cache    │
└──────────┬───────────────┘
           │ PASS ✅
┌──────────▼───────────────┐
│  Stage 3: Security Scan  │
│  · GitLeaks (secrets)    │
│  · npm audit (3 services)│
│  · Trivy (CVE scan)      │
└──────────┬───────────────┘
           │ PASS ✅
┌──────────▼─────────────────────────┐
│  Stage 4: Deploy to AWS EC2        │
│  · Build React frontend            │
│  · scp dist/* → EC2 Nginx root     │
│  · Upload + reload Nginx config    │
│  · git pull + docker compose up    │
└────────────────────────────────────┘
        ↓
   Live on AWS — from push to deployed in under 5 minutes
```

Stages run sequentially — a failure in Stage 1 blocks Stage 2, 3, and 4. Bad code never reaches the server.

---

## DevSecOps Security Layers

Security is built into every layer, not added at the end:

### Layer 1 — Secret Protection (Git)
`.gitignore` permanently blocks `.env` files, `*.pem` SSH keys, `terraform.tfvars`, and `terraform.tfstate` from being tracked. The CI/CD pipeline adds a second `.env` commit check in Stage 1.

### Layer 2 — Dependency Scanning
`npm audit --audit-level=high` runs automatically on every push across the frontend, auth service, and agent service, checking against the Node.js CVE database.

### Layer 3 — Docker Image Scanning (Trivy)
Trivy scans every built Docker image layer by layer — OS packages, npm packages, and application code — for known CVEs before any image reaches the server.

### Layer 4 — Secret Leak Detection (GitLeaks)
GitLeaks scans every file and every commit for patterns matching API keys, private keys, tokens, and passwords. A hardcoded secret blocks deployment immediately.

### Layer 5 — Gateway Security
- CORS locked to a specific origin (never `*`)
- `Cross-Origin-Opener-Policy` header set for Google OAuth popup support
- `verifySession` middleware runs on all protected routes — services receive `x-user-id` only after a valid session is confirmed
- `x-internal-secret` header required on all inter-service endpoints — rejects external requests that bypass the Gateway

### Layer 6 — Secure Coding Patterns

**httpOnly session cookies** — JavaScript cannot read the session cookie; XSS attacks cannot steal it:
```javascript
cookie: { httpOnly: true, secure: true, sameSite: "lax", maxAge: SEVEN_DAYS_MS }
```

**Timing-safe payment verification** — prevents timing attacks on Razorpay signature comparison:
```javascript
crypto.timingSafeEqual(expectedBuffer, receivedBuffer)
```

**Atomic credit deduction** — prevents race conditions where concurrent requests could overspend credits:
```javascript
User.findOneAndUpdate(
  { _id: userId, credits: { $gte: cost } },  // condition
  { $inc: { credits: -cost } },              // deduct
  { new: true }
)
```

---

## Cloud Deployment (AWS)

The full stack is deployed to **AWS ap-south-1 (Mumbai)** — entirely provisioned via Terraform.

```
EC2 t3.micro — 65.2.232.188 (Elastic IP)
├── Nginx (port 80)       → Serves React frontend
├── Gateway               → Docker container (port 8000)
├── Auth Service          → Docker container (port 8001)
├── Chat Service          → Docker container (port 8002)
├── Agent Service         → Docker container (port 8003)
├── Billing Service       → Docker container (port 8004)
└── Redis                 → Docker container (port 6379)

S3 Bucket — nova-ai-frontend-19d45e08
└── React build files (static website hosting)

Auto Scaling Group — nova-ai-asg
├── Min: 1, Max: 2 instances
├── CloudWatch CPU-High (>70% for 2 min) → launches new EC2
└── CloudWatch CPU-Low (<30% for 10 min) → terminates extra EC2

External Cloud Services:
├── MongoDB Atlas (ap-south-1 Mumbai)   → User data, chat history
└── Qdrant Cloud (sa-east-1 São Paulo)  → PDF vector embeddings
```

### Two-Level Auto Scaling

| Level | What Scales | Trigger | Speed |
|---|---|---|---|
| **K8s HPA** | Pods inside one EC2 | CPU > 70% | ~20 seconds (free) |
| **AWS ASG** | Entire EC2 instances | EC2 CPU > 70% for 2 min | 3-5 minutes (extra cost) |

HPA handles the majority of traffic spikes. ASG is the last resort for sustained extreme load.

---

## Live URLs

| Resource | URL |
|---|---|
| **Primary App** | `http://65.2.232.188.nip.io` |
| **API Gateway Health** | `http://65.2.232.188.nip.io/api/health` |
| **Raw EC2 IP** | `http://65.2.232.188` |
| **S3 Static Frontend** | `http://nova-ai-frontend-19d45e08.s3-website.ap-south-1.amazonaws.com` |

> **Note:** The `nip.io` domain embeds the IP address (`65.2.232.188.nip.io → 65.2.232.188`) and resolves it globally for free, giving a clean URL without DNS configuration. Nginx on the EC2 proxies `/api/*` to the Gateway on port 8000, keeping the frontend and API on the same origin so session cookies work correctly.

> **Active Migration Notice:** Infrastructure was originally deployed on AWS (ECS, ECR, ElastiCache, S3, NAT Gateway, load balancers). The account has been closed and the project is being redeployed on alternative platforms. The object storage layer is migrating from AWS S3 to Cloudflare R2 or Cloudinary. Features depending on persistent file storage (generated images, PDFs, presentations) may be temporarily degraded during the transition.

---

## Author

**Dharm Patel** 

- **GitHub:** [@DharmPatel2302](https://github.com/DharmPatel2302)
- **LinkedIn:** [Dharm Patel](https://www.linkedin.com/in/dharm-patel-2aa66427b/)

> Built as a production-grade assignment project demonstrating microservices, Docker, Kubernetes, Terraform, CI/CD, DevSecOps, AWS cloud deployment, and multi-agent AI orchestration.

---

## License

This project is licensed under the [MIT License](LICENSE).
