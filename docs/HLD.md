# High-Level Design
## Risk Review Platform — AI-Assisted KYC/AML Compliance & Case Management

**Version**: 0.1
**Date**: June 2026
**Status**: Draft

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Functional Requirements](#2-functional-requirements)
3. [Non-Functional Requirements](#3-non-functional-requirements)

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
