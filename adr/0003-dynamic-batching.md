
# ADR-0003: Dynamic batching cho LLM Serving

## Status

Proposed

## Context

Một RTX 4090 24GB; tải giả định 100 bác sĩ × 1 request/30 giây ≈ 3,33 req/s. Timing batch trong báo cáo là ước lượng, không phải benchmark.

## Decision

Đề xuất BATCH_SIZE_MAX=4 và MAX_WAIT_TIME=50ms làm cấu hình thử nghiệm ban đầu, không phải SLA.

## Consequences

Có thể tăng GPU utilization nhưng tăng queueing delay. Cần đo TTFT p50/p95/p99, throughput, queue delay, batch distribution và GPU memory; thử 1/50/500ms.

## Evidence

Nguồn: báo cáo Lab 4–6; quyết định đang ở mức đề xuất, chưa được xác nhận production.
