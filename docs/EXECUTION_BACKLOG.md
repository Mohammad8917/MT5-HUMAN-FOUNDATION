# Controlled Execution Backlog

**Register ID:** MT5HF-OPS-BACKLOG-001  
**Version:** 1.3.4  
**Status:** Active operational register — baseline refreshed from `main` at `fa1bf8ba2a8434fbc853676b175976c1cc5e2bf9` (2026-12-22).  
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

The order below is based on the baseline commit above and the live repository configuration inspected for this revision. WB-001 is the only active item. For this bounded remediation batch, execution is delegated to the ChatGPT-assisted maintenance session at the repository owner's request; the Repository/Project Owner remains accountable and must independently accept the resulting evidence. The target review checkpoint is 2026-12-22; this is not a promise that all remaining work will be completed by that date.

| Work ID | Priority | Status | Scope / expected outcome | Canonical links | Dependencies | Delivery owner | Next action / exit evidence |
|---|---|---|---|---|---|---|---|
| WB-001 | P0 | IN_PROGRESS | Complete one clause-level source inventory across the Master Policy and all specialist standards; map every normative clause exactly once; reconcile canonical ownership and document overlap; decompose composite families into independently testable atomic requirements with stable IDs, owners, acceptance criteria and verification controls. | Traceability Matrix; Master Policy; all specialist standards; Governance §§9–10; Architecture §§3, 11 | None | ChatGPT-assisted remediation session (delegated for this batch); Repository/Project Owner accountable | Current batch: clause-level source inventory, exact requirement/source mapping, duplicate and ownership review. Start: 2026-12-22. Review checkpoint: 2026-12-22. Exit only with reproducible source-to-requirement mapping, independent completeness review, zero unexplained omissions/duplicates and updated matrix. Progress: Delivery v1.0.6 now separates package-relative imports from current-working-directory/developer-path independence; Governance v1.0.8 decomposes Master/specialist authority and conflict-resolution rules; Testing v1.1.1 separates automated tests from repeatable tests without changing the accepted Master Policy. `DEL-008`, `GOV-033` and `TEST-002` were resolved into atomic requirements; `DEL-009`, `GOV-034`, `GOV-035` and `GOV-036` were already made atomic. Current matrix v1.3.44: 546 unique rows; 530 Atomic; 16 Family; 501 Mandatory; 44 Recommended; 1 Optional; 539 Not assessed; 7 Not applicable; 539 evidence references remain unrecorded; zero rows outside the contiguous table. A fresh row-by-row recount of all 546 matrix entries found 659 source-reference entries across the nine standards (semicolon-delimited references, splitting only outside parenthetical notes and carrying forward the domain label for continuation references). All 659 entries were mapped to a known source document; this count is not itself proof that every cited section-level reference is clause-specific or that the source inventory is exhaustive. A targeted numbered-clause scan of the active non-deferred standards also found two previously unmapped Governance clauses (`§1.10` and `§3.3`); both now have separate requirement IDs `GOV-083` and `GOV-084` in matrix v1.3.44. This targeted correction does not establish full WB-001 closure. Integrity checks: 9 canonical owner labels; one owner per row; zero invalid enforcement classes; zero invalid status values; zero exact duplicate acceptance criteria among active rows; zero duplicate primary-source mappings outside the deferred Quality/Typing scope. Remaining active section-only primary references: 24 by an independent row-by-row count of the 544 matrix entries (primary source field only; a reference is counted when it names a section without a clause/subclause number): Master 2 (`GOV-026`, `GOV-027`) and Quality 22 (`QUAL-001`, `QUAL-003`, `QUAL-004`, `QUAL-006`–`QUAL-013`, `QUAL-014`–`QUAL-018`, `QUAL-041`–`QUAL-046`). All 22 Quality references remain within the explicitly deferred Quality scope; the two Master references remain within the deferred Master scope. This supersedes the prior 25 / Quality 23 count. Remaining Family rows (16): `GOV-026`, `GOV-030`, `PY-003`, `PY-008`, `PY-010`, `PY-011`, and ten Quality rows (`QUAL-001`, `QUAL-002`, `QUAL-003`, `QUAL-005`, `QUAL-006`, `QUAL-014`, `QUAL-015`, `QUAL-017`, `QUAL-018`, `QUAL-030`). `TEST-002` is resolved and is not part of the remaining 16. The 16 remaining families are confined to the deferred Master/Python/Quality scope. The Quality and Typing Standard and separately deferred Python coding-style list remain intentionally untouched. Master Policy v1.3.5 remains Accepted; specialist-standard owner approvals remain pending. No implementation readiness is proven: 537 requirements remain Not assessed with no recorded evidence; branch-protection enforcement and actual CI execution have not been proven in this audit. Historical checkpoint comparison `fa1bf8b` → `1bf3799` was 71 commits ahead, 0 behind, with nine documentation files changed on `main`. It is not the current head. The prior audit head was `26f06ad0535073287219b606f539137506b74c2d` (72 commits ahead of `fa1bf8b`). The subsequent controlled documentation corrections were committed directly to `main`: `77cb227826b0bb60bca132320e609a846143b103` (backlog reconciliation), `90c65a4cb529a66c73d755caed888a2ec9027caf` (backlog version 1.3.1), and `87e5f12a3994866ce4ee807fdf87aa70380bcc47` (matrix version 1.3.43 and status snapshot). No new branch was created. Next step requires explicit authorization to reopen the deferred Master/Python/Quality scope; until then, do not modify those files or claim WB-001 complete. WB-002 and WB-003 remain queued. |
| WB-002 | P0 | QUEUED | Establish effective GitHub governance on `main`: required pull requests/reviews/status checks, restricted bypass, and force-push/deletion controls; capture the effective settings as evidence. | Governance §6; Traceability Matrix | WB-001 (requirements/control mapping must identify exact required checks) | UNASSIGNED — Repository/Project Owner acting owner | Inspect and configure the effective ruleset/branch protection; exit only when API read-back proves the settings and required check names are real and applicable. |
| WB-003 | P1 | QUEUED | Establish the reproducible engineering delivery baseline: project metadata, locked dependencies, CI workflows, full supported stable CPython matrix, quality/type/test/security/build gates, and exact-commit run evidence. | Delivery Standard §§1–7; Master Policy §§2–5; Testing Standard | WB-001; WB-002 | UNASSIGNED — Repository/Project Owner acting owner | Define the minimal implementation scope from atomic requirements; exit only with reproducible configuration and successful required CI evidence on every declared supported interpreter. |


## 5. Baseline facts and current blockers

These are observations at the baseline commit, not claims that the controls are permanently absent:

- The traceability matrix is version 1.3.17 and contains 319 unique requirement rows: 76 marked `Family — decomposition pending`, 243 marked `Atomic`, all 319 `NOT ASSESSED`, and all 319 evidence references are `Not yet recorded`. These counts were recalculated from the live matrix at baseline `fa1bf8ba2a8434fbc853676b175976c1cc5e2bf9`.
- At baseline, the matrix stated that the exhaustive source-inventory audit had not passed. Therefore WB-001 is the first gate and implementation-readiness/full-compliance claims remain blocked.
- The `main` branch read-back reports `protected=false`; the repository rulesets endpoint returned an empty list. Effective branch governance is therefore not evidenced.
- The Actions runs endpoint returned zero workflow runs at baseline. This is not proof that no external checks exist, but there is no repository Actions-run evidence in this snapshot.
- The repository tree at baseline contains policy/documentation files but no `pyproject.toml`, maintained Python source tree, test suite, or `.github/workflows` directory. Do not claim executable CI, test coverage or implementation compliance from policy documents alone.

### 5.1 Consolidation decision and initial inventory progress

- Former work item WB-004 (document ownership/non-overlap) is merged into WB-001. It is not a separate workstream because its source inventory, canonical ownership, and overlap checks are inseparable parts of the same clause-to-requirement audit. The old WB-004 identifier is retired by this merge and MUST NOT be reopened as a duplicate task; its scope remains mandatory within WB-001.
- Initial document-level inventory has identified the Master Policy plus eight specialist standards. Each has a stable Document ID, version, scope/authority declaration and a Document Owner field. The Master Policy is marked Accepted; the eight specialist standards currently state that owner approval is pending and implementation compliance is not assessed.
- Historical owner-map reconciliation at the 333-row checkpoint: all 333 matrix rows used one of nine exact domain-specific acting-owner labels, each matching the canonical subject in Governance §9.0. This is historical and must not be read as the current 544-row count. No inconsistent aliases such as `Quality` versus `Quality and Typing`, `Testing` versus `Testing and Verification`, or `Delivery` versus `Delivery and CI` remain. No named specialist-domain delegation is recorded; the Repository/Project Owner remains the single acting accountable owner across all nine domains.
- Earlier traceability corrections remain in force, including QUAL-019 and the REL-005/REL-006 separation. Security §§5.1–5.7 retain separately identifiable source clauses and aligned matrix references. In the testing pass, golden-file provenance and update review remain separately mapped to `TEST-014` and `TEST-020`; test-layer declaration and mocked-versus-real integration evidence remain separately mapped to `TEST-021` and `TEST-007`. The testing refinement gives unique subclauses to coverage baseline/mechanics, mutation-testing recommendation and controls, requirement-verification obligations, and acceptance-evidence categories. `TEST-004`, `TEST-006` and `TEST-016` map to narrower atomic obligations; `TEST-022` through `TEST-028` record separately testable public-behavior, mutation-control and evidence obligations. The coverage family has been decomposed into Testing §§6.1.1–6.2.6: `TEST-005` preserves the mandatory 100.0% executable-line and branch thresholds, and `TEST-029` through `TEST-042` separately map production-code scope, supported CPython execution, exclusion boundaries and controls, no-waiver/refactoring rules, anti-gaming, coverage interpretation, tool configuration, report formats, source-inventory validation, invalid-evidence rejection, exact-commit evidence and the prohibition on changed-line substitution. The test-strategy family has also been decomposed: `TEST-001` maps strategy derivation from applicable requirements/contracts/invariants/failure modes/risk; `TEST-043` maps component criticality to test layers and evidence; `TEST-044` maps layer selection to component boundaries and applicable risks. Existing `TEST-021` and `TEST-007` source references were updated to §§2.2 and 2.3 after the new §2.1 clause was introduced. The Testing Standard is canonical and Master Policy §§2.1 and 11.8 remain supporting references for coverage. These are source/register refinements only, not implementation evidence. At the historical 333-row checkpoint, the matrix contained 263 Atomic and 70 Family rows; all 333 were NOT ASSESSED and all 333 evidence references were unrecorded. This historical metric is superseded by the current v1.3.42 snapshot above.
- The matrix source-inventory gate was clarified: each atomic normative subclause maps to exactly one stable requirement ID; a compound source clause must first be split into identifiable subclauses; section-only references are insufficient where a section contains multiple obligations.
- Latest WB-001 batch: Architecture §3.1 was split into ten separately identifiable component-responsibility clauses. The former composite `MT5HF-ARCH-005` was replaced by ten atomic requirements (`MT5HF-ARCH-005` and `MT5HF-ARCH-056`–`MT5HF-ARCH-064`). The source now separates module/package/source-file responsibility (owned by `MT5HF-ARCH-002` / Architecture §3) from class/function/method/service/adapter responsibility (Architecture §3.1), removing the previously overlapping scope. This is a policy/traceability refinement only; all affected requirements remain `NOT ASSESSED` and no implementation evidence is claimed.
- Latest WB-001 consistency batch, validated through `main` commit `c522fbed932e6ac0186db7ea70013f49e4a50837`: Architecture Standard v1.0.7 now has exact numbered source clauses for module/package metadata (§§3.1.1–3.1.11), component responsibility (§§3.2.1–3.2.10), dependency direction (§§4.1–4.7), boundary contracts (§§5.1–5.9), layering (§§6.1–6.5), state/events/lifecycle (§§7.1–7.9), and architecture fitness controls (§§8.1–8.4.2). Corresponding matrix references were updated to exact subclauses. Six former architecture families (`ARCH-002`, `ARCH-003`, `ARCH-006`, `ARCH-007`, `ARCH-015`, `ARCH-032`) were made atomic or decomposed; new IDs `ARCH-065`–`ARCH-078` were added.
- Testing Standard v1.1.0 now has separate source clauses for test-data rules and golden-file provenance/update review/filesystem independence (§§7.1–7.4). Matrix references `TEST-013`, `TEST-014`, `TEST-020`, and `TEST-015` were aligned to those exact clauses.
- Historical matrix snapshot at the 333-row checkpoint: 333 unique requirements, 263 Atomic, 70 Family, 304 Mandatory, and 29 Recommended. All 333 were `NOT ASSESSED`; all 333 evidence references were `Not yet recorded`. This historical snapshot is superseded by the current v1.3.42 snapshot in WB-001.
- Historical source-reference integrity check at the 333-row checkpoint found no unresolved section references, but 79 citations pointed only to 26 sections containing multiple normative clauses, affecting 76 rows (53 Atomic and 23 Family). This historical finding is not a current count; current exact-reference validation is the 655-reference check recorded in WB-001, with 25 active section-only primary references still open (Master 2; Quality 23).
- This is still a document-level first pass only. Normative-clause completeness, exact source mapping for all rows, duplicate intent, and atomic decomposition remain open; WB-001 MUST NOT be marked DONE based on these corrections.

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

WB-001 is the only item marked `IN_PROGRESS`. The global WIP limit is one. No downstream item may start until its listed dependencies and the applicable Governance §11 entry/exit criteria are satisfied. A lower queue count, a green isolated check, or a document revision does not by itself authorize a stage transition.
