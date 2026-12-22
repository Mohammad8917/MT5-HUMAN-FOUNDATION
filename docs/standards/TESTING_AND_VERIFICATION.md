# Testing and Verification Standard

**Document ID:** MT5HF-STD-TEST-001  
**Version:** 1.0.7  
**Status:** Revision updated for alignment with Master Policy v1.3.5; owner approval of this revision pending; implementation compliance not assessed.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain; subordinate only to applicable Master Policy requirements and MUST NOT weaken them. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; any delegated domain owner MUST be explicitly recorded in the Governance ownership map.  
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative language:** MUST / MUST NOT are mandatory; SHOULD / SHOULD NOT are recommendations requiring a documented reason to deviate; MAY is optional. Unmodalized imperatives are interpreted as SHOULD unless the canonical requirement ID establishes a mandatory control.

## 1. Test strategy

Tests MUST be derived from requirements, contracts, invariants, failure modes, and risk. The project MUST maintain a test strategy that maps component criticality to test layers and evidence. Test count and line coverage alone are not proof of correctness.

## 2. Required layers

The project MUST select test layers that match the component boundary:
- Unit: deterministic isolated behavior.
- Component/integration: real collaboration among owned components.
- Contract: compatibility at ports, adapters, schemas and external boundaries.
- End-to-end: critical user-visible or operational workflows.
- Regression: a test reproducing each fixed defect where practical.
- Property-based: invariants across broad input spaces.
- Mutation: effectiveness of tests for critical decision logic.
- Performance: latency, throughput and resource budgets for critical paths.
- Security: authorization, validation, isolation and abuse cases.

2.1 Every test MUST state which test layer it represents.

2.2 A mocked test MUST NOT be presented as proof of a real external integration.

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

6.1 **Coverage baseline.** Coverage MUST be published and enforced at 100% for both executable line coverage and branch coverage across all maintained, project-owned production code. The gate MUST run on every supported CPython version in the required CI matrix and MUST fail if either metric is below 100.0%. Coverage MUST be measured with branch analysis enabled and include all in-scope production modules; silently omitting files, packages, error handlers, adapters, or platform-specific code is prohibited. The only out-of-scope files are generated artifacts and vendored/third-party code not authored or maintained by the project; each exclusion MUST be explicitly enumerated, justified, reviewed, and checked so project-owned logic cannot be hidden behind it. There are no discretionary coverage waivers for project-owned production code: untestable design MUST be refactored behind testable boundaries. Coverage MUST NOT be achieved through meaningless assertions, implementation-mirroring tests, broad exclusions, or test-only execution paths. A 100% line-and-branch result proves execution coverage only; it does not prove correctness or all possible path combinations.

6.2 **Coverage gate mechanics.** The canonical coverage tool MUST enable branch measurement, fail-under 100 for line and branch coverage, and emit machine-readable and human-readable reports. CI MUST verify that the report covers the complete source inventory and MUST fail on missing files, empty/missing reports, untracked exclusions, or stale artifacts. Coverage MUST be evaluated against the exact commit under review. Changed-line coverage alone is insufficient.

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

Test data MUST be synthetic, minimized, deterministic, and free of real credentials or account-identifying data. 7.1 Every golden file MUST have recorded provenance.

7.2 Every golden-file update MUST receive review. Tests MUST not depend on a developer's local filesystem or current working directory.

## 8. Acceptance evidence

8.1 Evidence includes requirement-to-test mapping.

8.2 Evidence includes test reports classified by test layer.

8.3 Evidence includes coverage reports.

8.4 Evidence includes mutation reports for selected critical paths.

8.5 Evidence includes flaky-test tracking.

8.6 Evidence includes explicit records of excluded tests.

8.7 A skipped or quarantined test MUST have an owner, reason, and review/expiry date.
