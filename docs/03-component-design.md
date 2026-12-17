# 03 — Component-level design (diagram revision)

| Service | Operations and guards |
|---|---|
| IdentityService | register permitted role; authenticate; edit own profile; verifyOrganization(admin,userId,decision,reason). Pending/rejected org can access profile, status and inbox only. |
| DonationService | submit(actor,input); resubmit(actor,id,input): active donor, owned RETURNED record for correction. |
| RequestService | submit(actor,input); resubmit(actor,id,input): active recipient, owned RETURNED record, evidence required as specified. |
| CampaignService | submit/resubmit verified organization own campaign; close(admin,id,reason) only ACTIVE. |
| ReviewService | decide(admin,entityType,id,decision,reason,priority): lock pending item; reason required; approval requires priority 1..5 for request and end_at > now for campaign. Organization review dispatches to IdentityService in one transaction (no nested commit). |
| MatchingService | propose(actor): active admin; server UTC time; consistent read-only snapshot. |
| AllocationService | reserve(admin,commandId,donationId,requestId,q); dispatch(ownerDonor,id,reference,date); confirm(ownerRecipient,id); dispute(ownerRecipient,id,reason); resolve(admin,id,outcome,reason,evidenceRef); cancel(admin,id,reason). |
| ReportService | query(actor,filters): active role/ownership scope and grouping by category/unit. |
| NotificationService | listOwn(actor); markRead(actor,id): authenticated own inbox, idempotent mark-read. |
| NotificationWorker | processNext(): claim, insert deduplicated notifications and mark processed in one DB transaction. |

Mutating submissions and profile updates write audit atomically. Review, verification, allocation transitions and campaign closure write audit and notification outbox atomically. Repositories share the same UnitOfWork; no nested independent commits. Evidence references must pass server authorization checks.

## Matching
Use a read-only REPEATABLE READ transaction to fetch approved items and current allocation totals. Server determines now. Requests sort by verified priority DESC, approved_at ASC, id ASC. Compatible donations have exactly equal category/unit/region/campaign scope (both null counts as equal), unexpired or no expiry, positive outstanding; sort expiry ASC null last, approved_at ASC, id ASC. Closed campaigns do not disqualify already approved scoped records.

```text
for each sorted request:
  for each sorted compatible donation while request local balance > 0:
    q = min(donation.local_outstanding, request.local_outstanding)
    if q > 0:
      emit(donation.id, request.id, q)
      decrement both local balances by q
return proposals
```
No database mutations. Proposal is a recommendation, not an allocation or fairness guarantee.

## Reserve
```text
require active ADMIN and positive q
intent := (actor.id, donation_id, request_id, q)
BEGIN READ COMMITTED
if command_id exists:
    end transaction; return existing allocation only if its intent equals intent
    otherwise return conflict
lock donation THEN request FOR UPDATE
re-read command_id after locks; if present handle as above
re-read current balances and server time
validate both APPROVED, scope/category/unit/region equal, donation unexpired
require q <= min(current outstanding balances)
INSERT RESERVED allocation (reserved_by, command_id, quantity, reserved_at)
INSERT audit + outbox
COMMIT
if unique command conflict:
    ROLLBACK; read winner in a new transaction
    return existing iff actor and all original payload fields match; else conflict
if other error:
    ROLLBACK; report failure, retry only appropriately
```
Different pairs using the same command still hit the global unique constraint. A stale proposal never silently shrinks. Regenerate or explicitly confirm a new smaller candidate and use a new command ID. A repeat command returns the same resource (possibly with later status), never a second reservation.

## Lifecycle
Every change locates immutable parent IDs, locks donation -> request -> allocation, then rechecks role, ownership and current state. Dispatch requires valid reference + reported date no later than server UTC date, and an unexpired donation at server time. Record dispatched_at from server. Confirm full receipt only from DISPATCHED; if the same owning recipient repeats after DELIVERED, return existing result without events. A dispute retains held quantity. Cancellation from RESERVED requires reason; resolution from DISPUTED requires evidence of full receipt or verified return/no delivery, plus reason. A delivered transition records delivered_at; cancellation and dispute reasons are in append-only audit. No partial settlement. All writes are atomic with audit/outbox. Authorization happens before idempotent results are exposed.

## Outbox
Each event captures authorized recipient IDs and minimal nonsensitive message data within domain transaction. A worker begins a transaction, claims one unprocessed event via SELECT FOR UPDATE SKIP LOCKED, inserts one notification per recipient with ON CONFLICT(user_id,event_id) DO NOTHING, sets processed_at and commits. Any failure rolls back; attempts may be incremented separately only if still unprocessed. Use backoff and monitoring. This is for in-app DB notifications, not a promise of exactly-once external delivery.

## Failure/result conventions
401 unauthenticated; 403 (or 404 to avoid leaking record existence) unauthorized; 422 malformed fields; 409 stale state, invalid transition or changed command payload; 5xx unexpected infrastructure failures. No domain mutation on denied/stale operations. No actual API implementation claimed.
