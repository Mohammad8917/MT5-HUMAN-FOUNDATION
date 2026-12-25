# Dependency, Build, Release and CI Standard

**Document ID:** MT5HF-STD-DEL-001  
**Version:** 1.0.33  
**Status:** Alignment review against proposed Master Policy v1.3.49 is pending; Master Policy v1.3.25 remains the last accepted baseline. This header update records the current review target only; it does not assert semantic alignment, owner acceptance or implementation compliance.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain, subject to applicable Master Policy requirements. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

## 1. Dependency management

1.1 The project MUST use uv as the canonical environment and dependency manager.

1.2 Project metadata MUST be defined in `pyproject.toml`.

1.3 The dependency lockfile MUST be committed.

1.4 Runtime, development, test and build dependencies MUST be separated.

1.5 CI and documented developer workflows MUST use the same dependency-resolution policy and MUST install from the committed lockfile in frozen and reproducible mode.

1.6 Every dependency change MUST record its purpose and material alternatives considered.

1.7.1 Every dependency or lockfile change MUST receive a documented Delivery review before acceptance. The review MUST cover maintenance health, supported-Python compatibility and non-security transitive dependency impact. Dependency vulnerability review, license compatibility and security-finding triage MUST be assessed solely under Security §§6.2, 6.3 and 6.8 (MT5HF-SEC-005, SEC-057 and SEC-012); the Delivery review MUST consume and link applicable Security assessment results and MUST NOT create duplicate security acceptance criteria.

1.7.2 Every dependency or lockfile change MUST have test evidence before acceptance. The evidence MUST exercise affected dependency integrations through integration/compatibility tests; mock-only tests MUST NOT be presented as proof of a real affected integration. Where runtime testing is not applicable, the record MUST document a scope-specific rationale.

1.8 Unused dependencies MUST be removed.

1.9 Direct and transitive dependency ownership MUST be traceable to an accountable owner.
1.10 Abandoned, unmaintained or high-risk dependencies MUST receive explicit approval before adoption.

1.11.1 Exact versions of every tool in the repository toolchain baseline defined by Master Policy §14.1 MUST be pinned or lock-resolved in the canonical project/tool configuration.

1.11.2 Every update to a pinned or lock-resolved tool version MUST be reviewed before acceptance.

## 2. Python compatibility matrix

2.1 Package metadata and release documentation MUST publish the supported CPython range exactly as defined by Master Policy §3.3 and the canonical Requirements Traceability Matrix. This publication requirement does not independently set, alter or narrow the support floor or the set of supported feature series.

2.2 CI MUST test every supported stable CPython feature series on each applicable required operating system and dependency set, not merely the oldest and newest; invocation of the complete supported matrix for every Python-code change is governed by §3.1.8 (DEL-050).

2.3 When a CPython feature series is approved for support under Master Policy, the CI matrix MUST be updated to include that series before the support change is accepted. Compatibility review and support approval remain owned by Master Policy §3.7.1; this clause owns only the CI matrix update.

2.4 A version MUST be treated as supported only after successful evidence on the relevant operating systems and dependency set.

2.5 When an interpreter reaches upstream end-of-life, the floor and matrix MUST be maintained under Master Policy §§3.3 and 21.4; this standard MUST NOT freeze the minimum at an end-of-life release.

2.6 The project MUST distinguish supported, experimental, unsupported and end-of-life runtimes.

2.7.1 Prerelease interpreter jobs MUST be treated only as early-warning jobs and MUST NOT replace stable-version support evidence.

2.7.2 The project MUST maintain a version-controlled CI early-warning job for the latest available CPython development prerelease (alpha, beta or release candidate), falling back to a pinned build from the CPython `main` branch when no prerelease artifact is available. The job MUST run for every pull request that changes maintained Python source, project metadata, dependency declarations or lock state, build/package configuration, toolchain configuration, or CI workflows, and MUST run on a recurring schedule at least weekly to detect upstream prerelease changes.

2.7.3 The development-interpreter job MUST attempt the complete applicable mandatory CI gate set defined in §3 and the canonical toolchain defined by Master §14 for every required operating-system and dependency combination for which the CPython development build is available. Any check or combination that cannot execute because a tool, dependency, platform or interpreter build lacks prerelease support MUST be recorded as an unsupported sub-gate with evidence and MUST NOT be silently skipped. A failed gate MUST produce a failed development-compatibility result; an unsupported gate MUST produce an unverified/unsupported result. Neither outcome may be reported as fully compatible or full support. Only when every applicable mandatory gate passes against the exact interpreter/build revision for every applicable required combination may the development target be reported as fully compatible.

## 3. CI quality gates

3.1.1 For changes affecting Python code, CI MUST verify environment and lock consistency.

3.1.2 CI MUST run Ruff format checks and the configured lint rules for Python-code changes.

3.1.3 For every change affecting maintained Python code, CI MUST run the canonical strict Mypy check against the complete maintained Python source inventory defined by Quality and Typing Standard §3.2.

3.1.4 CI MUST run unit tests and relevant integration/contract tests for Python-code changes.

3.1.5 **Non-normative summary:** CI enforces separate executable-line and branch coverage gates; both are required and neither substitutes for the other. The canonical executable-line gate is [MT5HF-DEL-047 (Delivery §3.1.5.1)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/DEPENDENCY_BUILD_RELEASE_CI.md#L67); the canonical branch-coverage gate is [MT5HF-DEL-054 (Delivery §3.1.5.2)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/DEPENDENCY_BUILD_RELEASE_CI.md#L68). This summary creates no separate acceptance criterion.
3.1.5.1 CI MUST publish and enforce 100.0% executable-line coverage as defined by Testing and Verification Standard §6.
3.1.5.2 CI MUST publish and enforce 100.0% branch coverage as defined by Testing and Verification Standard §6.

3.1.6 CI MUST run security and dependency audits for Python-code changes.

3.1.7 CI MUST validate package and build outputs for Python-code changes.

3.1.8 CI MUST run the full supported Python matrix for Python-code changes; the required stable-series, operating-system and dependency-set composition is governed by §2.2 (DEL-004).

3.1.9 CI MUST run architecture fitness functions wherever architecture constraints exist.

3.2.1 Every permitted skip of a non-mandatory CI job, allowed failure for a non-mandatory job, or path exclusion affecting non-mandatory CI execution MUST be explicit, justified and visible, and MUST identify the exact affected job, check or path and its scope.

3.2.2 A skip, allowed failure or path exclusion MUST NOT be used solely to make the pipeline appear green or conceal a failing mandatory check.

3.3.1 For every mandatory CI gate, the version-controlled Delivery CI inventory MUST record the exact workflow path, job identifier and emitted status-check context name, and map that job/context to the gate it implements. Every mandatory gate MUST have exactly one unambiguous mapping entry; missing, stale or ambiguous mappings MUST be recorded as unresolved.

3.3.2 **Non-normative cross-reference:** The policy requirements that mandatory status checks are configured as required on the protected target branch and that failed mandatory checks block merge and acceptance are governed by Governance §§6.3.1–6.3.2. This cross-reference creates no separate Delivery acceptance criterion.

3.4 For every tool used by a mandatory CI quality, security, test, or build gate, its exact version and configuration MUST be version-controlled and reviewed. The review record MUST identify enabled rules, ignored paths, suppressions, exclusions, and disabled checks, and MUST link each exception to its canonical approval/control record. This inventory and review requirement does not replace the detailed acceptance criteria for suppressions, exclusions, skipped jobs, or disabled mandatory checks in their owning standards.

## 4. Reproducible builds

4.1 Builds MUST be repeatable from a clean, documented environment.

4.2 Build inputs, tool versions, lock state and artifact metadata MUST be recorded.

4.3 **Non-normative summary:** Release artifacts use verifiable provenance/attestation and a software bill of materials. The canonical provenance/attestation recommendation is [MT5HF-DEL-029 (Delivery §4.3.1)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/DEPENDENCY_BUILD_RELEASE_CI.md#L95); the canonical SBOM recommendation is [MT5HF-SEC-009 (Security §6.4)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/0185def5840cc38da1c9c23e03695479ab0046ea/docs/standards/SECURITY_AND_SUPPLY_CHAIN.md#L126). This summary creates no separate acceptance criterion.
4.3.1 Release artifacts SHOULD include verifiable provenance/attestation that binds each artifact to its exact source commit and build environment.

Non-normative clarification: This recommendation is distinct from the MUST-level artifact traceability requirement in §6.2. A release record identifying the exact source commit and build environment satisfies §6.2 but does not, by itself, satisfy the verifiable provenance/attestation recommendation in §4.3.1.
4.3.2 **Non-normative security cross-reference:** SBOM content and publication are governed by Security and Supply Chain Standard §6.4; this clause creates no separate SBOM acceptance criterion.

4.4 Generated files MUST be distinguishable from maintained source and reproducible from declared source inputs.

4.5.1 Package imports MUST be stable and package-relative where appropriate.

4.5.2 Code MUST NOT depend on the current working directory or a developer-specific absolute path.

## 5. Versioning and compatibility

5.1 Public packages and APIs MUST have an explicit versioning policy.

5.2 Breaking changes MUST be documented with migration guidance.

5.3 Breaking changes MUST include a documented deprecation period. If a deprecation period is not feasible, the release record MUST document why; migration guidance remains governed by DEL-030, and per-API replacement/removal/test details are governed by §5.4 (DEL-031).

5.4 Each deprecation MUST identify the affected APIs, replacement, removal target and associated tests; the deprecation-period rule for breaking changes is governed by §5.3 (DEL-042).

5.5 Runtime and dependency support matrices MUST be published and kept current.

## 6. Release integrity

6.1.1 Release procedures MUST define authorized approvers.

6.1.2 Release procedures MUST identify the exact source commit being released.

6.1.3 Release procedures MUST record CI evidence for the exact source commit.

6.1.4 Release procedures MUST define the artifact-creation process and reference the canonical build-input record required by §4.2 (DEL-027).

6.1.5 Release procedures MUST verify artifact integrity before publication.

6.1.6 Release procedures MUST record the publication action.

6.1.7 Release procedures MUST define rollback actions.

6.1.8 Release procedures MUST define release-incident handling.

6.2 Release artifacts MUST be traceable to their exact source commit and build environment.

6.3 Manual local builds MUST NOT be represented as reproducible CI releases.

## 7. Acceptance evidence

7.1 A versioned delivery evidence bundle MUST link pyproject configuration, committed lockfile, exact-commit CI workflow runs, supported-version matrix, package build result, SBOM/provenance where supported, release checklist and rollback record.
