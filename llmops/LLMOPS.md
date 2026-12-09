
# LLMOps – Model and Prompt Operations

## 1. Lifecycle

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

## 2. Versioning

Record immutable `model_id`, checksum, runtime, quantization and deployment date.

Record `prompt_id`, semantic version, owner, change summary and evaluation run.

Record embedding model/version and vector dimension. A model change may require re-indexing.

## 3. Golden Set and Release Gates

Use an access-controlled, de-identified internal evaluation set covering:

- Retrieval relevance.
- Citation correctness.
- Faithfulness.
- Refusal behavior.
- Prompt injection resistance.
- Patient and tenant isolation.

Proposed release gates:

- Zero unauthorized record leakage in the test suite.
- Citation checks pass.
- No critical regression without clinical/security approval.
- Performance compared with the Lab 1 target.

Lab 1 TTFT p95 ≤ 1.5 seconds is explicitly an assumption, not measured evidence.

## 4. Telemetry and Proposed Thresholds

| Signal | Initial proposal | Response |
| --- | --- | --- |
| TTFT p95 | > 1.5s for 5 minutes under agreed load | Inspect retrieval, queue and GPU |
| Error/timeout | > 1% for 5 minutes | Investigate dependencies and retries |
| Authorization | Any cross-scope result | Stop release and conduct incident review |
| Queue oldest age | > 30s for 5 minutes | Investigate worker and backpressure |
| Fallback ratio | > 5% for 10 minutes | Investigate primary model |
| Citation failure | > 2% of sampled answers | Pause promotion and inspect index/prompt |
| Drift | K-S statistic > 0.1 and significant on adequate sample | Human review and compare distributions |
| Agent average steps | Sustained increase above the approved baseline | Inspect agent execution and tool calls |
| Clinician negative feedback | Increase above the approved baseline | Review feedback and investigate answer quality |

All thresholds above are proposed starting points, not observed production values or approved SLAs.

K-S applies to a defined numeric distribution with suitable sample size. It is not by itself proof of quality degradation.

Agent average steps and clinician negative feedback require an established baseline before operational alert thresholds can be approved.

## 5. Drift and Feedback

Monitor:

- Query length and language.
- Document categories.
- Retrieval-score distribution.
- Abstention rate.
- Agent average execution steps.
- Clinician negative feedback.

Use a documented reference dataset and rolling observation window.

Route alerts to domain owners. Do not automatically retrain from unreviewed feedback.

## 6. Rollback and Governance

Keep the last-known-good model/prompt and compatible embedding/index version.

Roll back on critical safety/security gate failure or persistent operational breach.

Clinical behavior changes require authorized clinician approval.

Log the approver, timestamp, artifact versions and rationale for every release or rollback.
