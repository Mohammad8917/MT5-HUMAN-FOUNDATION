# Controlled Execution Backlog

**Register ID:** MT5HF-OPS-BACKLOG-001  
**Version:** 1.0.0  
**Status:** Active operational register — baseline captured from `main` at `c202ffd12709bbe320d0d51473b72301af860787` (2026-12-22).  
**Accountable owner:** Repository/Project Owner. A named delivery owner MUST be recorded before an item enters `IN_PROGRESS`.  
**Authority boundary:** This file schedules and tracks remediation work. It is not a requirements register, compliance register, waiver register, or substitute for the Governance Standard. Requirement IDs, compliance status and evidence remain canonical in `docs/standards/REQUIREMENTS_TRACEABILITY.md`; process and approval authority remain in `docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md`.

## 1. Purpose and operating rule

This is the single ordered queue for cross-document, governance, architecture-readiness and engineering-foundation remediation. New work MUST be added here before it is started. A task discovered during an audit MUST be linked to an existing work item or recorded as a new item here; it MUST NOT become an untracked parallel workstream.

The queue is intentionally small. Split an item only when it has independently verifiable outcomes, a distinct owner, or a dependency that must be gated. Do not create duplicate tasks for the same underlying defect. Link canonical requirement IDs instead of copying their acceptance criteria into this register.

## 2. Priority and status definitions

### Priority

- **P0 — Blocking:** prevents a governed stage transition, implementation readiness, or reliable compliance claim. Work ahead of all lower priorities.
- **P1 — High:** must be completed before the next dependent stage; does not supersede an active P0 item.
- **P2 — Normal:** required maintenance or improvement with no current stage-blocking effect.
- **P3 — Deferred:** valuable but explicitly outside the current stage; requires a reason and review trigger.

Priority is based on impact and dependency, not task size or convenience. Reprioritization MUST include a short rationale and preserve the previous decision in Git history.

### Status

- **QUEUED:** accepted into the ordered backlog but not eligible to start.
- **READY:** dependencies and entry criteria are satisfied; eligible to start when WIP capacity is available.
- **IN_PROGRESS:** active work with a named delivery owner, start date and target review date.
- **BLOCKED:** cannot proceed; blocker, unblock condition and accountable escalation owner are recorded.
- **IN_REVIEW:** implementation is complete and evidence is awaiting independent review.
- **DONE:** exit criteria passed and evidence is linked; completion is not inferred from a merged document or closed task alone.
- **CANCELLED:** explicitly withdrawn with rationale and approval; history is retained.

A status change MUST be evidence-based. `DONE` requires a commit or artifact reference, acceptance evidence, reviewer/decision and completion date.

## 3. Work-in-progress and ageing controls

1. **Global WIP limit: one `IN_PROGRESS` work item.** The next item MUST NOT start until the active item is `DONE`, or is explicitly `BLOCKED` with the blocker recorded. Moving a blocked item out of WIP does not authorize bypassing its stage gate.
2. Only `READY` items may enter `IN_PROGRESS`. Before start, record a named delivery owner, start date, target review date, exact scope, dependencies and acceptance evidence expected.
3. Every `IN_PROGRESS` item MUST have one delivery owner. The Repository/Project Owner remains accountable for queue health and escalation; this does not create shared task ownership.
4. Review the entire queue at least weekly and after every material audit or stage transition. Reconfirm priority, dependency, owner, status and next action.
5. An active item with no recorded progress for 7 calendar days is **STALE** and MUST be reviewed. The owner must record a continue/re-scope/block decision and the reason. A stale item MUST NOT silently remain active.
6. Every `BLOCKED` item MUST state the precise unblock condition, blocker owner and next review trigger. Review blocked items weekly; do not repeatedly start dependent work around them.
7. Do not set arbitrary dates to make the queue look complete. A target review date is required when work starts; dates and estimates must be agreed by the responsible owner.
8. A newly discovered P0 issue may pre-empt the active item only through an explicit owner decision recorded here, including the displaced item's new status and reason.

## 4. Ordered remediation queue

The initial order below is based on the baseline commit above and the live repository configuration inspected for this revision. `UNASSIGNED` is intentional: no individual delivery owner or due date is fabricated. The Repository/Project Owner remains the accountable acting owner until delegation is recorded.

| Work ID | Priority | Status | Scope / expected outcome | Canonical links | Dependencies | Delivery owner | Next action / exit evidence |
|---|---|---|---|---|---|---|---|
| WB-001 | P0 | READY | Complete the normative source inventory across the Master Policy and all specialist standards; map every normative clause exactly once; resolve omissions/duplicates/conflicts; decompose all composite families into independently testable atomic requirements with stable IDs, owners, acceptance criteria and verification controls. | Traceability Matrix; Master Policy; all specialist standards | None | UNASSIGNED — Repository/Project Owner acting owner | Start this as the sole WIP item. Exit only with a reproducible clause-to-requirement inventory, independently checked completeness, zero unexplained duplicates/omissions, and updated matrix. |
| WB-002 | P0 | QUEUED | Establish effective GitHub governance on `main`: required pull requests/reviews/status checks, restricted bypass, and force-push/deletion controls; capture the effective settings as evidence. | Governance §6; Traceability Matrix | WB-001 (requirements/control mapping must identify exact required checks) | UNASSIGNED — Repository/Project Owner acting owner | Inspect and configure the effective ruleset/branch protection; exit only when API read-back proves the settings and required check names are real and applicable. |
| WB-003 | P1 | QUEUED | Establish the reproducible engineering delivery baseline: project metadata, locked dependencies, CI workflows, full supported stable CPython matrix, quality/type/test/security/build gates, and exact-commit run evidence. | Delivery Standard §§1–7; Master Policy §§2–5; Testing Standard | WB-001; WB-002 | UNASSIGNED — Repository/Project Owner acting owner | Define the minimal implementation scope from atomic requirements; exit only with reproducible configuration and successful required CI evidence on every declared supported interpreter. |
| WB-004 | P1 | QUEUED | Complete source/document responsibility and non-overlap evidence: validate each document's canonical scope/owner, reconcile requirement ownership, and record duplicate/conflicting responsibility findings and closures. | Governance §§9–10; Architecture Standard §§3–4, 11 | WB-001 | UNASSIGNED — Repository/Project Owner acting owner | Produce a path-by-path ownership and overlap audit with one canonical owner per responsibility and evidence for each resolved conflict. |

## 5. Baseline facts and current blockers

These are observations at the baseline commit, not claims that the controls are permanently absent:

- The traceability matrix is version 1.1.5 and contains 169 requirement rows: 132 marked `Family — decomposition pending`, 39 marked `Atomic`, all 169 `NOT ASSESSED`, and all 169 evidence references are `Not yet recorded`.
- The matrix itself states that the exhaustive source-inventory audit has not passed. Therefore WB-001 is the first gate and implementation-readiness/full-compliance claims remain blocked.
- The `main` branch read-back reports `protected=false`; the repository rulesets endpoint returned an empty list. Effective branch governance is therefore not evidenced.
- The Actions runs endpoint returned zero workflow runs at baseline. This is not proof that no external checks exist, but there is no repository Actions-run evidence in this snapshot.
- The repository tree at baseline contains policy/documentation files but no `pyproject.toml`, maintained Python source tree, test suite, or `.github/workflows` directory. Do not claim executable CI, test coverage or implementation compliance from policy documents alone.

## 6. Change protocol

For each work item, record:

- Exact scope and out-of-scope boundaries.
- Requirement IDs affected (do not duplicate their full definitions here).
- One delivery owner and the accountable owner.
- Priority rationale, dependencies and entry criteria.
- Start date, target review date and current status.
- Changed paths and exact commit SHA.
- Verification commands/results, CI run identifiers, skips/exclusions and environment.
- Reviewer, decision, residual risks and next review trigger.

Update this register in the same change that changes a work item's scope, priority, dependencies, owner or acceptance state. Keep completed and cancelled rows as history; never delete them to make the queue appear smaller. New work MUST be appended or inserted by explicit priority decision, not started informally.

## 7. Stage gate

WB-001 is the only item initially marked `READY`. The global WIP limit is one. No downstream item may start until its listed dependencies and the applicable Governance §11 entry/exit criteria are satisfied. A lower queue count, a green isolated check, or a document revision does not by itself authorize a stage transition.
