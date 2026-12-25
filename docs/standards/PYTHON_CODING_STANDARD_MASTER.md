# Python Coding Standard — Master Policy

**Document ID:** MT5HF-STD-PY-001  
**Version:** 1.3.51  
**Status:** Proposed amendment — pending repository-owner acceptance; v1.3.25 remains the last accepted baseline; v1.3.26 through v1.3.43 are prior proposed/pending review artifacts  
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.
**Applies to:** All Python source code, tests, scripts, tooling, and Python examples maintained in this repository  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

---

## 1. Purpose and authority

This document is the authoritative parent policy for Python coding in MT5-HUMAN-FOUNDATION. Its authority is limited to Python coding and the repository-wide engineering principles that it explicitly states. It does not define product features, trading strategy, MT5 operational permissions, or the product/system architecture; those subjects remain with their designated specialist or product-governance owners.

### 1.2 Specialist standards, ownership and conflict resolution
1.2.1 Specialist standards are authoritative for detailed requirements within their declared domains and MAY impose stricter controls.
1.2.2 Specialist standards MUST NOT weaken an applicable master-policy requirement.
1.2.3 A specialist standard does not lose domain ownership merely because this master policy has higher precedence for a genuine Python-policy conflict.
1.2.4 If requirements appear inconsistent, the owners MUST record the exact clauses, determine whether the difference is a valid domain-specific control or a true conflict, and obtain an approved resolution before implementation. No requirement may be silently weakened or bypassed.

### 1.1 Normative wording and interpretation

1.1.1 **Non-normative cross-reference:** Normative force and the defined meanings of MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are governed solely by Governance §1.11 (MT5HF-GOV-104). This reference creates no separate normative-language definition.
1.1.2 **Non-normative cross-reference:** The interpretation of unmodalized imperatives, including their SHOULD-level force and the prohibition on creating a separate or stronger obligation, is governed solely by Governance §1.11 (MT5HF-GOV-104). The separate requirement to correct unmodalized wording during controlled revision remains in §1.1.3. This reference creates no separate normative-interpretation criterion.
1.1.3 The document owner MUST correct unmodalized imperative wording during the next controlled revision.
1.1.4 Explanatory examples and descriptive text are non-normative unless explicitly linked to a requirement ID.
1.1.5 Specialist standards MUST NOT introduce a different meaning for the defined normative terms.

1.2.5 Each detailed requirement MUST have one canonical source clause and one accountable owner.
1.2.6 A parent-policy principle and a specialist implementation control are compatible only when the parent states the required outcome and the specialist owns the detailed control and acceptance criteria.
1.2.7 Where both clauses prescribe the same detailed control, the traceability register MUST identify the canonical clause; the other clause MUST be reduced to a non-normative reference or summary.

### 1.3 Applicability and legacy code
1.3.1 This policy applies to new code and to existing code when it is materially changed.
1.3.2 Legacy exceptions MUST be tracked and MUST NOT be used as precedent for new code.

## 2. Baseline principles


2.0.1 Code MUST be correct, explicit, deterministic where practical, and testable.
2.0.2 Code MUST be readable by another engineer without relying on undocumented author knowledge.
2.0.3 Code MUST be small in scope, cohesive, and low in unnecessary coupling.
2.0.4 Public boundaries MUST be typed and untrusted boundaries validated.
2.0.5 Code MUST handle errors, resources, concurrency, data and secrets safely.
2.0.6 Code MUST be covered by tests proportionate to risk. The detailed mandatory coverage thresholds are defined solely in Testing §§6.1.1.1–6.1.1.2 (MT5HF-TEST-005 and MT5HF-TEST-078).
2.0.7 Code MUST be reproducible to install, lint, type-check, test and build.
2.0.8 Code MUST be documented where behavior, constraints, side effects or public contracts are not self-evident.
2.0.9 The project SHOULD prefer the simplest design that satisfies verified requirements and SHOULD NOT add abstractions, frameworks, generic layers or speculative extension points without a concrete need.

## 2.1 Mandatory production-code coverage baseline

2.1.1 **Non-normative summary:** The independent executable-line and branch coverage thresholds are defined solely by [MT5HF-TEST-005 (Testing §6.1.1.1)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/b021d03c4604eb70d940c2327fd912dbdc2cc10b/docs/standards/TESTING_AND_VERIFICATION.md#L145) and [MT5HF-TEST-078 (Testing §6.1.1.2)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/b021d03c4604eb70d940c2327fd912dbdc2cc10b/docs/standards/TESTING_AND_VERIFICATION.md#L146); neither threshold compensates for the other. This summary creates no additional requirement or acceptance criterion.
2.1.1.1 **Non-normative cross-reference:** The mandatory executable-line coverage threshold is defined solely in Testing §6.1.1.1 (MT5HF-TEST-005). This reference creates no independent threshold or acceptance criterion.
2.1.1.2 **Non-normative cross-reference:** The mandatory branch-coverage threshold is defined solely in Testing §6.1.1.2 (MT5HF-TEST-078). This reference creates no independent threshold or acceptance criterion.
2.1.2 The Testing and Verification Standard owns the detailed measurement, source-inventory, exclusion and CI-enforcement rules for this coverage baseline.
2.1.3 **Non-normative cross-reference:** Coverage execution across the supported CPython matrix is defined solely in Testing §6.1.3. CI publication and enforcement are defined by the Delivery Standard. This reference creates no independent coverage gate.
2.1.4 A 100% coverage result is execution evidence only; it MUST NOT be represented as proof of correctness, exhaustive path combinations or test effectiveness.

## 3. Python runtime and language compatibility — mandatory baseline

This section is a non-optional repository-wide compatibility rule. It is not a suggestion or a per-module preference.

3.1 **Python 3.13 is the absolute minimum supported Python version.** The project MUST NOT support, target, advertise, test as supported, or introduce compatibility workarounds for Python versions below 3.13. Python 3.12 and every earlier release are outside the support policy.

3.2 **The project MUST support the latest stable CPython release in addition to Python 3.13.** “Latest stable” means the newest non-prerelease CPython feature release officially published by Python.org. This requirement is rolling: when a newer stable minor release becomes available, the project MUST evaluate it promptly, complete compatibility work, and add it to the supported matrix. The project MUST NOT remain permanently pinned to 3.13 or to any other former latest release.

3.3 The supported range MUST include each successive stable CPython feature series beginning with 3.13 while that series remains within the upstream security-support lifecycle. The matrix MUST include every such supported series, not merely the oldest and newest endpoints.
3.3.1 A CPython feature series that reaches official end-of-life MUST be removed from the supported matrix.
3.3.2 The minimum supported Python version MUST be raised when necessary to avoid requiring an end-of-life interpreter.
3.3.3 The minimum supported Python version MUST NOT be lowered below 3.13 under this policy.
3.3.4 Raising the minimum supported version or retiring an end-of-life interpreter MUST be handled through a documented policy maintenance change with compatibility, dependency, platform, migration and support-impact assessment.
3.3.5 A minimum-version increase or end-of-life retirement MUST preserve support for every still-supported CPython series and MUST NOT silently narrow the declared compatibility range.
3.3.6 The active minimum, supported series, upstream lifecycle state and last verification date MUST be published together.

3.4 The canonical project metadata field requires-python and all runtime/deployment metadata MUST declare a range consistent with this policy (for example, a lower bound of >=3.13 and an upper bound that does not exclude the current latest stable release). No package metadata, runtime guard, deployment manifest, developer guide, test configuration, or subproject may silently declare a lower minimum or narrower maximum that contradicts the master policy.

3.5 CI MUST run the complete applicable quality gate on every supported stable CPython feature series, including Python 3.13, 3.14, 3.15, and all later stable series as they are adopted. CI MUST include the oldest supported series and the latest stable series; testing only those two endpoints is insufficient when intermediate supported series exist. The matrix MUST be updated as part of each new CPython stable release adoption. A green result on one Python version does not prove compatibility with the full declared range.

3.6.1 New Python syntax MUST be compatible with the declared minimum of Python 3.13.
3.6.2 Standard-library APIs used by maintained code MUST be available on Python 3.13 unless isolated behind an approved compatibility boundary.
3.6.3 Typing features used by maintained code MUST be compatible with Python 3.13 unless isolated behind an approved compatibility boundary.
3.6.4 Dependencies MUST support the declared minimum of Python 3.13.
3.6.5 Features introduced after Python 3.13 MUST be isolated behind a deliberate compatibility boundary.
3.6.6 Any post-3.13 feature used behind a compatibility boundary MUST have project metadata and CI evidence proving supported behavior on every declared Python version.

3.7.1 Each newly published stable CPython release MUST trigger a tracked compatibility review.
3.7.2 The compatibility review MUST assess language and runtime changes.
3.7.3 The compatibility review MUST assess standard-library behavior.
3.7.4 The compatibility review MUST assess dependency wheels and dependency support.
3.7.5 The compatibility review MUST assess typing and development-tool compatibility.
3.7.6 The compatibility review MUST assess platform support.
3.7.7 The compatibility review MUST assess performance.
3.7.8 The compatibility review MUST assess regression risk.
3.7.9 The project MUST add a new stable release to CI and resolve identified incompatibilities before claiming support.
3.7.10 The latest stable CPython release MUST NOT be excluded indefinitely for convenience.

3.8 The project MUST document the exact supported interpreter matrix and the date it was last verified. A version MUST NOT be advertised as supported merely because the code appears syntactically compatible.

3.9 CPython is the required reference implementation. Supporting PyPy or another implementation requires an explicit policy amendment and independent CI evidence; it MUST NOT replace CPython coverage.

3.10.1 A component owner, contributor, branch or downstream project within this repository MUST NOT lower the Python 3.13 minimum through a local configuration.
3.10.2 A component owner, contributor, branch or downstream project within this repository MUST NOT omit a required supported CPython series or weaken the version matrix through a local configuration.
3.10.3 Any violation of this section MUST be treated as a policy violation and MUST block acceptance until resolved.

## 4. Formatting, layout, and naming

4.1.1 The project SHOULD use four spaces per indentation level.
4.1.2 Tabs MUST NOT be used for Python indentation.

4.2.1 **Non-normative cross-reference:** Ruff Formatter is the canonical formatter under Quality §1.1 (MT5HF-QUAL-050). This reference creates no separate formatter-selection criterion.
4.2.2 **Non-normative cross-reference:** Formatting checks are owned by Delivery §3.1.2 (MT5HF-DEL-044). This reference creates no separate formatting-automation criterion.
4.2.3 Reviewers SHOULD NOT spend review time on mechanically fixable formatting.

4.3 The default maximum line length MUST be 88 characters unless a repository-wide configuration explicitly selects another consistent limit. Long URLs, literals, and generated data MAY exceed the limit when wrapping would reduce clarity.

4.4 The project SHOULD follow PEP 8 naming conventions:
- `snake_case` for modules, packages, functions, methods, and variables.
- `PascalCase` for classes and exception types.
- `UPPER_SNAKE_CASE` for module-level constants.
- Leading underscore for non-public implementation details.
4.4.1 Names MUST communicate domain meaning; unexplained abbreviations are prohibited.

4.5.1 Imports MUST be grouped as standard library, third-party, and local application imports.
4.5.2 Ruff's import sorting MUST enforce a stable order.
4.5.3 **Non-normative cross-reference:** The wildcard-import prohibition and its maintained-application-code scope are defined solely in Quality §5.5 (MT5HF-QUAL-010).

4.6 **Non-normative cross-reference:** Import-time side-effect restrictions are defined solely in Architecture §6.5 (MT5HF-ARCH-007).

4.7.1 Maintained Python source files MUST use UTF-8 encoding.
4.7.2 Newline and end-of-file conventions MUST be consistent and automatically checked.

## 5. Type system and API contracts

5.1 **Non-normative summary:** The maintained-public-API parameter-annotation requirement is canonical at [MT5HF-QUAL-060 (Quality §3.8)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/b021d03c4604eb70d940c2327fd912dbdc2cc10b/docs/standards/QUALITY_AND_TYPING.md#L62); the return-annotation requirement is canonical at [MT5HF-QUAL-061 (Quality §3.9)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/b021d03c4604eb70d940c2327fd912dbdc2cc10b/docs/standards/QUALITY_AND_TYPING.md#L63); internal-code annotation guidance is canonical at [MT5HF-QUAL-127 (Master §5.1.3)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/b021d03c4604eb70d940c2327fd912dbdc2cc10b/docs/standards/PYTHON_CODING_STANDARD_MASTER.md#L137). This summary creates no additional requirement or acceptance criterion.
5.1.1 **Non-normative cross-reference:** Complete public API parameter annotations are defined solely in Quality §3.8 (MT5HF-QUAL-060). This reference creates no separate parameter-annotation criterion.
5.1.2 **Non-normative cross-reference:** Complete public API return annotations are defined solely in Quality §3.9 (MT5HF-QUAL-061). This reference creates no separate return-annotation criterion.
5.1.3 Internal code SHOULD be annotated wherever doing so improves correctness or reviewability.

5.2 **Non-normative cross-reference:** The canonical Mypy selection, strict configuration, maintained-source scope, Python target, import discovery, per-module exceptions and second-checker restriction are defined solely in Quality §§1.5 and 3.1–3.6 (MT5HF-QUAL-053–058, MT5HF-QUAL-126 and MT5HF-QUAL-131). CI execution against the complete maintained Python source inventory is defined solely in Delivery §3.1.3 (MT5HF-DEL-045). These references create no separate type-checker, configuration or CI-execution acceptance criterion.

5.3 **Non-normative summary:** The canonical controls for bounded `Any`, complete public API annotations, suppression scope, justification, review, removal conditions and approved file-wide/project-wide ignores are defined in Quality §2.15 and §§3.8–3.15 ([MT5HF-QUAL-133 (Quality §2.15)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L45), [MT5HF-QUAL-060 (Quality §3.8)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L62), [MT5HF-QUAL-061 (Quality §3.9)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L63), [MT5HF-QUAL-007 (Quality §3.10)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L65), [MT5HF-QUAL-120 (Quality §3.11)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L66), [MT5HF-QUAL-121 (Quality §3.12)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L67), [MT5HF-QUAL-122 (Quality §3.13)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L68), [MT5HF-QUAL-123 (Quality §3.14)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L69)). This summary creates no separate acceptance criterion. Supporting evidence and enforcement-gate controls are [MT5HF-QUAL-103 (Quality §8.4)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L149) and [MT5HF-QUAL-042 (Quality §7.10)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/21ad5f8ab3c7ddaf2d243bbda69d86372f9cbb49/docs/standards/QUALITY_AND_TYPING.md#L135), respectively; they do not add a separate suppression criterion.

5.4.1 The project SHOULD use the narrowest useful type.
5.4.2 **Non-normative cross-reference:** Specific guidance for dataclasses, `Protocol`, `TypedDict`, `Enum` and `Literal` is owned by Quality §§4.3–4.6 (MT5HF-QUAL-086–089). This reference creates no separate type-specific acceptance criterion.

5.5 Use `None` and optional types explicitly. Code MUST distinguish “missing”, “unknown”, “empty”, and “invalid” where those states have different meanings.

5.6 Values crossing process, plugin, file, network, GUI, or MT5 boundaries MUST be validated at the boundary. A type annotation alone is not runtime validation.

5.7 Public contracts MUST document meaningful preconditions, postconditions, failure modes, side effects, and cancellation/timeout behavior where applicable.

5.8 The project SHOULD avoid boolean parameters that obscure call intent. It SHOULD prefer named options, enums, or distinct operations when they make the API clearer.

## 6. Functions, classes, and design quality

6.1 **Non-normative cross-reference:** Function and method responsibility, abstraction level and decomposition constraints are defined solely in Architecture §§3.2.3 and 3.2.6 (MT5HF-ARCH-057 and MT5HF-ARCH-060).

6.2 **Non-normative cross-reference:** Class, service and adapter cohesion, lifecycle and public-contract requirements are defined in Architecture §3.2.4 (MT5HF-ARCH-058); the design recommendation concerning God objects, unbounded service classes and namespace-only classes is defined in §3.2.4.1 (MT5HF-ARCH-091).

6.3.1 Composition SHOULD be preferred over inheritance unless a genuine substitutable “is-a” relationship exists.
6.3.2 Every inheritance relationship MUST preserve behavioral substitutability.

6.4.1 The project SHOULD apply SOLID, DRY, KISS and YAGNI as design heuristics, not as excuses for excessive indirection.
6.4.2 **Non-normative cross-reference:** Removal of duplicated behavior that is genuinely the same and likely to change together is defined solely in Quality §6.6 (MT5HF-QUAL-098). This reference creates no separate duplication-removal acceptance criterion.

6.5.1 Side effects MUST be visible in the API or documentation.
6.5.2 Pure calculation logic SHOULD be separated from I/O and external system interaction when practical.

6.6.1 Mutable shared state MUST be minimized.
6.6.2 Immutable value objects SHOULD be preferred where appropriate; frozen dataclasses SHOULD be used when their semantics fit.
6.6.3 Immutability MUST NOT be simulated where the underlying data is inherently mutable.

6.7 Avoid hidden global state, service locators, import-time registration with side effects, and implicit dependencies. Dependencies SHOULD be passed explicitly.

6.8.1 Constants with domain significance MUST be named and centralized at the narrowest appropriate scope.
6.8.2 The project SHOULD NOT create a global constants module that becomes an unrelated dumping ground.

6.9 **Non-normative cross-reference:** Complexity review triggers and required review records are defined solely in Quality §6.9 (MT5HF-QUAL-129); automated complexity-threshold guidance is defined solely in Quality §6.9.1 (MT5HF-QUAL-130). These references create no separate complexity-review or threshold acceptance criterion.

6.10 **Non-normative engineering-foundation summary and thematic navigation index:** The project's engineering foundation is expressed through the nine themes below. The **primary anchors** are concise canonical entry points; **supporting anchors** identify selected cross-standard implementation or verification controls. These are curated navigation references, not an exhaustive enumeration of every related requirement. The canonical source clauses, complete scopes, acceptance criteria, verification obligations and evidence remain authoritative in their specialist standards and the Requirements Traceability Matrix. A thematic association in this summary does not create a new source relationship, dependency, requirement or acceptance criterion.

- **Module boundaries and ownership** — Primary: [ARCH-002](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L33); [ARCH-021](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L205). Supporting: [ARCH-008](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L134) (authoritative state ownership).
- **Dependency inversion and direction** — Primary: [ARCH-003](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L83); [ARCH-030](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L122).
- **Strict typing** — Primary: [QUAL-053](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L52). Supporting: [QUAL-054](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L55) (complete maintained-source scope); [DEL-045](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/DEPENDENCY_BUILD_RELEASE_CI.md#L62) (CI enforcement).
- **Deterministic behavior** — Primary: [QUAL-065](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L129). Supporting: [REL-020](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/RELIABILITY_CONCURRENCY_OBSERVABILITY.md#L35) (runtime time correctness); [TEST-065](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/TESTING_AND_VERIFICATION.md#L90) (time-dependent test control).
- **Validated inputs** — Primary: [ARCH-004](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L99); [QUAL-066](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L130). Supporting: [SEC-006](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/SECURITY_AND_SUPPLY_CHAIN.md#L21).
- **Explicit errors and side effects** — Primary: [ARCH-027](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L43); [ARCH-034](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L103); [QUAL-064](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L128); [QUAL-067](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L131).
- **Secure resource lifecycle** — Primary: [ARCH-012](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L148); [QUAL-068](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L132). Supporting: [REL-002](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/RELIABILITY_CONCURRENCY_OBSERVABILITY.md#L43) (runtime ownership and shutdown).
- **Reproducible tooling** — Primary: [QUAL-069](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L133). Supporting: [DEL-001](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/DEPENDENCY_BUILD_RELEASE_CI.md#L13) (canonical environment/dependency manager); [DEL-045](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/DEPENDENCY_BUILD_RELEASE_CI.md#L62) (reproducible CI type-check gate).
- **Tests tied to observable requirements** — Primary: [QUAL-070](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/QUALITY_AND_TYPING.md#L134). Supporting: [TEST-001](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/TESTING_AND_VERIFICATION.md#L13) (test-plan derivation); [TEST-044](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/7dae7b082917560557ce31e49c8984cb40c2d551/docs/standards/TESTING_AND_VERIFICATION.md#L19) (test-layer selection and regression tests).

New abstractions, speculative frameworks and duplicate infrastructure remain governed by Master §2.0.9 and Governance §§9.2.1 and 23.5. This thematic index creates no additional requirement or acceptance criterion.

## 7. Error handling and resource management

7.1.1 Expected failure modes MUST be represented deliberately.
7.1.2 Domain-specific exception types SHOULD be defined when callers need to distinguish failure categories or recovery actions.

7.2.1 The narrowest exception type that can be handled SHOULD be caught.
7.2.2 **Non-normative cross-reference:** The prohibition on bare `except:` handlers across maintained Python exception handlers is defined solely in Quality §5.2 (MT5HF-QUAL-044).
7.2.3 Catching `Exception` MUST occur only at a deliberate process, task or plugin boundary where the error is logged and converted into a controlled failure.

7.3 **Non-normative cross-reference:** The prohibition on swallowed exceptions is defined solely in Quality §5.3 (MT5HF-QUAL-009). The recommendation on preserving translated exception causes is defined in Quality §5.11 (MT5HF-QUAL-040).

7.4.1 Exceptions SHOULD NOT be used for ordinary branching when a normal return type expresses the outcome more clearly.

7.5 **Non-normative reliability cross-reference:** Bounded/observable retry, idempotency protection, and backoff/jitter are defined solely in Reliability §§2.5–2.7 (MT5HF-REL-005, REL-006 and REL-041). This reference creates no separate retry-policy acceptance criterion.

7.6.1 **Non-normative reliability cross-reference:** Explicit deadlines/timeouts for external or potentially blocking operations are defined solely in Reliability §2.1 (MT5HF-REL-004). This reference creates no separate timeout acceptance criterion.
7.6.2 **Non-normative reliability cross-reference:** Cooperative cancellation propagation through owned and nested work is defined solely in Reliability §2.3 (MT5HF-REL-039). This reference creates no separate cancellation-propagation acceptance criterion.

7.7 Files, sockets, locks, subprocesses, and other acquired resources MUST have deterministic cleanup. Prefer context managers and `try/finally` where appropriate.

7.8 Error messages MUST provide actionable context without exposing credentials, tokens, account secrets, or unnecessary personal data.

## 8. Concurrency and asynchronous programming

8.1.1 The implementation SHOULD choose synchronous code, threads, processes or asyncio based on measured workload and the actual behavior of dependencies.
8.1.2 The implementation SHOULD NOT introduce concurrency merely to appear modern.

8.2 **Non-normative reliability cross-reference:** Blocking I/O and CPU-heavy work are prohibited directly in event-loop code under Reliability §4.6 (MT5HF-REL-010). This reference creates no separate event-loop blocking acceptance criterion.

8.3.1 **Non-normative reliability cross-reference:** Ownership or synchronization models for shared mutable state are defined solely in Reliability §4.1 (MT5HF-REL-008). This reference creates no separate shared-state acceptance criterion.
8.3.2 **Non-normative reliability cross-reference:** Dedicated tests for applicable race conditions in critical flows are defined solely in Reliability §4.9.1 (MT5HF-REL-012). This reference creates no separate race-test acceptance criterion.
8.3.3 **Non-normative reliability cross-reference:** Dedicated tests for applicable deadlock behavior in critical flows are defined solely in Reliability §4.9.2 (MT5HF-REL-063). This reference creates no separate deadlock-test acceptance criterion.
8.3.4 **Non-normative reliability cross-reference:** Dedicated tests for applicable lost-update behavior in critical flows are defined solely in Reliability §4.9.3 (MT5HF-REL-064). This reference creates no separate lost-update-test acceptance criterion.
8.3.5 Unsafe cross-thread GUI calls MUST be considered and tested; applicable platform and thread-affinity constraints MUST be documented.

8.4 **Non-normative reliability cross-reference:** Minimal lock critical sections and documented lock ordering/ownership are defined solely in Reliability §§4.3–4.4 (MT5HF-REL-009 and REL-032). This reference creates no separate lock-scope or lock-ordering acceptance criterion.

8.5 **Non-normative reliability cross-reference:** Ownership, cancellation, shutdown, supervision and failure propagation for tasks, threads, processes and background work are defined solely in Reliability §§2.3–2.4, 3.1 and 3.3–3.7.3 (MT5HF-REL-002, REL-025, REL-027 and REL-039). This reference creates no separate lifecycle-ownership acceptance criterion.

8.6 **Non-normative reliability cross-reference:** Cross-thread and cross-process communication mechanisms are defined solely in Reliability §4.7 (MT5HF-REL-011). This reference creates no separate cross-model communication acceptance criterion.

8.7 Tests MUST not depend on execution order or timing luck. Concurrency-sensitive behavior MUST have dedicated tests.

## 9. Numeric, time, and market-data correctness

9.1 Binary floating-point MUST NOT be used where exact decimal or tick-level equality is required. For monetary/accounting values and exact price-step representation, use an explicitly selected decimal or integer-tick representation with documented conversion rules.

9.2 Floating-point values MAY be used for statistical, signal-processing, and numerical analysis when their precision limits are understood. Comparisons MUST use justified tolerances; arbitrary epsilon constants are prohibited.

9.3 Price, volume, point, tick size, tick value, and precision MUST retain their units and symbol-specific meaning. Do not compare or combine values with incompatible units.

9.4 **Non-normative cross-reference:** Timezone-aware timestamp boundaries and the UTC storage/interchange recommendation are defined solely in Performance §§6.1–6.2 (MT5HF-PERF-006 and MT5HF-PERF-020).

9.5 **Non-normative reliability/performance cross-reference:** Monotonic-clock use for runtime deadlines/timeouts is defined solely in Reliability §2.1.1 (MT5HF-REL-020); benchmark and performance-duration measurement is defined in Performance §6.3 (MT5HF-PERF-058). This reference creates no separate clock-source acceptance criterion.

9.6.1 **Non-normative cross-reference:** Market-data source provenance is defined solely in Performance §6.5.1 (MT5HF-PERF-027). This reference creates no separate provenance acceptance criterion.
9.6.2 **Non-normative cross-reference:** Market-data symbol identity is defined solely in Performance §6.5.2 (MT5HF-PERF-047). This reference creates no separate symbol-identity acceptance criterion.
9.6.3 **Non-normative cross-reference:** Market-data timeframe identity is defined solely in Performance §6.5.3 (MT5HF-PERF-062). This reference creates no separate timeframe acceptance criterion.
9.6.4 **Non-normative cross-reference:** Distinct event-time and receive-time fields are defined solely in Performance §6.4 (MT5HF-PERF-050). This reference creates no separate timestamp-provenance acceptance criterion.
9.6.5 **Non-normative cross-reference:** Market-data validity metadata is defined solely in Performance §6.5.9 (MT5HF-PERF-066). This reference creates no separate validity acceptance criterion.
9.6.6 **Non-normative cross-reference:** Missing/unavailable market-data handling is defined solely in Performance §5.9.1 (MT5HF-PERF-005). This reference creates no separate missing-data acceptance criterion.
9.6.7 **Non-normative cross-reference:** Stale market-data event detection or explicit contractual tolerance is defined solely in Performance §6.6.1 (MT5HF-PERF-028). This reference creates no separate stale-data acceptance criterion.
9.6.8 **Non-normative cross-reference:** Delayed market-data event detection or explicit contractual tolerance is defined solely in Performance §6.6.3 (MT5HF-PERF-052). This reference creates no separate delayed-data acceptance criterion.
9.6.9 **Non-normative cross-reference:** Out-of-order market-data event detection or explicit contractual tolerance is defined solely in Performance §6.6.4 (MT5HF-PERF-053). This reference creates no separate ordering acceptance criterion.

9.7 **Non-normative cross-reference:** Missing/unavailable data handling and prevention/testing of look-ahead bias are defined solely in Performance §§5.9.1 and 5.11 (MT5HF-PERF-005 and PERF-030). This reference creates no separate missing-data or historical-analysis acceptance criterion.

9.8.1 Numerical algorithms SHOULD include tests for meaningful boundary values and malformed inputs where relevant.
9.8.2 Numerical algorithms SHOULD include tests for precision behavior where relevant.
9.8.3 Numerical algorithms SHOULD include tests for overflow where relevant.
9.8.4 Numerical algorithms SHOULD include tests for NaN where relevant.
9.8.5 Numerical algorithms SHOULD include tests for infinity where relevant.

## 10. Security and safe coding

10.1 **Non-normative security cross-reference:** The requirement to treat files, configuration, IPC, plugin output, terminal data, user input and external responses as untrusted until validated is defined solely in Security §2.1 (MT5HF-SEC-037). This reference creates no separate trust-state acceptance criterion.

10.2.1 **Non-normative security cross-reference:** The repository-history secret prohibition, including tracked source, configuration and test material, is defined solely in Security §3.2 (MT5HF-SEC-051). This reference creates no separate source-control secret acceptance criterion.
10.2.2 **Non-normative security cross-reference:** Test material is included in the canonical repository secret prohibition in Security §3.2 (MT5HF-SEC-051); this reference creates no separate test-material secret acceptance criterion.
10.2.3 **Non-normative security cross-reference:** Secret and sensitive account/user-data log redaction is defined solely in Security §3.4 (MT5HF-SEC-018). This reference creates no separate log-secret acceptance criterion.
10.2.4 **Non-normative security cross-reference:** Ordinary-configuration secret prohibition and approved secret injection are defined solely in Security §§3.1.1–3.1.2 (MT5HF-SEC-071 and SEC-002). This reference creates no separate secret-storage or injection acceptance criterion.

10.3 **Non-normative cross-reference:** Prohibited unsafe code and command execution, including the reviewed-exception process, are defined solely in Security §4.1 (MT5HF-SEC-003).

10.4.1 Subprocesses SHOULD be invoked with argument arrays and `shell=False`.
10.4.2 Subprocess executable paths SHOULD be validated before invocation.
10.4.3 Subprocess arguments SHOULD be validated before invocation.

10.5 **Non-normative cross-reference:** Security §§4.5–4.8 define the canonical safe-parsing, executable-deserialization prohibition and explicit-schema controls (MT5HF-SEC-007, MT5HF-SEC-024, MT5HF-SEC-048 and MT5HF-SEC-049). This reference creates no separate deserialization or schema acceptance criterion.

10.6 **Non-normative cross-reference:** Canonical file-system path, permission, race, temporary-file, partial-write and atomic-replacement controls are defined solely in Security §§5.3–5.6 (MT5HF-SEC-025 through MT5HF-SEC-027).

10.7 **Non-normative security cross-reference:** Log redaction, access control and sensitivity-based retention are defined solely in Security §§3.4, 3.14.1 and 3.15.1 (MT5HF-SEC-018, SEC-033 and SEC-068). This reference creates no separate log-protection acceptance criterion.

10.8 **Non-normative security cross-reference:** Dependency vulnerability review, license compatibility and security-finding triage are defined solely in Security §§6.2, 6.3 and 6.8 (MT5HF-SEC-005, SEC-057 and SEC-012). This reference creates no separate dependency-security or finding-triage acceptance criterion.

10.9 **Non-normative security cross-reference:** Fail-closed behavior when authorization, identity, validation or required security context cannot be established is defined solely in Security §2.9 (MT5HF-SEC-016). This reference creates no separate fail-closed acceptance criterion.

## 11. Testing requirements

11.1 **Non-normative cross-reference:** Test automation, repeatability, observable assertions and failure-on-violation behavior are defined solely in Testing §§3.1, 3.2, 3.7 and 3.8 (MT5HF-TEST-046, TEST-047, TEST-002 and TEST-075). This reference creates no separate test-automation or assertion acceptance criterion.

11.2.1 Pytest SHOULD be used as the standard test runner for the maintained test suite.
11.2.2 **Non-normative cross-reference:** Fixture explicitness and understandability are mandatory under Testing §3.5. Implicit or opaque fixture behavior and broad global `autouse` fixtures SHOULD be avoided.

11.3 **Non-normative cross-reference:** The canonical risk-based test-layer selection and layer-specific strategy are defined solely in Testing §2.1 (MT5HF-TEST-044). This reference creates no separate test-layer selection criterion.

11.4 **Non-normative cross-reference:** Unit-test environment restrictions and isolated-boundary substitutes are defined solely in Testing §§5.2.1–5.2.4 and 5.3. The all-test prohibition on Live/Production account interaction is separately defined in Testing §5.8.6.1 (MT5HF-TEST-083).

11.5 **Non-normative cross-reference:** Real-terminal identification, opt-in, environment isolation, controlled-Windows execution, default-deny action allowlists and separately authorized destructive-action rules are defined solely in Testing §§5.8.2–5.9 (including MT5HF-TEST-012, MT5HF-TEST-073, MT5HF-TEST-081–082 and MT5HF-TEST-087).

11.6 **Non-normative cross-reference:** Positive/negative behavior, boundary-value coverage, invalid-input failures, timeout, cancellation, partial-completion, retry and recovery tests are defined solely in Testing §§4.1–4.2.5 and §6.4.2 (MT5HF-TEST-008, TEST-022, TEST-051 and TEST-053–057). This reference creates no separate test-case acceptance criterion.

11.7 **Non-normative cross-reference:** Deterministic test outcomes, controlled clocks/randomness/environment/external responses/concurrency and non-sleep synchronization are defined solely in Testing §§5.1, 5.4.1–5.4.5 and 5.5–5.6 (MT5HF-TEST-003, TEST-010 and TEST-065–070). This reference creates no separate determinism or synchronization acceptance criterion.

11.8.1 **Non-normative cross-reference:** The interpretation of executable-line and branch coverage as execution evidence, not proof of correctness, is defined solely in Testing §6.1.9 (MT5HF-TEST-036). This reference creates no separate coverage-interpretation criterion.
11.8.2 CI MUST publish coverage results.
11.8.3 **Non-normative cross-reference:** The mandatory executable-line and branch-coverage thresholds and their measurement scope are defined solely in Testing §§6.1.1.1–6.1.4 (MT5HF-TEST-005, MT5HF-TEST-078 and related coverage controls).
11.8.4 **Non-normative cross-reference:** Risk-based test selection and test depth do not reduce mandatory coverage thresholds under Testing §6.1.10 (MT5HF-TEST-076). This reference creates no separate coverage-threshold criterion.
11.8.5 **Non-normative cross-reference:** Coverage anti-gaming, including the prohibition on meaningless assertions, is defined solely in Testing §6.1.8 (MT5HF-TEST-035). This reference creates no separate anti-gaming criterion.
11.8.6 **Non-normative cross-reference:** Coverage-exclusion enumeration, justification, review and anti-gaming controls are defined solely in Testing §§6.1.5 and 6.1.8 (MT5HF-TEST-032 and TEST-035). This reference creates no separate exclusion or anti-gaming criterion.

11.9.1 **Non-normative cross-reference:** Test-name semantics and the required communication of behavior/condition are defined solely in Testing §3.4 (MT5HF-TEST-049). This reference creates no separate test-naming criterion.
11.9.2 **Non-normative cross-reference:** Tests' use of implementation details, internal invariants and interaction assertions is governed solely by Testing §3.3 (MT5HF-TEST-048). This reference creates no separate implementation-detail test criterion.

## 12. Documentation and comments

12.1.1 Public modules, classes and functions MUST have useful docstrings.
12.1.2 **Non-normative cross-reference:** PEP 257 conformance and the single consistently applied docstring convention are defined solely in Quality §4.10 (MT5HF-QUAL-128). This reference creates no separate docstring-formatting criterion.

12.2.1 Public API docstrings SHOULD explain the purpose of the documented API.
12.2.2 Public API docstrings SHOULD explain the relevant contract.
12.2.3 Public API docstrings SHOULD explain important parameters.
12.2.4 Public API docstrings SHOULD explain return values.
12.2.5 Public API docstrings SHOULD explain raised exceptions.
12.2.6 Public API docstrings SHOULD explain side effects.
12.2.7 Public API docstrings SHOULD explain concurrency guarantees where relevant.

12.3.1 Comments MUST explain intent, constraints or non-obvious reasoning.
12.3.2 Comments that merely restate the code SHOULD be removed when they add no explanatory value.

12.4.1 Every TODO/FIXME comment MUST include a tracking issue or an accountable owner.
12.4.2 Every TODO/FIXME comment MUST include a clear removal condition; untracked permanent TODOs are prohibited.

12.5.1 Documentation examples MUST be executable or clearly labeled as illustrative.
12.5.2 Documentation MUST be updated with behavior and API changes.

## 13. Dependencies, packaging, and reproducibility

13.1 The project SHOULD use `pyproject.toml` as the canonical project/tool configuration where the relevant tool supports it.

13.2.1 The project MUST use uv for environment and dependency management unless an approved repository decision selects another tool.
13.2.2 **Non-normative cross-reference:** The committed dependency-lockfile requirement is defined solely in Delivery §1.3 (MT5HF-DEL-012). This reference creates no separate lockfile-commit acceptance criterion.
13.2.3 **Non-normative cross-reference:** The shared dependency-resolution policy and frozen installation requirements for CI/developer workflows are defined solely in Delivery §1.5 (MT5HF-DEL-014). This reference creates no separate dependency-resolution acceptance criterion.

13.3.1 **Non-normative cross-reference:** The purpose and material-alternatives record for every dependency change, including runtime dependencies, is defined solely in Delivery §1.6 (MT5HF-DEL-015). This reference creates no separate dependency-justification acceptance criterion.
13.3.2 The project SHOULD prefer the standard library when it is sufficient and maintainable.
13.3.3 **Non-normative cross-reference:** Separation of runtime, development, test and build dependency groups is defined solely in Delivery §1.4 (MT5HF-DEL-013). This reference creates no separate dependency-group acceptance criterion.

13.4.1 Dependency versions MUST be constrained through project metadata.
13.4.2 **Non-normative cross-reference:** Lockfile commitment and frozen/reproducible installation from that lockfile are defined solely in Delivery §§1.3 and 1.5 (MT5HF-DEL-012 and DEL-014). This reference creates no separate lockfile-use acceptance criterion.
13.4.3 **Non-normative cross-reference:** Dependency-change review and affected-integration test evidence are defined solely in Delivery §§1.7.1–1.7.2 (MT5HF-DEL-016 and DEL-061). This reference creates no separate dependency-review or integration-test acceptance criterion.

13.5 **Non-normative cross-reference:** Stable package-relative imports and independence from the current working directory or developer-specific absolute paths are defined solely in Delivery §§4.5.1–4.5.2 (MT5HF-DEL-008 and DEL-052). This reference creates no separate import/path-independence acceptance criterion.

13.6 Installation, test, lint, type-check, and build commands MUST be documented and reproducible from a clean environment.

13.7.1 **Non-normative security cross-reference:** License compatibility and obligations are defined solely in Security §6.3 (MT5HF-SEC-057). This reference creates no separate license-review acceptance criterion.
13.7.2 **Non-normative cross-reference:** Dependency maintenance health is part of the canonical dependency-change review in Delivery §1.7.1 (MT5HF-DEL-016). This reference creates no separate maintenance-review acceptance criterion.
13.7.3 **Non-normative cross-reference:** Explicit approval for abandoned, unmaintained or high-risk dependencies is defined solely in Delivery §1.10 (MT5HF-DEL-053). This reference creates no separate dependency-approval acceptance criterion.

## 14. Required automated quality toolchain

14.1 The following toolchain is the repository baseline. Exact versions MUST be pinned or locked and updated through review.
14.2 A tool MUST NOT be treated as proof of overall quality. Tool configuration, enabled rules, ignored paths, suppressions and exclusions MUST be reviewed.

| Concern | Required/selected tool | Policy |
|---|---|---|
| Formatting | Ruff Formatter | Canonical formatter; CI check |
| Lint and import rules | Ruff | CI blocking; explicit rule families E, W, F, I, B, C4, UP, ARG, SIM, TCH, S, RUF; suppressions require rationale |
| Static typing | Mypy strict (`strict = true`) | Canonical checker; CI blocking; narrow justified suppressions only |
| Tests | pytest | Standard test runner |
| Property testing | Hypothesis | Use for suitable invariants and input spaces |
| Coverage | coverage.py / pytest-cov | Branch analysis; 100.0% executable-line and branch gates; complete source inventory |
| Security lint | Bandit | Scan maintained Python code; triage findings |
| Dependency audit | pip-audit | Audit resolved dependencies in CI |
| Environment/lock | uv | Reproducible dependency management |
| Commit hooks | pre-commit | Run agreed fast checks locally |


## 15. Continuous integration quality gates

15.1 Every pull request that changes Python code MUST pass the formatting check, as applicable.
15.2 Every pull request that changes Python code MUST pass Ruff lint and import checks, as applicable.
15.3 Every pull request that changes Python code MUST pass strict static type checking, as applicable.
15.4 Every pull request that changes Python code MUST pass unit and relevant integration/contract tests, as applicable.
15.5 Every pull request that changes Python code MUST pass the exact-commit coverage report proving 100.0% executable-line and 100.0% branch coverage across the complete in-scope production source inventory, as applicable.
15.6 Every pull request that changes Python code MUST pass dependency and security scans, as applicable.
15.7 Every pull request that changes Python code MUST pass build/package validation, as applicable.
15.8 Every pull request that changes Python code MUST pass supported Python-version and OS matrix checks, as applicable.
15.9 **Non-normative cross-reference:** The failed-mandatory-check merge/acceptance gate is defined solely in Governance §6.3.2 (MT5HF-GOV-121). This reference creates no separate failed-check acceptance criterion.
15.10 **Non-normative cross-reference:** The exact scope, justification, visibility and review record for permitted non-mandatory CI skips, allowed failures and path exclusions are defined solely in Delivery §3.2.1 (MT5HF-DEL-025). This reference creates no separate CI-skip acceptance criterion.
15.11 Green CI is valid evidence only for the exact commit and configuration tested.

## 16. Code review standard

16.1 Reviewers MUST evaluate correctness.
16.2 Reviewers MUST evaluate readability.
16.3 Reviewers MUST evaluate API compatibility.
16.4 Reviewers MUST evaluate error handling.
16.5 Reviewers MUST evaluate security.
16.6 Reviewers MUST evaluate concurrency.
16.7 Reviewers MUST evaluate data integrity.
16.8 Reviewers MUST evaluate test quality.
16.9 Reviewers MUST evaluate operational side effects.
16.10 Approval MUST NOT be based solely on passing tests or formatting.

16.11 Reviewers SHOULD use the following checklist to assess applicable changes:
- Is the behavior correct for normal, boundary, and failure cases?
- Is each function and class cohesive?
- Are types and runtime validation adequate?
- Are side effects and dependencies explicit?
- Can an operation be repeated safely?
- Are timeout, cancellation, and cleanup correct?
- Are time, units, precision, and data provenance preserved?
- Are tests meaningful and deterministic?
- Does the change introduce unnecessary complexity or dependency?
- Is documentation consistent with the implementation?


## 17. Prohibited practices

17.0 Unless an approved, documented exception exists under §18, the following practices are prohibited.
17.1 Committing secrets, credentials, private keys or real account data is prohibited.
17.2 **Non-normative cross-reference:** See Quality §5.2 (MT5HF-QUAL-044). This summary creates no independent prohibition or acceptance criterion.
17.3 **Non-normative cross-reference:** See Quality §5.3 (MT5HF-QUAL-009). This summary creates no independent prohibition or acceptance criterion.
17.4 Unbounded retries are prohibited.
17.5 **Non-normative cross-reference:** The bounded-`Any` requirement is defined solely in Quality §3.10 (MT5HF-QUAL-007). This reference creates no independent prohibition or acceptance criterion.
17.6 **Non-normative cross-reference:** Type-check and lint suppression controls are defined solely in Quality §§3.11–3.14 (MT5HF-QUAL-120–123). This reference creates no independent prohibition or acceptance criterion.
17.7 Disabled checks are prohibited.
17.8 **Non-normative cross-reference:** See Quality §5.5 (MT5HF-QUAL-010). This summary creates no independent prohibition or acceptance criterion.
17.9 **Non-normative cross-reference:** The mutable-collection-default prohibition is defined solely in Quality §5.1 (MT5HF-QUAL-004). This reference creates no independent prohibition or acceptance criterion.
17.10 **Non-normative cross-reference:** See Security §4.1 (MT5HF-SEC-003). This summary creates no independent prohibition or acceptance criterion.
17.11 **Non-normative cross-reference:** The executable-deserialization prohibition is defined in Security §4.7.1 (MT5HF-SEC-024); explicit-schema controls are separately defined in Security §4.8 (MT5HF-SEC-049) and the YAML-specific schema control in §4.6 (MT5HF-SEC-048).
17.12 **Non-normative cross-reference:** See Security §§5.3–5.4 (MT5HF-SEC-025). This summary creates no independent prohibition or acceptance criterion.
17.13 **Non-normative cross-reference:** See Architecture §6.5 (MT5HF-ARCH-007). This summary creates no independent prohibition or acceptance criterion.
17.14 **Non-normative cross-reference:** The unbounded-recursion prohibition is defined solely in Quality §5.8 (MT5HF-QUAL-013). This reference creates no independent prohibition or acceptance criterion.
17.15 **Non-normative cross-reference:** See Performance §6.1 (MT5HF-PERF-006). This summary creates no independent prohibition or acceptance criterion.
17.16 Exact financial or tick comparisons based on binary floating-point equality are prohibited.
17.17 **Non-normative cross-reference:** The prohibition on every test interacting with a Live/Production account, including read-only interaction, is defined solely in Testing §5.8.6.1 (MT5HF-TEST-083). Credential isolation is a separate Security control in §3.10.2 (MT5HF-SEC-070).
17.18 Tests MUST NOT perform uncontrolled real-world actions.
17.19 **Non-normative cross-reference:** Skipped/quarantined test controls are owned by Testing §8.7 (MT5HF-TEST-016); security-finding suppression is owned by Security §6.9 (MT5HF-SEC-058); and CI skip/allowed-failure/path-exclusion controls are owned by Delivery §3.2.2 (MT5HF-DEL-060). This reference creates no separate suppression or green-pipeline acceptance criterion.
17.20 Large unrelated refactors MUST NOT be bundled with a behavior change without a clear, documented reason.

17.21 **Non-normative reliability cross-reference:** Blocking I/O and CPU-heavy work are prohibited directly in event-loop code under Reliability §4.6 (MT5HF-REL-010). This reference creates no separate prohibition or acceptance criterion.
17.22 **Non-normative reliability cross-reference:** Background-work supervision and explicit lifecycle management are defined solely in Reliability §§3.7.1 and 3.7.3 (MT5HF-REL-027). This reference creates no separate prohibition or acceptance criterion.

## 18. Exceptions and waivers

18.1 **Non-normative process cross-reference:** The canonical waiver/deviation record, approval and scope/expiry fields are defined in Governance §§5.1, 5.2 and 5.4 (MT5HF-GOV-006, GOV-052 and GOV-054). This reference creates no separate waiver-record requirement.

18.2 **Non-normative process cross-reference:** Waiver scope and time-bounding are governed solely by Governance §5.4 (MT5HF-GOV-054). This reference creates no separate waiver-scope criterion.

## 19. Adoption and compliance

19.1 This document is the parent policy. Domain-specific coding guides MAY define stricter conventions for numerical analysis, GUI interaction, MT5 adapters, persistence, or other areas.

19.2 Each new Python component MUST identify the applicable rules, tests, and any approved deviations in its implementation/review evidence.

19.3.1 Existing code MUST be brought into compliance incrementally.

19.3.2 The project SHOULD NOT perform a repository-wide mechanical rewrite solely to claim compliance.
19.3.3 Compliance remediation SHOULD prioritize code that is already being changed.
19.3.4 Compliance remediation SHOULD prioritize security-sensitive paths.
19.3.5 Compliance remediation SHOULD prioritize public APIs.
19.3.6 Compliance remediation SHOULD prioritize high-risk components.

19.4 The project MUST maintain automated configuration that enforces the applicable rules. A written standard without enforceable checks and review evidence is not sufficient.

19.5 This standard MUST be reviewed when the supported Python baseline, toolchain, security posture, or project requirements materially change.

## 20. Normative references

Use the current applicable editions and official guidance:

- Python Enhancement Proposals: PEP 8 (Style Guide), PEP 257 (Docstrings), PEP 484 (Type Hints), PEP 526 (Variable Annotations), PEP 544 (Protocols), PEP 561 (Typing Support), PEP 585 (Built-in Generics), PEP 604 (Union Syntax), and PEP 695 (Type Parameter Syntax).
- Python official documentation: language reference, standard library, typing, asyncio, and packaging guidance.
- pytest documentation.
- Ruff documentation.
- Mypy documentation.
- Hypothesis documentation.
- Bandit and pip-audit documentation.
- OWASP Secure Coding Practices guidance.

This list is a reference set, not a claim that every PEP or tool is mandatory in every file. Applicability is determined by the project's declared Python baseline and the relevant code.

---

## Appendix A — Minimum per-change checklist

A Python change is ready for review only when the author can answer “yes” to all applicable items:

- [ ] The change solves a stated requirement and stays within its scope.
- [ ] Names, formatting, imports, and structure comply with this policy.
- [ ] Public APIs have accurate type annotations and useful docstrings.
- [ ] External and untrusted inputs are validated.
- [ ] Errors are handled explicitly; no failures are silently swallowed.
- [ ] Resources and background work have deterministic lifecycle handling.
- [ ] Timezones, units, numeric precision, and data provenance are correct where relevant.
- [ ] Security and sensitive-data implications have been considered.
- [ ] Unit and boundary tests cover the behavior and important failure modes.
- [ ] No live MT5 account or uncontrolled external action is required by ordinary unit tests.
- [ ] Lint, format, type checks, tests, and applicable scans pass on the exact change.
- [ ] Documentation and examples are updated.
- [ ] Any deviation has an approved, traceable, time-bounded waiver.

## Appendix B — Compliance status vocabulary

**Non-normative summary:** The canonical compliance-status vocabulary and status-assignment rules are defined in [MT5HF-GOV-038 (Governance §3.5)](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/main/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L59). This appendix is a navigation summary only and creates no separate status definition or acceptance criterion.

- **Compliant:** Evidence shows the applicable requirement is met.
- **Non-compliant:** Evidence shows the requirement is violated.
- **Not assessed:** No adequate review or execution evidence exists.
- **Not applicable:** The rule does not apply, with a recorded rationale.
- **Waived:** A valid approved exception exists and has not expired.

B.1 **Non-normative cross-reference:** Missing or unverified implementation/evidence is assigned `Not assessed` under Governance §3.5 (MT5HF-GOV-038). This reference creates no separate status-assignment criterion.

## 21. Policy lock, authority, and change control

21.1 This master standard is the **mandatory, authoritative, repository-wide Python coding policy**. Compliance is a condition of accepting, merging, releasing, or maintaining Python code in this repository. It is not optional guidance.

21.2 This policy is **locked against informal replacement, silent weakening, local override, or circumvention**. No individual file, module, package, branch, pull request, team convention, tool configuration, or contributor instruction may supersede or reduce its requirements.

21.3.1 **Non-normative process cross-reference:** The required content and review record for a policy amendment are defined solely in Governance §4.3 (MT5HF-GOV-049). This reference creates no separate policy-amendment record criterion.
21.3.2 **Non-normative process cross-reference:** Approval before acceptance and continued authority of the previously accepted policy are defined solely in Governance §4.4 (MT5HF-GOV-050). This reference creates no separate policy-approval criterion.

21.4.1 No amendment may lower the Python minimum below 3.13.
21.4.2 No amendment may remove the obligation to evaluate and adopt the latest stable CPython release.
21.4.3 Raising the minimum or retiring an end-of-life interpreter is permitted—and required when needed to maintain upstream security support—only through a documented policy maintenance change with compatibility, dependency, platform, migration and support-impact assessment.
21.4.4 Any such change MUST preserve support for every still-supported CPython series in the declared range and MUST NOT silently narrow compatibility.

21.5 A replacement document MUST NOT be substituted by overwriting history or deleting this policy without an approved successor, a traceable change record, and explicit policy-owner approval. The prior version and its approval/change history MUST remain auditable.

21.6 Repository enforcement SHOULD use GitHub rulesets or branch protection, required pull-request review, required status checks, and restricted bypass permissions. These controls MUST be verified in repository settings; a statement in this document alone does not technically prevent an authorized GitHub administrator from editing repository content.

21.7 Any discovered violation of this policy MUST be recorded as non-compliance. It MUST block acceptance of the affected change until corrected or until a narrowly scoped, time-limited exception is formally approved under Section 18. Exceptions MUST NOT be used to waive the Python 3.13 minimum or latest-stable support obligation.



## 22. Specialist standards and architecture hierarchy

22.1 This master policy establishes mandatory outcomes and authority. The following specialist standards define implementation-level requirements and are normative extensions of this policy:

| Standard | Scope | Required evidence |
|---|---|---|
| [Architecture and Boundaries](ARCHITECTURE_AND_BOUNDARIES.md) | Module ownership, dependency direction, layering, interfaces, cycles, architecture decisions | Ownership register, dependency graph, architecture tests |
| [Quality and Typing](QUALITY_AND_TYPING.md) | Ruff, Mypy strict, typing discipline, maintainability, prohibited patterns | Versioned tool configuration and CI reports |
| [Testing and Verification](TESTING_AND_VERIFICATION.md) | Test strategy, test quality, mutation, property, contract, integration and E2E | Test matrix, reports, mutation evidence for critical logic |
| [Security and Supply Chain](SECURITY_AND_SUPPLY_CHAIN.md) | Threat modeling, secrets, input validation, dependencies, serialization and secure defaults | Threat model, scan reports, SBOM, remediation records |
| [Reliability, Concurrency and Observability](RELIABILITY_CONCURRENCY_OBSERVABILITY.md) | Timeouts, cancellation, retry, lifecycle, structured logs, metrics and traces | Failure-mode tests, lifecycle evidence, telemetry checks |
| [Performance and Numerical Correctness](PERFORMANCE_AND_NUMERICAL_CORRECTNESS.md) | Benchmarks, profiling, memory, precision, time and market-data integrity | Reproducible benchmark baselines and numerical tests |
| [Dependency, Build, Release and CI](DEPENDENCY_BUILD_RELEASE_CI.md) | uv, reproducible builds, supported Python matrix, CI gates, artifact and release integrity | Lockfile, CI runs, build attestations and release records |
| [Governance and Compliance Evidence](ENGINEERING_GOVERNANCE_AND_EVIDENCE.md) | Requirement traceability, waivers, change control, evidence and enforcement | Compliance matrix, approvals, audit trail and verified repository settings |
| [Requirements Traceability Matrix](REQUIREMENTS_TRACEABILITY.md) | Stable requirement IDs, acceptance criteria, enforcement classification and evidence status | Requirement register with exact commit/run references |

22.2 These documents MUST be read together. This master policy prevails only for Python-coding requirements and repository-wide principles explicitly within its scope. The designated specialist standard remains the canonical authority for detailed requirements in its domain. A true conflict MUST be recorded and resolved through Governance before implementation; neither document may silently override or weaken the other. A specialist standard MAY add stricter domain controls.

22.3 Each standard MUST define scope, normative requirements, prohibited states, acceptance criteria, verification method, evidence artifact, owner, and change history. A document that merely lists tool names or aspirational principles is not a complete standard.

22.4 Cross-document references MUST use stable document IDs and versioned links. The standards index and every referenced path MUST be checked in CI or an equivalent repository validation step.

22.5 Each detailed requirement and responsibility MUST have one canonical owner. Other documents MUST reference that owner rather than duplicate normative text or define competing acceptance criteria.

## 23. Single ownership and non-overlapping requirements

23.1 Every architectural component, module, package, business rule, authoritative state, interface contract, policy requirement, and normative document MUST have one clearly identified canonical owner. Shared ownership without a defined decision authority is prohibited.

23.2.1 **Non-normative architecture cross-reference:** Single authoritative ownership for each business capability, rule, lifecycle, transformation and decision is defined solely in Architecture §11.1 (MT5HF-ARCH-021). This reference creates no separate duplicate-source-of-truth acceptance criterion.
23.2.2 **Non-normative architecture cross-reference:** Single authoritative ownership of common behavior is defined solely in Architecture §11.1 (MT5HF-ARCH-021). This reference creates no separate common-behavior ownership acceptance criterion.
23.2.3 **Non-normative architecture cross-reference:** Common behavior's output schema/invariants and its published cross-component contract are defined solely in Architecture §§5.2 and 11.2.2 (MT5HF-ARCH-033 and ARCH-045). This reference creates no separate common-contract acceptance criterion.
23.2.4 **Non-normative architecture cross-reference:** Consumer dependence on the owning component's published contract, without copying or reimplementing the same rule, is defined solely in Architecture §11.2.2 (MT5HF-ARCH-045). This reference creates no separate consumer-dependency acceptance criterion.

23.3.1 Each detailed normative requirement MUST have one canonical source clause.
23.3.1.1 Each detailed normative requirement MUST have one stable requirement ID.

23.3.2 Other documents MAY reference a canonical requirement.
23.3.2.1 Other documents MUST NOT independently restate a canonical requirement with a second acceptance criterion.
23.3.2.2 Other documents MUST NOT introduce an alternate threshold for a canonical requirement.
23.3.2.3 Other documents MUST NOT introduce a conflicting interpretation of a canonical requirement.

23.3.3 If repetition is unavoidable for readability, the repeated text MUST be explicitly marked as a non-normative summary.
23.3.3.1 Every non-normative summary MUST identify the stable requirement ID of the canonical requirement.
23.3.3.2 Every non-normative summary MUST link directly to the canonical source clause.

23.4 The master policy owns Python-coding policy and the repository-wide engineering principles expressly stated in it. Each specialist standard owns detailed normative requirements and acceptance criteria within its declared domain. The Governance standard owns role definitions, policy lifecycle, approvals, waivers, ownership-map maintenance, overlap review, and conflict-resolution process. The Requirements Traceability Matrix is the sole canonical register for requirement IDs, source-clause mapping, enforcement classification, compliance status, and evidence references.

23.5 **Non-normative process cross-reference:** The canonical repository-search and duplicate-proposal review process is defined in Governance §9.2 (MT5HF-GOV-019 and related controls).

23.6 **Non-normative process cross-reference:** The canonical same-change update and direct/transitive overlap-review process is defined in Governance §§9.4 and 9.6 (MT5HF-GOV-021, MT5HF-GOV-023, MT5HF-GOV-112 and MT5HF-GOV-114).

23.7 **Non-normative process cross-reference:** Canonical-owner selection, consumer/evidence migration, deprecation and duplicate-resolution acceptance are governed by Governance §9.5 (MT5HF-GOV-022, MT5HF-GOV-072–074 and MT5HF-GOV-113).

## 24. Acceptance model: requirement, enforcement, evidence

24.1 Every MUST requirement in the master or a normative specialist standard MUST map to:
- A stable requirement identifier.
- One or more implementation controls or review controls.
- A deterministic acceptance criterion.
- An evidence source (CI job, test report, configuration, review record, or audit artifact).
- An accountable owner.

24.2 A requirement without a technical enforcement mechanism MUST be explicitly classified as `Review-enforced` or `Evidence-only`. It MUST NOT be represented as automatically enforced.

24.3 **Non-normative cross-reference:** The rule that a configured but unexecuted control is not passing, and the exact-commit/evidence limits of CI results, are defined solely in Governance §7.2 (MT5HF-GOV-004). This reference creates no separate CI-evidence acceptance criterion.

24.4 **Non-normative cross-reference:** Compliance-status vocabulary and the Not assessed treatment of missing or unverified evidence are defined solely in Governance §3.5 (MT5HF-GOV-038). This reference creates no separate status vocabulary or evidence-status acceptance criterion.

24.5 **Non-normative cross-reference:** The canonical traceability-register field set, critical-gap reporting and atomic-requirement decomposition are defined in Governance §§3.1, 3.2 and 3.4 (MT5HF-GOV-001, MT5HF-GOV-047 and MT5HF-GOV-017) and recorded in the Requirements Traceability Matrix. This reference creates no separate register, gap-reporting or atomic-decomposition acceptance criterion.

24.6 **Non-normative process cross-reference:** The controlled lifecycle, stage-entry/exit criteria, dependent-stage blocking, owner notification and corrective-warning/closure process are defined in Governance §§11.1–11.6, 11.8.2 and 11.9.2 (MT5HF-GOV-005, GOV-075, GOV-011–013, GOV-015 and GOV-078). This reference creates no separate lifecycle or escalation acceptance criterion.
