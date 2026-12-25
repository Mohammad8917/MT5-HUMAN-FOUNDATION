# Performance and Numerical Correctness Standard

**Document ID:** MT5HF-STD-PERF-001  
**Version:** 1.0.18  
**Status:** Alignment review against proposed Master Policy v1.3.44 is pending; Master Policy v1.3.25 remains the last accepted baseline. This header update records the current review target only; it does not assert semantic alignment, owner acceptance or implementation compliance.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain, subject to applicable Master Policy requirements. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

## 1. Performance engineering

1.1 Performance requirements MUST be stated as measurable workloads and budgets before optimization. Relevant measures may include latency percentiles, throughput, memory, CPU, startup time, queue delay and data freshness.

1.2 Each benchmark MUST document its environment, Python version, dependencies, input distribution, warm-up, repetitions and measurement method.

1.3 The project MUST NOT optimize based solely on intuition.

1.4 The project SHOULD profile representative workloads before material optimization.

1.5 Benchmark results MUST be reproducible enough to compare changes.

1.6 Noisy environments and benchmark confidence limitations MUST be recorded.

## 2. Regression control

2.1 Critical paths SHOULD have baseline benchmarks and regression thresholds.

2.2 Thresholds MUST account for measurement variance and hardware/environment differences.

2.3 Performance gates MUST NOT create false confidence from tiny synthetic inputs; workload representativeness is governed by §2.5 (PERF-033).

2.4 Performance gates MUST NOT create false confidence from unstable shared runners.

2.5 Performance gates MUST use workloads representative of real critical-path behavior; tiny synthetic inputs alone are insufficient under §2.3 (PERF-009).

2.6 A detected performance regression MUST receive investigation and an explicit accept/reject decision.

## 3. Memory and resource behavior

3.1 Memory allocation and retention SHOULD be measured for long-lived processes and large datasets.

3.2 Unbounded caches, queues, histories and buffers MUST NOT be used; explicit capacity limits and eviction/retention policies are governed by §3.3 (PERF-003).

3.3 Resource limits and eviction/retention policies MUST be explicit; capacity bounds for caches, queues, histories and buffers are governed by §3.2 (PERF-023).

3.4 Streaming or chunked processing SHOULD be used where it materially reduces peak memory.

## 4. Numeric representation

4.1 Numeric representation MUST be selected according to domain semantics:
- Integer ticks or fixed-point representation where exact step identity is required.
- Decimal arithmetic where decimal exactness and controlled rounding are required.
- Binary floating point for numerical/statistical algorithms when its error model is understood.

4.2 Numeric conversions MUST define precision.

4.3 Numeric conversions MUST define the rounding mode.

4.4 Numeric conversions MUST define overflow behavior.

4.5 Incompatible price, points, tick size, tick value, volume, currency or time units MUST NOT be silently mixed or compared.

4.6 Tolerances MUST be derived from algorithmic and domain error budgets, not arbitrary constants.

## 5. Numerical edge cases

5.1 Relevant numerical tests MUST include NaN.

5.2 Relevant numerical tests MUST include positive and negative infinity.

5.3 Relevant numerical tests MUST include signed zero.

5.4 Relevant numerical tests MUST include overflow and underflow.

5.5 Relevant numerical tests MUST include rounding boundaries.

5.6 Relevant numerical tests MUST include precision loss.

5.7 Relevant numerical tests MUST include empty samples.

5.8 Relevant numerical tests MUST include invalid dimensions.

5.9.1 Algorithms MUST distinguish unavailable or missing data from legitimate zero-valued data and MUST define deterministic behavior for missing data rather than silently treating unavailable values as valid measurements.

5.9.2 Algorithms MUST define deterministic behavior for degenerate data and MUST NOT silently produce plausible but invalid measurements; missing/unavailable data is governed by §5.9.1 (PERF-005).

5.10 Statistical code MUST document its assumptions.

5.11 Historical analysis MUST prevent data leakage and look-ahead bias.

## 6. Time and market-data correctness

6.1 All maintained public and system-boundary timestamp contracts, including market-data and other time-bearing contracts, MUST use timezone-aware timestamps. Naive datetimes MUST NOT cross these boundaries.

6.2 UTC SHOULD be the canonical storage and interchange timezone where suitable.

6.3 Monotonic clocks MUST be used for benchmark and performance-duration measurement; runtime timeout/deadline elapsed-time behavior is governed by Reliability §2.1.1 (REL-020).

6.4 Market-data contracts MUST preserve event time and receive time as distinct values where they differ.

6.5.1 Market-data contracts MUST define their source.

6.5.2 Market-data contracts MUST define the symbol.

6.5.3 Market-data contracts MUST define the timeframe.

6.5.4 Market-data contracts MUST define units.

6.5.5 Market-data contracts MUST define precision.

6.5.6 Market-data contracts MUST define freshness.

6.5.7 Market-data contracts MUST define ordering.

6.5.8 Market-data contracts MUST define gaps.

6.5.9 Market-data contracts MUST define validity.

6.6.1 Stale market-data events—events whose data age at consumption exceeds the contract's freshness limit—MUST be detected or explicitly tolerated by contract.

6.6.2 Duplicate market-data events MUST be detected or explicitly tolerated by contract.

6.6.3 Delayed market-data events—events whose delivery latency exceeds the contract's arrival/latency expectation, even if the payload remains within its freshness limit—MUST be detected or explicitly tolerated by contract.

6.6.4 Out-of-order market-data events MUST be detected or explicitly tolerated by contract.

## 7. Acceptance evidence

7.1 Acceptance evidence MUST include benchmark specifications and results.
7.2 Acceptance evidence MUST include profiler output for critical paths.
7.3 Acceptance evidence MUST include memory and resource tests for applicable long-lived or resource-intensive components.
7.4 Acceptance evidence MUST include numeric invariants for applicable numerical contracts; precision and rounding evidence is governed by §7.5 (PERF-035).
7.5 Acceptance evidence MUST include precision and rounding tests; broader numerical invariants are governed by §7.4 (PERF-017).
7.6 Acceptance evidence MUST include unit metadata for applicable market-data contracts.
7.7 Acceptance evidence MUST include data-freshness tests for applicable market-data contracts.
7.8 The evidence bundle for each applicable market-data contract MUST link its unit-metadata and data-freshness artifacts.
