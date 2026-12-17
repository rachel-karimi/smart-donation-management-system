# 05 — Traceability and design validation

These are planned implementation verification cases; diagram syntax/render checks are separate and do not establish backend correctness or native VP import compatibility.

| Requirement | Use case | Model(s) | Verification case |
|---|---|---|---|
| FR-01 | UC-01 | 01,02,14,19 | V01: admin self-registration rejected; pending org denied |
| FR-02 | UC-02 | 01,02,03,04,05,14 | V02: zero amount rejected; valid submission pending |
| FR-03 | UC-03 | 01,02,03,04,05,14 | V03: invalid unit rejected; verified priority required on approval |
| FR-04 | UC-04 | 04,05,10,13,19 | V04: rejected record never matches; returned item can resubmit |
| FR-05 | UC-05 | 06,07,10,11 | V05: deterministic order; wrong region, unit, scope, expiry excluded |
| FR-06 | UC-06 | 03,07,08,09,11 | V06: concurrent 8+8 against 10 allows at most 10; duplicate id no extra allocation |
| FR-07 | UC-07/08/09 | 08,09,12 | V07: receipt before dispatch rejected; dispute retains reservation |
| FR-08 | UC-10 | 02,03,13,14 | V08: unauthorized organization cannot submit; inactive campaign rejects new pledge |
| FR-09 | UC-04/06/07/08/09/13 | 09,10,11,12,17 | V09: failed worker retries; unique notification per event and user |
| FR-10 | UC-11 | 01,03,10,11 | V10: reserved and delivered separate; ownership scoped; unit grouped |
| FR-11 | All | 01,09,10,11 | V11: cross-owner action denied; audit present for mutations |
| FR-12 | UC-12 | 13,14 | V12: closure blocks new pledges, existing allocation can complete |
| NFR-01/05 | UC-05/11 | 06,07,15 | V13: performance benchmark and query plan |
| NFR-02/06 | All | 10,11,15 | V14: access control, secure storage, audit and failure injection |
| NFR-03 | Operational | 15 | V15: backup restore and uptime measurement |
| NFR-04 | All user cases | 14 | V16: keyboard and validation walkthrough |

## Invariant walkthrough (design reasoning)
Donation 10 units, request A 6 and B 8. Reserve 6 to A; donation remaining 4. Reserve 4 to B; remaining 0. Delivery of A moves 6 from reserved to delivered; remaining stays 0. Cancelling B releases 4; remaining becomes 4. This illustrates conservation but is not an executed test.

## Release checklist
- Import each model into native Visual Paradigm; inspect relationships, multiplicities, arrows and diagram types.
- Consolidate duplicate imported model elements by identity; attach use case scenarios and requirement IDs.
- Recreate native UX wireframes using `ux/wireframes/` and the NSU catalog; draw ERD if import is not faithful, and deployment if required.
- Run actual implementation tests if a prototype is later built.
- Verify team credit and publishing rights before public release.

## Additional critical implementation cases
- V17: Campaign ACTIVE outside interval rejects new submissions; CLOSED rejects new scoped submissions but permits matching eligible prior approved pairs. Closing and submitting concurrently serialize through the campaign lock.
- V18: Same command ID + same admin and payload returns the original allocation even after expiry; reused command with different admin/payload returns conflict. Concurrent different pairs with same command create only one allocation.
- V19: Concurrent reservation and cancellation/receipt cannot over-allocate; unauthorized delivery replay cannot expose the allocation.
- V20: Outbox worker crash before commit leaves no processed event or partial committed notifications; two workers do not process the same locked event concurrently.
- V21: Returned owner correction updates the same record; inappropriate role, approval priority, missing reason/evidence, or expired campaign scope rejected.
- V22: Pending/rejected organization cannot create campaign or access campaign reports; verification requires admin and records reason, audit, outbox.
