<div align="center">

<img src="imgs/startingpage_1.png" alt="NOVA AI Banner" width="100%"/>

# NOVA AI — Multi-Agent AI Workspace

**One Platform. Every AI Specialist.**

Seamlessly orchestrate specialized agents for real-time web search, full-stack code generation, Qdrant document RAG, presentation decks, and visual AI image synthesis.

[![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-FF6B6B?style=flat-square)](https://langchain-ai.github.io/langgraph)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://mongodb.com)
[![Redis](https://img.shields.io/badge/Redis-Session-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io)
[![License](https://img.shields.io/badge/License-MIT-7c3aed?style=flat-square)](LICENSE)

[Features](#-features) • [Agents](#-specialist-agents) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Screenshots](#-screenshots)

</div>

---

## Overview

NOVA AI is a production-grade, distributed conversational intelligence platform built with the MERN stack and LangGraph. It automatically classifies every user request and routes it to one of **8 specialized AI agents** — no manual selection needed. Sign in with Google, type anything, and the right expert handles it instantly.

---

## Screenshots

### Landing Page

<img src="imgs/homepage_1.png" alt="NOVA AI Homepage" width="100%"/>

<br/>

<img src="imgs/homepage_2.png" alt="NOVA AI Specialist Agents Section" width="100%"/>

<br/>

<img src="imgs/homepage_3.png" alt="NOVA AI Homepage Features" width="100%"/>

---

### Sign In

<img src="imgs/login_1.png" alt="Google Sign In" width="100%"/>

---

### Workspace — Chat & Code

<img src="imgs/chat_1.png" alt="NOVA AI Chat with Live Code Preview" width="100%"/>

---

### Chat History

<img src="imgs/chat_history.png" alt="NOVA AI Chat History Sidebar" width="100%"/>

---

### Theme Modes

<img src="imgs/dual_theme.png" alt="NOVA AI Dark and Light Theme" width="100%"/>

---

### Pricing & Credits

<img src="imgs/payment.png" alt="NOVA AI Pricing Plans" width="100%"/>

<img src="imgs/free_tire.png" alt="NOVA AI Free Tier" width="100%"/>

---

### Footer

<img src="imgs/footer_1.png" alt="NOVA AI Footer" width="100%"/>

---

## Features

### Authentication
- **Firebase Google Sign-In** — one-click OAuth login
- **Redis-backed 7-day sessions** — fast, stateful session verification at the gateway
- **HttpOnly cookies** — XSS-safe session management

### 8 Specialist AI Agents
- **Auto-routing** — LLM classifies every message and picks the right agent automatically
- **Manual override** — switch agents via the toolbar chips (Auto / Chat / Search / Coding / PDF / PPT / Image)
- **Split-screen workspace** — chat on the left, live code/artifact preview on the right

### Credit System
- **Razorpay payments** — purchase credit packs with HMAC-verified webhook
- **Atomic deduction** — MongoDB `findOneAndUpdate` prevents race conditions
- **Per-agent pricing** — heavier agents cost more credits

### Additional
- **Voice input** — Web Speech API for hands-free prompting
- **Dark / Light theme** — OS preference auto-detection
- **Conversation persistence** — full history in MongoDB
- **Cascading delete** — removing a conversation cleans MongoDB + Redis + Qdrant

---

## Specialist Agents

| Agent | Trigger | Powered By | What It Does |
|---|---|---|---|
| **Chat** | Auto / `Chat` chip | Groq `gpt-oss-20b` + Gemini | Conversational AI with Redis memory |
| **Search** | Auto / `Search` chip | Tavily Search API | Live web search with source citations |
| **Coding** | Auto / `Coding` chip | Groq `gpt-oss-120b` | Generates HTML/CSS/JS in Monaco Editor sandbox |
| **PDF Generator** | `PDF` chip | Groq + PDFKit | Writes and exports styled PDF reports |
| **Presentation** | `PPT` chip | Gemini + pptxgenjs | Designs and exports `.pptx` slide decks |
| **Image Generator** | `Image` chip | Pollinations.ai | High-res image synthesis from text prompts |
| **Image Analyzer** | Image file upload | Gemini Vision | OCR, scene analysis, visual comprehension |
| **PDF RAG** | PDF file upload | Gemini + Qdrant | Chunks, embeds, and semantically queries documents |

---

## Architecture

```
┌─────────────────────────────┐
│       React Frontend         │   localhost:5173
│  Vite · Redux · Tailwind     │
└──────────────┬──────────────┘
               │  HTTPS + HttpOnly Cookie
               ▼
┌─────────────────────────────┐
│        API Gateway           │   :8000
│   verifySession() → Redis    │
└──┬───────┬────────┬──────────┘
   │       │        │
   ▼       ▼        ▼
:8001    :8002    :8003    :8004
Auth     Chat     Agent   Billing
Service  Service  Service Service
Firebase MongoDB  LangGraph Razorpay
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   [Router]     [Credit      [8 Agents]
   LLM classify  Check Node]  Groq · Gemini
                              Tavily · Qdrant
                              Pollinations
```

**Request lifecycle:**
1. Gateway validates session against Redis → injects `x-user-id` header
2. Agent service loads chat history from MongoDB
3. LangGraph router classifies intent → selects one of 8 agents
4. Credit check node deducts atomically before running
5. Agent executes → result saved to MongoDB → returned to frontend

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite, Redux Toolkit, Tailwind CSS v4, Monaco Editor, Framer Motion |
| **Backend** | Node.js 20, Express.js 5 (5 microservices) |
| **AI / Orchestration** | LangGraph, LangChain, Groq, Google Gemini 2.5 Flash, Tavily, Pollinations.ai |
| **Databases** | MongoDB Atlas, Redis (sessions + memory), Qdrant Cloud (vector embeddings) |
| **Auth & Payments** | Firebase Admin SDK (Google OAuth), Razorpay |
| **File Generation** | PDFKit, pptxgenjs, pdf-parse |
| **DevOps** | Docker, Docker Compose, Kubernetes (HPA + StatefulSet), Terraform (AWS) |
| **CI/CD** | GitHub Actions — 4-stage pipeline (Lint → Build → Security → Deploy) |
| **Security** | Trivy, GitLeaks, npm audit, timing-safe crypto, atomic MongoDB ops |

---

## Project Structure

```
nova-ai/
├── backend/
│   ├── gateway/              # API Gateway — session verify + reverse proxy
│   └── services/
│       ├── agent/            # LangGraph engine — all 8 agents
│       ├── auth/             # Firebase auth + user profiles
│       ├── chat/             # Conversation persistence
│       └── billing/          # Razorpay + credit management
├── frontend/
│   └── src/
│       ├── components/       # Chat, Monaco, Sidebar, Artifacts
│       ├── pages/            # Workspace + Landing
│       └── redux/            # State slices
├── k8s/                      # Kubernetes manifests
├── terraform/                # AWS infrastructure as code
├── nginx/                    # Reverse proxy config
├── imgs/                     # Project screenshots
└── docker-compose.yml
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

### 2. Configure environment variables

Each service has a `.env` file. Fill in your keys:

| File | Key variables |
|---|---|
| `backend/gateway/.env` | `SESSION_SECRET`, `INTERNAL_SERVICE_SECRET` |
| `backend/services/auth/.env` | `MONGODB_URI`, `FIREBASE_*` keys |
| `backend/services/agent/.env` | `GROQ_API_KEY`, `GOOGLE_API_KEY`, `TAVILY_API_KEY`, `QDRANT_*` |
| `backend/services/billing/.env` | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` |
| `frontend/.env` | `VITE_SERVER_URL=http://localhost:8000`, `VITE_FIREBASE_*` |

### 3. Start the backend

```bash
cd backend
docker compose up --build -d

# Verify all 6 containers are healthy
docker compose ps
```

### 4. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

### 5. Open

```
http://localhost:5173
```

Sign in with Google → start chatting. All 8 agents are live.

---

## Daily Commands

```bash
# Start everything
cd backend && docker compose up -d

# Stop everything
cd backend && docker compose down

# View logs
docker compose logs -f agent-service

# Rebuild after code changes
docker compose up -d --build --no-deps agent-service
```

---

## CI/CD Pipeline

Every `git push` to `main` triggers a 4-stage GitHub Actions pipeline:

```
Push → Lint → Build Docker Images → Security Scan → Deploy to EC2
              (ESLint + .env check)  (Trivy + GitLeaks + npm audit)
```

Stages run sequentially — a failure in Stage 1 blocks deployment completely.

---

## Security Layers

| Layer | What It Does |
|---|---|
| **GitLeaks** | Scans every commit for hardcoded secrets |
| **Trivy** | CVE scan on every Docker image layer |
| **npm audit** | Dependency vulnerability check on every push |
| **HttpOnly cookies** | Session cookie unreachable by JavaScript |
| **Internal secret header** | `x-internal-secret` required on all inter-service calls |
| **Atomic credit ops** | MongoDB `$gte` condition prevents overdraft race conditions |
| **Timing-safe comparison** | `crypto.timingSafeEqual` for Razorpay signature verification |

---

## Author

**Dharm Patel** — 23BCE224, Nirma University

[![GitHub](https://img.shields.io/badge/GitHub-DharmPatel2302-181717?style=for-the-badge&logo=github)](https://github.com/DharmPatel2302)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dharm_Patel-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/YOUR_LINKEDIN_USERNAME)

---

## License

[MIT](LICENSE) © 2026 Dharm Patel
