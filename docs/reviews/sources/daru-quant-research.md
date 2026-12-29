# Daru Quant Research Framework — source review

**Reviewed:** 2026-12-29  
**Repository:** https://github.com/DaruFinance/quant-research-framework  
**Immutable source commit:** `9418295328632fbd73759b895cf137eed43f8303`  
**Package version:** `0.7.6`  
**License evidence:** Apache-2.0; root `LICENSE` blob `510b65ff8a535ccf8e648c3135f77a5e2cf3680d`  
**Destination:** `Mohammad8917/MT5-HUMAN-FOUNDATION`

## Scope inspected

- `pyproject.toml`, blob `7b20595ba2bcd455c98ff7dc448f914c9e5293d3`
- `.github/workflows/parity.yml`, blob `6bc185e8fb1d4a65534a38c3e0385cb310126950`
- `backtester/indicators.py`, blob `e963d5227485c2b0dfda3b0364884dad73744009`
- `backtester/invariants.py`, blob `b3ae62ab056d46dfe12897716b0cc58cc90ddace`
- `tests/test_invariants_property.py`, blob `4eee2306d4c15f7533920aeb5c534f66675ab981`
- The complete recursive tree at the inspected commit (260 entries; not all entries are candidates for transfer).

## Findings

The project provides useful research patterns: walk-forward evaluation, stress scenarios, Python/Rust parity, and a registry-driven suffix-pollution test that checks whether registered functions' earlier outputs change when future OHLC values are corrupted.

The inspected CI matrix is Python 3.10, 3.11 and 3.12 on Ubuntu, macOS and Windows. The destination requires stable Python 3.13, 3.14 and 3.15. The project manifest declares pandas, NumPy, SciPy, Matplotlib, Numba, pytz and requests, with additional optional dependencies. Its primary engine is concentrated in a very large `backtester/__init__.py`; the small indicator helpers use pandas/float semantics. The invariant helper uses a global mutable registry and `Any`. Its suffix-pollution approach only tests registered functions and is not, by itself, a universal proof of causality. No destination-relevant 100% statement/branch coverage report was identified.

## Ownership and transfer decision

The backtesting, optimisation and execution engine is not a missing owner in the destination notebook. Analysis evidence is owned by Section 1; timeframe-specific configuration by Section 18; execution by Section 21; test method and coverage by Section 26. Copying Daru's engine would introduce broad responsibilities, dependencies and architecture that the notebook does not assign to this product.

**Decision:** REJECTED for direct/adapted product integration. Retain only the general research concepts as reference material. No source code, tests, dependency or data fixture was copied.
