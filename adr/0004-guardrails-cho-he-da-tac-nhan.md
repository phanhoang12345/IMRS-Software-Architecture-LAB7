
# ADR-0004: Guardrails ở tầng hạ tầng cho Multi-Agent

## Status

Proposed

## Context

Lab 6 nêu agent loop không giới hạn, indirect prompt injection, tool privilege rộng, lịch ghi trực tiếp và Redis key thiếu patient/tenant scope.

## Decision

Đề xuất ExecutionGovernor (step/token/retry/time limits), ToolPolicyEnforcer, ApprovalService, sandbox non-root/read-only/no-egress và Redis namespace theo tenant/patient/session + ACL/TTL.

## Consequences

Giảm phạm vi ảnh hưởng lỗi agent; tăng độ trễ và vận hành. Cần kiểm thử authorization, approval, sandbox và audit. Đây là thiết kế, chưa phải kết quả penetration test.

## Evidence

Nguồn: báo cáo Lab 4–6; quyết định đang ở mức đề xuất, chưa được xác nhận production.
