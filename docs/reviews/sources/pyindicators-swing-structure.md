# coding-kitties/PyIndicators — swing-structure review

**Review date:** 2026-12-29  
**Repository:** https://github.com/coding-kitties/PyIndicators  
**Immutable inspected commit:** `f4c0d26548e37c187e01f199072817231738622f`  
**Package version:** `0.22.0`  
**Destination:** `Mohammad8917/MT5-HUMAN-FOUNDATION`

## Exact evidence

| Item | Path | Blob SHA |
|---|---|---|
| Manifest | `pyproject.toml` | `dbcfde3b7e7e17fa63797e47f7a4d5843ab53bec` |
| License | `LICENSE` | `[blob SHA not returned in this review; license text fetched at pinned commit]` |
| Swing implementation | `pyindicators/indicators/swing_structure.py` | `[blob SHA not returned in this review]` |
| Test workflow | `.github/workflows/test.yml` | `c4ab4d7d6ec343350dc988d903313a404fb08bcd` |

The repository has an MIT license. The workflow tests Ubuntu, macOS and Windows with Python 3.10, 3.11 and 3.12 only. It runs unittest under Coverage, but the inspected workflow comments out the coverage upload and defines no minimum statement/branch coverage gate. The manifest declares pandas, polars, numpy, scipy, pyarrow and scikit-learn as runtime dependencies, despite the project description claiming no external dependencies. Upstream tests were not run in this review.

## Concrete correctness findings

1. **Documentation/implementation disagreement:** the module docstring describes strict swing highs/lows, but the actual pivot functions use `>= max(window)` and `<= min(window)`. Every bar on a flat equal-price plateau can therefore qualify as a pivot, contrary to the documented strict rule.
2. **Dual pivot classification collision:** high and low can both be true on the same confirmation row. The implementation writes one label into a single `structure_arr[i]`; the low branch can overwrite the high label. The final direction is therefore driven by whichever label remains, while both swing flags can be set. This collapses two structurally distinct events into one scalar label.
3. **Float conversion:** highs and lows are converted with `.astype(float)`; not Decimal-native.
4. **Incomplete product boundary:** the function does not attach a confirmation timestamp, immutable Snapshot identity, broker/symbol/timeframe provenance, closed-candle proof or algorithm/profile version to emitted structure.
5. **Dependency breadth:** pandas, polars, NumPy, SciPy, PyArrow and scikit-learn are declared runtime dependencies; they are excessive for a narrowly scoped Decimal structural algorithm.
6. **Compatibility gap:** the CI matrix stops at Python 3.12 and therefore does not prove the product's Python 3.13–3.15 production matrix.
7. **Coverage gap:** the workflow does not enforce the product's required 100% statement and branch coverage.

## Decision

**Technical disposition:** `REJECTED` for market-structure algorithm, source and test transfer.  
**Potential reference:** only the concept of separately exposing high/low flags may be noted; it is not a usable implementation pattern here.  
**License:** MIT is present, but permission does not override the correctness, numeric, dependency and compatibility gaps.  
**Destination changes:** review note only; no code, tests, fixtures or dependencies copied or installed.

This is a concrete example of why source review must inspect implementation and tests rather than trust the README or docstring. It does not resolve any MS-01–MS-12 product decision.
