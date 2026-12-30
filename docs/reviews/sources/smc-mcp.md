# AkhileshSelvan/smc-mcp — source review

**Reviewed:** 2026-12-29  
**Repository:** https://github.com/AkhileshSelvan/smc-mcp  
**Immutable source commit:** `719862b404ec4bd4d52b3bfa4c39ef0c034bb654`  
**Package version:** `0.1.0`  
**License evidence:** MIT; root `LICENSE` blob `2e5e3445f3e2c13942c396c4d1478f39474c61e9`, Copyright (c) 2026 Akhilesh.  
**Destination:** `Mohammad8917/MT5-HUMAN-FOUNDATION`

## Scope inspected

- `pyproject.toml`, blob `011d4efc25e237d3649a65a8ff3d15ce68a9e2fe`
- `src/smc_mcp/smc/structure.py`, blob `389f90f1c8e09f81e9f13786b5a03260d7c9c4b6`
- `src/smc_mcp/smc/fvg.py`, blob `25bb62518c6de91eda56ed04d08eaeee31f336b0`
- `src/smc_mcp/smc/liquidity.py`, blob `4568acde6b8c16effc0bec8fe01aea89ec0f4b53`
- `tests/test_smc.py`, blob `e78a72d2d011c9af79174a08f6a2ec2482c53857`
- Full recursive tree at the inspected commit (18 entries; no CI workflow found).

## Technical assessment

### Isolated structure module

The selected `structure.py` is pure Python and imports only standard-library modules. `find_swings` uses a symmetric left/right fractal. `detect_structure` advances the swing cursor only when `pivot_index + lookback <= current_index`, and emits the BOS/CHoCH at the current candle index. This is a useful causal pattern and is closer to the product's confirmed-swing contract than the historical backfilling used by the other SMC candidate.

It is not production-ready as-is. It lacks robust validation for equal input lengths, finite/positive prices, valid OHLC relationships, lookback bounds, swing indices/order and duplicate/contradictory inputs. Its dataclasses are mutable, price fields are float-typed, and the swing record does not explicitly expose a separate confirmation index/time. Tie handling and the case where a level has already been crossed before its swing becomes confirmed need a product-level rule.

### Adjacent modules

`find_liquidity_sweeps` checks whether a pivot index is earlier than the current candle but does not delay the pivot's use until its right-side fractal is confirmed. This can leak future information into sweep detection. `find_fair_value_gaps` scans later bars to report whether a gap was filled; that is retrospective state and must not be presented as a live state without an event-time model. These modules are excluded from the current candidate scope.

### Tests and dependencies

The source has seven small hand-built tests in one test file. They provide useful examples but no branch/statement coverage proof, no property-based suffix-pollution test, no mutation evidence and no Python 3.13–3.15 CI evidence. The package declares MCP CLI, yfinance, pandas and NumPy; none are required by the isolated structure module itself. Do not add the package or its runtime dependencies merely to use the pure-Python algorithm.

## Destination mapping

The candidate maps only to Section 1 (Domain Analysis & Evidence), especially Section 1.1's confirmed closed-candle swing, BOS/CHoCH and anti-look-ahead requirements. It must consume validated, closed-candle data from the destination's approved market-data boundary; it must not acquire data, capture MT5 snapshots, select drawing tools, calculate chart geometry, authorize risk or execute orders. Section 18 owns timeframe-specific profiles; Section 26 owns test methods and evidence.

## Decision

**Technical disposition:** `ADAPT_CANDIDATE` for the isolated structure algorithm only.  
**Register status:** `REVIEW_REQUIRED`; no use is permitted yet.  
**Not selected:** package dependency, MCP server, yfinance feed, FVG fill-state module and liquidity-sweep module.  
**Destination changes:** none. No source code, test, fixture or dependency has been copied or installed.

Before any transfer, the product contract must define tie policy, confirmation index/time, handling of levels already crossed before confirmation, Decimal price types, input validation and exact event semantics. The destination must then receive independent tests for every branch, invalid input, boundaries, closed-candle behavior, suffix pollution/look-ahead, event ordering, replay determinism and mutation resistance. The MIT copyright and permission notice must be preserved in the legally appropriate distribution material if this source is later copied or adapted.

## Follow-up code-level audit — 2026-12-29

The isolated module was re-read in full at the immutable commit above. Additional limitations were confirmed:

1. `find_swings` requires equal-length highs/lows by implication but does not validate it or validate finite/positive prices and OHLC consistency.
2. If a single outside candle qualifies as both a swing high and swing low, the `continue` after appending the high suppresses the low. The product contract has not yet selected a dual-pivot policy; this source silently chooses one.
3. Strict comparisons reject equal-high/equal-low plateaus without a symbol-aware tolerance. Notebook Section 1.1 requires explicit equal-level tolerance based on Tick Size and volatility conditions.
4. `SwingPoint` exposes only the pivot index; the confirmation index/time is implicit in a separate `lookback` argument to `detect_structure`. The output cannot independently preserve the pivot time and the first knowable/confirmed time.
5. The first break while trend is `neutral` is labelled `CHoCH` because the implementation uses `BOS if trend == direction else CHoCH`. A CHoCH requires an established prior structure; this initial-break meaning is not defined by the source and must not be inherited silently.
6. The structure routine consumes the most recent high and low independently; it does not construct and validate the versioned HH/HL/LH/LL alternating structural sequence required by the notebook.
7. Events contain the break index and level but do not bind themselves to a server timestamp, closed-candle status, snapshot identity, algorithm version or tested-pivot confirmation evidence.
8. The dataclasses are mutable and price fields are `float`; `to_dict` returns an unparameterized `dict`. These do not meet the destination's strict type-safety and Decimal price contract.
9. The source test file has seven small hand-built test functions. It does not cover the above invalid-input, dual-pivot, equal-level, initial-break or complete event-lineage contracts, and no CI/coverage report exists in the inspected tree.

The README's claim that the core is free of look-ahead is supported only in the narrow sense that `detect_structure` delays a supplied swing until `pivot.index + lookback <= current_index`. It is not proof of the complete destination contract, nor does it protect other modules automatically.

**Updated disposition:** retain as `ADAPT_CANDIDATE` for the basic causal promotion pattern only. The current review remains `REVIEW_REQUIRED`; no code or tests are approved for transfer.
