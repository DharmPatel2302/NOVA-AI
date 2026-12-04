# NOVA AI — Complete Interview Preparation Guide

**Project:** Production-Grade Multi-Agent AI Platform  
**Student:** Dharm Patel (23BCE224)  
**Repo:** https://github.com/DharmPatel2302/NOVA-AI

> This document covers every technology used in NOVA AI — what it is, why we chose it, what features we used, what the alternatives are, and the most likely interview questions with detailed answers.

---

## Table of Contents

1. [Microservices Architecture](#1-microservices-architecture)
2. [API Gateway Pattern](#2-api-gateway-pattern)
3. [Docker & Containerization](#3-docker--containerization)
4. [Kubernetes & Orchestration](#4-kubernetes--orchestration)
5. [Terraform & Infrastructure as Code](#5-terraform--infrastructure-as-code)
6. [GitHub Actions CI/CD](#6-github-actions-cicd)
7. [DevSecOps & Security](#7-devsecops--security)
8. [AWS Cloud Services](#8-aws-cloud-services)
9. [LangGraph & Multi-Agent AI](#9-langgraph--multi-agent-ai)
10. [MongoDB](#10-mongodb)
11. [Redis](#11-redis)
12. [Qdrant Vector Database](#12-qdrant-vector-database)
13. [Firebase Authentication](#13-firebase-authentication)
14. [Razorpay Payments](#14-razorpay-payments)
15. [React & Frontend Stack](#15-react--frontend-stack)
16. [Node.js & Express.js](#16-nodejs--expressjs)
17. [Groq & LLM APIs](#17-groq--llm-apis)
18. [General System Design Questions](#18-general-system-design-questions)

---

## 1. Microservices Architecture

### What We Used
NOVA AI is split into **5 independent microservices** + an API Gateway:
- **Gateway** (port 8000) — authentication, routing, CORS
- **Auth Service** (port 8001) — Firebase, user profiles, credits
- **Chat Service** (port 8002) — conversation persistence
- **Agent Service** (port 8003) — LangGraph, all 8 AI agents
- **Billing Service** (port 8004) — Razorpay, credit management

### Why We Used It
- **Independent scaling** — Agent service (heavy LLM calls) can scale to 5 pods; auth stays at 1
- **Fault isolation** — billing crash doesn't take down the whole app
- **Independent deployment** — push agent code without restarting auth/billing
- **Team ownership** — each service has a clear domain boundary

### Alternatives
| Alternative | Why we didn't choose it |
|---|---|
| **Monolith** | Simple to start, but all services share one process — one crash kills everything; can't scale parts independently |
| **Serverless (AWS Lambda)** | Great for stateless functions, but LangGraph needs persistent state between nodes; cold starts hurt AI response times |
| **Modular monolith** | Better than a full monolith but still one deployable unit — can't scale agent service independently |

---

### Interview Questions & Answers

**Q: What is the difference between microservices and a monolith?**

A: A monolith packages all features into a single deployable unit — one process, one codebase, one deployment. Microservices split the application into independent services that communicate over HTTP or messaging. In NOVA AI, the agent service handles LLM calls (CPU/memory intensive) while auth just does database lookups — with microservices I can run 5 agent pods and 1 auth pod. With a monolith I'd have to scale everything together even though only the AI part is under load.

**Q: What is service-to-service communication? How did you secure it?**

A: Services call each other over HTTP using internal Docker DNS (`http://auth-service:8001`). I secured it with an `x-internal-secret` header — a shared secret injected by the Gateway into every proxied request. Each service's middleware validates this header and returns 403 if it's wrong or missing. This prevents an attacker who discovers an internal service URL from bypassing the Gateway entirely.

**Q: What are the drawbacks of microservices?**

A: 
- **Distributed systems complexity** — network failures, timeouts, partial failures
- **Operational overhead** — 6 containers to manage instead of 1 process
- **Harder debugging** — a request spans multiple services; need distributed tracing
- **Data consistency** — no ACID transactions across services; eventual consistency
- **Cold start latency** — each service adds ~1 network hop

For NOVA AI specifically, the trade-offs are worth it because the agent service genuinely needs independent scaling.

**Q: How do your services discover each other?**

A: In Docker Compose, container names act as DNS hostnames on the internal bridge network. `http://chat-service:8002` resolves to the chat service container's IP automatically. In Kubernetes, the same works via ClusterIP services — each service gets a stable DNS name like `chat-service.nova-ai.svc.cluster.local`. No hardcoded IPs anywhere.

**Q: What happens if the chat service is down when the agent service tries to save a message?**

A: Currently the agent service logs the error but still returns the AI response to the user — the message just isn't persisted. For production this should use a message queue (like RabbitMQ or SQS) so the save can be retried asynchronously. This is a known limitation of the current synchronous inter-service calls.

---

## 2. API Gateway Pattern

### What We Used
A custom Express.js gateway using `http-proxy-middleware` that:
- Validates Redis sessions on every request
- Injects `x-user-id` and `x-internal-secret` headers
- Routes to downstream services by path prefix
- Enforces CORS

### Why We Used It
Without a gateway, the frontend would need to know 4 different service URLs and handle auth separately for each. The gateway provides **one entry point** — it's the only service the internet can reach. It also means session validation happens once, not in every service.

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **Nginx** | Faster (C-based), but can't run custom JS middleware like session validation |
| **AWS API Gateway** | Managed, scales automatically, but costs per request; also vendor lock-in |
| **Kong / Traefik** | Production-grade API gateways with plugins, but heavy for a project like this |
| **No gateway (direct service calls)** | Frontend complexity, auth in every service, CORS in every service — anti-pattern |

---

### Interview Questions & Answers

**Q: What is the purpose of an API Gateway?**

A: An API Gateway is the single entry point for all client requests in a microservices system. It handles cross-cutting concerns — authentication, rate limiting, logging, CORS — in one place instead of duplicating them in every service. In NOVA AI, the gateway validates the Redis session, then injects the user identity into headers for downstream services. If the session is invalid, the gateway rejects the request immediately without touching any service.

**Q: What is the difference between a gateway and a load balancer?**

A: A load balancer distributes traffic across multiple instances of the same service. A gateway handles routing between different services based on the request path, plus handles cross-cutting concerns. NOVA AI's gateway does routing: `/api/auth/*` goes to auth service, `/api/agent/*` goes to agent service. Kubernetes handles load balancing between multiple pods of the same service.

**Q: How do you handle CORS in a microservices setup?**

A: CORS is configured only in the gateway. Without a gateway, every service would need CORS headers, and they'd need to match — a maintenance nightmare. The gateway sets:
```javascript
cors({
  origin: process.env.FRONTEND_URL,  // specific origin, never *
  credentials: true,                  // required for cookies
  methods: ['GET', 'POST', 'PUT', 'DELETE']
})
```
`credentials: true` is essential because session cookies need to be sent cross-origin.

**Q: Why can't you use `origin: '*'` with cookies?**

A: The browser's `Same-Origin Policy` blocks cookies from being sent in cross-origin requests when `credentials: true`. And when `credentials: true`, `Access-Control-Allow-Origin` cannot be `*` — it must be a specific origin. Setting `*` breaks cookie-based auth entirely.

---

## 3. Docker & Containerization

### What We Used
- **Docker** — containerized all 6 services
- **Docker Compose** — orchestrates multi-container local setup
- **Multi-stage build** — not used (single stage, but layered for cache efficiency)
- **Named volumes** — `redis-data` for session persistence
- **Health checks** — `/health` endpoints on all services
- **Shared build context** — all images built from `backend/` root

### Why We Used It
- **"Works on my machine" problem solved** — container includes exact Node.js version, all npm packages, OS dependencies
- **Environment parity** — development, CI, and production use identical images
- **Isolation** — services don't interfere with each other's dependencies
- **Easy cleanup** — `docker compose down` removes everything cleanly

### Features Used
- `depends_on` with `condition: service_healthy` — strict startup ordering
- `env_file` — load `.env` per service
- `environment` — override specific vars (like `REDIS_URL=redis://redis:6379`)
- Named volume `redis-data` — Redis data persists across container restarts
- `restart: unless-stopped` — auto-restart on crash

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **Podman** | Rootless (more secure), Docker-compatible, but less ecosystem support |
| **Virtual Machines** | Full OS isolation but heavy — 1GB+ per VM vs ~50MB per container |
| **Running directly on host** | No isolation, dependency conflicts, "works on my machine" problem |
| **nix / devenv** | Reproducible but complex to set up; not standard in production |

---

### Interview Questions & Answers

**Q: What is the difference between a Docker image and a container?**

A: An image is a read-only template — like a class definition. A container is a running instance of that image — like an object. Multiple containers can run from the same image. When you do `docker compose up`, Docker creates containers from each service's image. The image contains the app code, dependencies, and runtime; the container is where it actually executes with its own filesystem, network, and process space.

**Q: What is Docker layer caching and how did you optimize it?**

A: Every instruction in a Dockerfile creates a layer. Docker caches layers and only rebuilds from the first changed layer downward. In NOVA AI's Dockerfile, I copy `package*.json` first and run `npm ci`, then copy source code. This means:
- If only code changes → only the last 2 layers rebuild (~2 seconds)
- If `package.json` changes → `npm ci` and everything after re-runs (~90 seconds)
- Dependencies rarely change; code changes constantly → 95% of rebuilds are fast

**Q: Why did you use a shared build context instead of building from each service directory?**

A: The agent service imports from `backend/shared/redis/` — a shared Redis client module. If I build from `services/agent/` as the context, Docker can't see `../shared/`. By setting `context: .` (the `backend/` directory), all service Dockerfiles can copy from `shared/`. The trade-off is slightly larger build context being sent to the Docker daemon, but it's a necessary architectural choice.

**Q: What is the difference between COPY and ADD in Dockerfile?**

A: `COPY` copies files from host to image — straightforward and predictable. `ADD` has extra features: it auto-extracts tar archives and can fetch URLs. The Docker best practice is to always use `COPY` unless you specifically need `ADD`'s extra features, because `ADD` behavior can be surprising and hard to debug.

**Q: What is a Docker volume? Why did NOVA AI use one for Redis?**

A: A volume is persistent storage that exists outside the container's lifecycle. When a container is deleted, its filesystem is gone — but volume data persists. NOVA AI mounts `redis-data` as a named volume to Redis so session data survives `docker compose down` and `docker compose up` cycles. Without this, every restart logs everyone out.

**Q: Explain health checks in Docker Compose.**

A: Health checks run a command inside the container periodically to determine if it's ready to serve traffic. NOVA AI's Redis health check runs `redis-cli ping` every 10 seconds. If Redis takes 30 seconds to start, services that `depend_on: redis: condition: service_healthy` will wait until `ping` returns PONG before starting. Without this, the gateway might start and immediately fail because Redis isn't ready yet.

**Q: What is the difference between CMD and ENTRYPOINT?**

A: `ENTRYPOINT` defines the executable that always runs. `CMD` provides default arguments that can be overridden at runtime. `ENTRYPOINT ["node"]` + `CMD ["index.js"]` means the container runs `node index.js` by default. You can override CMD with `docker run image server.js` without changing the entrypoint. NOVA AI uses `CMD ["node", "index.js"]` — simpler for Node.js services.

---

## 4. Kubernetes & Orchestration

### What We Used
- **Deployments** — for all 5 stateless services
- **StatefulSet** — for Redis (stable hostname + persistent storage)
- **HorizontalPodAutoscaler (HPA)** — auto-scales agent (1-5), gateway (1-3), chat (1-3)
- **Services (ClusterIP + NodePort)** — stable DNS endpoints between pods
- **Secrets** — API keys stored base64-encoded
- **ConfigMap** — non-sensitive environment variables
- **PersistentVolumeClaim** — 1Gi storage for Redis
- **Ingress** — HTTP routing rules
- **Resource limits** — CPU/memory limits per pod

### Why We Used It
Docker Compose runs on one machine. Kubernetes manages containers across a cluster with:
- **Self-healing** — crashed pods restart automatically in ~10 seconds
- **Rolling updates** — deploy new versions with zero downtime
- **Autoscaling** — HPA adds/removes pods based on CPU
- **Declarative config** — desired state in YAML; K8s ensures reality matches

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **Docker Compose (production)** | Simple but no self-healing, no autoscaling, single machine |
| **Docker Swarm** | Simpler than K8s but much smaller ecosystem; being phased out |
| **AWS ECS** | Managed, integrates with AWS but vendor lock-in; less portable |
| **Nomad (HashiCorp)** | Simpler than K8s, supports non-container workloads, but smaller community |
| **Helm** | We use raw manifests; Helm would add templating for multi-environment deploys |

---

### Interview Questions & Answers

**Q: What is a Pod in Kubernetes?**

A: A Pod is the smallest deployable unit in Kubernetes — it's a wrapper around one or more containers that share the same network namespace (same IP address) and storage. In NOVA AI, each service is one container per pod. The gateway pod has IP `10.x.x.x`; it can call `http://chat-service:8002` and K8s DNS resolves `chat-service` to the chat service's ClusterIP.

**Q: What is the difference between a Deployment and a StatefulSet?**

A: A Deployment manages stateless pods — they're interchangeable, can be replaced in any order, and don't have stable identities. A StatefulSet manages stateful pods — each pod gets a stable name (`redis-0`, `redis-1`), stable network identity, and stable storage. NOVA AI uses StatefulSet for Redis because:
1. Other services always connect to `redis:6379` — the name must be stable
2. Redis data must persist if the pod is rescheduled — PVC is attached to the named pod

**Q: How does Horizontal Pod Autoscaling work?**

A: The HPA controller queries the metrics-server every 15 seconds for CPU utilization of target pods. If average CPU exceeds the threshold (70% in NOVA AI), it calculates the desired replica count:
```
desiredReplicas = ceil(currentReplicas × (currentCPU / targetCPU))
```
If 1 agent pod is at 140% CPU: `ceil(1 × 140/70) = 2 pods`. It creates a second pod. If CPU drops to 20%: `ceil(2 × 20/70) = 1 pod`. It removes one. Scale-down has a 5-minute cooldown to prevent flapping.

**Q: What is the difference between ClusterIP, NodePort, and LoadBalancer service types?**

A: 
- **ClusterIP** — internal only; accessible only from within the cluster. NOVA AI's auth/chat/agent/billing services use this — they should never be directly accessible from outside.
- **NodePort** — exposes service on a static port on every node's IP. NOVA AI's gateway uses NodePort `:30000` for local K8s testing.
- **LoadBalancer** — provisions a cloud load balancer (AWS ELB, GCP LB). Used in production cloud K8s. More expensive.
- **Ingress** — HTTP/HTTPS routing rules; more flexible than NodePort; works with nginx-ingress or cloud ingress controllers.

**Q: What happens when a pod crashes in Kubernetes?**

A: The Deployment controller's reconciliation loop constantly compares desired state (e.g., 1 replica) to actual state (0 replicas after crash). It immediately creates a new pod. The new pod goes through `Pending → ContainerCreating → Running`. Total recovery time: ~10 seconds. I demonstrated this in NOVA AI: `kubectl delete pod -l app=agent-service -n nova-ai` → pod gone → K8s creates a new one automatically.

**Q: What are Kubernetes Secrets and are they actually secret?**

A: Secrets store sensitive data (API keys, passwords) separately from application code, encoded in base64. Pods can access them as environment variables or mounted files. However, base64 is not encryption — it's just encoding. Anyone with `kubectl get secret` access can decode them. For true security, you'd use external secret managers (AWS Secrets Manager, HashiCorp Vault) with the External Secrets Operator. In NOVA AI, Secrets prevent keys from being hardcoded in YAML files, which is the minimum acceptable approach.

**Q: Why did you set resource limits on pods?**

A: Without limits, one misbehaving pod can consume all node CPU/memory and starve other pods. In NOVA AI, the agent service is the most resource-intensive (LLM calls, vector operations). I gave it `512Mi/500m` while auth gets `256Mi/200m`. The limits ensure agent can't accidentally kill auth/billing. They also enable the HPA to calculate utilization percentage correctly — HPA needs to know the requested CPU to calculate utilization.

**Q: What is a ConfigMap and how is it different from a Secret?**

A: ConfigMap stores non-sensitive configuration data as key-value pairs. Secret stores sensitive data (also key-value, but base64-encoded and handled with more access control). In NOVA AI, ConfigMap has `PORT=8003`, `NODE_ENV=production`; Secrets have `GROQ_API_KEY`, `MONGODB_URI`. The practical difference: Secrets can be encrypted at rest in etcd; ConfigMaps are plain text.

---

## 5. Terraform & Infrastructure as Code

### What We Used
- `aws_instance` — EC2 t3.micro
- `aws_eip` — Elastic IP (fixed public IP)
- `aws_security_group` — firewall rules
- `aws_s3_bucket` + `aws_s3_bucket_website_configuration` — static frontend hosting
- `aws_launch_template` — blueprint for ASG instances
- `aws_autoscaling_group` — min:1, max:2 instances
- `aws_cloudwatch_metric_alarm` — CPU-high and CPU-low alarms
- `aws_autoscaling_policy` — scale-out/scale-in actions
- `random_id` — unique S3 bucket suffix
- `user_data.sh` — zero-touch EC2 configuration script

### Why We Used It
- **Reproducibility** — `terraform apply` creates identical infrastructure every time
- **Version control** — infra changes tracked in git just like code changes
- **Documentation** — the `.tf` files ARE the documentation of what's deployed
- **Destroy cleanly** — `terraform destroy` removes everything in the right dependency order

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **AWS CloudFormation** | Native AWS, no extra tooling, but JSON/YAML verbose; AWS-only |
| **Pulumi** | Write infra in TypeScript/Python instead of HCL; better for devs but less standard |
| **Ansible** | Good for configuration management (what runs ON servers); not ideal for provisioning servers |
| **AWS CDK** | TypeScript-based CloudFormation wrapper; good AWS integration but AWS-only |
| **Manual console** | Fast for one-off; no reproducibility, no history, error-prone |

---

### Interview Questions & Answers

**Q: What is Infrastructure as Code? Why is it important?**

A: IaC means defining infrastructure (servers, databases, networks) in code files rather than manually clicking through a console. Benefits:
1. **Reproducibility** — run `terraform apply` on a new AWS account and get identical infrastructure
2. **Version control** — every infra change is a git commit; you can see who changed what and when
3. **Drift detection** — `terraform plan` shows if someone manually changed something outside of Terraform
4. **Disaster recovery** — if the entire region goes down, `terraform apply` in another region in minutes

**Q: What is Terraform state? Where do you store it?**

A: Terraform state is a JSON file (`terraform.tfstate`) that tracks the mapping between your `.tf` configuration and the real AWS resources. When you run `terraform apply`, Terraform reads state to know what already exists and what needs to change. In NOVA AI, state is stored locally (`.tfstate` file is gitignored). In production, you'd store it in S3 with DynamoDB locking:
```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "nova-ai/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-locks"  # prevents concurrent applies
  }
}
```

**Q: What is `terraform plan` vs `terraform apply`?**

A: `terraform plan` is a dry run — it shows exactly what will be created, modified, or destroyed without making any changes. It's the review step. `terraform apply` executes the plan and makes real changes on AWS. Best practice: always review the plan output before applying. In CI/CD, `plan` runs on every PR (for review); `apply` only runs after merge to main.

**Q: What is an Elastic IP and why did you use it?**

A: An Elastic IP is a static public IPv4 address in AWS. Without it, stopping and starting an EC2 instance changes its public IP — breaking DNS, CI/CD configs, and all external references. With an EIP, the IP is fixed to the account (not the instance). Even if the instance is terminated and recreated, re-associating the EIP gives the same IP. For NOVA AI, `65.2.232.188` stays constant regardless of what happens to the EC2 instance.

**Q: What is `user_data.sh` and when does it run?**

A: `user_data` is a script that EC2 runs automatically on **first boot**. It runs as root before anyone SSHes in. NOVA AI's script installs Docker, clones the GitHub repo, creates `.env` files from environment variables, and runs `docker compose up`. A bare Ubuntu server becomes a fully configured NOVA AI platform in ~5 minutes with zero manual intervention. This is "zero-touch provisioning" — Terraform creates the EC2, `user_data` configures it.

**Q: What is the difference between `terraform destroy` and just deleting the EC2 from the console?**

A: `terraform destroy` removes ALL 14 resources in the correct dependency order — security groups can't be deleted before EC2 instances that reference them, for example. Console deletion requires manually finding and deleting each resource in the right order, risking orphaned resources that keep incurring charges. `terraform destroy` also updates the state file so Terraform knows the resources are gone. Manual deletion leaves the state file stale.

---

## 6. GitHub Actions CI/CD

### What We Used
4-stage pipeline in `.github/workflows/deploy.yml`:
- **Stage 1** — ESLint + `.env` commit check
- **Stage 2** — Docker build (5 images) with layer cache
- **Stage 3** — GitLeaks + npm audit + Trivy
- **Stage 4** — Vite build → scp to EC2 → Nginx reload → git pull → docker compose up

### Why We Used It
- **GitHub-native** — no separate CI service to configure; free for public repos
- **YAML-based** — version-controlled alongside application code
- **Marketplace actions** — pre-built actions for Docker, SSH, Trivy, GitLeaks
- **Secrets management** — built-in encrypted secrets store

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **Jenkins** | Most powerful/flexible, self-hosted, but requires separate server and maintenance |
| **GitLab CI** | Excellent, built into GitLab, but we're on GitHub |
| **CircleCI** | Good Docker support, but free tier is limited |
| **AWS CodePipeline** | Native AWS integration but verbose config; vendor lock-in |
| **Tekton** | Kubernetes-native CI/CD, great for K8s shops but complex setup |

---

### Interview Questions & Answers

**Q: What is the difference between Continuous Integration and Continuous Deployment?**

A: CI is about automatically building and testing code every time a developer pushes. The goal is catching bugs early. CD is about automatically deploying validated code to production. NOVA AI does both: CI runs on every push (lint, build, security scan); CD deploys to EC2 on every merge to main if all CI stages pass.

**Q: Why do you run stages sequentially instead of in parallel?**

A: Each stage acts as a quality gate. If Stage 1 (lint) fails, there's no point building Docker images in Stage 2 — the code is already broken. Sequential stages ensure bad code is caught as early and cheaply as possible. Building a Docker image costs ~2 minutes; linting costs ~10 seconds. Fail fast at the cheapest stage.

**Q: How do you inject secrets into the React build?**

A: Vite bakes environment variables prefixed with `VITE_` into the JavaScript bundle at build time — not at runtime. `VITE_FIREBASE_API_KEY` is not in any committed file. In the CI pipeline, it's stored as a GitHub secret and injected as an environment variable during the `npm run build` step:
```yaml
- name: Build React
  env:
    VITE_FIREBASE_API_KEY: ${{ secrets.VITE_FIREBASE_API_KEY }}
  run: cd frontend && npm run build
```
The built JS contains the actual key value. This is acceptable for Firebase API keys (they're meant to be public, protected by Firebase security rules) but not for backend secrets.

**Q: What is Docker layer caching in GitHub Actions?**

A: GitHub Actions can cache Docker build layers between runs using `cache-from` and `cache-to`. On the first run, all layers are built fresh (~5 minutes). On subsequent runs where only application code changed, the cached `npm ci` layers are reused (~20 seconds). NOVA AI uses GitHub's Container Registry (ghcr.io) or the GitHub Actions cache backend to store layers between pipeline runs.

**Q: What happens if Stage 4 (deploy) fails halfway through?**

A: This is a real risk. If the deploy script fails after `docker compose up` but before the new code is running, the application could be in a partial state. For production, you'd use a blue-green deployment: spin up new containers alongside old ones, test them, then switch traffic. NOVA AI uses a simpler approach: `git pull && docker compose up -d` — Docker Compose replaces containers one by one using its rolling update behavior. A failure mid-deploy would be caught by health check monitoring.

**Q: How do you handle rollbacks in your CI/CD pipeline?**

A: Currently NOVA AI doesn't have an automated rollback. If a bad deploy goes through, the fix is to `git revert` the bad commit and push — the pipeline runs again and deploys the reverted version. For a proper rollback, you'd tag Docker images with git SHA and keep the previous image available: `docker compose up -d --no-build` with the old image tag.

---

## 7. DevSecOps & Security

### What We Used
- **GitLeaks** — secret leak detection in every commit
- **Trivy** — Docker image CVE scanning
- **npm audit** — dependency vulnerability scanning
- **HttpOnly cookies** — XSS-safe session management
- **`x-internal-secret` header** — service-to-service authentication
- **`crypto.timingSafeEqual`** — timing-attack-safe payment verification
- **Atomic MongoDB operations** — race-condition-safe credit deduction
- **`.gitignore`** — prevents `.env`, `*.pem`, `tfstate` from being committed

### Why We Used It
Security should be automated, not an afterthought. By running security tools in CI, every commit is automatically checked. A developer can't accidentally deploy a leaked API key or a container with a critical CVE.

---

### Interview Questions & Answers

**Q: What is a timing attack and how does `timingSafeEqual` prevent it?**

A: In a string comparison like `expected === received`, the function short-circuits and returns `false` as soon as it finds the first mismatched character. By measuring how long the comparison takes, an attacker can determine how many leading characters of their guess match the correct value — eventually reconstructing the secret character by character. `crypto.timingSafeEqual` always takes the same time regardless of how many characters match, removing the timing signal entirely.

**Q: What is an XSS attack and how do HttpOnly cookies prevent session theft?**

A: Cross-Site Scripting (XSS) is when an attacker injects malicious JavaScript into a page. If the session token is stored in `localStorage`, injected JS can read `localStorage.getItem('token')` and steal it. With HttpOnly cookies, the browser stores the token but JavaScript can't access it — `document.cookie` doesn't show HttpOnly cookies. The session token can only be used by the browser itself in HTTP requests, not read by scripts.

**Q: What is a race condition in the context of credit deduction?**

A: Imagine a user has 3 credits and two requests arrive simultaneously:
1. Request A reads: `credits = 3`, which is ≥ 3 → proceed
2. Request B reads: `credits = 3`, which is ≥ 3 → proceed  
3. Request A deducts: `credits = 0`
4. Request B deducts: `credits = -3` ← overdraft!

MongoDB's `findOneAndUpdate` with `{ credits: { $gte: cost } }` as the filter condition makes the check and deduction a single atomic operation. Only one of the concurrent requests can win the update; the other finds no document matching `{ credits: { $gte: 3 } }` after the first deduction and fails cleanly.

**Q: What is the difference between GitLeaks and npm audit?**

A: GitLeaks scans for **secrets** — API keys, tokens, passwords — hardcoded in source files or commit history. npm audit scans for **known vulnerabilities** (CVEs) in your npm dependencies — outdated packages with security bugs. They address completely different threat vectors: GitLeaks prevents secret exposure; npm audit prevents using vulnerable libraries.

**Q: What does Trivy scan that npm audit doesn't?**

A: npm audit only checks Node.js packages in `package.json`. Trivy scans the entire Docker image: OS-level packages (Alpine `apk` packages like `openssl`, `curl`), system libraries (`glibc`, `zlib`), AND npm packages. A vulnerable version of `openssl` in the base Alpine image would only be caught by Trivy, not npm audit.

**Q: Why is `x-internal-secret` needed if services are on a private Docker network?**

A: The Docker bridge network is private between containers. However:
1. Services expose ports on the host (`8001:8001`) — anyone who can reach the server can bypass the gateway
2. If any container is compromised, internal requests could be forged
3. Defense in depth — the gateway is not the only security layer

The internal secret ensures that even if someone discovers `http://server-ip:8001/user/balance`, they can't call it without knowing the shared secret.

---

## 8. AWS Cloud Services

### What We Used
- **EC2 t3.micro** — runs all 6 Docker containers
- **Elastic IP** — fixed public IP address
- **Security Group** — VPC-level firewall (ports 22, 80, 8000-8004)
- **S3** — static website hosting for React build
- **Launch Template** — reusable EC2 configuration for ASG
- **Auto Scaling Group** — min:1, max:2 instances
- **CloudWatch Metric Alarms** — CPU-based scale-out/scale-in triggers

### Why AWS
- Industry standard for cloud deployments
- Terraform AWS provider is the most mature
- Free tier / credits available for new accounts
- Mumbai region (ap-south-1) for low latency from India

### Alternatives
| Service | AWS | Alternative |
|---|---|---|
| Compute | EC2 | GCP Compute Engine, Azure VM, DigitalOcean Droplet |
| Object Storage | S3 | GCP Cloud Storage, Cloudflare R2 (cheaper), Azure Blob |
| Auto Scaling | ASG + CloudWatch | GCP Managed Instance Groups, Azure VMSS |
| DNS/CDN | Route 53 + CloudFront | Cloudflare (simpler, often cheaper) |

---

### Interview Questions & Answers

**Q: What is the difference between vertical and horizontal scaling?**

A: **Vertical scaling** (scale up) means giving the existing server more resources — upgrade from t3.micro to t3.medium (more CPU/RAM). There's a limit to how big one server can get, and it requires downtime. **Horizontal scaling** (scale out) means adding more servers (instances) of the same size. NOVA AI uses horizontal scaling — the ASG adds another t3.micro instead of upgrading the existing one.

**Q: What is an Auto Scaling Group?**

A: An ASG manages a fleet of EC2 instances, automatically adding or removing instances based on policies. NOVA AI's ASG has:
- **Min: 1** — always at least one instance running
- **Max: 2** — never more than 2 (cost control)
- **Scale-out policy** — triggered by CloudWatch alarm (EC2 CPU > 70% for 2 min)
- **Scale-in policy** — triggered by CPU < 30% for 10 min
New instances are created from the Launch Template and auto-configure via `user_data.sh`.

**Q: Why use S3 for the frontend instead of serving it from EC2?**

A: S3 static website hosting is cheaper (pay per GB stored + per request vs. EC2 always running), globally available via CDN, infinitely scalable, and has 99.99% SLA. The React app is just HTML/JS/CSS files — it doesn't need a running Node.js server. The built files are uploaded to S3 during CI/CD; S3 serves them directly. The backend API calls go to the EC2 gateway.

**Q: What is the difference between a Security Group and a Network ACL?**

A: Both are AWS firewall mechanisms but at different levels. A **Security Group** is stateful and operates at the instance level — if you allow inbound port 80, the return traffic is automatically allowed. A **Network ACL** is stateless and operates at the subnet level — you must explicitly allow both inbound and outbound. NOVA AI uses Security Groups — simpler for a single-instance setup.

**Q: What is a Launch Template?**

A: A Launch Template defines the configuration for EC2 instances created by an ASG: AMI (which OS image), instance type, key pair, security group, `user_data` script. When the ASG decides to scale out, it creates a new instance using the Launch Template — identical configuration every time. Without a Launch Template, you'd have to manually configure new instances.

---

## 9. LangGraph & Multi-Agent AI

### What We Used
- **LangGraph** — stateful multi-step AI workflow as a directed graph
- **Router Node** — LLM-powered intent classification with structured output
- **Credit Check Node** — atomic validation before expensive AI calls
- **8 Agent Nodes** — chat, search, coding, pdf, ppt, image, imageAnalyzer, pdfRag
- **Conditional edges** — dynamic routing based on classified agent type
- **Shared state** — `userPrompt`, `selectedAgent`, `response`, `chatHistory`, `attachedFile`, `conversationId`

### Why LangGraph over Plain LangChain
LangChain is great for linear chains (prompt → LLM → output). LangGraph adds:
- **Branching** — route to different agents based on classification
- **Stateful** — state passes through all nodes; each node can read and write to it
- **Conditional edges** — the graph takes different paths based on node output
- **Cycles** — possible to loop back (retry on failure)

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **Plain if/else routing** | Simpler but no state management; harder to add new agents |
| **LangChain Agents** | ReAct loop is good for tool-use agents but not multi-specialist routing |
| **AutoGen (Microsoft)** | Better for multi-agent conversations between agents; overkill for routing |
| **CrewAI** | Good for collaborative multi-agent tasks; different use case than routing |
| **Custom state machine** | Full control but reinventing the wheel |

---

### Interview Questions & Answers

**Q: What is RAG (Retrieval-Augmented Generation)?**

A: RAG is a technique that improves LLM responses by providing relevant context retrieved from a knowledge base. Instead of relying purely on the LLM's training data, RAG:
1. Converts the query to an embedding vector
2. Searches a vector database for similar document chunks
3. Injects the retrieved chunks as context into the LLM prompt
4. The LLM generates a response grounded in the retrieved context

In NOVA AI's PDF RAG agent: upload a PDF → it's chunked and embedded into Qdrant → user asks a question → the question is embedded → Qdrant finds similar chunks → Gemini answers based on those chunks, not from training data.

**Q: What is a vector embedding?**

A: A vector embedding is a numerical representation of text (or images) in a high-dimensional space where semantically similar content is geometrically close. "King" and "Queen" have similar embeddings; "King" and "pizza" do not. NOVA AI uses Google's `text-embedding-004` model which produces 768-dimensional vectors. Each PDF chunk becomes a list of 768 floats. Similarity search finds chunks whose vectors are close (by cosine similarity) to the query vector.

**Q: What is cosine similarity?**

A: Cosine similarity measures the angle between two vectors in high-dimensional space, returning a value from -1 (opposite directions) to 1 (same direction). For text embeddings, 0.9+ means very semantically similar; 0.5 means loosely related. Qdrant uses cosine similarity to find the top-K most relevant chunks for a query. NOVA AI retrieves the top-6 chunks by cosine similarity to the user's question.

**Q: How does the LangGraph router classify intent?**

A: The router uses a structured output LLM call. Instead of asking the LLM to respond with text, I constrain it to return only a valid JSON matching a Zod schema: `{ selectedAgent: "chat" | "search" | "coding" | "pdf" | "ppt" | "image" }`. The LLM can't return anything else. The system prompt explains each of the 6 categories. Using Groq's fastest model (`gpt-oss-20b`) keeps latency low since this runs on EVERY request.

**Q: Why does the router have a priority system instead of always using the LLM?**

A: LLM calls have latency (200-500ms) and cost credits. Some routing decisions don't need an LLM:
1. **File attached** → type is obvious from MIME type, no ambiguity
2. **User manually selected a chip** → user explicitly chose; LLM would just agree
3. **Existing PDF in Qdrant** → document continuity is structural, not semantic

By handling these cases before the LLM call, we save latency and cost for most PDF and image requests.

**Q: What is the difference between temperature 0 and temperature 0.7 in LLMs?**

A: Temperature controls randomness in LLM output. Temperature 0 is deterministic — the model always picks the highest probability token. Temperature 1+ is highly random and creative. NOVA AI uses:
- **Router: temperature 0** — classification should be deterministic; "write code" should always map to "coding", not randomly to "chat"
- **Chat: temperature 0.7** — conversational responses benefit from some variety
- **Coding: temperature 0.2** — code should be correct and consistent, not creative

---

## 10. MongoDB

### What We Used
- **Mongoose ODM** — schema definition, validation, model methods
- **MongoDB Atlas** — managed cloud MongoDB in Mumbai (ap-south-1)
- **Collections**: `users`, `conversations`, `messages`, `transactions`
- **`findOneAndUpdate`** — atomic credit deduction
- **Indexes** — on `userId` in messages for fast conversation history queries

### Why MongoDB over SQL
- Variable-length message content — no fixed schema needed
- Agent responses can be plain text, JSON (code artifacts), or structured data
- No complex joins required — messages belong to conversations, accessed by ID
- Atlas provides managed backups, replica sets, monitoring

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **PostgreSQL** | ACID transactions, better for financial data, SQL familiar; overkill for chat messages |
| **MySQL** | Same as Postgres trade-offs; less JSON support |
| **DynamoDB** | Fully managed, infinite scale, but query flexibility is very limited |
| **Firestore** | Real-time sync built-in, serverless; good for simpler apps but less control |
| **SQLite** | Development only; not suitable for multi-process production |

---

### Interview Questions & Answers

**Q: What is the difference between SQL and NoSQL?**

A: SQL databases store data in tables with fixed schemas and support ACID transactions across multiple tables via joins. NoSQL databases (like MongoDB) store data in flexible formats (documents, key-value, graph) without requiring a fixed schema. MongoDB stores documents (JSON-like) — each document in a collection can have different fields. NOVA AI uses MongoDB because message content is variable (sometimes plain text, sometimes JSON with code artifacts), and queries are simple (get messages by conversationId — no joins needed).

**Q: What is Mongoose and why use it over the native MongoDB driver?**

A: Mongoose is an ODM (Object Document Mapper) for MongoDB in Node.js. It adds:
- **Schema validation** — define the shape of documents; invalid data is rejected before hitting the DB
- **Model methods** — `User.findByFirebaseUid()` instead of raw `db.collection('users').findOne({...})`
- **Middleware (hooks)** — run code before/after save/delete
- **Type casting** — string "123" is automatically cast to Number if schema defines it as Number

The native driver gives you more control and slightly better performance but no schema safety.

**Q: What is an atomic operation in MongoDB?**

A: An atomic operation is one that either completely succeeds or completely fails — no partial state. MongoDB's single-document operations are atomic by design. `findOneAndUpdate` with a filter condition atomically checks the condition and applies the update in a single operation. No other operation can read the document between the check and the update. This is how NOVA AI prevents credit overdraft — the check and deduction are one indivisible operation.

**Q: What is a MongoDB index and why do you need it?**

A: An index is a data structure that makes queries faster at the cost of extra storage and slower writes. Without an index on `conversationId` in the messages collection, MongoDB must scan EVERY message in the collection to find messages for a specific conversation (full collection scan = O(n)). With an index, it jumps directly to the matching documents (O(log n)). For a user with 100 conversations and 1000 messages, the difference is reading 1000 documents vs. reading ~10.

---

## 11. Redis

### What We Used
- **Session storage** — 7-day sessions with TTL
- **Conversation memory cache** — last N messages per conversation
- **`ioredis`** — Node.js Redis client
- **connect-redis** — Redis session store for express-session
- **TTL (Time-To-Live)** — automatic session expiration

### Why Redis
- **Speed** — in-memory, O(1) lookups; session validation happens on every request
- **TTL support** — sessions automatically expire without a cleanup job
- **Shared state** — multiple service instances access the same session store
- If sessions were in MongoDB, every API request would hit the database just to validate auth

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **In-memory (server RAM)** | Fastest possible, but state is lost on restart; doesn't work with multiple instances |
| **MongoDB sessions** | Persistent but ~10ms vs ~1ms for Redis; acceptable latency for low-traffic apps |
| **JWT (stateless)** | No server-side storage needed; but can't invalidate without a blocklist |
| **Memcached** | Also in-memory, fast, but no persistence, no data structures beyond strings |

---

### Interview Questions & Answers

**Q: What is the difference between Redis and a database like MongoDB?**

A: MongoDB is a persistent, disk-based document store designed for durability and complex queries. Redis is an in-memory data structure store designed for speed. Redis can persist to disk (RDB snapshots or AOF logs) but that's optional — its primary value is speed. NOVA AI uses both: MongoDB for durable data (messages, user profiles) that must survive server restarts; Redis for ephemeral fast data (sessions, memory cache) where speed matters most.

**Q: Why use Redis for sessions instead of JWTs?**

A: JWTs are self-contained tokens — the server validates the signature without any database lookup. This is faster but has a critical flaw: **you can't invalidate a JWT before it expires**. If a user logs out or an account is compromised, the JWT is still valid until expiry. With Redis sessions, logout = `redis.del(sessionId)` — the session is immediately invalidated. For a production application, the ability to force-logout users is essential.

**Q: What is a TTL in Redis?**

A: TTL (Time-To-Live) is an expiration time set on a key. After the TTL expires, Redis automatically deletes the key. NOVA AI sets sessions with a 7-day TTL. Every time the user makes a request and their session is validated, the TTL is refreshed (sliding expiration). An inactive user is automatically logged out after 7 days with no cleanup code needed — Redis handles it.

**Q: How does Redis handle data persistence?**

A: Redis supports two persistence modes:
- **RDB (Redis Database Backup)** — periodic snapshots of the dataset to disk. Fast restarts, slightly stale data on crash.
- **AOF (Append-Only File)** — logs every write operation. More durable but slower restarts.
NOVA AI uses a named Docker volume for Redis data, which uses RDB by default. This means session data survives container restarts but a hard crash could lose the last few seconds of writes. For production, you'd use Redis Cluster with AOF.

---

## 12. Qdrant Vector Database

### What We Used
- **QdrantClient** — `@qdrant/js-client-rest`
- **Custom VectorStore** — extended LangChain's `VectorStore` base class
- **Collections** — one per conversation (`pdf_docs_{conversationId}`)
- **Cosine similarity** — distance metric for semantic search
- **768-dimension vectors** — from Google's `text-embedding-004`
- **Scroll API** — for fetching leading chunks without similarity search
- **Upsert** — idempotent chunk storage with deterministic MD5 IDs

### Why Qdrant
- **Purpose-built for vectors** — filtering, payload storage, multiple distance metrics
- **Free cloud tier** — 1GB free on Qdrant Cloud
- **REST API** — works without special native drivers
- **Collection-level isolation** — per-conversation collections are a natural fit

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **pgvector (Postgres)** | Familiar SQL, transactional, but slower ANN search; good for <1M vectors |
| **Pinecone** | Fully managed, easy to use, but expensive and proprietary |
| **Weaviate** | Feature-rich (hybrid search), but heavier to self-host |
| **Chroma** | Great for local/embedded use, but less production-ready |
| **FAISS** | Facebook's library, very fast but no built-in server or persistence |

---

### Interview Questions & Answers

**Q: What is ANN search and why is it used in vector databases?**

A: ANN (Approximate Nearest Neighbor) search finds vectors that are close to a query vector without checking every vector in the database. Exact nearest neighbor search is O(n×d) — for 1 million 768-dimensional vectors, that's 768 million operations per query. ANN uses data structures (HNSW — Hierarchical Navigable Small Worlds, in Qdrant's case) to find near-optimal results in O(log n) with a small accuracy trade-off. For RAG, finding the top-6 chunks that are ~95% as good as the exact top-6 is completely acceptable.

**Q: Why do you create a separate Qdrant collection per conversation?**

A: Isolation and clean deletion. If all PDF chunks from all users were in one collection, you'd need to filter by `userId` and `conversationId` on every query — slower and more complex. With per-conversation collections:
- Queries are always over a small collection (one user's one PDF) — fast
- Deleting a conversation deletes the entire collection — no orphaned data
- Different users' PDFs can never interfere with each other

**Q: What is chunk overlap in text splitting and why does it matter?**

A: When splitting text into chunks, overlap means the end of one chunk is repeated at the start of the next. NOVA AI uses 1000-character chunks with 150-character overlap. Without overlap, a sentence that spans a chunk boundary gets split — context is lost. With 150-character overlap, the key information near boundaries appears in both chunks. If a retrieved chunk starts mid-sentence, the overlap from the previous chunk provides the grammatical context needed to understand it.

**Q: How do you handle re-uploading the same PDF?**

A: NOVA AI generates deterministic IDs for each chunk using MD5: `md5(filename + chunkIndex + content)`. Qdrant's `upsert` operation (insert or update) uses these as point IDs. Re-uploading the same file generates the same IDs — Qdrant updates the existing points instead of creating duplicates. This makes the ingestion idempotent.

---

## 13. Firebase Authentication

### What We Used
- **Firebase Admin SDK** (backend) — verify Google ID tokens
- **Firebase Client SDK** (frontend) — Google sign-in popup, ID token retrieval
- **`verifyIdToken()`** — validates the JWT signature and expiry server-side

### Why Firebase
- **Google OAuth handled** — no need to implement OAuth 2.0 flow manually
- **Free tier** — 10,000 authentications per month free
- **Admin SDK** — backend token verification without calling Google APIs on each request

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **Auth0** | More features (social logins, MFA), but costs money at scale |
| **Supabase Auth** | Open source, Postgres-backed, good self-hosted option |
| **Passport.js** | DIY OAuth; more control, more code, more maintenance |
| **Custom JWT** | Full control; requires implementing PKCE, token rotation, refresh tokens |
| **Clerk** | Excellent DX, pre-built UI components, but expensive |

---

### Interview Questions & Answers

**Q: How does Firebase Google Sign-In work in NOVA AI?**

A: 
1. Frontend calls `signInWithPopup(googleProvider)` — Firebase opens Google's OAuth popup
2. User selects their Google account and approves
3. Firebase returns a **Firebase ID token** (a signed JWT from Google)
4. Frontend sends this ID token to NOVA AI's auth service
5. Backend calls `admin.auth().verifyIdToken(idToken)` — Firebase Admin SDK verifies the JWT signature against Google's public keys
6. If valid, extract `uid`, `email`, `name` from the decoded token
7. Create/update user in MongoDB, create Redis session, set HttpOnly cookie

**Q: What is the difference between a session and a JWT for authentication?**

A: 
- **Session**: server stores user data in Redis; client stores only a random session ID in a cookie. Each request requires a Redis lookup. Can be invalidated server-side.
- **JWT**: client stores the entire signed token. Server verifies signature without any lookup. Cannot be invalidated without a blocklist.

NOVA AI uses sessions (not JWTs for the app session) because we need to be able to log users out immediately if needed. Firebase produces a JWT for the initial login, but once verified, NOVA AI creates its own session.

---

## 14. Razorpay Payments

### What We Used
- **Razorpay Node SDK** — create orders, verify payments
- **HMAC-SHA256 signature** — payment verification
- **`crypto.timingSafeEqual`** — timing-attack-safe comparison
- **Atomic MongoDB update** — credit top-up after verified payment

### Why Razorpay
- **India-first** — UPI, Net Banking, Cards, Wallets
- **Free sandbox** — test without real money
- **Simple SDK** — `razorpay.orders.create()` and signature verification

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **Stripe** | Global standard, excellent DX, but limited India payment methods |
| **PayU** | Also India-focused; similar to Razorpay |
| **Cashfree** | Newer, good UPI support, competitive pricing |
| **PayPal** | Global but poor India adoption, high fees |

---

### Interview Questions & Answers

**Q: Explain the Razorpay payment flow in NOVA AI.**

A: 
1. User clicks "Buy Credits" — frontend calls `/api/billing/create-order`
2. Billing service calls `razorpay.orders.create({ amount, currency })` → returns `orderId`
3. Frontend opens Razorpay checkout modal with the `orderId`
4. User pays via UPI/card — Razorpay processes the payment
5. On success, Razorpay calls NOVA AI's webhook with `orderId`, `paymentId`, `signature`
6. Billing service verifies: `HMAC-SHA256(orderId + "|" + paymentId, razorpaySecret)` must equal `signature`
7. If valid → `User.findOneAndUpdate({ $inc: { credits: purchasedCredits } })`
8. If invalid → reject silently (don't update credits)

**Q: Why do you verify the Razorpay signature?**

A: Without verification, anyone could POST fake payment data to the webhook and get free credits. The signature is a cryptographic proof that the webhook came from Razorpay and that the `orderId`/`paymentId` values weren't tampered with. Only Razorpay knows the `razorpaySecret`, so only they can produce a valid signature. We verify it on our side to confirm authenticity.

---

## 15. React & Frontend Stack

### What We Used
- **React 19** — UI component library
- **Vite** — build tool and dev server
- **Redux Toolkit** — global state management
- **Tailwind CSS v4** — utility-first styling
- **Monaco Editor** — code editor (same as VS Code)
- **Framer Motion** — animations
- **Lucide React** — icon library
- **Web Speech API** — voice input
- **axios** — HTTP client with `withCredentials: true` for cookies

### Why These Choices
- **Vite over CRA** — 10x faster dev server; native ES modules; no bundling overhead in dev
- **Redux over Context API** — complex state (multiple slices); DevTools for debugging; predictable updates
- **Tailwind over CSS modules** — faster styling; no context-switching between files; design system built-in
- **Monaco over CodeMirror** — VS Code-quality code editing; language server support; first-class React support

---

### Interview Questions & Answers

**Q: What is the difference between `useEffect` and `useLayoutEffect`?**

A: Both run after render, but `useEffect` runs asynchronously after the browser paints; `useLayoutEffect` runs synchronously before the browser paints. Use `useLayoutEffect` when you need to read DOM measurements or prevent visual flickering. NOVA AI uses `useEffect` for data fetching and event listeners — the typical case where the async delay is acceptable.

**Q: How does Redux Toolkit differ from plain Redux?**

A: Plain Redux required writing action type constants, action creators, and reducer switch statements separately. Redux Toolkit's `createSlice` generates all three from one object. It also includes Immer by default — you can write "mutating" code inside reducers that actually produces immutable updates. `createAsyncThunk` handles async action creators with `pending/fulfilled/rejected` states automatically. Much less boilerplate.

**Q: Why use `withCredentials: true` in axios?**

A: By default, browsers don't send cookies in cross-origin requests (AJAX calls to a different origin). `withCredentials: true` tells the browser to include cookies (specifically the session cookie) in every request to the API. This is required for the session-based auth to work — without it, the Gateway never receives the session cookie and every request returns 401.

**Q: What is the difference between `localStorage` and cookies for storing session tokens?**

A: `localStorage` is accessible from JavaScript — vulnerable to XSS. Cookies can be `HttpOnly` — JavaScript cannot read them. Additionally, cookies are automatically sent by the browser in every same-origin request; `localStorage` requires manual header injection. NOVA AI uses HttpOnly session cookies — the session token never touches JavaScript.

---

## 16. Node.js & Express.js

### What We Used
- **Node.js v20** — JavaScript runtime
- **Express.js v5** — HTTP framework
- **ES Modules (`type: "module"`)** — `import`/`export` instead of `require`
- **morgan** — HTTP request logging
- **multer** — multipart/form-data file uploads
- **express-session** + **connect-redis** — session management

### Why Node.js
- JavaScript on both frontend and backend — one language across the stack
- Non-blocking I/O — perfect for I/O-bound workloads like API calls to LLMs
- Huge npm ecosystem — `@langchain/*`, `@qdrant/*`, etc.
- Same JSON handling everywhere

### Alternatives
| Alternative | Trade-offs |
|---|---|
| **Python + FastAPI** | Better for ML/AI (native numpy, pandas); LangChain is Python-first |
| **Go + Gin** | 10x faster, lower memory, great concurrency; but no LangGraph support |
| **Java + Spring Boot** | Enterprise standard; heavy; no LangGraph |
| **Bun** | Faster than Node.js; newer ecosystem; breaking changes risk |

---

### Interview Questions & Answers

**Q: What is the Node.js event loop?**

A: Node.js is single-threaded but handles concurrency through an event loop. When an async operation (network request, file read) completes, its callback is added to the event queue. The event loop picks up callbacks when the call stack is empty. This is why Node.js is "non-blocking" — it doesn't wait for a database query to complete; it starts the query, registers a callback, and handles other requests in the meantime.

**Q: Why is Node.js good for I/O-bound tasks but not CPU-bound tasks?**

A: Node's single-threaded event loop shines for I/O-bound tasks (API calls, database queries) — it can handle thousands of concurrent requests because waiting for I/O doesn't block the thread. But CPU-intensive tasks (image processing, heavy computation) block the thread, preventing other requests from being handled. LLM API calls are I/O-bound (waiting for Groq's response) — perfect for Node.js. Actually running a local LLM would be CPU-bound and problematic.

**Q: What is the difference between Express.js v4 and v5?**

A: Express v5 adds async error handling — if an async route handler throws an error or rejects a Promise, v5 automatically passes it to the error middleware. In v4, unhandled async errors crash the process. NOVA AI uses v5 so uncaught errors in async agent handlers are caught gracefully.

**Q: What is multer and why do you need it?**

A: Browsers encode file uploads as `multipart/form-data` — a special content type that mixes text fields with binary file data. Express can't parse this by default. Multer is middleware that parses multipart requests, extracts files, and saves them (to disk or memory). NOVA AI uses disk storage to `/app/services/agent/temp/uploads/` with UUID-prefixed filenames to prevent collision between concurrent uploads. After processing, the temp file is always deleted (in a `finally` block).

---

## 17. Groq & LLM APIs

### What We Used
- **Groq** — ultra-fast LLM inference
  - `openai/gpt-oss-20b` — router, chat, search agents (fast, cheap)
  - `openai/gpt-oss-120b` — coding agent, PDF report generation (high quality)
- **Google Gemini 2.5 Flash** — PDF model, PPT model, vision model, RAG model
- **Tavily Search API** — real-time web search with structured results
- **Pollinations.ai** — free image generation

### Why Groq
- **Speed** — custom LPU (Language Processing Unit) hardware; 300+ tokens/second vs ~50 for OpenAI
- **Free tier** — generous free quota
- **OpenAI-compatible API** — LangChain `ChatGroq` just works

### Why Gemini for some agents
- **Vision support** — Gemini 2.5 Flash handles text + image input natively
- **Large context window** — 1M tokens; ideal for long PDFs and RAG
- **Free tier** — Google AI Studio free quota

### Alternatives
| Task | Used | Alternatives |
|---|---|---|
| Fast chat/routing | Groq | OpenAI GPT-4o-mini, Anthropic Claude Haiku |
| Vision analysis | Gemini Vision | OpenAI GPT-4o, Anthropic Claude 3 |
| Web search | Tavily | Serper API, Brave Search API, SerpAPI |
| Image generation | Pollinations.ai | DALL-E 3 (OpenAI), Stable Diffusion (self-hosted), Flux |

---

### Interview Questions & Answers

**Q: What is the difference between temperature and top_p in LLMs?**

A: Both control randomness. **Temperature** scales the probability distribution — high temperature makes all tokens more equally likely; low temperature concentrates probability on the highest-probability token. **Top-p (nucleus sampling)** only considers the smallest set of tokens whose cumulative probability exceeds p. NOVA AI uses temperature only. Temperature 0 = deterministic; 0.7 = creative and varied.

**Q: What is structured output / function calling in LLMs?**

A: Instead of returning free text, the LLM is constrained to return JSON matching a specific schema. NOVA AI uses this for the router: `z.object({ selectedAgent: z.enum(["chat", "search", ...]) })`. Groq/OpenAI guarantee the output matches the schema via constrained decoding — the model literally cannot output tokens that would violate the schema. This is more reliable than parsing free text.

**Q: What are tokens and why do they matter?**

A: LLMs process text as tokens — roughly 4 characters or 0.75 words per token. Token count determines:
- **Cost** — APIs charge per input + output token
- **Context window** — max tokens the model can process at once (Gemini 2.5 Flash: 1M tokens)
- **Speed** — more input tokens = slower response

NOVA AI loads the last N messages from Redis as context. If a conversation is very long, we limit the history to prevent exceeding the context window and driving up costs.

---

## 18. General System Design Questions

**Q: How would you scale NOVA AI to handle 10,000 concurrent users?**

A: 
1. **Kubernetes HPA** — agent pods scale 1→5 within seconds
2. **AWS ASG** — add more EC2 instances under sustained load
3. **MongoDB Atlas sharding** — distribute data across multiple MongoDB nodes
4. **Redis Cluster** — shard session storage across multiple Redis nodes
5. **CDN for frontend** — CloudFront serves React app from edge; zero EC2 load
6. **Queue for agent jobs** — instead of synchronous LLM calls, queue requests in SQS; agent workers process asynchronously; prevents timeout under load
7. **Separate Qdrant cluster** — dedicated vector DB node; don't share with other workloads

**Q: What would you change about the architecture if you could rebuild it?**

A:
1. **Message queue** — replace synchronous inter-service calls with an event bus (RabbitMQ/Kafka) for reliability. If chat service is down, agent service would queue the save instead of silently losing it.
2. **Distributed tracing** — add OpenTelemetry to trace requests across all 5 services for easier debugging
3. **Streaming responses** — LLMs can stream tokens as they're generated; NOVA AI waits for the full response. Streaming via Server-Sent Events (SSE) would feel 3x faster to users.
4. **Blue-green deployments** — current CI/CD does in-place updates. Blue-green would run old and new versions simultaneously and switch traffic atomically.
5. **Proper secret management** — use AWS Secrets Manager instead of environment variables for API keys.

**Q: How does NOVA AI handle failures? What's the weakest point?**

A: The weakest point is the single EC2 instance. If it goes down, everything goes down (all 6 containers are on one machine). The ASG creates a new instance within 5 minutes but that's 5 minutes of downtime. The proper fix is multi-AZ deployment — run EC2 instances in at least 2 Availability Zones behind a load balancer. The external services (MongoDB Atlas, Qdrant Cloud, Groq) are already highly available — they're managed cloud services.

**Q: What is the CAP theorem and how does it apply to NOVA AI?**

A: CAP theorem states a distributed system can provide at most 2 of: **Consistency** (all nodes see the same data), **Availability** (every request gets a response), **Partition tolerance** (system works despite network failures). MongoDB chooses CP by default — it prefers consistency over availability during network partitions (which is why write operations can fail during partition). Redis (in-memory, single node) doesn't apply — it's not distributed in NOVA AI's setup. For the credit deduction use case, we need consistency — better to fail the request than double-spend.

**Q: Why not use a monorepo with shared code instead of microservices?**

A: NOVA AI actually does have shared code — `backend/shared/` is a module shared by all services. This is a monorepo for the backend. The microservices architecture provides runtime isolation — the agent service crashing doesn't affect auth. A monorepo gives development-time code sharing without sacrificing runtime isolation. So the answer is: we have both — shared code via monorepo structure AND runtime isolation via Docker containers.

---

*Prepared by Dharm Patel (23BCE224) — NOVA AI Project*
*Repository: https://github.com/DharmPatel2302/NOVA-AI*
