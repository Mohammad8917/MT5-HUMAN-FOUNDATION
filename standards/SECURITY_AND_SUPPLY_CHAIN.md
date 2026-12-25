# Security and Software Supply Chain Standard

**Document ID:** MT5HF-STD-SEC-001  
**Version:** 1.1.19  
**Status:** Alignment review against proposed Master Policy v1.3.44 is pending; Master Policy v1.3.25 remains the last accepted baseline. This header update records the current review target only; it does not assert semantic alignment, owner acceptance or implementation compliance.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain, subject to applicable Master Policy requirements. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

## 1. Security model

1.1 Security MUST be designed into requirements, architecture, implementation, testing, deployment and operations.

1.2 Each externally reachable or privileged boundary MUST have an identified threat model proportionate to its risk. Threat models MUST identify assets, trust boundaries, actors, attack paths, mitigations, residual risks and owners.

## 2. Secure defaults and trust boundaries

2.1 The project MUST treat user input, files, environment values, IPC, plugin responses, terminal data, network payloads and persisted records as untrusted until validated.

2.2 Untrusted input MUST be validated at each applicable boundary for structure, type and size.

2.3 Untrusted input MUST be validated at each applicable boundary for encoding and range.

2.4 Identity and authorization MUST be validated at each applicable boundary before data or actions are accepted.

2.5 Validation MUST be context-specific and MUST NOT be mistaken for authorization or safe query construction. Output encoding is governed separately by §5.7.

2.6 Security-sensitive operations MUST default to deny; least-privilege permission scope is governed by §2.7 (SEC-041), and fail-closed behavior when security context cannot be established is governed by §2.9 (SEC-016).

2.7 Security-sensitive operations MUST use explicit allowlists and minimal permissions.

2.8 Security-sensitive operations MUST enforce bounded resource consumption.

2.9 Security-sensitive operations MUST fail closed when authorization, identity, validation or required security context cannot be established; the normal authorization decision model is deny-by-default under §2.6 (SEC-040).

## 3. Secrets and sensitive data

3.1.1 Ordinary configuration files MUST NOT contain secrets.

3.1.2 Secrets MUST be injected through an approved secret-management mechanism.

3.2 Secrets MUST NOT be committed to any tracked source-control file or repository history, including source, configuration and test material.

3.3 **Non-normative cross-reference:** Test fixtures are included in the repository secret prohibition in §3.2; this clause creates no separate secret-prohibition requirement.

3.4 Secrets and sensitive account or user data MUST NOT appear in logs; redaction MUST occur before the log entry is persisted.

3.5 Secrets MUST NOT appear in screenshots.

3.6 Secrets MUST NOT appear in crash reports.

3.7 Secrets MUST NOT appear in documentation.

3.8 Secrets MUST NOT appear in build or release artifacts.

3.9 Secret rotation, access scope and revocation MUST be defined for deployed systems.

3.10 Synthetic test credentials MUST be used in tests; Live/Production trading-account credential isolation is governed by §3.10.2 (SEC-070).

3.10.1 For purposes of §3.10, broker-issued credentials that authenticate exclusively to the dedicated Demo/Sandbox environment and cannot authenticate to any Live/Production account are treated as synthetic test credentials.

3.10.2 Test execution environments, including local test configuration, environment variables, CI secrets, fixtures and test processes, MUST NOT receive, expose or make available credentials capable of authenticating to a Live/Production trading account; synthetic test-credential use is governed by §3.10 (SEC-022).

3.11 Sensitive data MUST be classified.

3.12 Sensitive data MUST be minimized to what the documented purpose requires.

3.13 Sensitive data MUST be redacted before it is exposed in non-log, non-error outputs or evidence where disclosure is not authorized; error-message redaction is governed by Master §7.8 (SEC-017), and log redaction by §3.4 (SEC-018).

3.14.1 Access to logs containing secrets or sensitive account/user data MUST be controlled.

3.14.2 Access to sensitive data outside logs MUST be restricted to authorized roles.

3.15.1 Log retention MUST be limited to a justified period appropriate to evidence sensitivity.

3.15.2 Sensitive data outside logs MUST be retained only for a documented and justified period.

3.16 Evidence artifacts MUST be checked for accidental account IDs, tokens, personal data and proprietary payloads before publication; content redaction before exposure is governed by §3.13 (SEC-044), and log redaction is governed by §3.4 (SEC-018).

## 4. Dangerous execution and deserialization

4.1 Maintained application code MUST NOT use `eval`, `exec`, `os.system`, `shell=True`, unsafe dynamic imports, or construct shell commands from untrusted input. Any exceptional use requires security review and a documented justification; safe subprocess invocation is governed by §4.2 (SEC-023), validation of user-controlled arguments by §4.3 (SEC-046), and executable-path allowlisting by §4.10 (SEC-069).

4.2 Subprocess invocation MUST use a fixed executable and argument array with `shell=False`; executable-path allowlisting is governed by §4.10 (SEC-069), and user-controlled argument validation by §4.3 (SEC-046).

4.3 User-controlled subprocess arguments MUST require strict validation and allowlisting; fixed-executable, argument-array invocation is governed by §4.2 (SEC-023).

4.4 Any exceptional requirement for prohibited execution behavior MUST receive a security-reviewed waiver before implementation.
4.10 Subprocess executable paths MUST be validated against an explicit trusted-executable allowlist before invocation.

4.5 Untrusted YAML MUST use safe parsing such as `yaml.safe_load`.

4.6 Untrusted YAML MUST be validated against an explicit schema.

4.7.1 Untrusted `pickle`, `marshal`, unsafe object hooks and equivalent executable deserialization MUST NOT be used.

4.8 All non-YAML untrusted structured data MUST be validated against an explicit schema after safe parsing and before acceptance or use. Validation MUST cover required fields, types, allowed values or ranges, and structural constraints. YAML-specific parsing and schema controls remain separately governed by §§4.5–4.6.

4.9 The `secrets` module MUST be used, not `random`, for cryptographic tokens, authentication material, security challenges or unpredictable security identifiers.

## 5. Injection and path safety

5.1 SQL access MUST use parameterized queries and safe query APIs; the explicit prohibition on string formatting or concatenation is governed by §5.2 (SEC-035).

5.2 SQL MUST NOT be constructed through string formatting or concatenation; the positive parameterized-query requirement is governed by §5.1 (SEC-004).

5.3 File operations MUST prevent path traversal and symlink escapes; canonical authorized-root validation is governed by §5.4 (SEC-008).

5.4 File operations MUST validate canonical paths against the authorized root at the point of use; string-prefix checks MUST NOT be used as the authorization test. Traversal and symlink-escape prevention remains the security outcome governed by §5.3 (SEC-025).

5.5 File operations MUST defend against race conditions and unsafe temporary files.

5.6 File writes MUST prevent unintended overwrite and partial-write corruption; atomic replacement MUST be used where integrity requires it.

5.7 HTML, shell, SQL, log and other output contexts MUST use context-appropriate encoding or parameterization. No generic sanitizer is sufficient for every output context.

## 6. Dependency and build security

6.1 Dependency lockfile, build-tool pinning and build-environment isolation are governed by the Dependency, Build, Release and CI Standard; this section defines the security-specific controls and does not replace that standard.

6.2 Dependency changes MUST be reviewed for known vulnerabilities and transitive security impact.

6.3 Dependency changes MUST be reviewed for license compatibility and obligations.

6.4 Release artifacts SHOULD include a software bill of materials (SBOM).

6.5 **Non-normative cross-reference:** Critical dependencies are included in the accountable dependency-ownership requirement in the Dependency, Build, Release and CI Standard §1.9; this clause creates no separate Security owner-assignment requirement.

6.6 Critical dependencies MUST have a documented replacement or mitigation plan.

6.7 Artifact provenance and integrity SHOULD be verifiable for release artifacts.

6.8 Security findings MUST be triaged by exploitability, exposure, impact and available remediation.

6.9 Every security-finding suppression MUST have an owner, rationale, compensating control and review date; a security finding MUST NOT be suppressed solely to obtain a green pipeline.

## 7. Security testing and incident readiness

7.1 Security tests MUST cover authentication behavior at applicable trust boundaries.

7.2 Security tests MUST cover authorization behavior at applicable boundaries.

7.3 Security tests MUST cover applicable trust-boundary behavior.

7.4 Security tests MUST cover malformed inputs at applicable trust boundaries.

7.5 Security tests MUST cover path-traversal behavior at applicable trust boundaries.

7.6 Security tests MUST cover injection behavior at applicable trust boundaries.

7.7 Security tests MUST cover secrets leakage.

7.8 Security tests MUST cover applicable dependency-vulnerability conditions.

7.9 Security tests MUST cover fail-closed behavior for applicable security-sensitive operations.

7.10 Critical incidents MUST have a documented containment process.

7.11 Critical-incident procedures MUST define credential revocation.

7.12 Critical-incident procedures MUST define recovery.

7.13 Critical-incident procedures MUST define evidence preservation.

## 8. Acceptance evidence

8.1 A versioned security evidence bundle MUST link the applicable threat models, security reviews, secret-scanning and SAST results, dependency and license audits, SBOM, security-test results, suppression register, and incident/recovery procedures to the exact reviewed commit.

8.2 A clean scanner report is not proof that vulnerabilities are absent; residual risk and review evidence remain necessary.
