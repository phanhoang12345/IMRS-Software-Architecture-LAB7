
# Software Architecture Document – IMRS

**Course:** CMU-SE 403 – Software Architecture & Design  
**Student:** Phan Thanh Hoàng  
**MSSV:** 29219121356  
**System:** Intelligent Medical Record System (IMRS)  
**Status:** Architecture Proposal consolidated from Labs 1–6

---

## Executive Summary

The Intelligent Medical Record System (IMRS) is a proposed internal hospital platform designed to help clinicians process unstructured medical records and retrieve relevant knowledge from internal treatment protocols. It supports medical document upload, Named Entity Recognition (NER), Speech-to-Text (STT), and AI-assisted retrieval through Retrieval-Augmented Generation (RAG).

**Expected benefits:** IMRS aims to reduce manual effort in reviewing medical documents, improve access to internal clinical knowledge, and support more consistent information retrieval. It assists clinicians and does not replace professional medical judgment.

**Proposed solution:** The system uses an on-premises architecture. Medical PDFs are parsed, chunked, processed for personally identifiable information (PII), embedded internally, and indexed in a self-hosted Qdrant vector store. At query time, authenticated users are subject to server-side authorization and metadata pre-filtering before permitted context is sent to an internal Large Language Model (LLM).

**Main risks:** The primary risks include unauthorized access to patient records, sensitive data exposure, inaccurate AI-generated responses, and GPU capacity limitations. Proposed controls include patient- and tenant-scoped authorization, final permission checks, internal-only processing, audit logging, clinician oversight, and performance testing.

**Budget and schedule:** The project has a maximum budget constraint of USD 15,000 and a four-month implementation period. It is designed around one NVIDIA RTX 4090 GPU with 24GB VRAM. Detailed cost allocation and milestone planning require confirmation during project planning.

**Management decision:** IMRS remains an architecture proposal consolidated from Labs 1–6. Management approval, clinical review, security validation, and performance benchmarking are required before production deployment. The Lab 1 TTFT p95 target of 1.5 seconds is an assumption, not a measured production result.

---

## 1. Introduction & Goals

### 1.1 Purpose

IMRS aims to assist clinicians in processing unstructured medical records and retrieving relevant information from internal hospital treatment protocols.

### 1.2 Stakeholders

- Doctors and clinical users.
- Hospital IT administrators.
- Clinical and protocol owners.
- Security and privacy officers.
- System operators and maintenance teams.

### 1.3 Quality Goals

- Performance and responsiveness.
- Patient-data confidentiality.
- Availability and resilience.
- Modifiability and maintainability.
- Auditability and traceability.

---

## 2. Constraints

| Constraint | Value / Status |
| --- | --- |
| Data locality | Patient data, PDFs and sensitive embeddings remain inside the hospital network. |
| Corpus | Approximately 5,000 internal PDFs. |
| Concurrent workload | 100 concurrent connections in the Lab 1 scenario. |
| GPU | One NVIDIA RTX 4090 with 24GB VRAM. |
| Performance | TTFT p95 ≤ 1.5s; errors/timeouts ≤ 1%. The 1.5s target is an assumption from Lab 1. |
| Budget | Maximum USD 15,000. |
| Schedule | Four months. |
| Evidence | Architecture diagrams and estimates are not benchmark or deployment proof. |

---

## 3. Context & Scope

### 3.1 System Context Diagram

```mermaid
flowchart LR
    Doctor[Doctor / Clinical User]
    Admin[Hospital IT Administrator]
    HIS[Hospital Information System]
    Docs[Internal Protocol Documents]

    IMRS[IMRS Platform]

    Audit[Audit and Monitoring]

    Doctor -->|Clinical queries and records| IMRS
    Admin -->|Administration| IMRS
    HIS <-->|Integration - to be confirmed| IMRS
    Docs -->|Internal documents| IMRS
    IMRS -->|Security and activity events| Audit
```

### 3.2 Scope

**In scope:**

- Authentication and authorization.
- Medical document upload.
- Named Entity Recognition.
- Speech-to-Text processing.
- Internal RAG retrieval.
- Internal LLM serving.
- Fallback and resilience.
- Audit logging.
- Multi-agent safety guardrails.

**Out of scope:**

- External cloud processing of sensitive medical documents and embeddings.
- Autonomous clinical decisions without physician approval.
- Unverified HIS integration.

HIS synchronization is an assumption that requires confirmation from hospital stakeholders.

---

## 4. Solution Strategy

| Concern | Strategy |
| --- | --- |
| Data locality | Self-host Qdrant, embedding and LLM inference internally. |
| RAG authorization | Server-side AccessPolicy, metadata pre-filter and final authorization check. |
| Modifiability | Embedding/model adapters and versioned artifacts. |
| Availability | Circuit breaker, fallback and degraded response. |
| Performance | Dynamic batching, bounded queue and streaming. |
| Audio STT | RabbitMQ asynchronous worker. |
| Agent safety | ExecutionGovernor, ToolPolicyEnforcer, restricted sandbox and physician approval. |
| Audit | Structured events with request, model, prompt and source IDs; minimize raw PII. |

---

## 5. Building Block View

### 5.1 Container Responsibilities

| Container | Responsibility |
| --- | --- |
| Web App | Clinician-facing user interface. |
| API Gateway | HTTPS entry point, routing and request handling. |
| IMRS Backend | Authentication integration, AccessPolicy, RAG orchestration and business logic. |
| LLM Serving Gateway | Internal model inference, batching and circuit breaker. |
| Qdrant | Internal vector storage and metadata filtering. |
| PostgreSQL | Application data, transcripts and audit records. |
| RabbitMQ | Asynchronous STT task queue. |
| Redis ResponseCache | Response cache with authorization-scope-aware keys. |
| STT Worker | Background speech transcription. |
| Embedding Service | Internal embedding generation. |

### 5.2 C4 Container Diagram

```mermaid
flowchart TB
    Doctor[Doctor / Hospital Staff]

    subgraph HospitalNetwork[Hospital Internal Network]
        Web[Web App]
        API[API Gateway]
        Backend[IMRS Backend<br/>Python / FastAPI]
        LLM[LLM Serving Gateway]
        Qdrant[(Qdrant Vector Store)]
        PostgreSQL[(PostgreSQL)]
        RabbitMQ[(RabbitMQ)]
        Redis[(Redis Response Cache)]
        STT[STT Worker]
        Embedding[Internal Embedding Service]
        Audit[Audit Service]
    end

    Doctor -->|HTTPS| Web
    Web -->|HTTPS / JSON / SSE| API
    API -->|Internal REST| Backend
    Backend -->|Authorization and query| PostgreSQL
    Backend -->|Scoped cache lookup| Redis
    Backend -->|Embedding request| Embedding
    Embedding -->|Vector search| Qdrant
    Backend -->|Inference request| LLM
    Backend -->|Audio task| RabbitMQ
    RabbitMQ -->|Queued task| STT
    STT -->|Transcript result| PostgreSQL
    Backend -->|Audit events| Audit
```

### 5.3 RAG Ingestion Flow

```text
PDF Store
   |
   v
DocumentParser
   |
   v
Chunker
   |
   v
PIIRedactor
   |
   v
Internal EmbeddingService
   |
   v
Qdrant Vector Store
```

### 5.4 RAG Query Flow

```text
Authenticated User
   |
   v
API Gateway
   |
   v
AccessPolicy
   |
   v
QueryOrchestrator
   |
   v
EmbeddingService / VectorDBConnector
   |
   v
Qdrant Metadata Pre-filter
   |
   v
Final Authorization Check
   |
   v
PromptBuilder
   |
   v
Internal LLM
```

Redis cache keys must include authorization scope and version context to prevent cross-patient or cross-tenant cache leakage.

---

## 6. Runtime View

### 6.1 RAG Query Sequence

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
    Vector-->>RAG: Candidate passages and source IDs
    RAG->>Policy: Final authorization check
    Policy-->>RAG: Allow / deny
    RAG->>LLM: Prompt with permitted context
    LLM-->>Doctor: Stream answer and citations
```

### 6.2 Asynchronous STT Sequence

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

### 6.3 LLM Failure Handling

The primary LLM failure is isolated by a circuit breaker.

The proposed circuit breaker states are:

- CLOSED: normal inference requests are allowed.
- OPEN: requests are prevented from reaching the failing service.
- HALF_OPEN: limited requests test service recovery.

Fallback or controlled degraded response (`degraded=true`) is returned when primary inference is unavailable.

This behavior requires implementation and failover testing before production use.

---

## 7. Deployment View

### 7.1 Deployment Description

The target deployment is inside the hospital network.

The browser connects to the Web App and API Gateway over HTTPS. Backend services, PostgreSQL, RabbitMQ, Redis and Qdrant run on hospital-controlled infrastructure.

Embedding and LLM inference remain internal.

One NVIDIA RTX 4090 with 24GB VRAM is the stated GPU constraint. CPU fallback is a degraded mode and is not considered equivalent to GPU inference.

Exact host sizing, network segmentation, backup RPO/RTO and high-availability topology require confirmation from hospital IT.

### 7.2 Deployment Diagram

```mermaid
flowchart TB
    subgraph HospitalNetwork[Hospital Internal Network]
        subgraph ClientZone[Clinician Access Zone]
            Browser[Doctor Browser]
        end

        subgraph ApplicationZone[Application Zone]
            Web[Web App]
            API[API Gateway]
            Backend[IMRS Backend]
            Redis[(Redis)]
            DB[(PostgreSQL)]
            MQ[(RabbitMQ)]
            Worker[STT Worker]
        end

        subgraph AIDataZone[AI and Data Zone]
            GPU[Hospital GPU Server<br/>NVIDIA RTX 4090 24GB]
            LLM[LLM Serving Gateway]
            Embedding[Embedding Service]
            Qdrant[(Qdrant Vector Store)]
        end
    end

    Browser -->|HTTPS| Web
    Web --> API
    API --> Backend
    Backend --> Redis
    Backend --> DB
    Backend --> MQ
    MQ --> Worker
    Worker --> DB
    Backend --> Embedding
    Embedding --> Qdrant
    Backend --> LLM
    LLM --> GPU
```

### 7.3 Deployment Assumptions

- All sensitive medical documents, embeddings and inference requests remain inside the hospital network.
- The GPU server uses the available NVIDIA RTX 4090 with 24GB VRAM.
- Network segmentation, firewall rules, backup topology and high availability must be confirmed by hospital IT.
- CPU fallback is degraded and is not equivalent to GPU inference.
- The deployment diagram represents the proposed target architecture, not a verified deployment.

---

## 8. Crosscutting Concepts

### 8.1 Security

- Server-side authorization.
- Scope every retrieval and cache by tenant, patient and role.
- Perform a final authorization check before prompt construction.
- Treat retrieved documents as untrusted input.
- Minimize PII in application logs.
- Use audit events for sensitive operations.

### 8.2 Resilience

- CLOSED / OPEN / HALF_OPEN circuit breaker.
- Bounded queues.
- Bounded retries.
- Idempotent background task processing.
- Controlled degraded responses.

### 8.3 Agent Controls

- Hard step, token and time limits.
- Tool allowlist.
- Non-root and read-only sandbox.
- No unrestricted network egress.
- Physician confirmation for consequential write actions.

### 8.4 Observability

Record the following metadata:

- Request ID.
- Authorization policy outcome.
- Retrieved source IDs.
- Model and prompt version.
- Latency and error category.
- Fallback status.
- Relevant audit events.

Raw patient information should not be unnecessarily stored in logs.

---

## 9. Architecture Decisions

| ADR | Decision | Status |
| --- | --- | --- |
| ADR-0001 | Qdrant self-host | Proposed |
| ADR-0002 | Server-side authorization and metadata pre-filter | Proposed |
| ADR-0003 | Dynamic batching with bounded wait | Proposed |
| ADR-0004 | Infrastructure guardrails for Multi-Agent | Proposed |

See the `adr/` directory for detailed decision records.

These decisions are proposals consolidated from Labs 4–6 and are not formally approved production decisions.

---

## 10. Quality Requirements

| ID | Quality Attribute | Scenario / Measure | Design Response | Evidence |
| --- | --- | --- | --- | --- |
| ASR-PERF | Performance | 100 concurrent; TTFT p95 ≤1.5s; error/timeout ≤1% | Batching, bounded queue and streaming | 1.5s is an assumption; benchmark needed |
| ASR-SEC | Security | Prevent PII leakage, injection impact and cross-patient access | AccessPolicy, pre-filter, final check and audit | Design proposal; security tests needed |
| ASR-AVAIL | Availability | Primary LLM failure does not crash the application | Circuit breaker and fallback | Design proposal; failover test needed |
| QA-MOD | Modifiability | Replace model without broad code changes | Embedding and LLM adapters | Architectural rationale |
| QA-AUD | Auditability | Trace AI queries and security events | Structured audit events | Design proposal; audit review needed |

---

## 11. Risks & Technical Debt

| Risk | Mitigation |
| --- | --- |
| Stale authorization metadata | Fail-closed, metadata validation and negative tests |
| Prompt injection in PDFs | Treat retrieved content as untrusted; tool allowlist |
| GPU saturation / queue delay | Benchmark, bounded queue and admission control |
| Primary LLM failure | Circuit breaker, fallback and degraded indicator |
| Agent infinite loop | ExecutionGovernor hard limits |
| Over-privileged sandbox/tool | Non-root, read-only, no egress and least privilege |
| Redis key lacks scope | Tenant/patient/session namespace, ACL and TTL |
| Embedding/index mismatch | Versioned index and paired rollback |
| Unverified assumptions | Trace source/status; benchmark and stakeholder review |

---

## 12. Glossary

| Term | Meaning |
| --- | --- |
| ASR | Architecture Significant Requirement / quality scenario |
| ADR | Architecture Decision Record |
| RAG | Retrieval-Augmented Generation |
| LLMOps | Model/prompt lifecycle, evaluation and monitoring |
| TTFT | Time to First Token |
| NER | Named Entity Recognition |
| STT | Speech-to-Text |
| PII | Personally Identifiable Information |
| Pre-filter | Authorization metadata filtering before vector retrieval |
| Dynamic batching | Combining inference requests within bounded wait |
| Circuit breaker | CLOSED, OPEN and HALF_OPEN failure-isolation pattern |
| Guardrail | Enforced control limiting model/tool behavior |

---

## Traceability Matrix: ASR → ADR → Component → Diagram

| Requirement | ADR / Strategy | Components | Diagram |
| --- | --- | --- | --- |
| ASR-PERF | ADR-0003 | QueryOrchestrator, LLM Serving Gateway, BatchScheduler | RAG runtime; Lab 5 serving view |
| ASR-SEC | ADR-0002 | AccessPolicy, VectorDBConnector, Qdrant, Audit | C4 Container; RAG runtime |
| ASR-AVAIL | Circuit breaker / fallback strategy | LLM Serving Gateway, CircuitBreaker, FallbackWorker | Runtime failure handling |
| QA-MOD | Adapter strategy / ADR-0001 | EmbeddingService, VectorDBConnector, LLM adapter | C4 Container |
| QA-AUD | Audit controls / ADR-0002, ADR-0004 | Audit, API Gateway, QueryOrchestrator | Crosscutting / Runtime |

---

## Evidence and Open Items

### Sources

- Lab 1: ASR and quality requirements.
- Lab 2: MVC, class and data model.
- Lab 3: STT sequence.
- Lab 4: RAG architecture and ADR.
- Lab 5: C4, serving and capacity analysis.
- Lab 6: ATAM and agent guardrails.

### Completed Documentation and CI Activities

- Created the GitHub repository and uploaded Lab 7 documentation.
- Added four ADR records, arc42 SAD, LLMOps documentation and AI usage log.
- Configured GitHub Actions for Markdown quality and ADR structure validation.
- Tested an intentionally incomplete ADR in a separate branch.
- Observed workflow failure when the required Consequences section was missing.
- Added the missing section and observed successful workflow validation.
- Closed the test Pull Request and removed the temporary test branch.

### Evidence to Include in Submission

- Screenshot of the actual failed GitHub Actions run.
- Screenshot of the actual successful GitHub Actions run.
- Screenshot or link to the closed test Pull Request showing the Fail-to-Pass commits.

### Remaining Validation

- Complete peer review with at least five substantive comments from an actual reviewer.
- Record reviewer findings, responses and resulting changes.
- Validate Mermaid diagrams and consistency with original Lab 1–6 artifacts.
- Confirm architecture assumptions with stakeholders.
- Perform performance benchmarking and security testing.
- Obtain clinical, security and management approval before production deployment.

**Important:** This architecture remains a proposal. Successful CI validates documentation checks only; it does not prove system security, performance or production readiness.
