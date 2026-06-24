# High-Level Design
## Risk Review Platform — AI-Assisted KYC/AML Compliance & Case Management

**Version**: 1.1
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
7. [Data Models](#7-data-models)
8. [API Design](#8-api-design)
9. [Event Architecture](#9-event-architecture)
10. [Caching Strategy](#10-caching-strategy)
11. [Database Indexing Strategy](#11-database-indexing-strategy)
12. [Consistency Model](#12-consistency-model)
13. [Partial Failure Handling](#13-partial-failure-handling)
14. [Rate Limiting](#14-rate-limiting)
15. [API Versioning](#15-api-versioning)
16. [Security Architecture](#16-security-architecture)
17. [Observability](#17-observability)
18. [Key Design Decisions](#18-key-design-decisions)
19. [Technology Stack](#19-technology-stack)

---

> **Personal Project Build Scope**
>
> This document describes the full production architecture for the Risk Review Platform. The personal project hosted in this repository implements a pragmatic subset suitable for a single developer:
>
> **What this project implements:**
> - Modular monolith (single deployable binary) with internal package boundaries that mirror the service decomposition — domain isolation without 5-service operational overhead
> - Single Cloud SQL (PostgreSQL) instance — no read replica
> - Cloud Pub/Sub with simplified single-topic fan-out for async risk analysis triggering
> - Vertex AI / Gemini integration with versioned prompts (the core differentiating feature)
> - Full case state machine with optimistic concurrency control
> - Transactional outbox pattern for reliable event publishing
> - DB-backed idempotency table (no Redis dependency)
> - Single IAM service account
> - Structured logging with Cloud Trace correlation IDs
> - Unit tests (domain logic) + integration tests (PostgreSQL + Pub/Sub emulator)
>
> **Deferred to production scale:**
> - 5 independent microservices → collapsed into modular monolith packages
> - Redis / Memorystore → replaced by DB-backed idempotency table
> - Per-service IAM service accounts → single shared service account
> - Read replica routing → single primary instance
> - Monthly audit log partitioning → standard table with indexes
> - Consumer-driven contract tests (Pact) → omitted
> - Chaos / fault injection test suite → omitted
> - Cloud Armor WAF → standard API Gateway JWT auth only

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

---

## 7. Data Models

### 7.1 Entity Relationship Overview

```
cases 1──────────────────────────────────────────┐
  │                                              │
  ├──< documents (1:many)                        │
  │                                              │
  ├──< risk_analyses (1:many, latest is active)  │
  │                                              │
  └──< case_status_history (1:many)              │
                                                 │
audit_logs (references entity_id, not FK) <──────┘
```

### 7.2 Cases

```sql
CREATE TYPE case_status AS ENUM (
    'SUBMITTED', 'DOCS_RECEIVED', 'ANALYSIS_IN_PROGRESS',
    'ANALYSIS_COMPLETE', 'ANALYSIS_ERROR', 'PENDING_REVIEW',
    'UNDER_REVIEW', 'APPROVED', 'REJECTED', 'ESCALATED',
    'ESCALATION_REVIEW', 'PENDING_ADDITIONAL_INFO'
);

CREATE TYPE subject_type   AS ENUM ('INDIVIDUAL', 'CORPORATE');
CREATE TYPE risk_level     AS ENUM ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL');

CREATE TABLE cases (
    id               UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    reference_number VARCHAR(20)  UNIQUE NOT NULL,        -- e.g. KYC-2026-00042
    subject_type     subject_type NOT NULL,
    subject_name     BYTEA        NOT NULL,               -- AES-256 encrypted PII
    subject_id       BYTEA        NOT NULL,               -- national ID / company reg; encrypted
    status           case_status  NOT NULL DEFAULT 'SUBMITTED',
    risk_score       DECIMAL(5,2),
    risk_level       risk_level,
    assigned_to      VARCHAR(255),                        -- IAM principal ID
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    version          INTEGER      NOT NULL DEFAULT 1      -- optimistic concurrency lock
);
```

### 7.3 Case Status History

```sql
CREATE TABLE case_status_history (
    id           UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id      UUID         NOT NULL REFERENCES cases(id),
    from_status  case_status,
    to_status    case_status  NOT NULL,
    actor_id     VARCHAR(255) NOT NULL,                   -- IAM principal
    actor_type   VARCHAR(20)  NOT NULL,                   -- HUMAN | SERVICE
    reason       TEXT,
    metadata     JSONB,
    occurred_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

### 7.4 Documents

```sql
CREATE TYPE doc_status AS ENUM ('PENDING', 'UPLOADED', 'VERIFIED', 'REJECTED');

CREATE TABLE documents (
    id               UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id          UUID        NOT NULL REFERENCES cases(id),
    document_type    VARCHAR(60) NOT NULL,   -- PASSPORT | UTILITY_BILL | BANK_STATEMENT | ...
    storage_uri      TEXT        NOT NULL,   -- opaque object storage path
    file_name        VARCHAR(255) NOT NULL,
    content_type     VARCHAR(100),
    file_size_bytes  BIGINT,
    checksum_sha256  CHAR(64),
    status           doc_status  NOT NULL DEFAULT 'PENDING',
    uploaded_by      VARCHAR(255) NOT NULL,  -- IAM principal
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### 7.5 Risk Analyses

```sql
CREATE TYPE recommended_action AS ENUM ('APPROVE', 'ESCALATE', 'REJECT', 'REQUEST_DOCS');

CREATE TABLE risk_analyses (
    id                   UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id              UUID        NOT NULL REFERENCES cases(id),
    document_ids         UUID[]      NOT NULL,            -- snapshot of docs analysed
    model_id             VARCHAR(100) NOT NULL,           -- model name + version string
    prompt_version       VARCHAR(20) NOT NULL,            -- semver; pinned at analysis time
    risk_score           DECIMAL(5,2) NOT NULL,
    risk_level           risk_level  NOT NULL,
    compliance_summary   TEXT        NOT NULL,
    missing_documents    TEXT[],
    risk_factors         JSONB       NOT NULL,
    -- [{"factor": "PEP_EXPOSURE", "severity": "HIGH", "evidence": "..."}]
    recommended_action   recommended_action,
    confidence           DECIMAL(4,3),                    -- 0.000 – 1.000
    raw_llm_response     JSONB,                           -- full model output for audit
    processing_time_ms   INTEGER,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### 7.6 Audit Log

```sql
CREATE TABLE audit_logs (
    id           UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type   VARCHAR(100) NOT NULL,       -- e.g. case.status_changed
    entity_type  VARCHAR(50) NOT NULL,        -- CASE | DOCUMENT | ANALYSIS
    entity_id    UUID        NOT NULL,
    actor_id     VARCHAR(255) NOT NULL,
    actor_type   VARCHAR(20) NOT NULL,        -- HUMAN | SERVICE
    action       VARCHAR(100) NOT NULL,
    before_state JSONB,
    after_state  JSONB,
    metadata     JSONB,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- Monthly partitions created in advance
CREATE TABLE audit_logs_2026_06 PARTITION OF audit_logs
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
```

> The audit service account is granted INSERT on `audit_logs` only. No UPDATE, DELETE, or SELECT beyond designated audit query roles.

### 7.7 Idempotency Keys

```sql
CREATE TABLE idempotency_keys (
    key        VARCHAR(255) PRIMARY KEY,        -- "{service}:{event_id}"
    service    VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ  NOT NULL
);

CREATE INDEX ON idempotency_keys (expires_at);  -- for TTL cleanup job
```

---

## 8. API Design

All APIs accept and return `application/json`. Errors follow RFC 9457 (Problem Details for HTTP APIs). Pagination uses opaque cursor tokens, not numeric offsets (stable under concurrent inserts).

### 8.1 Case Management Service

```
POST   /v1/cases
  Body: { subject_type, subject_name, subject_id, required_document_types[] }
  Returns: 201 { case_id, reference_number, status }

GET    /v1/cases/{caseId}
  Returns: 200 { case, latest_risk_analysis, documents[] }

GET    /v1/cases?status=&queue=&risk_level=&cursor=&limit=
  Returns: 200 { items: [case...], next_cursor }

POST   /v1/cases/{caseId}/claim
  Returns: 200 { case }   or  409 if already claimed

POST   /v1/cases/{caseId}/decisions
  Body: { action: APPROVE|REJECT|ESCALATE|REQUEST_DOCS, reason, version }
  Returns: 200 { case }   or  409 on version conflict

GET    /v1/cases/{caseId}/history
  Returns: 200 { transitions: [status_history...] }
```

### 8.2 Document Service

```
POST   /v1/cases/{caseId}/documents
  Body: { document_type, file_name, content_type, file_size_bytes }
  Returns: 201 { document_id, upload_url (signed, expires 15 min), expires_at }

PUT    /v1/cases/{caseId}/documents/{docId}/confirm
  Body: { checksum_sha256 }
  Returns: 200 { document }

GET    /v1/cases/{caseId}/documents/{docId}/download-url
  Returns: 200 { url (signed, expires 5 min) }

GET    /v1/cases/{caseId}/documents
  Returns: 200 { documents: [...] }
```

### 8.3 Risk Analysis Service

```
GET    /v1/cases/{caseId}/analyses
  Returns: 200 { analyses: [...] }

GET    /v1/cases/{caseId}/analyses/{analysisId}
  Returns: 200 { analysis (full detail including risk_factors, raw response) }

POST   /v1/cases/{caseId}/analyses/retry
  Authorization: Compliance Manager only
  Returns: 202 { message: "Analysis queued" }
```

### 8.4 Audit Service

```
GET    /v1/audit?entity_id=&entity_type=&actor_id=&from=&to=&cursor=&limit=
  Authorization: Compliance Manager only
  Returns: 200 { events: [...], next_cursor }
```

---

## 9. Event Architecture

### 9.1 Topics and Subscriptions

```
case-events       → Audit Service, Notification Service
document-events   → Audit Service, Risk Analysis Service
analysis-events   → Audit Service, Case Mgmt Service (updates risk_score), Notification Service
dlq-events        → Ops alerting only (no automatic processing)
```

### 9.2 Event Envelope

All events share a common envelope to support uniform processing in consumers:

```json
{
  "event_id":       "01921f7b-4c22-7d3a-8e41-f0c3a2d1b5e9",
  "event_type":     "case.status_changed",
  "source_service": "case-management-service",
  "schema_version": "1.0",
  "occurred_at":    "2026-06-24T10:30:00.000Z",
  "correlation_id": "01921f7a-1234-7d3a-8e41-aabbcc001122",
  "payload": { }
}
```

`correlation_id` is set at case creation and propagated through every downstream event, enabling end-to-end traces across services.

### 9.3 Sample Payloads

**case.status_changed**
```json
{
  "case_id": "uuid",
  "reference_number": "KYC-2026-00042",
  "from_status": "PENDING_REVIEW",
  "to_status": "UNDER_REVIEW",
  "actor_id": "analyst@company.com",
  "actor_type": "HUMAN",
  "reason": "Claimed for review"
}
```

**analysis.completed**
```json
{
  "case_id": "uuid",
  "analysis_id": "uuid",
  "risk_score": 82.4,
  "risk_level": "HIGH",
  "recommended_action": "ESCALATE",
  "missing_documents": []
}
```

### 9.4 Delivery and Retry Policy

| Setting | Value |
|---|---|
| Delivery guarantee | At-least-once |
| Max delivery attempts | 5 |
| Backoff | Exponential: 10s → 20s → 40s → 160s → 600s |
| Dead-letter topic | `dlq-events` |
| DLQ alert | Fires on first message received; routed to on-call |
| Replay | DLQ messages can be replayed manually after root cause is resolved |

All consumers are idempotent — they check the `idempotency_keys` store for `event_id` before processing and record completion. Effectively exactly-once semantics.

---

## 10. Caching Strategy

### What We Cache

| Data | Cache Key | TTL | Invalidation |
|---|---|---|---|
| Analyst queue view (case list by status + assigned_to) | `queue:{role}:{status}:{cursor}` | 30 seconds | Evict on `case.status_changed` event |
| Case detail (read by analyst) | `case:{caseId}` | 60 seconds | Evict on any mutation to that case |
| Risk analysis result (read-heavy, immutable once written) | `analysis:{caseId}:latest` | 5 minutes | No proactive eviction; TTL expiry sufficient |
| Signed download URL (pre-generated for repeat views) | `doc-url:{docId}` | 4 minutes | Do not cache beyond URL expiry (5 min) |

### What We Do Not Cache

- Case status history (always show live data for compliance accuracy)
- Audit log entries (must always reflect committed records)
- Document upload signed URLs (single-use; never cache)

### Cache Layer Design

- Cache-aside pattern: read from cache; on miss, read from DB and populate cache
- No write-through (avoids write amplification on high-contention cases)
- Cache eviction is best-effort: a stale queue view is tolerable for 30 seconds; the DB is always the source of truth

---

## 11. Database Indexing Strategy

### Query Patterns → Index Decisions

| Query | Columns Indexed | Index Type | Notes |
|---|---|---|---|
| Analyst queue: filter by status + assigned_to + created_at | `(status, assigned_to, created_at DESC)` | B-tree composite | Most frequent analyst query |
| Manager queue: filter by status + risk_level | `(status, risk_level, created_at DESC)` | B-tree composite | Escalation queue view |
| Documents for a case | `(case_id, created_at)` | B-tree | All doc lookups |
| Latest risk analysis for a case | `(case_id, created_at DESC)` | B-tree | Covered by PK + case_id FK index |
| Audit log by entity | `(entity_type, entity_id, created_at)` | B-tree | Partition-local; each partition ~1M rows/year |
| Idempotency key expiry cleanup | `(expires_at)` | B-tree | Background job deletes expired rows |
| Case status history for a case | `(case_id, occurred_at)` | B-tree | Audit trail queries |

### Read Replica

List queries (analyst queue views) and audit log queries are routed to a read replica. Writes and state-transition reads (where consistency matters for optimistic locking) always go to the primary.

---

## 12. Consistency Model

This system operates in a single data-centre region. The CAP theorem tradeoff here is mainly about **consistency vs. availability** in the face of node failures.

### Strong Consistency (CP): Case State Transitions

Case state transitions require strong consistency. Two analysts must not both claim the same case and submit conflicting decisions. We use **optimistic concurrency control** — a `version` column CAS update:

```sql
UPDATE cases
   SET status  = $new_status,
       version = version + 1,
       updated_at = NOW()
 WHERE id      = $case_id
   AND version = $expected_version
```

Zero rows updated → 409 Conflict. The client refreshes and retries with the new version. All related writes (update case, insert status_history) happen in a single database transaction.

### Eventual Consistency (AP): Risk Score on Case

When risk analysis completes, the `analysis-events` message triggers Case Management Service to update `cases.risk_score`. This update is eventually consistent — there is a window (typically < 1 second after queue delivery) where a case query returns `ANALYSIS_COMPLETE` status but the score field is not yet populated.

The API response for case detail always includes the latest `risk_analysis` record directly, so the UI reads the score from the analysis record — the eventual consistency window is invisible to the end user.

### Audit Log Consistency

Audit events are written by the Audit Service after consuming from the queue. The queue guarantees at-least-once delivery with retry, so every event will eventually be written. The audit log may lag behind live state by seconds but will be complete. For compliance queries (which are retrospective), this is acceptable.

---

## 13. Partial Failure Handling

### The Problem: Dual Write

The most dangerous failure pattern in this architecture is a **dual write** — a service successfully writes to the database but then fails before publishing the event. Example:

1. Risk Analysis Service writes `risk_analyses` row → success
2. Risk Analysis Service publishes `analysis.completed` event → **process crashes**
3. Case Management Service never receives the event → case stuck in `ANALYSIS_IN_PROGRESS` forever

### Solution: Transactional Outbox Pattern

Every service that publishes events writes the event to an `outbox` table **within the same database transaction** as the business data. A separate relay process reads unpublished rows and publishes them to the message queue.

```
Service transaction (atomic):
  BEGIN
    INSERT INTO risk_analyses (...) VALUES (...)
    INSERT INTO outbox (event_type, payload, published) VALUES ('analysis.completed', {...}, false)
  COMMIT

Outbox relay (separate process, polling every 500ms):
  SELECT * FROM outbox WHERE published = false ORDER BY created_at LIMIT 100
  FOR EACH row → publish to message queue → mark published = true
```

This guarantees at-least-once event delivery tied to the database commit. If the relay crashes between publish and marking delivered, the queue receives the event twice — consumers handle this via idempotency keys.

### Other Failure Scenarios

| Failure | Mitigation |
|---|---|
| LLM API unavailable | Exponential backoff; Pub/Sub retries after back-pressure clears; DLQ + ops alert after max retries |
| Database primary unavailable | Services return 503; Pub/Sub holds events; auto-recover after failover |
| State transition crash mid-write | PostgreSQL transaction rolls back atomically; no partial state written |
| Analyst submits duplicate decision | Optimistic lock rejects second write with 409 Conflict |

---

## 14. Rate Limiting

Rate limiting is enforced at the API gateway. Services trust that requests arriving from the gateway have passed rate checks.

### Limits by Actor and Endpoint

| Actor / Endpoint | Limit | Window | Rationale |
|---|---|---|---|
| Customer Portal — case creation | 10 req/min | Per API key | Prevent bulk automated submission |
| Customer Portal — document upload URL | 50 req/min | Per API key | 7 docs × burst allowance |
| Analyst — all endpoints | 200 req/min | Per IAM principal | Protect against runaway automation |
| Manager — audit log queries | 30 req/min | Per IAM principal | Audit queries are expensive (range scans) |
| Risk Analysis — LLM calls | 3 concurrent / instance | Per service instance | LLM quota protection; enforced in-process |

### Algorithm: Token Bucket

The gateway uses a **token bucket** per (principal, endpoint group). Token bucket handles burst traffic naturally — an analyst inactive for 30 seconds accumulates tokens and can make 30 rapid requests without hitting the limit, which matches real usage patterns (claim a case, open docs, submit decision in quick succession).

On limit exceeded: HTTP 429 with `Retry-After` header (seconds until window resets).

---

## 15. API Versioning

### Strategy: URI Path Versioning

The API version is embedded in the URL path (`/v1/`, `/v2/`). Unambiguous, easy to route in the gateway, visible in browser history and curl sessions — which matters for compliance investigations.

### Evolution Rules

| Change Type | Policy |
|---|---|
| Add optional request field | Non-breaking; deploy without version bump |
| Add response field | Non-breaking; existing clients ignore unknown fields |
| Remove or rename field | Breaking → new version (`/v2/`) required |
| Remove an endpoint | Deprecate in current version → 6-month notice → remove in next major |

Deprecated endpoints return:
```
Deprecation: true
Sunset: Sat, 01 Jan 2027 00:00:00 GMT
Link: <https://docs.internal/api/migration-v1-v2>; rel="deprecation"
```

---

## 16. Security Architecture

### Authentication

All API requests carry a signed JWT issued by the identity provider. The API gateway validates signature and expiry before forwarding. Service-to-service calls use workload identity — short-lived tokens derived from the service's identity, rotated automatically. No long-lived API keys or passwords in application code.

### Authorisation

Role-based access enforced at two levels:
1. **API Gateway (coarse-grained)** — rejects requests to endpoints the caller's role cannot access
2. **Service layer (fine-grained)** — enforces row-level rules (e.g. analyst can only claim cases from their assigned queue)

| Role | Case Access | Actions |
|---|---|---|
| `analyst` | Own queue only | Claim, view, decide (LOW/MEDIUM cases) |
| `senior-analyst` | Escalation queue + assigned cases | All analyst actions; decide on HIGH/CRITICAL |
| `compliance-manager` | All cases (read-only) | View audit log; configure policies; trigger manual retry |

### Data Protection

- Documents at rest: encrypted with customer-managed encryption keys (CMEK)
- PII columns (`subject_name`, `subject_id`): AES-256 encrypted at column level; raw PII never written to disk unencrypted
- All data in transit: TLS 1.3 enforced at the edge and on all internal connections
- Secrets: fetched at runtime from a dedicated secret store; no credentials in code, env vars, or container images

### Network Isolation

Services are not publicly addressable — only the API gateway has a public-facing load balancer IP. A web application firewall sits in front enforcing OWASP rule sets, IP allowlisting for the customer portal, and DDoS protection.

---

## 17. Observability

### Structured Logging

All services emit JSON-structured logs. Required fields: `service`, `severity`, `trace_id`, `span_id`, `correlation_id`, `message`. PII is never logged.

### Metrics

| Metric | Service | Alert Condition |
|---|---|---|
| `case_transitions_total` (counter) | Case Mgmt | — |
| `case_transition_conflict_rate` | Case Mgmt | > 10% over 5 min |
| `analysis_latency_ms` (histogram) | Risk Analysis | p99 > 60,000 ms |
| `analysis_error_rate` (rate) | Risk Analysis | > 5% over 5 min |
| `dlq_message_count` (gauge) | All | > 0 |
| `pending_review_queue_depth` (gauge) | Case Mgmt | > 200 for 10 min |

### Distributed Tracing

`correlation_id` is propagated through every Pub/Sub event attribute and every inter-service HTTP header, producing a trace that spans the full lifecycle: document upload → event publish → LLM call → case update → audit write.

### SLOs

| SLO | Target |
|---|---|
| Case intake API availability | 99.9% |
| Risk analysis completion < 2 min | 95% of cases |
| Audit event write lag < 30s | 99% of events |

---

## 18. Key Design Decisions

### ADR-001 — Async risk analysis via message queue (not synchronous RPC)

**Decision**: Document Service publishes a `document.uploaded` event; Risk Analysis Service consumes it asynchronously.

**Rationale**: LLM calls take 10–30 seconds. Holding an HTTP connection open for this duration degrades user experience, ties document upload success to LLM availability, and blocks service concurrency slots. Async decoupling means a Risk Analysis outage does not affect document uploads — events queue up and drain when the service recovers.

**Trade-off**: The case has no risk score immediately after document upload. The UI shows `ANALYSIS_IN_PROGRESS` and polls or uses server-sent events to refresh.

---

### ADR-002 — Transactional outbox for event reliability

**Decision**: Events are written to an `outbox` table in the same transaction as business data, then relayed to the message queue by a separate process.

**Alternatives considered**: (a) Publish to queue and write to DB as independent operations; (b) Event sourcing — use the queue as the primary store and derive DB state from events.

**Rationale**: Option (a) has a dual-write failure window. Option (b) introduces significant complexity for compliance reporting queries (compliance managers need rich SQL-style queries over case data). The outbox pattern gives at-least-once delivery tied to the database commit without event sourcing complexity.

---

### ADR-003 — Optimistic locking over pessimistic for state transitions

**Decision**: Case state transitions use a `version` column CAS update, not `SELECT FOR UPDATE`.

**Rationale**: Conflicts (two analysts claiming the same case simultaneously) are rare. Pessimistic locking holds a database connection for the full HTTP request duration, capping throughput under load. Optimistic locking is conflict-free on the hot path and handles the rare conflict with a 409 Conflict response and client retry.

---

### ADR-004 — PostgreSQL over a document/NoSQL store

**Decision**: PostgreSQL is the system of record for all structured case data.

**Rationale**: KYC/AML workflows require ACID transactions for state machine transitions. Compliance reporting queries require multi-column filtering and aggregation that would require multiple NoSQL queries or denormalised duplicates. PostgreSQL's partition pruning on the audit table and column-level encryption via `pgcrypto` are production-ready.

**Trade-off**: Requires capacity planning and connection pool management. Horizontal write scaling would require sharding (not needed at current volumes).

---

### ADR-005 — Separate schema per service within one database instance

**Decision**: Each service owns its own PostgreSQL schema; services never query across schema boundaries.

**Rationale**: Strict schema ownership enforces domain boundaries and allows schema evolution without cross-team coordination. A single database instance reduces operational overhead for single-tenant deployment. If any service needs independent scaling later, its schema can be migrated to a dedicated instance by changing the connection string only.

---

### ADR-006 — Cursor-based pagination over offset pagination

**Decision**: All list endpoints return an opaque cursor token, not `page` + `offset`.

**Rationale**: Offset pagination becomes incorrect under concurrent mutations — a new case inserted at page 1 while an analyst is on page 2 causes page 3 results to skip one row. In a compliance queue where missing a case is a business risk, stable pagination is not optional. Cursor-based pagination (keyed on `(created_at, id)`) is stable under concurrent inserts and deletes.

---

## 19. Technology Stack

| Concept | Technology |
|---|---|
| Container compute | Google Cloud Run |
| Relational database | Google Cloud SQL — PostgreSQL 15 |
| Message queue / event bus | Google Cloud Pub/Sub |
| Object storage | Google Cloud Storage |
| LLM inference | Google Vertex AI — Gemini 1.5 Pro |
| Cache / idempotency store | Google Cloud Memorystore (Redis 7) |
| API gateway | Google Cloud API Gateway |
| Secret management | Google Secret Manager |
| Encryption key management | Google Cloud KMS (CMEK) |
| Edge security / WAF | Google Cloud Armor |
| Monitoring, logging, tracing | Google Cloud Monitoring · Cloud Logging · Cloud Trace |
| Container registry | Google Artifact Registry |
| CI/CD | Google Cloud Build |
| Identity & access control | Google Cloud IAM + Workload Identity Federation |
| Application runtime | Go 1.22 — statically compiled, minimal container image |
