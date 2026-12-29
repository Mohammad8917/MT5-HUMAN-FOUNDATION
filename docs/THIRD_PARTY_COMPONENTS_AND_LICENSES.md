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
