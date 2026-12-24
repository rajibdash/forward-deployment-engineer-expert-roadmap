<h1 align="center">Forward Deployment Engineer (FDE)</h1>

<p align="center">
  <b>Who are forward deployed engineers and their roles and contribution towards operations with AI solutions at customer location.</b>
</p>

# Forward Deployment Engineer (FDE) — AI & Enterprise Data Platform Playbook, Roadmap & Hiring Kit

> **Repository Guide:** An E2E engineering handbook or kickstart, interactive career roadmap, leveling rubric, starter repository template, and technical interview guide for **Forward Deployment Engineers (FDEs)** specializing in **Enterprise AI, LLM Systems, and Modern Data Platforms/connectors** (e.g., Snowflake, Databricks, SharePoint, AWS Bedrock etc).</br>
> Author: Rajib Dash

[![Role: Forward Deployment Engineer](https://img.shields.io/badge/Role-Forward%20Deployment%20Engineer-blue.svg)](#1-role-overview)
[![Domain: AI & Data Platforms](https://img.shields.io/badge/Domain-AI%20%26%20Data%20Platforms-purple.svg)](#6-domain-specific-tech-stack--tooling)
[![Level: L4 to Staff/Principal](https://img.shields.io/badge/Level-Mid%20to%20Staff%20FDE-green.svg)](#5-career-progression--skill-roadmap-interactive-tracker)
[![Claude FDE](https://img.shields.io/badge/Claude-FDE-orange.svg)](https://anthropic-partners.skilljar.com/path/claude-fde)

---

## Table of Contents
1. [Role Overview](#1-role-overview)
2. [FDE vs. Adjacent Engineering Roles](#2-fde-vs-adjacent-engineering-roles)
3. [Core Pillars of an Expert AI/Data FDE](#3-core-pillars-of-an-expert-aidata-fde)
4. [Engagement Lifecycle & Day-to-Day Execution](#4-engagement-lifecycle--day-to-day-execution)
5. [Career Progression & Skill Roadmap (Interactive Tracker)](#5-career-progression--skill-roadmap-interactive-tracker)
   - [Phase 1: Core Software & Data Engineering Foundation](#phase-1-core-software--data-engineering-foundation)
   - [Phase 2: Cloud, Security & Enterprise Deployment Mastery](#phase-2-cloud-security--enterprise-deployment-mastery)
   - [Phase 3: Production AI, RAG & Agentic Systems](#phase-3-production-ai-rag--agentic-systems)
   - [Phase 4: Expert / Staff FDE (Productization & Field Strategy)](#phase-4-expert--staff-fde-productization--field-strategy)
6. [Domain-Specific Tech Stack & Tooling](#6-domain-specific-tech-stack--tooling)
7. [Engineering Leveling & Hiring Rubric](#7-engineering-leveling--hiring-rubric)
8. [Key Metrics & Impact Measurement](#8-key-metrics--impact-measurement)
9. [Starter Customer Deployment Repository Template](#9-starter-customer-deployment-repository-template)
   - [Directory Structure](#91-recommended-directory-structure)
   - [Architecture Decision Record (`ADR-001.md`) Template](#92-architecture-decision-record-adr-001md-template)
   - [Evaluation Harness (`evals/run_eval.py`) Boilerplate](#93-evaluation-harness-evalsrun_evalpy-boilerplate)
10. [FDE Technical Interview Loop & System Design Prompts](#10-fde-technical-interview-loop--system-design-prompts)
    - [Recommended 4-Stage Interview Loop](#101-recommended-4-stage-interview-loop)
    - [System Design & Ambiguity Prompts](#102-system-design--ambiguity-prompts)
    - [Candidate Evaluation Scorecard](#103-candidate-evaluation-scorecard)

---

## 1. Role Overview

A **Forward Deployment Engineer (FDE)**—also known as a *Forward Deployed Software Engineer (FDSE)* or *Applied AI Deployment Engineer*—is a full-stack, data-savvy software engineer embedded directly with strategic enterprise customers to take complex AI and data platforms from initial pilot to mission-critical production.

In the AI and data domain, off-the-shelf models and platforms rarely work out of the box due to fragmented legacy schemas, strict data residency laws (e.g., GDPR, HIPAA, SOC2), hallucination risks, and idiosyncratic business workflows. An **Expert FDE** bridges this "last-mile gap" by building production pipelines, evaluation harnesses, custom integrations, and operator interfaces directly inside the customer's environment—while feeding reusable architectural patterns back into the core product.

In detail, Forward-deployed engineers (FDEs) are software engineers who work directly with customers to develop, customise and implement technology solutions based on their specific business requirements. Unlike traditional/conventional software engineers, who primarily focus on developing products, forward-deployed engineers work closely with client teams to understand their challenges and build or upgrade solutions that address real-world problems/issues. In the AI industry, their responsibilities include integrating artificial intelligence tools into existing business systems, developing customised AI applications, troubleshooting technical issues and ensuring that AI solutions work effectively in everyday operations. The role was popularized by Palantir and has gained importance as companies increasingly look to deploy AI in their business operations. These engineers combine technical expertise with customer-facing skills, acting as a bridge between technology providers and businesses adopting AI.

* Different roles/positions:
1) FDEs
2) Senior FDE
3) Expert FDE


---

## 2. FDE vs. Adjacent Engineering Roles

| Dimension | Forward Deployment Engineer (FDE) | Core Platform / ML Engineer | Solutions Architect / Sales Engineer |
| :--- | :--- | :--- | :--- |
| **Primary Mandate** | Ship production AI/data workflows that solve concrete customer KPIs. | Build scalable core models, orchestration engines, and platform APIs. | Win technical evaluations and design reference architectures pre-sale. |
| **Product Code & Ownership** | Owns E2E customer pipelines, evaluations, integrations, and custom UIs. | Owns multi-tenant core services, SDKs, and foundational infrastructure. | Builds lightweight demos, PoCs, and RFP responses; rarely owns prod. |
| **Data Reality Check** | Works directly with messy, real-world customer PII, ERPs, and documents. | Works with benchmark datasets, synthetic data, and platform telemetry. | Works with sanitized sample datasets during pre-sales trials. |
| **Feedback Loop** | Daily/weekly iteration directly alongside domain operators and CTOs. | Quarterly roadmap cycles driven by PMs and aggregate usage metrics. | Deal-cycle driven; hands off to post-sales engineering after signature. |
| **Primary Risk** | Building one-off "heroic" custom code that cannot be maintained or scaled. | Building features detached from real enterprise deployment bottlenecks. | Over-promising capabilities without accounting for messy data integration. |
| **Challenges Handle** | Maintains challenges minimization or reduction list before and after solution integration, evaluates score. | Measures the depth of each challenge and build the scalable solution. | Prepares the technical evaluation of the solution on the table and plan accordingly upto delivery then release. |

---

## 3. Core Pillars of an Expert AI/Data FDE in Domain

1. **Data-First Pragmatism**
   - Recognizing that 80% of enterprise AI/analytics failures stem from bad data ingestion, broken permissions, or missing context—not model weights.
2. **Evaluation-Driven AI Engineering**
   - Refusing to rely on "vibe checks." Building automated golden datasets, deterministic guardrails, and LLM-as-a-judge pipelines before deploying to production environment(operational).
3. **Zero-Trust & Regulated Environment Mastery**
   - Designing architectures that respect VPC peering, PrivateLink, customer-managed encryption keys (CMEK), RBAC/ABAC document-level permissions, and air-gapped/on-prem constraints.
4. **Rapid Full-Stack Prototyping**
   - Standing up functional operator workflows (React/Next.js or Python UIs) in days so domain experts can validate outputs and provide human-in-the-loop (HITL) feedback immediately.
5. **Product Leverage & Upstream Synthesis**
   - Turning repeated customer workarounds into generalized platform connectors, SDK primitives, or core product RFCs.
6. **Strong Feedback Loop**
   - Expert or strong enough to collect feedback loop informations so accurately then final solution will be robust before delivery to production.

---

## 4. Customer Engagement Lifecycle & Day-to-Day Execution

A typical highly impact FDE customer engagement follows a structured 4-stage loop:

1. **Week 1–2 | Embedded Discovery & Data Audit**
   - Shadow frontline operators to map actual decision workflows (not just what executives think happens).
   - Audit data source systems (Snowflake, Databricks, SharePoint, SAP, Postgres) for schema quality, latency, and access controls.
   - Define a razor-sharp **Minimum Viable Deployment (MVD)** with agreed success metrics.
2. **Week 3–6 | Iterative Build & Evaluate Harness Setup**
   - Build data ingestion pipelines, chunking/indexing strategies, and AI tool calling workflows.
   - Create a 50–200 example golden evaluation dataset with customer subject matter experts (SMEs) consultation.
   - Ship weekly live demos to validate precision, accuracy, recall, latency, and UI ergonomics.
3. **Week 7–10 | Security Hardening (OS/RU) & Production Rollout**
   - Pass customer InfoSec review (pen-testing, IAM least privilege, PII redaction, audit trails).
   - Configure OpenTelemetry tracing, token/cost budgets, fallback routing, and alerting.
   - Launch to initial production cohort with human-in-the-loop verification.
4. **Week 11+ | Handover, Expansion & Upstream Contribution**
   - Train customer platform engineers, deliver runbooks, and transition steady state operations.
   - Identify adjacent high ROI (Return-Of-Investment) usecases for account expansion and define upstream reusable modules to core engineering.

---

## 5. Career Progression & Skill Roadmap (Interactive Tracker)

Use this below checklist to track personal skills progression or structure an internal FDE enablement program or workshops.

### Phase 1: Core Engineering RAN Software & Data Engineering Foundation
*Goal: Write clean, testable production software and manipulate complex enterprise datasets fluently.*

- [ ] **Production Python & TypeScript:** Master async programming (`asyncio`), strong typing (`Pydantic`, TypeScript strict mode), and API frameworks (`FastAPI`, `Node.js`).
- [ ] **Advanced SQL & Data Modeling:** Write performant analytical and transactional queries (CTEs, window functions, indexing, query plan analysis).
- [ ] **ETL/ELT & Unstructured Parsing:** Build resilient pipelines using `dbt`, `PySpark`, or `Polars`, plus document extraction (`Unstructured`, `Docling`, OCR, PDF layout parsing).
- [ ] **API Resilience:** Implement idempotency, exponential backoff, rate-limit handling, webhook verification, and cursor-based pagination.
- [ ] **Software Hygiene:** Enforce automated testing (`pytest`, `Playwright`), linting, structured logging, and Git CI/CD workflows (`GitHub Actions`).

### Phase 2: Cloud Platform, Security & Enterprise Deployment Expertise
*Goal: Deploy, secure, and debug workloads inside strict enterprise cloud and hybrid networks.*

- [ ] **Containers & Kubernetes:** Author multi-stage `Dockerfiles` and deploy/troubleshoot workloads on `Kubernetes` (`Helm`, `kubectl`, ingress controllers, pod resource limits, network policies).
- [ ] **Cloud Networking & IAM:** Configure VPCs, subnets, AWS `PrivateLink` / GCP `Private Service Connect`, IAM roles, and secrets managers (`AWS Secrets Manager`, `HashiCorp Vault`).
- [ ] **Identity & Access Control:** Integrate enterprise SSO (`OIDC`, `OAuth 2.0`, `SAML`) and enforce document/row-level authorization (`RBAC` / `ABAC` / `OpenFGA`).
- [ ] **Infrastructure as Code (IaC):** Provision reproducible customer environments using `Terraform` or `Pulumi`.
- [ ] **Deep Observability:** Instrument distributed traces and metrics via `OpenTelemetry`, `Prometheus`, `Grafana`, or `Datadog` to diagnose latency bottlenecks fast.

### Phase 3: Production AI, RAG & Agentic Systems (AI-RAN Solutions)
*Goal: Architect reliable, measurable, and cost-efficient AI workflows that survive enterprise scrutiny.*

- [ ] **Hybrid Retrieval & Indexing:** Design production RAG combining dense vector search, sparse lexical search (`BM25`), metadata filtering, and cross-encoder reranking.
- [ ] **Agentic Orchestration & Tool Use:** Build stateful, bounded agent workflows (`LangGraph` or custom state machines) with strict schema validation (`JSON Schema` / structured outputs) and human-in-the-loop approval gates.
- [ ] **Automated Evaluation (Evals):** Implement deterministic assertions, retrieval metrics (`Recall@K`, `MRR`), and calibrated LLM-as-a-judge pipelines (`Braintrust`, `Arize Phoenix`, `Ragas`) integrated into CI.
- [ ] **Guardrails & Safety:** Deploy input/output guardrails for PII masking (`Presidio`), prompt-injection defense, hallucination/grounding checks, and semantic caching.
- [ ] **Inference Optimization:** Manage model routing, fallback providers, context window budgeting, batch processing, and TTFT (Time-to-First-Token) latency targets.

### Phase 4: Expert / Staff FDE (Productization & Field Strategy)
*Goal: Lead flagship accounts, rescue high-risk deployments, and multiply engineering leverage across the company.*

- [ ] **Account Rescue & Executive Alignment:** Step into stalled or high-stakes enterprise deployments, re-scope technical bottlenecks, and align C-level sponsors around measurable milestones.
- [ ] **Platform Productization:** Abstract custom customer solutions into reusable internal accelerators, reference architectures, or core platform features.
- [ ] **Architectural Governance:** Author Architecture Decision Records (ADRs), lead cross-customer design reviews, and define security/eval standards for the FDE org.
- [ ] **Force Multiplication:** Mentor mid/senior FDEs, run technical discovery workshops, and build internal tooling that cuts new customer onboarding time in half.

---

## 6. Domain-Specific Tech Stack & Tooling

| Layer | Recommended Tools & Technologies |
| :--- | :--- |
| **Backend & Orchestration** | Python (`FastAPI`, `Pydantic`), TypeScript (`Node.js`), `LangGraph`, `Temporal` (durable execution) |
| **Frontend & Operator UI** | `React`, `Next.js`, `Tailwind CSS`, `Vercel AI SDK`, `Streamlit` (rapid PoCs) |
| **Data Warehouses & Lakehouses** | `Snowflake`, `Databricks`, `BigQuery`, `PostgreSQL` (`pgvector`), `DuckDB`, `dbt` |
| **Search & Vector Stores** | `Qdrant`, `Pinecone`, `Weaviate`, `Elasticsearch` / `OpenSearch` (hybrid BM25 + vector) |
| **AI Observability & Evals** | `Langfuse`, `Arize Phoenix`, `Braintrust`, `OpenTelemetry`, `Ragas` |
| **Infrastructure & Security** | `Docker`, `Kubernetes`, `Helm`, `Terraform`, `AWS` / `GCP` / `Azure`, `Vault`, `Okta` (`OIDC`/`SAML`) |

---

## 7. Engineering Leveling & Hiring Rubric

Use this matrix to evaluate candidates during interviews or calibrate internal FDE promotions:

| Competency | Mid-Level FDE (L4) | Senior FDE (L5) | Staff / Expert FDE (L6+) |
| :--- | :--- | :--- | :--- |
| **Technical Execution** | Builds reliable pipelines and features with clear guidance; debugs standard cloud/API issues. | Owns end-to-end architecture for a customer deployment; masters Kubernetes, data modeling, and AI evals. | Solves novel, ambiguous distributed/AI problems under extreme enterprise constraints; sets technical standards. |
| **Customer & Discovery** | Translates well-defined user stories into working code; communicates clearly in status updates. | Leads technical discovery with customer SMEs; pushes back on scope creep; runs effective weekly demos. | Trusted advisor to customer CTOs/VPs; uncovers unstated business pain and shapes multi-year technical strategy. |
| **Product Leverage** | Documents bugs and feature requests clearly for core engineering teams. | Contributes reusable templates, connectors, and PRs back to shared FDE/product repositories. | Drives core product roadmap changes via RFCs; turns bespoke field wins into scalable platform primitives. |
| **Autonomy & Scope** | Executes individual workstreams reliably within a larger engagement team. | Leads technical delivery for 1–2 complex enterprise accounts independently. | Leads flagship/strategic accounts or oversees technical architecture across a portfolio of deployments. |

---

## 8. Key Metrics & Impact Measurement

| Metric | Definition | Target Benchmark |
| :--- | :--- | :--- |
| **Time-to-First-Value (TTFV)** | Days from engagement kickoff to first live workflow processing real customer data. | `< 14–21 days` |
| **Eval Pass Rate & Grounding** | Percentage of golden dataset test cases passing accuracy, citation, and safety thresholds. | `> 90–95%` (domain-dependent) |
| **Operator Adoption (WAU/DAU)** | Active usage by target frontline operators/analysts 30 days post-launch. | `> 70%` of target user cohort |
| **Handoff & Durability** | Percentage of deployments transitioned to steady-state support without recurring FDE firefighting. | `> 90%` within 1 quarter post-launch |
| **Upstream Product Leverage** | Reusable connectors, SDKs, or core platform features shipped originating from field work. | `1–2+` major contributions per half |

---

## 9. Starter Customer Deployment Repository Template

Standardizing customer repositories ensures any FDE can jump into an account, understand architectural trade-offs, run automated evaluations, and hand off clean code to customer teams.

### 9.1 Recommended Directory Structure

```text
customer-deployment-template/
├── .github/
│   └── workflows/
│       ├── ci-tests.yml              # Unit, integration & linting checks
│       └── eval-gate.yml             # Blocks merges if golden dataset eval score regresses
├── docs/
│   ├── adr/
│   │   └── ADR-001-retrieval-and-acl.md
│   ├── architecture.md               # System diagram, data flows & network boundaries
│   └── runbook.md                    # On-call triage, rollback steps & escalation contacts
├── infra/
│   ├── terraform/                    # Customer VPC, IAM roles, KMS & PrivateLink modules
│   └── helm/                         # Kubernetes deployment values & HPA configs
├── pipelines/
│   ├── ingestion/                    # Connectors (Snowflake, SharePoint, S3) & OCR parsers
│   └── indexing/                     # Chunking, metadata enrichment & hybrid vector sync
├── app/
│   ├── api/                          # FastAPI backend, agent graphs & tool definitions
│   └── ui/                           # Next.js operator dashboard with citation viewer & HITL
├── evals/
│   ├── datasets/
│   │   └── golden_v1.jsonl           # SME-verified inputs, expected citations & ground truth
│   ├── metrics.py                    # Deterministic & LLM-as-a-judge scorers
│   └── run_eval.py                   # CI/CD evaluation runner with threshold enforcement
├── .env.example
├── docker-compose.yml                # Local dev stack (Postgres+pgvector, Redis, API)
└── README.md                         # Quickstart, MVD scope & stakeholder directory
```

### 9.2 Architecture Decision Record (`ADR-001.md`) Template

```markdown
# ADR-001: Hybrid Retrieval & Document-Level ACL Enforcement

- **Status:** Accepted
- **Date:** YYYY-MM-DD
- **Authors:** @fde-lead, @customer-security-architect
- **Account / Workstream:** Enterprise Knowledge Assistant (Phase 1 MVD)

## Context
Customer needs frontline support analysts to query 1.2M internal PDFs and Confluence pages.
Strict compliance rules require users to only retrieve chunks from documents they are authorized
to view in Okta/SharePoint. Latency budget is < 2.5s P95.

## Decision
1. Use **Hybrid Search (Dense Embeddings + BM25)** via Qdrant/OpenSearch to handle exact product SKU codes alongside natural language queries.
2. Sync **Okta Group IDs** onto every document chunk at ingestion time (`allowed_principals: list[str]`) and enforce pre-filtering at the vector DB query layer rather than post-filtering in Python.
3. Run a cross-encoder reranker on top-25 candidates down to top-5 chunks before LLM synthesis.

## Consequences
- **Positive:** Zero risk of unauthorized data leakage in context windows; SKU lookup recall improved from 64% to 94%.
- **Negative / Trade-offs:** Permission changes in Okta take up to 15 minutes to propagate via incremental webhook sync.
- **Mitigation:** Added real-time ACL verification check on final cited document IDs before rendering response.
```

### 9.3 Evaluation Harness (`evals/run_eval.py`) Boilerplate

```python
import json
import sys
from pathlib import Path
from dataclasses import dataclass

@dataclass
class EvalCase:
    id: str
    query: str
    expected_doc_ids: list[str]
    expected_answer_criteria: str

def load_golden_dataset(path: Path) -> list[EvalCase]:
    cases = []
    with path.open("r", encoding="utf-8") as f:
        for line in f:
            row = json.loads(line)
            cases.append(EvalCase(**row))
    return cases

def compute_retrieval_recall(retrieved_ids: list[str], expected_ids: list[str]) -> float:
    if not expected_ids:
        return 1.0
    hits = len(set(retrieved_ids) & set(expected_ids))
    return hits / len(expected_ids)

def run_pipeline_stub(query: str) -> dict:
    # Replace with actual FDE retrieval + agent orchestration call
    return {
        "retrieved_doc_ids": ["doc_101", "doc_204"],
        "answer": "Grounded response with citations [doc_101].",
        "groundedness_score": 0.95,
    }

def main(dataset_path: str = "evals/datasets/golden_v1.jsonl", min_pass_rate: float = 0.90) -> None:
    cases = load_golden_dataset(Path(dataset_path))
    passed = 0

    for case in cases:
        output = run_pipeline_stub(case.query)
        recall = compute_retrieval_recall(output["retrieved_doc_ids"], case.expected_doc_ids)
        is_grounded = output["groundedness_score"] >= 0.85

        if recall >= 0.80 and is_grounded:
            passed += 1
        else:
            print(f"[FAIL] Case {case.id}: recall={recall:.2f}, grounded={output['groundedness_score']:.2f}")

    pass_rate = passed / len(cases) if cases else 0.0
    print(f"
Eval Summary: {passed}/{len(cases)} passed ({pass_rate:.1%}) | Threshold: {min_pass_rate:.1%}")

    if pass_rate < min_pass_rate:
        sys.exit(1)

if __name__ == "__main__":
    main()
```

---

### The FDE Engagement Lifecycle with Client or Customer

Almost every FDE engagement follows the same path. This roadmap is ordered to match it.

| Phase | What the FDE does | Steps in this roadmap |
| --- | --- | --- |
| Problem Discover | Understand the customer problem, define what success looks like | Step 0 |
| Learn the AI toolbox | Know what AI can and cannot do, and why | Step 1, Step 2, Step 3 |
| Prototype | Build a working demo on the customer's data in days, not months (Shorter response window) | Step 4, Step 5, Step 6, Step 7 |
| Prove value | Measure quality with evals, show the numbers | Step 8 |
| Harden | Make it safe, secure, fast, and affordable | Step 9, Step 10, Step 11 |
| Deploy | Design the full system and choose target profile, where it runs | Step 12 |
| Ship a real usecase | See every idea come together in one production system | Step 13 |

### How to Use This Below Roadmap in steps?

This FDE roadmap is designed so that anyone can follow it in the given order, even without any prior background in AI.

- Follow the steps in order. Each step builds on top of the previous one.
- Inside each step, read the blogs in the given order. Every blog explains one concept in simple words with examples.
- Wherever we have a video for the same topic, it is listed right below the blog. Read the blog, then watch the video, or the other way around.
- After every step, ask yourself: "If a customer asked me about this tomorrow, could I be able to explain it and make a decision?" If yes, move on.
- Every blog is free to read and is written for beginners. No jargon. No assumptions.

### Step 0: Must Know

Here, before jumping into the full details, we must know the six areas that come up 
in every *AI Powered Product Engineering* conversation:

- LLMs
- RAG
- MCP
- Agent Ops
- Fine-tuning
- Quantization

Learn about all six in one video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

As a FDE, the above mentioned areas will come up in our very first customer meeting/synch. 
Customers will ask: 
- "Should we use RAG or fine-tuning?",
- "Can an agent do this for us?",
- "Can we run the model on our own servers?".

Now, we visualize the larger view and prerequisites before start work as FDE.

In the next steps, we will learn each of these in depth, one concept at a time, 
so that we can answer these questions with confidence to customer/client.

### Step 1: AI and Machine Learning Essential Materials

Here, we will learn the Machine Learning basics that every FDE must know to talk to data teams, 
understand customer data, and measure whether a model is good or bad. We will keep it practical and focused.

- [What is Machine Learning?](https://outcomeschool.com/blog/machine-learning)
- [Supervised vs Unsupervised Learning](https://outcomeschool.com/blog/supervised-vs-unsupervised-learning)
- [What is Feature Engineering in Machine Learning?](https://outcomeschool.com/blog/feature-engineering)
- [Feature Engineering in Machine Learning](https://www.youtube.com/watch?v=QLlywrWuXag) (Video)
- [What is One-hot Encoding in Machine Learning?](https://outcomeschool.com/blog/one-hot-encoding)
- [One-hot Encoding in Machine Learning](https://www.youtube.com/watch?v=6AmedU5i9go) (Video)
- [Why do we split data into train, validation, and test sets?](https://outcomeschool.com/blog/train-validation-test-split)
- [How does the Bias-Variance Tradeoff work?](https://outcomeschool.com/blog/bias-variance-tradeoff)
- [What are Epoch, Batch, Batch Size, and Iteration in Machine Learning?](https://outcomeschool.com/blog/epoch-batch-and-iteration)
- [Epoch, Batch, Batch Size, Iteration](https://www.youtube.com/watch?v=NFLlXE-6vno) (Video)
- [How does a confusion matrix work?](https://outcomeschool.com/blog/confusion-matrix)
- [Precision vs Recall](https://outcomeschool.com/blog/precision-vs-recall)
- [What is a Neural Network and How Does It Work?](https://outcomeschool.com/blog/neural-network)
- [What are Activation Functions in Neural Networks? Sigmoid, Tanh, ReLU, and Softmax Explained](https://outcomeschool.com/blog/activation-functions)
- [What is the Softmax Function and How Does It Work?](https://outcomeschool.com/blog/softmax-function)
- [Softmax Activation Function in Machine Learning](https://www.youtube.com/watch?v=2Zx6x01WwWM) (Video)
- [What are Logits in Machine Learning?](https://outcomeschool.com/blog/logits-in-machine-learning)
- [How Does Gradient Descent Work?](https://outcomeschool.com/blog/math-behind-gradient-descent)
- [What is Reinforcement Learning?](https://outcomeschool.com/blog/reinforcement-learning)

### Step 2: How LLMs Work

Here, we will learn how an LLM works from the inside, how it generates text, and 
where it fails. An FDE must be able to explain to a customer why the model hallucinated, 
why it forgot something in a long document, and why responses take time.

- [What is Generative AI?](https://outcomeschool.com/blog/what-is-generative-ai)
- [How does an LLM work?](https://outcomeschool.com/blog/large-language-model-llm)
- [What are Autoregressive Models?](https://outcomeschool.com/blog/autoregressive-models)
- [How does Pretraining work?](https://outcomeschool.com/blog/llm-pretraining)
- [Tokenization in LLMs](https://outcomeschool.com/blog/tokenization-in-llms)
- [Tokenization in Large Language Models (LLMs)](https://www.youtube.com/watch?v=sK2s9I84EVI) (Video)
- [What is Byte Pair Encoding (BPE) in LLMs?](https://outcomeschool.com/blog/bpe-in-llms)
- [What are Embeddings?](https://outcomeschool.com/blog/what-are-embeddings)
- [Embeddings in Machine Learning](https://www.youtube.com/watch?v=LedXW6xl21s) (Video)
- [Embeddings vs Vectors](https://outcomeschool.com/blog/embeddings-vs-vectors)
- [How does Cosine Similarity work?](https://outcomeschool.com/blog/cosine-similarity)
- [How Does the Transformer Architecture Work?](https://outcomeschool.com/blog/decoding-transformer-architecture)
- [What is Self Attention in Transformers?](https://outcomeschool.com/blog/self-attention-in-transformers)
- [Evolution of LLM Architecture](https://outcomeschool.com/blog/evolution-of-llm-architecture)
- [How do Greedy Decoding and Beam Search differ?](https://outcomeschool.com/blog/greedy-decoding-vs-beam-search)
- [How does Temperature control LLM output?](https://outcomeschool.com/blog/how-does-temperature-control-llm-output)
- [How do Top-k and Top-p Sampling work?](https://outcomeschool.com/blog/how-do-top-k-and-top-p-sampling-work)
- [Stop Tokens in LLMs](https://outcomeschool.com/blog/stop-tokens-in-llms)
- [What are Log Probabilities (Logprobs) in LLMs?](https://outcomeschool.com/blog/logprobs-in-llms)
- [How does Token Streaming work?](https://outcomeschool.com/blog/how-does-token-streaming-work)
- [How does the Context Window work?](https://outcomeschool.com/blog/context-window)
- [Why is the context window limited in LLMs?](https://www.youtube.com/watch?v=CGIhxIaOg3M) (Video)
- [What is the Lost in the Middle Problem in LLMs?](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms)
- [Why Do LLMs Hallucinate? The Token-Level Explanation](https://outcomeschool.com/blog/why-do-llms-hallucinate-the-token-level-explanation)

### Step 3: Choosing the Right Model for the Customer

Here, we will learn that there is no single best model. The right choice depends on the customer's task, budget, latency needs, and where their data is allowed to go. We will learn the types of models and how to pick between them.

- [What are Small Language Models (SLMs)?](https://outcomeschool.com/blog/small-language-models-slms)
- [What are Large Reasoning Models (LRMs)?](https://outcomeschool.com/blog/large-reasoning-models)
- [What is Test-Time Compute? How LLMs Think Longer to Get Better Answers](https://outcomeschool.com/blog/test-time-compute)
- [What is Mixture of Experts (MoE)?](https://outcomeschool.com/blog/mixture-of-experts)
- [What is Multimodal AI?](https://outcomeschool.com/blog/multimodal-ai)
- [How does CLIP work? Connecting Images and Text](https://outcomeschool.com/blog/contrastive-language-image-pretraining-clip)
- [How does a Vision-Language Model (VLM) work?](https://outcomeschool.com/blog/vision-language-model-vlm)
- [What is LLM Routing? How to Send Each Query to the Right LLM](https://outcomeschool.com/blog/llm-routing)

### Step 4: Prompt Engineering and Context Engineering

Here, we will learn the fastest and cheapest way to improve results for a customer: giving the model better instructions and better context. In most FDE engagements, this is where the first big win comes from.

- [How does Prompt Engineering work?](https://outcomeschool.com/blog/prompt-engineering)
- [How does the System Prompt work?](https://outcomeschool.com/blog/system-prompt)
- [How does In-Context Learning work?](https://outcomeschool.com/blog/in-context-learning)
- [How does Chain-of-Thought (CoT) Prompting work?](https://outcomeschool.com/blog/how-does-chain-of-thought-prompting-work)
- [How does Self-Consistency Prompting work?](https://outcomeschool.com/blog/self-consistency-prompting)
- [How does Prompt Chaining work?](https://outcomeschool.com/blog/how-does-prompt-chaining-work)
- [How does Tree of Thoughts work?](https://outcomeschool.com/blog/how-does-tree-of-thoughts-work)
- [What is Context Engineering?](https://outcomeschool.com/blog/context-engineering)
- [Prompt Engineering vs Context Engineering](https://outcomeschool.com/blog/prompt-engineering-vs-context-engineering)
- [How does Context Compaction work?](https://outcomeschool.com/blog/how-does-context-compaction-work)
- [How does Prompt Caching work?](https://outcomeschool.com/blog/how-does-prompt-caching-work)

### Step 5: RAG on Customer Data

Here, we will learn how to make an LLM answer questions from the customer's own documents, 
tickets, wikis, and databases. RAG is the most common thing an FDE builds, so we will go 
from the basics of vector search all the way to advanced retrieval.

If you want a quick introduction to RAG before starting, watch: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

- [How does RAG work?](https://outcomeschool.com/blog/retrieval-augmented-generation-rag)
- [How does an embedding model work?](https://outcomeschool.com/blog/embedding-model)
- [How does a Vector Database work?](https://outcomeschool.com/blog/how-does-a-vector-database-work)
- [Vector Database vs Relational Database](https://outcomeschool.com/blog/vector-database-vs-relational-database)
- [How does Approximate Nearest Neighbor (ANN) Search work?](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work)
- [How does HNSW work?](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw)
- [How does Semantic Search work?](https://outcomeschool.com/blog/how-does-semantic-search-work)
- [How does an Inverted Index work?](https://outcomeschool.com/blog/inverted-index)
- [How does BM25 work?](https://outcomeschool.com/blog/bm25)
- [How do sparse and dense embeddings differ?](https://outcomeschool.com/blog/sparse-vs-dense-embeddings)
- [How does Hybrid Search work?](https://outcomeschool.com/blog/how-does-hybrid-search-work)
- [How does a Reranker work?](https://outcomeschool.com/blog/how-does-a-reranker-work)
- [How does OCR with Deep Learning work?](https://outcomeschool.com/blog/optical-character-recognition-ocr)
- [How to Chunk Documents for RAG? Chunking Strategies Explained](https://outcomeschool.com/blog/chunking-strategies-for-rag)
- [How does Contextual Retrieval work?](https://outcomeschool.com/blog/how-does-contextual-retrieval-work)
- [How does HyDE work in RAG?](https://outcomeschool.com/blog/how-does-hyde-work)
- [How do Query Rewriting and Multi-Query Retrieval work?](https://outcomeschool.com/blog/how-do-query-rewriting-and-multi-query-retrieval-work)
- [What is ColBERT? Late Interaction Retrieval Explained](https://outcomeschool.com/blog/decoding-colbert)
- [How do Image Embeddings work?](https://outcomeschool.com/blog/how-do-image-embeddings-work)
- [How does an Embedding Cache work?](https://outcomeschool.com/blog/how-does-an-embedding-cache-work)
- [How does Semantic Caching work?](https://outcomeschool.com/blog/how-does-semantic-caching-work)
- [What is Agentic RAG?](https://outcomeschool.com/blog/agentic-rag)
- [Agentic RAG Explained](https://www.youtube.com/watch?v=6nSegpuWJVw) (Video)
- [What is GraphRAG? How Knowledge Graphs Improve RAG](https://outcomeschool.com/blog/graphrag)
- [What is Vectorless RAG? RAG Without Embeddings or a Vector Database](https://outcomeschool.com/blog/vectorless-rag)
- [How does Text-to-SQL work with LLMs?](https://outcomeschool.com/blog/text-to-sql)

### Step 6: AI Agents and Tool Integration

Here, we will learn how an LLM goes from answering questions to actually doing work inside the customer's systems: 
calling their APIs, reading their tools, and completing multi-step tasks. We will start with a single agent and move 
to systems where many agents work together.

- [What is an AI Agent? How It Works](https://outcomeschool.com/blog/ai-agent)
- [What is Agentic AI? Agentic AI vs Generative AI Explained](https://outcomeschool.com/blog/agentic-ai-vs-generative-ai)
- [LLM vs AI Agent](https://outcomeschool.com/blog/llm-vs-ai-agent)
- [AI Agent vs Chatbot](https://outcomeschool.com/blog/ai-agent-vs-chatbot)
- [AI Agent vs Agentic AI](https://outcomeschool.com/blog/ai-agent-vs-agentic-ai)
- [How does Function Calling work in LLMs?](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms)
- [How does Constrained Decoding work?](https://outcomeschool.com/blog/constrained-decoding)
- [What is an AI Agent Loop?](https://outcomeschool.com/blog/ai-agent-loop)
- [What is a ReAct Agent?](https://outcomeschool.com/blog/react-agent)
- [What is a Plan-and-Execute Agent?](https://outcomeschool.com/blog/plan-and-execute-agent)
- [What is a Reflection Agent?](https://outcomeschool.com/blog/reflection-agent)
- [How do Human-in-the-Loop agents work?](https://outcomeschool.com/blog/human-in-the-loop-agents)
- [How does AI Agent Memory work?](https://outcomeschool.com/blog/ai-agent-memory)
- [How does ChatGPT remember you?](https://outcomeschool.com/blog/how-does-chatgpt-remember-you)
- [What is MCP (Model Context Protocol)?](https://outcomeschool.com/blog/what-is-mcp-model-context-protocol)
- [MCP vs API](https://outcomeschool.com/blog/mcp-vs-api)
- [What are Agent Skills?](https://outcomeschool.com/blog/what-are-agent-skills)
- [What is OKF (Open Knowledge Format)?](https://outcomeschool.com/blog/what-is-okf-open-knowledge-format)
- [What are Multi-Agent Systems?](https://outcomeschool.com/blog/multi-agent-systems)
- [What are AI SubAgents?](https://outcomeschool.com/blog/ai-subagents)
- [How AI Agents Communicate](https://outcomeschool.com/blog/how-ai-agents-communicate)
- [How does the Agent-to-Agent (A2A) Protocol work?](https://outcomeschool.com/blog/agent-to-agent-protocol-a2a)
- [What is AI Orchestration?](https://outcomeschool.com/blog/ai-orchestration)
- [How do Computer-Use Agents work?](https://outcomeschool.com/blog/how-do-computer-use-agents-work)
- [How do Browser Agents work?](https://outcomeschool.com/blog/how-do-browser-agents-work)
- [How does a deep research agent work?](https://outcomeschool.com/blog/deep-research-agent)

### Step 7: Agentic Engineering and Building Fast with Coding Agents

Here, we will learn the engineering practices for building reliable agents, the frameworks we will meet at 
customer sites, and how coding agents work. FDEs are expected to ship a working prototype in days, and coding 
agents are a big part of how that happens.

- [What is Harness Engineering?](https://outcomeschool.com/blog/harness-engineering-in-ai)
- [What is Loop Engineering?](https://outcomeschool.com/blog/what-is-loop-engineering)
- [What is Graph Engineering?](https://outcomeschool.com/blog/what-is-graph-engineering)
- [How does LangChain work?](https://outcomeschool.com/blog/how-does-langchain-work)
- [How does LangGraph work?](https://outcomeschool.com/blog/how-does-langgraph-work)
- [LangChain vs LangGraph vs LangSmith](https://outcomeschool.com/blog/langchain-vs-langgraph-vs-langsmith)
- [How does Claude Code work?](https://outcomeschool.com/blog/how-does-claude-code-work)
- [How does Cursor work?](https://outcomeschool.com/blog/how-does-cursor-work)

### Step 8: Evaluation and Observability: Proving Value to the Customer

Here, we will learn how to measure whether our system is actually doing a good job, and how to see what 
it is doing in production. For an FDE, evals are not optional. They are how we prove value, catch regressions, 
and get the customer to sign off on going live.

- [What is LLM Evaluation? Metrics, Benchmarks, and Methods Explained](https://outcomeschool.com/blog/llm-evaluation)
- [What is LLM as a Judge?](https://outcomeschool.com/blog/llm-as-a-judge)
- [How do you evaluate a RAG system?](https://outcomeschool.com/blog/rag-evaluation)
- [How to Evaluate AI Agents? Metrics, Methods, and Best Practices](https://outcomeschool.com/blog/ai-agent-evaluation)
- [What is AI Agent Observability? Traces, Spans, and Metrics Explained](https://outcomeschool.com/blog/ai-agent-observability)
- [How do data drift and concept drift differ?](https://outcomeschool.com/blog/data-drift-vs-concept-drift)

### Step 9: AI Safety, Security, and Trust

Here, we will learn how to keep an AI system safe inside a customer's environment. 
Enterprise customers care deeply about this: what the model is allowed to say, what 
it is allowed to do, and how attackers might try to break it.

- [How do LLM Guardrails work?](https://outcomeschool.com/blog/how-do-llm-guardrails-work)
- [What is Prompt Injection in LLMs and How Do We Defend Against It?](https://outcomeschool.com/blog/prompt-injection-in-llms)
- [What is jailbreaking in LLMs?](https://outcomeschool.com/blog/jailbreaking-in-llms)
- [How do we secure AI Agents? Tool Poisoning, Sandboxing, and Least Privilege Explained](https://outcomeschool.com/blog/ai-agent-security)
- [What is data poisoning in AI?](https://outcomeschool.com/blog/data-poisoning)
- [How does LLM Watermarking work?](https://outcomeschool.com/blog/how-does-llm-watermarking-work)

### Step 10: Latency and Cost in Production

Here, we will learn how to make LLMs faster and cheaper to run. A demo that takes 10 seconds 
per answer or costs too much per user will never reach production. We will learn what happens during 
inference, the techniques that speed it up, and the serving engines a customer may run on their own servers.

- [LLM Inference Optimization](https://outcomeschool.com/blog/llm-inference-optimization)
- [LLM Inference Optimization](https://www.youtube.com/watch?v=jV2sCj4lHYk) (Video)
- [Prefill vs Decode: LLM Inference Optimization](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization)
- [The First-Token Latency Problem in LLMs](https://www.youtube.com/watch?v=XD8DD4cEHu0) (Video)
- [How does an LLM use GPU memory?](https://outcomeschool.com/blog/llm-gpu-memory)
- [What is KV Cache in LLMs?](https://outcomeschool.com/blog/kv-cache-in-llms)
- [What is Paged Attention in LLMs?](https://outcomeschool.com/blog/paged-attention-in-llms)
- [What is Continuous Batching in LLMs?](https://outcomeschool.com/blog/continuous-batching-in-llms)
- [What is Speculative Decoding?](https://outcomeschool.com/blog/speculative-decoding)
- [What is Prefill-Decode Disaggregation in LLM Inference?](https://outcomeschool.com/blog/prefill-decode-disaggregation)
- [How does Model Quantization work?](https://outcomeschool.com/blog/how-does-model-quantization-work)
- [How does GGUF work?](https://outcomeschool.com/blog/how-does-gguf-work)
- [How does llama.cpp run LLMs on everyday hardware?](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware)
- [How does Ollama work?](https://outcomeschool.com/blog/how-does-ollama-work)
- [How does vLLM work?](https://outcomeschool.com/blog/how-does-vllm-work)
- [How does SGLang work?](https://outcomeschool.com/blog/how-does-sglang-work)
- [How does TensorRT-LLM work?](https://outcomeschool.com/blog/how-does-tensorrt-llm-work)

### Step 11: Fine-Tuning and Customizing Models

Here, we will learn what to do when prompting and RAG are not enough: when the customer needs 
a specific style, format, or domain behavior, or wants a smaller and cheaper model that matches a bigger 
one. An FDE must know when fine-tuning is the right call and when it is not.

- [How does Fine-Tuning work?](https://outcomeschool.com/blog/how-does-fine-tuning-work)
- [RAG vs Fine-Tuning](https://outcomeschool.com/blog/rag-vs-fine-tuning)
- [How does Instruction Tuning work?](https://outcomeschool.com/blog/instruction-tuning)
- [What is LoRA (Low-Rank Adaptation)?](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms)
- [How does QLoRA fine-tune on one GPU?](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora)
- [How does Prefix Tuning work?](https://outcomeschool.com/blog/how-does-prefix-tuning-work)
- [How does Knowledge Distillation work?](https://outcomeschool.com/blog/how-does-knowledge-distillation-work)
- [How does Synthetic Data train LLMs?](https://outcomeschool.com/blog/synthetic-data-for-llms)
- [What is Continual Learning in LLMs? Solving Catastrophic Forgetting](https://outcomeschool.com/blog/continual-learning-in-llms)
- [What is RLHF? Reinforcement Learning from Human Feedback Explained](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf)
- [What is Direct Preference Optimization (DPO)?](https://outcomeschool.com/blog/direct-preference-optimization-dpo)

### Step 12: AI System Design and Infrastructure

Here, we will learn how to design a complete AI system end to end and where to run it. 
An FDE must be able to sit with the customer's architects, draw the full system on a whiteboard, 
and advise on where it should run: in the cloud, on their own GPUs, or on the device.

Learn AI System Design step by step: [AI System Design](https://github.com/amitshekhariitbhu/ai-system-design)

- [How does Model Serving work?](https://outcomeschool.com/blog/model-serving)
- [How does an LLM Gateway work?](https://outcomeschool.com/blog/llm-gateway)
- [How does a GPU work for Deep Learning?](https://outcomeschool.com/blog/how-does-a-gpu-work-for-deep-learning)
- [How do CUDA Kernels work?](https://outcomeschool.com/blog/how-do-cuda-kernels-work)
- [How does a Google TPU work?](https://outcomeschool.com/blog/how-does-a-google-tpu-work)
- [How does an LPU work?](https://outcomeschool.com/blog/how-does-an-lpu-work)
- [How does an NPU work?](https://outcomeschool.com/blog/neural-processing-unit-npu)
- [Cloud vs On-device Model Deployment](https://outcomeschool.com/blog/cloud-vs-on-device-model-deployment)
- [How does shadow deployment work?](https://outcomeschool.com/blog/shadow-deployment)
- [How do LLMOps and MLOps differ?](https://outcomeschool.com/blog/llmops-vs-mlops)

### Step 13: Customer Use Case: Real-Time Voice AI Agent

Here, we will see everything come together in one of the most requested customer deployments: 
a real-time voice AI agent for customer support, sales, or scheduling. It touches models, agents, tools, 
latency, streaming, and system design all at once, which makes it the perfect end-to-end FDE project.

- [Design a Real-Time Voice AI Agent](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent)
- [Cascaded vs Speech-to-Speech: How to choose the right voice agent architecture?](https://outcomeschool.com/blog/cascaded-vs-speech-to-speech)
- [How do half-duplex and full-duplex voice agents differ?](https://outcomeschool.com/blog/half-duplex-vs-full-duplex-voice-agents)
- [How do WebRTC and WebSocket differ for voice AI agents?](https://outcomeschool.com/blog/webrtc-vs-websocket-for-voice-ai)
- [What is turn-taking in a voice AI agent?](https://outcomeschool.com/blog/what-is-turn-taking-in-a-voice-ai-agent)
- [How does endpointing decide when the user has finished speaking?](https://outcomeschool.com/blog/endpointing-in-voice-agents)
- [How do silence-based and model-based turn detection differ?](https://outcomeschool.com/blog/silence-vs-model-based-turn-detection)
- [How does dynamic endpointing adapt to how fast a user talks?](https://outcomeschool.com/blog/dynamic-endpointing)
- [Why does a voice agent cut people off mid-sentence?](https://outcomeschool.com/blog/voice-agents-cutting-users-off)
- [How does a voice agent handle long pauses when the user is thinking?](https://outcomeschool.com/blog/long-pauses-in-voice-agents)
- [How does a voice agent know a phone number or email is not finished yet?](https://outcomeschool.com/blog/unfinished-input-in-voice-agents)
- [What is barge-in in a voice AI agent?](https://outcomeschool.com/blog/what-is-barge-in-in-a-voice-ai-agent)
- [How does a voice agent tell a real interruption from a cough or background noise?](https://outcomeschool.com/blog/interruption-vs-background-noise)
- [What are backchannels, and why should "mm-hmm" not stop the agent?](https://outcomeschool.com/blog/backchannels-in-voice-agents)
- [How does a voice agent stop speaking instantly when interrupted?](https://outcomeschool.com/blog/stopping-speech-on-interruption)
- [How does a voice agent truncate its memory to only what the user actually heard?](https://outcomeschool.com/blog/truncating-context-on-interruption)
- [How does a voice agent recover from a false interruption?](https://outcomeschool.com/blog/false-interruption-recovery)
- [How do you build a latency budget for a voice AI agent?](https://outcomeschool.com/blog/voice-agent-latency-budget)
- [How does the voice-to-voice latency of a voice agent get measured?](https://outcomeschool.com/blog/voice-to-voice-latency)
- [Why does the time-to-first-audio matter more than total response time?](https://outcomeschool.com/blog/time-to-first-audio)
- [How does sentence chunking feed LLM output into TTS faster?](https://outcomeschool.com/blog/sentence-chunking-for-tts)
- [How does a TTS model start speaking before the full sentence arrives?](https://outcomeschool.com/blog/streaming-tts)
- [How does speculative LLM generation start replying before the user finishes?](https://outcomeschool.com/blog/speculative-generation-in-voice-agents)
- [How do filler phrases hide latency in a voice agent?](https://outcomeschool.com/blog/filler-phrases-in-voice-agents)
- [How does a voice agent hide the delay of a slow tool call?](https://outcomeschool.com/blog/slow-tool-calls-in-voice-agents)
- [How do you write a system prompt for a voice agent, not a chat bot?](https://outcomeschool.com/blog/voice-agent-system-prompt)
- [How does function calling work in a voice AI agent?](https://outcomeschool.com/blog/function-calling-in-voice-agents)
- [How does a voice agent handle structured inputs like dates, numbers, and addresses?](https://outcomeschool.com/blog/structured-inputs-in-voice-agents)
- [How does a voice agent confirm and correct misheard information?](https://outcomeschool.com/blog/confirm-and-correct-in-voice-agents)
- [How does a voice agent manage conversation state across a long call?](https://outcomeschool.com/blog/conversation-state-in-voice-agents)
- [How do multi-agent handoffs work in a voice AI system?](https://outcomeschool.com/blog/multi-agent-handoffs-in-voice-ai)
- [How does a voice agent decide when to end the call?](https://outcomeschool.com/blog/call-ending-in-voice-agents)
- [How do pronunciation dictionaries fix how TTS says names and brands?](https://outcomeschool.com/blog/pronunciation-dictionaries-for-tts)
- [How does keyword boosting help ASR recognize domain words?](https://outcomeschool.com/blog/keyword-boosting-in-asr)
- [How does a voice agent handle accents and noisy environments?](https://outcomeschool.com/blog/accents-and-noise-in-voice-agents)
- [How does a voice agent detect and switch the user's language mid-call?](https://outcomeschool.com/blog/language-switching-in-voice-agents)
- [How does a voice AI agent answer a phone call?](https://outcomeschool.com/blog/phone-calls-in-voice-agents)
- [How do SIP and RTP carry a phone call to a voice agent?](https://outcomeschool.com/blog/sip-and-rtp)
- [How does DTMF keypad input work in a voice agent?](https://outcomeschool.com/blog/dtmf-in-voice-agents)
- [How does voicemail and answering machine detection work?](https://outcomeschool.com/blog/answering-machine-detection)
- [How does an outbound calling voice agent work?](https://outcomeschool.com/blog/outbound-calling-voice-agent)
- [How does a voice agent transfer a call to a human with context?](https://outcomeschool.com/blog/call-transfer-with-context)
- [How do you evaluate a voice AI agent?](https://outcomeschool.com/blog/voice-agent-evaluation)
- [How do simulated callers test a voice agent automatically?](https://outcomeschool.com/blog/simulated-caller-testing)
- [What metrics matter for a production voice agent?](https://outcomeschool.com/blog/voice-agent-metrics)
- [How do you debug a bad voice agent call with traces and recordings?](https://outcomeschool.com/blog/debugging-voice-agent-calls)
- [How do guardrails keep a voice agent safe on live calls?](https://outcomeschool.com/blog/voice-agent-guardrails)
- [How do you scale a voice AI agent to thousands of concurrent calls?](https://outcomeschool.com/blog/scaling-voice-agents)
- [What drives the cost per minute of a voice AI agent?](https://outcomeschool.com/blog/voice-agent-cost-per-minute)

## 10. FDE Technical Interview Loop & System Design Prompts

Evaluating FDEs requires testing **ambiguity navigation**, **pragmatic full-stack coding**, and **production architecture**—not abstract LeetCode puzzles.

### 10.1 Recommended 4-Stage Interview Loop

| Stage | Duration | Focus Area | Signal Evaluated |
| :--- | :--- | :--- | :--- |
| **1. Practical Coding & Data Wrangling** | 60 min | Ingesting messy JSON/CSV/API streams, handling rate limits/retries, and transforming data cleanly. | Code clarity, edge-case handling, pragmatic speed, and debugging fluency. |
| **2. Ambiguous System Design** | 60 min | Designing an end-to-end customer AI/data deployment under strict security, latency, and legacy constraints. | Discovery questioning, architectural trade-offs, security posture, and eval strategy. |
| **3. Live Debugging & Production Triage** | 45 min | Diagnosing a broken RAG/data pipeline (bad chunking, Kubernetes OOM, RBAC leak, or high latency). | Systematic root-cause analysis using logs, traces, and metrics. |
| **4. Customer Discovery & Product Sense** | 45 min | Roleplay with an "executive sponsor" + "skeptical operator"; scoping an MVD and identifying upstream product features. | Empathy, pushback on scope creep, communication clarity, and product leverage. |

### 10.2 System Design & Ambiguity Prompts as example

#### Prompt A: Regulated Healthcare / Financial Document Agent
> *"A global bank wants an AI assistant for 5,000 wealth advisors to query client portfolios (Snowflake), compliance policies (SharePoint), and call transcripts (S3). Advisors must never see data for clients outside their book of business. They want it live in 4 weeks. How do you scope Week 1 vs. Week 4, architect permissions, and prove to their InfoSec team that it won't hallucinate or leak data?"*
- **Strong Candidate Signals:** Asks clarifying questions before drawing boxes; proposes a narrow 1-workflow MVD; enforces document/row-level ACLs at the retrieval layer (not via prompt instructions); builds a golden eval set with compliance SMEs; addresses PII redaction, audit logging, and PrivateLink/VPC deployment.

#### Prompt B: Messy Industrial / Supply Chain Legacy Integration
> *"A manufacturing customer has inventory data trapped in an on-prem ERP with nightly CSV dumps, real-time shipment webhooks that frequently duplicate events, and operators currently making decisions in Excel. Design a resilient pipeline and operator workflow that gives them live exception alerts without requiring a 12-month ERP migration."*
- **Strong Candidate Signals:** Embraces pragmatic ingestion (idempotent webhook consumer with deduplication keys + scheduled CSV reconciliation); designs a thin, high-trust operator UI with human-in-the-loop override; plans a clean handover path for the customer's small IT team.

### 10.3 Candidate Evaluation Scorecard

Score candidates from **1 (Strong No)** to **4 (Strong Hire)** across four non-negotiable FDE dimensions:

- [ ] **Bias for Action & Pragmatism (1–4):** Can they ship a working, testable slice in days rather than over-engineering a 6-month platform?
- [ ] **Consultative Discovery (1–4):** Do they ask *"Why?"* and uncover real operator workflows before jumping into model/database selection?
- [ ] **Production & Security Rigor (1–4):** Do they naturally account for IAM/ACLs, observability, failure modes, and automated evaluations?
- [ ] **Communication & Executive Presence (1–4):** Can they explain complex technical trade-offs in plain business language without jargon?
