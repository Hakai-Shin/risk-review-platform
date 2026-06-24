# Low-Level Design
## Risk Review Platform — AI-Assisted KYC/AML Compliance & Case Management

**Version**: 1.0
**Date**: June 2026
**Status**: Draft

> This document details the internal design of each service. It assumes the reader has read the HLD. Each section covers: component responsibilities, internal architecture, detailed API contracts, error handling, and key implementation decisions.

---

> **Personal Project Build Scope**
>
> This LLD documents the full internal design of each service as it would exist in a production microservices deployment. The personal project hosted in this repository collapses these services into **internal packages of a single Go binary** — the package boundaries, domain models, port interfaces, and adapter implementations described here are all present; what's absent is the separate network boundary and independent deployment unit per service.
>
> When reading service sections below, treat each as a package (`internal/casemanagement/`, `internal/document/`, `internal/riskanalysis/`, etc.) rather than a separate Cloud Run deployment.

---

## Table of Contents

1. [Service Overview](#1-service-overview)
2. [Case Management Service](#2-case-management-service)
3. [Document Service](#3-document-service)
4. [Risk Analysis Service](#4-risk-analysis-service)
5. [Audit Service](#5-audit-service)
6. [Notification Service](#6-notification-service)
7. [Shared Infrastructure](#7-shared-infrastructure)
8. [Database Schema (Full)](#8-database-schema-full)
9. [LLM Prompt Design](#9-llm-prompt-design)
10. [IAM Policy Design](#10-iam-policy-design)
11. [Error Handling Contract](#11-error-handling-contract)
12. [Testing Strategy](#12-testing-strategy)

---

## 1. Service Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Service Boundary Map                           │
│                                                                     │
│  ┌───────────────┐  REST   ┌───────────────┐                        │
│  │  Case Mgmt    │◄───────►│  Document Svc │                        │
│  │  Service      │         │               │                        │
│  │               │ REST    └───────┬───────┘                        │
│  │               │◄──────────────┐ │ event                         │
│  └───────┬───────┘               │ ▼                               │
│          │ event          ┌──────────────────┐                      │
│          ▼                │  Risk Analysis   │                      │
│   ┌─────────────┐         │  Service         │                      │
│   │ Message     │◄────────┤                  │                      │
│   │ Queue       │         └──────────────────┘                      │
│   └──┬──────────┘                                                   │
│      │                                                               │
│      ├──► Audit Service    (INSERT-only consumer)                   │
│      └──► Notification Svc (email/webhook dispatcher)               │
│                                                                     │
│  ──── each service owns its own DB schema ────                      │
│  cases  │  documents  │  risk_analysis  │  audit  │  outbox         │
└─────────────────────────────────────────────────────────────────────┘
```

### Language and Framework

All services are written in **Go 1.22**. Go was chosen for:
- Single compiled binary per service → minimal container images (~10 MB)
- First-class concurrency via goroutines — well-suited for Pub/Sub consumers running concurrent message processors
- Strong standard library for HTTP servers (`net/http`), JSON (`encoding/json`), and crypto
- Predictable performance with no JVM warm-up or GC pause spikes

### Internal Project Layout (per service)

```
service-name/
├── cmd/
│   └── server/
│       └── main.go           # wire up dependencies and start HTTP server
├── internal/
│   ├── domain/               # pure business logic; no framework imports
│   │   ├── case.go           # Case entity, state machine logic
│   │   └── case_test.go
│   ├── ports/                # interfaces (repository, event publisher, LLM client)
│   │   └── ports.go
│   ├── adapters/             # implementations of ports
│   │   ├── postgres/
│   │   │   └── case_repo.go
│   │   ├── pubsub/
│   │   │   └── publisher.go
│   │   └── vertexai/
│   │       └── llm_client.go
│   └── http/                 # HTTP handlers; thin; delegates to domain
│       ├── handler.go
│       └── middleware.go
├── migrations/               # numbered SQL migration files
├── Dockerfile
└── cloudbuild.yaml
```

This follows a **ports and adapters (hexagonal)** architecture. Domain logic has zero dependencies on infrastructure — it imports nothing from `adapters/`. This makes unit tests fast and the LLM adapter swappable without touching domain logic.

### Services at a Glance

| Service | Package (personal build) | Responsibility |
|---|---|---|
| Case Management | `internal/casemanagement` | Case CRUD, state machine, analyst queues |
| Document Service | `internal/document` | Signed URLs, doc metadata, upload confirmation |
| Risk Analysis | `internal/riskanalysis` | LLM integration, scoring, provenance |
| Audit Service | `internal/audit` | Append-only event consumer and log writer |
| Notification Service | `internal/notification` | Email/webhook dispatch on case events |

---

## 2. Case Management Service

### 2.1 Responsibilities

- Own the `cases` and `case_status_history` tables
- Enforce all state machine transition rules
- Maintain analyst assignment queues
- Apply escalation routing rules based on risk score
- Publish `case.status_changed` events via the outbox pattern
- Consume `analysis.completed` events to update `risk_score` and `risk_level` on a case

### 2.2 State Machine Implementation

The state machine is the core domain object — implemented as a pure function. Given the current status and the requested transition, it returns the new status or an error. No infrastructure, no DB, fully unit-testable.

```go
// domain/case.go

type Status string

const (
    StatusSubmitted             Status = "SUBMITTED"
    StatusDocsReceived          Status = "DOCS_RECEIVED"
    StatusAnalysisInProgress    Status = "ANALYSIS_IN_PROGRESS"
    StatusAnalysisComplete      Status = "ANALYSIS_COMPLETE"
    StatusAnalysisError         Status = "ANALYSIS_ERROR"
    StatusPendingReview         Status = "PENDING_REVIEW"
    StatusUnderReview           Status = "UNDER_REVIEW"
    StatusApproved              Status = "APPROVED"
    StatusRejected              Status = "REJECTED"
    StatusEscalated             Status = "ESCALATED"
    StatusEscalationReview      Status = "ESCALATION_REVIEW"
    StatusPendingAdditionalInfo Status = "PENDING_ADDITIONAL_INFO"
)

type Transition struct {
    From      Status
    To        Status
    AllowedBy []ActorType
}

var permittedTransitions = []Transition{
    {StatusSubmitted, StatusDocsReceived, []ActorType{ActorTypeService}},
    {StatusDocsReceived, StatusAnalysisInProgress, []ActorType{ActorTypeService}},
    {StatusAnalysisInProgress, StatusAnalysisComplete, []ActorType{ActorTypeService}},
    {StatusAnalysisInProgress, StatusAnalysisError, []ActorType{ActorTypeService}},
    {StatusAnalysisComplete, StatusPendingReview, []ActorType{ActorTypeService}},
    {StatusPendingReview, StatusUnderReview, []ActorType{ActorTypeHuman}},
    {StatusUnderReview, StatusApproved, []ActorType{ActorTypeHuman}},
    {StatusUnderReview, StatusRejected, []ActorType{ActorTypeHuman}},
    {StatusUnderReview, StatusEscalated, []ActorType{ActorTypeHuman, ActorTypeService}},
    {StatusEscalated, StatusEscalationReview, []ActorType{ActorTypeHuman}},
    {StatusEscalationReview, StatusApproved, []ActorType{ActorTypeHuman}},
    {StatusEscalationReview, StatusRejected, []ActorType{ActorTypeHuman}},
    {StatusUnderReview, StatusPendingAdditionalInfo, []ActorType{ActorTypeHuman}},
    {StatusEscalationReview, StatusPendingAdditionalInfo, []ActorType{ActorTypeHuman}},
    {StatusPendingAdditionalInfo, StatusSubmitted, []ActorType{ActorTypeService}},
}

func (c *Case) Transition(to Status, actor Actor) error {
    for _, t := range permittedTransitions {
        if t.From == c.Status && t.To == to && t.allowedFor(actor.Type) {
            c.Status = to
            c.Version++
            return nil
        }
    }
    return ErrInvalidTransition{From: c.Status, To: to}
}
```

The state machine is tested exhaustively with a table-driven test covering every valid and invalid transition for every actor type combination.

### 2.3 Optimistic Concurrency Control

The repository adapter executes transitions as a single atomic SQL statement:

```go
// adapters/postgres/case_repo.go

func (r *CaseRepository) ApplyTransition(ctx context.Context, caseID uuid.UUID, expectedVersion int, update CaseUpdate) error {
    result, err := r.db.ExecContext(ctx, `
        UPDATE cases
           SET status      = $1,
               risk_score  = COALESCE($2, risk_score),
               risk_level  = COALESCE($3, risk_level),
               assigned_to = COALESCE($4, assigned_to),
               updated_at  = NOW(),
               version     = version + 1
         WHERE id      = $5
           AND version = $6
    `, update.Status, update.RiskScore, update.RiskLevel, update.AssignedTo, caseID, expectedVersion)

    if err != nil {
        return fmt.Errorf("update case: %w", err)
    }
    if n, _ := result.RowsAffected(); n == 0 {
        return ErrVersionConflict{CaseID: caseID, ExpectedVersion: expectedVersion}
    }
    return nil
}
```

The handler translates `ErrVersionConflict` to HTTP 409 Conflict. The UI retries with a refreshed GET to obtain the current version.

### 2.4 Analyst Queue Assignment

When a case reaches `ANALYSIS_COMPLETE`, it is auto-assigned to a queue based on risk level:

```go
func assignQueue(riskLevel RiskLevel) Queue {
    switch riskLevel {
    case RiskLevelCritical, RiskLevelHigh:
        return QueueSeniorAnalyst
    default:
        return QueueAnalyst
    }
}
```

For `CRITICAL` cases, a separate `case.critical_escalation` event is also published, triggering an immediate notification to the Compliance Manager independently of normal workflow events.

### 2.5 Key API Handler Details

**POST /v1/cases/{caseId}/decisions**

```
Request:
{
  "action": "ESCALATE",
  "reason": "Subject appears on third-party PEP list referenced in AI analysis",
  "version": 7
}

Response 200: { "case": { ...updated case object... } }
Response 409: version conflict — body includes current_version for client retry
Response 422: action not permitted for caller's role or current case status
```

`reason` is mandatory. The service rejects empty strings — this is a compliance requirement, not a convenience check.

### 2.6 Outbox Publisher

After every successful state transition, the repository writes an outbox row in the same transaction:

```go
func (r *CaseRepository) ApplyTransitionWithOutbox(ctx context.Context, tx *sql.Tx,
    caseID uuid.UUID, expectedVersion int, update CaseUpdate, event OutboxEvent) error {

    if err := r.applyTransitionTx(ctx, tx, caseID, expectedVersion, update); err != nil {
        return err
    }

    _, err := tx.ExecContext(ctx, `
        INSERT INTO outbox (id, topic, event_type, payload, created_at)
        VALUES ($1, $2, $3, $4, NOW())
    `, uuid.New(), event.Topic, event.Type, event.Payload)
    return err
}

---

## 3. Document Service

### 3.1 Responsibilities

- Generate pre-signed upload URLs for direct client-to-object-storage uploads
- Record document metadata on upload confirmation
- Verify checksum on confirmation to detect in-transit corruption
- Publish `document.uploaded` events when all required document types for a case are present
- Generate pre-signed download URLs for analyst document viewing

### 3.2 Upload Flow

The client never uploads through the service — it uploads directly to object storage using a pre-signed URL. The service acts as a metadata coordinator only:

```
Client                Document Service              Object Storage
  │                        │                              │
  │  POST /documents        │                              │
  │────────────────────────►│                              │
  │                         │  generate pre-signed PUT URL │
  │                         │─────────────────────────────►│
  │                         │◄─────────────────────────────│
  │                         │  INSERT documents(status=PENDING)
  │◄────────────────────────│                              │
  │  201 { doc_id, url }    │                              │
  │                         │                              │
  │  PUT {signed_url} (file bytes direct to storage)       │
  │────────────────────────────────────────────────────────►
  │◄────────────────────────────────────────────────────────
  │                         │                              │
  │  PUT /documents/{id}/confirm                           │
  │  { checksum_sha256 }    │                              │
  │────────────────────────►│                              │
  │                         │  HEAD object (verify exists) │
  │                         │─────────────────────────────►│
  │                         │◄─────────────────────────────│
  │                         │  UPDATE documents SET status=UPLOADED
  │                         │  check if all required types present
  │                         │  if yes: publish document.uploaded via outbox
  │◄────────────────────────│                              │
  │  200 { document }       │                              │
```

### 3.3 Checksum Verification

On confirmation, the client-supplied `checksum_sha256` is compared against the object storage HEAD metadata. Mismatch → 422, document status set to `REJECTED`, upload URL invalidated. The client must start a new upload intent.

### 3.4 Required Document Completion Check

```go
func (s *DocumentService) checkCompletionAndPublish(ctx context.Context, tx *sql.Tx, caseID uuid.UUID) error {
    required, err := s.caseRepo.GetRequiredDocumentTypes(ctx, caseID)
    if err != nil {
        return err
    }
    uploaded, err := s.docRepo.GetUploadedDocumentTypes(ctx, tx, caseID)
    if err != nil {
        return err
    }

    if len(setDifference(required, uploaded)) > 0 {
        return nil // not ready yet; no event
    }

    return s.outboxRepo.Insert(ctx, tx, OutboxEvent{
        Topic:   "document-events",
        Type:    "document.all_required_uploaded",
        Payload: DocumentsReadyPayload{CaseID: caseID},
    })
}
```

This function is called on every successful upload confirmation and is idempotent — the outbox table has a unique constraint on `(case_id, event_type)` for this event type, preventing duplicate triggers.

### 3.5 Signed URL Configuration

| URL Type | HTTP Method | Expiry | Notes |
|---|---|---|---|
| Upload URL | PUT | 15 minutes | Single-use; object storage enforces this |
| Download URL | GET | 5 minutes | Short expiry limits exposure if URL is leaked |

Signed URLs are generated using the service's own credentials. No other service can generate document URLs.

---

## 4. Risk Analysis Service

### 4.1 Responsibilities

- Subscribe to `document.all_required_uploaded` events
- Assemble the analysis payload (document metadata + subject info + document content)
- Call the LLM API with a pinned, versioned prompt
- Parse and validate the structured JSON response against a schema
- Persist the full analysis record with provenance (model ID, prompt version, raw LLM output)
- Update the case risk score via the Case Management Service REST API
- Handle LLM failures with retries; route to DLQ after exhausting attempts

### 4.2 LLM Adapter (Ports and Adapters)

The domain layer calls a `RiskAnalysisPort` interface. The production adapter targets Vertex AI; a mock is used in tests. Swapping providers requires changing only the adapter.

```go
// ports/ports.go

type RiskAnalysisPort interface {
    Analyse(ctx context.Context, req AnalysisRequest) (*AnalysisResult, error)
}

type AnalysisRequest struct {
    CaseID        uuid.UUID
    SubjectType   string
    Documents     []DocumentContent
    PromptVersion string
}

type AnalysisResult struct {
    RiskScore         float64
    RiskLevel         string
    ComplianceSummary string
    MissingDocuments  []string
    RiskFactors       []RiskFactor
    RecommendedAction string
    Confidence        float64
    RawResponse       json.RawMessage
    ProcessingTimeMs  int
}
```

### 4.3 Retry Strategy

The Risk Analysis Service implements **circuit-breaker + exponential backoff** for LLM calls:

```
Per-delivery attempt:
  Attempt 1: immediate
  Attempt 2: wait 5s
  Attempt 3: wait 20s
  (max 3 attempts per Pub/Sub delivery)

Pub/Sub delivery retries: 5 total
Combined max LLM calls per message: 15 before DLQ
```

The circuit breaker opens after 5 consecutive LLM failures within a 60-second window. While open, incoming messages are immediately NACKed (triggering Pub/Sub redelivery backoff) rather than queued inside the process — this prevents memory pressure and lets the message queue manage backpressure.

```go
// adapters/vertexai/circuit_breaker.go

type CircuitBreaker struct {
    mu              sync.Mutex
    failureCount    int
    lastFailureTime time.Time
    state           State // CLOSED, OPEN, HALF_OPEN
    threshold       int
    resetTimeout    time.Duration
}

func (cb *CircuitBreaker) Allow() bool {
    cb.mu.Lock()
    defer cb.mu.Unlock()
    switch cb.state {
    case StateClosed:
        return true
    case StateOpen:
        if time.Since(cb.lastFailureTime) > cb.resetTimeout {
            cb.state = StateHalfOpen
            return true
        }
        return false
    case StateHalfOpen:
        return true
    }
    return false
}
```

### 4.4 Concurrency Control

Each instance processes up to 5 concurrent LLM requests, enforced via a buffered semaphore channel:

```go
type Worker struct {
    sem chan struct{}
}

func NewWorker(concurrency int) *Worker {
    return &Worker{sem: make(chan struct{}, concurrency)}
}

func (w *Worker) Process(ctx context.Context, msg *pubsub.Message) {
    w.sem <- struct{}{}
    defer func() { <-w.sem }()
    // ... process message
}
```

With 2 minimum instances × 5 concurrent = 10 simultaneous analyses at baseline. At peak (8 instances × 5) = 40.

### 4.5 Analysis Provenance

Every analysis record stores full provenance for regulatory defence:

| Field | Purpose |
|---|---|
| `model_id` | Exact model version — enables regression analysis if the model is updated |
| `prompt_version` | Semver of the prompt template — enables audit of which prompt produced a given score |
| `document_ids[]` | Exact set of documents analysed — enables re-analysis when new documents are added |
| `raw_llm_response` | Full model output JSON — enables human review of model reasoning |
| `confidence` | Model-reported confidence — enables filtering of low-confidence analyses for human review |

---

## 5. Audit Service

### 5.1 Responsibilities

- Subscribe to all event topics (case-events, document-events, analysis-events)
- Write every consumed event as an immutable audit record
- Serve read-only audit log queries for compliance reporting

### 5.2 Consumer Design

The Audit Service is a **pure consumer** — it never publishes events, never makes external API calls (other than the database write), and has no synchronous HTTP endpoints beyond the audit query API.

```go
// internal/consumer/consumer.go

type AuditConsumer struct {
    auditRepo        AuditRepository
    idempotencyStore IdempotencyStore
}

func (c *AuditConsumer) Handle(ctx context.Context, msg *pubsub.Message) {
    defer msg.Ack() // always ack; do not let poison messages block the subscription

    var envelope EventEnvelope
    if err := json.Unmarshal(msg.Data, &envelope); err != nil {
        log.Error(ctx, "malformed event envelope; discarding", "message_id", msg.ID)
        return // ack to prevent infinite redelivery of unparseable messages
    }

    key := fmt.Sprintf("audit:%s", envelope.EventID)
    if c.idempotencyStore.Exists(ctx, key) {
        return // already processed; ack silently
    }

    if err := c.auditRepo.Insert(ctx, toAuditRecord(envelope)); err != nil {
        msg.Nack() // transient DB error; let Pub/Sub retry
        log.Error(ctx, "failed to write audit record", "event_id", envelope.EventID, "error", err)
        return
    }

    c.idempotencyStore.Set(ctx, key, 24*time.Hour)
}
```

**Poison message handling**: A permanently unparseable message is ACKed (not NACKed) to prevent infinite redelivery. The DLQ is monitored by ops; the audit query can identify gaps if needed.

### 5.3 Audit Query API

```
GET /v1/audit?entity_id={uuid}&entity_type=CASE&from=2026-06-01T00:00:00Z&to=2026-06-30T23:59:59Z&cursor=&limit=100

Response 200:
{
  "events": [
    {
      "id": "uuid",
      "event_type": "case.status_changed",
      "entity_type": "CASE",
      "entity_id": "uuid",
      "actor_id": "analyst@company.com",
      "actor_type": "HUMAN",
      "action": "TRANSITION",
      "before_state": { "status": "PENDING_REVIEW" },
      "after_state":  { "status": "UNDER_REVIEW" },
      "occurred_at": "2026-06-24T10:30:00Z"
    }
  ],
  "next_cursor": "opaque-cursor-string"
}
```

The query uses partition pruning — `from`/`to` timestamps target only relevant monthly partition(s), keeping query time constant regardless of total table size.

---

## 6. Notification Service

### 6.1 Responsibilities

- Subscribe to `case.status_changed` and `analysis.completed` events
- Determine which notification rules apply based on event type and case metadata
- Dispatch email notifications via an external email API
- Deduplicate notifications idempotently

### 6.2 Notification Rules

```go
var notificationRules = []NotificationRule{
    {EventType: "case.status_changed", ToStatus: "UNDER_REVIEW",
     Recipient: RecipientAssignedAnalyst, Template: "case-claimed"},
    {EventType: "analysis.completed",
     Recipient: RecipientAssignedAnalyst, Template: "analysis-ready"},
    {EventType: "case.status_changed", ToStatus: "ESCALATED",
     Recipient: RecipientSeniorAnalystQueue, Template: "case-escalated"},
    {EventType: "case.critical_escalation",
     Recipient: RecipientComplianceManager, Template: "critical-escalation"},
}
```

### 6.3 Idempotency

Deduplication key: `notify:{event_id}:{recipient}`. If the same event is delivered twice, the second delivery finds the key in the idempotency store and returns without dispatching a duplicate notification.

---

## 7. Shared Infrastructure

### 7.1 Database Connection Management

All services connect to the database via the **Cloud SQL Auth Proxy** (sidecar container). The proxy handles IAM-based authentication, TLS, and connection encryption — the application connects over a Unix domain socket with no password.

Connection pool configuration (per instance):

| Setting | Value | Rationale |
|---|---|---|
| Min connections | 2 | Avoid cold connection on first request |
| Max connections | 10 | Stay within Cloud SQL instance connection limit |
| Max idle time | 5 minutes | Release unused connections promptly |
| Max connection lifetime | 30 minutes | Prevents stale connections after DB failover |

### 7.2 Idempotency Store

The idempotency store is backed by a **PostgreSQL table** (personal project) — no Redis dependency.

```go
// internal/idempotency/store.go

func (s *DBStore) CheckAndSet(ctx context.Context, key string, ttl time.Duration) (alreadyExists bool, err error) {
    result, err := s.db.ExecContext(ctx, `
        INSERT INTO idempotency_keys (key, service, expires_at)
        VALUES ($1, $2, NOW() + $3::interval)
        ON CONFLICT (key) DO NOTHING
    `, key, s.service, ttl.String())
    if err != nil {
        return false, err
    }
    n, _ := result.RowsAffected()
    return n == 0, nil // 0 rows inserted = key already existed
}
```

### 7.3 Outbox Relay

The outbox relay runs as a goroutine within each publishing service:

```go
// internal/outbox/relay.go

func (r *Relay) Run(ctx context.Context) {
    ticker := time.NewTicker(500 * time.Millisecond)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            if err := r.publishPending(ctx); err != nil {
                log.Error(ctx, "outbox relay error", "error", err)
            }
        }
    }
}

func (r *Relay) publishPending(ctx context.Context) error {
    rows, err := r.db.QueryContext(ctx, `
        SELECT id, topic, event_type, payload
          FROM outbox
         WHERE published = false
         ORDER BY created_at
         LIMIT 100
    `)
    // publish each row to Pub/Sub, then mark published = true
}
```

Processes at most 100 rows per 500ms tick. At 7 events/sec peak throughput, this is well within capacity. Outbox table depth is monitored as a metric.

### 7.4 HTTP Middleware Stack

Every service applies the same middleware chain in order:

```
Request → [Panic Recovery] → [Request ID] → [Structured Logger] → [JWT Verify] → [RBAC] → [Handler]
```

```go
func Chain(handler http.Handler, middlewares ...Middleware) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        handler = middlewares[i](handler)
    }
    return handler
}
```

The JWT middleware validates signature against the identity provider's public key set (fetched at startup, refreshed every hour), validates `exp`/`iat`/`aud` claims, and extracts the principal ID and roles into the request context.

### 7.5 Health Check Endpoints

All services expose:

```
GET /healthz   → liveness probe  (200 always if process is running)
GET /readyz    → readiness probe (200 only if DB connection pool is reachable)
```

A new instance failing its readiness probe does not receive requests, preventing cold-start errors from reaching users.

---

## 8. Database Schema (Full)

```sql
-- ============================================================
-- CASE MANAGEMENT SERVICE SCHEMA
-- ============================================================

CREATE TYPE case_status AS ENUM (
    'SUBMITTED', 'DOCS_RECEIVED', 'ANALYSIS_IN_PROGRESS',
    'ANALYSIS_COMPLETE', 'ANALYSIS_ERROR', 'PENDING_REVIEW',
    'UNDER_REVIEW', 'APPROVED', 'REJECTED', 'ESCALATED',
    'ESCALATION_REVIEW', 'PENDING_ADDITIONAL_INFO'
);
CREATE TYPE subject_type AS ENUM ('INDIVIDUAL', 'CORPORATE');
CREATE TYPE risk_level   AS ENUM ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL');
CREATE TYPE actor_type   AS ENUM ('HUMAN', 'SERVICE');

CREATE TABLE cases (
    id               UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    reference_number VARCHAR(20)  UNIQUE NOT NULL,
    subject_type     subject_type NOT NULL,
    subject_name     BYTEA        NOT NULL,      -- AES-256 encrypted
    subject_id       BYTEA        NOT NULL,      -- AES-256 encrypted
    status           case_status  NOT NULL DEFAULT 'SUBMITTED',
    risk_score       DECIMAL(5,2),
    risk_level       risk_level,
    assigned_to      VARCHAR(255),
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    version          INTEGER      NOT NULL DEFAULT 1
);
CREATE INDEX idx_cases_queue ON cases (status, assigned_to, created_at DESC);
CREATE INDEX idx_cases_risk  ON cases (status, risk_level, created_at DESC);

CREATE TABLE case_status_history (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id     UUID        NOT NULL REFERENCES cases(id),
    from_status case_status,
    to_status   case_status NOT NULL,
    actor_id    VARCHAR(255) NOT NULL,
    actor_type  actor_type  NOT NULL,
    reason      TEXT,
    metadata    JSONB,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_case_history_case ON case_status_history (case_id, occurred_at);

CREATE TABLE outbox (
    id           UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    topic        VARCHAR(100) NOT NULL,
    event_type   VARCHAR(100) NOT NULL,
    payload      JSONB        NOT NULL,
    published    BOOLEAN      NOT NULL DEFAULT false,
    published_at TIMESTAMPTZ,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (case_id, event_type)   -- prevents duplicate completion events
);
CREATE INDEX idx_outbox_unpublished ON outbox (created_at) WHERE published = false;

-- ============================================================
-- DOCUMENT SERVICE SCHEMA
-- ============================================================

CREATE TYPE doc_status AS ENUM ('PENDING', 'UPLOADED', 'VERIFIED', 'REJECTED');

CREATE TABLE documents (
    id              UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id         UUID         NOT NULL,
    document_type   VARCHAR(60)  NOT NULL,
    storage_uri     TEXT         NOT NULL,
    file_name       VARCHAR(255) NOT NULL,
    content_type    VARCHAR(100),
    file_size_bytes BIGINT,
    checksum_sha256 CHAR(64),
    status          doc_status   NOT NULL DEFAULT 'PENDING',
    uploaded_by     VARCHAR(255) NOT NULL,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_documents_case      ON documents (case_id, created_at);
CREATE INDEX idx_documents_case_type ON documents (case_id, document_type);

-- ============================================================
-- RISK ANALYSIS SERVICE SCHEMA
-- ============================================================

CREATE TYPE recommended_action AS ENUM ('APPROVE', 'ESCALATE', 'REJECT', 'REQUEST_DOCS');

CREATE TABLE risk_analyses (
    id                 UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id            UUID         NOT NULL,
    document_ids       UUID[]       NOT NULL,
    model_id           VARCHAR(100) NOT NULL,
    prompt_version     VARCHAR(20)  NOT NULL,
    risk_score         DECIMAL(5,2) NOT NULL,
    risk_level         risk_level   NOT NULL,
    compliance_summary TEXT         NOT NULL,
    missing_documents  TEXT[],
    risk_factors       JSONB        NOT NULL,
    recommended_action recommended_action,
    confidence         DECIMAL(4,3),
    raw_llm_response   JSONB,
    processing_time_ms INTEGER,
    created_at         TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_analyses_case ON risk_analyses (case_id, created_at DESC);

-- ============================================================
-- AUDIT SERVICE SCHEMA
-- ============================================================

CREATE TABLE audit_logs (
    id           UUID         NOT NULL DEFAULT gen_random_uuid(),
    event_type   VARCHAR(100) NOT NULL,
    entity_type  VARCHAR(50)  NOT NULL,
    entity_id    UUID         NOT NULL,
    actor_id     VARCHAR(255) NOT NULL,
    actor_type   actor_type   NOT NULL,
    action       VARCHAR(100) NOT NULL,
    before_state JSONB,
    after_state  JSONB,
    metadata     JSONB,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_logs_2026_06 PARTITION OF audit_logs
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

CREATE INDEX idx_audit_entity  ON audit_logs (entity_type, entity_id, created_at);
CREATE INDEX idx_audit_actor   ON audit_logs (actor_id, created_at);
CREATE INDEX idx_audit_created ON audit_logs (created_at);

-- ============================================================
-- SHARED: IDEMPOTENCY KEYS
-- ============================================================

CREATE TABLE idempotency_keys (
    key        VARCHAR(255) PRIMARY KEY,
    service    VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ  NOT NULL
);
CREATE INDEX idx_idempotency_expiry ON idempotency_keys (expires_at);
```

---

## 9. LLM Prompt Design

### 9.1 Prompt Versioning

Prompts are stored as versioned files in the repository under `prompts/`. The active version is configured via environment variable. The prompt version is recorded with every analysis for audit and regression purposes.

```
prompts/
├── v1.0.0/
│   ├── system.txt
│   └── user_template.txt
└── v1.1.0/
    ├── system.txt
    └── user_template.txt
```

### 9.2 System Prompt (v1.0.0)

```
You are a senior KYC/AML compliance analyst with expertise in regulatory requirements
for financial institutions. Your role is to analyse identity documents and assess the
compliance risk of a customer onboarding case.

You must be objective, evidence-based, and conservative: when evidence is ambiguous,
err toward higher risk.

You must respond with ONLY a JSON object matching the exact schema below.

Output schema:
{
  "risk_score": <integer 0-100>,
  "risk_level": <"LOW" | "MEDIUM" | "HIGH" | "CRITICAL">,
  "compliance_summary": <string, 2-4 sentences, plain English>,
  "missing_documents": [<document_type_string>, ...],
  "risk_factors": [
    {
      "factor": <string, e.g. "PEP_EXPOSURE" | "HIGH_RISK_JURISDICTION" | "EXPIRED_DOCUMENT">,
      "severity": <"LOW" | "MEDIUM" | "HIGH">,
      "evidence": <string, direct quote or observation from documents>
    }
  ],
  "recommended_action": <"APPROVE" | "ESCALATE" | "REJECT" | "REQUEST_DOCS">,
  "confidence": <float 0.0-1.0>
}

Risk score calibration:
  0-30:   Low risk. Documents complete, consistent, no adverse flags.
  31-70:  Medium risk. Minor inconsistencies or one moderate risk factor.
  71-90:  High risk. Significant risk factors present; senior review required.
  91-100: Critical risk. Strong adverse indicators; immediate escalation required.
```

### 9.3 Response Validation

The LLM response is validated against a JSON schema before persisting. Validation failures are treated as transient errors and trigger a retry. After 3 consecutive validation failures for the same case, the case transitions to `ANALYSIS_ERROR` and an ops alert fires.

```go
var analysisResponseSchema = &jsonschema.Schema{
    Type: "object",
    Required: []string{"risk_score", "risk_level", "compliance_summary",
                        "risk_factors", "recommended_action", "confidence"},
    Properties: map[string]*jsonschema.Schema{
        "risk_score":          {Type: "integer", Minimum: ptr(0.0), Maximum: ptr(100.0)},
        "risk_level":          {Type: "string", Enum: []any{"LOW", "MEDIUM", "HIGH", "CRITICAL"}},
        "recommended_action":  {Type: "string", Enum: []any{"APPROVE", "ESCALATE", "REJECT", "REQUEST_DOCS"}},
        "confidence":          {Type: "number", Minimum: ptr(0.0), Maximum: ptr(1.0)},
    },
}
```

---

## 10. IAM Policy Design

### 10.1 Service Accounts

| Service Account | Permissions |
|---|---|
| `sa-case-mgmt` | Cloud SQL (case schema read/write); Pub/Sub Publisher (case-events) |
| `sa-document-svc` | Cloud Storage (write `docs/` prefix); Cloud SQL (documents schema read/write); Pub/Sub Publisher (document-events) |
| `sa-risk-analysis` | Cloud SQL (risk_analysis schema read/write); Vertex AI Predictor; Pub/Sub Subscriber (document-events); Pub/Sub Publisher (analysis-events) |
| `sa-audit-svc` | Cloud SQL (audit_logs INSERT ONLY); Pub/Sub Subscriber (all topics) |
| `sa-notify-svc` | Pub/Sub Subscriber (case-events, analysis-events); Secret Manager (read email API key) |

### 10.2 Human Roles

```
roles/risk-review.analyst:
  - cases.list (own queue)
  - cases.get
  - cases.claim
  - cases.decide (LOW/MEDIUM cases)
  - documents.view (own cases)

roles/risk-review.senior-analyst:
  - inherits risk-review.analyst
  - cases.list (escalation queue)
  - cases.decide (any risk level)

roles/risk-review.manager:
  - cases.list (all)
  - cases.get (all)
  - audit.query
  - analysis.retry
```

### 10.3 Database Permissions

The audit service account is granted INSERT on `audit_logs` only — no UPDATE, DELETE, or SELECT beyond designated audit query roles. This is enforced at the PostgreSQL role level, not application logic. Even a compromised audit service cannot alter past records.

---

## 11. Error Handling Contract

### 11.1 HTTP Error Format (RFC 9457)

```json
{
  "type": "https://platform.internal/errors/{error-slug}",
  "title": "Human-readable error title",
  "status": 409,
  "detail": "Specific detail about what went wrong",
  "instance": "/v1/cases/01921f7b-4c22-7d3a-8e41-f0c3a2d1b5e9",
  "trace_id": "abc123def456",
  "extensions": {
    "current_version": 8,
    "retry_after_seconds": 30
  }
}
```

### 11.2 Error Code Reference

| HTTP Status | Error Slug | Cause |
|---|---|---|
| 400 | `invalid-request` | Missing required fields, invalid enum value |
| 401 | `unauthenticated` | Missing or invalid JWT |
| 403 | `forbidden` | Valid JWT but insufficient role |
| 404 | `not-found` | Case, document, or analysis does not exist |
| 409 | `version-conflict` | Optimistic lock failure; client should refresh and retry |
| 409 | `case-already-claimed` | Another analyst claimed the case first |
| 409 | `invalid-transition` | Requested state transition not permitted from current state |
| 422 | `checksum-mismatch` | Document upload checksum does not match |
| 429 | `rate-limit-exceeded` | Too many requests; includes `retry_after_seconds` |
| 503 | `service-unavailable` | Upstream dependency temporarily unavailable; safe to retry |

### 11.3 Client Retry Guidance

| Error | Retry? | Notes |
|---|---|---|
| 4xx (except 409 conflict, 429) | No | Client error; retrying with same input will fail again |
| 409 version-conflict | Yes | Refresh resource with GET, then resubmit with current version |
| 429 | Yes, after `retry_after_seconds` | Use value from response |
| 503 | Yes, exponential backoff | Service temporarily unavailable; safe to retry |

---

## 12. Testing Strategy

### 12.1 Unit Tests

- **Domain logic** (state machine, queue routing, risk factor parsing): pure functions, no mocks, 100% coverage target
- **HTTP handlers**: use `httptest.NewRecorder`; mock the service layer via interface
- **LLM adapter**: mock the Vertex AI client; test prompt assembly and response parsing
- **Outbox relay**: mock the Pub/Sub publisher; assert correct messages published for each DB row

### 12.2 Integration Tests

- **Repository tests**: run against a real PostgreSQL instance (Docker Compose in CI); test OCC, indexes, and idempotency key behaviour
- **Pub/Sub consumer tests**: use the Pub/Sub emulator; test NACK on DB failure, idempotency on duplicate delivery
- **End-to-end flow test**: full case lifecycle from creation → document upload → analysis (mocked LLM) → review → decision; validates state machine, outbox events, and audit records

### 12.3 Load Tests

- **Target**: 3× peak throughput (300 API req/min, 45 document uploads/min, 6 LLM analyses/min)
- **Tool**: k6 with staged ramp-up
- **Success criteria**: p99 latency within NFR targets; zero 5xx responses during steady state

### 12.4 Key Failure Scenario Tests

| Scenario | Test Method | Expected Behaviour |
|---|---|---|
| LLM returns 429 | Inject mock 429 | Circuit breaker opens; messages NACKed; retry after reset timeout |
| Outbox relay crash | Kill relay goroutine | Events accumulate in outbox; relay restarts and drains without duplicates (idempotency) |
| Pub/Sub message delivered twice | Publish same message ID twice | Consumer detects idempotency key; second delivery is a no-op |
| Two analysts claim same case simultaneously | Concurrent POST /claim | One succeeds (200); other gets 409 with current claimer |
