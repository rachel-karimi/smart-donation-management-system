# 02 — Domain and architecture (diagram revision)
Use a modular monolith with web client, HTTP API, application services and PostgreSQL. All mutation services share a transaction; a worker from the same codebase handles an in-app notification outbox. No payment, SMS or government identity gateway is implemented.

| Module | Responsibility | Owned data |
|---|---|---|
| Identity & Access | Authentication, role/ownership policies, organization verification | User |
| Donation | Submit, correct and review offer | Donation |
| Request | Submit/correct need; admin-verified priority | AidRequest |
| Campaign | Submit/correct, review, scope, close | Campaign |
| Review orchestration | Coordinate admin decisions; use owning module | No independent data |
| Allocation | Propose, reserve, dispatch, dispute and settle | Allocation |
| Notification | Outbox, inbox and mark read | OutboxEvent, Notification |
| Reporting | Role-scoped read projections | None |
| Audit | Append-only domain change records | AuditEvent |

## Domain and persistence
See models 02, 03, 05, 08, 13 and 19. PostgreSQL ERD identifiers and field nullability are the persistence reference.

| Entity | Important fields and constraints |
|---|---|
| User | UUID, unique normalized email, password_hash, role, account_status, region. Only organizations enter PENDING_VERIFICATION or REJECTED; admin provisioned. |
| Campaign | organization_id, title, description, category, unit, positive target_quantity, status, start_at < end_at. Single status PENDING_REVIEW/RETURNED/REJECTED/ACTIVE/CLOSED; no independent approval/lifecycle fields. |
| Donation | donor_id, nullable campaign_id, category/unit/region, positive quantity, nullable expires_at, approval_status, approved_at present iff APPROVED. |
| AidRequest | recipient_id, nullable campaign_id, category/unit/region, positive quantity, priority_evidence, optional restricted evidence_ref, verified_priority 1–5 and approved_at iff APPROVED. |
| Allocation | donation_id, request_id, reserved_by (admin), unique command_id, positive quantity, status, reserved_at, nullable dispatched_at/reported_dispatch_date/dispatch_ref/delivered_at. Parent IDs and quantity immutable. |
| AuditEvent | actor_id, entity_type + entity_id, action, reason, optional evidence_ref, occurred_at. Polymorphic references validated in application; no single-table FK. |
| OutboxEvent | event_type, entity_type + entity_id, payload (recipient IDs + non-sensitive message data), occurred_at, processed_at nullable, attempts >= 0. |
| Notification | user_id, event_id, message, read_at nullable; UNIQUE(user_id,event_id). |

Quantities are BIGINT integer base units with checked arithmetic; timestamps are timestamptz, generated server-side in UTC, except user-reported dispatch date (date). No writable reserved/delivered counters. Held = RESERVED + DISPATCHED + DISPUTED. Outstanding = quantity − held − delivered. Index allocation parent/status, and candidate query fields (approval status, scope/category/unit/region and ordering timestamps); tune with actual query plans. Use an unprocessed outbox index. DB checks enforce local invariants; service transactions enforce cross-row invariants, roles and ownership.

All allocation mutations lock donation -> request -> allocation (when an allocation exists). Reservation at READ COMMITTED reads aggregates after locking; one allocation per command ID, checked against original admin and payload. Campaign-scoped submission/resubmission locks the selected campaign before checking state, interval and category/unit; for correction also lock the existing returned record. Closure locks that same campaign row. Approval locks the reviewed record; new-scope checks happen at submission/resubmission, not matching. Previously submitted valid items can be approved after campaign closure. Existing approved pairs can still reserve and settle when eligible. User/account verification and all review decisions are atomic with audit/outbox. Evidence storage is private; raw evidence, passwords and sensitive reasons must not enter notifications/reports.

## Deployment
Browser -> HTTPS API/application host -> private PostgreSQL (TLS). Worker uses same DB. Private evidence storage is accessed through authorized app operations. Back up database and evidence; planned restore and availability targets remain as in SRS. This is a proposed topology, not a deployed system.
