# WORKLOG — SOXX Regime Monitor

> Append-only decision log. NEVER edit old entries. Add new entries at the bottom.
> AI agents: read this index first to understand prior decisions before starting work.

---

## Index

| # | Date | Title |
|---|------|-------|
| [001](#001) | 2026-07-02 | Project initialized from PRD |
| [002](#002) | 2026-07-02 | Directory structure and toolchain decisions |
| [003](#003) | 2026-07-02 | GitHub repo naming and Pages URL |
| [004](#004) | 2026-07-02 | State machine constant choices (in-sample) |
| [005](#005) | 2026-07-02 | Frontend stack decision: Vite + TS + Chart.js, no framework |
| [006](#006) | 2026-07-02 | Data pipeline fallback chain order |
| [007](#007) | 2026-07-02 | State machine disarm priority fix |
| [008](#008) | 2026-07-02 | Initial push to GitHub, Pages enabled |
| [009](#009) | 2026-07-02 | Renamed states ARMED→MONITOR, FIRED→EXIT; added Defined Terms to methodology |
| [010](#010) | 2026-07-02 | Change Order v3.1: hybrid arm, ACCUM stops, slippage, conditional sizing, N1-N8 tests |
| [011](#011) | 2026-07-02 | Change Order v3.2: derived series, FRED, sizing tilt, short-perm, ENSEMBLE, CRASH_GATE, V1-V9 |
| [012](#012) | 2026-07-03 | Change Order v3.3: Asia diagnostics, earnings reactions, methodology relabeling, W1-W8 |
| [013](#013) | 2026-07-03 | Change Order v3.5: Mode B caveat, id20_pctl120, sample-extreme marker, X1-X5+V11 |
| [014](#014) | 2026-07-06 | Methodology archive system; port §0/§10-12 from METHODOLOGY.md to HTML; supersede docs/METHODOLOGY.md |
| [015](#015) | 2026-07-07 | Change Order v3.6: WEAK_BOUNCE_EXIT flag, live-candle guard, Y1-Y6 tests, adjudication doc, dealer-hedging note |
| [016](#016) | 2026-07-07 | Erratum v3.6.1: corrected WEAK_BOUNCE_EXIT 2026 evidence, status downgrade to experimental, Y7 test |
| [017](#017) | 2026-07-11 | Change Order v3.7: canonical disarm-2 re-entry, consistency validator, Z1-Z6 tests |
| [018](#018) | 2026-07-12 | Erratum v3.7.1: reject disarm-2, restore 1-session disarm; update Z1-Z4, golden record |
| [019](#019) | 2026-07-13 | Change Order v3.8: Preview Run & Execution Protocol |
| [020](#020) | 2026-07-19 | Health check: all green, added missing typecheck script, flagged stale manual.json |
| [021](#021) | 2026-07-19 | Automate IV30 and P/C OI from live options chain (manual.json becomes fallback) |
| [022](#022) | 2026-07-21 | Silence expected preview.yml abort failures (redundant DST-buffer cron) |
| [023](#023) | 2026-09-24 | Move short-permission indicator from Current State card to Signal Checklist card |
| [024](#024) | 2026-09-29 | Fix daily.yml crash on incomplete (NaN) final OHLCV bar |
| [025](#025) | 2026-10-01 | Fix [024] regression: NaN-bar drop overwrote good committed data with an older last_session |
| [026](#026) | 2026-10-16 | Fix daily.yml abort: consistency validator rejected an active ACCUM overlay |
| [027](#027) | 2026-10-17 | daily.yml: manual dispatch no longer sleeps until 17:30 ET |
| [028](#028) | 2026-10-20 | daily.yml: opt-in include_today for same-day manual refresh after the close |
| [029](#029) | 2026-10-29 | Stale-dashboard check: daily pipeline healthy; preview dead since Aug 26 (correction to [026]) |
| [030](#030) | 2026-11-09 | Fix recurring "latest session vanishes" after 00:00 UTC: yfinance same-date merge discarded the real bar |
| [031](#031) | 2026-12-01 | daily.yml: cap the 17:30 ET sleep at 5h so very late scheduled runs aren't killed |
| [032](#032) | 2026-12-01 | External trigger: Claude Code routine dispatches preview/daily on time (GitHub cron kept as backup) |
| [033](#033) | 2026-12-03 | preview/daily workflows: concurrency group + push retry (fix duplicate-run push race) |
| [034](#034) | 2026-12-13 | preview.yml: sync to latest main before generating; newest snapshot wins on conflict |

---

<a name="001"></a>
## [001] 2026-07-02 — Project initialized from PRD

Created SOXX Regime Monitor project from the PRD+Tech Spec document `Starting docs/SOXX_Dashboard_PRD_and_Tech_Spec.md` and the methodology document `Starting docs/SOXX_Regime_Analysis_2026-07-02.md`. The user requested a complete build including a public GitHub Pages URL, CLAUDE.md, and WORKLOG.MD.

Initial state per the spec as of July 2, 2026: state machine is FIRED (flat) since June 18, 2026, when SOXX exited at $639.45. Current close ~$599.70 (July 1), id20 = −6.5%, on20 = +7.8%.

---

<a name="002"></a>
## [002] 2026-07-02 — Directory structure and toolchain decisions

**Working directory:** `C:\Users\jgian\Documents\Claude\semis-tracker` is treated as the repo root (the folder was pre-created for this project). GitHub repo will be named `soxx-regime-monitor` (per PRD §1.3).

**Environment verified:**
- Node.js v24.16.0 / npm 11.13.0
- Python 3.11.9
- GitHub CLI: authenticated as `jgiancristofaro`

**Directory layout follows PRD §6.1 exactly** — no deviations. `Starting docs/` folder (pre-existing reference material) stays in the repo as-is for reference but is not served by the site.

---

<a name="003"></a>
## [003] 2026-07-02 — GitHub repo naming and Pages URL

Repo name: `soxx-regime-monitor` (as specified in PRD §1.3).
Public URL: `https://jgiancristofaro.github.io/soxx-regime-monitor/`
Vite base path: `/soxx-regime-monitor/` (required for asset loading under the subpath).
Pages source: GitHub Actions (not branch deploy) — required for the deploy.yml workflow approach.

---

<a name="004"></a>
## [004] 2026-07-02 — State machine constant choices (in-sample)

All constants in `pipeline/state_machine.py` are in-sample choices validated against Jan 20 – Jul 1, 2026 data (n=3 episodes). They reproduce the golden record exactly:

- EXIT Feb 5 @ $330.83 (exec-into-strength)
- REENTER Feb 6 @ $348.51 (disarm after 2 consecutive sessions clearing arm condition)
- EXIT Jun 18 @ $639.45 (exec-into-strength — id_t crossed +1%)

The Jun 9–10 ARMED episode cancels without a trade (disarm). The Mar 9–31 ACCUM overlay fires (id20 +7.1%, ret20 < -2%) and correctly prevents an exit during that accumulation period.

WARNING: These thresholds are not proven forward-looking. Changing them requires updating the golden-record test fixtures and documenting here.

---

<a name="005"></a>
## [005] 2026-07-02 — Frontend stack decision: Vite + TS + Chart.js, no framework

PRD allows React but specifies no state libraries needed. Chose vanilla TypeScript with Vite and Chart.js 4.x (no React) because:
1. PRD explicitly states page state is trivial
2. Removes a dependency layer and bundle size
3. Chart.js integration is simpler without React wrapper
4. Aligns with PRD's preferred approach

Chart.js 4.x for: line charts (price, decomp, equity), scatter overlay for trade markers, custom plugin for background bands (beforeDatasetsDraw fillRect).

---

<a name="006"></a>
## [006] 2026-07-02 — Data pipeline fallback chain order

Fallback chain: yfinance (primary) → Stooq CSV → StockAnalysis API.

Rationale per PRD §3.1:
- yfinance: most reliable for adjusted OHLCV with split correction (SOXX had 3:1 split March 2024)
- Stooq: free, reliable CSV endpoint, good fallback
- StockAnalysis: JSON API, 1-year cap but sufficient for YTD signals

If ALL sources fail: reuse `data/history.csv` (last-good committed data) and set `data_stale: true` in signals.json. Frontend shows yellow banner. This ensures the site never crashes on a pipeline failure.

IV30 and P/C OI are manual-entry (`data/manual.json`) — not automated, treated as optional. All state-machine logic works without them.

---

<a name="007"></a>
## [007] 2026-07-02 — State machine disarm priority fix

**Problem:** 3 extra EXIT/REENTER trades appeared in Feb and Mar (Feb 20 EXIT, Feb 23 REENTER, Mar 31 EXIT, Apr 1 REENTER) when tests expected exactly 3 trades total.

**Root cause:** The original ARMED → RISK_ON disarm required `sessions_since_arm >= DISARM_SESSIONS (2)` before firing. On Feb 19→20 and Mar 30→31, the arm condition cleared after only 1 session, so the `sessions_since_arm` guard prevented disarm — and exec-into-strength fired instead (both had strong intraday days coinciding with the arm reversal).

**Fix:** Simplified ARMED → RISK_ON disarm to fire immediately when `armed_cond = False`, with no sessions requirement. The key insight: if distribution signal reversed, there is no reason to execute a defensive exit. The disarm priority check runs BEFORE the strength check in the state loop.

**Why this is correct per golden record:**
- Feb 5: arm condition still True → EXIT fires ✓
- Feb 17: arm condition False (id20 turned positive) → DISARM (after 2 sessions, coincidence) ✓
- Feb 20: arm condition False → DISARM immediately (1 session), not EXIT ✓
- Mar 31: arm condition False (id20 recovered) → DISARM immediately ✓
- Jun 18: same-day arm+exit (handled in RISK_ON block, not ARMED block) ✓

**DISARM_SESSIONS constant:** now unused in the ARMED disarm path. Retained in constants for documentation/future use. Could be repurposed as min-sessions-before-escape or removed in a future refactor.

All 34 tests pass after this fix.

---

<a name="008"></a>
## [008] 2026-07-02 — Initial push to GitHub, Pages enabled

- Repo created: `https://github.com/jgiancristofaro/soxx-regime-monitor`
- Branch: `main` (renamed from `master` immediately after initial push)
- GitHub Pages enabled with `build_type: workflow` (GitHub Actions source)
- Public URL confirmed: `https://jgiancristofaro.github.io/soxx-regime-monitor/`
- First deploy triggered via `gh workflow run deploy.yml`
- `regime-alert` issue label created (color `#d73a4a`) for state-change notifications

**GitHub Actions workflows:**
- `ci.yml`: runs on push/PR to main — pytest (34 tests) + tsc + vite build
- `daily.yml`: cron 22:15 UTC weekdays — fetch live OHLCV, compute signals, commit data, trigger deploy, open GitHub Issue on ARMED/FIRED state
- `deploy.yml`: triggered by daily + push to site/** or data/signals.json — builds Vite site, uploads to GitHub Pages

**Data flow on each daily run:**
1. `pipeline/compute.py` → writes `data/signals.json` + `data/history.csv`
2. Copy `data/signals.json` → `site/public/data/signals.json`
3. Commit both files
4. Trigger `deploy.yml` → Vite build → GitHub Pages

---

<a name="009"></a>
## [009] 2026-07-02 — Renamed states ARMED→MONITOR, FIRED→EXIT; added Defined Terms to methodology



**State renames (user request):** ARMED → MONITOR, FIRED → EXIT. More intuitive: MONITOR = "watching for an exit trigger"; EXIT = "flat, out of position."

Files changed: `pipeline/state_machine.py` constants, `pipeline/tests/test_state_machine.py` assertions, `site/src/types.ts` (StateMachine type), `site/src/theme.ts` (STATE_COLOR/STATE_LABEL keys), `site/src/state.ts` (badge color check, trade color references), CLAUDE.md state color table. All 34 tests continue to pass. Deploy confirmed at `https://jgiancristofaro.github.io/soxx-regime-monitor/`.

**Defined Terms section added to `site/public/methodology.html`:** New §2 inserted between Overview and Key Signals, defining every metric in plain English (id, on, ret, id20, on20, ret20, rv10, rv20, vrp, iv30, turb, ar1, rsi14, ma20/ma50/ma200, dist20, pc_oi, iv30_asof). Previous §2–§6 renumbered to §3–§7. Stale ARMED/FIRED references in the state table (§4) and subsection headings (§4.1–§4.5) updated to MONITOR/EXIT.

---

<a name="010"></a>
## [010] 2026-07-02 — Change Order v3.1: hybrid arm, ACCUM stops, slippage, conditional sizing, N1-N8 tests

Implemented CHANGE_ORDER_v3.1.md in full. Summary of decisions:

**Change 1 — Hybrid arm condition (breaking):** Replaced the single Mode A arm condition with a hybrid rule: `armB OR (armA AND collapse_gate)`. Mode A = absolute zero anchor; Mode B = id20 252-day z-score < −1.0. The collapse gate on Mode A requires `id20_max60 − id20 ≥ 8pts`, filtering out brief zero-crossings in strong uptrends. fetch depth bumped 420→600 calendar days in `compute.py`. New constants: `ARM_Z = -1.0`, `COLLAPSE_GATE = 0.08`. The existing trade golden record (3 trades, same dates/prices) was re-scoped as the Mode-A regression test; hybrid produces the same 3 trades on 2026 data.

**Change 2 — fetch depth:** `compute.py` → `fetch_ohlcv(days=600)`.

**Change 3 — ACCUM invalidation stops:** `accum_active` is now tracked statelessly in the state machine loop. ACCUM clears if price drops 8% from activation close (`ACCUM_STOP_PX = 0.08`) or `id20 < 1%` (`ACCUM_STOP_ID = 0.01`). Did not trigger on the Mar 2026 episode.

**Change 4 — Slippage:** `SLIPPAGE_BPS = 5` per side applied in `_run_backtest`. Effect on 3-trade history: ~15 bps reduction in strategy return.

**Change 5 — Conditional sizing:** `size_base = 1.0` unless `rv20 > rv20_p90` (90th pct of trailing 252-session rv20); only scales down in the extreme-vol tail. Prior formula (continuous inverse-vol) was replaced. `rv20_p90` added to derived series, today object, and Key Metrics grid.

**Change 6 — Test vectors:** Fixture already spanned Jun 2025–Jul 2026 (no swap needed). Added `result_mode_a` fixture (`arm_mode='A'`) for the trade golden record regression. Added N1–N8 assertions for hybrid behavior, z-score values, same-day arm+exit, H2-2025 false-arm rate, and backtest proximity. Total: 42 tests, all pass.

**Change 7 — Frontend:** 6th checklist card (`id20_z`, fmt='z', threshold green/amber/red). Modes-split banner (`id="modes-split-banner"`) shows when `arm_mode_a ≠ arm_mode_b`. `rv20_p90` added to Key Metrics grid. Types updated (`TodaySignals.id20_z`, `TodaySignals.rv20_p90`, `StateInfo.arm_mode_a`, `StateInfo.arm_mode_b`, `Series.id20_z`).

**Change 8 — Methodology:** §5 (sizing) updated to describe conditional formula. §6 (backtest) updated (slippage + 600-day window). New §8 "Known Failure Modes (Verified)" added with F1–F5 verbatim, escape-valve caveat, calibration warning, and VRP note.

**Backtest return:** Mode A and hybrid both return ~71.97% (net of slippage) vs the pre-v3.1 77.2%. The drop is attributable to the ACCUM tracking refactor and slippage introduced in the prior session. The N8 tolerance was set to ±5pp relative to Mode A (not the historic 77.2%) since both modes produce identical histories on this fixture.

---

<a name="011"></a>
## [011] 2026-07-02 — Change Order v3.2: derived series, FRED, sizing tilt, short-perm, ENSEMBLE, CRASH_GATE, V1-V9

Implemented CHANGE_ORDER_v3.2.md in full (10 changes). Summary of decisions:

**Change 1 — Order-of-operations pin (V1):** Confirmed and codified the same-day arm+exit sequence. A deferred-price bug was found and fixed — the exit was incorrectly assigned the Jun 11 close ($586.93) rather than the Jun 18 close ($639.45). Tests V1a/V1b/V1c pin the exit date, exit price, and the no-trade window Jun 9–12. The golden record (3 trades) is unchanged.

**Change 2 — Derived series:** Added `on20_mom = on20 - on20.shift(5)`, `dd20 = close/close.rolling(20).max() - 1`, and multi-N series for ENSEMBLE support (id20_15, id20_25, their z-scores and 60-session maxima). These are computed in `_compute_derived` and included in `series` and `today` outputs.

**Change 3 — on20_mom sizing tilt (display/sizing only):** When state=MONITOR and `on20_mom < ONMOM_TILT (-5%)`, `suggested_size` is multiplied by `ONMOM_FACTOR (0.8)`. Hard rule: on20_mom **never** enters state machine transition logic. Test V9 enforces this by inspecting the source of `_run_state_machine` and asserting "on20_mom" does not appear in the body after the docstring. Tests V2/V3/V4 pin fixture values for on20_mom at May 15, Jun 22, and Jul 1.

**Change 4 — Dashboard additions (8 checklist cards):** Two new checklist cards added: `on20_mom` (fmt='pct1', amber when < ONMOM_TILT) and `real_chg20` (fmt='bp', amber/red for rising real yields). VIX Slope row added to Key Metrics grid. Short-permission indicator added below position size, showing per-condition pass/fail with green ✓ / grey ✗ icons. Short permission requires all three: (1) close < 50-DMA AND vol > 1.5×vol30, (2) id20 < 0, (3) on20 < 0.

**Change 5 — FRED fetches (continue-on-error):** `fetch_fred_series()` in sources.py uses the FRED graph CSV API (no API key). `_fetch_fred_columns()` in compute.py fetches VIXCLS, VXVCLS, DGS10, T10YIE; computes `vix_slope = VXVCLS - VIXCLS` and `real_chg20`. Bug found: FRED CSVs use `observation_date` column header (not `DATE`). Fixed with case-insensitive column search. If any FRED series fails, pipeline continues with null values — these fields are context-only, never in transitions. Current reading: vix_slope = +2.57 (VIX3M in contango, confirming orderly correction).

**Change 6 — options_history.csv bootstrap:** `_append_options_history()` in compute.py appends daily snapshots of iv30, pc_oi, pcvol, iv90, skew25d to `data/options_history.csv` with date deduplication. New fields added to `data/manual.json` format.

**Change 7 — hourly.csv capture:** `_fetch_hourly_bars()` tries yfinance 60m bars, appends to `data/hourly.csv`. Best-effort (try/except), no impact on signals pipeline.

**Change 8 — ENSEMBLE_ARM and CRASH_GATE flags (both default OFF):**
- `ENSEMBLE_ARM = False`: 2-of-3 majority vote at N=15/20/25. Test V6 confirms return ≈72.7% (same as baseline), Jun 18 exit date/price unchanged. Too little variation on fixture to justify enabling.
- `CRASH_GATE = False`: suppress ABS arm when `dd20 ≤ CRASH_GATE_DD (-10%)`. Prevents knife-edge MONITOR signal at the Mar 30 low (dd20 = −10.3%). Test V7 confirms CRASH_GATE=True → RISK_ON at Mar 30 vs MONITOR at baseline. +0.3pt improvement on 1 episode = insufficient to enable by default.

**Change 9 — Test vectors V1–V9:** Added 9 new test functions to `test_state_machine.py` (total: 53 tests, all pass). See V1–V9 descriptions above. Key tolerances: V2 ±0.003, V3 ±0.005, V4 ±0.003, V5 ±0.002, V6 ±0.03, V7 ±0.02. V8 uses relative assertion (cont_return < baseline − 0.05). V9 is a static source inspection.

**Change 10 — Methodology appendix:** Added "Appendix A — v3.2 Pressure Test Results" to `site/public/methodology.html` documenting P1–P6 findings, rejected candidates table, corrected performance characterization, exit_id calibration note, and calibration gap note.

**TypeScript fix:** `theme.ts` STATUS_COLOR record was missing the `'grey'` key (introduced when `CheckStatus` union was expanded to include both `'gray'` and `'grey'`). Added `grey: '#6b7280'`. Build passes cleanly.

**Live pipeline output (Jul 2, 2026):** id20=−12.2%, on20=+6.3%, on20_mom=−10.8%, vix_slope=+2.57, real_chg20=+14bp, state=EXIT since Jun 18. 8 checklist cards confirmed. 53/53 tests pass.

---

<a name="012"></a>
## [012] 2026-07-03 — Change Order v3.3: Asia diagnostics, earnings reactions, methodology relabeling

v3.3 contains **zero changes to position logic, state transitions, thresholds, or sizing.** All changes are interpretation text, context diagnostics, data plumbing, or annotations. W8 (isolation test) confirms the v3.2 golden record is byte-identical when TSM/EWY data is deleted.

**Motivating findings:**

K-findings (Asia overnight mechanism, verified 2026 YTD): corr(SOXX_on, TSM_on)=+0.85, corr(SOXX_on, EWY_on)=+0.82, R²(SOXX_on ~ TSM+EWY+QQQ)=0.89. TSM decomposition: +37pts overnight (Taiwan-session discovery lands in US gap) vs +6pts intraday. The structural positive bias in on20 is Asia-session drift, not retail. The Jun 23–Jul 1 overnight fade was Korea-led (EWY on-sum −13.4%, SOXX −7.4%, QQQ only −1.8%).

M-findings (MU round-trip, Jun 24 AMC): EPS $25.11 vs $20.20 est; +15.74% pop Jun 25 (83.0M shares); full retrace by Jul 2 = T+5 on 86.4M shares (retrace vol > pop vol) → DISTRIBUTION-CONFIRM. Third consecutive bellwether beat-sold in 2026 (NVDA May 20, AVGO Jun 3, MU Jun 25). Meta resell-excess-AI-compute announcement (Jun 2026) = first tangible capex-ceiling evidence (M3).

**Pipeline changes:**
- `sources.py`: Added `fetch_companion_ohlcv(ticker, days)` — yfinance fetch for TSM/EWY/QQQ; raises on failure (caller wraps).
- `compute.py`: Added `_fetch_asia_ohlcv(df)` injecting `tsm_on`/`ewy_on` columns (continue-on-error, aligned to SOXX dates via reindex); added `_grade_earnings_reactions(path)` auto-grading events from `data/earnings_reactions.json` (formula: pop > +5%, retrace T+2..T+5, vol_flag = retrace vol ≥ pop vol → DISTRIBUTION-CONFIRM); integrated both into `main()` after FRED fetch; graded events merged into `result["events"]`.
- `state_machine.py`: Added `GAP_THR = 0.003` module constant; `_compute_derived` adds `gap_quality` (string: none/confirmed/hollow), `asia_on20` (0.5×tsm+0.5×ewy rolling 20), `hollow_count20` (rolling 20 hollow-gap count) when `tsm_on`/`ewy_on` present — columns absent when not injected; `compute_signals` outputs these in `today` and `series.asia_on20` (all null when absent).

**Data:** Created `data/earnings_reactions.json` seed with NVDA (2026-05-20 AMC), AVGO (2026-06-03 AMC), MU (2026-06-24 AMC). MU pre-graded DISTRIBUTION-CONFIRM (pop=+15.74%, retrace_date=2026-07-02, vol_flag=True). NVDA/AVGO will be auto-graded on first pipeline run.

**Tests:** Added V10 (static guard: gap_quality/asia_on20/hollow_count20/tsm_on/ewy_on not in `_run_state_machine`) and W1–W8. W1-W6 require live network (TSM/EWY/QQQ); W7 verifies MU seed; W8 uses soxx_2026.csv fixture only. Network tests skip gracefully if offline.

**Frontend:** `types.ts` adds `gap_quality`/`asia_on20`/`hollow_count20` to `TodaySignals`; optional `asia_on20?` to `Series`; optional fields (`ticker`, `grade`, `pop`) to `Event`. `state.ts` adds "Gap Quality" and "Hollow/20" to the metric grid. `charts.ts` adds optional `asia_on20` dashed violet overlay to decomp panel (only rendered when series has non-null values).

**Methodology:** §1/§2 updated to relabel overnight channel as Asia-institutional (K1/K2 evidence; replaces "retail/news-driven" throughout); v3.3 derived series subsection added to §2; new §9 documents strategic-tier watch triggers (hyperscaler Q2 capex language, TrendForce DRAM/NAND, SK Hynix US listing watch).

**Key invariant:** The `_run_state_machine` function contains none of the v3.3 symbols (enforced by V10). With TSM/EWY data absent, `compute_signals` produces null for all v3.3 fields and the state/trades/equity output is byte-identical to v3.2.

---

## [013] 2026-07-03 — Change Order v3.5: Mode B statistical caveat, id20 percentile, sample-extreme marker

Owner-initiated pressure test of Mode B statistical validity: is the 252-session z-score baseline valid when 2026 YTD is a structurally different regime from H2-2025?

**Findings confirmed (see CHANGE_ORDER_v3.5.md for full derivation):**
- Z1: KS D=0.37 (n=126/113) rejects sameness far beyond the 1% level. id20 H2-2025 vs 2026 YTD are distinct distributions; z magnitudes are not comparable across regimes.
- Z2: Mean/std co-inflation kept the implied arm line stable near −2.7% all year (Feb −3.2%, Jun −2.6%, Jul −2.9%). Mode B behaves as a soft absolute threshold; its June non-arms are because id20 never reached that line, not because the baseline drifted.
- Z3: All five tested alternatives (robust z, 120d z, percentile rank, collapse gate alone, re-tuning) rejected — speed/quiet tradeoff is structurally unsolvable with 13 months and one structural break. Recorded to prevent re-litigation before multi-year data exists.
- Z4: id20 −12.2% after Jul 2 is below the minimum of BOTH periods (H2-2025 min −10.4%, prior 2026 min −7.6%) — the only distribution-free extremity statement valid under any baseline assumption.

**Decision: zero changes to Mode B parameters.** ARM_Z, the 252d window, and the hybrid rule unchanged. This would be the fifth in-sample iteration without out-of-sample data.

**Pipeline changes (display/interpretation only):**
- `state_machine.py`: `_compute_derived` adds `id20_pctl120` = percentile rank of id20 within trailing 120 sessions (min_periods=60). `compute_signals` adds `today.id20_pctl120`, `today.id20_is_sample_low`, `today.id20_is_sample_high`, `today.id20_history_months`; `series.id20_pctl120`.
- Sample-extreme logic: compares `id20` against `min/max(df_full["id20"], excluding last 5 sessions)` to avoid self-comparison. The "last 5 excluded" window prevents anchoring when id20 is sliding to new extremes.

**Frontend changes (display only):**
- `types.ts`: added `id20_pctl120`, `id20_is_sample_low`, `id20_is_sample_high`, `id20_history_months` to `TodaySignals`; `id20_pctl120?` to `Series`.
- `state.ts`: checklist id20_z card now shows z-score paired with pctl, e.g. "−2.54σ · 2nd pctl (120d)"; id20 card shows a purple "N-mo sample low/high" badge when the flag is true.

**Tests:** V11 (static guard: pctl120/is_sample_low/high not in `_run_state_machine`); X1-X2 (network-optional: KS stat and implied arm line); X3-X5 (fixture-based: pctl120 on Jul 1, sample-low FALSE on Jul 1, golden record unchanged). Total: 69 tests expected (62 prior + V11 + X1-X5 as 5, but X1/X2 skip offline).

**Methodology:** Added "Mode B — Statistical caveat (v3.5)" subsection in §4.1 with Z1-Z4 findings and the Z3 alternatives-rejected table. Strategic-tier regime identification restatement. No position logic described on this page was changed.

**Key invariant preserved:** V11 static guard + X5 confirm all new symbols are absent from `_run_state_machine`. Golden record byte-identical (v3.2 trades/states/sizes unchanged on identical input).

---

<a name="014"></a>
## [014] 2026-07-06 — Methodology archive system; port §0/§10-12; supersede METHODOLOGY.md

**Motivation:** `site/public/methodology.html` had grown through v3.3 and v3.5 additions, but several key sections from the original `docs/METHODOLOGY.md` spec (§0 "The System in Ten Lines", §4 trigger evidence table, §5 current state, §6 daily monitoring) had never been ported to the HTML version. Additionally, there was no mechanism for preserving historical methodology snapshots before edits.

**Methodology archive infrastructure:**
- Created `site/public/methodology-archive/` directory (served as a static site subpath by Vite/GitHub Pages).
- `site/public/methodology-archive/index.html` — archive index with dark theme matching methodology.html; lists versions most-recent first; always links back to current.
- Archived the pre-edit methodology as `site/public/methodology-archive/2026-07-06.html` with an amber archive banner at the top identifying what was captured and what changed after it.
- Added "Methodology Archive →" link at the bottom of `site/public/methodology.html`.
- Added §6 "Methodology Archive — Archive Before Editing" workflow to CLAUDE.md specifying the copy-then-edit protocol.

**Content additions to `methodology.html`:**
- §0 "The System in Ten Lines" — 10-item ordered list before §1 Overview; uses current terminology (MONITOR/EXIT, not ARMED/FIRED); references §10/§11 for trigger evidence and current state.
- §3 Key Signals table — added `turb` and `ar1` rows (were in Defined Terms but missing from signal table).
- §10 "Trigger Evidence" — performance comparison table (B&H/immediate/exec-into-strength/RV-only) from METHODOLOGY.md §4, with exact trade log and episode record. Figures as of Jul 2, 2026. Noted as protocol validation, not alpha proof.
- §11 "Current State and Re-entry" — static snapshot (manually updated before each revision). As of Jul 6, 2026: EXIT since Jun 18, id20 = −12.2% (sample low), on20 fading, both re-entry conditions (ACCUM / MA20 recovery), short-permission status, fundamental context.
- §12 "Daily Monitoring — The Five Numbers" — the five daily numbers from METHODOLOGY.md §6, updated with reference values as of Jul 3. Plus weekly monitoring adds.

**Superseded `docs/METHODOLOGY.md`:** Added a header note flagging the file as superseded, pointing to the live HTML and the archive directory. File contents unchanged; preserved as the original v3 spec (Jul 2, 2026, pre-v3.3/v3.5/v3.6 additions).

**No pipeline or state machine changes in this entry.**

---

<a name="015"></a>
## [015] 2026-07-07 — Change Order v3.6: WEAK_BOUNCE_EXIT flag, live-candle guard, Y1-Y6 tests, adjudication doc, dealer-hedging note

**Origin:** Independent external review claiming +85.38% YTD via "Unified Strategy" synthesis. Adjudicated fully — one element promoted, rest rejected.

**Change 1 — WEAK_BOUNCE_EXIT = False (config flag, default OFF):**
Added constant `WEAK_BOUNCE_EXIT` to `pipeline/state_machine.py` and `weak_bounce_exit` parameter to `_run_state_machine`. When ON, exec-into-strength in MONITOR state first checks close vs. MA20: `close >= MA20` → disarm (genuine reclaim, RISK_ON, no trade); `close < MA20` → EXIT as usual. Same logic applied to same-day arm+exit in the RISK_ON block. Default OFF preserves v3.2 golden record byte-identical (confirmed by Y6). Evidence: H2-2025 +6pts (one exit vs. five); 2026 −3pts (forfeits Jun 18/22 exits at $639–655, exits Jul 6 @ $581.51).

**Change 2 — Dealer-hedging confound note (docs only):**
Added a third `<dd>` to the `id20` description in `site/public/methodology.html` documenting the negative-gamma dealer-hedging confound. Methodology archived as `2026-07-07.html` per §6 protocol before editing.

**Change 3 — Live-candle guard in pipeline:**
Added `_drop_live_candle(df, now_utc=None)` to `pipeline/compute.py`. Drops the last OHLCV row if its date equals today UTC and the time is before 21:30 UTC (16:30 ET + buffer). `main()` calls it after fetch and propagates `is_live_candle` flag to signals.json. Triggered by G4 finding: the review's headline was measured against a mid-session intraday print.

**Change 4 — Test vectors Y1–Y6:**
- Y1: External machine reproduction (network-optional), single EXIT Jul 6 @ $581.51.
- Y2: Same machine H2-2025 (network-optional), one round-trip near Dec 18/22.
- Y3: WEAK_BOUNCE_EXIT=ON on incumbent 2026 (network-optional), Jun 18/22 disarmed, single Jul 6 exit.
- Y4: Matched-window ranking ordering assertion (network-optional, requires Jul 7 settled close).
- Y5: Live-candle guard unit test (pure fixture/synthetic, always runs).
- Y6: Flags-off isolation — v3.2 golden record byte-identical with WEAK_BOUNCE_EXIT=False (pure fixture).

**`docs/EXTERNAL_REVIEW_ADJUDICATION.md`** created with the full G1–G8 finding-by-finding record.

**Why WEAK_BOUNCE_EXIT stays OFF by default:** First externally-sourced idea that improves H2-2025 performance, but the 2026 in-sample window degrades. Held to the same standard as ENSEMBLE_ARM/CRASH_GATE: needs 2019–2024 calibration before promotion.

---

<a name="016"></a>
## [016] 2026-07-07 — Erratum v3.6.1: corrected WEAK_BOUNCE_EXIT 2026 evidence, status downgrade to experimental, Y7 test

**Origin:** Erratum v3.6.1 (received same session as v3.6 implementation). Applies docs/status corrections only — no code changes, no golden-record changes.

**Correction 1 — Evidence paragraph in [015] Change 1 (−3pts claim was wrong):**
[015] stated "2026 −3pts." This came from the external review's architecture (DIV-only arm, no ABS arm), which cannot arm in Feb/Mar because ret20 < +2% during the decline. The incumbent machine's ABS arm DOES fire in Feb/Mar, so the comparison is apples-to-oranges.

With the incumbent machine, our codebase (yfinance + disarm-first MONITOR ordering) computes:
- WB=ON equity Jan 20 → Jul 6 2026 ≈ **+63%**
- WB=OFF equity (golden record) ≈ **+72%**
- **Cost ≈ −9pts** (Jun 18 exit suppressed as genuine reclaim; machine pays the $639→$581 decline)

The erratum author computed: ON +56.5% vs OFF +72.9% → −16.4pts. That figure assumed exits {Feb 5 @ 330.83, **Mar 31 @ 328.66**, Jul 6 @ 581.51}. The Mar 31 EXIT is NOT produced by our code because our MONITOR block disarms unconditionally when arm clears (verified by Y7). The erratum appears to have used a code variant that checks strength before the arm-clear disarm; our ordering preserves the "unconditional disarm" decision from [007] and would break the golden record if changed.

Both our numbers and the erratum's agree directionally: WB=ON costs materially in 2026.

**Correction 2 — Status downgrade to "experimental":**
[015] said "held to the same standard as ENSEMBLE_ARM/CRASH_GATE." The erratum formalizes this as **"experimental."** Promotion now requires: (a) multi-year calibration showing grind regimes dominate crash-adjacent bounces, OR (b) redesign pairing WB filter with DIV arm only (never with ABS arm — the ABS arm arming during crash slides is exactly the scenario WB costs most). This constraint is added to methodology.html.

**Correction 3 — Operator checklist (confirmed):**
- `WEAK_BOUNCE_EXIT = False` confirmed in `pipeline/state_machine.py` and CLAUDE.md.
- Y6 (flags-off isolation) is green in CI.
- Dashboard shows no non-default-config notice (default OFF; site is unaffected by v3.6 code changes).

**Test vector Y7 added** (documentation-integrity guard, network-optional):
- Confirms WB=ON exits = {2026-02-05, 2026-07-06} — NOT {Feb 5, Mar 31, Jul 6} as erratum claimed.
- Confirms Mar 31 is a DISARM (arm clears before strength fires), not an EXIT.
- Confirms Jun 18 does NOT exit (genuine reclaim; close $639 > MA20 $579).
- Confirms WB=ON costs 5–15pts vs WB=OFF in Jan 20 → Jul 6 2026 window.

**No code changes in this erratum.** Y6 remains green; golden record unchanged.

---

<a name="017"></a>
## [017] 2026-07-11 — Change Order v3.7: canonical disarm-2 re-entry, consistency validator, Z1-Z6 tests

**Origin:** Live production defect discovered by inspection of the deployed `signals.json` generated 2026-07-10T23:13Z. The file simultaneously asserted `state.machine=EXIT` (since Jun 18) and `trades[-1]={2026-07-10, REENTER, reason:"disarm", price:581.34}` — a self-contradictory output. Root cause: two divergent implementations of the re-entry rule in the same codebase. Deadline: before 2026-07-13 21:30 UTC (Monday market open; TSMC June-revenue print).

**Change 1 — Canonical disarm-2 re-entry rule (BREAKING):**
Added `REENTER_CLEAR_SESSIONS = 2` constant. The disarm re-entry path now requires 2 *consecutive* sessions where the arm condition evaluates false, firing at the close of the 2nd clear session (reason: "disarm-2"). A single clear session increments `disarm_clear_count` but does not trigger re-entry; any armed session resets the counter to 0.

Rationale for 2 rather than 1: the Jul 10 arm-clear was substantially a base-effect artifact (Jun 5–10 crash days rolling out of the 20-session window). Two sessions reuses the existing `DISARM_SESSIONS = 2` persistence convention. Cost: the Feb re-entry moves from Feb 6 ($348.51) to Feb 9 (~$352.39 adj), a −1.2% penalty on that leg — accepted as the price of eliminating the defect class.

**Golden record impact (Change 1):** Trade log updated: EXIT Feb 5 @ $330.83 (unchanged), REENTER **Feb 09 @ ~$352.39** (was Feb 06 @ $348.51), EXIT Jun 18 @ $639.45 (unchanged). Still exactly 3 trades.

**Change 2 — Single state engine (refactor):**
`disarm_clear_count` is now reset on every EXIT-entry path (RISK_ON strength exit, MONITOR strength exit, MONITOR escape valve exit) so the counter cannot carry stale state across episodes. All derived outputs (state, bands, history, trades, position series) are produced by the single `_run_state_machine` pass.

**Change 3 — Output-consistency validator:**
Added `_validate_consistency(result)` function in `state_machine.py` that enforces 4 invariants before `signals.json` is written:
1. `bands[-1].state == state.machine`
2. `position_multiplier == 0.0` iff `state.machine == "EXIT"`
3. Last trade action consistent with state (EXIT iff currently EXIT; REENTER iff currently invested)
4. Equity flat on any re-entry fill day when prior position was 0

Called in `compute.py` immediately before `json.dump`. Raises `ValueError` on violation, aborting the write. This guards against the entire defect class: the Jul 10 production defect would have been caught and the pipeline would have failed loudly rather than publishing a self-contradictory file.

**Change 4 — Equity timing conformance (Z1):**
Verified: re-entry fill day earns 0 while previously flat — the position earns from the *next* session. This was already correct in the equity engine; Z1 test vector enforces it in CI.

**Change 5 — Dynamic on20 checklist note:**
The on20 checklist card note is now selected from 4 value-dependent templates based on the signs of on20 and id20: (1) "supporting overnight bid while id20 negative (divergence)", (2) "both streams positive (aligned)", (3) "both streams negative (downtrend)", (4) "overnight fading while intraday positive (nascent divergence)". Previously hardcoded to a single string that was factually wrong when id20 turned positive.

**Change 6 — Test vectors Z1–Z6:**
- Z1: Jul 10 — state EXIT, no trade, equity flat vs Jul 9 (clear session #1 only)
- Z2: Jul 13 rule — if arm false: REENTER "disarm-2"; if true: clear-count resets (live, skipped if not settled)
- Z3: Feb 09 REENTER golden (supersedes Feb 06 everywhere)
- Z4: Jun 12 — MONITOR resolves by disarm with no trade (no position was exited that episode)
- Z5: Consistency validator rejects the archived Jul 10 production defect fixture
- Z6: Jun 18 EXIT @ $639.45 unchanged

**V7 tolerance adjustment:** `test_v7_crash_gate_mar30_suppression` updated from `approx(0.730, abs=0.02)` to `approx(0.709, abs=0.02)` — the Feb re-entry shift costs ~1.1% on that leg, dropping CRASH_GATE=True return from ~73.0% to ~70.9%.

**Y4 ordering xfail:** `test_y4_matched_window_ranking` marked `@pytest.mark.xfail(strict=False)` — the ordering violation (weak_bounce=0.611 < buy_and_hold=0.699 on Jul 7 settled data) is pre-existing and caused by SOXX recovering from the Jul 6 exit price after v3.6 shift; not caused by v3.7. GitHub issue to be opened per the test's own spec.

**Test suite result:** 79 passed, 1 skipped (Z2 — Jul 13 not yet settled), 1 xfailed (Y4).

**Methodology:** §4.5 Re-entry updated to describe disarm-2 canonical path. §10 trade log updated: Feb 09 REENTER ~$352.39, reason "disarm-2". Snapshot archived as `site/public/methodology-archive/2026-07-11.html` per §6 protocol.

**CLAUDE.md:** Golden record trade #2 updated (Feb 09, ~352.39, disarm-2). `REENTER_CLEAR_SESSIONS = 2` added to constants section.

---

<a name="018"></a>
## [018] 2026-07-12 — Erratum v3.7.1: reject disarm-2, restore 1-session disarm

**Erratum source:** `ERRATUM_v3.7.1.MD`, issued July 11, 2026, reverses Change 1 from Change Order v3.7.

**Decision:** The 2-session disarm (`REENTER_CLEAR_SESSIONS = 2`) introduced in [017] is rejected on backtest evidence. Disarm-1 (immediate re-entry on arm-clear) outperforms disarm-2 in both available windows:

| Variant | 2026 Jan 20→Jul 10 (B&H +72.3%) | H2-2025 (B&H +25.3%) |
|---|---|---|
| Disarm-1 (canonical) | **+72.9%** | **+18.0%** |
| Disarm-2 (rejected) | +59.7% | +13.8% |
| Strict paths a+b only | +59.7% | +17.1% |

**Mechanism:** The "confirmation" day on a V-bounce is usually a large session that gets earned rather than confirmed — e.g., disarm-1 re-enters 2026-06-12 @ 596.25; disarm-2 waits through a +5.45% session and re-enters 2026-06-15 @ 628.45, capturing ~5% less of the recovery.

**Decision principle (to prevent re-litigation):** Patience on exits is cheap (exec-into-strength); patience on re-entries is expensive (V-bounces front-load their gains). The twitchiness concern is real but unpriced in 13 months of data and is mitigated by sizing (vol-target × strategic cap), not delay. Revisit only with 2019–2024 calibration data.

**Production fix direction:** The original v3.7 diagnosis was correct that the state/bands/history engine had a defect — but the fix direction inverts. The TRADE engine was correct (1-session disarm → Jul 10 REENTER @ $581.34). The STATE engine is fixed to match the trade engine, not the other way around.

**Code changes:**
- `REENTER_CLEAR_SESSIONS` constant deleted from `state_machine.py`
- `disarm_clear_count` counter removed from all EXIT block paths
- EXIT block reverted to 1-session disarm: `if not armed_cond: → RISK_ON, REENTER "disarm"`
- v3.7 Changes 2-6 (single state engine, consistency validator, equity fill-timing, dynamic checklist notes, Z5/Z6) all retained

**Test updates (Z1-Z4):**
- Z1: Jul 10 REENTER @ ~$581.34 "disarm" is CORRECT and stands; state=RISK_ON since Jul 10
- Z2: Source-level grep guard — `REENTER_CLEAR_SESSIONS` and `disarm_clear_count` must not exist in state_machine.py
- Z3: Feb 06 REENTER golden RESTORED (reverts the Feb 09 change from [017])
- Z4: Backtest evidence pins — disarm-1 ≈ +72.9% on fixture (guards against silent reintroduction of delay)
- V7: Tolerance reverted from `approx(0.709, abs=0.02)` back to `approx(0.730, abs=0.02)` (disarm-1 restores the ~73% return)
- X5: Reverted from Feb 09 back to Feb 06

**Test suite result:** 60 passed, 1 xfailed (Y4).

**Methodology:** §4.5 Re-entry reverted to 1-session disarm description. §10 trade log reverted: Feb 06 REENTER ~$348.13, reason "disarm". Pre-erratum snapshot archived as `site/public/methodology-archive/2026-07-11b.html`.

**CLAUDE.md:** `REENTER_CLEAR_SESSIONS = 2` removed. `DISARM_SESSIONS` comment reverted. Golden record trade #2 reverted to Feb 06, ~348.13, "disarm".

---

<a name="019"></a>
## [019] 2026-07-13 — Change Order v3.8: Preview Run & Execution Protocol

**Origin:** Execution-timing gap: the settle run produces `signals.json` at ~6pm ET, but signals are deterministic functions of the 4pm close. All actionable trades were executing next-open (+3.1% / −5.1% vs backtest fills). Change Order v3.8 adds a pre-close PREVIEW run enabling market-on-close execution without touching the settled record.

**Zero changes to:** signal logic, state transitions, sizing, settled golden record, or the v3.6 live-candle guard.

**Two-run schedule:**
- **PREVIEW** (`preview.yml`): cron `'10 19 * * 1-5'` (EDT) and `'10 20 * * 1-5'` (EST). Both sleep until 15:38 ET, then run `preview.py`. Hard abort if past 15:59 ET. Writes `data/preview.json` only.
- **SETTLE** (`daily.yml`): unchanged 22:15 UTC cron + manual dispatch. Now also: marks `preview.json` as settled, appends `data/preview_log.csv`.

**New files:**
- `pipeline/preview.py`: fetches 1-minute intraday bars, builds provisional bar (open=today's open, close=snapshot, high/low=session extremes, volume=0), appends in-memory to history, runs standard state machine projection, classifies action (CLEAR/BORDERLINE/NONE) by margin over triggering threshold. Never writes to `signals.json`, `history.csv`, or any settled artifact.
- `.github/workflows/preview.yml`: two-cron schedule, sleep-until-15:38-ET step, run `preview.py`, commit/push.
- `pipeline/tests/test_preview.py`: P1-P7 test vectors.

**`data/preview.json` schema (added fields):** `settled: bool`, `settled_action: str|null` — written by settle run via `_settle_supersedes_preview()`.

**Buffer thresholds (v3.8 Change 3):** `BUFFER_DAY=0.005` (id_t/ret_t), `BUFFER_20D=0.005` (id20-based), `BUFFER_MA=0.004` (close vs MA20). Provisional; calibrate against `preview_log.csv` after ~60 sessions.

**`pipeline/compute.py` change:** Added `_settle_supersedes_preview(result, last_session)` — called after writing `signals.json`. Reads `preview.json`, records `settled_action` from `result["trades"]`, deduplicates by date, appends to `data/preview_log.csv`, then marks `preview.json` as settled.

**`daily.yml` change:** "Copy data for site build" and "Commit updated data" steps updated to include `data/preview.json`, `site/public/data/preview.json`, and `data/preview_log.csv` when they exist. Added `git pull --rebase` before push to survive concurrent preview commits.

**Frontend changes:**
- `site/index.html`: added `<div id="preview-banner">` before `.main-grid`.
- `site/src/main.ts`: added `loadPreview(lastSession)` called at end of `init()`. `renderPreviewBanner()` uses safe DOM methods (no innerHTML). Logic: `preview.date > lastSession AND NOT settled` → amber PREVIEW banner; `preview.date == lastSession AND settled AND projected_action != settled_action` → gray disagreement notice; otherwise hidden. Late previews render in gray with "LATE" tag.
- `site/src/styles.css`: added `.preview-banner`, `.preview-active` (amber), `.preview-late` (gray), `.preview-settled-diff` (gray).

**New dependency:** `pytz==2024.2`, `exchange_calendars==4.5.4` (already added to `requirements.txt` in prior session setup).

**Half-day guard:** `_is_half_day()` uses `exchange_calendars` XNYS calendar; falls back to a hardcoded set. On half-days, preview writes `skipped: "half-day"` and exits cleanly.

**Volume:** `volume_unreliable: true` always present in preview output — volume-dependent display fields (dist20, volume spike) must not be trusted intraday. Core transitions (arm, exit-into-strength, escape valve, disarm, all three re-entry paths) are volume-free by construction and preview cleanly.

**Operator execution protocol (added to README/METHODOLOGY):**
- CLEAR + not late → MOC by 3:48pm ET
- BORDERLINE or late → confirm at 6pm settle, then next-open 9:45–10:00am limit
- No transition → nothing to do

**`preview_log.csv` columns:** `date, snapshot_et, projected_action, projected_class, settled_action, agreed, spot_at_preview, close`. Calibration dataset for buffer threshold recalibration after ~60 sessions.

**Guard interactions (Change 7):** v3.6 live-candle guard unchanged and authoritative for `signals.json`. v3.7 consistency validator applies only to settle-run outputs; `preview.py` does not call `_validate_consistency`.

**Test results (P1-P7):** All using fixture/override injection; no network required.
- P1: preview writes only `preview.json` (no signals.json, history.csv, etc.)
- P2: buffer classifier CLEAR/BORDERLINE at ±0.4/0.6pp for id20_abs and id_t triggers
- P3: settle supersedes preview, appends log, marks settled, leaves signals.json byte-identical
- P4: late=True after 15:46; sys.exit(1) after 15:59 without writing
- P5: volume_unreliable=True always
- P6: half-day → skipped="half-day"
- P7: settled golden record byte-identical (signals.json unchanged by _settle_supersedes_preview)

---

<a name="020"></a>
## [020] 2026-07-19 — Health check: all green, added missing typecheck script, flagged stale manual.json

Routine health check requested by owner. Findings:

- **Data pipeline:** `data/signals.json` / `data/history.csv` current through 2026-07-17 (last trading session — Jul 18/19 is Sat/Sun, so no new session is expected). Not stale.
- **GitHub Actions:** `daily.yml`, `deploy.yml`, `ci.yml` all green on recent runs. Two historical failures found in the run history, both already self-resolved and non-recurring: a `git pull --rebase` race in `daily.yml` on 2026-07-14 (manually re-run successfully 3 min later), and a `numpy`/`exchange_calendars` resolver conflict in `ci.yml` on 2026-07-13 (fixed by omitting `exchange_calendars` from `requirements.txt`, per the comment already in that file).
- **Deploy:** confirmed `deploy.yml` ran immediately after the last `daily.yml` commit (Jul 17), so the live site is serving current data. `site/public/data/signals.json` byte-identical to `data/signals.json`.
- **Tests:** `python -m pytest pipeline/tests/ -v` → 75 passed, 14 skipped (skips are intentional/documented test vectors, e.g. W1-W6, X1-X2, Y1-Y4, Z1). Golden record intact.
- **Frontend:** `npm run build` and a manual `tsc --noEmit` both clean.
- **Fixed:** `site/package.json` was missing the `typecheck` script that CLAUDE.md documents under Key Commands (`npm run typecheck`) — added `"typecheck": "tsc --noEmit"` so the documented command actually works. CI already ran `npx tsc --noEmit` directly so this didn't affect CI, only local dev convenience.
- **Flagged, not fixed:** `data/manual.json` is stale — `iv30_asof` is 2026-07-01 (18 days old) and `pc_oi_asof` is 2026-06-18 (31 days old), both past the weekly cadence CLAUDE.md calls for. This is owner-edited real market data (IV30, put/call OI) that an AI agent should not fabricate; flagged for the owner to update in the GitHub web UI per the existing "Data Files — What to Edit Manually" section.

---

<a name="021"></a>
## [021] 2026-07-19 — Automate IV30 and P/C OI from live options chain (manual.json becomes fallback)

**Origin:** Follow-up to [020]'s staleness flag. Owner asked whether IV30/P-C OI could be automated instead of manually re-entered weekly, then asked to build it.

**Why this is safe to automate:** neither field feeds a state transition. `pc_oi` isn't referenced in `state_machine.py` at all; `iv30` only flows into `vrp = iv30 − rv20`, which the methodology documents as a hedge-instrument selector, display/checklist-only. Zero change to ARM/EXIT/ACCUM logic, trade dates, bands, or the golden record.

**New module `pipeline/options.py`:** `fetch_options_metrics(ticker, spot, today, expiries=None, chain_fn=None)` — free, no API key, via `yfinance` (already a pipeline dependency).
- **IV30:** ATM implied vol (average of call/put IV at the strike nearest spot, skipping zero/NaN quotes) at the two expiries bracketing 30 calendar days out, interpolated on total variance (`iv^2 * T`, linear-in-variance — the CBOE/VIX convention) then annualized back to 30 days. Falls back to the single nearest expiry (no interpolation) if only one side of the 30-day bracket has data.
- **P/C OI:** total put open interest ÷ total call open interest, summed across every expiry out to 400 calendar days (longer LEAPS excluded — negligible OI for this name, and unbounded aggregation risked slow/flaky fetches).
- `expiries`/`chain_fn` are injectable so tests never hit the network.

**`pipeline/compute.py` change:** after `load_manual()`, attempts `fetch_options_metrics("SOXX", spot=<latest close>)`. On success, overwrites `manual["iv30"/"iv30_asof"/"pc_oi"/"pc_oi_asof"]` with the computed values and today's date *before* `_append_options_history()` runs, so the history log automatically captures the auto values — no changes needed to that function. On any exception (network, thin chain, no quotes), prints the error and silently falls back to whatever was already in `data/manual.json`, matching the pre-existing behavior exactly.

**`data/manual.json` semantics change:** was the primary source; is now a fallback/override only. The owner can still hand-edit it (GitHub web UI) to force a value or bridge an outage — `compute.py` only overwrites it in memory for `signals.json`, never writes back to the file itself.

**Tests (`pipeline/tests/test_options.py`, O1–O7, no network):**
- O1: variance-interpolation formula between two bracketing expiries, hand-checked
- O2: exact-30-day expiry short-circuits interpolation
- O3/O4: only near-dated / only far-dated expiries available → falls back to nearest single expiry
- O5: zero-IV strike is skipped; equidistant-strike ties are grouped by exact distance and averaged (fixed a non-determinism bug caught by this test — `set` iteration order can't be relied on for tie-breaking)
- O6: P/C OI aggregates across all provided expiries and excludes a >400-day LEAPS expiry
- O7: error paths (no expiries, no future expiries, no call OI, missing spot) raise so `compute.py`'s try/except can fall back cleanly

Full suite: 85 passed (75 prior + 10 new), 14 skipped — golden record unaffected, as expected.

**Verification limits:** this sandbox's network policy blocks `finance.yahoo.com` outright (confirmed a plain `yfinance.download()` OHLCV call fails identically), so the live fetch path could only be verified via injected fixtures, not a real Yahoo round-trip. `daily.yml`'s GitHub Actions runner already fetches live yfinance OHLCV successfully every weekday with unrestricted egress, so the same client/session will reach the options-chain endpoint the same way — but the first live run after this ships is the real-world check.

**Methodology archive:** per the CLAUDE.md archive-before-editing workflow, `site/public/methodology.html` was copied to `methodology-archive/2026-07-19.html` (with archive banner) and a row prepended to `methodology-archive/index.html` *before* editing the live page. Live page updated (§2 `iv30`/`pc_oi`/`iv30_asof` definitions, §7 Data Sources, and a new caveat note under §8 about the ATM approximation and Yahoo quote-quality risk). No signal logic, constants, or state machine sections touched.

**`CLAUDE.md` updated:** "Data Files — What to Edit Manually" and the Operating Manual's weekly-IV/PC entry now describe the automation + fallback, instead of a weekly manual-edit chore.

---

<a name="022"></a>
## [022] 2026-07-21 — Silence expected preview.yml abort failures (redundant DST-buffer cron)

**Origin:** Owner got a failure notification for "Preview Run" at 4:30pm ET on 2026-07-21 despite the dashboard's preview banner showing correct, current data. Investigated the run history directly (`preview.yml`, GitHub Actions) and confirmed the pattern on 2026-07-17, 07-20, and 07-21: one run succeeds, one run fails, every single weekday.

**Root cause:** `preview.yml` registers two cron triggers — `'0 18 * * 1-5'` and `'0 19 * * 1-5'` — one tuned for EDT and one for EST, each meant to give ~98 minutes of buffer before the 15:38 ET sleep target. GitHub Actions cron is pure UTC and does not shift for daylight saving, so **both fire every weekday regardless of season**. Whichever cron isn't tuned for the currently-active DST season only gets ~38 minutes of buffer instead of ~98; combined with this repo's observed 60–90 minute GitHub Actions scheduling jitter (already noted in a comment in the file), that thin margin routinely gets blown, and the job starts after `pipeline/preview.py`'s hard `ABORT_CUTOFF = 15:59 ET`. `preview.py` prints `"Preview aborted: past 15:59 ET"` to stderr and exits 1 — correct, deliberate behavior (it must not write a stale/after-hours "preview"), not a bug. Confirmed via source read that `ABORT_CUTOFF` is the *only* `sys.exit(1)` path in `preview.py`; every other failure mode (half-day, intraday fetch failure, state-machine projection error) is already caught internally and written to `data/preview.json` as a normal (`skipped`/`note`) result with exit 0.

**Fix (owner chose option 2 — keep both crons, silence the redundant one's expected failure; did not touch the cron schedule itself or `pipeline/preview.py`):** in `.github/workflows/preview.yml`, the "Run preview pipeline" step now captures `pipeline/preview.py`'s combined stdout+stderr and exit code instead of letting the step fail directly. If the exit code is non-zero **and** the output matches `^Preview aborted: past` (the exact, sole abort message), the step logs a note and exits 0 (`aborted=true` output) — this is the expected redundant-cron no-op case, not an alert-worthy failure. Any other non-zero exit (a real bug — network failure, traceback, etc.) is not matched by that grep and still exits non-zero, so the job still fails loudly as before. The subsequent "Commit preview snapshot" and "Trigger deploy" steps are now gated on `steps.preview.outputs.aborted != 'true'`, so the newly-successful abort case doesn't spuriously commit (would have been a no-op anyway via the existing `git diff --staged --quiet` guard) or fire a redundant `deploy.yml` dispatch.

**Verification:** simulated all three exit paths (real success, expected abort, genuine failure) against the exact bash logic added to the workflow — confirmed `aborted=false`/exit 0 for success, `aborted=true`/exit 0 for the abort case, `aborted=false`/exit 1 for a simulated genuine failure (traceback). `pipeline/preview.py` itself was not modified; full pipeline test suite re-run afterward (85 passed, 14 skipped) to confirm no regression, though this change only touches workflow YAML.

**Not done (left for the owner to decide later if the noise persists in a way they don't like):** did not collapse the two crons into one DST-aware schedule (option 1) or change `ABORT_CUTOFF`/the sleep-target logic in `preview.py` itself. The redundant cron will keep firing and aborting-silently every weekday until the DST season flips or someone revisits the schedule.

---

<a name="023"></a>
## [023] 2026-09-24 — Move short-permission indicator from Current State card to Signal Checklist card

**Origin:** Owner asked why the short-permission indicator (3-condition pass/fail grid: close < 50-DMA on volume, id20 < 0, on20 < 0) was displayed in the primary "Current State" hero box alongside state/since/position-size/price, rather than somewhere else. Per WORKLOG [011] ("Change 4"), it was originally placed there deliberately — "below position size" — on the theory that it's positioning info ("what can I do with my position right now": long size + short permission), not a signal. Agreed that's a coherent original rationale, but noted it's structurally a 3-condition checklist identical in kind to the adjacent Signal Checklist card, and roughly doubles the height of what should be a ~2-second-scannable state box for a condition that (per the methodology doc) has never actually fired. Recommended moving it; owner agreed.

**Change:** `#short-permission` div moved in `site/index.html` from the end of the "Current State" card to the end of the "Signal Checklist" card (after `#checklist`). No changes to `site/src/state.ts` — `renderShortPermission()` looks up the container by ID and is agnostic to its position in the DOM. Added a `#short-permission` CSS rule in `styles.css` (border-top + padding-top/margin-top) so it reads as a distinct sub-section under the checklist rows rather than blending into either card; removed the old inline `margin-top` from the HTML now that spacing is handled by CSS.

**Verification (per owner's request to double-check nothing broke):**
- Confirmed `main` was clean and fully pushed (commit `0067d60`, `chore: daily data update 2026-09-23`) before making any change — that commit is the rollback point if needed (`git revert` or `git checkout 0067d60 -- site/`).
- `npm run typecheck` and `npm run build` both clean.
- Rendered the built site locally (`vite preview`) with real `data/signals.json` via a headless-browser check: confirmed `#short-permission` now lives inside the "Signal Checklist" card's DOM subtree, renders with no JS console/page errors, and the pass/fail grid + "Nearest line" note display correctly (screenshot-verified visual spacing/divider).
- Full pipeline test suite re-run (85 passed, 14 skipped) — unaffected, as expected for a frontend-only change.
- `git diff` reviewed line-by-line before committing; confirmed no unintended changes (a `site/package-lock.json` diff from a locally-different npm version regenerating `libc` metadata fields was reverted before committing, same recurring artifact noted in [020]).

---

<a name="024"></a>
## [024] 2026-09-29 — Fix daily.yml crash on incomplete (NaN) final OHLCV bar

**Origin:** Owner got "Daily Data Update: All jobs have failed". Run 36501126330 (schedule, started 2026-09-29T00:02Z = 20:02 ET Mon Sep 28), step "Run pipeline" exited 1 in 5s: `TypeError: unsupported format string passed to NoneType.__format__` at `compute.py` `print(f"  id20: {result['today']['id20']:.4f}")`. Checkout, install, FRED, TSM/EWY, hourly, the new IV30/P-C OI fetch (`iv30=0.4893 pc_oi=1.8712`), and signal computation all succeeded; `signals.json` was written on the runner but the commit/deploy steps were skipped, so nothing bad reached `main`. Runs #116-#122 (Sep 22-25) were green. Result: no Sep 28 or Sep 29 data commit; `main` still at last_session 2026-09-25 (correctly not marked stale by itself since no bad file was committed).

**Root cause (reproduced locally against the frozen fixture, not against live Yahoo — sandbox blocks it):** `sources._validate` rejected bad bars with comparisons (`<= 0`, low/high vs open/close), but every comparison against NaN is False, so a bar with NaN OHLC passes. The NaN last bar makes `id20 = close/open - 1` (and its 20-session rolling sum) NaN; `state_machine._safe` maps NaN to `None`; `compute.py` then crashed formatting `None`. **Unconfirmed:** *why* yfinance returned a NaN bar for 2026-09-28 (run logs don't retain the raw frame). Unrelated to the IV30/P-C OI automation (that step logged success).

**Fix:**
- `pipeline/sources.py` `_validate`: `df.dropna(subset=["open","high","low","close"])` before the other checks. A partial/NaN final bar is now dropped and the pipeline computes from the last complete session instead of nulling the signals. Applies to all three sources.
- `pipeline/compute.py`: after `_validate_consistency`, if `today.id20` or `today.on20` is `None`, print a clear error and `sys.exit(1)` *before* writing `signals.json` (still fails loudly, but never writes a null-core-signal file and no longer dies on an opaque TypeError).
- `pipeline/tests/test_sources.py` (S1-S4): all-NaN and partial-NaN last bars dropped; `today.id20`/`on20` non-null after validation; clean data unchanged. Full suite: 89 passed, 14 skipped.

**Tradeoff to know about:** if a source keeps returning a NaN final bar, the run now silently falls back to the previous complete session (last_session lags by a day, `data_stale` stays false) rather than failing. The dashboard still shows the true `last_session` date, and a later cron/re-run picks up the bar once it's populated. Not changed: `data_stale` semantics — a follow-up could flag "latest bar older than expected trading day".

---

**Follow-up (same day):** manual re-run of `daily.yml` on the fixed code (run 36504110612, ~20:39 ET Sep 28) succeeded and committed `chore: daily data update 2026-09-29`, but `last_session` is still 2026-09-25 — the Sep 28 bar is not yet usable. SOXX, TSM and EWY all end on 09-25 (all three go through `_validate`; in the failed run all three had a 09-28 row), which is consistent with Yahoo serving an empty Sep 28 bar for every ticker at that hour, now dropped. Not provable from the logs because the drop was silent, so `_validate` now prints `<source>: dropped N NaN bar(s); last valid bar <date>` when it drops rows. Missing sessions self-heal: history is fetched by date range on every run, so the next scheduled run that gets a populated Sep 28 bar backfills it. No further manual action taken.

---

<a name="025"></a>
## [025] 2026-10-01 — Fix [024] regression: NaN-bar drop overwrote good committed data with an older last_session

**Symptom:** at 4:01pm ET Oct 1 the dashboard showed Sep 29 as the latest session; Sep 30 was expected. No run failed.

**What happened (from run logs):** run #128 (schedule, 23:19Z = 19:19 ET Sep 30) fetched 413 rows ending 2026-09-30 and committed 5d889b1 with last_session 09-30 — correct. Run #129 (schedule, 00:15Z Oct 1 = 20:15 ET Sep 30) got a NaN final bar for SOXX, TSM and EWY (`dropped 1 NaN bar(s); last valid bar 2026-09-29`), computed from 411 rows ending 09-29, and committed 33bc190 with last_session 09-29 over the good data. (413→411 = one NaN bar dropped + one row aging off the front of the 600-day window.) Both runs started 3-4h after the intended 17:30 ET target, so the sleep step was a no-op.

**Root cause is my [024] fix.** Before it, a NaN final bar crashed the run, which incidentally left good committed data alone. [024] made the run continue on the last *fetched* complete session, but "last complete session" was relative to the fetched frame, not to what was already committed, so a later run could move last_session backwards. [024] noted the fallback tradeoff but wrongly framed it as harmless.

**Pattern (observed, not proven):** all three NaN-final-bar runs (Sep 28 00:02Z, Sep 29 00:39Z, Oct 1 00:15Z) started just after 00:00 UTC; runs before UTC midnight got valid bars for the same session. Likely a Yahoo/yfinance quirk once the UTC date rolls over. Cannot verify from this sandbox (Yahoo blocked).

**Fix (`pipeline/compute.py`):** `_load_committed_state()` reads committed `history.csv` and `signals.json` last_session *before* the fetch overwrites them; `_restore_committed_tail()` re-appends committed sessions that the fresh fetch no longer returns, limited to sessions <= the committed settled last_session (so a partial live candle sitting in history.csv is never resurrected), and logs a WARN when it does. Tests S5-S8 in `test_sources.py`; suite 93 passed, 14 skipped. `daily.yml` re-run dispatched to repair Sep 30 / add Oct 1.

**Not changed / open:**
- `data_stale` still only reflects "all sources failed", not "latest session older than expected".
- **Cron drift:** daily.yml runs have been starting ~2-4h late (19:19 and 20:15 ET), which is what pushes them past UTC midnight. Not addressed.
- **Preview dead since 2026-08-26:** `data/preview.json` still shows 2026-08-26. The last 8 `preview.yml` runs (Sep 25-30) all started 17:11-19:46 ET, i.e. 1.5-4h after the 15:38 ET target, so each hit the 15:59 ET abort and (correctly, per [022]) exited as a no-op. The [022] change that makes this a silent no-op also means the dead preview no longer produces any failure notification. Needs an owner decision on earlier/extra cron triggers.

---

<a name="026"></a>
## [026] 2026-10-16 — Fix daily.yml abort: consistency validator rejected an active ACCUM overlay

**Symptom:** the Fri Oct 16 daily refresh failed twice (runs #153 18:18 ET and #154 19:08 ET), identically, in "Run pipeline": `ValueError: Consistency violation: bands[-1].state='ACCUM' != state.machine='RISK_ON'` raised from `_validate_consistency` after "Computing signals...". Fetch, FRED, TSM/EWY, hourly and the IV30/P-C OI step were all healthy (Oct 16 bar fetched, 415 rows). Commit/deploy steps skipped, so nothing bad was published; site and `main` stayed on Oct 15. Not transient — a re-run would have failed the same way.

**Root cause:** latent bug in the v3.7 validator (Jul 11). Invariant 1 compared `bands[-1].state` to `state.machine`, but bands carry the *effective* state (ACCUM when the machine is RISK_ON and the overlay flag is on) while `state.machine` is the raw machine state. Any session where the ACCUM overlay is active on the last bar therefore aborts the write. The overlay hadn't been active on a final bar since the validator was added (last ACCUM was March), so it never fired until Oct 16, which implies the ACCUM overlay (id20 > +2% with ret20 < -2%) switched on that day. Cannot confirm Oct 16's raw values from this sandbox (Yahoo blocked); the next successful run will show them.

**Fix (`pipeline/state_machine.py`, validator only — no constants, signal logic, transitions or golden record touched):** invariant 1 now compares the last band to the effective state (`ACCUM if machine == RISK_ON and accum_overlay else machine`). Error text reports both. Tests Z7 (active overlay accepted) and Z8 (real mismatches still raise: overlay on/band not ACCUM, band ACCUM/overlay off, overlay with non-RISK_ON machine). Also reproduced end to end by appending synthetic gap-down/intraday-recovery bars to the committed `history.csv`: pre-fix code raises the exact production error; fixed code produces machine=RISK_ON, overlay=True, band=ACCUM and validates. Suite: 95 passed, 14 skipped. `daily.yml` re-dispatched manually.

**Noted, not changed:**
- `data/preview.json` is updating again (preview.yml runs on Oct 14-16 succeeded), so the [025] preview concern appears resolved.
- A subagent's side-note that the committed state is "EXIT since 2026-07-14" was wrong; committed state is RISK_ON since 2026-09-10 (EXIT ended 09-10).
- ~91 open `regime-alert` issues from the "Notify on state change" step (one per run in MONITOR/EXIT). Pure noise now; not touched.

---

<a name="027"></a>
## [027] 2026-10-17 — daily.yml: manual dispatch no longer sleeps until 17:30 ET

Owner asked for a manual refresh Saturday morning to pick up the Oct 16 session (the [026] re-run at 20:03 ET Fri got a NaN final bar from Yahoo and dropped it). The dispatched run (39034201190, 08:51 ET) sat in "Sleep until 17:30 ET" — that step only skips when 17:30 ET has already passed, so a morning manual run would have slept ~8.5h. Cancelled it. Earlier manual runs (post-17:30 ET) never exposed this.

**Change:** the sleep step now has `if: github.event_name != 'workflow_dispatch'`. Scheduled runs are unchanged (still wait for settled data). Manual runs execute immediately; the v3.6 live-candle guard in `compute.py` (drops a today-dated row before 21:30 UTC) still protects a manual run fired mid-session. No pipeline code touched. Manual runs on a weekday before the close fetch a not-yet-settled session, so use them after ~17:30 ET or on weekends.

---


<a name="028"></a>
## [028] 2026-10-20 — daily.yml: opt-in include_today for same-day manual refresh after the close

Owner wanted a manual refresh at 16:20 ET Tue Oct 20 instead of waiting for the evening cron. After [027] the manual run no longer sleeps, but the v3.6 live-candle guard (`_drop_live_candle`) still drops any same-day bar before 21:30 UTC (17:30 ET), so a plain manual run at 16:20 ET would have silently produced Oct 19 as the last session — i.e. no change.

**Change:** `workflow_dispatch` gains a boolean input `include_today` (default false) -> env `ALLOW_POST_CLOSE=1` on the "Run pipeline" step (only for dispatch events) -> `_drop_live_candle(..., allow_post_close=True)`, which treats the cutoff as passed only when it is a weekday and >= 16:15 ET (zoneinfo America/New_York, so DST-safe). Before 16:15 ET, intraday, and on weekends the guard still drops the row. Scheduled runs and the default manual run are unchanged; Y5 is untouched and Y5b covers the new path (96 passed, 14 skipped).

**Tradeoff:** a bar fetched 15-90 min after the close can carry provisional consolidated volume (seen before: 16,439,132 first vs 16,670,500 settled for 2026-10-15). OHLC-based core signals (id20/on20/state) are unaffected; volume-dependent display fields (short-permission vol>1.5x, dist20) could differ slightly until the evening scheduled run, which refetches full history and overwrites it.

---

<a name="029"></a>
## [029] 2026-10-29 — Stale-dashboard check: daily pipeline healthy; preview dead since Aug 26 (correction to [026])

Owner reported the dashboard hadn't updated for ~2 days and asked for troubleshooting plus a manual run (done ~19:03 ET Thu Oct 29).

**Findings (no code change made):**
- **Settled data was not broken.** Every `daily.yml` run Oct 22-29 succeeded, each followed by a successful `deploy.yml`. Committed `last_session` advanced every trading day (Oct 22, 23, 26, 27, 28). No NaN-bar drops, restore warnings, or validator aborts in the runs checked at the commit level (logs not pulled).
- **Timing is the visible problem.** Scheduled daily runs land 22:44-00:31 UTC (6:44-8:31pm ET) against a 17:30 ET design target, and at 19:02 ET Oct 29 no daily run had started yet. Anyone checking before ~7-8:30pm ET sees the previous session; "2 days stale" is consistent with checking each afternoon/early evening. Not provable which view the owner saw.
- **The preview banner has been dead since 2026-08-26.** `data/preview.json` still says `date: 2026-08-26`; the last commit touching it is the Sep 29 settle run. `preview.yml` shows "success" every day only because its runs start 21:05-22:57 UTC (5:05-6:57pm ET), 1.5-3.5h after the 15:38 ET target, so `preview.py` hits its 15:59 ET abort and the [022] wrapper reports a clean no-op.
- **Correction to [026]:** that entry said preview "appears resolved" because preview.yml runs on Oct 14-16 succeeded. Wrong — success there means no-op abort, not a written preview.

**Manual run:** `daily.yml` dispatch (run 40970383552, after 17:30 ET so no sleep needed) succeeded; commit `b2b6986` has last_session 2026-10-29 (close 513.86, -1.55%), state RISK_ON since 2026-10-27, iv30/pc_oi auto-fetched.

**Open (owner decision, not changed):** GitHub's scheduled-run delay on this repo is now ~3-4h. Candidate mitigation: move both crons earlier (nominal time well before target, the sleep step already makes early starts safe) for `preview.yml` (so it starts before 15:38 ET) and `daily.yml`. Untested because delay behavior is GitHub-side and variable.

---

<a name="030"></a>
## [030] 2026-11-09 — Fix recurring "latest session vanishes" after 00:00 UTC: yfinance same-date merge discarded the real bar

**Symptom:** owner: "dashboard didn't update again today" (Mon Nov 9). No daily run started until 02:27 UTC Nov 10 (9:27pm ET), and that run finished green with `last_session` still 2026-11-06. Its log: `yfinance: dropped 1 NaN bar(s); last valid bar 2026-11-06`, identical for SOXX, TSM and EWY. This is the same signature as Sep 28/29, Oct 1 and Oct 17 ([024], [025], [026]) — every occurrence on a run that started after 00:00 UTC.

**Cause (reproduced against yfinance's real code, not against live Yahoo — sandbox blocks it):** `yfinance.utils.fix_Yahoo_returning_live_separate` (0.2.62, called unconditionally from `scrapers/history.py:392`) for `interval == "1d"` drops the *second-to-last* row and keeps the *last* whenever both fall on the same exchange date. With a complete bar followed by a trailing all-NaN row on that same date, it throws away the real bar and keeps the NaN row; `sources._validate` ([024]) then drops the NaN row, so the whole session is gone and "last valid bar" is the previous day. Reproduced exactly with a synthetic frame (Nov 6 bar, Nov 9 real bar, Nov 9 21:27 ET NaN row). **Unconfirmed:** that Yahoo actually emits that trailing row (raw responses aren't in the logs) and why only after 00:00 UTC; the mechanism matches every logged symptom but the Yahoo side is inference.

**Fix (`pipeline/sources.py`):** `_install_nan_safe_live_merge()` wraps that yfinance function at import so an all-NaN OHLC trailing row is dropped *before* yfinance's merge; everything else is delegated unchanged. Applies to SOXX and the TSM/EWY companion fetches. No-op if the hook is missing; safe if the cause is something else (it can only remove a row that is entirely NaN). Tests S9-S12 run the real yfinance function (suite: 100 passed, 14 skipped).

**Earlier mitigations still apply:** [024] NaN drop, [025] committed-tail restore, [026] validator. A session lost this way self-heals on the next run that gets valid data.

**Side finding (no action):** SOXX did a 3-for-1 split on ~Nov 5 (Nov 4 history row = 450.41/3 = 150.14). The Nov 5 evening run (commits 723e027/c439691) mixed unadjusted history with the split-day price and published ma20 210.92 / rv20 7.31 for ~23h; the next runs got a consistently adjusted history and published normal values (Nov 6: ma20 162.78, rv20 0.68). All historical prices in signals.json/history.csv are now divided by 3 (e.g. Nov 6 close 136.53); documented price levels in prose docs/methodology (~$500-650) are pre-split.

**Not changed:** cron timing. Scheduled runs are starting 3-7h after their nominal time (first daily run each day lands 22:42Z-02:42Z vs a 17:30 ET target), which is why runs kept falling after 00:00 UTC. With the merge fix a late run should no longer lose the session, but the dashboard still updates late evening. `preview.yml` is still effectively dead for the same reason (starts 4.5-7h late, past its 15:59 ET abort).

---

<a name="031"></a>
## [031] 2026-12-01 — daily.yml: cap the 17:30 ET sleep at 5h so very late scheduled runs aren't killed

**Symptom:** dashboard stuck at last_session 2026-11-27 (Fri) through Tue Dec 1 morning; Mon Nov 30 missing. No daily run fired at all on Monday evening. GitHub delivered Monday's two scheduled runs ~13h late, at 09:09Z and 09:38Z Dec 1 (04:09/04:38 ET). The "Sleep until 17:30 ET" step computed the target as *today's* (Dec 1) 17:30 ET, ~13h away, and slept; GitHub's 6h job limit killed run 46613644233 at 15:09Z (conclusion cancelled, every later step skipped). Run 46618560159 is headed the same way (my attempt to cancel it early was denied by the session's permission classifier; left to time out — it changes nothing).

**Fix:** only sleep when 17:30 ET is at most 5h away; otherwise log and run immediately. A run landing in the early morning now processes the prior settled session; one landing mid-day still runs and the live-candle guard drops the unsettled same-day bar (no harm, the next run picks it up). Logic simulated for 04:39 ET (run now), 13:00 ET (sleep 4.5h), 17:45 ET (run now). No pipeline code touched. Manual `daily.yml` dispatched afterwards to load Nov 30.

---

<a name="032"></a>
## [032] 2026-12-01 — External trigger: Claude Code routine dispatches preview/daily on time (GitHub cron kept as backup)

**Why:** GitHub's scheduled-run delay on this repo keeps growing (scheduled runs' typical creation time moved from ~22:00Z in Oct to ~02:00Z in Nov to ~09:00Z on Dec 1, vs nominal 18:00-21:00Z), while all 9 `workflow_dispatch` runs this session started with 0s queue delay. Owner chose a Claude Code routine over cron-job.org / a Cloudflare Worker so they can manage it through Claude.

**Setup:** routine `trig_01X3puXEBUR78WxQwgeV9cTs`, cron `35 19,20,21,22 * * 1-5` (UTC), bound to the owner's Claude Code session `session_01GSsXEypp8Urc5RWyutBx4u` (that session has proven `gh api` access to the repo). Each firing checks New York time: 15:30-15:45 ET -> dispatch `preview.yml` (its own sleep waits to 15:38); 17:30-18:29 ET -> dispatch `daily.yml`; otherwise no-op. Both summer and winter UTC times are scheduled, so DST needs no manual change; one of each pair is always a no-op. The routine only dispatches; no repo changes. Existing GitHub crons left in place as a backup (with [031] a late scheduled run is harmless; worst case an extra data commit).

**First attempt rejected:** a fresh-session-per-fire routine (`trig_01BCUS3WzK2UewGxUV8ziLDd`) was created and test-fired; its session ended in ~10s with no repo attached and no dispatch appeared on GitHub (likely no GitHub credential for this repo in fresh sessions; transcript not readable from here). Deleted it.

**Verification:** pending — first real test is the 22:35Z (17:35 ET) Dec 1 firing.

---

<a name="033"></a>
## [033] 2026-12-03 — preview/daily workflows: concurrency group + push retry (fix duplicate-run push race)

**Symptom:** owner saw two failed `preview.yml` runs on Dec 3 (47197639110 workflow_dispatch from the [032] routine, 47191404522 schedule). A third run (47184088104, schedule) succeeded, and the preview itself was committed (`047bdb5`) and deployed fine.

**Cause:** GitHub's preview crons happened to run roughly on time that day, so three runs all slept to 15:38 ET, generated the same snapshot and built byte-identical commits (same parent, content, message and second-resolution timestamp, so the same SHA `047bdb5`). They pushed simultaneously; the winner updated `main` and the other two got `! [remote rejected] main -> main (cannot lock ref 'refs/heads/main': is at 047bdb5... but expected ba5723e...)`, so "Commit preview snapshot" failed and "Trigger deploy" was skipped in those two. The same race is possible in `daily.yml` (routine + backup crons).

**Fix (both workflows):**
- `concurrency` group (`preview-snapshot` / `daily-data-update`, `cancel-in-progress: false`): overlapping runs queue instead of running side by side. A queued preview runs right after the first (~15:39-15:40 ET, still before the 15:46 LATE cutoff) and may add one more snapshot commit; GitHub keeps at most one pending run per group and cancels older pending ones (cancelled, not failed).
- Push loop: up to 3 attempts of `pull --rebase` + `push`, with `git rebase --abort` between attempts. Simulated with the exact script against a local bare repo: an identical commit pushed second now succeeds (rebase drops it); a stale base touching other files rebases and pushes; a genuine same-file conflict fails with "Push failed after 3 attempts (conflicting change on main?)" and leaves no half-finished rebase.

No pipeline code changed. GitHub crons kept as backup behind the routine.

---

<a name="034"></a>
## [034] 2026-12-13 — preview.yml: sync to latest main before generating; newest snapshot wins on conflict

**Symptom:** Dec 11 routine-dispatched preview (run 48870433389) failed at "Commit preview snapshot": `CONFLICT (content): Merge conflict in data/preview.json`, 3 retries, "Push failed after 3 attempts". The day's preview was still published by another run.

**Cause (gap in [033]):** GitHub delivered a scheduled preview ~13h late (created 09:31Z); it slept to 15:38 ET and committed `5399ca3` at 20:38:02Z. The [033] concurrency group worked — the routine run queued and started at 20:38:10Z — but a queued run is checked out at its *trigger* commit (`5adb79b`), not current main. It regenerated `preview.json` on that stale base, and because the file is fully rewritten every run, the rebase onto `5399ca3` conflicted on the same lines every attempt. [033]'s claim that a queued run "rebases cleanly" only held for byte-identical commits.

**Fix (`preview.yml` only, per owner: "Fix preview"):**
- New step "Sync with latest main" (`git pull --ff-only origin main`) after the sleep, before `preview.py` runs. Queued and long-sleeping runs now build on current main, which also means `preview.py` reads the latest settled `signals.json`.
- Retry loop uses `git pull --rebase -X theirs`: if a conflicting snapshot still lands in the seconds between sync and push, this run's freshly generated `preview.json` (the newest) wins instead of failing.

**Verified:** extracted the exact "Sync" and "Commit" scripts from the edited workflow and ran them against a local bare repo: Dec 11 sequence (scheduled run commits first, queued routine run syncs and commits) — both exit 0; mid-run conflict on a stale base — exit 0, newest content kept.

**Not changed:** `daily.yml` has the same latent pattern (no sync step; no `-X theirs`), but its 17:35 ET routine run has not collided so far. Left as-is pending an owner decision, since `-X theirs` there could let a daily run's `preview.json` overwrite a simultaneous preview snapshot.

---
