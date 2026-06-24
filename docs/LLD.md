# Low-Level Design
## Risk Review Platform — AI-Assisted KYC/AML Compliance & Case Management

**Version**: 0.1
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
