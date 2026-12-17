# 06 — Redesign decisions and provenance

Original source: coursework brief; phase 1 (requirements, use cases, activity/state/sequence, ERD, CRC and analysis class); phase 2 (context, deployment and components); phase 3 (design classes, pseudocode, data access and deployment); course instruction defines UX as phase 4. Original files are intentionally not redistributed here. The following are proposed redesign decisions, not claims about the original team's implementation.

| ID | Original issue / ambiguity | v2 decision |
|---|---|---|
| D01 | User subclass model vs separate database tables | One user entity with explicit role; role checks across services |
| D02 | Review before matching in activity but matching triggered on request submit in pseudocode | Pending review always excludes item; matching read-only after approval |
| D03 | Assignment updates fulfillment without a complete quantity model | Allocation entity links donation/request; derive balances from status |
| D04 | Method headings and pseudocode swapped (phase 3 p.9) | Separate matching, priority, campaign and allocation operations |
| D05 | Campaign quantity/status and donation status conflated | Campaign scope and lifecycle independent of delivery |
| D06 | Vague priority, expiry, location rules | Deterministic rule-based algorithm; exact region/unit/scope; explicit ties |
| D07 | Deployment included Java artifacts and several servers | Proposed modular monolith; technology-neutral services, PostgreSQL target |
| D08 | External payment and identity boxes implied integration | Explicitly out of scope; monetary pledges only |
| D09 | Logging/notification side effects not atomic | Audit/outbox same transaction; idempotent worker |
| D10 | No measurable performance/restore criteria | Proposed measurable targets and verification plan |
| D11 | No phase 4 deliverable supplied | Newly authored content objects, 13 NSU pairs, wireframes and scenario prototype (v2.1) |
| D12 | No documented concurrency control | Row lock order, unique idempotency key, transactional revalidation |

Open decisions: real payment handling, eligibility rules for sensitive evidence, privacy retention period, cross-region aid, multi-role accounts, campaign target policy and handling partial receipt. These should be stakeholder-reviewed before implementation. No native Visual Paradigm file or verified VP render is supplied; phase 4 includes browser-rendered wireframes and Graphviz SVGs.

## Diagram revision (proposed v2.2 design)
- D13: Use one Campaign.status enum, eliminating contradictory approval/lifecycle combinations. Date interval is a separate submission guard.
- D14: Require actor-bound reservation replay and current balances after deterministic locks; unique collision handled after rollback.
- D15: Represent organization verification in account state diagram (19), use existing review flow and plan limited organization workspace.
- D16: Use server timestamps, preserve user-reported dispatch date separately, include priority evidence/description/audit evidence references in persistence.
- D17: Claim, deduplicate, mark outbox processed in one transaction for in-app delivery. Preserve original demo; revised UX design has guarded routes and role-local view models.
