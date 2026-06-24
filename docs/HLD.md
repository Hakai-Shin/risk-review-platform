# High-Level Design
## Risk Review Platform — AI-Assisted KYC/AML Compliance & Case Management

**Version**: 0.3
**Date**: June 2026
**Status**: Draft

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Functional Requirements](#2-functional-requirements)
3. [Non-Functional Requirements](#3-non-functional-requirements)
4. [Capacity Estimation](#4-capacity-estimation)
5. [High-Level Architecture](#5-high-level-architecture)
6. [Case Lifecycle State Machine](#6-case-lifecycle-state-machine)

---

## 1. Problem Statement

Financial institutions must verify customer identity, assess financial risk, and maintain auditable records of every compliance decision as mandated by KYC (Know Your Customer) and AML (Anti-Money Laundering) regulations. Manual review processes are slow, inconsistent, and unscalable:

- Analysts spend hours extracting data from unstructured documents
- Risk judgment varies by reviewer experience and cognitive load
- Audit trails are recorded inconsistently or not at all
- Manual capacity cannot grow proportionally with onboarding volume

The Risk Review Platform automates KYC/AML case intake, applies AI-generated risk scoring, and routes cases through a configurable multi-stage human review workflow — backed by a tamper-evident audit trail.

---

## 2. Functional Requirements

### Case Management
- **FR-1** — Accept new KYC/AML cases with subject identity metadata (individual or corporate entity)
- **FR-2** — Allow documents (passport, utility bill, bank statement, corporate filings, etc.) to be attached to a case via secure upload
- **FR-3** — Manage the full case lifecycle: submission → document collection → AI analysis → analyst review → decision
- **FR-4** — Allow analysts to claim cases from a work queue and submit decisions (approve / reject / escalate) with mandatory rationale
- **FR-5** — Allow senior analysts to review escalated cases independently from the standard analyst queue

### Risk Analysis
- **FR-6** — Automatically trigger AI-based risk analysis when a case's required documents are uploaded
- **FR-7** — Risk analysis must produce: risk score (0–100), risk level (LOW / MEDIUM / HIGH / CRITICAL), compliance summary, list of missing documents, list of identified risk factors with supporting evidence
- **FR-8** — Cases scoring HIGH or CRITICAL must be automatically escalated to the senior analyst queue without requiring analyst action

### Workflow & Audit
- **FR-9** — Every case state transition must be recorded with actor identity, timestamp, previous state, new state, and reason
- **FR-10** — Compliance managers must be able to query the complete audit history for any case or actor
- **FR-11** — Analysts and managers must receive notifications on events relevant to their role (case assigned, analysis complete, escalation triggered)

### Access Control
- **FR-12** — Role-based access control must restrict case visibility and permitted actions by role: Analyst, Senior Analyst, Compliance Manager

---

## 3. Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Availability** | Case intake API: 99.9% uptime (~8.7 hours downtime/year) |
| **Latency** | Case creation p99 < 300 ms; document upload URL generation p99 < 200 ms; case list queries p99 < 500 ms |
| **Throughput** | Support 1,000 new cases/day at steady state; handle 3× burst without degradation |
| **Risk Analysis SLO** | 95% of cases fully analysed within 2 minutes of document upload completion |
| **Durability** | No case or audit event may be lost; message queue must guarantee at-least-once delivery; consumers must be idempotent |
| **Auditability** | Audit log must be append-only; no record may be modified or deleted by any principal — enforced at the database permission level |
| **Security** | All data encrypted at rest and in transit (TLS 1.3); PII fields encrypted at column level |
| **Scalability** | All services scale horizontally; no stateful process on application nodes |
| **Consistency** | Case state transitions must be atomic (no undefined intermediate states); risk score updates may be eventually consistent |
| **Observability** | Distributed traces span all services; structured logs emitted by every service; no PII in logs |

---

## 4. Capacity Estimation

### Assumptions

| Parameter | Value |
|---|---|
| New cases per day | 1,000 |
| Documents per case (average) | 7 |
| Average document file size | 2 MB |
| Average case metadata payload | 5 KB |
| Read : Write ratio on case API | 4 : 1 |
| Case lifecycle events per case | ~20 (audit entries) |
| Peak hour factor | 3× daily average |
| Data retention | 7 years (regulatory requirement) |

### Storage Estimation

| Data | Daily Volume | Annual Volume | 7-Year Total |
|---|---|---|---|
| Document files (object storage) | 1,000 × 7 × 2 MB = **14 GB** | ~5 TB | ~35 TB |
| Case + document metadata (DB) | 1,000 × 5 KB = 5 MB | ~2 GB | ~14 GB |
| Risk analysis records (DB) | 1,000 × 10 KB = 10 MB | ~4 GB | ~28 GB |
| Audit log records (DB) | 1,000 × 20 × 1 KB = 20 MB | ~7 GB | ~50 GB |
| **Total DB storage** | ~35 MB | ~13 GB | **~92 GB** |
| **Total object storage** | ~14 GB | ~5 TB | **~35 TB** |

A 500 GB database disk covers 3+ years with 2× headroom. Object storage is pay-per-use.

### Throughput Estimation

| Operation | Average Rate | Peak Rate (3×) |
|---|---|---|
| Case creation | ~0.7/min | ~2/min |
| Document uploads | ~5/min | ~15/min |
| Analyst case reads | ~28/min | ~84/min |
| All API requests | ~34/min | ~100/min |
| Queue messages published | ~2.3/sec | ~7/sec |
| LLM analysis calls | ~0.7/min | ~2/min |

### Bandwidth Estimation

| Flow | Rate |
|---|---|
| Document uploads (client → object storage) | ~5 docs/min × 2 MB = ~10 MB/min at average |
| Document downloads (analyst viewer) | ~170 KB/sec average (4× read ratio) |
| API response payloads | Negligible (JSON, < 50 KB each) |

### Service Sizing

| Component | Min Instances | Max Instances | Notes |
|---|---|---|---|
| Case Mgmt Service | 2 | 10 | min-2 eliminates analyst cold-start |
| Document Service | 1 | 5 | scale-to-zero eligible |
| Risk Analysis Service | 2 | 8 | LLM calls hold connections 10–30s; concurrency = 5/instance |
| Audit Service | 1 | 5 | purely async, no latency SLO |
| Notification Service | 1 | 3 | lightweight, scale-to-zero eligible |
| Database | 4 vCPU / 16 GB RAM | — | read replica for list queries |
| Cache | 1 GB | — | idempotency keys + queue view cache |

---

## 5. High-Level Architecture

The platform follows an **event-driven microservices** pattern. Services do not call each other directly for asynchronous work — they publish events to a message queue and proceed. Synchronous request-response operations use REST APIs through the API gateway.

```
  ┌──────────────────────────────────────────────────────────────────┐
  │                         Client Layer                             │
  │    Analyst UI (browser)          Customer Portal (API client)    │
  └───────────────────────────────┬──────────────────────────────────┘
                                  │ HTTPS
                                  ▼
                         ┌─────────────────┐
                         │   Edge Security  │  WAF, DDoS protection,
                         │   (WAF Layer)    │  IP allowlisting
                         └────────┬─────────┘
                                  │
                         ┌────────▼─────────┐
                         │   API Gateway    │  JWT auth, rate limiting,
                         │                  │  TLS termination, routing
                         └─┬──────┬──────┬──┘
                           │      │      │
            ┌──────────────┘      │      └──────────────────┐
            ▼                     ▼                          ▼
  ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────────┐
  │  Case Mgmt Svc  │  │  Document Svc    │  │  Risk Analysis Svc   │
  │                 │  │                  │  │                      │
  │  - Case CRUD    │  │  - Signed URLs   │  │  - LLM integration   │
  │  - State machine│  │  - Doc metadata  │  │  - Risk scoring      │
  │  - Queue mgmt   │  │  - Upload confirm│  │  - Async consumer    │
  └────────┬────────┘  └────────┬─────────┘  └──────────┬───────────┘
           │                    │                        │
           └────────────────────┴────────────────────────┘
                                │ publishes events
                                ▼
                       ┌─────────────────┐
                       │  Message Queue  │  at-least-once delivery,
                       │  (Event Bus)    │  retry + dead-letter queue
                       └──────┬──────────┘
                              │ fan-out to subscribers
                    ┌─────────┴──────────┐
                    ▼                    ▼
          ┌──────────────────┐  ┌──────────────────┐
          │   Audit Service  │  │ Notification Svc │
          │  (append-only)   │  │  (email/webhook) │
          └──────────────────┘  └──────────────────┘

  ─────────────────── Storage Layer ───────────────────────
  ┌──────────────┐   ┌────────────────┐   ┌──────────────┐
  │  Relational  │   │ Object Storage │   │  Cache Layer │
  │   Database   │   │  (doc files)   │   │   (Redis)    │
  └──────────────┘   └────────────────┘   └──────────────┘
                              ▼
                     ┌─────────────────┐
                     │   LLM API /     │
                     │   AI Inference  │
                     └─────────────────┘
```

### Services at a Glance

| Service | Responsibility | Communication |
|---|---|---|
| Case Management | Case CRUD, state machine transitions, analyst queue assignment | Sync REST in; async event publish out |
| Document Service | Signed upload/download URLs, document metadata, upload confirmation | Sync REST in; async event publish out |
| Risk Analysis | Consumes document events, calls LLM, persists analysis, updates case | Async consumer; sync call to Case Mgmt to update score |
| Audit Service | Consumes all events; writes append-only audit records | Async consumer only |
| Notification Service | Consumes case and analysis events; dispatches email/webhook | Async consumer only |

---

## 6. Case Lifecycle State Machine

```
                    ┌─────────────┐
                    │  SUBMITTED  │◄──────── (re-entry when additional
                    └──────┬──────┘           documents are requested)
                           │
                           │ all required document types uploaded
                           ▼
                  ┌─────────────────┐
                  │  DOCS_RECEIVED  │
                  └────────┬────────┘
                           │
                           │ message queue triggers async analysis
                           ▼
               ┌──────────────────────────┐
               │   ANALYSIS_IN_PROGRESS   │
               └───────────┬──────────────┘
                           │
               ┌───────────┴──────────────┐
               │ (LLM success)            │ (retries exhausted)
               ▼                          ▼
  ┌──────────────────────┐      ┌──────────────────────┐
  │   ANALYSIS_COMPLETE  │      │   ANALYSIS_ERROR     │
  └──────────┬───────────┘      │   (ops alert;        │
             │                  │    manual retry)      │
             │ auto-route by    └──────────────────────┘
             │ risk level
             ▼
      ┌───────────────┐
      │ PENDING_REVIEW│
      └───────┬───────┘
              │ analyst claims case
              ▼
       ┌──────────────┐
       │ UNDER_REVIEW │
       └──┬───────────┘
          │
    ┌─────┼───────────────────────────┐
    │     │                           │
    ▼     ▼                           ▼
┌──────┐ ┌──────────────────────┐  ┌─────────────────────────┐
│APPROV│ │      ESCALATED       │  │  PENDING_ADDITIONAL_INFO│
│  ED  │ └──────────┬───────────┘  └──────────┬──────────────┘
└──────┘            │ senior analyst claims    │
                    ▼                          │ customer uploads docs
             ┌─────────────────┐               │
             │ESCALATION_REVIEW│               └──► SUBMITTED (re-entry)
             └──┬─────────┬────┘
                │         │
           ┌────▼──┐   ┌──▼──────┐
           │APPROV-│   │REJECTED │
           │  ED   │   └─────────┘
           └───────┘
```

**Risk Score → Routing**

| Score Range | Risk Level | Automatic Action |
|---|---|---|
| 0 – 30 | LOW | Route to standard analyst queue |
| 31 – 70 | MEDIUM | Route to standard analyst queue; AI summary flagged |
| 71 – 90 | HIGH | Auto-escalate to senior analyst queue |
| 91 – 100 | CRITICAL | Auto-escalate + immediate notification to Compliance Manager |

**Permitted Transitions by Role**

| From → To | Analyst | Senior Analyst | System |
|---|---|---|---|
| SUBMITTED → DOCS_RECEIVED | | | ✓ |
| DOCS_RECEIVED → ANALYSIS_IN_PROGRESS | | | ✓ |
| ANALYSIS_IN_PROGRESS → ANALYSIS_COMPLETE | | | ✓ |
| ANALYSIS_COMPLETE → PENDING_REVIEW | | | ✓ |
| PENDING_REVIEW → UNDER_REVIEW | ✓ | ✓ | |
| UNDER_REVIEW → APPROVED / REJECTED | ✓ (LOW/MEDIUM) | ✓ (any) | |
| UNDER_REVIEW → ESCALATED | ✓ | | ✓ (auto, CRITICAL) |
| ESCALATED → ESCALATION_REVIEW | | ✓ | |
| UNDER_REVIEW → PENDING_ADDITIONAL_INFO | ✓ | ✓ | |
