# Security and Software Supply Chain Standard

**Document ID:** MT5HF-STD-SEC-001  
**Version:** 1.0.4  
**Status:** Revision updated for alignment with Master Policy v1.3.5; owner approval of this revision pending; implementation compliance not assessed.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain; subordinate only to applicable Master Policy requirements and MUST NOT weaken them. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; any delegated domain owner MUST be explicitly recorded in the Governance ownership map.  
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative language:** MUST / MUST NOT are mandatory; SHOULD / SHOULD NOT are recommendations requiring a documented reason to deviate; MAY is optional. Unmodalized imperatives are interpreted as SHOULD unless the canonical requirement ID establishes a mandatory control.

## 1. Security model

Security MUST be designed into requirements, architecture, implementation, testing, deployment and operations. Each externally reachable or privileged boundary MUST have an identified threat model proportionate to its risk. Threat models MUST identify assets, trust boundaries, actors, attack paths, mitigations, residual risks and owners.

## 2. Secure defaults and trust boundaries

The project MUST treat user input, files, environment values, IPC, plugin responses, terminal data, network payloads and persisted records as untrusted. Validate structure, type, size, encoding, range, identity and authorization at the boundary. Validation MUST be context-specific and MUST NOT be mistaken for output encoding, authorization or safe query construction.

Default to deny, least privilege, explicit allowlists, minimal permissions, bounded resource consumption and fail-closed behavior for security-sensitive operations.

## 3. Secrets and sensitive data

Secrets MUST be injected through an approved secret-management mechanism. They MUST NOT appear in source, committed test fixtures, logs, screenshots, crash reports, documentation or build artifacts. Secret rotation, access scope and revocation MUST be defined for deployed systems. Synthetic test credentials MUST be used in tests.

Sensitive data MUST be classified, minimized, redacted, access-controlled and retained only as long as justified. Evidence artifacts MUST be checked for accidental account IDs, tokens, personal data and proprietary payloads before publication.

## 4. Dangerous execution and deserialization

Maintained application code MUST NOT use `eval`, `exec`, `os.system`, or `shell=True`. Subprocess invocation MUST use a fixed executable and argument array with `shell=False`; user-controlled arguments require strict validation and allowlisting. Any exceptional requirement needs a security-reviewed waiver before implementation.

Untrusted YAML MUST use safe parsing such as `yaml.safe_load` and schema validation. Untrusted pickle, marshal, unsafe object hooks and equivalent executable deserialization are prohibited. Prefer explicit data formats and validated schemas.

Use `secrets`, not `random`, for cryptographic tokens, authentication material, security challenges or unpredictable security identifiers.

## 5. Injection and path safety

5.1 SQL access MUST use parameterized queries and safe query APIs.

5.2 SQL MUST NOT be constructed through string formatting or concatenation.

5.3 File operations MUST prevent path traversal and symlink escapes.

5.4 File operations MUST validate canonical paths against the authorized root at the point of use; string-prefix checks MUST NOT be used as the authorization test.

5.5 File operations MUST defend against race conditions and unsafe temporary files.

5.6 File writes MUST prevent unintended overwrite and partial-write corruption; atomic replacement MUST be used where integrity requires it.

5.7 HTML, shell, SQL, log and other output contexts MUST use context-appropriate encoding or parameterization. No generic sanitizer is sufficient for every output context.

## 6. Dependency and build security

Use a committed uv lockfile and review dependency changes. Audit vulnerabilities and licenses. Generate an SBOM for release artifacts. Pin or constrain build tools and isolate build environments. Verify artifact provenance and integrity. Critical dependencies MUST have an owner and replacement/mitigation plan.

Security findings MUST be triaged by exploitability, exposure, impact and available remediation. Suppression requires an owner, rationale, compensating control and review date.

## 7. Security testing and incident readiness

Security tests MUST cover authentication, authorization, trust boundaries, malformed inputs, path traversal, injection, secrets leakage, dependency vulnerabilities and fail-closed behavior as applicable. Critical incidents MUST have a documented containment, credential revocation, recovery and evidence-preservation process.

## 8. Acceptance evidence

Evidence includes threat models, security review, secret scanning, SAST, dependency audit, SBOM, license review, security test results, suppression register and incident/recovery procedures. A clean scanner report does not prove absence of vulnerabilities.
