# kayasolomon/market-structure-engine — source review

**Review date:** 2026-12-29  
**Repository:** https://github.com/kayasolomon/market-structure-engine  
**Immutable inspected commit:** `426b99fe9bfd09a09544759b99f5c77c82246e05`  
**Package version:** `0.1.0`  
**Destination:** `Mohammad8917/MT5-HUMAN-FOUNDATION`

## Exact source evidence

| Item | Path | Blob SHA |
|---|---|---|
| Package manifest | `package.json` | `c7e262793a37a040d11cb126c26873588b85cceb` |
| License | `LICENSE` | `34ccb48b0b39c1e95e99542681ee68f411429aec` |
| Fractal detector | `src/fractals.ts` | `80d1ecb36f88caf2dd51485236f041ee36c7ddac` |
| Structure state machine | `src/engine.ts` | `a8d7424810200735888612d6d6cc2523c215e47e` |
| Types/contracts | `src/types.ts` | `1d5643c5987ce67fa3149bd90e9ea70b54287811` |
| Fractal tests | `test/fractals.test.ts` | `723ceab260a2879ab2bc29b4d71b882116a5bb0d` |
| Engine tests | `test/engine.test.ts` | `9a5d7e4fa168ac9ce360579d5c6817cf246e04eb` |
| Invariant tests | `test/invariants.test.ts` | `17366beb2135d2db43765efe6ac7a87dff9026db` |
| Test helpers | `test/helpers.ts` | `8b1682bf619860dfa8acf3961ecc6dd49663fd13` |

The repository's recursive tree at the inspected commit is complete (`truncated=false`). It contains a TypeScript implementation and Vitest tests. The manifest declares MIT and Node >=20, with TypeScript/Vitest development dependencies. There is no Python package and no Python/Windows CI workflow in the inspected tree. The upstream tests were inspected, not executed in this review; no coverage percentage is claimed.

## Strong technical patterns

1. **Explicit confirmation metadata:** each swing contains pivot `index` and `time`, plus `confirmedAtIndex`; the detector emits only after the right-side window has arrived.
2. **Incremental processing:** `FractalTracker.update` emits newly confirmed swings; `StructureEngine.update` emits per-bar changes.
3. **Batch/incremental parity:** batch processing delegates to repeated incremental updates, and tests compare both outputs.
4. **Prefix invariance:** tests compare the full-history result with results from truncated prefixes at multiple cut points, on committed BTC 1h data and seeded random walks.
5. **Explicit first-break semantics:** the first break from `undetermined` is BOS; CHoCH is reserved for a counter-trend break after a trend state exists.
6. **Level de-duplication:** each reference swing can be broken once; a newer confirmed swing is needed for a later break.
7. **Ambiguous wide candle is not silently collapsed at the detector layer:** the detector can return both high and low candidates for one pivot candle.

## Material gaps and risks against the product notebook

- Prices and OHLC values are JavaScript `number`; no Decimal-native or exact tick arithmetic contract.
- Candle input validation is insufficient for the product boundary: the shown types and update path do not validate finite values, OHLC inequalities, strictly increasing unique timestamps, positive prices where required, closed-candle status, source provenance or Snapshot identity.
- Confirmation metadata has a bar index and pivot time, but no confirmation timestamp or source candle identity; the candle's time convention is documented as open time.
- The strict tie policy rejects every plateau. That is a product decision, not a universally correct market rule.
- The detector returns both high and low for a wide-range dual-pivot candle, but the result has no explicit ambiguity marker. The engine then inserts both into ordered state in high-then-low processing order. This does not prove which extremum occurred first intrabar; OHLC alone cannot establish that order.
- Consecutive same-kind swings are classified against the previous same-kind swing, but no product-approved replacement/protected-swing policy is established.
- The structure engine checks the latest unbroken high and low. This is not sufficient evidence that the reference is the product's protected swing for CHoCH under all market structures.
- In `wickMode`, the engine uses the bar's high/low as trigger and resolves a bar that can pierce both levels using candle direction (close >= open). That is a deterministic implementation choice, not proof of intrabar order.
- There is no explicit gap-through, equality/tick-buffer, event re-arming, broker/symbol/timeframe lineage or immutable Snapshot identity contract in the selected result types.
- Prefix invariance proves a useful temporal property for the tested scenarios; it does not prove correctness of market semantics, all invalid-input paths, 100% statement/branch coverage, or the absence of every possible leak.
- This is TypeScript, not Python. A direct runtime dependency is not suitable for the Python product; translation would be a new implementation, not COPY.

## Ownership and overlap

Only the causal pivot-emission pattern, dual-pivot test case, prefix-invariance tests, batch/incremental parity and explicit initial-BOS state transition are useful as reference concepts for Section 1.1 and Section 26. Do not import its chart adapter, resampler, or another analysis engine. Section 18 remains the owner of timeframe parameter profiles; Section 20 owns drawing geometry; Section 26 owns test methods and evidence.

## Decision

**Technical disposition:** `REFERENCE_ONLY` for causal confirmation, state-transition examples and invariant-test design.  
**Source/test transfer:** `REJECTED` for this Python product stage.  
**Dependency:** none; do not introduce Node/TypeScript runtime or toolchain into the product for this candidate.  
**License:** MIT is present at the inspected revision. Any future separately approved code reuse must preserve the copyright and permission notice in the legally appropriate distribution material.  
**Destination changes:** this review note only; no source, tests, fixtures, package or dependency copied or installed.

This source is a stronger conceptual reference for explicit confirmation time and initial BOS than the previously reviewed candidates, but it does not supersede the canonical notebook. MS-01 through MS-12 remain unresolved. Do not implement its trading semantics or write destination tests that silently adopt them before the product notebook is explicitly updated and approved.
