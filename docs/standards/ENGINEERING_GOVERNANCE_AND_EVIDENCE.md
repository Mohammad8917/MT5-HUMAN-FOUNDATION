# Engineering Governance and Compliance Evidence Standard

**Document ID:** MT5HF-STD-GOV-001  
**Version:** 1.0.5  
**Status:** Revision updated for alignment with Master Policy v1.3.5; owner approval of this revision pending; implementation compliance not assessed.  
**Authority:** Canonical authority for governance roles, approvals, waivers, evidence gates, ownership-map maintenance and conflict resolution. It does not own specialist technical controls or the traceability data itself.
**Document Owner:** Repository/Project Owner; any delegated owner MUST be explicitly recorded in the Governance ownership map.  
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative language:** MUST / MUST NOT are mandatory; SHOULD / SHOULD NOT are recommendations requiring a documented reason to deviate; MAY is optional. Unmodalized imperatives are interpreted as SHOULD unless the canonical requirement ID establishes a mandatory control.

## 1. Governance model

Every normative requirement MUST have a stable identifier, source clause, accountable owner, applicability, enforcement classification, acceptance criterion, verification method and evidence reference. Requirements MUST be traceable from policy to implementation and from implementation back to policy.

The project MUST distinguish policy authority from technical enforcement. A written requirement is not technically enforced merely because it exists in a document. A CI workflow is not a required gate unless repository settings require it. A passing test does not prove requirements the test does not exercise.

## 2. Enforcement classes

Each requirement MUST be classified using one or more exact values from this closed set (case-sensitive; no synonyms or free-form compound labels):
- `Automated`: enforced by deterministic tooling or CI.
- `Architecture-enforced`: constrained by module/interface structure and fitness tests.
- `Review-enforced`: assessed by required human review.
- `Operational`: verified in a controlled runtime or deployment procedure.
- `Evidence-only`: requires a documented artifact or audit result.

The register MUST store multiple applicable classes as a semicolon-delimited set of exact enum values. `Review`, `Governance`, `Manual`, and other aliases are invalid values. Governance is an ownership/process domain, not an enforcement class. A requirement without a verified enforcement mechanism MUST be reported as not technically enforced.

## 3. Compliance register

The Requirements Traceability Matrix is the sole canonical register and MUST contain, for every requirement:
- Stable Requirement ID and exact canonical source clause.
- Normative classification (`Mandatory`, `Recommended`, or `Optional`). `Mandatory` maps to MUST/MUST NOT; `Recommended` maps to SHOULD/SHOULD NOT; `Optional` maps to MAY. The classification MUST preserve the force of the canonical source clause.
- Applicability and scope, including affected components or an explicit `All repository` scope.
- Exactly one accountable Requirement Owner.
- Acceptance criterion.
- One or more exact enforcement classes and the specific control for each class.
- Evidence reference/location and exact commit/run identity, or `Not yet recorded`.
- Status: Compliant, Non-compliant, Not assessed, Not applicable, or Waived.
- Last verified date and next review date; unverified records MUST say `Not yet verified` and state the event/date that triggers the next review.

Aggregate percentages MUST NOT obscure critical gaps. Report counts by severity and identify all blocking requirements.

A grouped/family row is provisional only. Before implementation readiness or compliance can be claimed, every independently testable obligation MUST have its own atomic requirement ID, acceptance criterion, verification control and accountable owner. A grouped row MUST be explicitly marked `Family — decomposition pending` and MUST remain Not assessed.

## 4. Change and review governance

Each change MUST state scope, changed files, purpose, design decisions, assumptions, constraints, contracts affected, risks, tests, evidence and known limitations. Architectural or security-sensitive changes require the relevant specialist review.

Policy amendments MUST identify clauses, compatibility impact, migration, affected standards and enforcement changes. The previous accepted policy remains authoritative until the amendment is approved and merged. History MUST remain auditable.

## 5. Waivers

A waiver MUST be specific, time-limited, owned, approved by the correct authority, and include rationale, risk, compensating controls, evidence and expiry. Expired waivers automatically become non-compliance. Waivers MUST NOT silently become permanent design decisions.

## 6. GitHub governance

The target branch MUST use verified branch protection or rulesets with pull requests, required reviews, required status checks, restricted bypass, and appropriate restrictions on force-push/deletion. CODEOWNERS SHOULD be used for sensitive policy and architecture paths. Settings MUST be inspected and evidence retained; documentation alone is not proof.

If the integration cannot inspect or modify a setting, status MUST remain Not assessed. Never claim a protection is enabled without reading the effective repository settings.

## 7. Acceptance and audit

A release or implementation phase MUST NOT be declared complete while mandatory blocking requirements are Non-compliant or Not assessed. The audit MUST identify the exact commit, workflow run, configuration version and evidence source. Re-audit is required after material policy, toolchain, runtime, architecture or security changes.

## 8. Evidence quality

Evidence MUST be attributable, current, reproducible, scoped to the exact commit and resistant to accidental modification. Screenshots alone SHOULD NOT replace machine-readable reports where the latter are available. Logs and artifacts MUST be redacted and retained according to sensitivity and retention policy.


## 9. Canonical ownership map and non-overlap control

### 9.0 Governance roles and decision rights

- **Repository/Project Owner:** accountable for repository-level policy approval, resourcing, and receiving material escalation. This role does not replace specialist technical ownership.
- **Document Owner:** accountable for the accuracy, scope, review date, and controlled change history of one document. The Repository/Project Owner remains the owner unless delegation is explicitly recorded here or in the document metadata.
- **Requirement Owner:** accountable for the interpretation, implementation path, and evidence of one requirement. Each requirement has exactly one accountable owner recorded in the traceability register.
- **Independent Approver:** reviews a decision when independence is required, especially a waiver or exception affecting the approver's own work. A person MUST NOT solely approve their own exception.

Roles MAY be held by the same person where no independence rule is violated. Accountability MUST remain explicit; role overlap MUST NOT create shared or ambiguous canonical ownership. Until a specialist domain owner is explicitly delegated and recorded, the Repository/Project Owner remains the single accountable acting owner for requirements in that domain. A domain-role label in the traceability register MUST resolve to this acting owner unless a named delegation is recorded here.

The following map assigns one canonical document owner for each specialist subject. The master policy governs Python coding and the repository-wide principles expressly stated in it; specialist standards retain authority for detailed acceptance criteria within their assigned scope. The traceability register owns requirement/evidence records, while this Governance standard owns the process and decision rights.

| Subject / detailed requirement | Canonical owner | Other documents may do |
|---|---|---|
| Repository-wide authority, mandatory principles and precedence | Python Coding Standard — Master Policy | Reference only; do not redefine precedence |
| Module responsibility, architecture, boundaries and dependency direction | Architecture and Boundaries | Reference architecture contracts; do not assign duplicate ownership |
| Ruff, Mypy, typing and code-quality configuration | Quality and Typing | Reference tool gates; do not redefine checker policy |
| Test layers, test quality, coverage and mutation strategy | Testing and Verification | State required evidence only; do not define a second test strategy |
| Threat models, secrets, injection, unsafe execution and supply chain security | Security and Supply Chain | Reference security requirements; do not duplicate security controls |
| Timeouts, cancellation, retries, lifecycle, concurrency and telemetry | Reliability, Concurrency and Observability | Reference reliability contracts; do not create competing lifecycle policy |
| Benchmarking, performance budgets and numerical correctness | Performance and Numerical Correctness | Reference numeric/performance constraints; do not redefine numeric policy |
| uv, dependency locking, Python CI matrix, build, packaging and release | Dependency, Build, Release and CI | Reference delivery evidence; do not define competing build/release controls |
| Governance policy, role definitions, approvals, waivers, ownership-map process, audits and conflict resolution | Governance and Compliance Evidence | Define process and decision authority; reference register records |
| Requirement IDs, source mappings, enforcement classes, compliance statuses and evidence references | Requirements Traceability Matrix | Maintain the sole canonical requirement/evidence register; reference Governance process |

9.1 Every standard MUST declare its scope and canonical owner. A detailed requirement MUST be defined once, assigned one stable ID, and mapped to one canonical source clause. References elsewhere MUST use that ID and link to its canonical definition.

9.2 Before adding a requirement or document, reviewers MUST search for an existing requirement with equivalent intent, scope, control, or acceptance test. Similar wording with different IDs MUST be treated as a potential duplicate until proven distinct.

9.3 A requirement that legitimately spans domains MUST have one lead owner. Supporting standards may define their own domain-specific control only when the controls are genuinely distinct; the traceability matrix MUST identify the relationship and prevent conflicting acceptance criteria.

9.4 Overlap review MUST compare responsibility, inputs, outputs, state ownership, side effects, dependencies, acceptance criteria, and evidence—not just filenames or headings.

9.5 A detected duplicate MUST be resolved by choosing a canonical owner, migrating consumers and evidence, and deprecating the duplicate. Simply adding cross-links or renaming files does not resolve duplicate responsibility.

9.6 The ownership map and traceability matrix MUST be updated in the same change as any change to document scope, requirement ownership, or responsibility boundaries.

## 10. Acceptance evidence for non-overlap

Evidence MUST include the current document ownership map, stable requirement IDs, a duplicate/overlap review, and where software components exist, the module ownership register and dependency graph. Any unresolved overlap MUST be marked Non-compliant or Not assessed and MUST block claims of complete architecture compliance.


## 11. 100% controlled execution and owner escalation

11.1 All repository work MUST proceed through a controlled, evidence-gated lifecycle. The lifecycle MUST define, as applicable: request and scope; requirement IDs; owner and reviewers; impact and overlap analysis; design and contracts; implementation; automated and manual verification; independent review; acceptance; release; and post-change monitoring.

11.2 Work MUST be divided into explicit, reviewable stages with entry criteria, exit criteria, accountable owner, required evidence, and a recorded status. A stage MUST NOT be marked complete merely because its files or tasks exist. Completion requires evidence that every applicable acceptance criterion passed.

11.3 The next dependent stage MUST NOT start while a blocking defect, unresolved ownership conflict, unapproved scope change, failed mandatory check, missing required evidence, or unassessed critical risk remains. The item MUST be marked BLOCKED, its impact recorded, and work limited to safe diagnosis or remediation until the exit criteria are met.

11.4 "100% controlled" means 100% of in-scope mandatory requirements are individually accounted for and have a verified status; it does NOT mean claiming zero risk or guaranteeing perfection. No aggregate percentage may conceal a missing, failed, waived, or Not assessed blocking requirement. Any waiver must follow Section 5 and remain visible in the evidence register.

11.5 The accountable work owner MUST keep the repository/project owner informed of material blockers, failed gates, scope changes, security or data-integrity risks, overdue actions, and any attempt to bypass required controls. Notification MUST be timely, explicit, and recorded in the relevant issue, pull request, audit record, or approved project channel. Silence MUST NOT be treated as approval.

11.6 The repository/project owner MUST review such warnings, issue a clear instruction or corrective warning to the responsible person/team when non-compliance or process deviation is found, assign an accountable remediation owner and due date, and verify closure using evidence. The owner MUST NOT waive or suppress a warning merely to keep progress moving.

11.7 If the project owner is responsible for the deviation, unavailable, or has a conflict of interest, the matter MUST be escalated to the designated independent maintainer/reviewer or governance authority. A person MUST NOT be the sole approver of their own exception to a blocking control.

11.8 Automated alerts SHOULD be used for CI failures, security findings, stale approvals, expired waivers, and blocked gates where the repository platform supports them. If automation is unavailable, the accountable owner MUST create a recorded manual notification and follow-up action. An unconfigured alert MUST NOT be represented as operational.

11.9 Every stage transition MUST retain evidence: commit SHA, changed paths, requirement IDs, review decision, CI/test run references, unresolved risks, owner, timestamp, and explicit pass/block decision. Re-audit is required after a material change or failed control.
