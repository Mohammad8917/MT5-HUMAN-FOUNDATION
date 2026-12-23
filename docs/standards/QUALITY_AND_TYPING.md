# Code Quality and Type Safety Standard

**Document ID:** MT5HF-STD-QUAL-001  
**Version:** 1.0.6  
**Status:** Revision updated for alignment with Master Policy v1.3.5; owner approval of this revision pending; implementation compliance not assessed.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain; subordinate only to applicable Master Policy requirements and MUST NOT weaken them. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; any delegated domain owner MUST be explicitly recorded in the Governance ownership map.  
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative language:** MUST / MUST NOT are mandatory; SHOULD / SHOULD NOT are recommendations requiring a documented reason to deviate; MAY is optional. Unmodalized imperatives are interpreted as SHOULD unless the canonical requirement ID establishes a mandatory control.

## 1. Canonical toolchain

The canonical quality toolchain is:
- uv for Python environment and dependency management.
- Ruff Formatter for formatting.
- Ruff for linting and import sorting.
- Mypy with `strict = true` as the single canonical static type checker.
- pytest for tests.
- pre-commit for local fast checks; CI remains authoritative.

1.3 Tool versions MUST be pinned or lock-resolved.

Tool upgrades MUST be reviewed and tested. A second type checker MUST NOT be introduced without a documented gap analysis and policy-owner approval.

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

Every ignore MUST be narrow and justified. File-wide or project-wide ignores require approval and a tracked reason. Security rule suppressions require security review. Ruff's configured exclusions MUST be listed and justified. The selected rule families are a baseline; rule-specific ignores do not silently disable the policy intent.

## 3. Mypy policy

3.1 The canonical Mypy configuration MUST enable `strict = true`.
3.2 The canonical Mypy configuration MUST explicitly define the source scope.
3.3 The canonical Mypy configuration MUST explicitly define the Python target version.
3.4 The canonical Mypy configuration MUST explicitly define import discovery behavior.
3.5 The canonical Mypy configuration MUST explicitly define any per-module exceptions.
3.6 Strict mode MUST NOT be weakened globally to accommodate one legacy module.
3.7 CI MUST run the configured Mypy check against all maintained application and test Python code.

3.8 Every maintained public API MUST have complete type annotations for its parameters.
3.9 Every maintained public API MUST have a complete return type annotation.

A type suppression MUST identify the exact limitation and a reason. Suppressions MUST be reviewed and tracked for removal when feasible. `cast()` does not validate data and MUST NOT be used as a substitute for runtime validation.

## 4. Language and API patterns

4.1 The project SHOULD prefer pathlib for filesystem path manipulation.
4.2 The project SHOULD prefer f-strings for ordinary interpolation; it MUST NOT interpolate untrusted values into SQL or commands.
4.3 The project SHOULD use dataclasses for suitable data containers, with frozen/slots choices made deliberately.
4.4 The project SHOULD use Protocol for behavioral structural interfaces.
4.5 The project SHOULD use TypedDict for dictionary-shaped typed contracts.
4.6 The project SHOULD use Enum for shared finite symbolic sets and Literal for small local closed sets.
4.7 The project SHOULD use context managers for deterministic resource lifecycle.
4.8 The project SHOULD use explicit keyword-only parameters for complex public APIs where they improve call clarity.
4.9 The project SHOULD prefer immutable values and explicit dependencies where practical.
- The project SHOULD prefer f-strings for ordinary interpolation; it MUST NOT interpolate untrusted values into SQL or commands.
- The project SHOULD use dataclasses for suitable data containers, with frozen/slots choices made deliberately.
- The project SHOULD use Protocol for behavioral structural interfaces.
- The project SHOULD use TypedDict for dictionary-shaped typed contracts.
- The project SHOULD use Enum for shared finite symbolic sets and Literal for small local closed sets.
- The project SHOULD use context managers for deterministic resource lifecycle.
- The project SHOULD use explicit keyword-only parameters for complex public APIs where they improve call clarity.
- The project SHOULD prefer immutable values and explicit dependencies where practical.

These are semantic defaults, not mechanical transformations. A documented technical exception is appropriate where localization, deferred logging, serialization, ORM behavior, specialized validation, or library interoperability requires another construct.

## 5. Prohibited patterns

New and changed code MUST NOT introduce:
- Mutable collection defaults.
- Bare `except:` or `except Exception: pass`.
- Swallowed exceptions or catch-and-continue without a defined recovery policy.
- Wildcard imports.
- `== None` / `!= None` comparisons; use identity checks.
- Unjustified `Any`, blanket `type: ignore`, or disabled lint rules.
- Path manipulation through string concatenation when pathlib is suitable.
- Unbounded recursion or uncontrolled complexity.
- Hidden import-time side effects.

Truthiness checks are appropriate for standard collections when emptiness is the intended meaning; they are not a universal replacement for length checks on arbitrary objects.

## 6. Maintainability controls

6.1 Complexity SHOULD be measured where practical.
6.2 Function size SHOULD be measured where practical.
6.3 Duplication SHOULD be measured where practical.
6.4 Public API surface SHOULD be measured where practical.
6.5 Dependency count SHOULD be measured where practical.
6.6 Duplication SHOULD be removed when the duplicated behavior is genuinely the same and likely to change together.
6.7 Quality metrics MUST be treated as review signals, not goals to game.
6.8 Enforced maintainability thresholds MUST be explicit, justified, and reviewed when the codebase changes.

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
2. Reproducible uv lock state.
3. CI output for format, lint, and strict type checks.
4. Suppression/ignore inventory with reasons.
5. Public API typing review.
6. Explicit exclusions and their owners.
