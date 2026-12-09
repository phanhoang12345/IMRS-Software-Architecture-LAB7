# LLMOps – Model and Prompt Operations
## Lifecycle
```mermaid
flowchart TD
 A[Model/prompt change] --> B[Version and register]
 B --> C[Offline golden-set evaluation]
 C --> D{Release gates pass?}
 D -- No --> E[Reject candidate]
 D -- Yes --> F[Internal canary]
 F --> G[Monitor quality, latency, safety and drift]
 G --> H{Threshold breach?}
 H -- Yes --> I[Rollback to last known-good]
 H -- No --> J[Promote release]
 J --> K[Clinician feedback]
 K --> C
```
## Versioning
Record immutable model_id, checksum, runtime, quantization and deployment date. Record prompt_id, semantic version, owner, change summary and evaluation run. Record embedding model/version and vector dimension; model change may require re-indexing.
## Golden set and release gates
Use an access-controlled, de-identified internal evaluation set covering retrieval relevance, citation correctness, faithfulness, refusal, prompt injection and patient/tenant isolation. Proposed gates: zero unauthorized record leakage in test suite; citation checks pass; no critical regression without clinical/security approval; performance compared with Lab 1 target. Lab 1 TTFT p95 ≤1.5s is explicitly an assumption, not measured evidence.
## Telemetry and proposed thresholds
| Signal | Initial proposal | Response |
|---|---|---|
| TTFT p95 | >1.5s for 5 minutes under agreed load | Inspect retrieval, queue and GPU |
| Error/timeout | >1% for 5 minutes | Investigate dependencies/retry |
| Authorization | Any cross-scope result | Stop release, incident review |
| Queue oldest age | >30s for 5 minutes | Investigate worker/backpressure |
| Fallback ratio | >5% for 10 minutes | Investigate primary model |
| Citation failure | >2% sampled answers | Pause promotion, inspect index/prompt |
| Drift | K-S statistic >0.1 and significant on adequate sample | Human review and compare distributions |
All thresholds above are proposed starting points, not observed production values or approved SLA. K-S applies to a defined numeric distribution with suitable sample size; it is not by itself proof of quality degradation.
## Drift and feedback
Monitor query length/language, document categories, retrieval-score distribution, abstention and clinician feedback. Use a documented reference and rolling window. Route alerts to domain owners; do not automatically retrain from unreviewed feedback.
## Rollback and governance
Keep last-known-good model/prompt and compatible embedding/index version. Roll back on critical safety/security gate failure or persistent operational breach. Clinical behavior changes require authorized clinician approval. Log approver, timestamp, artifact versions and rationale.
