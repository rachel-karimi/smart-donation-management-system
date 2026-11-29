# 03 — Component-level design

## Interfaces and responsibilities
| Interface / operation | Contract |
|---|---|
| DonationService.submit(actor, input) | Donor only; validate and persist pending donation. |
| RequestService.submit(actor, input) | Recipient only; validate and persist pending request. |
| CampaignService.submit(actor, input) / close(actor,id) | Verified organization submits; admin closes. |
| ReviewService.decide(actor, entity, decision, reason) | Admin only; verify transitions and priority; audit/outbox in same transaction. |
| MatchingService.propose(actor, now) | Admin only; read-only candidate list; no mutations. |
| AllocationService.reserve(actor, commandId, proposal) | Admin; transaction, locks, revalidation, idempotency. |
| AllocationService.dispatch(actor,id,reference) | Owning donor; RESERVED -> DISPATCHED; check expiry. |
| AllocationService.confirm(actor,id) | Owning recipient; DISPATCHED -> DELIVERED. |
| AllocationService.dispute(actor,id,reason) | Owning recipient; DISPATCHED -> DISPUTED. |
| AllocationService.resolve(actor,id,outcome,reason) | Admin; DISPUTED -> DELIVERED/CANCELLED with evidence. |
| AllocationService.cancel(actor,id,reason) | Admin; RESERVED -> CANCELLED. |
| ReportService.query(actor,filters) | Role/ownership-scoped read-only aggregation. |
| NotificationWorker.process(eventId) | At-least-once outbox processing with deduplicated notification rows. |

## Matching algorithm (proposed deterministic baseline)
Inputs: approved donations, approved requests, allocation balances, now UTC. Exclude expired donations and exhausted balances. Sort requests by verified priority descending, approved_at ascending, id ascending. For each request, consider donations with same category, unit, region and campaign scope; sort by expiry ascending (null last), approved_at ascending, id ascending. Compute min of temporary available balances. Emit candidate pair and quantity, decrement only in-memory balances. No database mutation. Admin may confirm any proposal subject to current validity; ordering is recommendation, not enforced allocation fairness. No ML or fraud-detection claim.

```text
propose(actor, now):
  require ADMIN
  read consistent snapshot of approved items and allocation totals
  for request in sorted eligible requests:
    for donation in sorted eligible compatible donations:
      q = min(local_remaining[request], local_remaining[donation])
      if q > 0:
        emit(donation.id, request.id, q)
        local_remaining[request] -= q
        local_remaining[donation] -= q
  return proposals

reserve(actor, command_id, donation_id, request_id, q):
  require ADMIN; require q > 0
  begin transaction
  lock donation then request FOR UPDATE
  if command_id exists:
    return prior result if actor-independent payload matches, else conflict
  recompute balances from allocation status rows
  verify approval, category, unit, region, scope, expiry, balances
  if q > min(current donation outstanding, current request outstanding): conflict
  insert RESERVED allocation with unique command_id
  insert audit event and outbox event
  commit; return allocation
  on unique-command conflict: rollback; read prior result and compare payload
```

The original proposal quantity must still fit both current balances; otherwise return a conflict. An admin can submit a newly confirmed smaller proposal. Every lifecycle update locks donation then request then allocation, checks role/ownership and current state, and changes status with audit/outbox in one transaction. DISPUTED remains reserved. DELIVERED moves quantity from reserved to delivered; CANCELLED releases reserved quantity. Repeated same-state delivery confirmation returns existing result without new events; invalid transitions fail.

## Failure handling
| Condition | Expected behavior |
|---|---|
| Stale candidate | Conflict; regenerate proposals |
| Duplicate command ID, same payload | Return existing allocation |
| Duplicate command ID, different payload | Conflict |
| Notification outage | Business transaction remains committed; worker retries |
| Evidence unavailable | Admin review not completed until evidence resolved |
| Dispatched aid not received | Recipient opens dispute; admin investigates |
| Expiry before dispatch | Block dispatch; admin cancels or replaces |

## Data-access and transaction design
Repository operations: findById, findApprovedEligible, lockById, save, sumByStatus; allocation repository additionally findByCommandId. Repositories share one unit of work; no independent commits inside services. Unique constraint on command_id is final concurrency guard. Reports use derived balances from Allocation, and group totals by category/unit. Password hashes and evidence are never exported to analytics.
