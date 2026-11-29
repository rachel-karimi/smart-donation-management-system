# 01 — Requirements and analysis

## Objective and boundary
Coordinate charitable aid with traceable approvals and delivery. The system records pledges and quantities; it does not verify identity with a government service, move funds, detect fraud automatically or dispatch logistics in v2.0. Supporting documents are restricted to the owner and authorized administrators. Organization accounts are verified before activation. All four actors authenticate; an account has one role in this baseline. Administrators are provisioned, not publicly registered.

## Functional requirements
| ID | Requirement | Acceptance condition |
|---|---|---|
| FR-01 | Register donor, recipient or organization; authenticate and edit own profile. | Unverified organization cannot create campaign; admin self-registration rejected. |
| FR-02 | Donor submits donation with category, unit, quantity, region, optional expiry and optional campaign. | Positive quantity, valid category/unit and active campaign when selected; creates PENDING_REVIEW. |
| FR-03 | Recipient submits request with category, unit, quantity, region, priority evidence and optional restricted attachment. | Positive quantity and valid fields; creates PENDING_REVIEW; priority verified by admin. |
| FR-04 | Admin approves, rejects or returns donation/request/campaign for correction. | Every decision records actor, time and reason; rejected item is excluded. |
| FR-05 | Matching engine proposes compatible approved donations and requests in deterministic priority order. | Category/unit, region, expiry, scope, and available quantities enforced; proposal alone changes no quantity. |
| FR-06 | Admin confirms proposal to reserve quantities in an atomic transaction. | Revalidation, positive amount, idempotency and no over-allocation under concurrency. |
| FR-07 | Donor records dispatch; recipient confirms receipt; admin may cancel before dispatch or resolve dispute with evidence. | Valid transitions only; confirmed quantity never counted twice; receipt timestamp stored. |
| FR-08 | Verified organization submits campaign and monitors authorized campaign summary; donor chooses approved active campaign. | Campaign accepts new pledges only while ACTIVE; contributions remain traceable to donation. |
| FR-09 | System sends in-app notifications for approval, rejection, reservation, dispatch, delivery and cancellation. | Notification is queued atomically with domain change and retried independently. |
| FR-10 | Admin accesses aggregate operational reports; users view their own history; organization views own campaign aggregates. | Reserved and delivered quantities shown separately; no unauthorized personal data. |
| FR-11 | Enforce role and ownership checks on every protected operation and audit important changes. | Unauthorized request denied without data mutation; audit event links actor and object. |
| FR-12 | Admin closes campaign; closure blocks new pledges but existing allocations can finish. | Closed campaign cannot receive new pledges; reports remain accessible. |

## Nonfunctional requirements (proposed acceptance targets, not results)
| ID | Requirement | Verification plan |
|---|---|---|
| NFR-01 | Matching proposal latency p95 <= 2 s for up to 1,000 eligible donations and 1,000 requests, on a documented baseline host. | Repeatable load test; disclose hardware and query indexes. |
| NFR-02 | TLS in transit, password hashing, access-controlled document storage; no raw passwords or documents in logs. | Security configuration review and authorization tests. |
| NFR-03 | Target monthly availability 99% excluding agreed maintenance; daily backup; target RPO 24h and RTO 4h. | Monitor uptime and perform restore exercise. |
| NFR-04 | Core forms are keyboard operable, show field-specific validation and confirmation. | Accessibility and task walkthrough. |
| NFR-05 | Pagination and indexed queries for lists; matching runs outside UI request when needed. | Load and query-plan tests. |
| NFR-06 | Audit events append-only at application level; UTC timestamps; notification retries do not change committed business data. | Failure-injection and audit integrity checks. |

## Use cases
| ID | Primary actor | Preconditions | Main flow | Alternative / postcondition |
|---|---|---|---|---|
| UC-01 Account management | Donor / Recipient / Organization / Admin | Role eligibility | Register permitted role or sign in; edit own profile | Invalid credentials denied; org pending verification; admin provisioned |
| UC-02 Submit donation | Donor | Active account | Enter category/unit/quantity/region/expiry; optionally choose active campaign; submit | Invalid fields shown; item pending review |
| UC-03 Submit request | Recipient | Active account | Enter category/unit/quantity/region/priority evidence; submit | Invalid fields shown; item pending review |
| UC-04 Review submission | Admin | Pending item | Inspect evidence; approve, reject or request correction | Decision audited; owner notified; corrected item resubmitted |
| UC-05 Propose match | Admin (system computes) | Approved eligible items | Rank requests; filter donations; construct quantity proposals | No eligible pair yields empty proposals; no reservation |
| UC-06 Reserve allocation | Admin | Candidate proposal | Lock rows, recheck rules, reserve and log; enqueue notification | Stale or duplicate command returns conflict or previous result; no excess reservation |
| UC-07 Dispatch donation | Donor | Own RESERVED allocation | Record dispatch reference/time | Invalid state denied; becomes DISPATCHED |
| UC-08 Confirm receipt | Recipient | Own DISPATCHED allocation | Confirm full allocated quantity | Discrepancy reported to admin; no automatic partial settlement; successful receipt becomes DELIVERED |
| UC-09 Resolve/cancel allocation | Admin | RESERVED or DISPUTED | Cancel before dispatch, or review documented dispute and settle as delivered or cancelled | Post-dispatch cancellation only after verified return/no delivery; release reservation on cancellation |
| UC-10 Manage campaign | Organization | Verified active account | Submit campaign; admin reviews via UC-04; view summary | Return/reject; close by admin via UC-12 |
| UC-11 View reports/history | Admin / Donor / Recipient / Organization | Authenticated | Query authorized metrics or own history | Access denied outside scope; no mixing of reserved and delivered |
| UC-12 Close campaign | Admin | Active campaign | Close to new pledges; allow existing allocations to settle | Audit closure; no new campaign pledges |
| UC-13 Read notifications | All roles | Authenticated | Read own notifications, mark read | Ownership enforced |

## Business rules
- BR-01: Use integer quantities in a category-specific indivisible base unit (including currency minor units); no floating-point money and no conversion between units. Do not sum across categories/units in reports.
- BR-02: Approval state is independent of fulfillment. Only APPROVED items participate; campaign closure does not revoke prior approved campaign pledges. Rejected or returned items do not match.
- BR-03: Donation and request region must match; request may specify a campaign or none. Exact campaign scope equality is required (including both null). Campaign-scoped request is accepted only while campaign ACTIVE at submission. This is a conservative v2 assumption.
- BR-04: Outstanding = total − reserved − delivered, where reserved includes RESERVED, DISPATCHED and DISPUTED. Both outstanding quantities must remain >= 0.
- BR-05: Allocation amount is min(donation outstanding, request outstanding). Partial allocation of a request across several donations is allowed; no partial receipt within one allocation.
- BR-06: Priority is admin-verified integer 1–5; waiting order uses approval timestamp. Expiry must be strictly later than matching/reservation timestamp; expiry does not undo a reservation already made. Expired reservations require admin review before dispatch.
- BR-07: After approval, material fields are immutable. No automatic rescoring, fraud claims, or live payment integration.
- BR-08: A campaign closes explicitly; target achievement is a reported metric, not automatic closure. Campaign totals group by unit/category; baseline targets use one declared category/unit. All campaign-linked items must use that pair.
