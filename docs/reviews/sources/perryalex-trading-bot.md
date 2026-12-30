# PerryAlex-hub/trading-bot — source review

**Reviewed:** 2026-12-29  
**Repository:** https://github.com/PerryAlex-hub/trading-bot  
**Immutable source commit:** `105fe231b9e625cc89bae8fac4d2a1fe0c2e9060`  
**Manifest package version:** `0.1.0`  
**Destination:** `Mohammad8917/MT5-HUMAN-FOUNDATION`

## Scope inspected

- `pyproject.toml`, blob `8212859c76e015be54cf025a5399b5b0bc5ccc27`
- `.github/workflows/ci.yml`, blob `7a3cc475647b60eeed9e80489fc028e60b67c753`
- `src/tradingbot/analysis/structure.py`, blob `71d6651392e6ae193cb85248ef9b10a6b3de1ff5`
- `tests/test_structure_patterns.py`, blob `14882d2c76ee27857d9c10b9554c0db4e86fd073`
- Full recursive tree at the inspected commit (97 entries).

## Findings

The strongest relevant design feature is that each swing stores both its pivot `index` and `confirmed_index`; the module explicitly warns that a pivot is not knowable when it forms. `confirmed_swings` is a separate filter for as-of decisions. The test suite contains a substantial structure/pattern test module and specifically documents delayed pivot availability and causal use.

However, no root `LICENSE` file or license declaration was found in the inspected tree/manifest. No permission to copy, adapt or redistribute the implementation or tests has therefore been established. The CI workflow runs only Python 3.12 on Ubuntu; the destination requires stable Python 3.13–3.15 and a separate 3.16 pre-release lane. The implementation uses NumPy/Pandas and imports the project's indicator/model layers; it is not a minimal standalone Decimal-native component. Price fields are float-based.

## Destination mapping and decision

The explicit separation of pivot time and confirmation time is a useful reference for Section 1.1 and its anti-look-ahead tests. The code itself is not eligible for transfer because licensing permission is not established, its numeric model does not match the Decimal price contract, and its dependencies/ownership are not a clean fit.

**Decision:** REJECTED for code and test transfer; reference-only for the pivot-time/confirmation-time design concept. No code, tests, fixtures or dependencies copied.
