# Software Architecture Document – IMRS

CMU-SE 403 | Phan Thanh Hoàng | MSSV 29219121356 | Status: Proposal consolidated from Labs 1–6


## Executive Summary

The Intelligent Medical Record System (IMRS) is a proposed internal hospital platform designed to help clinicians process unstructured medical records and retrieve relevant knowledge from internal treatment protocols. It supports medical document upload, Named Entity Recognition (NER), Speech-to-Text (STT), and AI-assisted retrieval through Retrieval-Augmented Generation (RAG).

**Expected benefits:** IMRS aims to reduce manual effort in reviewing medical documents, improve access to internal clinical knowledge, and support more consistent information retrieval. It assists clinicians and does not replace professional medical judgment.

**Proposed solution:** The system uses an on-premises architecture. Medical PDFs are parsed, chunked, processed for personally identifiable information (PII), embedded internally, and indexed in a self-hosted Qdrant vector store. At query time, authenticated users are subject to server-side authorization and metadata pre-filtering before permitted context is sent to an internal Large Language Model (LLM).

**Main risks:** The primary risks include unauthorized access to patient records, sensitive data exposure, inaccurate AI-generated responses, and GPU capacity limitations. Proposed controls include patient- and tenant-scoped authorization, final permission checks, internal-only processing, audit logging, clinician oversight, and performance testing.

**Budget and schedule:** The project has a maximum budget constraint of USD 15,000 and a four-month implementation period. It is designed around one NVIDIA RTX 4090 GPU with 24GB VRAM. Detailed cost allocation and milestone planning require confirmation during project planning.

**Management decision:** IMRS remains an architecture proposal consolidated from Labs 1–6. Management approval, clinical review, security validation, and performance benchmarking are required before production deployment. The Lab 1 TTFT p95 target of 1.5 seconds is an assumption, not a measured production result.


## 1. Introduction & Goals

Purpose: assist clinicians with unstructured medical records and internal protocol knowledge.

Stakeholders: doctors, hospital IT, clinical/protocol owners, security/privacy and operations.

Quality goals: performance, security, availability, modifiability and auditability.

## 2. Constraints

| Constraint | Value / status |
| --- | --- |
| Data locality | Patient data, PDFs and sensitive embeddings remain in hospital network |
| Corpus | Approximately 5,000 internal PDFs |
| Concurrent workload | 100 concurrent connections in Lab 1 scenario |
| GPU | One NVIDIA RTX 4090, 24GB VRAM |
| Performance | TTFT p95 ≤1.5s; errors/timeouts ≤1%; 1.5s explicitly an assumption in Lab 1 |
| Budget / schedule | USD 15,000 maximum; four months |
| Evidence | Architecture diagrams and estimates are not benchmark or deployment proof |

## 3. Context & Scope

```mermaid
flowchart LR
 Doctor[Doctor] --> IMRS[IMRS]
 Admin[Hospital IT Admin] --> IMRS
 HIS[Hospital Information System] <--> IMRS
 Docs[Internal protocol documents] --> IMRS
 IMRS --> Audit[Audit and monitoring]
```

In scope: authentication, upload, NER/STT, internal RAG, LLM serving, fallback, audit and agent guardrails.

HIS synchronization is an assumption to confirm. External cloud processing of sensitive documents/embeddings is excluded.

## 4. Solution Strategy

| Concern | Strategy |
| --- | --- |
| Data locality | Self-host Qdrant, embedding and LLM inference internally |
| RAG authorization | Server-side AccessPolicy, metadata pre-filter and final check |
| Modifiability | Embedding/model adapters and versioned artifacts |
| Availability | Circuit breaker, fallback and degraded response |
| Performance | Dynamic batching, bounded queue and streaming |
| Audio STT | RabbitMQ asynchronous worker |
| Agent safety | ExecutionGovernor, ToolPolicyEnforcer, sandbox and physician approval |
| Audit | Structured events with request/model/prompt/source IDs; minimize raw PII |

## 5. Building Block View

Containers: Web App, API Gateway, IMRS Backend (Python/FastAPI), LLM Serving Gateway, Qdrant, PostgreSQL, RabbitMQ and Redis ResponseCache.

RAG ingestion:

PDF Store → DocumentParser → Chunker → PIIRedactor → internal EmbeddingService → Qdrant.

Query:

Authenticated user → AccessPolicy → QueryOrchestrator → EmbeddingService/VectorDBConnector → Qdrant metadata pre-filter → final authorization check → PromptBuilder → internal LLM.

Redis cache keys must include authorization scope and version context.

## 6. Runtime View

### RAG query

```mermaid
sequenceDiagram
 actor Doctor
 participant API as API Gateway
 participant Policy as AccessPolicy
 participant RAG as QueryOrchestrator
 participant Vector as Qdrant
 participant LLM as LLM Serving Gateway
 Doctor->>API: Ask protocol question
 API->>Policy: Validate identity and scope
 Policy-->>API: Authorized scope
 API->>RAG: Query and trusted scope
 RAG->>Vector: Embed and metadata pre-filter
 Vector-->>RAG: Permitted passages and source IDs
 RAG->>Policy: Final authorization check
 Policy-->>RAG: Allow / deny
 RAG->>LLM: Prompt with permitted context
 LLM-->>Doctor: Stream answer and citations
```

### Asynchronous STT

```mermaid
sequenceDiagram
 actor Doctor
 participant Gateway as API Gateway
 participant MQ as RabbitMQ
 participant Worker as Transcription Worker
 participant DB as PostgreSQL
 Doctor->>Gateway: POST /audio/upload
 Gateway->>MQ: Publish audio_uploaded
 MQ-->>Gateway: Acknowledge
 Gateway-->>Doctor: 202 Accepted
 MQ->>Worker: Dequeue task
 Worker->>Worker: Whisper STT
 Worker->>DB: Save transcript
```

Primary LLM failure is isolated by circuit breaker; fallback or controlled degraded response (`degraded=true`) preserves application availability.

## 7. Deployment View

Target deployment is inside the hospital network. Browser connects to Web App/API Gateway over HTTPS. Backend, PostgreSQL, RabbitMQ, Redis and Qdrant run on hospital-controlled infrastructure.

Embedding and LLM inference remain internal. One RTX 4090 24GB is the stated GPU constraint; CPU fallback is degraded, not equivalent.

Exact host sizing, network segmentation, backup RPO/RTO and HA topology require IT confirmation.

## 8. Crosscutting Concepts

**Security:** server-side authorization; scope every retrieval/cache by tenant/patient/role; final check before prompt; treat retrieved documents as untrusted; minimize PII in logs.

**Resilience:** CLOSED/OPEN/HALF_OPEN circuit breaker, bounded queues, bounded retry and idempotency.

**Agent controls:** hard step/token/time limits, tool allowlist, non-root/read-only/no-egress sandbox, physician confirmation for consequential writes.

**Observability:** request ID, policy outcome, source IDs, model/prompt version, latency, fallback and error category.

## 9. Architecture Decisions

| ADR | Decision | Status |
| --- | --- | --- |
| ADR-0001 | Qdrant self-host | Proposed |
| ADR-0002 | Server-side authorization and metadata pre-filter | Proposed |
| ADR-0003 | Dynamic batching with bounded wait | Proposed |
| ADR-0004 | Infrastructure guardrails for Multi-Agent | Proposed |

See `adr/`. These decisions are proposals consolidated from Labs 4–6, not formally approved production decisions.

## 10. Quality Requirements

| ID | Quality attribute | Scenario / measure | Design response | Evidence |
| --- | --- | --- | --- | --- |
| ASR-PERF | Performance | 100 concurrent; TTFT p95 ≤1.5s; error/timeout ≤1% | Batching, bounded queue, streaming | 1.5s assumption; benchmark needed |
| ASR-SEC | Security | Prevent PII leak, injection impact and cross-patient access | AccessPolicy, pre-filter, final check, audit | Design proposal; tests needed |
| ASR-AVAIL | Availability | Primary LLM failure does not crash app | Circuit breaker and fallback | Design proposal; failover test needed |
| QA-MOD | Modifiability | Replace model without broad changes | Embedding/LLM adapters | Architectural rationale |
| QA-AUD | Auditability | Trace AI queries and security events | Structured audit | Design proposal; audit review needed |

## 11. Risks & Technical Debt

| Risk | Mitigation |
| --- | --- |
| Stale authorization metadata | Fail-closed, metadata validation, negative tests |
| Prompt injection in PDFs | Treat retrieved content as untrusted; tool allowlist |
| GPU saturation / queue delay | Benchmark, bounded queue, admission control |
| Primary LLM failure | Circuit breaker, fallback, degraded indicator |
| Agent infinite loop | ExecutionGovernor hard limits |
| Over-privileged sandbox/tool | Non-root, read-only, no egress, least privilege |
| Redis key lacks scope | Tenant/patient/session namespace, ACL and TTL |
| Embedding/index mismatch | Versioned index and paired rollback |
| Unverified assumptions | Trace source/status; benchmark and stakeholder review |

## 12. Glossary

| Term | Meaning |
| --- | --- |
| ASR | Architecture Significant Requirement / quality scenario |
| ADR | Architecture Decision Record |
| RAG | Retrieval-Augmented Generation |
| LLMOps | Model/prompt lifecycle, evaluation and monitoring |
| TTFT | Time to First Token |
| NER / STT | Named Entity Recognition / Speech-to-Text |
| PII | Personally Identifiable Information |
| Pre-filter | Authorization metadata filtering before vector retrieval |
| Dynamic batching | Combining inference requests within bounded wait |
| Circuit breaker | CLOSED, OPEN and HALF_OPEN failure-isolation pattern |
| Guardrail | Enforced control limiting model/tool behavior |

## Traceability Matrix: ASR → ADR → Component → Diagram

| Requirement | ADR / strategy | Components | Diagram |
| --- | --- | --- | --- |
| ASR-PERF | ADR-0003 | QueryOrchestrator, LLM Serving Gateway, BatchScheduler | RAG runtime; Lab 5 serving view |
| ASR-SEC | ADR-0002 | AccessPolicy, VectorDBConnector, Qdrant, Audit | Building Block; RAG runtime |
| ASR-AVAIL | Fallback / circuit breaker | LLM Serving Gateway, CircuitBreaker, FallbackWorker | Runtime failure handling |
| QA-MOD | Adapter strategy / ADR-0001 | EmbeddingService, VectorDBConnector, LLM adapter | Building Block |
| QA-AUD | Audit controls / ADR-0002, ADR-0004 | Audit, API Gateway, QueryOrchestrator | Crosscutting / Runtime |

## Evidence and open items

Sources: Lab 1 ASR, Lab 2 MVC/class/data model, Lab 3 STT sequence, Lab 4 RAG/ADR, Lab 5 C4/serving/capacity, Lab 6 ATAM/guardrails.

Still required: render and validate diagrams; confirm stakeholders and ADR approval; run benchmark/security tests; upload repository; capture real GitHub Actions fail/pass; obtain a peer-review PR with at least five substantive comments.
