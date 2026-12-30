# Section 1.1 market-structure contract gaps — review note, not an approved product specification

**Review date:** 2026-12-29  
**Destination baseline:** `main` at the commit immediately before this note's creation  
**Notebook authority at destination baseline:** `docs/product/PRODUCT_CAPABILITIES_NOTEBOOK.md`, blob `0a95dc8963f19c2093aff198ce336a89490c92e9` (commit `3fa7625d76cc468cf29b61e4b18c3e59505ef592`)  
**Scope:** Section 1.1, with ownership cross-check against Sections 11.1, 18, 20.1, 26.1–26.3 and Appendix A.5–A.7.

> This is a gap-analysis and test-planning note only. It does not amend the product notebook, settle unspecified trading semantics, approve a third-party component, or authorize implementation. The product notebook remains the sole authority.

> **Historical-scope notice:** Sections 1–4 record the initial review and source/test analysis as of the 2026-12-29 review baseline. Their unresolved-decision labels and proposed next steps are historical, not statements of current product status or current blockers. Subsequent decisions and corrections are recorded in Sections 6–12. For current product semantics and decision status, the Notebook and Decision Register are authoritative; this note must not be used by itself to infer current implementation readiness.

## 1. Confirmed notebook requirements

Section 1.1 requires:
- Every analytical result to bind to a specific terminal/broker/symbol/timeframe Snapshot, with receive time, candle time, candle-closed state, field provenance and algorithm/parameter version.
- Swing High/Low to use explicit left/right confirmation windows; a point remains provisional until the required right-side candles close.
- HH/HL/LH/LL and trend/Range to be derived from confirmed, versioned structural points using explicit rules.
- BOS/CHoCH to retain reference level, prior structure, direction, event time and break rule; close-through must be distinguished from wick-only movement.
- Equal High/Low tolerance to be explicit and appropriate to symbol Tick Size and volatility.
- Liquidity Sweep to be described as a possible price pattern, not proof of hidden orders or actual liquidity.
- FVG and zones to have explicit versioned definitions and event-traceable lifecycle.
- Later data must not change what was knowable at an earlier decision time; anti-look-ahead and repaint tests are required.
- Insufficient, conflicting or invalid evidence must produce uncertainty/No-Signal, not fabricated certainty.

Ownership cross-check:
- Section 1.1 owns analysis semantics, swing confirmation and anti-look-ahead rules.
- Section 18 owns timeframe-specific profiles and parameters; it must not redefine the base algorithm.
- Section 20.1 consumes the analytical point and preserves its geometry, Snapshot and confirmation status; it must not define another swing algorithm.
- Section 26 owns test methods, coverage and evidence; it does not own the analytical semantics.
- Section 11.1 confirms these boundaries. No new analysis engine, geometry engine or timeframe owner should be introduced.

## 2. Unresolved contract decisions before implementation

| ID | Contract gap | Why it blocks safe implementation | Required product decision |
|---|---|---|---|
| MS-01 | Left/right pivot windows and defaults | A pivot's first knowable time depends on the exact right window. | Define the base rule in Section 1.1; let Section 18 supply versioned per-timeframe values without changing the base meaning. |
| MS-02 | Equal-high/equal-low tolerance | Exact float equality or a fixed pixel threshold is not symbol-aware. | Define tolerance using verified Tick Size plus a documented volatility component; define rounding and boundary behavior. |
| MS-03 | Same-candle dual pivot / outside bar | OHLC does not reveal whether the high or low occurred first. Silently keeping one side invents an order. | Choose whether to preserve both as ambiguous and exclude them from ordered structure, or another explicit deterministic policy. Never infer intrabar order from OHLC alone. |
| MS-04 | Plateau/tie handling | Strict inequalities can reject all equal plateaus; asymmetric rules can choose one bar. | Define whether a plateau creates no pivot or a deterministic representative, and how the equal-level tolerance applies. |
| MS-05 | Consecutive same-kind pivots | HH/HL/LH/LL requires a stable rule for replacing or retaining consecutive highs/lows. | Define replacement, ordering and confirmation-time behavior before deriving the alternating chain. |
| MS-06 | Initial structure break | A first break while no trend is established cannot automatically be called a CHoCH. | Define an initial-break/unknown-state result separately; CHoCH must require an established prior structure if that is the intended meaning. |
| MS-07 | BOS threshold and event de-duplication | “Close beyond level” needs exact equality/tick boundary and repeated-close behavior. | Define strict/inclusive boundary, any tick/volatility buffer, tested pivot identity, level consumption/re-arming and one-event-per-break semantics. |
| MS-08 | Protected swing for CHoCH | A generic last-low/last-high is not necessarily the protected pivot of an established trend. | Define which confirmed pivot is protected, when it changes, and how opposite BOS is distinguished from CHoCH. |
| MS-09 | Closed-candle and timestamp semantics | Bar index alone is not a stable event identity and an unfinished candle can repaint. | Define server-time convention, unique ordered bar identity, closed-candle gate, pivot time and confirmation time. |
| MS-10 | Historical Snapshot and algorithm lineage | A price level without data/version lineage cannot be replayed or audited. | Bind each result to Snapshot/data identity, terminal/broker/symbol/timeframe, algorithm version, profile version and parameter set. |
| MS-11 | No-data/invalid-data behavior | Empty, unequal, unordered or malformed OHLC can create false structure or runtime errors. | Define fail-closed validation and explicit No-Signal/invalid-evidence result. |
| MS-12 | FVG and Sweep as-of lifecycle | Retrospective fill/sweep labeling can leak later bars into earlier outputs. | Define detection/confirmation/mitigation event times and ensure each state is computed only as of the requested Snapshot. |

## 3. Source comparison — implications

### SMC-MCP

The isolated `structure.py` is the strongest currently reviewed *licensed* source candidate for a small causal promotion pattern. Its `detect_structure` delays a supplied swing until `pivot.index + lookback <= current_index`. It is not a ready-made product algorithm: it uses float, omits explicit confirmation metadata in the swing record, suppresses a same-candle low if the same candle is a high, lacks complete input validation and labels an initial break from neutral as CHoCH. The adjacent liquidity module uses a prior pivot based on pivot index without delaying use until confirmation. Only the narrow structure file remains an adaptation candidate; no package, adapter, MCP server, data feed or adjacent module is selected.

### CLA223 and PerryAlex trading-bot

These sources provide useful examples of confirmation-index modeling and tests for dual pivots, plateaus, BOS threshold transitions and future-bar append invariance. Neither has a license file or manifest license declaration in the inspected immutable revision. Their code and tests are therefore not transferable. Their product-specific thresholds and specifications are not requirements for this project.

### NautilusTrader and TA-Lib

NautilusTrader remains `REVIEW_REQUIRED` under LGPL-3.0-only; no user decision authorizing that license has been made. TA-Lib remains a candidate for indicator calculation/reference only, with unresolved NumPy license closure, Windows runtime proof and Decimal precision boundary. Neither is needed to define the Section 1.1 market-structure contract.

## 4. Independent destination test plan — to be specified before code

The destination tests must be written against the approved product contract, not copied from upstream tests. Minimum cases:

1. Valid pivot with exact left/right boundaries; insufficient history; first and last eligible indices.
2. Confirmation is unavailable before the rightmost required candle closes and available exactly at its close.
3. Appending future candles does not alter any previously confirmed pivot/event; changing only bars after a historical decision time cannot change that decision.
4. Open/in-progress candle is excluded from confirmed output.
5. Equal highs/lows: below, at and above tolerance; tick-size changes; volatility-boundary changes; Decimal quantization boundaries.
6. Flat plateaus and repeated equal levels according to the approved policy.
7. Same-candle dual pivot/outside bar according to the approved ambiguity policy.
8. Consecutive highs/lows, replacement, confirmation ordering and alternating-chain invariants.
9. HH/HL, LH/LL, mixed structure and insufficient evidence; UNKNOWN/No-Signal must remain explicit.
10. Initial break with no established trend; bullish/bearish BOS; CHoCH only against an established protected structure.
11. Close-through versus wick-only break; exact threshold equality; gap-through; repeated closes beyond a consumed level; re-arming after a new confirmed level.
12. Multiple candidate levels, duplicate/contradictory inputs and event ordering.
13. Unequal array lengths, empty input, invalid lookback, NaN/Infinity, non-positive prices where prohibited, invalid OHLC ordering, duplicate/out-of-order timestamps and malformed bar identity.
14. Decimal-only price boundary: reject float ingress where the product contract requires Decimal; preserve exact tick quantization and avoid hidden float round-trips.
15. Deterministic replay from the same Snapshot and algorithm/profile versions.
16. Snapshot, broker, symbol, timeframe, candle timestamp, closed state, pivot time, confirmation time and tested-level identity remain attached to every emitted event.
17. Property-based and mutation tests for comparison direction, boundary conditions, confirmation lag, event de-duplication and fail-closed paths.

Coverage target is 100% Statement and Branch for testable code under Section 26.1; no hidden exclusions. Coverage is not a substitute for meaningful assertions, property tests, mutation tests or replay evidence. CI must use actual Python 3.13, 3.14 and 3.15 runtimes, plus the separate 3.16 pre-release lane; Windows-specific evidence is required where relevant.

## 5. Historical disposition at the 2026-12-29 review baseline — superseded

> **Historical record only.** Every status and stop condition in this section describes the destination baseline reviewed on 2026-12-29, as identified in the review metadata above. None of these entries states the current product contract, current source approval, current implementation status, or current next action. Later controlled changes are recorded in Sections 6–12. For current product semantics and decision status, the canonical Product Capabilities Notebook and Market Structure Decision Register take precedence. This section must not be used by itself to assess present implementation readiness.

**Statuses at that historical baseline:**

- Product contract: `INCOMPLETE` — at that baseline, decisions MS-01 through MS-12 were not all specified in the notebook.
- SMC-MCP source: `REVIEW_REQUIRED` — at that baseline, it was an adaptation candidate only and was not approved for copying.
- CLA223 / PerryAlex: `REJECTED` for source/test transfer because license permission was missing in the reviewed revisions.
- Implementation: `NOT_STARTED` at that baseline.
- Third-party code/dependencies copied in this review work stage: none.
- Tests run in the destination at that baseline: none; no runtime source was available to test.

**Historical stop rule:** At the reviewed baseline, implementation and executable acceptance tests for behavior with unresolved product semantics were blocked until the corresponding semantics were approved in the canonical notebook. This was a baseline-specific restriction, not a permanent prohibition after later approvals. Test planning and review of independently specified behavior could continue. This report does not itself authorize implementation; present readiness must be assessed per capability against the current canonical documents and the applicable explicit approvals.

---

## 6. Status addendum — 2026-12-30

This note remains a historical gap analysis against the destination baseline recorded above; it is not the current product specification and does not override the product notebook or the decision register.

Subsequent controlled documentation changes address part of the previously identified gaps:

- **Data Snapshot ownership:** the product notebook now separates semantic result-to-snapshot binding (Section 1.1), technical Data Snapshot identity/provenance (Section 17.7), and visual Image Snapshot validation (Section 2.2). MS-10 digest/canonicalization and computation-identity details remain unresolved by design.
- **MS-12 profile ownership:** Section 18.1 now requires explicit, versioned FVG profile fields for the middle-candle direction rule and closed-bar expiration count. No default or allowed direction mode is invented; unset/invalid fields block a definitive FVG result.
- **MS-12 Sweep:** the decision register records the conservative wick excursion/reclaim conditions, rejects Gap-open cases as wick sweeps, and does not treat BODY_SWEEP as an independently provable OHLC event. Sweep re-arming remains dependent on MS-07.
- **Approval provenance:** the decision register now marks historical approvals whose exact source reference was not persisted. No synthetic approval IDs, timestamps or references have been created.
- **Implementation and tests:** implementation remains NOT_STARTED; the new acceptance criteria are requirements for future destination tests, not evidence that tests have run.

Implementation remains `NOT_STARTED` for the work recorded in this review. This is not a claim that every MS-01–MS-12 contract remains incomplete: later decisions have closed some previously identified gaps, as detailed in Sections 7–9. Remaining blockers are capability-specific and are exactly those still marked open in their owning entries in the canonical Market Structure Decision Register; the full semantic contract of MS-03 remains `NOT_APPROVED`. This addendum records documentation alignment only and does not authorize implementation.


## 7. Public-source research and contract refinement — 2026-12-30

This addendum records source learning, not source approval or code transfer. The destination remains documentation-only for this work item; no third-party implementation, dependency, or test file was copied.

| Public source | Inspected revision / files | Useful engineering lesson | Limit / disposition |
|---|---|---|---|
| [joshyattridge/smart-money-concepts](https://github.com/joshyattridge/smart-money-concepts) | 1b62fd6c41e1f508e7ed76831a039fa4c82d42f6; smartmoneyconcepts/smc.py, tests/unit_tests.py, README | Common FVG geometry, EQH/EQL and previous-period level terminology; reference datasets for deterministic output comparison. | MIT, but the swing routine uses forward-window data to identify pivots and the tests compare full-series outputs; this is not by itself proof of causal as-of behavior. REFERENCE_ONLY; no direct copy. |
| [kayasolomon/market-structure-engine](https://github.com/kayasolomon/market-structure-engine) | 426b99fe9bfd09a09544759b99f5c77c82246e05; src/engine.ts, src/fractals.ts, test/invariants.test.ts, test/engine.test.ts | Explicit confirmation lag, closed-bar updates, prefix-property tests and batch/incremental equivalence. | MIT, but a young, low-adoption repository; its chosen market semantics are not product requirements. REFERENCE_ONLY. |
| [kayasolomon/poi-liquidity-detector](https://github.com/kayasolomon/poi-liquidity-detector) | 951304b33c71ad6fedcabf957de6ab40134d5670; src/fvg.ts, src/detector.ts, test/fvg.test.ts, test/sweeps.test.ts, test/invariants.test.ts | Exact creation-bar exclusion, closed-bar lifecycle tests, sweep-versus-break cases, prefix property, and batch/incremental parity. | MIT, but new and low-adoption; detector state mutates existing objects and its lifecycle is simpler than this product contract. Test-design reference only; no direct copy. |
| [weston-boyd/quant-backtest-engine](https://github.com/weston-boyd/quant-backtest-engine) | 4c7a908a1f7c647a53c1d6e17dd2c6ef188283e1; docs/architecture.md, engine.py, fills.py | OHLC intrabar ambiguity is explicit; conservative ERROR is preferable to silently inventing an order/path. Deterministic execution assumptions are documented. | MIT; it is an execution simulator, not a market-structure authority. REFERENCE_ONLY. |
| [weston-boyd/market-data-toolkit](https://github.com/weston-boyd/market-data-toolkit) | c72a3f80ea31916b38bd8e07bad1de7ac1ce03fe; validation, integrity and normalization modules | Input validation, timestamp ordering, duplicate detection and explicit data-quality errors. | MIT; repository is small and contains generated cache artifacts in its tree. REFERENCE_ONLY; no source transfer. |

### 7.1 Rules adopted from the research

- A detector's output must be prefix-stable: a run truncated at bar n must equal the full run's outputs knowable by bar n. This is a destination acceptance property, not evidence that any upstream repository proves our product.
- Batch and incremental processing must produce equivalent event histories for the same ordered closed-bar input and exact profile.
- A creation/confirmation bar must not also be treated as a later lifecycle observation for the entity it creates.
- OHLC does not reveal the order of High and Low or a continuous path between them. Ambiguous cases remain ambiguous; they are not resolved using a guessed path.
- Public SMC definitions and parameter defaults are examples only. No public repository's ATR multiplier, swing window, tolerance, expiration count, or Sweep semantics are imported as a product default.
- Source test results, repository popularity and MIT licensing do not prove compatibility, correctness, or acceptance in the destination. No code was copied, so no dependency or third-party code registration was created by this addendum.

### 7.2 Current contract disposition

The MS-07 dependency statement in Section 6 is a historical snapshot of the earlier review state. It is superseded by this addendum and the current canonical MS-12 text: MS-07 owns Swing break lifecycle only; each other level family owns its own validity cycle. No global MS-07 dependency remains.

- MS-02 now has a deterministic proposed Decimal/Tick/ATR tolerance formula, a fixed-anchor non-chaining cluster rule, and explicit ambiguity handling. Numeric profile values and product approval remain open.
- MS-07 now has a deterministic proposed Swing break threshold formula, exact boundary comparison and a distinct Swing validity cycle. Numeric profile values and product approval remain open.
- MS-12 now explicitly excludes the FVG creation candle from post-creation lifecycle evidence; defines FVG direction-rule enum semantics and expiration counting; enumerates Sweep-eligible point-level families and excluded zones; replaces ambiguous direction with sweep_side; and defines a logical cycle-consumption key.
- MS-10 still owns final canonicalization/serialized identifiers. No hash or identifier format was invented.
- MS-03 remains NOT_APPROVED. No intrabar order is inferred from OHLC.
- The formulas and family lifecycle rules added here are proposals for product approval, not retroactive approvals. No numeric parameter values have been fabricated.
- Implementation remains NOT_STARTED; no destination tests were run. The acceptance criteria are requirements for future implementation and test evidence, not proof of execution.


## 8. Documentation alignment follow-up — 2026-12-30

This addendum records a narrow documentation alignment update. It does not close MS-03, approve numerical profile values, or authorize implementation.

- Section 1.1 now states the confirmed conservative constraint: when intrabar order is not evidenced, no order is inferred and dependent structural/event outputs remain unresolved.
- Section 18.1 now names the two independent MS-01 profile keys, `swing_left_window_bars` and `swing_right_window_bars`, as required positive integers with no hidden defaults or cross-timeframe fallback. Their numeric values remain open.
- Section 26.3 now includes explicit acceptance cases for MS-01 profile validation, MS-02 anchor ambiguity and the limited MS-03 no-inferred-order constraint. These remain test requirements; no implementation or test execution is claimed.
- MS-02 now scopes the Anchor guard to an actually unprovable ordering among the same-kind Swing members required for the cluster. A High/Low ordering ambiguity inside one candle alone does not block a same-kind EQH/EQL cluster when its member order is otherwise established. Confirmed swings remain independent seeds only while their own required same-kind ordering is unresolved.
- The MS-03 status wording now distinguishes the confirmed interim no-order constraint from the still-unapproved full semantic contract. Event identity, Snapshot representation and any ambiguity-resolution mechanism remain open.

No algorithm, numeric default, canonical digest, identifier format, third-party code or dependency was added. Implementation remains NOT_STARTED.


## 9. Cross-contract audit — MS-03 / MS-04 / MS-05 — 2026-12-30

This is a documentation audit only. It does not choose unresolved product semantics or authorize implementation.

### 9.1 MS-04 — current Plateau contract and historical approval provenance

The Decision Register records that “Option C” was approved historically, but the exact approval reference was not persisted. The historical scope of that option therefore cannot be independently reconstructed from the approval record alone. This is a provenance limitation; it is not evidence that the current written MS-04 contract is undefined.

For current review and acceptance, the authoritative basis is the explicit MS-04 contract in Notebook Section 1.1 and its corresponding Decision Register entry. That contract defines Plateau as an independent interval entity; requires at least two consecutive valid closed candles with exact equality after Tick normalization; sets no fixed maximum length; uses the independent MS-01 left/right confirmation windows; distinguishes the occurrence interval from confirmation time; retains all members without selecting a representative timestamp; keeps High-Plateau and Low-Plateau identities independent even when they share candle members; prohibits automatic merge/split/deduplication and Plateau-to-Swing conversion; and does not treat an incomplete Snapshot as proof that an open Plateau ended.

The missing historical reference must remain recorded as a provenance limitation. It must not be used to reopen these currently defined rules, nor may the label “Option C” be used to infer additional semantics beyond the written contract.

### 9.2 MS-04 — remaining MS-03 and provenance interfaces (not open Plateau-definition items)

The Plateau-definition items listed below are already specified and must not be reported as open MS-04 decisions: exact Tick equality independent of MS-02 tolerance; minimum length of two and no fixed maximum; High/Low representation and independent identities; MS-01-derived confirmation windows; occurrence interval versus confirmation time; no representative timestamp; no automatic merge/split/deduplication; and no automatic Plateau-to-Swing conversion.

The remaining open work is limited to interfaces that MS-04 does not own:
- MS-03 must determine only how High/Low observations on a dual-pivot candle relate to Observation/Pivot-candidate/Event identity, and which downstream ordering relations are genuinely provable. It must not redefine Plateau membership, equality, interval or confirmation rules.
- If a downstream projection requires an ordering or event identity that MS-03 has not established, that dependent projection remains unresolved; the already-defined Plateau evidence and membership are not discarded.
- MS-09/MS-10 must supply the applicable candle-time, Snapshot and revision/provenance contracts. MS-04 does not define a parallel timestamp, Snapshot or digest model.

Accordingly, MS-03, MS-09 or MS-10 may block only the dependent identity, ordering or lineage use-case. They do not reopen the defined MS-04 Plateau contract, and Section 18 must not add Plateau parameters to compensate for an unresolved interface.

### 9.3 MS-05 — defined same-kind evidence contract and remaining MS-03 interface

The current MS-05 contract is defined; the following are not open MS-05 decisions:
- Every confirmed same-kind Swing, whether weaker, equal or more extreme than its predecessor, is retained as an independent immutable evidence item. A later Swing does not delete, replace or mutate an earlier one.
- MS-05 does not select a global representative or “active/strongest” Swing. Selection of a Swing for a particular use belongs to that consumer; Protected Swing selection remains with MS-08.
- Same-kind occurrence order is based on the Pivot candle's provable occurrence order, not confirmation, arrival or processing order. Confirmation determines when evidence becomes available.
- Comparison is against the immediately preceding same-kind Swing in provable occurrence order. Strictly higher/lower prices receive the applicable HH/LH/HL/LL relation; exact equality receives `EQUAL_TO_PREVIOUS_SAME_KIND`; the first item has no comparison label; uncertain order or price remains `UNRESOLVED`.
- Corrections and retractions use explicit revision/`supersedes`/`retracts` lineage; historical as-of results are not silently rewritten.

The remaining MS-03 interface is narrower: a dual-pivot candle may expose both High and Low observations, but MS-03 must determine their Observation/Pivot-candidate/Event mapping and must not invent an intrabar order between them. A consumer may not turn those two roles into a temporally ordered sequence merely because both are present. Where the required event identity or ordering cannot be proven, only the dependent projection remains unresolved; the MS-05 evidence-retention and comparison rules remain in force.

The unresolved choice of a Protected Swing is an MS-08 consumer decision, not an MS-05 representative-selection gap and not an MS-03 responsibility. Technical Snapshot/revision identity details remain coordinated with MS-09/MS-10; they do not reopen MS-05's already-defined preservation and comparison semantics.

### 9.4 Cross-contract invariants

1. Occurrence time and confirmation time remain separate; output must be causal and as-of the decision time.
2. A shared candle/Snapshot does not prove shared event identity, separate level identity or separate validity cycles.
3. Evidence retention and sequence/representative selection are separate responsibilities.
4. OHLC field order, array order, processing order and arrival order cannot resolve unknown intrabar order.
5. Historical corrections create traceable revisions; they do not silently rewrite prior decisions.
6. Section 18 supplies values only after Section 1.1 has defined the base semantics and boundary cases.

### 9.5 Acceptance-criteria status — corrected against the canonical notebook

The previous statement that Section 26.3 lacked MS-04/MS-05 acceptance criteria is stale and is superseded by the current canonical notebook. Section 26.3 now contains explicit MS-04 and MS-05 obligations, including Plateau membership/interval preservation, exact Tick equality, confirmation boundaries, no automatic Plateau-to-Swing conversion, same-kind evidence retention, occurrence-versus-confirmation ordering, comparison labels, consumer-specific Swing ID use, revision handling, prefix stability and batch/incremental parity.

The canonical notebook also records MS-03's currently approved no-inferred-order constraint and a limited acceptance obligation. This does not constitute approval of the complete MS-03 event/identity/Snapshot contract. The expanded MS-03 test obligations in this revision are still acceptance requirements, not executed tests or approved semantics.

### 9.6 Disposition — corrected

- MS-03: NOT_APPROVED for the full semantic contract; only the interim no-inferred-intrabar-order constraint is approved.
- MS-04: the current semantic direction is selected and defined in Notebook Section 1.1; the missing historical Option C approval reference remains a provenance limitation, not a reason to describe the current written contract as undefined.
- MS-05: the current evidence-preservation and no-global-representative contract is selected and defined. Consumer-specific selection, especially Protected Swing selection, remains with MS-08.
- MS-01: numeric profile values remain open; Plateau uses the already-owned MS-01 windows and introduces no independent Plateau profile parameter.
- Section 26.3: MS-04/MS-05 acceptance obligations are present; no execution evidence is claimed.
- Implementation: NOT_STARTED. No code or executable tests are authorized by this audit.

Next boundary: complete the MS-03 semantic decision and cross-contract dependency review. Do not reopen already-defined MS-04/MS-05 decisions unless a concrete MS-03 contradiction is demonstrated.


## 10. Deep research and selected MS-04 / MS-05 contract — 2026-12-30

This section records the research comparison, selected destination contract, ownership alignment and remaining gates. It does not claim that code or tests have been implemented or executed.

### 10.1 Sources compared

- **SciPy signal.find_peaks** ([official API](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.find_peaks.html)): exposes plateau size and left/right edges; for flat peaks its conventional returned index is the midpoint (rounded down for even width). This establishes that a flat top can be represented as an interval with measurable edges. The midpoint is a library convention, not a financial-market rule; importing it would discard member-candle evidence and invent a representative timestamp. REFERENCE_ONLY.
- **SciPy peak_prominences** ([official API](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.peak_prominences.html)): defines prominence relative to surrounding contour/base and warns that a bounded window can produce local rather than global prominence. This supports keeping strength separate from Plateau identity and avoiding an unqualified “strongest pivot” selector. It does not define a trading Swing lifecycle. REFERENCE_ONLY.
- **kayasolomon/market-structure-engine** ([repository](https://github.com/kayasolomon/market-structure-engine)): documents strict fractal inequalities, rejects exact-tie plateaus as swings, records pivot and confirmation indices separately, and describes prefix-stable batch/streaming output. Useful comparator for causal confirmation, but its strict-inequality choice omits plateaus and cannot satisfy the destination's independent Plateau requirement. The repository currently displays 0 stars and 5 commits; design example, not authority/adoption evidence. REFERENCE_ONLY.
- **TradingView ZigZag** ([official support page](https://www.tradingview.com/support/solutions/43000591664-zigzag-indicator/)): documents confirmation lag and that the latest ZigZag leg can be removed/redrawn. This demonstrates why a visually convenient alternating projection must not be confused with immutable confirmed evidence. REFERENCE_ONLY; repainting behavior is not adopted.
- **TradingView repainting documentation** ([Pine Script docs](https://www.tradingview.com/pine-script-docs/concepts/repainting/)): distinguishes historical/realtime behavior and explains why unconfirmed bars can change. Supports as-of and closed-bar requirements; not a market-structure definition. REFERENCE_ONLY.

No third-party source code, dependency or test was copied. No external source determines destination parameters or product semantics.

### 10.2 Selected contract — MS-04

Represent a Plateau as an independent maximal contiguous run of at least two valid closed bars whose relevant High or Low is exactly equal after symbol Tick normalization. The adjacent MS-01 left/right confirmation windows around the run must satisfy the strict side condition. Preserve every member and the occurrence interval; store confirmation time separately; do not choose a representative timestamp; do not auto-convert the Plateau to one or more Swings.

Rationale: preserve all evidence; avoid arbitrary midpoint/first/last selection; use deterministic exact Tick equality rather than leaking MS-02 tolerance; reuse the already-owned MS-01 confirmation windows without adding profile knobs; retain independent High/Low identities; and avoid inventing a maximum length. An unfinished run at an incomplete Snapshot boundary remains provisional.

### 10.3 Selected contract — MS-05

Preserve every confirmed same-kind Swing; do not create a global representative or “strongest/latest” replacement. Order same-kind evidence by occurrence time, while confirmation time controls only when each item becomes available. Compare each item with its immediately preceding same-kind item only when occurrence order is provable. For High swings, a higher/lower price maps to HH/LH; for Low swings, higher/lower maps to HL/LL. The first same-kind swing has no comparative label. Exact equality is EQUAL_TO_PREVIOUS_SAME_KIND, not forced into the four labels and not silently reclassified as EQH/EQL. Consumer-specific selection belongs to the consumer contract; MS-08 must explicitly select a Protected Swing by Swing ID before that role can be used.

Rationale: prevent evidence loss, avoid a hidden global policy that biases different consumers, keep MS-08 ownership intact, and make occurrence-vs-confirmation causality explicit. A consumer requiring one selected Swing must abstain until its own selection contract is approved.

### 10.4 Canonical ownership alignment

| Concern | Sole owner | Boundary |
|---|---|---|
| Plateau/Swing semantics, occurrence and confirmation rules | Notebook Section 1.1 / MS-04 / MS-05 | No duplicate semantic definitions elsewhere |
| Snapshot identity, revision and field provenance | Section 17.7 / MS-10 | Supplies evidence identity; does not decide Plateau/Swing meaning |
| Left/right windows and future profile values | Section 18.1 / MS-01 | Existing independent values only; no new Plateau profile knob |
| Price/time geometry and display | Section 20 | Preserve Plateau interval/member lineage; cannot choose semantic midpoint |
| Acceptance criteria and execution evidence | Section 26.3 | Tests prove contract; do not invent expected behavior for unresolved MS-03 |
| Protected Swing selection | MS-08 | Consumer-specific selection; MS-05 creates no global representative |
| Intrabar order | MS-03 | No order inferred from OHLC, field order, arrival order or processing order |
| EQH/EQL tolerance and clustering | MS-02 | Never reused as Plateau equality |

### 10.5 Required cross-contract test obligations

Destination tests must cover: two-bar minimum versus one-bar pivot; exact Tick equality versus one-Tick difference; independent High/Low plateaus on shared candles; asymmetric confirmation windows; confirmation only after the final required right bar closes; open Plateau at Snapshot boundary; member and interval preservation; no midpoint/first/last representative; no auto Plateau-to-Swing conversion or duplicate Swing; separated equal-price runs remain distinct; no implicit merge; malformed/missing/out-of-order bars; dual-pivot ambiguity; weaker/equal/stronger same-kind Swing retention; occurrence order versus confirmation/arrival order; strict/equal/unresolved comparison relation; consumer-specific Swing ID selection; prefix stability; batch/incremental parity; and historical correction via revision/supersession without mutating prior as-of output.

These are acceptance obligations, not evidence of executed tests. They gate only the capabilities, outputs and tests that materially depend on an unresolved contract (including MS-03, MS-08, MS-09 or MS-10, as applicable). Independent work and validation may proceed where its own contracts are approved and its dependencies are satisfied. No dependent capability may infer or fill an unresolved semantic rule; implementation authorization remains capability-specific and must come from the current authoritative product decisions.

### 10.6 Disposition

- MS-04: semantic direction selected and defined in the canonical notebook; historical Option C provenance remains unrecoverable and no extra scope is inferred from that label.
- MS-05: semantic direction selected and defined; no global representative exists; consumer selection remains owned by MS-08 or another explicit consumer contract.
- Section 18.1: no new Plateau parameter is added; existing MS-01 windows govern confirmation.
- Section 26.3: explicit acceptance obligations added; no tests are claimed as run.
- MS-03 remains NOT_APPROVED; this work does not resolve dual-pivot ordering.
- Implementation remains NOT_STARTED; no code, dependencies or third-party tests were copied.


## 11. MS-03 dependency audit and decision boundary — 2026-12-30

This section reconciles MS-03 with the current canonical MS-04/MS-05 text. It is a dependency and acceptance audit, not approval of unresolved product semantics and not implementation authorization.

### 11.1 Dependency classification

| Contract | Relationship to MS-03 | Current disposition | Required action |
|---|---|---|---|
| MS-04 Plateau | MS-03 interface only: a dual-pivot candle may participate in High-Plateau and Low-Plateau membership, but the Plateau definition and each Plateau identity are owned by MS-04. | Base Plateau contract is defined; only dual-pivot Observation/Event mapping, any required ordering, and external Snapshot/revision dependencies remain open. | Preserve the defined exact-Tick run, member set, occurrence interval, confirmation boundary and independent High/Low Plateau identities. MS-03 may clarify only the dual-pivot identity/order interface; it must not reopen or redefine MS-04. |
| MS-05 same-kind Swing evidence | MS-03 interface only: dual-pivot Observation/Event identity and any ordering relation that a consumer requires; MS-05 owns retention and comparison of confirmed same-kind Swing evidence. | Base retention, occurrence ordering, comparison labels and no-global-representative rules are defined; only the dual-pivot event/identity interface and external lineage dependencies remain open. | Preserve all MS-05 rules unchanged. MS-03 must not redefine Swing retention, same-kind comparison, representative selection or consumer selection; unresolved identity/order blocks only the dependent projection. |
| MS-08 Protected Swing | Consumer dependency: it requires a selected Swing ID and a lifecycle/bootstrap rule; MS-03 can affect candidate identity/order but does not itself select Protected. | Selection, bootstrap and related lifecycle questions remain open in MS-08. | MS-08 must name the exact eligible Swing ID and its as-of availability; abstain when MS-03 leaves required identity/order unresolved. Do not place selection logic in MS-03 or MS-05. |
| MS-09 candle/time identity | Foundational dependency for proving candle identity, occurrence ordering and separation of occurrence/observation/confirmation/revision time. | Core principles recorded; temporal basis, precision, conversion and correction detection remain open. | Resolve canonical candle/time basis and revision semantics before claiming reliable cross-candle order or LTF alignment. MS-03 must not invent a timestamp convention. |
| MS-10 Snapshot/calculation identity | Foundational dependency for recording dual observations, Snapshot membership, revisions and deterministic replay. | Base principles recorded; digest components, state distinctions and dual-candle representation remain open. | Define canonical representation and lineage without conflating Observation, Event, Candle, Snapshot or Calculation identity. Do not invent digest/identifier format in MS-03. |

### 11.2 What remains valid without reopening MS-04/MS-05

1. Plateau remains an independent interval entity; exact Tick equality and member preservation are not replaced by an intrabar ordering rule.
2. High-Plateau and Low-Plateau may share one or more candle members without being merged. Their shared membership does not prove which intrabar extreme occurred first.
3. Confirmed same-kind Swing evidence remains preserved; this does not authorize creating two sequential same-kind events from the High and Low roles of one candle.
4. Occurrence ordering and confirmation/availability ordering remain distinct. Arrival and processing order are not substitutes for either.
5. A consumer that requires one selected Swing ID or a total order must abstain when the required relation is unresolved.
6. Prefix/replay and as-of stability are acceptance properties; they do not decide what constitutes an Event.

### 11.3 MS-03 decision sequence

The MS-03 decision must be completed in this order to avoid circular definitions:

1. Define the observation model and the identity of each High/Low role, including source field provenance and Candle ID.
2. Define the mapping constraints between observations, pivot candidates and domain events; explicitly decide which cases may yield zero, one or multiple events, without assuming that two observations imply two events.
3. Treat candidate confirmation and availability as owned by MS-01; MS-03 may define how its unresolved dual-pivot observations refer to those already-defined candidate states, but must not redefine the MS-01 confirmation rule or timing.
4. Define only the MS-03 interface for dual-pivot observations: their mapping to Pivot candidates and Event identity, and which ordering relations remain unresolved when a candle is shared with High/Low Plateau membership or a same-kind Swing evidence stream. Consume the existing MS-04 Plateau contract and MS-05 Swing-evidence contract unchanged; do not create a new Plateau rule, Swing representative, or event order.
5. Define whether and under what evidence a lower timeframe may resolve ambiguity; specify temporal coverage, source alignment, completeness and invalidation conditions. Until approved, lower-timeframe data must not be treated as an automatic resolver.
6. Define consumer behavior when identity or order remains unresolved, including explicit abstention for MS-08 and any projection requiring a total order.
7. Refer revision, Snapshot identity and calculation lineage to their owners in MS-09/MS-10. MS-03 must specify only the information its Observation/Event interface needs from those contracts; it must not create a parallel time, Snapshot, digest or revision model. Historical as-of outputs must not be silently rewritten.
8. Add acceptance cases whose expected results are fully specified only for approved constraints; unresolved product choices must remain explicitly unresolved.

### 11.4 Minimum acceptance matrix

| Case | Required invariant | Status of expected result |
|---|---|---|
| One candle has High and Low pivot candidates | Both observations remain traceable; no intrabar order is inferred. | Interim invariant approved; event mapping open. |
| Dual-pivot candle participates in High- and Low-Plateau | Plateau identities remain distinct; shared member does not create ordering or merge. | MS-04 direction defined; MS-03 identity interface open. |
| Dual-pivot candle is considered by MS-05 | No automatic two-event or sequential same-kind interpretation. | Evidence rules defined; event mapping open. |
| A consumer requires ordered events or one selected Swing | No deterministic dependent output until the required relation/selection is proven. | Abstention principle required; consumer-specific rule remains open. |
| Lower timeframe is offered to resolve order | Resolution only with approved, aligned, complete and valid evidence. | Open; no automatic LTF resolution. |
| Arrival/processing order differs from occurrence order | Arrival/processing order cannot replace market occurrence order. | Interim invariant approved. |
| Historical candle is corrected | Revision/lineage is explicit; prior as-of output is not silently mutated. | Principles recorded; MS-09/MS-10 details open. |
| Prefix/replay/batch/incremental runs | Approved outputs are causal, deterministic and stable for identical inputs/versions. | Acceptance property; execution not performed. |

### 11.5 Stop conditions and implementation gate

MS-03 remains NOT_APPROVED for its complete semantic contract until its own unresolved decisions are explicitly settled: Observation-to-Pivot-candidate/Event mapping; dual-pivot behavior without inferred intrabar order; evidence conditions, if any, for lower-timeframe ambiguity resolution; and the consumer's abstention behavior when required identity/order remains unproven. Its time and Snapshot needs must be defined only as interfaces to the owning contracts in MS-09/MS-10, not as parallel models.

The cross-check against MS-04 and MS-05 is an interface-compatibility check, not permission to reopen their base contracts. MS-04's Plateau definition (including exact Tick equality, member/interval preservation, confirmation boundary, independent High/Low identities and no automatic Plateau-to-Swing conversion) remains defined. MS-05's confirmed-Swing retention, occurrence ordering, comparison labels, no-global-representative rule and revision lineage remain defined. MS-03 may determine only how dual-pivot observations relate to those existing contracts and which dependent projections must remain unresolved; it may not change their ownership or semantics. MS-08 continues to own Protected Swing selection.

A test plan or documented proposal is not product approval. No implementation, dependency addition or code transfer is authorized by this audit. No test execution is claimed.

## 12. Decision Register deletion/restoration — verified history and unresolved cause

The Git history confirms the following facts:

- Commit `4ce77a19e64e4eaa4d2939ea055fae424ca9d241` (`docs: correct Plateau contract wording`, 2026-12-30 07:12:25 UTC) has parent `7fdf5b4fd6598129d8906daaa25722f71364cf71`. The Decision Register existed in that parent (blob `4283a40f39a1d81e409dfc8030302760d1380b15`, 613 lines), but commit `4ce77a19` records it as a deletion of all 613 lines. The same commit contains one Notebook wording change.
- Commit `597cc50150105b032272d20cd97384a51f81c0be` (`docs: restore repository tree and preserve market-structure contracts`, 2026-12-30 07:12:57 UTC) is a direct child of `4ce77a19`. It restores the Decision Register as a 613-line addition and adds 12 other files in the same commit (13 files added in total).
- The current `main` contains the Decision Register. The deletion and restoration are therefore verified repository-history events, not a current missing-file condition.

**Cause remains unproven.** The commit graph and file diffs prove what changed and in which commits; they do not establish whether the deletion was intentional, an accidental staging/tree-construction error, or part of another workflow. Commit messages are not sufficient evidence of author intent. Do not classify the cause until contemporaneous local Git state, command/output logs, or an explicit author explanation is available. Track this as `CAUSE_UNVERIFIED`; do not infer misconduct or intent.

### 12.1 External verification basis

- [Git `git-log` documentation](https://git-scm.com/docs/git-log) describes history as commits reachable through parent links and documents path-limited history inspection. This supports inspecting parent commits and file-specific diffs rather than inferring a cause from a commit title.
- [NASA Systems Engineering Handbook, Requirements Management](https://www.nasa.gov/reference/6-0-crosscutting-technical-management/) calls for bidirectional traceability and controlled changes to established requirement baselines. This supports preserving MS-04/MS-05 ownership and tracing only the MS-03 interface impact instead of reopening settled base requirements.
- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) define normative requirement keywords and clarify their uppercase interpretation. They are terminology guidance only; they do not decide any product-specific MS semantics.

External references inform the audit method. The approved Notebook and Decision Register remain the authority for product semantics.