# Testing and Verification Standard

**Document ID:** MT5HF-STD-TEST-001  
**Version:** 1.1.0  
**Status:** Revision updated for alignment with Master Policy v1.3.5; owner approval of this revision pending; implementation compliance not assessed.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain; subordinate only to applicable Master Policy requirements and MUST NOT weaken them. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; any delegated domain owner MUST be explicitly recorded in the Governance ownership map.  
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative language:** MUST / MUST NOT are mandatory; SHOULD / SHOULD NOT are recommendations requiring a documented reason to deviate; MAY is optional. Unmodalized imperatives are interpreted as SHOULD unless the canonical requirement ID establishes a mandatory control.

## 1. Test strategy

1.1 Test plans MUST be derived from applicable requirements, contracts, invariants, failure modes, and risk.

1.2 The project MUST maintain a test strategy that maps component criticality to selected test layers and the evidence needed to verify them. Test count and line coverage alone are not proof of correctness.

## 2. Required layers

2.1 The project MUST select test layers that match each component boundary and its applicable risks:
- Unit: deterministic isolated behavior.
- Component/integration: real collaboration among owned components.
- Contract: compatibility at ports, adapters, schemas and external boundaries.
- End-to-end: critical user-visible or operational workflows.
- Regression: a test reproducing each fixed defect where practical.
- Property-based: invariants across broad input spaces.
- Mutation: effectiveness of tests for critical decision logic.
- Performance: latency, throughput and resource budgets for critical paths.
- Security: authorization, validation, isolation and abuse cases.

2.2 Every test MUST state which test layer it represents.

2.3 A mocked test MUST NOT be presented as proof of a real external integration.

## 3. Test quality

Every test MUST have an observable assertion tied to intended behavior. Tests MUST fail when the contract is violated. Tests that merely repeat the implementation's output, mirror private implementation steps, or assert that a mock was called without verifying a meaningful outcome are insufficient unless the interaction itself is the contract.

Test names MUST express behavior and condition. Fixtures MUST remain explicit and understandable. Hidden global state and broad autouse fixtures SHOULD be avoided.

## 4. Boundary and negative testing

For every relevant input domain, consider empty, zero, negative, None, malformed, out-of-range, duplicate, stale, reordered, oversized and adversarial values. Not every value applies to every operation: the contract defines the meaningful boundaries. Critical operations MUST test expected failures, timeout, cancellation, partial completion, retry and recovery behavior.

Property-based tests SHOULD express invariants, not just generate random examples. Hypothesis strategies MUST be constrained to meaningful domains and include invalid-domain strategies where relevant.

## 5. Determinism and isolation

Unit tests MUST be deterministic and MUST NOT require a live MT5 terminal, real account, uncontrolled network, or interactive desktop. The project MUST use fakes and adapters at external boundaries for isolated unit tests. Time, randomness, environment variables and external responses MUST be controlled.

No arbitrary sleep may be used as synchronization. Concurrency tests MUST use explicit synchronization primitives or deterministic harnesses. Tests MUST clean up resources even after failure.

Real-terminal tests MUST be isolated, explicitly enabled, documented, and performed only in a controlled environment. They MUST NOT send trades or destructive commands unless a separately approved procedure authorizes the exact action.

## 6. Coverage and mutation

6.1 **Coverage baseline**

6.1.1 **Threshold.** Every coverage evaluation for maintained, project-owned production code MUST report at least 100.0% executable-line coverage and at least 100.0% branch coverage. Both thresholds are mandatory and independent; meeting one MUST NOT compensate for missing the other.

6.1.2 **Production-code scope.** The coverage scope MUST include all maintained, project-owned production code and every in-scope production module, including packages, error handlers, adapters, and platform-specific code. No in-scope project-owned production module may be silently omitted.

6.1.3 **Interpreter matrix.** The required coverage gate MUST execute on every supported CPython version in the required CI matrix. A result from one interpreter MUST NOT substitute for results from another supported interpreter.

6.1.4 **Permitted exclusions.** The only files eligible to be outside the production-code coverage scope are generated artifacts and vendored/third-party code that the project neither authors nor maintains. Project-owned production logic MUST NOT be classified as generated or vendored merely to avoid measurement.

6.1.5 **Exclusion register.** Every eligible exclusion MUST be individually enumerated, justified, and reviewed. The exclusion controls MUST be checked against the source inventory so project-owned logic cannot be hidden behind an exclusion.

6.1.6 **No coverage waivers.** No discretionary coverage waiver is permitted for maintained, project-owned production code. A waiver, suppression, or threshold reduction MUST NOT be used to accept uncovered project-owned production code.

6.1.7 **Testable design.** If maintained, project-owned production code cannot be covered through a valid test, its design MUST be refactored behind testable boundaries rather than excluded or waived.

6.1.8 **Anti-gaming.** Coverage MUST NOT be achieved through meaningless assertions, implementation-mirroring tests, broad exclusions, or test-only execution paths.

6.1.9 **Interpretation.** A 100% executable-line and branch-coverage result proves execution coverage only. It MUST NOT be represented as proof of correctness or of all possible path combinations.

6.2 **Coverage gate mechanics**

6.2.1 **Tool configuration.** The canonical coverage tool MUST enable branch measurement and enforce fail-under thresholds of 100.0% for executable-line coverage and 100.0% for branch coverage.

6.2.2 **Reports.** The coverage gate MUST emit both machine-readable and human-readable reports.

6.2.3 **Source-inventory validation.** CI MUST verify that each coverage report accounts for the complete in-scope production source inventory.

6.2.4 **Invalid evidence rejection.** CI MUST fail when source files are missing from coverage evidence, reports are empty or missing, exclusions are untracked, or coverage artifacts are stale.

6.2.5 **Exact-commit evidence.** Coverage MUST be evaluated against the exact commit under review. Evidence generated for another commit MUST NOT satisfy the gate.

6.2.6 **Whole-source requirement.** Changed-line coverage alone is insufficient and MUST NOT replace the complete production-code coverage gate.

6.3 **Mutation-testing controls.**
- 6.3.1 Mutation testing SHOULD be applied to high-risk algorithms and decision logic.
- 6.3.2 Mutation score thresholds MUST be selected by criticality and mutation operator relevance.
- 6.3.3 Equivalent mutants MUST be recorded and supported by evidence.
- 6.3.4 Mutation-tool limitations MUST be recorded.
A mutation score is evidence of test sensitivity, not a correctness guarantee.

6.4 **Requirement verification.**
- 6.4.1 Every requirement MUST map to one or more tests or an explicitly justified non-test verification method.
- 6.4.2 Every public behavior and error contract MUST have positive and negative tests.
- 6.4.3 Critical decision logic MUST additionally receive mutation testing with surviving mutants reviewed and resolved or explicitly classified as equivalent with evidence.

## 7. Test data and fixtures

7.1 Test data MUST be synthetic, minimized, deterministic, and free of real credentials or account-identifying data.

7.2 Every golden file MUST have recorded provenance.

7.3 Every golden-file update MUST receive review.

7.4 Tests MUST NOT depend on a developer's local filesystem layout or the process current working directory.

## 8. Acceptance evidence

8.1 Evidence includes requirement-to-test mapping.

8.2 Evidence includes test reports classified by test layer.

8.3 Evidence includes coverage reports.

8.4 Evidence includes mutation reports for selected critical paths.

8.5 Evidence includes flaky-test tracking.

8.6 Evidence includes explicit records of excluded tests.

8.7 A skipped or quarantined test MUST have an owner, reason, and review/expiry date.
