
# AI_LOG – Labs 4–7

**Student:** Phan Thanh Hoàng  
**MSSV:** 29219121356  
**System:** Intelligent Medical Record System (IMRS)  
**Course:** CMU-SE 403 – Software Architecture & Design

> Note: This log is a retrospective summary based on the available Lab 4–6 report and Lab 7 work. It is not a verbatim transcript. Prompt summaries and evaluations should be checked against the actual work before submission.

## 1. AI Usage Log

| Lab | Tool | Purpose | Prompt Summary | AI Result | Student Evaluation | Edits |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | ChatGPT | Compare vector stores and support architecture decisions. | Compare vector database options for an internal hospital RAG system. | Suggested vector-store alternatives and an ADR draft for Qdrant. | Checked data locality, operational requirements and authorization needs. | Kept Qdrant self-host as Proposed; added the need for benchmarking and backup/restore testing. |
| 4 | ChatGPT | Design the RAG ingestion and query flows. | Describe ingestion and retrieval for approximately 5,000 internal medical PDFs. | Drafted parsing, chunking, embedding, indexing and retrieval flows. | Identified that role-only filtering does not represent patient and tenant scope. | Added allowed_role, patient_scope, tenant_id, source_id and version metadata, plus final authorization checks. |
| 5 | ChatGPT | Develop the C4 architecture and LLM serving design. | Propose an on-premises architecture under the available hardware and network constraints. | Drafted containers and communication flows for IMRS. | Checked consistency with one RTX 4090 24GB and the hospital intranet constraint. | Removed assumptions about cloud inference or additional GPUs; retained internal deployment. |
| 5 | ChatGPT | Analyze dynamic batching trade-offs. | Compare batch sizes and waiting times for the assumed request workload. | Drafted batching scenarios and performance trade-offs. | Rechecked the workload assumption of 100 doctors × 1 request/30 seconds ≈ 3.33 requests/second. | Treated batch size 4 and 50ms maximum wait as initial test settings, not measured results or an SLA. |
| 6 | ChatGPT | Identify multi-agent risks and guardrails. | Analyze risks involving agent loops, prompt injection, sandbox escape and write actions. | Suggested execution limits, tool policies, sandbox restrictions and approval controls. | Distinguished proposed mitigations from security tests that had not actually been performed. | Added Execution Governor, ToolPolicyEnforcer, physician approval, restricted sandbox and scoped Redis. |
| 7 | ChatGPT | Draft the arc42 Software Architecture Document. | Organize IMRS architecture using the 12 arc42 sections and traceability requirements. | Drafted SAD sections, architecture views and traceability content. | Compared the draft with the lab requirements and available earlier artifacts. | Revised the document to include ASR → ADR → Component → Diagram traceability and retained assumptions explicitly. |
| 7 | ChatGPT | Develop LLMOps and Docs-as-Code documentation. | Describe model/prompt versioning, release gates, monitoring and automated documentation checks. | Drafted LLMOps practices and GitHub Actions workflow documentation. | Checked that thresholds were identified as proposals and that CI claims matched actual workflow evidence. | Added the real workflow Fail → Pass evidence after testing an intentionally incomplete ADR and then correcting it. |

## 2. Reflection

Using AI during Labs 4–7 helped me organize requirements, compare architectural alternatives, draft technical documentation and identify inconsistencies in the Intelligent Medical Record System (IMRS). AI was particularly useful when developing the RAG architecture, authorization flow, dynamic batching analysis, multi-agent guardrails and arc42 documentation.

However, I learned that fluent AI-generated content is not automatically correct. AI may suggest performance figures that have not been benchmarked, describe a proposed decision as if it had already been approved, or overlook important patient and tenant security boundaries. For example, the 1.5-second TTFT target was an assumption from the earlier lab, not a measured production SLA. Similarly, the proposed batch size of 4 and maximum waiting time of 50ms must be validated through experiments before being treated as operational settings.

My responsibility as a student and system designer is to verify technical claims, check calculations, compare AI output with the original lab materials and clearly distinguish assumptions, proposals and verified results. Security decisions involving patient records must not rely solely on AI recommendations.

The most useful approach I learned is **Draft – Check – Revise**:

1. **Draft:** Use AI to organize ideas and prepare an initial technical proposal.
2. **Check:** Compare the output with course requirements, system constraints and available evidence.
3. **Revise:** Correct unsupported claims, improve technical accuracy and document the changes.

The GitHub Actions experiment also demonstrated the value of automated documentation validation: an intentionally incomplete ADR caused the workflow to fail, and the workflow passed after the missing section was added.

Overall, AI is a useful productivity and learning assistant, but it does not replace engineering judgment, source verification, security testing, peer review or human approval. I remain responsible for the accuracy and quality of the submitted architecture documentation.

## 3. Limitations and Verification Notes

- This log is a retrospective summary, not a verbatim prompt transcript.
- Actual prompts and AI-generated outputs should be checked against the original conversations where available.
- Proposed performance thresholds and architecture decisions are not evidence of completed benchmarks or production approval.
- Peer-review findings and responses must be added after an actual reviewer has completed the review.
