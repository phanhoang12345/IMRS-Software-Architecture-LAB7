
# ADR-0002: Server-side authorization và metadata pre-filter

## Status

Proposed

## Context

Lọc sau top-k có thể để chunk trái quyền đi qua các bước trung gian; allowed_role đơn lẻ không đủ mô tả patient/tenant scope.

## Decision

AccessPolicy xác thực scope phía server; pre-filter theo allowed_role, patient_scope, tenant_id; kiểm tra quyền lần cuối trước prompt; fail-closed khi thiếu metadata/dịch vụ quyền lỗi.

## Consequences

Giảm nguy cơ cross-patient access; tăng yêu cầu chất lượng metadata và có thể ảnh hưởng hiệu năng. Cần test ma trận role/patient/tenant và cache isolation.

## Evidence

Nguồn: báo cáo Lab 4–6; quyết định đang ở mức đề xuất, chưa được xác nhận production.
