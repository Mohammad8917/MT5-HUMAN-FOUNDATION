# Code Quality and Type Safety Standard

**Document ID:** MT5HF-STD-QUAL-001  
**Version:** 1.0.26  
**Status:** Alignment review against proposed Master Policy v1.3.44 is pending; Master Policy v1.3.25 remains the last accepted baseline. This header update records the current review target only; it does not assert semantic alignment, owner acceptance or implementation compliance.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain, subject to applicable Master Policy requirements. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

## 1. Canonical toolchain

The canonical quality toolchain is:
- uv for Python environment and dependency management.
- Ruff Formatter for formatting.
- Ruff for linting and import sorting.
- Mypy with `strict = true` as the single canonical static type checker.
- pytest for tests.
- pre-commit for local fast checks; CI remains authoritative.

1.1 Ruff Formatter MUST be the canonical formatter.
1.2 Ruff MUST be the canonical linter and import sorter.
1.3 **Non-normative delivery cross-reference:** Pinning and lock-resolution of all tool versions in the repository baseline are owned by the Dependency, Build, Release and CI Standard §§1.11.1–1.11.2 (canonical requirements MT5HF-DEL-055 and MT5HF-DEL-056). This cross-reference creates no separate tool-version acceptance criterion.

1.4 Tool upgrades MUST be reviewed and tested.
1.5 A second type checker MUST NOT be introduced without a documented gap analysis and policy-owner approval.

## 2. Ruff policy

2.1 Ruff MUST explicitly enable the `E` rule family.
2.2 Ruff MUST explicitly enable the `W` rule family.
2.3 Ruff MUST explicitly enable the `F` rule family.
2.4 Ruff MUST explicitly enable the `I` rule family.
2.5 Ruff MUST explicitly enable the `B` rule family.
2.6 Ruff MUST explicitly enable the `C4` rule family.
2.7 Ruff MUST explicitly enable the `UP` rule family.
2.8 Ruff MUST explicitly enable the `ARG` rule family.
2.9 Ruff MUST explicitly enable the `SIM` rule family.
2.10 Ruff MUST explicitly enable the `TCH` rule family.
2.11 Ruff MUST explicitly enable the `S` rule family.
2.12 Ruff MUST explicitly enable the `RUF` rule family.
2.13 Ruff version pinning is governed by §1.3.

2.14 Non-normative cross-reference: suppression scope is governed by §3.11 (QUAL-120); written justification is governed by §3.12 (QUAL-121).
2.15 File-wide or project-wide ignores MUST require explicit approval; written justification is governed by §3.12 (QUAL-121).
2.16 Security-rule suppressions MUST receive security review.
2.17 Ruff's configured exclusions MUST be listed and justified.
2.18 Rule-specific ignores MUST NOT silently disable the policy intent.

## 3. Mypy policy

3.1 The canonical Mypy configuration MUST enable `strict = true`.

3.1.1 Mypy MUST be the canonical static type checker for maintained application and test Python code.
3.2 The canonical Mypy configuration MUST explicitly define a source scope that covers all maintained Python code, including application code, tests, scripts, tooling and maintained Python examples.
3.3 The canonical Mypy configuration MUST explicitly define the Python target version.
3.4 The canonical Mypy configuration MUST explicitly define import discovery behavior.
3.5 The canonical Mypy configuration MUST explicitly define any per-module exceptions.
3.6 Strict mode MUST NOT be weakened globally to accommodate one legacy module.
3.7 **Non-normative delivery cross-reference:** CI execution of the canonical strict Mypy check is owned by the Dependency, Build, Release and CI Standard §3.1.3 (canonical requirement MT5HF-DEL-045). That gate uses the complete maintained Python source scope defined by this standard §3.2. This cross-reference creates no separate CI-execution acceptance criterion.

3.8 Every maintained public API MUST have complete type annotations for its parameters.
3.9 Every maintained public API MUST have a complete return type annotation.

3.10 `Any` MUST be contained at the narrowest boundary and documented.
3.11 Every type-check or lint suppression MUST have a narrow scope.
3.12 Every type-check or lint suppression MUST have a written justification.
3.13 Every type-check or lint suppression MUST be reviewed.
3.14 Every type-check or lint suppression MUST have a tracked removal condition. If no objective removal condition can be defined, the record MUST state why and specify a review trigger.
3.15 `cast()` does not validate data and MUST NOT be used as a substitute for runtime validation.

## 4. Language and API patterns

4.1 The project SHOULD prefer pathlib for filesystem path manipulation.
4.2.1 The project SHOULD prefer f-strings for ordinary interpolation.
4.2.2 **Non-normative security cross-reference:** Safe execution, subprocess invocation, user-controlled argument validation and SQL construction are governed by the Security and Supply Chain Standard §§4.1–4.3 and §§5.1–5.2. This reminder creates no separate acceptance criterion.
4.3 The project SHOULD use dataclasses for suitable data containers, with frozen/slots choices made deliberately.
4.4 The project SHOULD use Protocol for behavioral structural interfaces.
4.5 The project SHOULD use TypedDict for dictionary-shaped typed contracts.
4.6 The project SHOULD use Enum for shared finite symbolic sets and Literal for small local closed sets.
4.7 The project SHOULD use context managers for deterministic resource lifecycle.
4.8 The project SHOULD use explicit keyword-only parameters for complex public APIs where they improve call clarity.
4.9 The project SHOULD prefer immutable values and explicit dependencies where practical.

4.10 Public docstrings MUST conform to PEP 257 and use one consistently applied convention.

These are semantic defaults, not mechanical transformations. A documented technical exception is appropriate where localization, deferred logging, serialization, ORM behavior, specialized validation, or library interoperability requires another construct.

## 5. Prohibited patterns

5.1 New and changed code MUST NOT use mutable collection defaults.
5.2 All maintained Python exception handlers MUST NOT use bare `except:` handlers.
5.3 All maintained Python exception-handling code MUST NOT swallow exceptions, including through `except Exception: pass`.
5.4 New and changed code MUST NOT catch and continue after failure without a defined recovery policy.
5.5 All imports in maintained application code MUST NOT use wildcard imports.
5.6 New and changed code MUST NOT compare values to `None` using `== None` or `!= None`; identity checks MUST be used.
5.7 New and changed code MUST NOT manipulate filesystem paths through string concatenation when pathlib is suitable.
5.8 New and changed code MUST NOT introduce unbounded recursion.
5.9 New and changed code MUST NOT introduce uncontrolled complexity.
5.10 **Non-normative cross-reference:** Import-time side-effect restrictions are defined solely in Architecture §6.5 (MT5HF-ARCH-007). This clause creates no independent requirement or acceptance criterion.

Truthiness checks are appropriate for standard collections when emptiness is the intended meaning; they are not a universal replacement for length checks on arbitrary objects.

5.11 When an exception is translated, its cause SHOULD be preserved using exception chaining where useful. The prohibition on swallowing exceptions remains defined in §5.3.

5.12.1 Maintained Python code MUST NOT invoke an external standard-library or third-party API documented as deprecated in any supported stable CPython feature series or in the exact locked version of a maintained dependency.

## 6. Maintainability controls

6.1 Complexity SHOULD be measured where practical.
6.2 Function size SHOULD be measured where practical.
6.3 Duplication SHOULD be measured where practical.
6.4 Public API surface SHOULD be measured where practical.
6.5 Dependency count SHOULD be measured where practical.

Non-normative clarification: §§6.1–6.5 are SHOULD-level recommendations to measure maintainability metrics where practical. §§7.12–7.16 are separate MUST-level controls requiring review visibility and measurement when deterministic tooling exists; they do not establish alternate numeric thresholds or replace the broader SHOULD recommendations. §7.15 additionally covers type-check and lint suppressions.
6.6 Duplication SHOULD be removed when the duplicated behavior is genuinely the same and likely to change together.
6.7 Quality metrics MUST be treated as review signals, not goals to game.
6.8 Enforced maintainability thresholds MUST be explicit, justified, and reviewed when the codebase changes.
6.9 Deep nesting, excessive branching, very long functions, and high cyclomatic complexity MUST trigger a focused review. The review MUST record the signal, context, disposition, and any required remediation or accepted rationale.

6.9.1 Complexity thresholds SHOULD be enforced with automated tooling and tuned to the codebase; automated metrics are review inputs and not substitutes for engineering judgment.

## 7. Strong code-foundation gate

7.1 New and changed production code MUST be explicit about its contracts.
7.2 New and changed production code MUST be explicit about its dependencies.
7.3 New and changed production code MUST be explicit about its side effects.
7.4 New and changed production code MUST be deterministic where practical.
7.5 New and changed production code MUST validate inputs at applicable trust boundaries.
7.6 New and changed production code MUST represent errors explicitly.
7.7 New and changed production code MUST manage resources through a secure, deterministic lifecycle.
7.8 New and changed production code MUST use reproducible tooling.
7.9 New and changed production code MUST have tests tied to observable requirements.
7.10 A quality gate MUST fail on unapproved type-check and lint suppressions.
7.11 A quality gate MUST fail on violations of the single-responsibility architecture rules; Architecture owns the responsibility and cohesion acceptance criteria.
7.12 Complexity MUST be visible in review and measured where deterministic tooling exists.
7.13 Public API growth MUST be visible in review and measured where deterministic tooling exists.
7.14 Dependency count MUST be visible in review and measured where deterministic tooling exists.
7.15 Type-check and lint suppressions MUST be visible in review and measured where deterministic tooling exists.
7.16 Duplication MUST be visible in review and measured where deterministic tooling exists.

## 8. Acceptance evidence

Required evidence:
8.1 Acceptance evidence MUST include versioned Ruff and Mypy configuration.
8.2 Acceptance evidence MUST include reproducible uv lock state.
8.3 Acceptance evidence MUST include CI output for format, lint and strict type checks.
8.4 Acceptance evidence MUST include a suppression/ignore inventory with reasons.
8.5 Acceptance evidence MUST include public API typing review.
8.6 Acceptance evidence MUST include explicit exclusions and their owners.
