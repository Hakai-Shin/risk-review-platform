# Low-Level Design
## Risk Review Platform — AI-Assisted KYC/AML Compliance & Case Management

**Version**: 0.3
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
