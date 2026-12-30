# Third-Party Components, Provenance and License Register

**Status:** Initial register — source license captured; no third-party code or dependency has been approved or copied.  
**Repository:** `Mohammad8917/MT5-HUMAN-FOUNDATION`  
**Register owner:** Project governance; see product notebook section 16.6.  
**Last verified:** 2026-12-29

## 1. Mandatory rules

1. This file is the single central register for third-party provenance, license decisions, obligations and dependency records. Do not duplicate this information across implementation or test files.
2. Do not add project-created provenance metadata, source-repository URLs, upstream commit identifiers, license summaries, attribution blocks or copied-source notes to ordinary implementation files or test files.
3. Do not copy upstream license/provenance information into test code, test names, fixtures, snapshots, comments or test documentation. Tests must verify behavior, not carry provenance records.
4. This no-duplication rule does **not** waive a notice, copyright statement, license text, attribution, source-offer, relinking or other condition that the applicable license legally requires in a distributed artifact or in a particular source file. If such a condition applies to a copied/adapted component, record the exact required placement and implement only that required notice in the legally appropriate location. Do not add blanket notices to unrelated files.
5. A repository-level license declaration is not proof that every file, generated artifact, submodule or dependency has the same license. Check the exact selected paths and their complete dependency closure before approval.
6. A source license copied into this register is evidence and a compliance reference; it does not itself approve copying code, installing a dependency, or distributing a derivative/combined work.
7. No component may be used in the product or its build/distribution unless its record is `APPROVED` or `APPROVED_WITH_OBLIGATIONS` and every applicable obligation has been implemented and verified.
8. Missing evidence, unclear ownership, incompatible terms or an unreviewed dependency means `REVIEW_REQUIRED`; do not infer permission from public availability.

## 2. Status definitions

- `APPROVED`: exact component, version, paths and dependency closure reviewed; no outstanding obligations beyond routine record retention.
- `APPROVED_WITH_OBLIGATIONS`: use is permitted only within the recorded scope and after all listed obligations are implemented and verified.
- `REVIEW_REQUIRED`: evidence or legal/technical review is incomplete; use is not permitted.
- `INCOMPATIBLE`: terms or technical constraints conflict with the product's approved distribution or architecture.
- `REJECTED`: the component is not to be used.

## 3. Source register

### 3.1 NautilusTrader — repository-level license evidence

| Field | Recorded value |
|---|---|
| Component / source | NautilusTrader (repository-level license evidence only) |
| Repository | https://github.com/nautechsystems/nautilus_trader |
| Source ref inspected | `develop` |
| Exact source commit inspected | `5972a4229e8fe4f0db8a4334172ff487b19e6f24` |
| License file | `LICENSE` |
| License file blob SHA-1 | `5550e2db15f239ea8d3cf54bfa3b035eab8d3174` |
| Declared license identifier | `LGPL-3.0-only` |
| License text | GNU Lesser General Public License, Version 3, 29 June 2007 |
| Capture date | 2026-12-29 |
| Intended method | License evidence copied verbatim into this central register; no source code copied |
| Selected source-code paths | None approved at this stage |
| Dependencies / transitive dependencies | Not assessed; no dependency approved |
| File-specific notices and copyright | Must be checked individually for each future candidate path |
| Distribution obligations | Not yet assessed for a selected component or product packaging model; LGPL obligations must be reviewed before any use/distribution |
| Current decision | `REVIEW_REQUIRED` |
| Reason | This is only repository-level license evidence. Candidate files, copyright notices, dependency closure, exact use model and distribution obligations have not been fully reviewed. |

**Important scope limitation:** This entry records the license declared by the inspected NautilusTrader repository and the exact root `LICENSE` file at the commit above. It is not a blanket license clearance for every path in that repository.

**Candidate RSI / ATR / EMA code and tests:** no files are approved by this entry. Each exact implementation file, corresponding test file, copyright notice, license applicability and dependency closure requires a separate component record before any copy/adaptation.

### 3.2 NautilusTrader analysis crate — reviewed for chart-analysis ownership

| Field | Recorded value |
|---|---|
| Component | `nautilus-analysis` crate |
| Source commit | `5972a4229e8fe4f0db8a4334172ff487b19e6f24` |
| README path / blob SHA | `crates/analysis/README.md` / `65ec8c57a3b57b714841ee6192c2a9d7ecaa536a` |
| Cargo manifest / blob SHA | `crates/analysis/Cargo.toml` / `be6e1a65f0f8c5efa18abcace91ad7830030036d` |
| License sidecar / blob SHA | `crates/analysis/LICENSE` / `30cff7403da04711c46979a06f6bf8eb10ee088a` |
| Observed responsibility | Portfolio analysis and performance statistics (return-based, PnL-based and risk measurements); not chart-structure recognition |
| Direct manifest dependencies | `nautilus-core`, `nautilus-model`, `ahash`, `anyhow`, `indexmap`, `log`, `rust_decimal`; optional Python bindings via `pyo3` and `pyo3-stub-gen`; test dependency `rstest` |
| Product ownership comparison | Product chart/market-structure analysis belongs to notebook section 1; risk policy belongs to section 5. Portfolio performance statistics do not establish ownership of Swing/BOS/CHoCH/support/resistance detection. |
| Technical disposition | `REFERENCE_ONLY` for selected statistical concepts pending a specific product requirement; reject wholesale transfer into chart-analysis engine |
| License decision | `REVIEW_REQUIRED`; no code or dependency approved |
| Coverage evidence | No source-repository 100% statement/branch coverage report was established for this crate during this review |
| Destination changes | None |

### 3.3 NautilusTrader RSI / ATR / EMA — algorithm candidates, not approved for transfer

All paths below were inspected at source commit `5972a4229e8fe4f0db8a4334172ff487b19e6f24`. Their implementation files and corresponding Python tests contain explicit LGPL-3.0 license headers. The crate license sidecar is `crates/indicators/LICENSE`, blob SHA `30cff7403da04711c46979a06f6bf8eb10ee088a`; crate manifest `crates/indicators/Cargo.toml`, blob SHA `51c147994c9c6341263aafb5bbc2e5030cf908f2`.

| Candidate | Implementation path / blob SHA | Upstream test path / blob SHA | Named Rust unit tests | Named Python tests |
|---|---|---|---:|---:|
| RSI | `crates/indicators/src/momentum/rsi.rs` / `b8db1e7eca131a866a19890303650b267bfc7f65` | `python/tests/unit/indicators/test_rsi.py` / `fc3c4bd51d90a4af59de2ac245856f27a7951aca` | 17 | 13 |
| ATR | `crates/indicators/src/volatility/atr.rs` / `194461876e28888be00ad91b061afd982fb6fdb6` | `python/tests/unit/indicators/test_atr.py` / `2740a69a445bd745486e60ab68250d8dcc26766` | 20 | 16 |
| EMA | `crates/indicators/src/average/ema.rs` / `cebe75fb54bea0dd3c8c19850c6e9ae8c068e759` | `python/tests/unit/indicators/test_ema.py` / `2c0df05c846a9a3f481ad03a6de1a33b4410f63d` | 14 | 12 |

| Field | Recorded value |
|---|---|
| Observed technical value | Established rolling-indicator implementations with tests for initialization, updates, reset and selected edge cases; ATR includes OHLC true-range handling, RSI includes configurable moving-average plumbing, EMA includes lifecycle and numerical edge tests |
| Product ownership | Candidate indicators belong under the product's analysis owner in notebook section 1; timeframe-specific parameter profiles belong to section 18. They must not be merged into Risk & Policy or chart-geometry ownership. |
| Adaptation concerns | Source APIs use NautilusTrader Rust/model types and internal indicator traits/factories. The crate also depends on `nautilus-core`, `nautilus-model`, `anyhow`, and `strum`; optional Python binding dependencies include `pyo3` and `pyo3-stub-gen`. The complete selected dependency closure and a product-native input contract have not been approved. |
| Test handling | Upstream tests are evidence for behavior only. Do not copy upstream test code into the destination; create independent destination tests. No provenance/license metadata is to be duplicated in destination tests. Legally required notices remain subject to the applicable license. |
| Coverage evidence | The named test counts above are inventory counts only. They are not statement/branch coverage percentages and do not prove 100% coverage or mutation resistance. |
| Technical disposition | `ADAPT_CANDIDATE` for individual algorithms after independent contract, numerical, edge-case and ownership review; not a whole-crate transfer decision |
| License decision | `REVIEW_REQUIRED`; file-specific notices and LGPL distribution/relinking obligations have not been cleared for the product's packaging/distribution model |
| Destination changes | No implementation, tests, dependency or build configuration copied/added |

### 3.4 NautilusTrader Swings indicator — direct transfer rejected for the notebook's confirmed-swing contract

| Field | Recorded value |
|---|---|
| Source path / blob SHA | `crates/indicators/src/momentum/swings.rs` / `c60e0ba0f6ac886299e44959774df2e8f69d5cc9` |
| Source commit | `5972a4229e8fe4f0db8a4334172ff487b19e6f24` |
| Upstream test inventory | 14 named Rust unit tests in the inspected file |
| Product requirement | Notebook section 1.1 requires Swing High/Low confirmation from explicit left/right windows and closed-candle confirmation; provisional points must remain provisional until confirmation |
| Mismatch | Inspected implementation tracks swing direction/length and bounded history; it does not implement the required explicit left/right-window confirmation contract |
| Technical disposition | `REJECTED` for direct transfer; concepts may be studied without copying implementation or tests |
| License decision | `REVIEW_REQUIRED` for any future derivative use; no code or tests approved |
| Destination changes | None |

**Review boundary:** These records document source inspection and technical disposition only. They do not approve LGPL use, do not approve a dependency, and do not authorize copying. No upstream implementation or test file has been copied. Destination implementation and tests remain absent.

### 3.5 Indicator dependency-closure review — RSI / ATR / EMA

| Path | Blob SHA | Why inspected |
|---|---|---|
| `crates/indicators/Cargo.toml` | `51c147994c9c6341263aafb5bbc2e5030cf908f2` | Crate dependency and feature boundary |
| `crates/indicators/src/indicator.rs` | `90eded2b42964a68cca0cfb9c2b86beddc45360c` | Shared Indicator / MovingAverage traits; includes broad Nautilus model data types |
| `crates/indicators/src/average/mod.rs` | `1744cab2e474d28dc41c93b6686fb08ad9256145` | MovingAverageType and factory |
| `crates/indicators/src/average/rma.rs` | `b01a7a391dd2a3fc60e5e77ac8b72a51964a5cee` | Wilder/RMA smoother used by RSI and ATR defaults |
| `crates/indicators/src/average/sma.rs` | `f75af1b7e2e31b5d4cccedccd415637c1d58513e` | Factory-supported smoother |
| `crates/indicators/src/support/mod.rs` | `2876f2cabfa83253c77c941389e04660e324dd8f` | Shared period limit and validation helpers |
| `crates/indicators/LICENSE` | `30cff7403da04711c46979a06f6bf8eb10ee088a` | Crate-level LGPL-3.0 text |
| `crates/indicators/README.md` | `60b8adfe7b210eb26cb7815fdd95b26ada09bc93` | Declared scope and crate feature description |

**Dependency findings:**
- The manifest's direct non-optional dependencies include `nautilus-core`, `nautilus-model`, `anyhow`, and `strum`; Python bindings add optional `pyo3` and `pyo3-stub-gen`. Tests use `proptest` and `rstest`.
- All three selected algorithms are coupled to Nautilus `Indicator` / `MovingAverage` traits and model types (`Bar`, `QuoteTick`, `TradeTick`, `PriceType`). The source crate is not a drop-in standalone algorithm package.
- RSI and ATR use `MovingAverageFactory`. The inspected factory exposes Simple, Exponential, DoubleExponential, Wilder and Hull implementations; retaining the full factory expands the copied source closure beyond the selected RSI/ATR files. A narrower Wilder-only adaptation would change the upstream API/behavioral scope and still requires an independent license decision for every derived source file.
- EMA's raw update recurrence is more isolated, but its source file still imports Nautilus correctness/model contracts and the shared indicator trait. It is not approved as a literal file drop-in.
- `support/mod.rs` declares additional private modules; copying that module merely to reuse `MAX_PERIOD` would pull unrelated support code. Do not copy it for that constant alone.
- No dependency package, crate, source file or upstream test has been added to the destination. No transitive dependency closure is approved.

**Current technical disposition:** EMA is the narrowest algorithm-level adaptation candidate; RSI and ATR remain adaptation candidates only if the product explicitly chooses the smoother variants and defines product-native candle/input contracts. This is not a ranking of indicator usefulness and is not transfer approval. All three remain `REVIEW_REQUIRED` for licensing.

### 3.6 NautilusTrader fixed-risk position sizing — isolated function candidate

| Field | Recorded value |
|---|---|
| Source commit | `5972a4229e8fe4f0db8a4334172ff487b19e6f24` |
| Implementation path / blob SHA | `crates/risk/src/sizing.rs` / `ae614f5635223d00ddc35fb4e561c91dd87dd058` |
| Crate manifest / blob SHA | `crates/risk/Cargo.toml` / `8918ae8f4b9712f12c5b06e14fa18c42ec2c8592` |
| Crate README / blob SHA | `crates/risk/README.md` / `d1c37da936ca194f97832fad789d121044e07a4b` |
| Crate license / blob SHA | `crates/risk/LICENSE` / `30cff7403da04711c46979a06f6bf8eb10ee088a` |
| Named unit test functions | 19 (parameterized cases add further executions; this is not a coverage figure) |
| Function responsibility | Pure fixed-risk position-size calculation; no order submission or execution side effect in this function |
| Observed capabilities | Entry/stop distance, equity and risk fraction, commission, exchange-rate conversion, contract multiplier, inverse instrument handling, hard limit, unit batching/round-down, max quantity and precision-aware quantity conversion |
| Direct source imports | `nautilus_core::correctness`, `nautilus_model::{Instrument, InstrumentAny, Money, Price, Quantity}`, `rust_decimal` |
| Crate dependency warning | The whole risk crate manifest additionally depends on `nautilus-common`, `nautilus-execution`, `nautilus-portfolio`, `nautilus-model`, `nautilus-core` and other packages. Do not transfer the risk crate as a whole; the candidate is only the isolated sizing function and the minimum necessary semantics. |
| Product owner | Notebook section 5 (Risk & Policy). It must not own execution lifecycle, order routing or reconciliation, which remain in section 21. |
| Test evidence | Source tests exercise inverse and linear instruments, long/short, currencies, multiplier, commission, hard limits, batching, invalid values and arithmetic overflow. No verified 100% statement/branch coverage report was obtained. |
| Current disposition | `ADAPT_CANDIDATE`; not approved for copy or adaptation |
| License decision | `REVIEW_REQUIRED`; exact LGPL obligations for this selected file and product distribution model remain unresolved |
| Destination changes | None |

**Required product-specific safety changes before any possible adaptation:**
1. Distinguish an unavailable/unknown exchange rate from a real numeric zero. The source returns zero quantity for an exchange rate of zero; the product must fail closed on missing conversion data and must not silently interpret missing data as zero.
2. Define and validate a bounded risk fraction under the product's explicit Risk & Policy configuration. The inspected function checks that risk is positive but does not impose a product-level upper bound.
3. Map MT5 symbol contract size, tick size/value, digits, account/deposit currency, quote/base currency conversion, volume minimum, volume maximum and volume step using verified terminal-visible/broker-provided specifications allowed by the product notebook. Do not assume Nautilus instrument fields map one-to-one.
4. Define the semantics of `unit_batch_size`, rounding direction, minimum tradable volume and quantity precision explicitly. Verify that the result never exceeds the configured loss budget after rounding.
5. Reject stale, missing, contradictory or invalid account/instrument inputs. A zero result must be distinguishable from an invalid/unavailable calculation and must never itself authorize an order.
6. Keep this component as a calculation only. It cannot grant live-trading permission, choose the trading mode, bypass Risk & Policy, activate Emergency Stop, or call the Execution Gateway.

**Boundary decision:** This candidate belongs only to Risk & Policy section 5. It is not an execution adapter, order manager, broker connector or permission engine. No order execution is implied or approved by this record.

### 3.7 TA-Lib Python wrapper — strongest Python-runtime dependency candidate found in this comparison

| Field | Recorded value |
|---|---|
| Component | TA-Lib Python wrapper |
| Repository | https://github.com/TA-Lib/ta-lib-python |
| Exact source commit | Release tag `v0.8.4` resolves to `47f855c53b4174350a369e3bc4722f15a888ed29`; the later inspected `master` commit is `a3567beb2e8b2763aa6356edc4a5e82ce8a79226`. All selected manifest, license, setup, workflow and test file blob SHAs were verified identical at the release tag and inspected master commit. |
| Package version in `pyproject.toml` | `0.8.4` |
| License file / blob SHA | `LICENSE` / `bac52bae9c40e69c198372b87b7e22b410c06b64` |
| License identifier | BSD-2-Clause (verified from the file text) |
| Project manifest / blob SHA | `pyproject.toml` / `bb32ce0d35daae5d7f45a40c6b589bf2894d01e9` |
| Build script / blob SHA | `setup.py` / `4e457b9c6043cf2d9dafcca08e6c3cb071861cae` |
| Runtime dependency | NumPy |
| Build dependencies | setuptools, Cython, NumPy and CMake |
| Python support evidence | Manifest declares Python `>=3.9` and classifiers through 3.15; main test workflow runs Python 3.13, 3.14 and 3.15 (also 3.14t/3.15t) on Ubuntu |
| Windows evidence | Published release `v0.8.4` (2026-12-05) includes Windows x64 wheels for CPython 3.13, 3.14 and 3.15. Exact asset SHA-256 values: cp313 `8f55e26d89b7853616f6245988a8763b99f9b7ac9aa33b377229e5d70dbbcf83`; cp314 `5d448accf8ade14fe0c0815fde9700d0665923c7cacf509d7569717ef0119e0f`; cp315 `b4f01f741bbdfda37b05bba74ff383e1a2bc29adea62129e1a87d26f0b94553c`. Release: https://github.com/TA-Lib/ta-lib-python/releases/tag/v0.8.4. The workflow builds Windows x64, x86 and ARM64 wheels, but CPython wheel tests are skipped on Windows (`CIBW_TEST_SKIP: cp*`). Thus exact x64 wheel artifacts exist for all three production Python versions; passing Windows runtime tests are still unproven. |
| Algorithm API | EMA, RSI, ATR and other indicators through NumPy arrays; optional pandas/Polars wrappers; streaming handles are provided for supported functions |
| Product owner | Analysis algorithms belong to section 1; timeframe-specific parameter profiles belong to section 18. This dependency must not own screenshot acquisition, visual interpretation, risk policy or order execution. |
| Technical disposition | `DEPENDENCY_CANDIDATE`; no dependency approved or installed |
| License decision | `REVIEW_REQUIRED` pending final dependency and distribution review |
| Destination changes | None |

**Pinned C-library dependency and its separate license record:**

| Field | Recorded value |
|---|---|
| Component | TA-Lib C library, bundled and statically built by the Python wrapper |
| Exact release tag / commit | `v0.8.4` / `999194af94408cd9399193e9f68b10d9440514f1` |
| Root license path / blob SHA | `LICENSE` / `59655ee2b5b40e6f298768e94955ef1c08596baf` |
| License identifier | BSD-3-Clause (verified from exact release license text) |
| Source archive integrity pin in wrapper | SHA-256 `e8f8f5a61e6b0981d2314485d5151660735828ba461fbd7ebced1d1312edcae3` |
| Build behavior | Wrapper's setup script downloads the pinned C source release when no local source is supplied, verifies the SHA-256, builds static C libraries, and links them into the extension. A final product build must use a pinned, pre-fetched source/wheel so the user's installation is not dependent on a network fetch. |

**Upstream test inventory (named test functions only):**

| Test file | Blob SHA | Named functions |
|---|---|---:|
| `tests/test_func.py` | `d40a442845e6b20f4a0fc087438019ef4b63f42d` | 28 |
| `tests/test_stream.py` | `223e30f6938289c80b21b77e7c574de11a327c4d` | 19 |
| `tests/test_threads.py` | `aa6a27295bd9cf350ebfc9e4d18073e6daa1880d` | 9 |
| `tests/test_abstract.py` | `b6729a1853e933b1fd4c4f8b2c080fb7b7e7a46e` | 23 |

The inspected tests include function binding/input validation, NaN and empty-input handling, RSI/EMA behavior, unstable-period mapping, streaming-vs-batch comparisons, streaming warm-up/peek/update/advance/copy boundaries, multi-output behavior, concurrency and settings changes. ATR is included in parameterized unstable-period and streaming coverage. These counts are not a statement/branch coverage report.

**Important review findings and remaining gates:**
1. The wrapper is a closer runtime match than the Rust-only candidates because the product's notebook defines a Windows desktop product with Python 3.13–3.15 as its production runtime. The notebook explicitly excludes Android as a product target.
2. The wrapper's main test workflow runs on Ubuntu, not Windows. Windows wheel build jobs exist, but CPython tests are skipped there. Before approval, the exact wheel must be installed and exercised on each supported Windows/Python version in the destination CI.
3. The wheel workflow excludes tests matching `RSI` and `threading` in its wheel-test command. The separate Linux main test workflow runs the full test suite, but the reason and impact of this wheel-test exclusion must remain visible; do not describe the wheel workflow as a full Windows or full RSI validation.
4. The C library exposes global unstable-period settings. The wrapper has concurrency tests and tests that prevent unsafe settings changes while live stream handles exist. Product integration must not mutate process-global unstable-period settings during normal multi-symbol/multi-timeframe operation. Use explicit per-call parameters and a controlled initialization policy; verify concurrency and lifecycle boundaries independently.
5. The library calculates values from caller-supplied arrays; it does not provide MT5 data, read hidden terminal state, or submit orders. It may only be called after the product's permitted chart/data acquisition path has supplied validated inputs.
6. The TA-Lib C API consumes and returns C `double` values; the Python wrapper uses NumPy arrays. This is not a Decimal engine. The product notebook section 12 requires Decimal for price values and sensitive financial calculations. Before any use, define a narrow numeric boundary: do not use TA-Lib results directly as order prices, money amounts, risk calculations or execution quantities; if an indicator returns a price-valued result (for example EMA/ATR), explicitly convert, quantize to the verified symbol tick size and prove acceptable error bounds. If the required Decimal accuracy cannot be demonstrated, keep that algorithm in a Decimal-native product implementation and use TA-Lib only as a differential reference.
7. The package exposes many indicators beyond the three candidates. The product adapter must expose only the explicitly approved algorithms and parameters; it must not become a second indicator registry or a duplicate analysis owner.
6. No upstream 100% statement/branch coverage report was identified. The destination must still implement its own 100% statement and branch coverage, strong assertions, edge/error tests and mutation checks as required by sections 13 and 26.
7. Do not copy upstream tests into the destination. Use them as behavior evidence and write independent destination tests. Preserve both BSD license notices in the product's legally appropriate distribution materials if the dependency is eventually approved.

**Decision:** This is the current leading dependency candidate for EMA/RSI/ATR because it fits the Python runtime and uses permissive BSD licenses. It is still `REVIEW_REQUIRED`, not approved. No source code, package, wheel, C library or test has been copied or installed.

**Exact TA-Lib C algorithm and reference-test paths at release commit `999194af94408cd9399193e9f68b10d9440514f1`:**

| Algorithm | Canonical C implementation / blob SHA | C reference test / blob SHA |
|---|---|---|
| RSI | `src/ta_func/ta_RSI.c` / `0d17ff328bc094aa57bf3a272dd10b3b9315243c` | `src/tools/ta_regtest/ta_test_func/test_rsi.c` / `f0dd0cf0cf055f0bb11b65aab5c859676f346077` |
| ATR | `src/ta_func/ta_ATR.c` / `435bd44466cc66a13ac818b5739ab1f132fe2813` | C regression harness uses the release's general TA function/regression suite; no separate ATR-only test file was selected in this review |
| EMA | `src/ta_func/ta_EMA.c` / `bf467515086309d0b02bf66211eccec5055433a0` | `src/tools/ta_regtest/ta_test_func/test_ema_variation.c` / `d8e1c92011256d345d6d4e6ef00e811a73421712` |

The exact C source documents RSI's Wilder gain/loss smoothing and ATR's Wilder averaging. EMA's default initialization uses an SMA seed; the library also exposes a separate first-bar seed variation. These are distinct calculation contracts and must be fixed in the product's indicator specification before comparing expected values. The source paths and reference tests are evidence only; none are approved for copying.

### 3.7.1 NumPy runtime dependency of the TA-Lib Python wrapper — dependency closure not yet cleared

| Field | Recorded value |
|---|---|
| Component | NumPy runtime dependency (candidate version for compatibility review only; not selected or locked) |
| Repository | https://github.com/numpy/numpy |
| Exact release tag / commit | `v2.6.0` / `58ae584403051dcd2056843dab10787c4647df74` |
| Release date | 2026-12-28 |
| Root license / blob SHA | `LICENSE.txt` / `25784aa10df37635b7f6a1f87781b767dabcff4d` |
| Project manifest / blob SHA | `pyproject.toml` / `3215eca83b93a958147d0f788133560354be3a99` |
| Declared license expression for source-built wheel | `BSD-3-Clause AND 0BSD AND MIT AND CC0-1.0` |
| Runtime role | NumPy arrays and C API required by TA-Lib Python wrapper |
| Python support declared | `>=3.12`, with classifiers for Python 3.13, 3.14 and 3.15 |
| Current decision | `REVIEW_REQUIRED`; no NumPy version selected, locked, installed or approved |

**Bundled-wheel license warning:** NumPy's own manifest states that PyPI wheels include vendored OpenBLAS under BSD-3-Clause and BSD-3-Clause-Attribution, and libgfortran under GPL-3.0-with-GCC-exception (with a platform-specific exception noted by NumPy). The source-built wheel license expression alone therefore does not describe the complete license set of a PyPI wheel. The exact Windows wheel's bundled-library inventory and all included license texts must be inspected before the product bundles or redistributes it.

**Compatibility warning:** The TA-Lib Python wrapper's release wheel is built separately from the NumPy version chosen by the destination. ABI compatibility with the final locked NumPy version must be tested on Python 3.13, 3.14 and 3.15 on Windows. The existence of a TA-Lib wheel does not prove that every future NumPy wheel version is compatible.

**Decision:** NumPy is a necessary runtime dependency of the TA-Lib Python-wrapper candidate, but its exact version and binary license closure remain open. This record is not an approval to install or distribute it.

### 3.8 `greyblake/ta-rs` — comparative candidate rejected for product integration

| Field | Recorded value |
|---|---|
| Repository | https://github.com/greyblake/ta-rs |
| Exact inspected commit / date | `ecd65d85def675e578ddd3c7187fff2b6fad28fc` / 2022-10-21 |
| Package version / license | `ta 0.5.0` / MIT |
| Manifest / blob SHA | `Cargo.toml` / `08b4107c399dff0262b81d9d63b4c24bd57cae25` |
| License / blob SHA | `LICENSE` / `af938af00c3159e088c38b7c3a672d6569d26be7` |
| CI / blob SHA | `.travis.yml` / `53f7090ac4100839293be8c6ee5b55f0eef8ec2c` |
| RSI / ATR / EMA implementation SHAs | RSI `5da5d1fc48862dd0d85bef0bc5d954c38a59f61f`; ATR `2892ef517da80bf40c20b168f12ab7d0b582ebc2`; EMA `3cfa1a3839e8c75ec0880c7c3ac43797d5595f2d` |
| Test evidence | Indicator-local tests exist, but `tests/test.rs` says integration tests are TODO and contains only a serde smoke test; CI is legacy Travis and does not establish modern destination compatibility or 100% coverage |
| Technical mismatch | RSI seeds gains/losses with artificial 0.1 values and uses EMA; EMA seeds from the first input; ATR uses EMA smoothing. These initialization/smoothing semantics differ from the selected Nautilus Wilder-default behavior and must not be silently treated as equivalent. |
| Decision | `REJECTED` for direct dependency/copy in the current product; no code or dependency approved |

### 3.9 `bukosabino/ta` — comparative candidate rejected for current runtime baseline

| Field | Recorded value |
|---|---|
| Repository | https://github.com/bukosabino/ta |
| Exact inspected commit / date | `a890410710a6e483c9ba08da7f3dd5089e4b9dff` / 2026-03-18 |
| Package version / license | `ta 0.11.0` / MIT |
| Manifest / blob SHA | `setup.py` / `1ca4f56dd3e16248569fc943df65d8acf72ca8e1` |
| License / blob SHA | `LICENSE` / `96fbf93fe23a71129c9b78befb8364ce125b3093` |
| Runtime dependencies | NumPy and pandas |
| Compatibility evidence | Setup classifiers only declare Python 3.6 and 3.7; test requirements pin NumPy 1.21.5 and pandas 1.3.5; CircleCI's active workflow runs Python 3.6 while newer Python jobs are commented out |
| Test evidence | Unit tests compare indicator outputs against stored CSV reference data, but the inspected CI does not prove Python 3.13–3.15 compatibility or 100% statement/branch coverage |
| Decision | `REJECTED` as a current production dependency; no code or dependency approved |

**Comparative conclusion:** The current best path is to continue evaluating the official TA-Lib Python wrapper as a BSD-licensed dependency candidate, not to copy NautilusTrader's LGPL implementation by default. This is a technical shortlist only. The wrapper remains unapproved until Windows wheel/runtime evidence, full dependency closure, product data contracts, global-state isolation and destination acceptance tests are complete.

### 3.10 `nardew/talipp` — comparative incremental-indicator candidate, reference-only

| Field | Recorded value |
|---|---|
| Repository | https://github.com/nardew/talipp |
| Exact inspected commit / date | `f65d5460d61e32ea3e3ae265d3b8fc4c664b06b5` / 2025-09-09 |
| Package version | `2.7.0` |
| License / blob SHA | `LICENSE` / `8703aafc4fed20663e2193155aaf750ec179f557` (MIT) |
| Package setup / blob SHA | `setup.py` / `978938c31435f9b8c615788a72f3f50dee3ff3f7` |
| Runtime dependencies | `requirements.txt` is empty at the inspected commit |
| EMA implementation / blob SHA | `talipp/indicators/EMA.py` / `123ef42148652a5f23533e3dd93981e414fcf38d` |
| ATR implementation / blob SHA | `talipp/indicators/ATR.py` / `142864b6630ff9f037ffe38673ddb7f7560bcf76` |
| RSI implementation / blob SHA | `talipp/indicators/RSI.py` / `c2a9fc72e963605934f08c3c804f248742069f3f` |
| Test paths / blob SHAs | EMA `test/test_EMA.py` / `7ea10a9be6a06950777db9fef59e664e0e6f822e`; ATR `test/test_ATR.py` / `f50320f07485bd1be732140bf16faa3ec10fd821`; RSI `test/test_RSI.py` / `0555e014d500ee25e09f00ed406aab1a82182767` |
| CI / blob SHA | `.github/workflows/unit_testing.yml` / `8e311c1db285752590a354db928156bba9b31175` |
| CI coverage | Windows, Linux and macOS matrix with Python through 3.13; Python 3.14 and 3.15 are not in the inspected matrix. No statement/branch coverage gate is configured. |
| Observed strengths | Pure-Python incremental indicator base; update/delete/purge behavior; no declared runtime dependency; individual tests for EMA, ATR and RSI |
| Observed limitations | Algorithm inputs/outputs are typed as `float`; shared base uses `Any`; no Decimal-native contract. The three indicator test files each contain four named tests, largely numeric smoke and generic lifecycle assertions, not a demonstrated 100% statement/branch suite. |
| Formula differences requiring caution | ATR seeds its first True Range from the first bar's high-low and emits on a different warm-up boundary than TA-Lib's previous-close-based lookback. RSI's initialization sequence also differs from the TA-Lib C implementation. Do not treat outputs as interchangeable without an independent formula decision and differential tests. |
| Technical disposition | `REFERENCE_ONLY` for incremental update/lifecycle concepts; no direct copy or dependency approved |
| License decision | MIT text captured as evidence only; no component approved |
| Destination changes | None |

**Decision:** Talipp is a useful comparison for pure-Python incremental state handling, but its float-only contract, older Python test matrix, limited per-indicator assertions and formula/warm-up differences make it weaker than the current TA-Lib dependency candidate for production indicator calculations. It is not selected for transfer.

### 3.11 DaruFinance Quant Research Framework — rejected for direct product transfer; research reference only

| Field | Recorded value |
|---|---|
| Repository | https://github.com/DaruFinance/quant-research-framework |
| Exact inspected commit | `9418295328632fbd73759b895cf137eed43f8303` |
| Release / package version at inspected commit | `0.7.6` |
| Root license / blob SHA | `LICENSE` / `510b65ff8a535ccf8e648c3135f77a5e2cf3680d` (Apache-2.0) |
| Project manifest / blob SHA | `pyproject.toml` / `7b20595ba2bcd455c98ff7dc448f914c9e5293d3` |
| CI workflow / blob SHA | `.github/workflows/parity.yml` / `6bc185e8fb1d4a65534a38c3e0385cb310126950` |
| CI Python matrix | Python 3.10, 3.11 and 3.12 on Ubuntu, macOS and Windows; no evidence in this workflow for the product's Python 3.13–3.15 production matrix |
| Indicator reference / blob SHA | `backtester/indicators.py` / `e963d5227485c2b0dfda3b0364884dad73744009` |
| Look-ahead test infrastructure / blob SHA | `backtester/invariants.py` / `b3ae62ab056d46dfe12897716b0cc58cc90ddace`; property tests `tests/test_invariants_property.py` / `4eee2306d4c15f7533920aeb5c534f66675ab981` |
| Runtime dependencies | pandas, numpy, scipy, matplotlib, numba, pytz and requests; optional extras add xarray, pyarrow and statsmodels |
| Observed strengths | Walk-forward evaluation, robustness scenarios, paired Python/Rust parity checks, and a suffix-pollution pattern for testing registered functions against future-data leakage |
| Material limitations | Main engine is concentrated in a very large `backtester/__init__.py`; indicator helpers use pandas/float semantics; the invariant registry is global mutable state and uses `Any`; CI does not match the product's Python baseline. The suffix-pollution harness only covers registered functions and does not itself prove every algorithm causal. No destination-relevant 100% statement/branch coverage evidence was identified. |
| Product overlap | Backtesting/execution/optimisation is not a new owner in the current notebook scope; research validation concepts may inform Section 26, but must not create a second Analysis or Execution owner |
| Intended method | Reference-only for selected research/testing concepts; no source code, tests or dependencies copied |
| Current decision | `REJECTED` for direct/adapted product integration at this time |
| Reason | Runtime matrix mismatch, broad dependency footprint, oversized monolithic engine and lack of a directly transferable component that fits the product's ownership boundaries. |

### 3.12 ArtemVeremienko MT5Kit — incompatible operational integration

| Field | Recorded value |
|---|---|
| Repository | https://github.com/ArtemVeremienko/mt5kit |
| Exact inspected commit | `871e5fd11aabbd2d1f691f7f305706b6e4887055` |
| Project manifest / blob SHA | `pyproject.toml` / `dab042b7d332a0c7bc34759062722ace16403985` |
| Root license / blob SHA | `LICENSE` / `595c42edfd7bed80ab0e1a34484fb87379b3c962` (MIT) |
| Runtime declaration | `requires-python = ">=3.14"`; manifest pins `metatrader5==5.0.6090` |
| Direct MT5 adapter inspected | `be_analyzer/mt5_data.py` / `2bc84d07510b566796da4a6112132831612e00a8` |
| Isolated tick-statistics candidate | `tick_size_calculator/calculator.py` / `a58c78f7972c39edaa6c058e9f7442b0a80ca178`; tests `tick_size_calculator/test_tick_size_calculator.py` / `1ac433571a385d181dbe420c42ac4c7d7c1110a8` |
| Observed conflict | The adapter imports `MetaTrader5` and invokes `initialize`, `symbol_info`, `symbols_get`, `copy_ticks_range`, `copy_rates_range` and related APIs. This is incompatible with the notebook's visible-GUI-only MT5 access boundary. |
| Isolated algorithm assessment | The tick-statistics function still lives in a module importing MetaTrader5, NumPy and pandas; it calculates average daily tick-volume divided by preset candle counts, not broker tick size or a verified price/geometry tick. It uses float conversions, weak input validation and mock-heavy tests. It does not satisfy a distinct product requirement or justify extracting a new dependency. |
| Intended method | No operational use; no code, tests or dependencies copied |
| Current decision | `INCOMPATIBLE` for product integration |
| Reason | Direct conflict with the approved MT5 access boundary; the apparently isolated tick-statistics helper is not a suitable independent component. |

### 3.13 joshyattridge/smart-money-concepts — rejected for causal market-structure use

| Field | Recorded value |
|---|---|
| Repository | https://github.com/joshyattridge/smart-money-concepts |
| Exact inspected commit | `1b62fd6c41e1f508e7ed76831a039fa4c82d42f6` |
| Package version | `0.0.27` |
| Root license / blob SHA | `LICENSE` / `f9dd4604dfcd3994e35dd78db3c405b802325995` (MIT text; copyright line names NeuralNine) |
| Package setup / blob SHA | `setup.py` / `1fde03e03eb481221af38ad374877edbc5721c73`; setup author names Joshua Attridge, so copyright/ownership provenance requires clarification before any use |
| Main implementation / blob SHA | `smartmoneyconcepts/smc.py` / `110759cc8e063773f4905d437f15932534e7f3b4` |
| Test / blob SHA | `tests/unit_tests.py` / `464540b1793c1d402f3a8fa7960a7c51565fe724` |
| CI workflow / blob SHA | `.github/workflows/unittest.yaml` / `4df79b242755fcf7ccc52cbc3f95ab643c25d1f7` |
| Runtime dependencies | pandas >=2.0.2, numpy >=1.24.3 and numba >=0.58.1 |
| CI evidence | Ubuntu only, Python 3.8; setup labels project status as Planning. No product-runtime or 100% statement/branch coverage evidence. |
| Algorithm finding | Swing detection uses a symmetric window containing future candles and writes the pivot label at the historical pivot index. BOS/CHoCH logic scans later candles and backfills events to earlier indices. This is retrospective output, not a causal live-event stream. |
| Test evidence | Tests compare batch outputs against stored EURUSD CSV result files and include a short early-data check; they do not prove that events become available only at their real confirmation candle. |
| Intended method | Rejected as a source for live product integration; algorithm concepts may be compared, not copied |
| Current decision | `REJECTED` |
| Reason | Non-causal/backfilled output conflicts with Section 1.1's confirmed closed-candle and anti-look-ahead requirements; runtime CI is obsolete for this product and ownership evidence is inconsistent. |

### 3.14 AkhileshSelvan/smc-mcp — market-structure algorithm adaptation candidate; not approved

| Field | Recorded value |
|---|---|
| Repository | https://github.com/AkhileshSelvan/smc-mcp |
| Exact inspected commit | `719862b404ec4bd4d52b3bfa4c39ef0c034bb654` |
| Package version | `0.1.0` |
| Root license / blob SHA | `LICENSE` / `2e5e3445f3e2c13942c396c4d1478f39474c61e9` (MIT; Copyright (c) 2026 Akhilesh) |
| Project manifest / blob SHA | `pyproject.toml` / `011d4efc25e237d3649a65a8ff3d15ce68a9e2fe` |
| Selected market-structure implementation / blob SHA | `src/smc_mcp/smc/structure.py` / `389f90f1c8e09f81e9f13786b5a03260d7c9c4b6` |
| Test file / blob SHA | `tests/test_smc.py` / `e78a72d2d011c9af79174a08f6a2ec2482c53857` |
| Runtime dependencies declared by package | mcp[cli], yfinance, pandas and numpy; the selected `structure.py` implementation itself imports only Python standard-library modules |
| CI / coverage evidence | No CI workflow appears in the inspected repository tree. The test file contains seven small hand-built tests; no Python 3.13–3.15 matrix or statement/branch coverage report was identified. |
| Technical strengths | Pure-Python symmetric fractal swing detection; `detect_structure` promotes a swing only after `pivot_index + lookback <= current_index`, and records the break at the current confirmation candle rather than backdating the event. This is a useful causal design pattern for the Section 1.1 contract. |
| Required adaptation | Convert price types and outputs to the product's Decimal-native price contract; validate equal input lengths, finite/valid OHLC values, lookback bounds, swing ordering/index/type and event invariants; make confirmed-at time/index explicit; resolve ties and same-candle high/low policy; add closed-candle and suffix-pollution tests, edge/error tests, property tests and mutation testing. |
| Non-transferable adjacent modules | `find_liquidity_sweeps` currently considers a prior pivot without delaying its use until fractal confirmation; `find_fair_value_gaps` scans future bars to report retrospective fill state. Neither may be copied as a live causal implementation without redesign. |
| Overlap assessment | Only the base structure algorithm belongs under Section 1. It must not own Snapshot acquisition (2.2), timeframe profiles (18), visual tool selection (19), geometry (20), risk (5) or execution (21). |
| Intended method | `ADAPT_CANDIDATE` for the isolated structure algorithm only; no dependency or adjacent SMC module selected |
| Current decision | `REVIEW_REQUIRED` |
| Reason | Technical promise is established for further adaptation study, but exact product input/output contracts, complete destination tests, file-specific rights review and required MIT notice placement are not yet implemented. No source code, tests or package has been copied or installed. |

### 3.15 PerryAlex-hub/trading-bot — causal pivot design reference; code transfer rejected

| Field | Recorded value |
|---|---|
| Repository | https://github.com/PerryAlex-hub/trading-bot |
| Exact inspected commit | `105fe231b9e625cc89bae8fac4d2a1fe0c2e9060` |
| Manifest package version | `0.1.0` |
| Manifest / blob SHA | `pyproject.toml` / `8212859c76e015be54cf025a5399b5b0bc5ccc27` |
| CI workflow / blob SHA | `.github/workflows/ci.yml` / `7a3cc475647b60eeed9e80489fc028e60b67c753` |
| Selected implementation / blob SHA | `src/tradingbot/analysis/structure.py` / `71d6651392e6ae193cb85248ef9b10a6b3de1ff5` |
| Selected tests / blob SHA | `tests/test_structure_patterns.py` / `14882d2c76ee27857d9c10b9554c0db4e86fd073` |
| License evidence | No root `LICENSE` file or license declaration was found in the inspected tree/manifest; permission to copy/adapt/distribute is not established. |
| Runtime / CI | Python `>=3.11`; inspected CI runs Python 3.12 on Ubuntu only. |
| Technical strengths | Swing object separates pivot index from confirmation index; a separate `confirmed_swings` accessor prevents use before confirmation; relevant test module exercises structure patterns and delayed confirmation. |
| Limitations | Float price model; NumPy/Pandas and project indicator/model dependencies; no matching 3.13–3.15 production matrix or Windows CI evidence. |
| Destination mapping | Confirmation-time design is relevant to Section 1.1; no source code/test transfer allowed without a verified license. |
| Intended method | Reference-only for the pivot-time versus confirmation-time concept |
| Current decision | `REJECTED` for code/test transfer |
| Reason | No license permission established; numeric and runtime contracts do not match the destination. No code, tests or dependencies copied. |

### 3.16 aeyea59ai-hub/CLA223 — Decimal-native structural-analysis reference; code transfer rejected

| Field | Recorded value |
|---|---|
| Repository | https://github.com/aeyea59ai-hub/CLA223 |
| Exact inspected commit | `f17a24b2b8f549c45d922803f82aa37ee268bd66` |
| Branch at inspection | `claude/compassionate-noether-3wx3dv` |
| Manifest package version | `0.1.0-M4` |
| Manifest / blob SHA | `pyproject.toml` / `cc9be8b86e837f16f3b77654bcb1796c4aac1a00` |
| CI workflow / blob SHA | `.github/workflows/ci.yml` / `adc1e434bd95b4e993425698daa5f3b26c77cc4d` |
| Selected implementation / blob SHA | `packages/analytics/structure.py` / `45c82563cd519bc2e230787663dbc7bf19f888b4` |
| Selected tests / blob SHA | `tests/unit/test_structure.py` / `d5c76afa84834bb92a52f1632452e477d11aad9f` |
| License evidence | No root `LICENSE` file or license declaration was found in the inspected tree/manifest; permission to copy/adapt/distribute is not established. |
| Runtime / CI | No declared runtime dependencies; pytest is a test extra. CI matrix is Python 3.11 and 3.12 on Ubuntu only. |
| Technical strengths | Decimal pivot prices, immutable/slotted records, separate confirmation index, explicit dual-pivot ambiguity, and focused tests for plateau ties, delayed confirmation, same-bar dual pivots, BOS crossing, established-structure CHoCH and future-bar append invariance. |
| Limitations | Broad multi-feature module (pivots, BOS/CHoCH, displacement, OB, FVG, sweeps, Fibonacci); domain-specific crypto futures rules and thresholds; Python matrix does not match product. The commit message's test count is not a statement/branch coverage report. |
| Destination mapping | Selected test *concepts* can inform an independently authored Section 1.1 suite; its implementation and business thresholds are not product requirements. |
| Intended method | Reference-only for independent test design concepts |
| Current decision | `REJECTED` for code/test/dependency transfer |
| Reason | No license permission established; module scope and source domain are not suitable for direct transplant. No code, tests, fixtures or dependencies copied. |

### 3.17 Khaymat/pyvsmc — causal swing/structure reference; source transfer rejected

| Field | Recorded value |
|---|---|
| Repository | https://github.com/Khaymat/pyvsmc |
| Exact inspected commit | `47f39c53a80635c94c78401a6f6c4ab4007f177c` |
| Package version | `0.3.7` |
| Manifest / blob SHA | `pyproject.toml` / `654f32484e50bb38bff77f7322e0b1d1c6a5cd5d` |
| License / blob SHA | `LICENSE` / `c559a8d9ecf8aaaec029df671444f9ec6d7b805c` (MIT) |
| Selected implementation | `src/pyvsmc/swings.py` / `8abfd9aec8aee869e557a114f825a8f7a6562a2a`; `src/pyvsmc/structure.py` / `45d4592a10b86ca27fa1e41b75b3a5ce0cd61b80` |
| Selected tests | `tests/test_causality.py` / `06b2443c0053e8a5aa75ec8a91c4203846cc9321`; `tests/test_swings.py` / `9f83ec968fad6d32dd4383a8fedeec1ff340f91b`; `tests/test_structure.py` / `4477ba26a6044de522f37e00acc39b8019da72b2` |
| Runtime declaration | Python `>=3.10`; classifiers through Python 3.13 only |
| CI evidence | No `.github/workflows` workflow in the inspected recursive tree; no Python 3.14/3.15 or Windows CI proof |
| Runtime dependencies | NumPy `>=1.24.0`, Polars `>=0.20.0` |
| Technical strengths | Delayed swing consumption via `confirm_lag`; prefix/suffix causality tests compare full-history output at bar `t` with prefix output through `t` for several analysis outputs |
| Material limitations | Float64 coercion; no Decimal-native price contract; no full candle/Snapshot/timeframe provenance in result records; incomplete product-grade OHLC/time validation; injected swing masks have a different confirmation-lag default and require care; upstream tests are not proof of full statement/branch coverage |
| Product overlap | Only confirmation-lag and prefix-invariance test concepts map to Section 1.1 and Section 26; bundled FVG/liquidity/order-block/zones/Polars features must not create parallel owners |
| Intended method | `REFERENCE_ONLY` for causal promotion and prefix-invariance test design |
| Current decision | `REJECTED` for source, test, fixture and dependency transfer at this stage |
| Reason | Decimal, provenance, validation, Python matrix, Windows CI and product-contract gaps. MIT permission exists but does not override technical incompatibility. No source code, tests or dependencies copied or installed. |

### 3.18 kayasolomon/market-structure-engine — causal structure reference; source transfer rejected

| Field | Recorded value |
|---|---|
| Repository | https://github.com/kayasolomon/market-structure-engine |
| Exact inspected commit | `426b99fe9bfd09a09544759b99f5c77c82246e05` |
| Package version | `0.1.0` |
| Manifest / blob SHA | `package.json` / `c7e262793a37a040d11cb126c26873588b85cceb` |
| License / blob SHA | `LICENSE` / `34ccb48b0b39c1e95e99542681ee68f411429aec` (MIT) |
| Selected implementation | `src/fractals.ts` / `80d1ecb36f88caf2dd51485236f041ee36c7ddac`; `src/engine.ts` / `a8d7424810200735888612d6d6cc2523c215e47e`; `src/types.ts` / `1d5643c5987ce67fa3149bd90e9ea70b54287811` |
| Selected tests | `test/fractals.test.ts` / `723ceab260a2879ab2bc29b4d71b882116a5bb0d`; `test/engine.test.ts` / `9a5d7e4fa168ac9ce360579d5c6817cf246e04eb`; `test/invariants.test.ts` / `17366beb2135d2db43765efe6ac7a87dff9026db` |
| Runtime | TypeScript / Node >=20; no Python or Windows CI workflow in inspected tree |
| Dependencies | Runtime implementation is dependency-free; TypeScript/Vitest are development tooling |
| Technical strengths | Explicit pivot index/time and confirmation index; incremental API; batch/incremental parity; prefix invariance tests; first break from undetermined is BOS; one-break-per-level; detector can emit both high and low for a wide candle |
| Material limitations | JavaScript `number`, not Decimal; incomplete OHLC/time/Snapshot validation; no confirmation timestamp or source lineage; strict plateau policy is unapproved; dual-pivot output has no ambiguity marker and engine processes high then low; wickMode uses candle direction to resolve dual-level pierces; no complete protected-swing or product event lifecycle contract |
| Intended method | `REFERENCE_ONLY` for causal confirmation, state-transition and invariant-test patterns |
| Current decision | `REJECTED` for source, test, fixture and dependency transfer |
| Reason | TypeScript rather than Python, numeric and provenance gaps, unresolved product semantics and no relevant Python/Windows validation evidence. MIT permission does not override technical mismatch. No code/tests/dependencies copied or installed. |

### 3.19 coding-kitties/PyIndicators — swing-structure implementation rejected

| Field | Recorded value |
|---|---|
| Repository | https://github.com/coding-kitties/PyIndicators |
| Exact inspected commit | `f4c0d26548e37c187e01f199072817231738622f` |
| Package version | `0.22.0` |
| Manifest / blob SHA | `pyproject.toml` / `dbcfde3b7e7e17fa63797e47f7a4d5843ab53bec` |
| License / blob SHA | `LICENSE` / `d16ea31bdd6e2f2e4411347b8ae4faff67592e93` (MIT) |
| Selected implementation / blob SHA | `pyindicators/indicators/swing_structure.py` / `e6b52f243ed8d70be3f96ac7b461e50484a71dc1` |
| Test workflow / blob SHA | `.github/workflows/test.yml` / `c4ab4d7d6ec343350dc988d903313a404fb08bcd` |
| CI matrix | Ubuntu, macOS and Windows; Python 3.10, 3.11 and 3.12 only |
| Runtime dependencies | pandas, polars, numpy, scipy, pyarrow, scikit-learn |
| Concrete defects | Docstring says strict extrema, implementation uses `>= max` / `<= min`, so plateaus may generate multiple pivots; same-row high and low can both be true but one shared structure label is overwritten by the later low branch; prices are cast to float |
| Coverage evidence | Workflow runs Coverage but comments out coverage upload and has no 100% statement/branch gate |
| Intended method | `REJECTED` for source, test and dependency transfer |
| Reason | Confirmed implementation/documentation mismatch, dual-pivot label collision, float conversion, broad dependencies and Python-version matrix gap. MIT permission does not override technical defects. No code/tests/dependencies copied or installed. |

## 4. Captured upstream license text

The following text is copied verbatim from NautilusTrader's root `LICENSE` file at the source commit recorded above. It is preserved as source evidence; do not edit the license text.

```text
                   GNU LESSER GENERAL PUBLIC LICENSE
                       Version 3, 29 June 2007

 Copyright (C) 2007 Free Software Foundation, Inc. <https://fsf.org/>
 Everyone is permitted to copy and distribute verbatim copies
 of this license document, but changing it is not allowed.

  This version of the GNU Lesser General Public License incorporates
the terms and conditions of version 3 of the GNU General Public
License, supplemented by the additional permissions listed below.

  0. Additional Definitions.

  As used herein, "this License" refers to version 3 of the GNU Lesser
General Public License, and the "GNU GPL" refers to version 3 of the GNU
General Public License.

  "The Library" refers to a covered work governed by this License,
other than an Application or a Combined Work as defined below.

  An "Application" is any work that makes use of an interface provided
by the Library, but which is not otherwise based on the Library.
Defining a subclass of a class defined by the Library is deemed a mode
of using an interface provided by the Library.

  A "Combined Work" is a work produced by combining or linking an
Application with the Library.  The particular version of the Library
with which the Combined Work was made is also called the "Linked
Version".

  The "Minimal Corresponding Source" for a Combined Work means the
Corresponding Source for the Combined Work, excluding any source code
for portions of the Combined Work that, considered in isolation, are
based on the Application, and not on the Linked Version.

  The "Corresponding Application Code" for a Combined Work means the
object code and/or source code for the Application, including any data
and utility programs needed for reproducing the Combined Work from the
Application, but excluding the System Libraries of the Combined Work.

  1. Exception to Section 3 of the GNU GPL.

  You may convey a covered work under sections 3 and 4 of this License
without being bound by section 3 of the GNU GPL.

  2. Conveying Modified Versions.

  If you modify a copy of the Library, and, in your modifications, a
facility refers to a function or data to be supplied by an Application
that uses the facility (other than as an argument passed when the
facility is invoked), then you may convey a copy of the modified
version:

   a) under this License, provided that you make a good faith effort to
   ensure that, in the event an Application does not supply the
   function or data, the facility still operates, and performs
   whatever part of its purpose remains meaningful, or

   b) under the GNU GPL, with none of the additional permissions of
   this License applicable to that copy.

  3. Object Code Incorporating Material from Library Header Files.

  The object code form of an Application may incorporate material from
a header file that is part of the Library.  You may convey such object
code under terms of your choice, provided that, if the incorporated
material is not limited to numerical parameters, data structure
layouts and accessors, or small macros, inline functions and templates
(ten or fewer lines in length), you do both of the following:

   a) Give prominent notice with each copy of the object code that the
   Library is used in it and that the Library and its use are
   covered by this License.

   b) Accompany the object code with a copy of the GNU GPL and this license
   document.

  4. Combined Works.

  You may convey a Combined Work under terms of your choice that,
taken together, effectively do not restrict modification of the
portions of the Library contained in the Combined Work and reverse
engineering for debugging such modifications, if you also do each of
the following:

   a) Give prominent notice with each copy of the Combined Work that
   the Library is used in it and that the Library and its use are
   covered by this License.

   b) Accompany the Combined Work with a copy of the GNU GPL and this license
   document.

   c) For a Combined Work that displays copyright notices during
   execution, include the copyright notice for the Library among
   these notices, as well as a reference directing the user to the
   copies of the GNU GPL and this license document.

   d) Do one of the following:

       0) Convey the Minimal Corresponding Source under the terms of this
       License, and the Corresponding Application Code in a form
       suitable for, and under terms that permit, the user to
       recombine or relink the Application with a modified version of
       the Linked Version to produce a modified Combined Work, in the
       manner specified by section 6 of the GNU GPL for conveying
       Corresponding Source.

       1) Use a suitable shared library mechanism for linking with the
       Library.  A suitable mechanism is one that (a) uses at run time
       a copy of the Library already present on the user's computer
       system, and (b) will operate properly with a modified version
       of the Library that is interface-compatible with the Linked
       Version.

   e) Provide Installation Information, but only if you would otherwise
   be required to provide such information under section 6 of the
   GNU GPL, and only to the extent that such information is
   necessary to install and execute a modified version of the
   Combined Work produced by recombining or relinking the
   Application with a modified version of the Linked Version. (If
   you use option 4d0, the Installation Information must accompany
   the Minimal Corresponding Source and Corresponding Application
   Code. If you use option 4d1, you must provide the Installation
   Information in the manner specified by section 6 of the GNU GPL
   for conveying Corresponding Source.)

  5. Combined Libraries.

  You may place library facilities that are a work based on the
Library side by side in a single library together with other library
facilities that are not Applications and are not covered by this
License, and convey such a combined library under terms of your
choice, if you do both of the following:

   a) Accompany the combined library with a copy of the same work based
   on the Library, uncombined with any other library facilities,
   conveyed under the terms of this License.

   b) Give prominent notice with the combined library that part of it
   is a work based on the Library, and explaining where to find the
   accompanying uncombined form of the same work.

  6. Revised Versions of the GNU Lesser General Public License.

  The Free Software Foundation may publish revised and/or new versions
of the GNU Lesser General Public License from time to time. Such new
versions will be similar in spirit to the present version, but may
differ in detail to address new problems or concerns.

  Each version is given a distinguishing version number. If the
Library as you received it specifies that a certain numbered version
of the GNU Lesser General Public License "or any later version"
applies to it, you have the option of following the terms and
conditions either of that published version or of any later version
published by the Free Software Foundation. If the Library as you
received it does not specify a version number of the GNU Lesser
General Public License, you may choose any version of the GNU Lesser
General Public License ever published by the Free Software Foundation.

  If the Library as you received it specifies that a proxy can decide
whether future versions of the GNU Lesser General Public License shall
apply, that proxy's public statement of acceptance of any version is
permanent authorization for you to choose that version for the
Library.

```

### 4.2 SMC-MCP — MIT License text (source evidence only; component not approved)

Source: `AkhileshSelvan/smc-mcp`, immutable commit `719862b404ec4bd4d52b3bfa4c39ef0c034bb654`, root `LICENSE`, blob SHA `2e5e3445f3e2c13942c396c4d1478f39474c61e9`. The following text was retrieved verbatim. Recording it does not approve copying or adaptation; Section 3.14 remains `REVIEW_REQUIRED`.

```text
MIT License

Copyright (c) 2026 Akhilesh

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 5. Per-component review template

Create one record per independently selected component or inseparable component group. Do not use a repository-wide approval as a substitute.

| Field | Required evidence |
|---|---|
| Component name and type | Exact library, file, test, tool, asset or other component |
| Copyright holder / author | Exact notice in the selected file or authoritative source |
| Source repository and URL | Canonical upstream location |
| Version / tag / immutable commit | Exact immutable revision |
| Selected paths | Exact source and test paths; blob SHA for each |
| Retrieval and review date | Dates and reviewer |
| Use method and scope | COPY / ADAPT / dependency / reference-only / rejected |
| Local modifications | Exact summary and patch reference |
| License identifier and version | SPDX identifier where verified; preserve original notice |
| File-level license evidence | Header, sidecar, exception, or other applicable terms |
| Dependency closure | Direct and transitive dependencies, versions, licenses and notices |
| Obligations | Copyright, attribution, LICENSE/NOTICE, source availability, relinking, installation information and distribution conditions, as applicable |
| Required notice placement | Exact artifact/file/location required by the license; no blanket duplication |
| Overlap assessment | Existing owner and responsibility in the product notebook |
| Independent destination tests | Commands, environment, assertions, coverage and mutation evidence |
| Decision and rationale | One of the defined statuses, with reviewer and date |

## 6. Change-control rule

Update this register before introducing any third-party code, dependency, tool, asset or copied/adapted test into the repository or its build/distribution. Keep implementation and test files free of duplicated provenance records, except for notices that the applicable license specifically requires. Re-check the register before release and whenever a component, version, dependency, license or distribution model changes.
