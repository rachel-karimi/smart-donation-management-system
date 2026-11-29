# 02 — Domain and architecture

## Architectural decision
Use a modular monolith with a web client, a single application deployment and a PostgreSQL database. Modules own business rules and interact via explicit service interfaces. This simplifies atomic allocation and avoids unnecessary distributed coordination. An outbox worker may run in the same deployment or a separate process from the same codebase. External payment/identity/SMS services remain extension points, not implemented integrations.

| Module | Responsibility | Owned data |
|---|---|---|
| Identity & Access | Authentication, role, ownership, organization verification | User |
| Donation | Submission and review | Donation |
| Request | Submission and review, verified priority | AidRequest |
| Campaign | Campaign review, scope and closure | Campaign |
| Allocation | Candidate matching, reservation and delivery lifecycle | Allocation |
| Notification | Outbox delivery and read status | OutboxEvent, Notification |
| Reporting | Read-only authorized projections | None (derived) |
| Audit | Append-only change records | AuditEvent |

## Domain model and persistence
See models/02-domain.puml and 03-erd.puml. Relationships: each donation has one donor and optional campaign; each request has one recipient and optional campaign; one allocation links exactly one donation and one request; both may have multiple allocations. Campaign has one organization. Role is represented as a field, not subclasses with duplicated identifiers. Each reviewed record has approval state; quantities are derived from allocation statuses, not independent writable counters.

| Entity | Key fields / constraints |
|---|---|
| User | id PK; email unique; password_hash; role; account_status; region |
| Campaign | id PK; organization_id FK; title; category; unit; target_quantity > 0; approval_status; lifecycle; start_at; end_at; start < end |
| Donation | id PK; donor_id FK; campaign_id nullable FK; category; unit; quantity > 0; region; expires_at nullable; approval_status; approved_at nullable |
| AidRequest | id PK; recipient_id FK; campaign_id nullable FK; category; unit; quantity > 0; region; verified_priority 1..5 when approved; approved_at nullable; approval_status; evidence_ref nullable |
| Allocation | id PK; donation_id FK; request_id FK; quantity > 0; status; command_id unique; reserved_at; dispatched_at nullable; delivered_at nullable; dispatch_ref nullable |
| Notification | id PK; user_id FK; event_id FK; message; read_at nullable; UNIQUE(user_id,event_id) |
| OutboxEvent | id PK; event_type; entity_id; payload; occurred_at; processed_at nullable; attempts >= 0 |
| AuditEvent | id PK; actor_id FK; entity_type; entity_id; action; reason nullable; occurred_at |

All referenced users must have the appropriate role; service validation enforces cross-row category, region, scope and quantity constraints. Lock order is donation row then request row; all allocation transitions use that order. Campaign-scoped submission locks campaign row during active check; closure locks same campaign row. Campaign date interval is checked during new pledge/request submission; existing allocations may complete after closure. Database schema is conceptual/logical design, not executed DDL.

## CRC (selected)
| Class | Responsibilities | Collaborators |
|---|---|---|
| Donation | Keep validated offer and review status | User, Campaign, Allocation |
| AidRequest | Keep need, review and verified priority | User, Campaign, Allocation |
| Campaign | Own scope and lifecycle | User, Donation, AidRequest |
| Allocation | Own reservation and delivery transitions | Donation, AidRequest |
| MatchingService | Produce deterministic read-only candidates | DonationRepository, RequestRepository, AllocationRepository |
| AllocationService | Enforce transactional allocation and state changes | repositories, policy, audit, outbox |
| ReviewService | Review submissions and record decisions | Identity, repositories, audit, outbox |
| NotificationWorker | Deliver queued events idempotently | OutboxRepository, NotificationRepository |

## Deployment
Target topology: browser -> HTTPS web/application server -> private PostgreSQL. Worker consumes the database outbox. Restricted evidence storage is accessed by application after authorization. Backup and restore are operational requirements; no actual deployment is claimed.
