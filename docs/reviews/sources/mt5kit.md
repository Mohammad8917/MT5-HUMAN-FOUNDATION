# MT5Kit — source review

**Reviewed:** 2026-12-29  
**Repository:** https://github.com/ArtemVeremienko/mt5kit  
**Immutable source commit:** `871e5fd11aabbd2d1f691f7f305706b6e4887055`  
**License evidence:** MIT; root `LICENSE` blob `595c42edfd7bed80ab0e1a34484fb87379b3c962`  
**Destination:** `Mohammad8917/MT5-HUMAN-FOUNDATION`

## Scope inspected

- `pyproject.toml`, blob `dab042b7d332a0c7bc34759062722ace16403985`
- `be_analyzer/mt5_data.py`, blob `2bc84d07510b566796da4a6112132831612e00a8`
- `tick_size_calculator/calculator.py`, blob `a58c78f7972c39edaa6c058e9f7442b0a80ca178`
- `tick_size_calculator/test_tick_size_calculator.py`, blob `1ac433571a385d181dbe420c42ac4c7d7c1110a8`

## Findings

The manifest declares Python `>=3.14` and pins `metatrader5==5.0.6090`. The inspected adapter imports `MetaTrader5` and directly calls `initialize`, `symbol_info`, `symbols_get`, `copy_ticks_range`, `copy_rates_range` and related API methods. This violates the product's visible-GUI-only MT5 access boundary and is not eligible for transfer.

The tick-size calculator was inspected separately to avoid rejecting an independent algorithm solely because the wider repository contains a forbidden adapter. Its `compute_tick_stats` helper is not a broker tick-size calculator: it averages daily tick-volume counts and divides by preset candle counts. The module itself imports MetaTrader5, NumPy and pandas; numeric handling is float-based; validation is limited; and its tests include mocked MT5 behavior. The output does not satisfy the product's symbol tick-size/price geometry contract and would create an unrelated calculation.

## Ownership and transfer decision

Terminal observation and the MT5 access boundary are owned by Section 2; broker-visible instrument metadata is owned by Section 17; geometry and tick/price mapping are owned by Section 20. MT5Kit cannot replace those contracts and its direct API path is prohibited.

**Decision:** INCOMPATIBLE for product integration. No code, tests, package or dependency was copied.
