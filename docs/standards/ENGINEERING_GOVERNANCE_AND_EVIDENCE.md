# Engineering Governance and Compliance Evidence Standard

**Document ID:** MT5HF-STD-GOV-001  
**Version:** 1.1.21  
**Status:** Proposed owner-authorized decomposition and cross-reference alignment; formal document acceptance and alignment with the accepted Master Policy v1.3.25 remain pending. Proposed Master Policy v1.3.51 remains unaccepted. Implementation compliance is not assessed.  
**Authority:** Canonical authority for governance roles, approvals, waivers, evidence gates, ownership-map maintenance and conflict resolution. It does not own specialist technical controls or the traceability data itself.
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

## 1. Governance model

1.1 Every normative requirement MUST be traceable from policy to implementation and from implementation back to policy.

1.2 The project MUST distinguish policy authority from technical enforcement.

1.3 A written requirement MUST NOT be treated as technically enforced merely because it exists in a document.

1.4 A CI workflow MUST NOT be treated as a required gate unless effective repository settings require it.

1.5 A passing test MUST NOT be represented as proof of requirements that the test does not exercise.

1.6 **Non-normative authority cross-reference:** The policy hierarchy and joint-reading rule are defined in Master §§1.2.1–1.2.4 and §22.2. Governance's operational conflict-resolution process is defined in §§9.2–9.6.

1.7 **Non-normative authority cross-reference:** Master Policy scope and precedence are defined in Master §§1.2 and 22.2. This reference creates no separate hierarchy rule.

1.8 **Non-normative authority cross-reference:** Specialist-domain authority is defined in Master §§1.2.1 and 22.2. This reference creates no competing ownership rule.

1.9 **Non-normative process cross-reference:** Conflict recording and resolution before implementation are governed by Master §1.2.4 and the operational process in Governance §§9.2–9.6.

1.10 **Non-normative authority cross-reference:** The authority for stricter specialist-domain controls is defined in Master §§1.2.1–1.2.2 and §22.2.
1.11 Normative force MUST be interpreted consistently: MUST and MUST NOT are mandatory; SHOULD and SHOULD NOT are recommendations requiring a documented reason to deviate; MAY is optional. Unmodalized imperatives are interpreted as SHOULD unless the canonical requirement ID establishes a mandatory control. An unmodalized imperative MUST NOT create a separate or stronger obligation than the canonical requirement it supports.

## 2. Enforcement classes

2.1 Each requirement MUST be classified using only exact values from this closed set (case-sensitive; no synonyms or free-form compound labels):
- `Automated`: enforced by deterministic tooling or CI.
- `Architecture-enforced`: constrained by module/interface structure and fitness tests.
- `Review-enforced`: assessed by required human review.
- `Operational`: verified in a controlled runtime or deployment procedure.
- `Evidence-only`: requires a documented artifact or audit result.

2.2 The register MUST store multiple applicable classes as a semicolon-delimited set of exact enum values.

2.3 The values `Review`, `Governance`, `Manual` and other aliases MUST be rejected. Governance MUST be treated as an ownership/process domain, not an enforcement class.

2.4 A requirement without a verified enforcement mechanism MUST be reported as not technically enforced.

## 3. Compliance register

3.1 The Requirements Traceability Matrix is the sole canonical register and MUST contain, for every requirement: stable Requirement ID; exact canonical source clause; normative classification; applicability and scope; exactly one accountable owner; acceptance criterion; exact enforcement class(es) and specific control for each class; evidence reference/location and exact commit/run identity or `Not yet recorded`; status; last verified date and next review date. Unverified records MUST say `Not yet verified` and state the event/date that triggers the next review.

3.2 Aggregate percentages MUST NOT obscure critical gaps. Counts MUST be reported by severity and all blocking requirements MUST be identified.

3.3 A grouped/family row is provisional only and MUST remain Not assessed.

3.4 Before implementation readiness or compliance can be claimed, every independently testable obligation MUST have its own atomic requirement ID, acceptance criterion, verification control and accountable owner.

3.5 Status MUST use the closed vocabulary: Compliant, Non-compliant, Not assessed, Not applicable or Waived. Compliant means evidence shows the applicable requirement is met; Non-compliant means evidence shows the requirement is violated; Not assessed means no adequate review or execution evidence exists; Not applicable means the rule does not apply and a rationale is recorded; Waived means a valid approved exception exists and has not expired. Missing configuration, missing run evidence, inaccessible repository settings or unverified behavior MUST be reported as Not assessed, never Compliant.

## 4. Change and review governance

4.1 Each change MUST state scope, changed files, purpose, design decisions, assumptions, constraints, contracts affected, risks, tests, evidence and known limitations.

4.2 Architectural or security-sensitive changes MUST receive the relevant specialist review.

4.3 Policy amendments MUST be handled as formal, reviewable changes and MUST record the exact clauses changed, the reason, affected files and components, affected standards, compatibility impact, risks, migration plan, enforcement changes, and evidence that the amendment does not silently weaken safety or quality.

4.4 The previously accepted policy MUST remain authoritative until an amendment is approved and merged.

4.5 Policy history MUST remain auditable.

## 5. Waivers

5.1 Any deviation from an applicable standard or mandatory control MUST be processed as a formally approved, recorded waiver; informal deviations are prohibited. A waiver MUST identify the exact deviation, have one accountable owner and be approved by the correct authority.

5.2 Every deviation or waiver MUST be recorded in the same canonical waiver record, including the exact standard clause and affected file/path, technical reason and alternatives considered, risk and impact, compensating controls or tests, and supporting evidence. The accountable owner and approval authority (under §5.1) and the approved scope and expiry/review date (under §5.4) are also fields of that same record.

5.3 An expired waiver MUST automatically become non-compliance.

5.4 Every waiver MUST remain narrow, time-bounded to an explicit expiry or review date, confined to its explicitly approved file/component scope, and incapable of authorizing repository-wide deviation or silently becoming a permanent design decision.

## 6. GitHub governance

6.1 The target branch MUST require pull requests.

6.2 The target branch MUST require the configured number and type of independent reviews before merge.

6.3.1 All mandatory status checks MUST be configured as required checks on the protected target branch. The configured required-check set MUST cover every mandatory CI status check applicable to the change.

6.3.2 A failed mandatory status check MUST prevent merge and acceptance of the affected change.

6.3.3 **Non-normative cross-reference:** The prohibition on disabling mandatory checks and the conditions for any approved deviation are governed by Master §§17.7 and 18.1–18.2. This cross-reference creates no separate prohibition, exception or acceptance criterion.

6.4 Bypass MUST be restricted to explicitly authorized principals.

6.5 Force-push and branch deletion MUST be restricted on protected target branches.

6.6 CODEOWNERS SHOULD be used for sensitive policy and architecture paths where repository capabilities support it.

6.7 Effective repository settings MUST be inspected and evidence retained. Documentation alone is not proof.

## 7. Acceptance and audit

7.1 A release or implementation phase MUST NOT be declared complete while mandatory blocking requirements are Non-compliant or Not assessed; the dependent-stage start gate is governed separately by §11.3 (GOV-011).

7.2 A configured control without execution in CI is not passing. A successful CI run proves only checks actually executed against the exact commit and environment. The audit MUST identify the exact commit, workflow run, configuration version and evidence source.

7.3 Re-audit MUST occur after material policy, toolchain, runtime, architecture or security changes.

## 8. Evidence quality

8.1 Evidence MUST be attributable and current.

8.2 Evidence MUST be reproducible and scoped to the exact commit it claims to verify.

8.3 Evidence MUST be resistant to accidental modification.

8.4 Screenshots alone SHOULD NOT replace machine-readable reports where the latter are available.

8.5 Governance logs and evidence artifacts MUST be classified by artifact type and linked to the applicable canonical Security redaction and retention controls; this clause governs application to governance records and does not create a parallel redaction or retention policy.

## 9. Canonical ownership map and non-overlap control

### 9.0 Governance roles and decision rights

- **Repository/Project Owner:** accountable for repository-level policy approval, resourcing, and receiving material escalation. This role does not replace specialist technical ownership.
- **Document Owner:** accountable for the accuracy, scope, review date, and controlled change history of one document. The Repository/Project Owner remains the owner unless delegation is explicitly recorded here or in the document metadata.
- **Accountable Requirement Owner:** the single owner accountable for the interpretation, implementation path, acceptance evidence and closure of one detailed requirement. Every requirement MUST have exactly one Accountable Requirement Owner recorded in the traceability register; coordination or contribution by other roles does not create shared accountability.
- **Lead Owner:** the single coordination lead for a requirement that legitimately spans domains. The Lead Owner coordinates participating domains and cross-domain dependencies; this role does not replace or dilute the Accountable Requirement Owner and does not acquire authority over canonical source clauses, acceptance criteria, waivers or compliance acceptance merely by being designated.
- **Canonical source clause:** the single authoritative normative clause that defines a detailed requirement. It is a document location, not a human ownership role. The traceability register records the exact clause and the Accountable Requirement Owner separately.
9.0.6 The Independent Approver reviews decisions where independence is required, especially waivers or exceptions affecting their own work, and MUST NOT solely approve their own exception.

9.0.1 The same person MAY hold multiple governance roles where no applicable independence rule is violated.
9.0.2 Accountability for each governance role MUST remain explicit.
9.0.3 Role overlap MUST NOT create shared or ambiguous canonical ownership.
9.0.4 Until a specialist domain owner is explicitly delegated and recorded, the Repository/Project Owner MUST remain the single accountable acting owner for requirements in that domain.
9.0.5 Every domain-role label in the traceability register MUST resolve to the acting owner unless a named delegation is recorded in this Governance standard.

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

9.1.1 Every standard MUST declare its scope and canonical owner.

9.1.2 **Non-normative policy cross-reference:** The single canonical source-clause rule is defined in Master §23.3.1.

9.1.3 **Non-normative policy cross-reference:** The stable requirement-ID rule is defined in Master §23.3.1.1; the single canonical source-clause rule is defined in Master §23.3.1.

9.1.4 **Non-normative policy cross-reference:** Cross-document references and restrictions on independent restatements are governed by Master §§23.3.2–23.3.2.3; non-normative summaries and their stable-ID/direct-link requirements are governed by Master §§23.3.3–23.3.3.2.

9.2.1 Before adding a file, module, standard, API, abstraction or requirement, reviewers MUST search the existing repository for an equivalent responsibility or requirement. The proposal MUST explain why the existing canonical owner cannot satisfy the need; creating a second owner merely to avoid modifying an existing contract is prohibited.

9.2.2 Similar wording with different IDs MUST be treated as a potential duplicate until proven distinct. **Non-normative policy cross-reference:** Prohibitions on second acceptance criteria, alternate thresholds and conflicting interpretations are defined in Master §§23.3.2.1–23.3.2.3.

9.3.1 A requirement that legitimately spans domains MUST have exactly one designated Lead Owner for coordination, recorded in the Requirements Traceability Matrix. The Lead Owner MAY be the same person or accountable role as the Accountable Requirement Owner. If they differ, the Lead Owner coordinates participating domains, dependencies and consolidated progress but MUST NOT replace, duplicate or dilute the exactly-one Accountable Requirement Owner's responsibility for the requirement's interpretation, implementation path, acceptance evidence and closure. Every requirement MUST retain exactly one Accountable Requirement Owner under Governance §3.1 and Master §22.5. Lead Owner designation alone MUST NOT confer authority to change the canonical source clause, acceptance criteria, waive a control or accept compliance; such authority must arise separately from the applicable approved decision rights.

9.3.2 Supporting standards MAY define their own domain-specific control only when the controls are genuinely distinct.

9.3.3 The traceability matrix MUST identify and record applicable cross-domain relationships among requirements, standards and work stages.

9.3.4 The traceability matrix MUST prevent conflicting acceptance criteria from being defined or retained across the identified cross-domain relationships.

9.4.1 Overlap review MUST compare responsibility, inputs, outputs, state ownership, side effects and dependencies; the separate comparison of canonical acceptance criteria and verification evidence is governed by §9.4.2 (GOV-071).

9.4.2 Overlap review MUST compare acceptance criteria and evidence, not just filenames or headings.

9.5.1 A detected duplicate MUST be resolved by choosing one canonical owner.

9.5.2 All affected consumers MUST be migrated to the canonical requirement.

9.5.2.1 All associated evidence MUST be migrated to the canonical requirement.

9.5.3 The non-canonical duplicate MUST be deprecated.

9.5.4 Cross-links or renaming alone MUST NOT be treated as resolving duplicate responsibility.

9.6.1 Any change to document scope, requirement ownership or responsibility boundaries MUST update the ownership map, dependency graph, affected contracts and traceability matrix in the same change.

9.6.2 The review of each such change MUST identify and evaluate all direct responsibility overlaps.

9.6.3 The review of each such change MUST identify and evaluate all transitive responsibility overlaps.

## 10. Acceptance evidence for non-overlap

10.1 Evidence MUST include the current document ownership map, stable requirement IDs, duplicate/overlap review and, where software components exist, the module ownership register and dependency graph.

10.2 Unresolved overlap MUST remain Not assessed or Non-compliant.

## 11. 100% controlled execution and owner escalation

11.1 All repository work MUST proceed through a controlled, evidence-gated lifecycle. The lifecycle MUST define, as applicable: request and scope; requirement IDs; owner and reviewers; impact and overlap analysis; design and contracts; implementation; automated and manual verification; independent review; acceptance; release; and post-change monitoring. Stage-specific entry/exit criteria, owner, evidence and status are governed by §11.2 (GOV-075).

11.2 Every work stage MUST have explicit entry criteria, exit criteria, an accountable owner, required evidence and a recorded status. A stage MUST NOT be marked complete merely because its files or tasks exist; completion requires evidence that every applicable acceptance criterion passed. The overall controlled lifecycle is governed by §11.1 (GOV-005).

11.3 The next dependent stage MUST NOT start while a blocking defect, unresolved ownership conflict, unapproved scope change, failed mandatory check, missing required evidence, or unassessed critical risk remains. The item MUST be marked BLOCKED, its impact recorded, and work limited to safe diagnosis or remediation until the exit criteria are met. Release/implementation phase completion is governed separately by §7.1 (GOV-057).

11.4 "100% controlled" means 100% of in-scope mandatory requirements are individually accounted for and have a verified status; it does NOT mean claiming zero risk or guaranteeing perfection. No aggregate percentage may conceal a missing, failed, waived, or Not assessed blocking requirement. Any waiver MUST follow Section 5 and remain visible in the evidence register.

11.5 The accountable work owner MUST keep the repository/project owner informed of material blockers, failed gates, scope changes, security or data-integrity risks, overdue actions, and any attempt to bypass required controls. Notification MUST be timely, explicit, and recorded in the relevant issue, pull request, audit record, or approved project channel. Silence MUST NOT be treated as approval. Manual notification fallback is governed by §11.8.2 (GOV-015).

11.6 The repository/project owner MUST review such warnings, issue a clear instruction or corrective warning to the responsible person/team when non-compliance or process deviation is found, assign an accountable remediation owner and due date, and verify closure using evidence. The owner MUST NOT waive or suppress a warning merely to keep progress moving. Re-audit after a failed control is governed separately by §11.9.2 (GOV-078).

11.7 If the project owner is responsible for the deviation, unavailable, or has a conflict of interest, the matter MUST be escalated to the designated independent maintainer/reviewer or governance authority. A person MUST NOT be the sole approver of their own exception to a blocking control.

11.8.1 Automated alerts SHOULD be used for CI failures, security findings, stale approvals, expired waivers and blocked gates where the repository platform supports them.

11.8.2 If automation is unavailable, the accountable owner MUST create a recorded manual notification and follow-up action. Normal material-event owner notification is governed by §11.5 (GOV-012).

11.8.3 An unconfigured alert MUST NOT be represented as operational.

11.9.1 Every stage transition MUST retain the commit SHA, changed paths, requirement IDs, review decision, CI/test run references, unresolved risks, owner, timestamp and explicit pass/block decision.

11.9.2 A failed control MUST trigger a re-audit. Material policy and technical baseline changes are governed by §7.3. Corrective instructions, remediation ownership, due dates and closure evidence are governed by §11.6 (GOV-013).
