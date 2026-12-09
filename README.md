<div align="center">

# 🧠 NotebookLM Lite

### **Source-Grounded AI Research & Knowledge Intelligence Platform**

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI%200.115-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React 19](https://img.shields.io/badge/Frontend-React%2019%20%2B%20TypeScript-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Google Gemini](https://img.shields.io/badge/LLM-Google%20Gemini%20Flash-4285F4?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev)
[![Qdrant](https://img.shields.io/badge/Vector%20DB-Qdrant%20Cloud-DC382D?style=flat-square&logo=qdrant&logoColor=white)](https://qdrant.tech)
[![LangGraph](https://img.shields.io/badge/Agent-LangGraph%20Stateful%20Workflow-FF6F00?style=flat-square)](https://langchain-ai.github.io/langgraph)
[![Model Context Protocol](https://img.shields.io/badge/Tools-MCP%202.x%20Standard-4A154B?style=flat-square)](https://modelcontextprotocol.io)
[![AWS Production](https://img.shields.io/badge/Cloud-AWS%20ECS%20Fargate%20%2B%20CloudFront-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)](https://aws.amazon.com)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)](https://github.com/Parmeshg-17/Notebooklm-Lite/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

[**Live Application**](https://d3ok638eh4qoep.cloudfront.net) • [**API Docs (Swagger)**](https://d3ok638eh4qoep.cloudfront.net/docs) • [**Architecture**](#-system-architecture) • [**Guardrails**](#-guardrails--hallucination-prevention) • [**Quick Start**](#-quick-start-guide) • [**Evaluations**](#-evaluations--automated-testing)

</div>

---

## 📖 Executive Summary

**NotebookLM Lite** is a production-deployed, source-grounded AI research assistant. Users create isolated research notebooks, upload PDFs, and ask questions across single or multiple documents. Unlike generic "black-box" RAG demos, NotebookLM Lite uses an explicit **LangGraph stateful agent workflow** backed by **7 Model Context Protocol (MCP 2.x) tools** and enforces a strict **"NO SOURCE, NO SENTENCE"** verification policy:

> **Core Principle: NO SOURCE, NO SENTENCE.**  
> Every factual statement must be backed by a verified document name and page number. If the uploaded sources do not contain sufficient evidence, the system refuses to fabricate an answer and responds:  
> *"I couldn't find sufficient information in your uploaded sources."*

**Live Production Deployment (AWS `ap-southeast-2` — Sydney):**
- **Frontend SPA:** [https://d3ok638eh4qoep.cloudfront.net](https://d3ok638eh4qoep.cloudfront.net)
- **Health Endpoint:** `GET /api/v1/health` → `200 OK` (`database: ok`, `qdrant: ok`, `llm: ok`, API `v1.5.0`)
- **Deployment Guide:** Deployed manually via the AWS Management Console ([step-by-step guide](documentation/AWS_MANUAL_DEPLOYMENT_GUIDE.md)) with automated CI/CD via GitHub Actions.

---

## 🏛️ System Architecture

```mermaid
flowchart TD
    subgraph Client ["Client Layer (Desktop & Mobile Responsive)"]
        SPA["Vite + React 19 SPA\n(Tailwind CSS v4, TanStack Query, Zustand)"]
        MobileUI["Slide-Over Mobile Drawer & Tab Switcher"]
        DocViewer["Interactive PDF Document Viewer\n(Page Navigation, Highlighting, Zoom)"]
        SPA --- MobileUI
        SPA --- DocViewer
    end

    subgraph CDN ["Edge & CDN Layer (AWS CloudFront)"]
        CF["CloudFront CDN (d3ok638eh4qoep.cloudfront.net)\n(HTTPS Redirect, Compression, SPA 403/404 Fallback)"]
        OAC["Origin Access Control (OAC)"]
        S3Front[("Amazon S3 Static Bucket\n(Private React Build Assets)")]
        CF -->|/* Static Assets| OAC --> S3Front
    end

    subgraph Gateway ["Gateway & Load Balancer Layer"]
        ALB["Application Load Balancer (ALB)\n(HTTP Port 80, Health Check: /api/v1/health)"]
        CF -->|/api/* Traffic| ALB
    end

    subgraph Compute ["Containerized Backend (AWS ECS Fargate)"]
        FastAPI["FastAPI 0.115 Async Engine\n(Python 3.12, Uvicorn, Non-Root UID 10001)"]
        ALB --> FastAPI

        subgraph AgentEngine ["LangGraph Stateful Agent Workflow"]
            Router["1. Query Intent Classifier\n(6 Intents)"]
            Planner["2. Query Planner & Tool Selector"]
            MCPExec["3. MCP 2.x Tool Executor"]
            Aggregator["4. Evidence Aggregator & Deduplicator"]
            Generator["5. Gemini Flash Synthesis\n(Strict Grounding Prompt)"]
            Verifier["6. Citation Verifier\n(NO SOURCE, NO SENTENCE)"]
            Refusal["7. Refusal & Fallback Handler"]

            Router --> Planner --> MCPExec --> Aggregator
            Aggregator -->|Sufficient Evidence| Generator --> Verifier
            Aggregator -->|Insufficient / Off-Topic| Refusal
            Verifier -->|Verified Grounding| Output["Final Verified RAG Response"]
            Verifier -->|Unverified Claims Stripped| Output
            Verifier -->|Failed & Retries Left| Planner
        end

        FastAPI --> AgentEngine
    end

    subgraph MCPTools ["Embedded MCP 2.x Server (7 Standard Tools)"]
        T1["search_documents"]
        T2["get_document"]
        T3["get_page_content"]
        T4["search_citations"]
        T5["compare_sources"]
        T6["summarize_document"]
        T7["get_notebook_sources"]
        MCPExec --> MCPTools
    end

    subgraph DataStorage ["Data, Vector & Storage Layer"]
        RDS[("Amazon RDS PostgreSQL 16\n(Private Subnets, Multi-Tenant State)")]
        Qdrant[("Qdrant Cloud Vector Engine\n(768-dim Gemini Embeddings, HNSW)")]
        S3Docs[("Amazon S3 Documents Bucket\n(Private, AES-256 + Versioning)")]
        GeminiAPI["Google Gemini Flash & Embedding API\n(gemini-embedding-001)"]

        MCPTools --> Qdrant
        MCPTools --> RDS
        FastAPI --> S3Docs
        Generator --> GeminiAPI
    end
```

### Core Data Flows

1. **Document Ingestion Flow (`POST /api/v1/documents/upload`):**
   - Validates PDF magic bytes (`%PDF-`), sanitizes filenames against path traversal, and enforces page/size limits.
   - Extracts text **page by page** via PyMuPDF (`fitz`), preserving exact page boundaries for downstream citations.
   - Splits text into semantic chunks, generates 768-dim embeddings via `gemini-embedding-001`, and indexes vectors in Qdrant scoped by `user_id`, `notebook_id`, `document_id`, and `page`.
   - Stores the original PDF in the private S3 documents bucket (or local `uploads/` in dev).

2. **Grounded Question-Answering Flow (`POST /api/v1/notebooks/{id}/chat`):**
   - Embeds the user query and retrieves top-k chunks from Qdrant strictly filtered by `owner_id` and `notebook_id`.
   - Routes the query through the **LangGraph workflow** across 6 intents (`SIMPLE_QUESTION`, `MULTI_DOCUMENT_QUESTION`, `COMPARISON_QUESTION`, `DOCUMENT_SUMMARY`, `PAGE_SPECIFIC_QUESTION`, `INSUFFICIENT_EVIDENCE`).
   - Invokes embedded **MCP 2.x tools**, synthesizes a response strictly from retrieved excerpts, verifies sentence-level citation support, or returns the fixed refusal message when evidence is absent.

---

## ✨ Key Features

- **Strict Source-Grounded Q&A:** Every answer includes clickable citations (`[Document Name, p. X]`) with relevance scores and excerpt previews.
- **Interactive 3-Column Research Workspace:**
  - **Sources Panel:** Manage uploaded PDFs, toggle active grounding sources, and track active token counts.
  - **Conversational Chat:** Streaming responses, formatted Markdown, LaTeX/KaTeX math rendering, and user feedback controls.
  - **Citation Inspector:** Inspect focused passages, compare sources, and jump directly to the exact page in the embedded PDF viewer.
- **Mobile-First Responsive Layout:** Slide-over navigation drawer with backdrop dismissal and a segmented mobile tab switcher (`Sources` | `Chat` | `Citations`) for full-width usability on phones.
- **Export Capabilities:** One-click export of research sessions to **Markdown (`.md`)**, **BibTeX (`.bib`)**, or formatted **PDF**.
- **Thread-Isolated Chat History:** Persistent multi-turn conversations per notebook using LangGraph checkpointing (`langgraph-checkpoint-postgres` in production / SQLite in local dev).

---

## 🛡️ Guardrails & Hallucination Prevention

Defense-in-depth guardrails operate across four layers:

1. **Retrieval Guardrail:** Generation is strictly conditioned on retrieved Qdrant chunks. Zero retrieved chunks immediately trigger refusal without calling the generator.
2. **Generation Guardrail:** System prompts isolate `<DOCUMENT_EXCERPT>` blocks as untrusted static data (defending against prompt injection) and forbid extrapolating outside provided text.
3. **Citation Guardrail:** Post-generation verification validates that every factual sentence maps to a verified chunk and page boundary ("NO SOURCE, NO SENTENCE"). Unverified sentences are stripped.
4. **Platform & Security Guardrails:**
   - **Multi-Tenant Isolation:** Every relational query and Qdrant vector filter enforces matching `owner_id`.
   - **Network Isolation:** RDS PostgreSQL runs in private subnets (`Publicly accessible: No`); security-group chain allows `Internet → ALB (80/443) → ECS Task (8000) → RDS (5432)`.
   - **Private Storage & OAC:** Both S3 buckets have *Block Public Access* enabled; CloudFront accesses the frontend bucket strictly via Origin Access Control (OAC).
   - **Secrets & Least-Privilege IAM:** Secrets (`DATABASE_URL`, `GOOGLE_API_KEY`, `QDRANT_API_KEY`) live in AWS Secrets Manager and are injected at container startup. Separate IAM *Execution Role* and *Task Role* enforce least privilege.
   - **Application Hardening:** Non-root Docker user (`appuser`, UID 10001), Bcrypt password hashing, sliding-window rate limiting (`RATE_LIMIT_ENABLED=true`), strict security headers (`HSTS`, `CSP`, `X-Frame-Options: DENY`), and `ALLOW_DEMO_FALLBACK=false` in production.

---

## 🧰 Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS v4, Zustand, TanStack Query, React Router, Lucide Icons |
| **Backend** | Python 3.12, FastAPI 0.115, Uvicorn, SQLAlchemy 2.0 (async), Alembic, PyMuPDF (`fitz`) |
| **AI & Agent Layer** | LangGraph, LangChain, Model Context Protocol (MCP 2.x), Google Gemini Flash, `gemini-embedding-001` |
| **Databases & Storage** | Amazon RDS PostgreSQL 16 (prod) / SQLite (local), Qdrant Cloud (768-dim vectors), Amazon S3 |
| **Cloud & DevOps** | AWS ECS Fargate, Amazon ECR, ALB, CloudFront (OAC), Secrets Manager, CloudWatch, GitHub Actions |

---

## 📁 Repository Structure

```text
NOTEBOOKLM-LITE/
├── .github/workflows/
│   ├── deploy-backend.yml          # CI/CD: Docker build → ECR push → ECS rolling deploy → health probe
│   └── deploy-frontend.yml         # CI/CD: Vite build → S3 sync → CloudFront invalidation
├── backend/
│   ├── app/
│   │   ├── agent/                  # LangGraph graph, 6-intent router, citation verifier, state schemas
│   │   ├── api/v1/                 # FastAPI routes (auth, notebooks, documents, chat, search, health)
│   │   ├── core/                   # Settings, security, JWT, structured logging
│   │   ├── db/                     # SQLAlchemy async models, pooling, session management
│   │   ├── ingestion/              # PDF page-by-page extraction & semantic chunking
│   │   ├── mcp/                    # Embedded MCP 2.x server (7 tools)
│   │   ├── middleware/             # Request ID, security headers, sliding-window rate limiter
│   │   └── services/               # Vector store, S3/local storage, chat & document services
│   ├── migrations/                 # Alembic database migrations
│   ├── tests/                      # Automated Pytest suite (128 passing tests)
│   ├── Dockerfile                  # Hardened non-root production container
│   └── evaluate_phase4.py          # Phase 4 evaluation benchmark script
├── notebooklm-lite/                # React 19 + TypeScript + Vite SPA
│   ├── src/
│   │   ├── components/             # Layout (AppLayout, Sidebar, TopBar), Chat, Documents, Notebooks
│   │   ├── pages/                  # Dashboard, Notebooks, Workspace, DocumentViewer, Analytics, Settings
│   │   ├── services/               # Typed API client & service modules
│   │   └── store/                  # Zustand state stores
│   └── vite.config.ts
├── documentation/
│   └── AWS_MANUAL_DEPLOYMENT_GUIDE.md  # Complete step-by-step AWS Console setup & teardown guide
├── evaluation_reports/             # Benchmark output artifacts
├── notebooklm_lite_rag_evaluation_dataset.json  # ~70-question RAG & refusal evaluation dataset
├── PHASE_6_IMPLEMENTATION_REPORT.md
├── docker-compose.yml              # Local full-stack orchestration (FastAPI, React, Postgres, Qdrant)
└── README.md
```

---

## 🚀 Quick Start Guide

### Option A: Docker Compose (Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/Parmeshg-17/Notebooklm-Lite.git
cd Notebooklm-Lite

# 2. Configure environment variables
cp backend/.env.example backend/.env
# Add your GEMINI_API_KEY (and optional QDRANT_URL / QDRANT_API_KEY) to backend/.env

# 3. Start the full stack (Backend, Frontend, PostgreSQL 16, Qdrant)
docker compose up --build
```

- **Frontend UI:** [http://localhost:5173](http://localhost:5173) or [http://localhost](http://localhost)
- **Swagger API Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)
- **Health Check:** [http://localhost:8000/api/v1/health](http://localhost:8000/api/v1/health)
- **Qdrant Dashboard:** [http://localhost:6333/dashboard](http://localhost:6333/dashboard)

### Option B: Local Development Setup

**Prerequisites:** Python 3.12+, Node.js 20+, and Qdrant (`docker run -p 6333:6333 qdrant/qdrant`).

```powershell
# 1. Backend
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1     # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000

# 2. Frontend (new terminal)
cd notebooklm-lite
npm install
npm run dev
```

### Demo Account Credentials (Local Dev)

| Field | Value |
| :--- | :--- |
| **Email** | `elena.vance@blackmesa.gov` |
| **Password** | `Password123!` *(or `enterprise-research-2026`)* |
| **Role** | Lead Research Scientist |

---

## 🧪 Evaluations & Automated Testing

### 1. Automated Test Suite
```powershell
# Run full backend test suite (128 unit & integration tests)
$env:PYTHONPATH="backend"
backend\.venv\Scripts\pytest.exe backend\tests\ -v

# Frontend build & static lint verification
cd notebooklm-lite
npm run build
npx oxlint
```

### 2. Evaluation Datasets & Benchmarks
- **Phase 4 Agent Benchmark (`backend/evaluate_phase4.py`):** 16 targeted test cases achieving **100.0%** Intent Routing Accuracy, **100.0%** MCP Tool Selection Accuracy, **100.0%** Citation Groundedness, **724.2 ms** P50 latency, and **4879.3 ms** P95 latency.
- **Full RAG Evaluation Dataset (`notebooklm_lite_rag_evaluation_dataset.json`):** A comprehensive **~70-question** evaluation suite covering:
  - **20 Straightforward** questions (single-source retrieval)
  - **15 Multi-document** questions (cross-PDF synthesis)
  - **10 Comparison** questions (structured source comparison)
  - **10 Page-specific** questions (exact page citation verification)
  - **15 Unanswerable** questions (verifying strict refusal instead of hallucination)

---

## ☁️ AWS Deployment, Cost Control & Monitoring

The production stack is deployed in **AWS `ap-southeast-2` (Sydney)** using a budget-conscious architecture documented step-by-step in [`documentation/AWS_MANUAL_DEPLOYMENT_GUIDE.md`](documentation/AWS_MANUAL_DEPLOYMENT_GUIDE.md).

### Cost Optimization (~$28–$30 / month)
| Resource | Configuration | Design Rationale |
| :--- | :--- | :--- |
| **RDS PostgreSQL** | `db.t4g.micro`, 20 GiB `gp3`, 1-day backup | Smallest practical Postgres; Free Tier eligible in Year 1 |
| **ECS Fargate** | 0.5 vCPU / 1 GB RAM, 1 task | Right-sized container with auto-scaling (1–4 tasks) |
| **ALB** | 1 Internet-facing ALB | Stable HTTPS/API entry point behind CloudFront |
| **NAT Gateway** | **Skipped (~$39/mo saved)** | ECS tasks run with Public IP in public subnets, locked down via Security Groups |
| **S3 / CloudFront / ECR** | Pay-per-use + immutable edge caching | Near-zero cost at portfolio/demo scale |

> When not actively demoing, follow **Step 11 (Teardown Checklist)** in [`documentation/AWS_MANUAL_DEPLOYMENT_GUIDE.md`](documentation/AWS_MANUAL_DEPLOYMENT_GUIDE.md) to delete resources in reverse dependency order and reduce monthly spend to **$0**.

### Monitoring & Observability
- **Deep Health Probes:** `/api/v1/health` verifies live connectivity to PostgreSQL, Qdrant Cloud, and Gemini API rather than just process liveness.
- **CloudWatch Logs & Container Insights:** FastAPI container logs stream to `/ecs/notebooklm-backend-production`, paired with ECS service deployment events and ALB target response-time metrics.

---

## 🛠️ Production Deployment Lessons ("What Broke & How It Was Fixed")

Real operational issues encountered and resolved while deploying to AWS:

| # | Incident | Root Cause | Resolution & Lesson |
| :--- | :--- | :--- | :--- |
| **1** | `docker build` failed (`path "./backend" not found`) | Command executed from home directory instead of repo root; `#` comments failed in `cmd.exe`. | Switched to repo root, verified `backend/Dockerfile`, and standardized PowerShell/bash commands. |
| **2** | `docker push` succeeded but deployed stale code | Earlier `docker build` had failed silently, so `docker push` uploaded an older local `:latest` tag. | Rebuilt cleanly, verified pushed digest (`sha256:...`), and learned **green push ≠ fresh image**. |
| **3** | RDS master password unrecoverable | Auto-generated RDS password is displayed only once at creation. | Reset password via **Modify DB instance**, then synchronized Secrets Manager immediately. |
| **4** | ECS secret injection error (`invalid parameter name`) | Secret ARNs were pasted literally with `<...>` angle brackets. | Used exact format `arn:aws:secretsmanager:...:secret:name-suffix:key::`. |
| **5** | ECS task crash-loop (`asyncpg.InvalidPasswordError`) | New task revision pointed to a different secret ARN whose password didn't match RDS; ECS rollback failed because no prior stable revision existed. | Synced RDS password with the active secret ARN and forced a new deployment. **Lesson:** keep a known-good task revision for rollback. |
| **6** | `iam:PutRolePolicy` denied on admin role | Organization Service Control Policy (SCP) blocks modifying admin roles. | Attached inline Secrets Manager policy to `notebooklm-ecs-task-execution-role-production` (the workload role). |
| **7** | ECS service running `0` tasks | Task definition alone is just a blueprint; no tasks launch without a service. | Created `notebooklm-backend-service` with `desired_count=1`, Fargate, public subnets, and ALB attached. |

---

## 🔄 CI/CD Pipelines (GitHub Actions)

1. **Backend Pipeline (`.github/workflows/deploy-backend.yml`):** Triggers on changes to `backend/**` on `main` → builds Docker image → pushes to ECR → updates ECS task definition → performs rolling ECS Fargate deploy → polls `/api/v1/health` until `200 OK`.
2. **Frontend Pipeline (`.github/workflows/deploy-frontend.yml`):** Triggers on changes to `notebooklm-lite/**` on `main` → runs `npm ci && npm run build` → syncs hashed assets to S3 (`immutable` cache) → uploads `index.html` (`no-cache`) → invalidates CloudFront (`/*`).

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
