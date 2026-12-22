# MT5-HUMAN-FOUNDATION

## Engineering standards

- [Python Coding Standard — Master Policy](docs/standards/PYTHON_CODING_STANDARD_MASTER.md)
- [Architecture and Boundaries](docs/standards/ARCHITECTURE_AND_BOUNDARIES.md)
- [Quality and Typing](docs/standards/QUALITY_AND_TYPING.md)
- [Testing and Verification](docs/standards/TESTING_AND_VERIFICATION.md)
- [Security and Supply Chain](docs/standards/SECURITY_AND_SUPPLY_CHAIN.md)
- [Reliability, Concurrency and Observability](docs/standards/RELIABILITY_CONCURRENCY_OBSERVABILITY.md)
- [Performance and Numerical Correctness](docs/standards/PERFORMANCE_AND_NUMERICAL_CORRECTNESS.md)
- [Dependency, Build, Release and CI](docs/standards/DEPENDENCY_BUILD_RELEASE_CI.md)
- [Governance and Compliance Evidence](docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md)
- [Requirements Traceability Matrix](docs/standards/REQUIREMENTS_TRACEABILITY.md)

## Controlled execution\n\n- [Controlled Execution Backlog](docs/EXECUTION_BACKLOG.md) — the single ordered remediation queue, WIP limit, dependencies and stage-gated exit evidence.\n\n## Authority and non-overlap

The Master Policy is authoritative for Python coding, repository-wide principles and precedence. Each specialist standard is the sole canonical source for detailed technical requirements and acceptance criteria in its declared domain; it MUST NOT weaken an applicable Master Policy requirement. Governance owns roles, approvals, waivers, ownership-map maintenance and conflict resolution. The Requirements Traceability Matrix is the sole canonical register for requirement IDs, source clauses, applicability, accountable requirement owners, normative classes, enforcement classes, statuses and evidence. Every detailed requirement and responsibility MUST have exactly one canonical owner. Other documents MUST reference that owner and MUST NOT create duplicate rules, state, or acceptance criteria. Normative terms have one meaning across all standards; unmodalized imperatives are drafting defects interpreted as SHOULD unless their canonical requirement ID establishes a mandatory control.

The existence of a standard defines policy, not proof of implementation. Automated enforcement, runtime behavior, CI execution, and GitHub repository protections require separate evidence.
