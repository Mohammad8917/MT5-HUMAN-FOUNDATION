# Khaymat/pyvsmc — focused source review

**Review date:** 2026-12-29  
**Repository:** https://github.com/Khaymat/pyvsmc  
**Immutable inspected commit:** `47f39c53a80635c94c78401a6f6c4ab4007f177c`  
**Package version:** `0.3.7`  
**Destination:** `Mohammad8917/MT5-HUMAN-FOUNDATION`  
**Scope:** swing confirmation, structure event timing, causality tests, license, runtime declaration and dependency footprint.

## Exact source evidence

| Item | Path | Blob SHA |
|---|---|---|
| Manifest | `pyproject.toml` | `654f32484e50bb38bff77f7322e0b1d1c6a5cd5d` |
| License | `LICENSE` | `c559a8d9ecf8aaaec029df671444f9ec6d7b805c` |
| Swing implementation | `src/pyvsmc/swings.py` | `8abfd9aec8aee869e557a114f825a8f7a6562a2a` |
| Structure implementation | `src/pyvsmc/structure.py` | `45d4592a10b86ca27fa1e41b75b3a5ce0cd61b80` |
| Causality tests | `tests/test_causality.py` | `06b2443c0053e8a5aa75ec8a91c4203846cc9321` |
| Swing tests | `tests/test_swings.py` | `9f83ec968fad6d32dd4383a8fedeec1ff340f91b` |
| Structure tests | `tests/test_structure.py` | `4477ba26a6044de522f37e00acc39b8019da72b2` |

The inspected recursive tree contains no `.github/workflows` CI workflow. The manifest declares Python `>=3.10`, classifies Python 3.10–3.13, and declares NumPy and Polars runtime dependencies. It does not establish a Python 3.14/3.15 or Windows CI matrix. The README's test badge states 125 tests; this review did not execute the upstream suite and does not treat that badge as a test or coverage result.

## Technical strengths worth retaining as reference

1. The swing algorithm uses a symmetric left/right fractal window.
2. The structure function introduces `confirm_lag`; internally detected swings default to a delay equal to `window_size`.
3. The implementation separates pivot index from the time at which a swing can be consumed through the confirmation-lag mechanism.
4. `tests/test_causality.py` compares full-history outputs at bar `t` with outputs calculated from the prefix ending at `t`, for structure, zones, liquidity equal-swing levels and order blocks. This is a useful suffix/prefix invariance testing pattern.
5. The license file is MIT and is present at the immutable revision.

## Material gaps against the product notebook

- Prices are coerced to NumPy `float64`; this does not meet the notebook's Decimal requirement for price values and sensitive financial calculations.
- `SwingResult` returns Boolean masks and float price arrays. It does not itself carry a pivot timestamp, confirmation index/time, closed-candle evidence, Snapshot identity, broker/symbol/timeframe identity or algorithm/profile lineage.
- Swing detection accepts only high/low arrays; it cannot validate full OHLC relationships or candle timestamp ordering at this boundary.
- The implementation checks dimensionality and array lengths, but the inspected path does not provide the product's complete fail-closed validation contract for finite values, positive/valid OHLC, ordered unique timestamps, candle closure and provenance.
- Tie modes are implementation options (`all`, `first`, `strict`), not product decisions. Their semantics cannot be adopted before MS-02 through MS-05 are settled in the canonical notebook.
- The default causal delay applies to internally detected swings. Injected swing masks have a different default contract; the README explicitly warns that raw masks from `detect_swings` require an explicit confirmation lag to remain causal. This API foot-gun is unsuitable for direct adoption.
- The causal tests are useful but do not prove complete correctness, all branches, invalid-data behavior, timestamp lineage, mutation resistance or 100% statement/branch coverage. They use generated random OHLC and a finite set of prefix comparisons.
- The structure implementation's event arrays do not provide the complete immutable, versioned event record required by the product notebook.
- NumPy and Polars are unnecessary dependencies if only a small pure-Python/Decimal structural component is needed. No dependency should be added merely to reuse this package's algorithms.

## Ownership and overlap

Only the narrow concepts of delayed swing promotion and prefix-invariance testing map to Section 1.1 and Section 26. The source package also bundles liquidity, FVG, order blocks, zones and Polars integration; those are not accepted as a combined second analysis owner. Section 18 remains the owner of timeframe profiles, Section 20 owns drawing geometry, and Section 26 owns test methods rather than analysis semantics.

## Decision

**Technical disposition:** `REFERENCE_ONLY` for the confirmation-lag and prefix-invariance test patterns.  
**Code/test transfer:** `REJECTED` for the current product stage.  
**Dependency:** not selected; do not install NumPy/Polars for this source.  
**License:** MIT evidence verified at the immutable revision; if a future, separately approved component is copied, preserve the copyright and permission notice in the legally appropriate distribution material.  
**Destination changes:** this review note only; no source code, tests, fixtures or dependencies copied or installed.

The source is not approved as a product algorithm. The canonical Section 1.1 contract remains incomplete (MS-01 through MS-12). Do not implement or author destination tests that silently decide those product semantics. The next valid step is to settle the missing rules in the canonical notebook, then evaluate whether any narrowly scoped licensed source remains worth adapting.