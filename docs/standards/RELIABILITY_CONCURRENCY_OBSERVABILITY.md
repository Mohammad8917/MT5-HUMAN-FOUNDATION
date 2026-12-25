# Reliability, Concurrency and Observability Standard

**Document ID:** MT5HF-STD-REL-001  
**Version:** 1.0.14  
**Status:** Alignment review against proposed Master Policy v1.3.44 is pending; Master Policy v1.3.25 remains the last accepted baseline. This header update records the current review target only; it does not assert semantic alignment, owner acceptance or implementation compliance.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain, subject to applicable Master Policy requirements. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

## 1. Reliability objectives

1.1 Critical components MUST define measurable reliability expectations appropriate to their role, including applicable availability, latency, freshness, data-loss tolerance, recovery time and safe degraded behavior.

1.2 Reliability objectives MUST be derived from user and system requirements, not invented as generic percentages.

1.3 Every critical operation MUST define its normal, degraded, failed and recovery states.

1.4 Failure MUST be visible and MUST NOT silently produce plausible but incorrect output.

## 2. Timeouts, cancellation and retries

2.1 External or potentially blocking operations MUST have explicit deadlines or timeouts.

2.2 Timeout budgets MUST be propagated across nested calls so total latency remains bounded.

2.3 Cancellation MUST be cooperative and propagated through the owned operation and its nested work.

2.4 Cancellation MUST be safe with respect to partially completed work.

2.5 Retry MUST be bounded, observable and restricted to transient failures.

2.6 Retry MUST be limited to idempotent operations or operations protected by idempotency keys or transaction semantics; the canonical idempotency contract is defined in §5.1 (REL-067).

2.1.1 Runtime deadlines, timeout expiry and elapsed-time calculations MUST use a monotonic clock; wall-clock time MUST NOT be used to determine elapsed duration or timeout expiry.

2.7 Retry policies MUST use backoff and jitter when repeated attempts could synchronize.

2.8 Validation, authorization and deterministic business failures SHOULD NOT be retried.

## 3. Resource and task lifecycle

3.1 Every task, thread, process, connection, lock, file handle and external session MUST have an explicit owner and shutdown path.

3.2 Startup MUST NOT report readiness before required dependencies are ready.

3.3 Shutdown MUST stop accepting new work before teardown proceeds.

3.4 Shutdown MUST cancel or drain in-flight work according to the documented lifecycle policy.

3.5 Shutdown MUST release acquired resources.

3.6 Shutdown MUST report incomplete resource cleanup rather than silently claiming successful teardown.

3.7.1 Background work MUST be supervised.

3.7.2 Exceptions from background work MUST propagate to the responsible supervisor or owner.

3.7.3 Background work MUST have an explicit lifecycle management policy; runtime supervision and failure propagation are governed by §§3.7.1–3.7.2 (REL-027/REL-025).

3.8 Resource limits MUST be explicit for queues, pools, buffers and concurrency.

## 4. Concurrency safety

4.1 Every shared mutable state MUST have a documented ownership or synchronization model.

4.2 The project SHOULD use message passing, immutable snapshots or single-writer ownership where appropriate.

4.3 Locks MUST be narrowly scoped to the smallest necessary critical section.

4.4 Lock ordering and ownership MUST be documented where deadlock risk is non-trivial.

4.5 GUI and terminal APIs SHOULD NOT be called from unsupported threads; the mandatory GUI-specific design/test consideration is governed by Master §8.3.5 (REL-016).

4.6 Event-loop code MUST NOT perform blocking I/O or CPU-heavy work directly.

4.7 Cross-thread and cross-process communication MUST use documented thread-safe mechanisms.

4.8 Messages MUST be validated at the receiving boundary before they are acted upon.

4.9.1 Concurrency tests MUST cover applicable race conditions in critical flows that are not already explicitly enumerated in §§4.9.2–4.9.8.

4.9.2 Concurrency tests MUST cover applicable deadlock behavior in critical flows.

4.9.3 Concurrency tests MUST cover applicable lost-update behavior in critical flows.

4.9.4 Concurrency tests MUST cover cancellation behavior in critical flows.

4.9.5 Concurrency tests MUST cover shutdown behavior in critical flows.

4.9.6 Concurrency tests MUST cover duplicate-work behavior in critical flows.

4.9.7 Concurrency tests MUST cover ordering behavior in critical flows.

4.9.8 Concurrency tests MUST cover partial-failure behavior in critical flows.

## 5. Idempotency and transactional behavior

5.1 Operations that may be repeated due to timeout, reconnect or retry MUST define idempotency.

5.2 State-changing operations MUST define their atomicity boundaries.

5.3 State-changing operations MUST define their consistency guarantees.

5.4 State-changing operations MUST define their recovery behavior.

5.5 Partial completion MUST be detectable.

5.6 Partial completion MUST have an explicit reconciliation path.

5.7 Exactly-once delivery MUST NOT be claimed without a defensible mechanism.

5.8 At-least-once delivery with idempotent handling SHOULD be preferred where appropriate.

## 6. Observability

6.1 Production-capable components MUST emit structured logs with stable event names and appropriate severity.

6.2 Logs MUST include correlation/trace identifiers where work crosses component boundaries.

6.3 Metrics SHOULD cover request counts, errors, latency distributions, queue depth, resource saturation, stale data and retry rates as applicable.

6.4 Distributed or multi-process workflows SHOULD use tracing with propagated context; mandatory correlation-identifier preservation across component boundaries is governed by §6.2 (REL-030).

6.5 Telemetry MUST be actionable and support diagnosis of the component behavior it represents.

6.6 Telemetry cardinality MUST be bounded.

6.7 Telemetry MUST be privacy-aware and safe from secret leakage.

6.8 Logging MUST NOT alter business behavior or state transitions.

6.9 Logging MUST NOT block critical execution paths.

6.10 High-volume logging SHOULD be avoided unless a justified retention and sampling policy is defined.

## 7. Health and degraded operation

7.1 Health checks MUST distinguish liveness from readiness. A component that is alive but unable to serve its contract MUST NOT report ready.

7.2 Degraded modes MUST be explicit, bounded and visible to callers and operators.

7.3 Recovery MUST verify identity, data freshness and authoritative state before resuming sensitive operations.

## 8. Acceptance evidence

8.1 A versioned reliability evidence bundle MUST link applicable failure-mode tables, timeout budgets, cancellation and concurrency tests, lifecycle tests, idempotency tests, resource limits, telemetry schema, health-check behavior and recovery exercises to the exact reviewed commit.
