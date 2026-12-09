
# AI_LOG – Labs 4–7

Student: Phan Thanh Hoàng | MSSV: 29219121356 | System: IMRS

> Draft based on available Lab 4–6 report and Lab 7 work. Verify against actual prompts and revisions before submission; this is not a verbatim transcript.

## AI Usage Log

| Lab | AI draft | Human check | Revision / lesson |
| --- | --- | --- | --- |
| 4 | Compared vector stores and drafted RAG/ADR. | Checked locality, authorization and decision status. | Keep Qdrant self-host Proposed; require server-side pre-filter and final check. |
| 4 | Drafted ingestion/query flow. | Role alone does not encode patient/tenant scope. | Include allowed_role, patient_scope, tenant_id, source_id and version. |
| 5 | Drafted C4 and serving design. | Checked single GPU and internal network. | Keep one RTX 4090 24GB; no assumed cloud inference or extra GPU. |
| 5 | Calculated batching scenarios. | Rechecked 3.33 req/s workload and ideal full-batch assumptions. | Batch 4/50ms is a test starting point, not benchmark or SLA. |
| 6 | Proposed agent guardrails. | Distinguished risk analysis from demonstrated exploit. | Add governor, tool policy, physician approval, restricted sandbox and scoped Redis. |
| 7 | Drafted arc42 and traceability. | Compared section mapping to Lab Manual and earlier artifacts. | Trace every ASR to ADR, component and diagram. |
| 7 | Drafted LLMOps and CI workflow. | Checked thresholds are proposals and CI evidence not yet run. | Capture real Actions fail/pass and peer-review PR after GitHub upload. |

## Reflection (draft – personalize before submission)

AI helps organize requirements, compare alternatives, draft diagrams and detect inconsistencies quickly. In IMRS it helped structure RAG, authorization, batching trade-offs and arc42 documentation. However, fluent output is not proof of correctness. AI may invent performance figures, overstate a proposed design as approved, or miss patient/tenant security boundaries. The 1.5-second TTFT target in Lab 1 was explicitly an assumption, and ideal full-batch throughput is not measured throughput.

The architect remains responsible for source traceability, arithmetic, terminology, realistic testing, stakeholder approval and clinical safety. The appropriate workflow is Draft–Check–Revise: ask AI for a draft, compare every claim against the lab artifacts, revise unsupported statements and record why. AI is a productivity aid, not the authority for security approval or production readiness.

**Before submission:** add actual peer review comments, responses, reviewer findings and personal examples.
