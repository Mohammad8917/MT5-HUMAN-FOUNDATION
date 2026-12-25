# Testing and Verification Standard

**Document ID:** MT5HF-STD-TEST-001  
**Version:** 1.1.28  
**Status:** Alignment review against proposed Master Policy v1.3.50 is pending; Master Policy v1.3.25 remains the last accepted baseline. This header update records the current review target only; it does not assert semantic alignment, owner acceptance or implementation compliance.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain, subject to applicable Master Policy requirements. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

## 1. Test strategy

1.1 Test plans MUST be derived from applicable requirements, contracts, invariants, failure modes, and risk.

1.2 The project MUST maintain a test strategy that maps component criticality to selected test layers and the evidence needed to verify them. Test count and line coverage alone are not proof of correctness.

## 2. Required layers

2.1 The project MUST select test layers that match each component boundary and its applicable risks:
- Unit: deterministic isolated behavior.
- Component/integration: real collaboration among owned components.
- Contract: compatibility at ports, adapters, schemas and external boundaries.
- End-to-end: critical user-visible or operational workflows.
- Regression: a test reproducing each fixed defect.
- Property-based: invariants across broad input spaces.
- Mutation: effectiveness of tests for critical decision logic.
- Performance: latency, throughput and resource budgets for critical paths.
- Security: authorization, validation, isolation and abuse cases.

2.2 Every test MUST state which test layer it represents.

2.3 A mocked test MUST NOT be presented as proof of a real external integration.

## 3. Test quality

3.1 Every test MUST have an observable assertion tied to intended behavior.

3.2 Every test MUST fail when the behavior or contract it verifies is violated.

3.3 Tests MUST NOT merely repeat implementation output, mirror private implementation steps, or assert that a mock was called without verifying a meaningful outcome. A test MAY inspect private implementation details only when it deliberately verifies a documented internal invariant; an interaction assertion MAY be used when the interaction itself is the contract. Coverage anti-gaming remains governed by §6.1.8 (TEST-035).

3.4 Test names MUST communicate the behavior and condition being verified.

3.5 Fixtures MUST be explicit and understandable.

3.6 Shared mutable global state in fixtures and test setup SHOULD be avoided unless a documented test-design reason justifies it; broad global `autouse`-fixture guidance is governed by Master §11.2.2 (TEST-019).

3.7 Tests MUST be automated.

3.8 Tests MUST be repeatable.

3.8.1 Repeatability is the ability to reproduce a maintained test-suite execution from a clean checkout of the exact source commit using its declared interpreter, locked dependencies, versioned test data and fixtures, documented environment inputs, and invocation. The run record MUST identify those inputs and the outcome. Repeatability concerns reproducibility of the execution context and evidence; it does not replace the deterministic-behavior requirement in §5.1.

## 4. Boundary and negative testing

4.1 Test design SHOULD consider meaningful boundary values for each relevant input domain, including empty, zero, negative, None, malformed, out-of-range, duplicate, stale, reordered, oversized and adversarial values. Not every value applies to every operation; the applicable contract defines meaningful boundaries.

4.2 Critical operations MUST have tests for applicable invalid-input failure behavior.

4.2.1 Critical operations MUST have tests for applicable timeout behavior.

4.2.2 Critical operations MUST have tests for applicable cancellation behavior.

4.2.3 Critical operations MUST have tests for applicable partial-completion behavior.

4.2.4 Critical operations MUST have tests for applicable retry behavior.

4.2.5 Critical operations MUST have tests for applicable recovery behavior.

4.3 Property-based tests SHOULD express invariants rather than rely only on generated random examples.

4.4.1 Hypothesis strategies MUST be constrained to meaningful input domains defined by applicable contracts.

4.4.2 Hypothesis strategies MUST include invalid-domain values where relevant to the applicable contract.

## 5. Determinism and isolation

5.1 Unit tests MUST be deterministic: identical controlled logical inputs and test state MUST produce identical observable outcomes. This clause defines outcome stability; controls for clocks, randomness, environment-variable inputs, external responses and concurrency-sensitive scheduling are specified separately in §§5.4.1–5.4.5.

5.2.1 Unit tests MUST NOT require a live MT5 terminal.

5.2.2 Unit tests MUST NOT require or access a real trading account.

5.2.3 Unit tests MUST NOT require an uncontrolled network or live network service.

5.2.4 Unit tests MUST NOT require an interactive desktop session.

5.3 The project MUST use fakes, stubs or deterministic adapters at external boundaries for isolated unit tests.

5.4.1 Tests MUST control clocks and time-dependent behavior where relevant.

5.4.2 Tests MUST control randomness where relevant.

5.4.3 Tests MUST control environment-variable inputs where relevant.

5.4.4 Tests MUST control external responses where relevant.

5.4.5 Tests MUST control concurrency-sensitive scheduling and shared state where relevant.

5.5 Tests MUST NOT use arbitrary sleeps as synchronization.

5.6 Concurrency tests MUST use explicit synchronization primitives or deterministic harnesses rather than timing assumptions.

5.7 Tests MUST clean up resources even when setup, assertion or execution fails.

5.8.1 Non-normative cross-reference: the Live/Production account prohibition is governed by §5.8.6.1 (TEST-083); the permitted connected-test environment is governed by §5.8.6.2 (TEST-084).

5.8.2 Real-terminal tests MUST be explicitly enabled.

5.8.2.1 Real-terminal tests MUST be separately identifiable from ordinary test execution through a dedicated marker, category or equivalent explicit test metadata.

5.8.3 Real-terminal tests MUST be documented with their purpose, prerequisites and permitted actions.

5.8.4 Real-terminal tests MUST be performed only in a controlled Windows environment.

### 5.8.5 Default-deny action controls

5.8.5.1 Any test capable of interacting with a real terminal, trading account, broker service or other external system MUST use a documented, approved per-test action allowlist.

5.8.5.2 Every external action not explicitly listed in the approved per-test action allowlist MUST be blocked by default.

### 5.8.6 Account-environment isolation

5.8.6.1 For this standard, a `Live/Production account` is a broker trading account whose trades or other financial operations can affect real funds or create, modify or close real financial positions. Every test, including automated tests and manually executed acceptance tests at every test layer, MUST NOT connect to, authenticate against, query or otherwise interact with a Live/Production account; this prohibition includes read-only interactions.

5.8.6.2 Any test that requires MT5-terminal, broker-service or trading-account connectivity MUST use a dedicated, isolated Demo/Sandbox account and environment explicitly designated for testing. Shared/general-purpose Demo accounts and environments linked to Live/Production accounts MUST NOT be used.

5.8.6.3 Before initiating any broker/account authentication or terminal session, the test harness MUST positively verify the target endpoint and configured account environment against an approved Demo/Sandbox identity allowlist using trusted configuration metadata. If the identity is missing, ambiguous, stale, mismatched or cannot be proven to be an approved dedicated Demo/Sandbox environment, the harness MUST abort before attempting the connection; no fallback or best-effort connection is permitted.

5.8.6.4 Evidence for every broker-, account- or real-terminal-connected test execution MUST record the environment type (Demo/Sandbox), a non-sensitive environment identifier, broker and terminal versions, the tested software version and the execution outcome. Evidence MUST NOT expose credentials or sensitive account identifiers.

**Non-normative boundary note:** Live operational observation is outside the test lifecycle and is not authorized by this standard. Any such observation is governed separately from test execution by an independently approved operational policy.

5.9 Real-terminal tests MUST NOT send trades or destructive commands unless a separately approved procedure explicitly authorizes the exact action and that exact action is included in the approved per-test action allowlist required by §§5.8.5.1–5.8.5.2. Inclusion in the allowlist alone MUST NOT be treated as authorization under this clause.

5.10.1 The test runner MUST treat DeprecationWarning and PendingDeprecationWarning emitted by project-owned code and locked runtime dependencies as errors in every CPython job that executes tests, including the development-prerelease early-warning job.

5.10.2 Any filter for these warning categories MUST be narrowly scoped to the warning category and source module/package, identify the exact affected dependency version where applicable, record its reason, accountable owner and objective removal condition or review trigger, and MUST NOT use blanket suppression.

## 6. Coverage and mutation

6.1 **Coverage baseline**

6.1.1 **Non-normative summary:** Every coverage evaluation must satisfy both independent thresholds; neither threshold compensates for the other. The canonical executable-line threshold is [MT5HF-TEST-005 (Testing §6.1.1.1)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/TESTING_AND_VERIFICATION.md#L145); the canonical branch threshold is [MT5HF-TEST-078 (Testing §6.1.1.2)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/TESTING_AND_VERIFICATION.md#L146). This summary creates no separate acceptance criterion.
6.1.1.1 Every coverage evaluation for maintained, project-owned production code MUST report at least 100.0% executable-line coverage.
6.1.1.2 Every coverage evaluation for maintained, project-owned production code MUST report at least 100.0% branch coverage.

6.1.2 **Production-code scope.** The coverage scope MUST include all maintained, project-owned production code and every in-scope production module, including packages, error handlers, adapters, and platform-specific code. No in-scope project-owned production module may be silently omitted.

6.1.3 **Interpreter matrix.** The required coverage gate MUST execute on every supported CPython version in the required CI matrix. A result from one interpreter MUST NOT substitute for results from another supported interpreter.

6.1.4 **Permitted exclusions.** The only files eligible to be outside the production-code coverage scope are generated artifacts and vendored/third-party code that the project neither authors nor maintains. Project-owned production logic MUST NOT be classified as generated or vendored merely to avoid measurement.

6.1.5 **Exclusion register.** Every eligible exclusion MUST be individually enumerated, justified, and reviewed. The exclusion controls MUST be checked against the source inventory so project-owned logic cannot be hidden behind an exclusion.

6.1.6 **No coverage waivers.** No discretionary coverage waiver is permitted for maintained, project-owned production code. A waiver, suppression, or threshold reduction MUST NOT be used to accept uncovered project-owned production code.
6.1.10 Risk-based test selection and test depth MUST NOT lower the mandatory executable-line or branch-coverage thresholds.

6.1.7 **Testable design.** If maintained, project-owned production code cannot be covered through a valid test, its design MUST be refactored behind testable boundaries rather than excluded or waived.

6.1.8 **Anti-gaming.** Coverage MUST NOT be achieved through meaningless assertions, broad exclusions, or test-only execution paths; implementation-mirroring tests are governed by §3.3 (TEST-048).

6.1.9 **Interpretation.** A 100% executable-line and branch-coverage result proves execution coverage only. It MUST NOT be represented as proof of correctness or of all possible path combinations.

6.2 **Coverage gate mechanics**

6.2.1 **Non-normative summary:** The canonical coverage-tool configuration uses branch measurement and independently enforces the executable-line and branch fail-under thresholds. Branch measurement is defined by [MT5HF-TEST-037 (Testing §6.2.1.1)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/TESTING_AND_VERIFICATION.md#L168); the executable-line fail-under threshold is defined by [MT5HF-TEST-079 (Testing §6.2.1.2)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/TESTING_AND_VERIFICATION.md#L169); and the branch fail-under threshold is defined by [MT5HF-TEST-080 (Testing §6.2.1.3)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/TESTING_AND_VERIFICATION.md#L170). This summary creates no separate acceptance criterion.
6.2.1.1 The canonical coverage tool MUST enable branch measurement.
6.2.1.2 The canonical coverage tool MUST enforce a fail-under threshold of 100.0% for executable-line coverage.
6.2.1.3 The canonical coverage tool MUST enforce a fail-under threshold of 100.0% for branch coverage.

6.2.2 **Reports.** The coverage gate MUST emit both machine-readable and human-readable reports.

6.2.3 **Source-inventory validation.** CI MUST verify that each coverage report accounts for the complete in-scope production source inventory.

6.2.4 **Invalid evidence rejection.** CI MUST fail when source files are missing from coverage evidence, reports are empty or missing, exclusions are untracked, or coverage artifacts are stale.

6.2.5 **Exact-commit evidence.** Coverage MUST be evaluated against the exact commit under review. Evidence generated for another commit MUST NOT satisfy the gate.

6.2.6 **Whole-source requirement.** Changed-line coverage alone is insufficient and MUST NOT replace the complete production-code coverage gate.

6.3 **Mutation-testing controls.**
6.3.1 Mutation testing SHOULD be applied to high-risk algorithms and decision logic other than critical decision logic, which is governed by §6.4.3 (TEST-004).
6.3.2 Mutation score thresholds MUST be selected by criticality and mutation operator relevance.
6.3.3 Equivalent mutants MUST be recorded and supported by evidence.
6.3.4 Mutation-tool limitations MUST be recorded.
A mutation score is evidence of test sensitivity, not a correctness guarantee.

6.4 **Requirement verification.**
6.4.1 Every requirement MUST map to one or more tests or an explicitly justified non-test verification method.
6.4.2 Every public behavior and error contract MUST have positive and negative tests.
6.4.3 Critical decision logic MUST additionally receive mutation testing with surviving mutants reviewed and resolved or explicitly classified as equivalent with evidence.

## 7. Test data and fixtures

7.1 Test data MUST be synthetic, minimized, deterministic and free of account-identifying data. Secret and credential exclusion is governed by Security and Supply Chain Standard §3.2; this clause creates no separate secret-prohibition requirement.

7.2 Every golden file MUST have recorded provenance.

7.3 Every golden-file update MUST receive review.

7.4 Tests MUST NOT depend on a developer's local filesystem layout or the process current working directory.

## 8. Acceptance evidence

8.1 Evidence includes requirement-to-test mapping.

8.2.1 The evidence register MUST include test reports classified by test layer.

8.3 Evidence includes coverage reports.

8.4 Evidence includes mutation reports for selected critical paths.

8.5.1 The evidence register MUST include flaky-test tracking.

8.6.1 The evidence register MUST include explicit records of excluded tests.

8.7 A skipped or quarantined test MUST have an owner, reason, and review/expiry date, and MUST NOT be skipped or quarantined solely to obtain a green pipeline or conceal a failing test.
