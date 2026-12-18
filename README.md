<h1 align="center">Forward Deployment Engineer (FDE)</h1>

<p align="center">
  <b>Who are forward-deployed engineers and their roles and contribution towards operations with AI solutions at customer location.</b>
</p>

# Forward Deployment Engineer (FDE) — AI & Enterprise Data Platform Playbook, Roadmap & Hiring Kit

> **Repository Guide:** An end-to-end engineering handbook, interactive career roadmap, leveling rubric, starter repository template, and technical interview guide for **Forward Deployment Engineers (FDEs)** specializing in **Enterprise AI, LLM Systems, and Modern Data Platforms**.</br>
> Author: Rajib Dash

[![Role: Forward Deployment Engineer](https://img.shields.io/badge/Role-Forward%20Deployment%20Engineer-blue.svg)](#1-role-overview)
[![Domain: AI & Data Platforms](https://img.shields.io/badge/Domain-AI%20%26%20Data%20Platforms-purple.svg)](#6-domain-specific-tech-stack--tooling)
[![Level: L4 to Staff/Principal](https://img.shields.io/badge/Level-Mid%20to%20Staff%20FDE-green.svg)](#5-career-progression--skill-roadmap-interactive-tracker)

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
| **Code & Ownership** | Owns end-to-end customer pipelines, evals, integrations, and custom UIs. | Owns multi-tenant core services, SDKs, and foundational infrastructure. | Builds lightweight demos, PoCs, and RFP responses; rarely owns prod. |
| **Data Reality** | Works directly with messy, real-world customer PII, ERPs, and documents. | Works with benchmark datasets, synthetic data, and platform telemetry. | Works with sanitized sample datasets during pre-sales trials. |
| **Feedback Loop** | Daily/weekly iteration directly alongside domain operators and CTOs. | Quarterly roadmap cycles driven by PMs and aggregate usage metrics. | Deal-cycle driven; hands off to post-sales engineering after signature. |
| **Primary Risk** | Building one-off "heroic" custom code that cannot be maintained or scaled. | Building features detached from real enterprise deployment bottlenecks. | Over-promising capabilities without accounting for messy data integration. |

---

## 3. Core Pillars of an Expert AI/Data FDE

1. **Data-First Pragmatism**
   - Recognizing that 80% of enterprise AI/analytics failures stem from bad data ingestion, broken permissions, or missing context—not model weights.
2. **Evaluation-Driven AI Engineering**
   - Refusing to rely on "vibe checks." Building automated golden datasets, deterministic guardrails, and LLM-as-a-judge pipelines before deploying to production.
3. **Zero-Trust & Regulated Environment Mastery**
   - Designing architectures that respect VPC peering, PrivateLink, customer-managed encryption keys (CMEK), RBAC/ABAC document-level permissions, and air-gapped/on-prem constraints.
4. **Rapid Full-Stack Prototyping**
   - Standing up functional operator workflows (React/Next.js or Python UIs) in days so domain experts can validate outputs and provide human-in-the-loop (HITL) feedback immediately.
5. **Product Leverage & Upstream Synthesis**
   - Turning repeated customer workarounds into generalized platform connectors, SDK primitives, or core product RFCs.

---

## 4. Engagement Lifecycle & Day-to-Day Execution

A typical high-impact FDE customer engagement follows a structured 4-stage loop:

1. **Week 1–2 | Embedded Discovery & Data Audit**
   - Shadow frontline operators to map actual decision workflows (not just what executives think happens).
   - Audit source systems (Snowflake, Databricks, SharePoint, SAP, Postgres) for schema quality, latency, and access controls.
   - Define a razor-sharp **Minimum Viable Deployment (MVD)** with agreed success metrics.
2. **Week 3–6 | Iterative Build & Eval Harness Setup**
   - Build ingestion pipelines, chunking/indexing strategies, and tool-calling workflows.
   - Create a 50–200 example golden evaluation dataset with customer subject matter experts (SMEs).
   - Ship weekly live demos to validate precision, recall, latency, and UI ergonomics.
3. **Week 7–10 | Security Hardening & Production Rollout**
   - Pass customer InfoSec review (pen-testing, IAM least privilege, PII redaction, audit trails).
   - Configure OpenTelemetry tracing, token/cost budgets, fallback routing, and alerting.
   - Launch to initial production cohort with human-in-the-loop verification.
4. **Week 11+ | Handover, Expansion & Upstream Contribution**
   - Train customer platform engineers, deliver runbooks, and transition steady-state operations.
   - Identify adjacent high-ROI use cases for account expansion and upstream reusable modules to core engineering.

---

## 5. Career Progression & Skill Roadmap (Interactive Tracker)

Use this checklist to track personal skill progression or structure an internal FDE enablement program.

### Phase 1: Core Software & Data Engineering Foundation
*Goal: Write clean, testable production software and manipulate complex enterprise datasets fluently.*

- [ ] **Production Python & TypeScript:** Master async programming (`asyncio`), strong typing (`Pydantic`, TypeScript strict mode), and API frameworks (`FastAPI`, `Node.js`).
- [ ] **Advanced SQL & Data Modeling:** Write performant analytical and transactional queries (CTEs, window functions, indexing, query plan analysis).
- [ ] **ETL/ELT & Unstructured Parsing:** Build resilient pipelines using `dbt`, `PySpark`, or `Polars`, plus document extraction (`Unstructured`, `Docling`, OCR, PDF layout parsing).
- [ ] **API Resilience:** Implement idempotency, exponential backoff, rate-limit handling, webhook verification, and cursor-based pagination.
- [ ] **Software Hygiene:** Enforce automated testing (`pytest`, `Playwright`), linting, structured logging, and Git CI/CD workflows (`GitHub Actions`).

### Phase 2: Cloud, Security & Enterprise Deployment Mastery
*Goal: Deploy, secure, and debug workloads inside strict enterprise cloud and hybrid networks.*

- [ ] **Containers & Kubernetes:** Author multi-stage `Dockerfiles` and deploy/troubleshoot workloads on `Kubernetes` (`Helm`, `kubectl`, ingress controllers, pod resource limits, network policies).
- [ ] **Cloud Networking & IAM:** Configure VPCs, subnets, AWS `PrivateLink` / GCP `Private Service Connect`, IAM roles, and secrets managers (`AWS Secrets Manager`, `HashiCorp Vault`).
- [ ] **Identity & Access Control:** Integrate enterprise SSO (`OIDC`, `OAuth 2.0`, `SAML`) and enforce document/row-level authorization (`RBAC` / `ABAC` / `OpenFGA`).
- [ ] **Infrastructure as Code (IaC):** Provision reproducible customer environments using `Terraform` or `Pulumi`.
- [ ] **Deep Observability:** Instrument distributed traces and metrics via `OpenTelemetry`, `Prometheus`, `Grafana`, or `Datadog` to diagnose latency bottlenecks fast.

### Phase 3: Production AI, RAG & Agentic Systems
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

## 10. FDE Technical Interview Loop & System Design Prompts

Evaluating FDEs requires testing **ambiguity navigation**, **pragmatic full-stack coding**, and **production architecture**—not abstract LeetCode puzzles.

### 10.1 Recommended 4-Stage Interview Loop

| Stage | Duration | Focus Area | Signal Evaluated |
| :--- | :--- | :--- | :--- |
| **1. Practical Coding & Data Wrangling** | 60 min | Ingesting messy JSON/CSV/API streams, handling rate limits/retries, and transforming data cleanly. | Code clarity, edge-case handling, pragmatic speed, and debugging fluency. |
| **2. Ambiguous System Design** | 60 min | Designing an end-to-end customer AI/data deployment under strict security, latency, and legacy constraints. | Discovery questioning, architectural trade-offs, security posture, and eval strategy. |
| **3. Live Debugging & Production Triage** | 45 min | Diagnosing a broken RAG/data pipeline (bad chunking, Kubernetes OOM, RBAC leak, or high latency). | Systematic root-cause analysis using logs, traces, and metrics. |
| **4. Customer Discovery & Product Sense** | 45 min | Roleplay with an "executive sponsor" + "skeptical operator"; scoping an MVD and identifying upstream product features. | Empathy, pushback on scope creep, communication clarity, and product leverage. |

### 10.2 System Design & Ambiguity Prompts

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
