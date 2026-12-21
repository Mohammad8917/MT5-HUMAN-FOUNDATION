# Engineering Governance and Compliance Evidence Standard

**Document ID:** MT5HF-STD-GOV-001  
**Version:** 1.0.0  
**Status:** Proposed with master-policy amendment v1.3.0  
**Authority:** Normative extension of the master policy

## 1. Governance model

Every normative requirement MUST have a stable identifier, source clause, accountable owner, applicability, enforcement classification, acceptance criterion, verification method and evidence reference. Requirements MUST be traceable from policy to implementation and from implementation back to policy.

The project MUST distinguish policy authority from technical enforcement. A written requirement is not technically enforced merely because it exists in a document. A CI workflow is not a required gate unless repository settings require it. A passing test does not prove requirements the test does not exercise.

## 2. Enforcement classes

Each requirement MUST be classified as one or more of:
- Automated: enforced by deterministic tooling or CI.
- Architecture-enforced: constrained by module/interface structure and fitness tests.
- Review-enforced: assessed by required human review.
- Operational: verified in controlled runtime or deployment procedure.
- Evidence-only: requires a documented artifact or audit result.

A requirement without a verified enforcement mechanism MUST be reported as not technically enforced.

## 3. Compliance register

Maintain a machine-readable or otherwise consistently auditable register containing:
- Requirement ID and exact source.
- Mandatory/optional classification.
- Scope and affected components.
- Owner.
- Acceptance criterion.
- Enforcement class and control.
- Evidence location and commit/run identity.
- Status: Compliant, Non-compliant, Not assessed, Not applicable, or Waived.
- Last verified date and next review date.

Aggregate percentages MUST NOT obscure critical gaps. Report counts by severity and identify all blocking requirements.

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
