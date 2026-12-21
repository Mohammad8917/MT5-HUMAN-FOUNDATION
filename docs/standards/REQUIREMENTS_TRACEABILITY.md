# Engineering Requirements Traceability Matrix

**Document ID:** MT5HF-REG-001  
**Version:** 1.0.1  
**Status:** Initial traceability baseline — implementation evidence not yet assessed  
**Authority:** Sole canonical register for requirement IDs, source mappings, enforcement classes, compliance statuses, and evidence references under Master Policy §§23–24 and Governance §9. Governance owns the process and approval decisions, not a parallel copy of these records.
**Document Owner:** Repository/Project Owner; any delegated owner MUST be explicitly recorded in the Governance ownership map.  
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.

## 1. Purpose and status semantics

This register is the single source of truth for mandatory requirement IDs, canonical source clauses, acceptance criteria, enforcement classification, status, and evidence references. Governance defines how these records are approved and audited but MUST NOT maintain a competing requirement or status register. This register is a control record, not proof of implementation or compliance.

**Current status for all rows: NOT ASSESSED.** The existence of a policy clause or this register does not prove implementation, CI execution, runtime behavior or GitHub protection.

The initial rows group closely related clauses. Before an implementation phase is declared compliant, each family MUST be decomposed into atomic requirement IDs wherever one row contains independently testable obligations. No aggregate percentage may replace review of blocking rows.

## 2. Traceability register

| Requirement ID | Source | Acceptance criterion | Verification / evidence | Enforcement class | Status |
|---|---|---|---|---|---|
| MT5HF-PY-001 | Master §3.1 | No supported runtime, package, deployment target, or test environment is declared below the active policy floor (currently 3.13) | Runtime/package metadata and supported-runtime declaration | Automated + Review | NOT ASSESSED |
| MT5HF-PY-002 | Master §3.5; Delivery §2 | The complete mandatory quality gate executes on every declared supported CPython series, including intermediate versions | Exact-commit CI matrix runs for every supported interpreter | Automated | NOT ASSESSED |
| MT5HF-PY-003 | Master §3.2, §3.7; Delivery §2 | The latest stable CPython release is evaluated promptly, added to the support matrix after compatibility work, and not excluded indefinitely for convenience | Dated compatibility review, dependency/platform assessment, CI matrix update | Review + Automated | NOT ASSESSED |
| MT5HF-PY-004 | Master §3.3, §21.4; Delivery §2 | Every supported CPython series remains within upstream security support; end-of-life series are retired through a documented policy change and the minimum floor is raised when required | Official CPython lifecycle evidence, approved policy change, migration assessment, updated matrix | Governance + Review | NOT ASSESSED |
| MT5HF-PY-005 | Master §3.4 | Project, package, runtime, deployment, test, and subproject metadata consistently declare the active supported interpreter range | Cross-file metadata consistency check and CI report | Automated | NOT ASSESSED |
| MT5HF-PY-006 | Master §3.8–3.10 | The exact supported interpreter matrix and verification date are published; CPython coverage is not replaced by another implementation or narrowed by local configuration | Published support matrix, CI configuration, repository-wide configuration audit | Automated + Review | NOT ASSESSED |
| MT5HF-ARCH-001 | Architecture §2 | Material architecture decisions have accepted/rejected ADRs with trade-offs and owners | ADR register | Review-enforced | NOT ASSESSED |
| MT5HF-ARCH-002 | Architecture §3 | Every module has one responsibility, accountable owner, explicit interfaces and lifecycle | Ownership register and file/module headers or catalog | Review + Architecture-enforced | NOT ASSESSED |
| MT5HF-ARCH-003 | Architecture §4, §8 | No prohibited import/dependency edge or unapproved static cycle exists | Generated dependency graph and architecture fitness tests | Architecture-enforced | NOT ASSESSED |
| MT5HF-ARCH-004 | Architecture §5–7 | Boundary contracts define relevant schemas, invariants, errors, effects, timeouts and lifecycle | Contract specifications and contract tests | Review + Automated | NOT ASSESSED |
| MT5HF-QUAL-001 | Quality §1–2 | Ruff and formatter are pinned; required rule families are explicitly enabled | pyproject config and CI output | Automated | NOT ASSESSED |
| MT5HF-QUAL-002 | Master §5.2; Quality §3 | Mypy strict is the canonical checker and runs on maintained Python code | pyproject config and Mypy CI report | Automated | NOT ASSESSED |
| MT5HF-QUAL-003 | Master §5; Quality §3–5 | Public APIs are typed; Any and suppressions are narrow, justified and reviewable | Mypy report, suppression inventory, API review | Automated + Review | NOT ASSESSED |
| MT5HF-QUAL-004 | Master §23; Quality §4–5 | Required language patterns and prohibited anti-patterns are respected | Ruff rules, code review, targeted tests | Automated + Review | NOT ASSESSED |
| MT5HF-TEST-001 | Testing §1–2 | Test layers are selected from requirement risk and do not overstate mock evidence | Requirement-to-test map and test reports | Review + Automated | NOT ASSESSED |
| MT5HF-TEST-002 | Testing §3–4 | Tests assert behavior and cover contract-relevant boundaries and failures | Test suite, boundary matrix, property tests | Automated + Review | NOT ASSESSED |
| MT5HF-TEST-003 | Testing §5 | Unit tests are deterministic and isolated from live MT5/account/desktop dependencies | CI logs, test fixtures, isolation checks | Automated | NOT ASSESSED |
| MT5HF-TEST-004 | Testing §6 | Coverage is published and critical logic receives appropriate mutation assessment | Coverage and mutation reports | Automated + Review | NOT ASSESSED |
| MT5HF-SEC-001 | Security §1–2 | Critical trust boundaries have threat models and context-specific validation | Threat model and boundary tests | Review + Automated | NOT ASSESSED |
| MT5HF-SEC-002 | Security §3 | No secrets or sensitive account data appear in source, logs, fixtures or artifacts | Secret scan and artifact review | Automated + Review | NOT ASSESSED |
| MT5HF-SEC-003 | Master §23.6; Security §4 | Dangerous execution and unsafe deserialization patterns are absent or covered by approved waiver | Static scan, code search, waiver register | Automated + Review | NOT ASSESSED |
| MT5HF-SEC-004 | Security §5 | Queries and path operations use safe parameterized/context-aware APIs | Security tests and code review | Automated + Review | NOT ASSESSED |
| MT5HF-SEC-005 | Security §6–8 | Dependencies are audited; SBOM and security evidence exist for releases | Audit reports, SBOM, remediation register | Automated + Operational | NOT ASSESSED |
| MT5HF-REL-001 | Reliability §1–2 | Critical operations define failure states, timeout budgets, cancellation and bounded retry | Failure-mode table and tests | Review + Automated | NOT ASSESSED |
| MT5HF-REL-002 | Reliability §3–5 | Tasks/resources have owners and shutdown; state-changing retries are idempotent or protected | Lifecycle, idempotency and recovery tests | Automated + Review | NOT ASSESSED |
| MT5HF-REL-003 | Reliability §6–7 | Telemetry is structured, actionable, privacy-safe; readiness reflects actual ability to serve | Telemetry schema and health-check tests | Automated + Operational | NOT ASSESSED |
| MT5HF-PERF-001 | Performance §1–3 | Critical workloads have reproducible benchmarks and bounded resource use | Benchmark baselines, profiler and memory reports | Automated + Review | NOT ASSESSED |
| MT5HF-PERF-002 | Performance §4–6; Master §9 | Numeric representation, units, precision, timezone and data freshness are explicit and tested | Numeric invariants and market-data contract tests | Automated + Review | NOT ASSESSED |
| MT5HF-DEL-001 | Delivery §1–2 | Dependencies are lock-resolved and all supported Python versions are tested | uv lock, matrix CI evidence | Automated | NOT ASSESSED |
| MT5HF-DEL-002 | Delivery §3 | Mandatory checks are required on the protected target branch | Workflow runs and effective GitHub branch/ruleset settings | Automated + Governance | NOT ASSESSED |
| MT5HF-DEL-003 | Delivery §4–6 | Builds and releases are reproducible, attributable and recoverable | Build provenance, SBOM, release and rollback records | Automated + Operational | NOT ASSESSED |
| MT5HF-GOV-001 | Governance §1–3; Master §24 | Every mandatory requirement is traceable to owner, acceptance, enforcement and evidence | This register plus atomic decomposition | Governance | NOT ASSESSED |
| MT5HF-GOV-002 | Governance §4–5; Master §18, §21 | Changes and waivers have traceable approval, scope, risk, expiry and audit history | PR/ADR/waiver records | Governance | NOT ASSESSED |
| MT5HF-GOV-003 | Governance §6; Master §21.6 | Required reviews/checks and restricted bypass are enabled and verified | Effective repository settings snapshot | Governance | NOT ASSESSED |
| MT5HF-GOV-004 | Governance §7–8; Master §24.4 | Completion claims cite exact commit, run, configuration and evidence; unknowns remain Not assessed | Audit report and immutable evidence references | Governance | NOT ASSESSED |
| MT5HF-GOV-005 | Governance §11; Master §24.6 | Every stage is evidence-gated; blockers halt dependent work; accountable owner notifies the project owner; project owner issues, assigns and verifies corrective warnings, with independent escalation for owner conflicts | Stage-gate records, blocker log, dated notifications, corrective-action records and closure evidence | Governance + Operational | NOT ASSESSED |

## 3. Required evidence record

For each row that changes from NOT ASSESSED, record:
- Exact repository commit SHA.
- Exact configuration or source path and relevant line/range.
- CI workflow/run identifier and result, where applicable.
- Environment and Python version(s).
- Test or audit result, including skips and exclusions.
- Reviewer/owner and verification date.
- Any residual risk, waiver and expiry.

## 4. Blocking rules

1. A mandatory requirement that is Non-compliant or Not assessed blocks a claim of full compliance for its applicable scope.
2. A passing test cannot close a requirement it does not verify.
3. A configured tool without an executed CI result is not verified.
4. A workflow file without effective branch protection is not a required merge gate.
5. An expired waiver is Non-compliant.
6. Aggregate counts or percentages MUST NOT hide critical security, runtime, architecture or data-integrity gaps.

## 5. Maintenance

The register MUST be updated in the same change that introduces, changes, waives or retires a normative requirement. IDs MUST remain stable. Retired requirements retain their history and point to the superseding requirement.
