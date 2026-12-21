# Dependency, Build, Release and CI Standard

**Document ID:** MT5HF-STD-DEL-001  
**Version:** 1.0.3  
**Status:** Revision updated for alignment with Master Policy v1.3.5; owner approval of this revision pending; implementation compliance not assessed.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain; subordinate only to applicable Master Policy requirements and MUST NOT weaken them. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; any delegated domain owner MUST be explicitly recorded in the Governance ownership map.  
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative language:** MUST / MUST NOT are mandatory; SHOULD / SHOULD NOT are recommendations requiring a documented reason to deviate; MAY is optional. Unmodalized imperatives are interpreted as SHOULD unless the canonical requirement ID establishes a mandatory control.

## 1. Dependency management

The project MUST use uv as the canonical environment and dependency manager. Project metadata MUST be defined in pyproject.toml and the lockfile MUST be committed. Runtime, development, test and build dependencies MUST be separated. CI MUST install from the lockfile in frozen/reproducible mode.

Dependency changes MUST include purpose, alternatives considered where material, license and maintenance review, compatibility with every supported Python version, security findings and transitive impact. Unused dependencies MUST be removed. Direct and transitive dependency ownership MUST be traceable.

## 2. Python compatibility matrix

The current policy floor is Python 3.13. CI MUST test every supported stable CPython feature series in the declared support range, not merely the oldest and newest. Each new stable CPython release MUST trigger a tracked compatibility review and a CI matrix update. A version is supported only after successful evidence on the relevant operating systems and dependency set. When an interpreter reaches upstream end-of-life, the floor and matrix MUST be maintained under Master Policy §§3.3 and 21.4; this standard MUST NOT freeze the minimum at an end-of-life release.

The project MUST distinguish supported, experimental, unsupported and end-of-life runtimes. Prerelease interpreter testing MAY be used as an early-warning job but MUST NOT replace stable-version evidence.

## 3. CI quality gates

For changes affecting Python code, mandatory CI gates MUST include:
1. Environment/lock consistency.
2. Ruff format check and configured lint rules.
3. Mypy strict.
4. Unit tests and relevant integration/contract tests.
5. Publication and enforcement of the mandatory 100.0% executable-line and 100.0% branch-coverage gate defined by the Testing and Verification Standard §6.
6. Security and dependency audit.
7. Package/build validation.
8. Full supported Python matrix.
9. Architecture fitness functions where architecture constraints exist.

A skipped job, allowed failure or path exclusion MUST be explicit, justified and visible. A required check MUST be attached to the protected target branch; a workflow file existing in the repository does not prove branch protection requires it.

## 4. Reproducible builds

Builds MUST be repeatable from a clean, documented environment. Build inputs, tool versions, lock state and artifact metadata MUST be recorded. Release artifacts SHOULD include provenance/attestation and an SBOM. Generated files MUST be distinguishable from maintained source and reproducible from source inputs.

## 5. Versioning and compatibility

Public packages and APIs MUST have an explicit versioning policy. Breaking changes MUST be documented with migration guidance and deprecation periods where feasible. Deprecation MUST identify affected APIs, replacement, removal target and tests. Runtime and dependency support matrices MUST be published and updated.

## 6. Release integrity

Release procedures MUST define authorized approvers, exact source commit, CI evidence, artifact creation, integrity verification, publication, rollback and incident handling. Release artifacts MUST be traceable to source commit and build environment. Manual local builds MUST NOT be represented as reproducible CI releases.

## 7. Acceptance evidence

Evidence includes pyproject configuration, lockfile, CI workflow runs, supported-version matrix, package build result, SBOM, provenance/attestation where supported, release checklist and rollback record.
