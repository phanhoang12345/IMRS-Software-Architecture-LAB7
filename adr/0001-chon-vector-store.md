
# ADR-0001: Chọn Qdrant self-host làm Vector Store

## Status

Proposed

## Context

IMRS cần truy xuất khoảng 5.000 PDF nội bộ và giữ dữ liệu/embedding nhạy cảm trong mạng bệnh viện.

## Decision

Đề xuất Qdrant self-host; truy cập qua VectorDBConnector để cô lập phụ thuộc sản phẩm.

## Consequences

Giữ dữ liệu nội bộ và hỗ trợ metadata filtering; đổi lại cần vận hành backup, monitoring và nâng cấp. Cần benchmark và test backup/restore.

## Evidence

Nguồn: báo cáo Lab 4–6; quyết định đang ở mức đề xuất, chưa được xác nhận production.
