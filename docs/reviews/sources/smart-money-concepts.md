# joshyattridge/smart-money-concepts — source review

**Reviewed:** 2026-12-29  
**Repository:** https://github.com/joshyattridge/smart-money-concepts  
**Immutable source commit:** `1b62fd6c41e1f508e7ed76831a039fa4c82d42f6`  
**Package version:** `0.0.27`  
**License evidence:** MIT; root `LICENSE` blob `f9dd4604dfcd3994e35dd78db3c405b802325995` (copyright line says NeuralNine; setup author says Joshua Attridge).  
**Destination:** `Mohammad8917/MT5-HUMAN-FOUNDATION`

## Scope inspected

- `setup.py`, blob `1fde03e03eb481221af38ad374877edbc5721c73`
- `.github/workflows/unittest.yaml`, blob `4df79b242755fcf7ccc52cbc3f95ab643c25d1f7`
- `smartmoneyconcepts/smc.py`, blob `110759cc8e063773f4905d437f15932534e7f3b4`
- `tests/unit_tests.py`, blob `464540b1793c1d402f3a8fa7960a7c51565fe724`
- Stored EURUSD 15-minute fixtures and expected result CSVs in the same source tree.

## Findings

The package contains a broad set of SMC-style batch indicators. The swing algorithm uses a symmetric window that includes candles after the pivot, then places the swing marker at the historical pivot index. The BOS/CHoCH implementation scans later candles to find a break and writes the result at an earlier index. This is retrospective batch labeling and cannot be consumed as a live event stream without a substantial causal redesign.

The test suite compares output frames with stored CSV results and includes an early-data guard. It does not prove that swing points and structure events become available only after the required right-side candles have closed. The inspected CI runs Python 3.8 on Ubuntu only. The package declares pandas, NumPy and Numba. The mismatch between the LICENSE copyright holder and setup author is an additional provenance question.

## Ownership and transfer decision

The destination requires confirmed closed-candle swings, explicit confirmation time, anti-look-ahead and non-repainting behavior in Section 1.1. The source's historical backfilling conflicts with that contract. Its broad batch API must not be added as a second analysis engine.

**Decision:** REJECTED for live product integration. Use only as a comparison reference for definitions and stored-output testing ideas. No source code, test, fixture or dependency was copied.
