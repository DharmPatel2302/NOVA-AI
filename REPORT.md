# NOVA AI — Technical Architecture Report

**Student:** Dharm Patel (23BCE224)
**Project:** Production-Grade Multi-Agent AI Platform
**Repository:** [github.com/DharmPatel2302/NOVA-AI](https://github.com/DharmPatel2302/NOVA-AI)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Technology 1 — Microservices Architecture](#3-technology-1--microservices-architecture)
4. [Technology 2 — Docker & Containerization](#4-technology-2--docker--containerization)
5. [Technology 3 — Kubernetes & Orchestration](#5-technology-3--kubernetes--orchestration)
6. [Technology 4 — Terraform & Infrastructure as Code](#6-technology-4--terraform--infrastructure-as-code)
7. [Technology 5 — CI/CD Pipeline (GitHub Actions)](#7-technology-5--cicd-pipeline-github-actions)
8. [Technology 6 — DevSecOps & Security Layers](#8-technology-6--devsecops--security-layers)
9. [Technology 7 — AWS Cloud Deployment](#9-technology-7--aws-cloud-deployment)
10. [Technology 8 — Multi-Agent AI System (LangGraph)](#10-technology-8--multi-agent-ai-system-langgraph)
11. [Technology 9 — Databases & State Management](#11-technology-9--databases--state-management)
12. [Technology 10 — Frontend Architecture](#12-technology-10--frontend-architecture)
13. [End-to-End Request Lifecycle](#13-end-to-end-request-lifecycle)
14. [Two-Level Autoscaling Strategy](#14-two-level-autoscaling-strategy)

---

## 1. Project Overview

NOVA AI is a full-stack, production-grade conversational AI workspace. It is not a single-model chatbot — it is a **multi-agent orchestration platform** where 8 specialized AI agents collaborate under a central LangGraph state machine to handle any class of user request.

### What the Application Does

A user signs in with Google, opens the workspace, and types a message. The platform automatically identifies what the user wants and routes to the correct AI specialist:

| User Request | Agent Triggered | Technology Used |
|---|---|---|
| General conversation | Chat Agent | Groq `gpt-oss-20b` + Redis memory |
| Live news / prices / facts | Search Agent | Tavily Search API |
| Write or debug code | Coding Agent | Groq `gpt-oss-120b` + Monaco Editor |
| Generate a PDF report | PDF Agent | Groq + PDFKit |
| Create a presentation | PPT Agent | Gemini + pptxgenjs |
| Generate an image | Image Agent | Pollinations.ai |
| Upload an image | Image Analyzer (auto) | Google Gemini Vision |
| Upload a PDF | PDF RAG Agent (auto) | Qdrant + Google Gemini |

Every action is **credit-gated** — the user purchases credits via Razorpay and credits are deducted atomically before any AI workflow runs.

---

## 2. System Architecture

### High-Level Architecture Diagram

```
                    ┌──────────────────────────────────────────┐
                    │             React Frontend                │
                    │   Vite · Redux Toolkit · Tailwind CSS v4  │
                    │   Monaco Editor · Framer Motion           │
                    └─────────────────┬────────────────────────┘
                                      │
                              HTTPS + HttpOnly Cookie
                                      │
                                      ▼
                    ┌──────────────────────────────────────────┐
                    │              API Gateway                  │
                    │              Port 8000                    │
                    │                                          │
                    │   ┌──────────────────────────────────┐   │
                    │   │   verifySession() middleware      │   │
                    │   │   Redis lookup → valid/invalid    │   │
                    │   └──────────────────────────────────┘   │
                    │                                          │
                    │   Injects:                               │
                    │   • x-user-id header                     │
                    │   • x-internal-secret header             │
                    └────────┬──────────┬──────────┬───────────┘
                             │          │          │
                  ┌──────────▼──┐  ┌────▼────┐  ┌─▼──────────┐
                  │Auth Service │  │  Chat   │  │  Billing   │
                  │Port 8001    │  │ Service │  │  Service   │
                  │             │  │Port 8002│  │  Port 8004 │
                  │ Firebase    │  │         │  │            │
                  │ Admin SDK   │  │MongoDB  │  │  Razorpay  │
                  │ MongoDB     │  │History  │  │  Credits   │
                  │ Redis       │  │         │  │  MongoDB   │
                  └─────────────┘  └────┬────┘  └────────────┘
                                        │
                                        ▼
                    ┌──────────────────────────────────────────┐
                    │             Agent Service                 │
                    │             Port 8003                     │
                    │                                          │
                    │   ┌──────────────────────────────────┐   │
                    │   │        LangGraph State Machine    │   │
                    │   │                                  │   │
                    │   │  [Router Node] ──────────────►   │   │
                    │   │  LLM intent classifier            │   │
                    │   │         │                        │   │
                    │   │  [Credit Check Node]             │   │
                    │   │  Atomic MongoDB deduction         │   │
                    │   │         │                        │   │
                    │   │  [Agent Dispatch]                │   │
                    │   └──────────────────────────────────┘   │
                    └──────────────────────────────────────────┘
                           │          │           │
              ┌────────────┼──────────┼───────────┼─────────────┐
              ▼            ▼          ▼           ▼             ▼
         Chat Agent   Search     Coding        PDF/PPT      Image/RAG
         Groq+Gemini  Tavily     Groq 120b     Gemini+      Pollinations
         Redis Mem    API        Monaco        PDFKit        Qdrant+
                                               pptxgenjs     Gemini Vision
```

### Data Flow Summary

```
Client Request
    → Gateway (session auth)
        → Auth/Chat/Agent/Billing service
            → LangGraph (classify → credit check → agent run)
                → LLM/Search/Vector API
                    → Response saved to MongoDB
                        → Response returned to client
```

---

## 3. Technology 1 — Microservices Architecture

### What is Microservices?

A microservices architecture decomposes a monolithic application into small, independent services that each own a specific business domain, communicate over HTTP/network, and can be deployed, scaled, and updated independently.

NOVA AI implements **5 independent microservices** plus an API Gateway, each running as a separate Node.js/Express process in its own Docker container.

### Service Breakdown

#### API Gateway (Port 8000)

The gateway is the **single entry point** for all client requests. Its responsibilities are:

1. **Session verification** — calls `verifySession()` middleware which looks up the session ID in Redis. If not found or expired → returns 401 immediately without touching any downstream service.
2. **Header injection** — after a valid session, injects `x-user-id` (the authenticated user's MongoDB ID) and `x-internal-secret` (a shared secret for service-to-service trust) into the proxied request.
3. **Reverse proxy** — routes requests to the correct service based on path prefix:
   - `/api/auth/*` → Auth Service `:8001`
   - `/api/chat/*` → Chat Service `:8002`
   - `/api/agent/*` → Agent Service `:8003`
   - `/api/billing/*` → Billing Service `:8004`
4. **CORS enforcement** — allows only the specific frontend origin; never `*`.

```
// Gateway: verifySession middleware logic
const session = await redis.get(`sess:${sessionId}`)
if (!session) return res.status(401).json({ error: 'Unauthorized' })

req.headers['x-user-id'] = session.userId
req.headers['x-internal-secret'] = process.env.INTERNAL_SERVICE_SECRET
// proxy to downstream service
```

#### Auth Service (Port 8001)

Handles all identity and account operations:
- **Firebase token verification** — validates Google OAuth ID tokens using Firebase Admin SDK
- **User profile management** — creates/updates user documents in MongoDB on first login
- **Credit balance** — stores and exposes current credit balance
- **Session creation** — on successful auth, creates a Redis session and sets an HttpOnly cookie

#### Chat Service (Port 8002)

Owns conversation state:
- **Conversation CRUD** — create, list, delete conversation threads
- **Message persistence** — stores every user message and AI response in MongoDB
- **Cascading delete** — when a conversation is deleted, also deletes Redis memory cache and Qdrant vector collection for that conversation ID

#### Agent Service (Port 8003)

The intelligence core. Runs the LangGraph multi-agent state machine (see Technology 8).

#### Billing Service (Port 8004)

Handles payments and credit management:
- **Razorpay order creation** — creates payment orders with amount/currency
- **Payment verification** — validates HMAC-SHA256 signatures using `crypto.timingSafeEqual`
- **Credit top-up** — after verified payment, atomically increments user credits in MongoDB

### Why Microservices?

| Benefit | Implementation in NOVA AI |
|---|---|
| **Independent scaling** | Agent service (CPU-heavy AI calls) scales to 5 pods; auth stays at 1 |
| **Fault isolation** | Billing service crash doesn't affect chat or agent services |
| **Independent deployment** | Update agent code without restarting auth/chat/billing |
| **Technology flexibility** | Each service uses only the dependencies it needs |
| **Security** | Services reject requests without `x-internal-secret` — cannot be called directly |

---

## 4. Technology 2 — Docker & Containerization

### What is Docker?

Docker packages an application and all its dependencies (Node.js runtime, npm packages, OS libraries) into a **container image** — a portable, isolated, reproducible unit that runs identically on any machine with Docker installed.

### NOVA AI's Docker Architecture

NOVA AI runs 6 containers defined in `backend/docker-compose.yml`. A key architectural decision is the **shared build context** — all service Dockerfiles are built from the `backend/` root directory, not from each service's subdirectory. This is required because services import from `backend/shared/` (the shared Redis client module).

```dockerfile
# services/agent/Dockerfile (simplified)
FROM node:20-alpine
WORKDIR /app

# 1. Install root-level shared dependencies first
COPY package*.json ./
RUN npm ci --omit=dev

# 2. Install service-specific dependencies
COPY services/agent/package*.json ./services/agent/
WORKDIR /app/services/agent
RUN npm ci --omit=dev --legacy-peer-deps

# 3. Copy application code (after deps — maximizes layer cache hits)
WORKDIR /app
COPY services/agent/ ./services/agent/
COPY shared/ ./shared/

# 4. Create temp upload directory
RUN mkdir -p /app/services/agent/temp/uploads

WORKDIR /app/services/agent
CMD ["node", "index.js"]
```

### Layer Caching Strategy

The Dockerfile is ordered deliberately to **maximize Docker's layer cache**:
1. `package*.json` files copied first → `npm ci` runs only when dependencies change
2. Source code copied last → code changes only invalidate the final layers
3. Result: a typical code change rebuilds in ~5 seconds instead of ~2 minutes

### Docker Compose Configuration

```yaml
# Key patterns in docker-compose.yml

services:
  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]  # other services wait for this

  agent-service:
    build:
      context: .                           # shared root context
      dockerfile: services/agent/Dockerfile
    env_file: services/agent/.env
    environment:
      - REDIS_URL=redis://redis:6379       # Docker DNS — container name as hostname
      - CHAT_SERVICE_URL=http://chat-service:8002
    depends_on:
      redis:
        condition: service_healthy         # strict dependency ordering
      chat-service:
        condition: service_healthy

volumes:
  redis-data:                              # named volume — persists across restarts
```

### Container Communication

Containers communicate using **Docker's internal DNS**. Each container's name is a resolvable hostname on the `bridge` network. The agent service calls `http://chat-service:8002/messages` and Docker resolves `chat-service` to the correct container IP automatically. No hardcoded IPs.

### Commands Reference

```bash
docker compose up -d                     # start all 6 containers detached
docker compose up --build -d             # rebuild images and start
docker compose up -d --no-deps \
  --build agent-service                  # rebuild one service only
docker compose down                      # stop and remove containers
docker compose down -v --rmi local       # full clean (containers + volumes + images)
docker compose logs -f agent-service     # stream logs from one service
docker compose ps                        # check health status of all containers
```

---

## 5. Technology 3 — Kubernetes & Orchestration

### What is Kubernetes?

Kubernetes (K8s) is a container orchestration platform. Where Docker Compose runs containers on a single machine, Kubernetes manages containers across a **cluster of machines** — automatically restarting crashed pods, distributing load, scaling horizontally, and rolling out updates with zero downtime.

### NOVA AI's Kubernetes Setup

```
Namespace: nova-ai
│
├── Deployments (self-healing, rolling updates)
│   ├── gateway         replicas: 1 → HPA scales to 3
│   ├── auth-service    replicas: 1 (stateless, light)
│   ├── chat-service    replicas: 1 → HPA scales to 3
│   ├── agent-service   replicas: 1 → HPA scales to 5
│   └── billing-service replicas: 1
│
├── StatefulSet (ordered, stable identity)
│   └── redis-0         PVC: 1Gi (session data persists pod restarts)
│
├── Services (stable DNS endpoints)
│   ├── gateway-service      ClusterIP + NodePort :30000
│   ├── auth-service         ClusterIP
│   ├── chat-service         ClusterIP
│   ├── agent-service        ClusterIP
│   ├── billing-service      ClusterIP
│   └── redis                ClusterIP (headless)
│
├── HorizontalPodAutoscaler
│   ├── agent-hpa     min:1 max:5  CPU target: 70%
│   ├── gateway-hpa   min:1 max:3  CPU target: 70%
│   └── chat-hpa      min:1 max:3  CPU target: 70%
│
├── Secrets (base64-encoded, never in kubectl describe output)
│   └── nova-ai-secrets  API keys, DB URIs, session secrets
│
├── ConfigMap
│   └── nova-ai-config   Non-sensitive env vars (ports, URLs)
│
└── Ingress
    └── Routes /api/* → gateway-service
```

### Why StatefulSet for Redis?

Redis stores session data — it needs **stable storage** (PersistentVolumeClaim) and a **stable hostname** (`redis-0`) so the other services always know where to find it. A regular Deployment would lose session data if the pod was rescheduled. A StatefulSet guarantees:
- Stable pod name: always `redis-0`
- Stable storage: PVC survives pod deletion and rescheduling
- Ordered startup/shutdown

### Horizontal Pod Autoscaling

The HPA controller monitors CPU utilization every 15 seconds. When the agent service's CPU exceeds 70%, it creates additional pod replicas (up to 5). When load drops, it scales back down.

```yaml
# k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: agent-hpa
  namespace: nova-ai
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: agent-service
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Self-Healing Demonstration

Kubernetes Deployments have a **reconciliation loop** — the control plane continuously compares the desired state (1 replica) with the actual state (0 replicas after a crash) and acts to restore it.

```bash
# Simulate a pod crash
kubectl delete pod -l app=agent-service -n nova-ai

# K8s detects the pod is gone and immediately creates a new one
# Recovery time: ~10 seconds
kubectl get pods -n nova-ai -w
```

### Resource Limits

Each pod has CPU and memory limits to prevent one service from starving others:

| Service | Memory Limit | CPU Limit |
|---|---|---|
| Agent | 512Mi | 500m |
| Gateway | 256Mi | 300m |
| Auth/Chat/Billing | 256Mi | 200m |
| Redis | 128Mi | 200m |

---

## 6. Technology 4 — Terraform & Infrastructure as Code

### What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool by HashiCorp. Instead of manually clicking through the AWS console, you define your infrastructure in `.tf` files using HCL (HashiCorp Configuration Language). Terraform tracks the current state of infrastructure and applies only the changes needed to reach the desired state.

### Why IaC?

| Traditional (manual) | Infrastructure as Code (Terraform) |
|---|---|
| Click through AWS console | Declare in `.tf` files |
| Hard to reproduce | `terraform apply` → identical environment every time |
| No change history | Git-tracked — every infra change is a commit |
| Risk of human error | Reviewed and planned before applying |
| Hard to destroy cleanly | `terraform destroy` removes everything in the right order |

### NOVA AI's Terraform Resources

Running `terraform apply` creates **14 AWS resources** in ~3 minutes:

```hcl
# ec2.tf — Compute
resource "aws_instance" "nova_ai_server" {
  ami                    = "ami-0644c826df601fd4f"  # Ubuntu 22.04 ap-south-1
  instance_type          = "t3.micro"
  key_name               = var.key_name
  vpc_security_group_ids = [aws_security_group.nova_ai_sg.id]
  user_data              = file("user_data.sh")     # auto-configure on boot

  tags = { Name = "nova-ai-server", Project = "nova-ai" }
}

resource "aws_eip" "nova_ai_eip" {
  instance = aws_instance.nova_ai_server.id         # fixed public IP
}

# Security group — firewall rules
resource "aws_security_group" "nova_ai_sg" {
  ingress { from_port = 22,   to_port = 22,   protocol = "tcp", cidr_blocks = ["0.0.0.0/0"] }
  ingress { from_port = 80,   to_port = 80,   protocol = "tcp", cidr_blocks = ["0.0.0.0/0"] }
  ingress { from_port = 8000, to_port = 8004, protocol = "tcp", cidr_blocks = ["0.0.0.0/0"] }
  egress  { from_port = 0,    to_port = 0,    protocol = "-1",  cidr_blocks = ["0.0.0.0/0"] }
}

# s3.tf — Static frontend hosting
resource "aws_s3_bucket" "frontend" {
  bucket = "nova-ai-frontend-${random_id.bucket_suffix.hex}"
}

resource "aws_s3_bucket_website_configuration" "frontend" {
  bucket         = aws_s3_bucket.frontend.id
  index_document { suffix = "index.html" }
  error_document { key    = "index.html" }  # SPA fallback
}

# asg.tf — Auto Scaling Group
resource "aws_autoscaling_group" "nova_ai_asg" {
  min_size         = 1
  max_size         = 2
  desired_capacity = 1
  launch_template  { id = aws_launch_template.nova_ai_lt.id }
}

resource "aws_cloudwatch_metric_alarm" "cpu_high" {
  alarm_name          = "nova-ai-cpu-high"
  metric_name         = "CPUUtilization"
  threshold           = 70
  evaluation_periods  = 2    # 2 × 60s = 2 minutes sustained before scaling
  alarm_actions       = [aws_autoscaling_policy.scale_out.arn]
}
```

### Zero-Touch EC2 Configuration (`user_data.sh`)

This script runs **automatically** when the EC2 instance boots for the first time. No SSH required:

```bash
#!/bin/bash
# Install Docker
apt-get update && apt-get install -y docker.io docker-compose-v2

# Start Docker daemon
systemctl start docker && systemctl enable docker

# Clone the application
git clone https://github.com/DharmPatel2302/NOVA-AI.git /home/ubuntu/nova-ai

# Start all 6 Docker containers
cd /home/ubuntu/nova-ai/backend
docker compose up -d

# A bare Ubuntu server becomes a fully running NOVA AI platform in ~5 minutes
```

### Terraform Workflow

```bash
cd terraform

# Step 1: Initialize — downloads AWS provider plugin
terraform init

# Step 2: Preview — shows exactly what will be created/modified/destroyed
terraform plan

# Step 3: Apply — provisions all 14 resources
terraform apply

# Step 4: View outputs (IPs, URLs, SSH commands)
terraform output

# Teardown — destroys everything cleanly in dependency order
terraform destroy
```

---

## 7. Technology 5 — CI/CD Pipeline (GitHub Actions)

### What is CI/CD?

**Continuous Integration (CI)** automatically builds, tests, and validates code every time a developer pushes a commit. **Continuous Deployment (CD)** automatically deploys validated code to production. Together they eliminate manual deployment steps and ensure bad code never reaches users.

### NOVA AI's 4-Stage Pipeline

The pipeline is defined in `.github/workflows/deploy.yml`. Every `git push` to `main` triggers all 4 stages sequentially:

```
Developer pushes to main
         │
         ▼
┌────────────────────────────────────────────────────┐
│ Stage 1: Code Quality                               │
│                                                    │
│ • ESLint — checks frontend code style and errors   │
│ • .env commit check — scans for accidentally       │
│   committed environment files                      │
│                                                    │
│ Failure → pipeline stops, nothing is built         │
└──────────────────────┬─────────────────────────────┘
                       │ PASS ✅
┌──────────────────────▼─────────────────────────────┐
│ Stage 2: Docker Build                               │
│                                                    │
│ • Builds all 5 service Docker images               │
│ • Uses GitHub Actions cache for Docker layers      │
│   (cache hit → build in ~20s instead of ~2 min)   │
│                                                    │
│ Failure → pipeline stops, nothing is scanned       │
└──────────────────────┬─────────────────────────────┘
                       │ PASS ✅
┌──────────────────────▼─────────────────────────────┐
│ Stage 3: Security Scan                              │
│                                                    │
│ • GitLeaks — scans ALL files and commit history    │
│   for secrets (API keys, tokens, private keys)     │
│ • npm audit — checks for CVEs in Node.js packages  │
│   across frontend, auth service, agent service     │
│ • Trivy — scans Docker image layers for OS-level   │
│   and application-level CVEs                       │
│                                                    │
│ Failure → pipeline stops, nothing is deployed      │
└──────────────────────┬─────────────────────────────┘
                       │ PASS ✅
┌──────────────────────▼─────────────────────────────┐
│ Stage 4: Deploy to AWS EC2                          │
│                                                    │
│ 1. Build React frontend (Vite)                     │
│    VITE_FIREBASE_API_KEY injected from GitHub      │
│    Secrets at build time (never committed)         │
│                                                    │
│ 2. scp dist/* → EC2:/var/www/html/                 │
│    Uploads built frontend files via SSH            │
│                                                    │
│ 3. Upload Nginx config → reload Nginx              │
│    Nginx serves React on port 80                   │
│    Proxies /api/* → Gateway on port 8000           │
│                                                    │
│ 4. SSH into EC2 → git pull → docker compose up     │
│    Backend containers updated with new code        │
│                                                    │
│ Total time: push → live = ~5 minutes               │
└────────────────────────────────────────────────────┘
```

### GitHub Secrets

Sensitive values are stored as encrypted GitHub repository secrets — never in code:

| Secret | Used In | Purpose |
|---|---|---|
| `EC2_HOST` | Stage 4 | EC2 public IP for SSH |
| `EC2_USER` | Stage 4 | SSH username (`ubuntu`) |
| `EC2_SSH_KEY` | Stage 4 | Private key for SSH authentication |
| `GH_PAT` | Stage 4 | GitHub PAT for `git pull` on EC2 |
| `VITE_FIREBASE_API_KEY` | Stage 4 | Injected into React build |

### Why Sequential Stages?

Each stage acts as a **quality gate**. A failure in Stage 1 (lint error) blocks Stage 2, 3, and 4 entirely. This guarantees:
- Code that doesn't lint never gets built
- Code that fails security scan never gets deployed
- Bad deploys cannot happen without first passing all quality checks

---

## 8. Technology 6 — DevSecOps & Security Layers

### What is DevSecOps?

DevSecOps integrates security practices into every stage of the development pipeline — not as a final audit, but as a continuous, automated process that runs on every commit.

### Layer 1 — Source Control Security (.gitignore + CI check)

`.gitignore` permanently prevents sensitive files from being tracked:
```
.env
*.pem
*.key
terraform.tfvars
terraform.tfstate
```

The CI pipeline adds a **second enforcement layer** — a `.env` commit check in Stage 1 that scans staged files and fails the build if any `.env` file was accidentally added.

### Layer 2 — Secret Leak Detection (GitLeaks)

GitLeaks scans every file in the repository AND every commit in the git history for patterns matching known secret formats:
- `gsk_...` → Groq API key
- `AIzaSy...` → Google API key
- `tvly-...` → Tavily API key
- `-----BEGIN PRIVATE KEY-----` → RSA/EC private key
- AWS access key patterns

A single leaked secret blocks deployment immediately.

### Layer 3 — Dependency Vulnerability Scanning (npm audit)

```bash
npm audit --audit-level=high
```

Runs against the Node.js CVE database across 3 packages (frontend, auth service, agent service). Any HIGH or CRITICAL severity vulnerability fails the build.

### Layer 4 — Docker Image Scanning (Trivy)

Trivy performs deep scanning of every Docker image layer:
- **OS packages** — Alpine Linux package CVEs
- **npm packages** — application dependency CVEs
- **Misconfiguration** — Dockerfile security issues

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL nova-agent-service
```

### Layer 5 — Runtime Security Patterns

**HttpOnly Session Cookies** — the session token is set with `httpOnly: true`. JavaScript running in the browser (even if injected by an XSS attack) cannot read the cookie. The only way to use it is by being the browser making HTTP requests.

```javascript
res.cookie('session', sessionId, {
  httpOnly: true,    // JS cannot read
  secure: true,      // HTTPS only
  sameSite: 'lax',   // CSRF protection
  maxAge: 7 * 24 * 60 * 60 * 1000
})
```

**Internal Service Secret** — all inter-service calls must include `x-internal-secret`. Each service's middleware rejects any request without the correct secret:

```javascript
// internalAuth.middleware.js
if (req.headers['x-internal-secret'] !== process.env.INTERNAL_SERVICE_SECRET) {
  return res.status(403).json({ error: 'Forbidden' })
}
```

This prevents an attacker who discovers an internal service URL (e.g., `http://server-ip:8001/user/credits`) from bypassing the Gateway.

**Timing-Safe Payment Verification** — Razorpay webhooks include an HMAC-SHA256 signature. A naive string comparison (`===`) is vulnerable to timing attacks — the comparison leaks information about how many characters match. `crypto.timingSafeEqual` takes the same time regardless of how many characters match:

```javascript
const expectedBuffer = Buffer.from(expectedSignature, 'hex')
const receivedBuffer = Buffer.from(receivedSignature, 'hex')
const isValid = crypto.timingSafeEqual(expectedBuffer, receivedBuffer)
```

**Atomic Credit Deduction** — MongoDB's `findOneAndUpdate` with a condition atomically validates AND deducts credits in a single database operation. This prevents a race condition where two concurrent AI requests could both see sufficient credits and both run, overdrafting the account:

```javascript
const user = await User.findOneAndUpdate(
  { _id: userId, credits: { $gte: requiredCredits } },  // atomic condition
  { $inc: { credits: -requiredCredits } },               // atomic deduction
  { new: true }
)
if (!user) throw new Error('Insufficient credits')
```

---

## 9. Technology 7 — AWS Cloud Deployment

### Infrastructure Overview

NOVA AI is deployed on **AWS ap-south-1 (Mumbai)** — entirely provisioned via Terraform.

```
┌─────────────────────────────────────────────────────────────────┐
│                    AWS ap-south-1 (Mumbai)                       │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  EC2 t3.micro — Elastic IP: 65.2.232.188               │   │
│  │                                                         │   │
│  │  ┌───────────────────────────────────────────────────┐  │   │
│  │  │  Nginx (port 80)                                  │  │   │
│  │  │  · Serves React build from /var/www/html          │  │   │
│  │  │  · Proxies /api/* → Gateway :8000                 │  │   │
│  │  └───────────────────────────────────────────────────┘  │   │
│  │                                                         │   │
│  │  Docker Compose:                                        │   │
│  │  · nova-gateway    :8000                               │   │
│  │  · nova-auth       :8001                               │   │
│  │  · nova-chat       :8002                               │   │
│  │  · nova-agent      :8003                               │   │
│  │  · nova-billing    :8004                               │   │
│  │  · redis           :6379                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  S3 Bucket: nova-ai-frontend-19d45e08                           │
│  · React static website hosting                                 │
│  · Alternative frontend URL                                     │
│                                                                 │
│  Auto Scaling Group (nova-ai-asg)                               │
│  · Min: 1, Max: 2 instances                                     │
│  · CloudWatch CPU-High (>70% × 2min) → scale out               │
│  · CloudWatch CPU-Low (<30% × 10min) → scale in                │
└─────────────────────────────────────────────────────────────────┘

External Cloud Services:
├── MongoDB Atlas (ap-south-1 Mumbai) — user data, chat history
└── Qdrant Cloud (us-east-1)         — PDF vector embeddings
```

### Nginx as Reverse Proxy

Nginx serves as the production web server on the EC2 instance:

```nginx
server {
    listen 80;
    server_name 65.2.232.188.nip.io;

    # Serve React SPA
    root /var/www/html;
    index index.html;
    location / {
        try_files $uri $uri/ /index.html;  # SPA fallback
    }

    # Proxy API calls to Gateway container
    location /api/ {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

This keeps the frontend and API on the **same origin**, which is essential for HttpOnly session cookies to work (cookies are origin-scoped).

### nip.io DNS

`65.2.232.188.nip.io` is a free wildcard DNS service. The hostname itself encodes the IP address — it always resolves to `65.2.232.188`. This gives a clean URL without requiring a paid domain or DNS configuration.

### Two-Level Autoscaling

NOVA AI implements autoscaling at two independent levels:

**Level 1 — Kubernetes HPA** (intra-EC2):
- Monitors pod CPU every 15 seconds
- Agent service: scales 1 → 5 pods at 70% CPU
- Gateway: scales 1 → 3 pods at 70% CPU
- Zero additional cost — just more processes on the same machine
- Responds in ~20 seconds

**Level 2 — AWS Auto Scaling Group** (inter-EC2):
- Monitors EC2-level CPU via CloudWatch
- Triggers when EC2 CPU > 70% for 2 consecutive minutes (not a spike)
- Launches a new t3.micro EC2 from the Launch Template
- New instance auto-configures via `user_data.sh` and starts all containers
- Responds in 3-5 minutes, incurs extra EC2 cost
- Scales back in when CPU < 30% for 10 minutes

---

## 10. Technology 8 — Multi-Agent AI System (LangGraph)

### What is LangGraph?

LangGraph is a framework for building stateful, multi-step AI workflows as directed graphs. Each node in the graph is a function that reads from and writes to a shared state object. Edges define the flow between nodes, and conditional edges allow dynamic routing based on the current state.

### NOVA AI's LangGraph State Machine

```
START
  │
  ▼
[Router Node]
  │  LLM-powered intent classifier
  │  Input: userPrompt, agentOverride, fileType, chatHistory
  │  Output: selectedAgent ("chat"|"search"|"coding"|"pdf"|"ppt"|"image"|"imageAnalyzer"|"pdfRag")
  │
  ▼ (conditional edge based on selectedAgent)
[Credit Check Node]
  │  Atomic MongoDB deduction
  │  Input: userId, selectedAgent
  │  Output: credits deducted or error
  │
  ▼ (conditional edge — error goes to END)
[Agent Node]  ← one of 8 possible nodes
  │  Executes the specific agent workflow
  │  Input: full state (prompt, history, file, conversationId)
  │  Output: response, ragContext, generatedFile
  │
  ▼
[Save Node]
  │  Persists user message + AI response to MongoDB via Chat Service
  │
  ▼
END → response returned to client
```

### Router Node (Intent Classification)

The router uses a **structured output** LLM call — the model is constrained to return only a valid agent name from an enum, never free text:

```javascript
const routerSchema = z.object({
  selectedAgent: z.enum(["chat", "search", "coding", "pdf", "ppt", "image"])
})

const structuredRouterModel = routerModel.withStructuredOutput(routerSchema)

// Classification prompt includes:
// - Current user message
// - Previous agent type (for continuity)
// - 6-category classification guide
```

**Priority system** (highest to lowest):
1. File attachment → automatic `imageAnalyzer` or `pdfRag` (no LLM call needed)
2. Manual frontend override → user clicked a chip
3. Document continuity → conversation has existing Qdrant collection → route to `pdfRag`
4. LLM auto-classification → Groq classifies the prompt

### PDF RAG Agent (Retrieval-Augmented Generation)

The PDF RAG pipeline is the most complex agent:

```
PDF Upload
    │
    ▼
1. pdf-parse        → extract raw text from PDF binary
    │
    ▼
2. RecursiveCharacterTextSplitter  → chunk text (1000 chars, 150 overlap)
    │
    ▼
3. GoogleGenerativeAIEmbeddings    → convert each chunk to 768-dim vector
    │                                 (text-embedding-004 model)
    ▼
4. Qdrant upsert                   → store vectors in conversation-scoped collection
    │                                 collection name: pdf_docs_{conversationId}
    ▼
5. User asks a question
    │
    ▼
6. Query embedding                 → embed user question to 768-dim vector
    │
    ▼
7. Qdrant similarity search        → retrieve top-6 most similar chunks (cosine distance)
    │
    ▼
8. Gemini 2.5 Flash               → generate grounded answer from retrieved context
    │
    ▼
Response to user
```

**Vague query handling** — queries like "what is this?" or "summarize" don't have a meaningful embedding for similarity search. The agent detects these and falls back to `scroll` — fetching the first N chunks by insertion order, which reliably captures the document introduction and overview.

### Memory Architecture

The Chat Agent uses a two-tier memory system:

```
Redis (short-term, fast)
└── Last N messages for the active conversation
    Key: memory:{conversationId}
    TTL: 7 days
    Used for: context window injection into LLM calls

MongoDB (long-term, persistent)
└── All messages for all conversations
    Collection: messages
    Used for: chat history sidebar, conversation reload
```

---

## 11. Technology 9 — Databases & State Management

### MongoDB Atlas (Primary Database)

MongoDB is a document-oriented NoSQL database. NOVA AI uses it via **Mongoose** (ODM) with the following collections:

| Collection | Schema | Usage |
|---|---|---|
| `users` | `{ firebaseUid, email, name, credits, createdAt }` | User profiles, credit balance |
| `conversations` | `{ userId, title, agentType, createdAt }` | Conversation thread metadata |
| `messages` | `{ conversationId, role, content, agentType, createdAt }` | Full message history |
| `transactions` | `{ userId, amount, credits, razorpayOrderId, status }` | Payment audit log |

**Why MongoDB over SQL?**
- Messages are variable-length text blobs — no fixed schema needed
- Agent responses can include structured JSON (code artifacts) or plain text
- Horizontal scaling with Atlas sharding if needed
- Atlas provides managed backups, monitoring, and replica sets in Mumbai

### Redis (Session Store + Memory Cache)

Redis is an in-memory key-value store used for two distinct purposes:

**Purpose 1 — Session Storage:**
```
Key: express:sess:{sessionId}
Value: { userId, email, name, ... }  (JSON)
TTL: 7 days

Flow:
1. User logs in → auth service creates session → stored in Redis
2. Every request → Gateway calls redis.get(sessionId)
3. Valid session found → proxy to downstream, inject x-user-id
4. Session not found → return 401 immediately (no DB query)
```

**Purpose 2 — Conversation Memory Cache:**
```
Key: memory:{conversationId}
Value: [ { role, content }, ... ]  (last N messages)
TTL: 7 days

Flow:
1. Chat agent needs context → fetch from Redis (microseconds)
2. If Redis miss → fetch from MongoDB → repopulate Redis
3. After conversation deleted → Redis key explicitly deleted
```

**Why Redis for sessions?**
Redis lookup is O(1) and takes ~1ms. If sessions were in MongoDB, every single API request would hit the database just to validate authentication — 10x slower for the most frequent operation.

### Qdrant Cloud (Vector Database)

Qdrant stores dense vector embeddings for the PDF RAG pipeline.

**Collection structure:**
```
Collection name: pdf_docs_{conversationId}
Vector size: 768 dimensions (Google text-embedding-004)
Distance metric: Cosine similarity

Point structure:
{
  id: md5(filename + chunkIndex + content),  // deterministic ID for deduplication
  vector: [0.023, -0.145, 0.892, ...],       // 768 floats
  payload: {
    content: "chunk text...",
    metadata: { conversationId, filename, chunkIndex }
  }
}
```

**Why conversation-scoped collections?**
Each conversation gets its own Qdrant collection. This provides:
- Perfect isolation — PDF from conversation A never bleeds into conversation B
- Clean deletion — deleting a conversation deletes its entire Qdrant collection
- No cross-user data contamination

---

## 12. Technology 10 — Frontend Architecture

### React 19 + Vite

The frontend is a Single Page Application (SPA) built with React 19 and bundled by Vite.

**Vite advantages over Create React App:**
- Dev server starts in <500ms (native ES modules, no bundling)
- HMR (Hot Module Replacement) updates in <100ms
- Production builds use Rollup — smaller bundles with better tree-shaking

### Redux Toolkit (State Management)

Global application state is managed with Redux Toolkit. Key slices:

```javascript
// chatSlice — conversations + messages
{
  conversations: [],
  activeConversationId: null,
  messages: [],
  isLoading: false
}

// userSlice — authentication + credits
{
  user: { id, name, email },
  credits: 64,
  isAuthenticated: false
}

// uiSlice — theme, sidebar, layout
{
  theme: 'dark',
  sidebarOpen: true,
  artifactPanelOpen: false
}
```

### Split-Screen Workspace

The workspace renders in two panels:

```
┌──────────────────────┬─────────────────────────────┐
│   Chat Panel (left)  │   Artifact Panel (right)     │
│                      │                              │
│   Conversation       │   Monaco Editor              │
│   messages,          │   Code syntax highlight      │
│   agent responses,   │   Copy button                │
│   file attachments   │   Language detection         │
│                      │                              │
└──────────────────────┴─────────────────────────────┘
```

The artifact panel only opens when the coding agent returns a code response. Monaco Editor (the same editor powering VS Code) provides syntax highlighting for 50+ languages.

### Tailwind CSS v4

Utility-first CSS framework. NOVA AI uses CSS custom properties for the theme system:

```css
/* Dark theme (default) */
:root[data-theme="dark"] {
  --bg-primary: #0d0d0d;
  --bg-secondary: #1a1a1a;
  --accent: #7c3aed;
}

/* Light theme */
:root[data-theme="light"] {
  --bg-primary: #ffffff;
  --bg-secondary: #f5f5f5;
  --accent: #7c3aed;
}
```

Theme preference is persisted in localStorage and initialized before first render to prevent flash.

---

## 13. End-to-End Request Lifecycle

Here is the complete lifecycle of a single user message — "write a Python sorting algorithm":

```
1. User types in frontend → clicks Send
   React dispatches Redux action → calls axios.post('/api/agent/prompt')
   axios sends request to http://localhost:8000/api/agent/prompt
   Cookie: session=abc123 (HttpOnly, set automatically)

2. API Gateway receives request
   verifySession('abc123') → Redis.get('sess:abc123')
   Redis returns: { userId: '6b12...', email: 'dharm@...' }
   Inject: x-user-id: 6b12..., x-internal-secret: nova-internal-...
   Proxy to Agent Service :8003

3. Agent Service — extractUser middleware
   Reads x-user-id and x-internal-secret from headers
   Validates internal secret → 403 if wrong
   Sets req.user = { id: '6b12...' }

4. LangGraph Router Node
   Checks fileType → no file attached
   Checks agentOverride → not set (Auto mode)
   Calls Groq gpt-oss-20b with structured output schema
   Groq returns: { selectedAgent: "coding" }

5. Credit Check Node
   requiredCredits = creditCosts["coding"] = 3
   MongoDB: findOneAndUpdate(
     { _id: '6b12...', credits: { $gte: 3 } },
     { $inc: { credits: -3 } }
   )
   User had 64 credits → now has 61

6. Coding Agent
   Loads conversation history from Redis (memory cache)
   Calls Groq gpt-oss-120b with the prompt + history context
   Groq generates Python quicksort implementation
   Agent formats response as JSON: { files: [{ name, language, content }] }

7. Chat Service — save message
   POST http://chat-service:8002/messages
   Saves: { role: "user", content: "write a Python sorting algorithm" }
   Saves: { role: "assistant", content: "...", agentType: "coding" }
   Updates Redis memory cache

8. Response returned to Gateway → Client
   Frontend receives: { response: "...", files: [...] }
   Redux updates messages state
   Artifact panel opens with Monaco Editor
   Code rendered with Python syntax highlighting
   User sees result in ~2-4 seconds
```

---

## 14. Two-Level Autoscaling Strategy

NOVA AI implements a layered autoscaling strategy that handles both sudden spikes and sustained load:

```
Traffic Load
     │
     ▼
Level 1: Kubernetes HPA (fast, free)
├── Trigger: Pod CPU > 70%
├── Response time: ~20 seconds
├── Action: Creates new pod replicas on same EC2
├── Cost: Zero (same EC2 instance)
└── Handles: Typical traffic spikes, burst usage
     │
     │ If EC2 itself becomes CPU-saturated
     ▼
Level 2: AWS Auto Scaling Group (slow, costs money)
├── Trigger: EC2 CPU > 70% for 2 consecutive minutes
├── Response time: 3-5 minutes
├── Action: Launches new EC2 from Launch Template
│          New EC2 auto-configures via user_data.sh
│          Docker Compose starts all 6 containers
├── Cost: Additional t3.micro (~$8/month)
└── Handles: Sustained extreme load beyond one EC2's capacity

Scale-in:
├── K8s HPA: CPU < 70% → removes extra pods immediately
└── AWS ASG: EC2 CPU < 30% for 10 min → terminates extra instance
```

This design is **cost-efficient**: the vast majority of traffic spikes are handled free by HPA. AWS ASG only triggers under sustained extreme load, preventing unnecessary EC2 costs while still guaranteeing availability.

---

*Report prepared by Dharm Patel (23BCE224) — NOVA AI Project*
*Repository: [github.com/DharmPatel2302/NOVA-AI](https://github.com/DharmPatel2302/NOVA-AI)*
