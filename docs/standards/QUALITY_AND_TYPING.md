# Code Quality and Type Safety Standard

**Document ID:** MT5HF-STD-QUAL-001  
**Version:** 1.0.4  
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

Tool versions MUST be pinned or lock-resolved. Tool upgrades MUST be reviewed and tested. A second type checker MUST NOT be introduced without a documented gap analysis and policy-owner approval.

## 2. Ruff policy

Ruff MUST explicitly enable these rule families in repository configuration: `E`, `W`, `F`, `I`, `B`, `C4`, `UP`, `ARG`, `SIM`, `TCH`, `S`, and `RUF`. The project MUST pin the Ruff version because rule availability and behavior can change.

Every ignore MUST be narrow and justified. File-wide or project-wide ignores require approval and a tracked reason. Security rule suppressions require security review. Ruff's configured exclusions MUST be listed and justified. The selected rule families are a baseline; rule-specific ignores do not silently disable the policy intent.

## 3. Mypy policy

The canonical configuration MUST enable `strict = true`. It MUST explicitly define the source scope, Python target version, import discovery behavior, and any per-module exceptions. Strict mode MUST NOT be weakened globally to accommodate one legacy module.

Public APIs MUST have complete annotations. New or changed code MUST NOT add untyped definitions, unbounded `Any`, blanket ignores, or unchecked casts. Dynamic boundaries MUST validate data at runtime and convert it into typed internal representations. `Any` MUST be contained at the narrowest boundary and documented.

A type suppression MUST identify the exact limitation and a reason. Suppressions MUST be reviewed and tracked for removal when feasible. `cast()` does not validate data and MUST NOT be used as a substitute for runtime validation.

## 4. Language and API patterns

- The project SHOULD prefer pathlib for filesystem path manipulation.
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

Complexity, function size, duplication, public API surface, and dependency count SHOULD be measured. Thresholds MUST be explicit, justified, and reviewed when the codebase changes. Metrics are review signals, not goals to game. A code-quality gate MUST NOT reward code golf, excessive abstraction, or artificial test/code splitting.

## 7. Strong code-foundation gate

New and changed production code MUST be cohesive, strictly typed, explicit about dependencies and side effects, deterministic where practical, and independently testable. Responsibility statements, exclusive ownership, module cohesion, and the corresponding acceptance gate are owned exclusively by the Architecture and Boundaries Standard §§3–3.1; this paragraph creates no separate responsibility or ownership acceptance criterion. Code MUST NOT contain duplicate sources of truth, hidden global service graphs, catch-all modules, speculative abstraction layers, or unbounded public APIs. Complexity, public API growth, dependency count, suppressions, and duplication MUST be visible in review and measured where deterministic tooling exists. A quality gate MUST fail on unapproved type-check/lint suppressions and on violations of the single-responsibility architecture rules.

## 8. Acceptance evidence

Required evidence:
1. Versioned Ruff and Mypy configuration.
2. Reproducible uv lock state.
3. CI output for format, lint, and strict type checks.
4. Suppression/ignore inventory with reasons.
5. Public API typing review.
6. Explicit exclusions and their owners.
