# Performance and Numerical Correctness Standard

**Document ID:** MT5HF-STD-PERF-001  
**Version:** 1.0.3  
**Status:** Revision updated for alignment with Master Policy v1.3.5; owner approval of this revision pending; implementation compliance not assessed.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain; subordinate only to applicable Master Policy requirements and MUST NOT weaken them. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; any delegated domain owner MUST be explicitly recorded in the Governance ownership map.  
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative language:** MUST / MUST NOT are mandatory; SHOULD / SHOULD NOT are recommendations requiring a documented reason to deviate; MAY is optional. Unmodalized imperatives are interpreted as SHOULD unless the canonical requirement ID establishes a mandatory control.

## 1. Performance engineering

Performance requirements MUST be stated as measurable workloads and budgets before optimization. Relevant measures may include latency percentiles, throughput, memory, CPU, startup time, queue delay and data freshness. Each benchmark MUST document environment, Python version, dependencies, input distribution, warm-up, repetitions and measurement method.

The project MUST NOT optimize based solely on intuition. Profile representative workloads before material optimization. Benchmark results MUST be reproducible enough to compare changes; noisy environments and confidence limitations MUST be recorded.

## 2. Regression control

Critical paths SHOULD have baseline benchmarks and regression thresholds. Thresholds MUST account for variance and hardware/environment differences. Performance gates MUST not create false confidence from tiny synthetic inputs or unstable shared runners. A regression requires investigation and an explicit accept/reject decision.

## 3. Memory and resource behavior

Measure memory allocation and retention for long-lived processes and large data sets. Unbounded caches, queues, histories and buffers are prohibited. Resource limits and eviction/retention policies MUST be explicit. Streaming or chunked processing SHOULD be used where it materially reduces peak memory.

## 4. Numeric representation

Choose numeric representation by domain semantics:
- Integer ticks or fixed-point representation where exact step identity is required.
- Decimal arithmetic where decimal exactness and controlled rounding are required.
- Binary floating point for numerical/statistical algorithms when its error model is understood.

Conversions MUST define precision, rounding mode, overflow behavior and units. Never silently mix price, points, tick size, tick value, volume, currency or time units. Tolerances MUST be derived from algorithmic and domain error budgets, not arbitrary constants.

## 5. Numerical edge cases

Relevant tests MUST include NaN, positive/negative infinity, signed zero, overflow/underflow, rounding boundaries, precision loss, empty samples and invalid dimensions. Algorithms MUST define behavior for missing or degenerate data. Statistical code MUST document assumptions and avoid data leakage/look-ahead bias.

## 6. Time and market-data correctness

Use timezone-aware timestamps at boundaries and UTC for canonical interchange where suitable. Use monotonic clocks for durations. Preserve event time and receive time when they differ. Data contracts MUST define source, symbol, timeframe, units, precision, freshness, ordering, gaps and validity. Stale, duplicated, delayed and out-of-order events MUST be detected or explicitly tolerated by contract.

## 7. Acceptance evidence

Evidence includes benchmark specifications/results, profiler output for critical paths, memory/resource tests, numeric invariants, precision/rounding tests, unit metadata and data-freshness tests.
