# CampusFest 2026 Growth Center — Hyderabad · Challenge A (Attendee Growth)

A 3-slide growth strategy plus a working command center (analytics dashboard, campaign/task manager and an embedded AI copilot) for a major college festival in **Hyderabad**. Goal: **maximise verified attendees**.

| Deliverable | Where |
|---|---|
| 3-slide strategy (PDF) | `Growth_Strategy_Slides.pdf` |
| Working product (open in any browser, works offline) | `index.html` (a copy of `dist/index.html`) |
| Source code | `src/`, `tools/`, `slides/` |
| Original data, kept for chatbot testing | `data/original/Attendee_Dataset.xlsx` and `data/*.csv` |
| Live app | link on slide 1 of the PDF (GitHub Pages serves `index.html` at the repo root) |

---

## 1. The answer

| | 2025 actual | 2026 base | 2026 stretch |
|---|---|---|---|
| **Verified visitors** (admitted + verified + external) | 2,050 | **2,620** (+28%) | **3,032** (+48%) |
| Budget | ₹274,000 | ₹300,000 (₹30k ops reserve) | ₹350,000 (₹40k ops reserve) |
| Cost per verified visitor | ₹133.7 | ₹114.5 | ₹115.4 |
| Identified people (campaign-attributed) | 3,500 | 3,524 | 3,696 |
| Registered | 2,800 | 3,038 | 3,301 |
| Show-up of registrants | 68.8% | 79.8% | 83.1% |
| Walk-ins / bring-a-friend | 125 / n/a | 140 / 57 | 175 / 114 |

**Floor test:** every lever at half strength *and* budget −10% still gives **2,335** (+14%). Without re-allocation (L1) the base case falls to 2,309.

All numbers above are computed by the code in `src/engine.js` from the supplied dataset. `slides/build.js` pulls them straight from the engine, so the slides and the app cannot drift apart.

---

## 2. Why Hyderabad, and what is sourced vs assumed

The supplied event (CampusFest 2025) is fictional and has no city, so the city choice is for the **2026 plan**.

**Sourced facts** (each verified against the page when this README was written):

| Fact | Source |
|---|---|
| Telangana higher-education GER is **40** vs **28.4** for India (AISHE 2021-22) | [Lok Sabha reply, Ministry of Education](https://education.gov.in/sites/upload_files/mhrd/files/parliament_annexure_en/LSUQ_344.pdf) |
| Hyderabad district has **491 colleges**, third-most in India in the AISHE 2021-22 list. The article also calls it "second most" in one passage, so I use "top three". | [Siasat](https://www.siasat.com/no-of-colleges-in-each-district-in-india-know-where-hyderabad-stands-2965076) |
| **107 of Telangana's 175 engineering colleges (61.14%)** are in Hyderabad (45), Ranga Reddy (41) and Medchal-Malkajgiri (21); TGCHE data, 2024-25 | [Telangana Today, 10 Aug 2024](https://telanganatoday.com/61-pc-of-engineering-colleges-concentrated-only-in-these-three-telangana-districts) |
| AISHE estimates Telangana higher-education enrolment at **nearly 14 lakh** (2019-20 round). The author argues this undercounts. | [Telangana Today, opinion](https://telanganatoday.com/opinion-missing-numbers-in-higher-education) |
| IIT Hyderabad's **Elan & nVision 2023** reported 10,000+ participants (proof of appetite for large student fests) | [Youth Incorporated](https://youthincmag.com/curtain-falls-down-at-elan-and-%ce%b7vision-2023-a-quick-glimpse/amp) |
| Hyderabad Metro averaged **4.44 lakh riders a day in FY2024-25** (4.42 lakh in FY2023-24), per L&T Metro Rail's annual report | [Munsif Daily](https://munsifdaily.com/hyderabad-metro-hits-record-one-day-high-in) |

**Assumptions** (marked **A** on the slides):

| ID | Assumption | Value | Basis | Where to change it |
|---|---|---|---|---|
| A1 | Share of Telangana enrolment that is in the Hyderabad metro | ~50%, so **~7 lakh** students | 61% of engineering colleges are in the three districts, so 50% of all enrolment is conservative | README only (sizing context) |
| A2 | Audience pools: campus ≈40% of 7 L (~2.8 L), peer ≈15% (~1.05 L), intent ≈3% (~0.2 L), cold social ≈ everyone | order of magnitude | judgement | slide 1 |
| A3 | Response curve: identified people ∝ (budget ÷ 2025 budget)^α | α 0.5–0.8 per channel; stretch multiplies α by 0.85 | typical concave paid-media response; **not estimated from the data** (one data point per channel) | Plan 2026 page → advanced |
| A4 | Channel absorption caps and floors | caps 1.0×–2.6× of 2025 spend, floors 0.35×–0.9× | judgement about partner and ambassador capacity | `PLAN_DEFAULTS` in `src/engine.js` |
| A5 | Lever sizes (L2 +4pp / +8pp show-up, L3 recover 8% / 18%, L4 close 15% / 30% of the gap, L5 take-up 4% / 8%, walk-ins 140 / 175) | see slide 2 | partly anchored on observed 2025 behaviour (section 3.4), partly judgement | Plan 2026 sliders |
| A6 | Budgets: ₹300k base is the 2025 revised plan budget; ₹350k stretch is +28% on 2025 actual. Ops reserve ₹30k / ₹40k. | | the brief gives no 2026 budget | Plan 2026 sliders |
| A7 | Venue capacity ≥2,300 visitors a day is needed for the stretch; this is a to-do (confirm by T-60), not a known fact | | peak day 2,115 plus ~9% buffer | slide 1 |
| A8 | Confidence scores used in the RAC ranking: L1 80%, L2 60%, L3 60%, L5 40%, L4 50% | | judgement on evidence strength | slide 2 |
| A9 | Redeployment CPA in the backtest = 2× the other channels' blended 2025 CPA | ₹173 | deliberately conservative (diminishing returns) | slide 3 |

---

## 3. The model, step by step

### 3.1 Dataset rules applied (from the dataset Read-me)

- Each date means **end of day, Asia/Kolkata**. Timestamps are local-IST ISO strings, so a string comparison against `<date>T23:59:59` is the point-in-time filter. Nothing after the date appears in a snapshot (no look-ahead).
- Exact repeats of the same stable ID (import retries) are de-duplicated. The latest eligible status version defines a registration's status. A new status version is not a new person.
- Funnel stages count **distinct external people**. **Attendance = admitted AND verified AND external.** A person admitted twice counts once.
- Impressions, clicks, reach, sessions and form starts are **anonymous events, not people**. Summed reach is never treated as unique people.
- Spend is net posted INR (debits less credits, by posting date).
- Attribution is observational. The top-bar toggle switches between registration source and first-touch source; both are documented on the Method page.

Dedupe on this data removed 2 daily, 4 history and 20 check-in duplicate rows (shown on the Data page). The engine was checked against an independent pandas implementation: **780 assertions, 0 mismatches** (`node tools/test_engine.js`, ground truth in `data/ground_truth.json`).

### 3.2 2025 baseline (computed)

| Channel | Spend | Identified | Registered | Attended | Reg. rate | Show-up | ₹/registration | ₹/attendee |
|---|---|---|---|---|---|---|---|---|
| C01 Campus Ambassadors | 42,000 | 600 | 520 | 390 | 86.7% | 75.0% | 81 | 108 |
| C02 Paid Social | 93,000 | 960 | 680 | 340 | 70.8% | 50.0% | 137 | 274 |
| C03 Creator Partners | 59,000 | 490 | 350 | 175 | 71.4% | 50.0% | 169 | 337 |
| C04 College Partnerships | 31,000 | 500 | 450 | 385 | 90.0% | 85.6% | 69 | 81 |
| C05 Student Referrals | 19,000 | 410 | 350 | 275 | 85.4% | 78.6% | 54 | 69 |
| C06 Organic Search | 14,000 | 290 | 250 | 195 | 86.2% | 78.0% | 56 | 72 |
| C07 Community Groups | 16,000 | 250 | 200 | 165 | 80.0% | 82.5% | 80 | 97 |
| **Campaign total** | **274,000** | **3,500** | **2,800** | **1,925** | 80.0% | 68.8% | 97.9 | 142.3 |
| + walk-ins (no campaign) | | 125 | | 125 | | | | |
| **All verified visitors** | | 3,625 | | **2,050** | | | | **133.7** |

Key reads: Paid Social + Creators took **55.5%** of spend (₹152k) for **25.1%** of attendees (515 of 2,050), and about half their registrants never came. The 2025 peak day was 1,430 visitors (12 Apr); day 2 was 1,345.
Event-level conversions: impressions 1,029,015 → clicks 32,070 (CTR 3.1%) → sessions 24,645 (76.8%) → form starts 5,548 (22.5%). These are events, not people.

### 3.3 Funnel and conversions in the plan

`reach (events) → identified people → registered → attended`, plus bring-a-friend and walk-ins. In 2026 reach is held roughly flat: 2025 already identified only ≤1.5% of every audience pool, so reach is not the bottleneck; **yield, conversion and show-up are**.

### 3.4 The 2026 scenario model (`planRun` in `src/engine.js`)

For each channel *c*, with 2025 spend *S*, identified *I₀*, registration rate *r₀* and show rate *s₀*, and planned budget *B*:

```
identified      I = I₀ × (B / S)^(α_c × alphaMult)
registration    r = min(0.95, r₀ + [L3]·dReg + [L4 & c∈{C02,C03}]·fixGap·(r̄ − r₀))
show-up         s = min(0.92, s₀ + [L2]·dShow + [L4 & c∈{C02,C03}]·fixGap·(s̄ − s₀))
registered      R = I × r        attended A = R × s
lead recovery   rec = [L3]·I·(1 − r)·leadRecover      attended from them = rec × s × 0.85
bring-a-friend  [L5]·(2025 peak-day visitors)·friendTakeup
walk-ins        [L5]·walkIns  (else the 2025 count, 125)
total visitors  = Σ A + recovered attendees + friends + walk-ins
```

(r̄, s̄ are the 2025 portfolio averages. [Lk] is 1 if lever k is on.)

**Allocation (L1).** Greedy marginal allocation in ₹500 steps. Every channel starts at its floor; each step goes to the channel with the highest marginal attendees, subject to its cap. Allocation uses *only* the observed 2025 conversion (levers L2–L5 are excluded when allocating, which is conservative). With L1 off, spend scales pro-rata on the 2025 mix.

**Worked example, C04 College Partnerships, base case.** Budget 31,000 → 72,400, α = 0.6.
`I = 500 × (72,400 / 31,000)^0.6 = 831.8`. `r = 0.90 + 0.01 = 0.91`, so `R = 756.9`. `s = 0.8556 + 0.04 = 0.8956`, so `A = 677.9`. Lead recovery `rec = 831.8 × 0.09 × 0.08 = 6.0`, adding `6.0 × 0.8956 × 0.85 = 4.6` attendees. Total 682.4, as the model prints.

**Lever contributions (visitors; `planLevers`).** *Standalone* = that lever alone vs the do-nothing baseline. *Marginal* = total minus total-without-it. Standalone gains overlap (they act on the same people), so the plan uses the **joint** result:

| | Base standalone | Base marginal | Stretch standalone | Stretch marginal |
|---|---|---|---|---|
| Do-nothing baseline | 2,032 | | 2,185 | |
| L1 Re-allocate | +326 | +311 | +257 | +206 |
| L2 Reminders | +111 | +121 | +233 | +251 |
| L3 Lead recovery | +51 | +55 | +135 | +150 |
| L4 Paid/Creator quality | +39 | +17 | +87 | +42 |
| L5 Friends + walk-ins | +72 | +72 | +164 | +164 |
| Sum of standalone | 598 | | 876 | |
| Overlap | −10 | | −29 | |
| **Joint total** | **2,620** | | **3,032** | |

The do-nothing baseline uses the 2025 mix and rates at the 2026 channel budget (₹270k base, ₹310k stretch; the rest is the ops reserve).

**Anchors for the lever sizes (2025 data, observational, not causal):** show-up is 81.3% for people registered 0–14 days before the event vs 72.9% for 46+ days; 85.7% for people who asked an event question vs 76.3% for those who did not; email opens made no difference (77.2% vs 77.0%). At T-21, 914 identified people had not registered (302 had started the form, 119 had opted out, 795 reachable). The size of the effect of any new intervention is a judgement (A5) that the slide-3 tests are designed to measure.

### 3.5 Sensitivities (base case, `planRun`)

| Change | Visitors |
|---|---|
| Base | 2,620 |
| Show-up lever (dShow) off / +2pp | 2,499 / 2,681 |
| Elasticity α × 0.85 / × 1.15 | 2,540 / 2,714 |
| Budget −10% / +10% | 2,443 / 2,784 |
| Lead recovery 0% | 2,593 |
| Walk-ins 100 | 2,580 |
| No re-allocation (L1 off) | 2,309 |
| College Partnerships cap 1.6× instead of 2.6× | 2,605 |
| All levers half strength, budget −10% | **2,335** |

### 3.6 Capacity

- **Peak day:** 2025 day 1 was 1,430, i.e. 69.8% of the 2,050 verified visitors. At the same split the plan implies **1,828** (base, +28%) and **2,115** (stretch, +48%). Venue permit ≥2,300 a day is a pre-condition for the stretch (A7).
- **Channel absorption:** in the base case Referrals (×2.6) and Colleges (×2.3) sit at or near their caps. Partner recruitment, not cash, is the limit.
- **Messaging:** opt-outs must stay ≤6%, or reminders stop being usable.

---

## 4. Prioritisation framework

**Score:** RAC = standalone base-case visitors × confidence (A8). Ranking: (1) L1 re-allocation, RAC 260; (2) L2 show-up engine, 67; (3) L3 lead recovery, 31; (4) L5 bring-a-friend + walk-ins, 29; (5) L4 Paid/Creator quality fix, 19. Ties are broken by ₹ per extra visitor.

**Filters:** constraints (₹300k incl. ₹30k ops reserve split L2 10 + L3 6 + L5 8.5 + L4 3 + 2.5 spare; ≤2,300 visitors a day; caps 2.2–2.6×; opt-outs ≤6%); dependencies (#1 sets the mix #5 repairs; #3 feeds #2; #4 needs #2's consent list); risks (diminishing returns, observational attribution, message fatigue); overlap (netted in the joint model).

**Calls:** double down on #1 and #2 (73% of standalone gain, about ₹10k of new money); keep #3; pilot #4 and scale on signal; deprioritise #5. **Rejected:** more spend on Paid Social/Creators; a headliner "reach splash"; registration-count contests for ambassadors.

---

## 5. The Growth Center (the product)

Single self-contained page, vanilla JS, no dependencies, no network needed. State persists in the browser (localStorage plus IndexedDB for imported CSVs).

| Brief requirement | Where it lives |
|---|---|
| 1 Measure | **Command Center**: targets vs actuals with the 2025 step goals (launch plan 15 Jan, revised plan 15 Mar), funnel, KPIs, projected outcome. **Campaigns**: sortable table, share of spend, per-campaign drawer. |
| 2 Diagnose | **Funnel & Diagnosis**: stage drop-offs, leaks (identified-not-registered, form abandoners, opt-outs), channel quality, behaviour evidence (post-event). |
| 3 Decide | **Decisions**: weekly SCALE / CHANGE / STOP / MAINTAIN / WATCH matrix with no look-ahead, editable thresholds, reallocation simulator, what-if move, suggested tasks. **Plan 2026**: base/stretch model with sliders. |
| 4 Manage | **Actions**: kanban/list, owners, due dates, priorities, linked campaigns, full task CRUD. **Data & Edits**: add/edit/delete rows in any table, log spend, import CSV (replace or append, IST normalised), export, change log with undo, restore original. Every edit re-computes all analytics, rules and the chatbot. |
| 5 Copilot | Right-hand panel (see section 6). |

**Decision rules** (`GC.decide`, thresholds editable on the Decisions page): evidence gate (<100 identified or <₹8k spend → WATCH); cost per registration ≥1.6× portfolio → STOP; ≥2 quality flags with ratio ≥1.0× → STOP; ≥1 flag → CHANGE; ratio ≤0.9× → SCALE; otherwise MAINTAIN. Quality flags: cancel ≥8%, opt-out ≥6%, lag-adjusted registration rate <70%, show-up <60%.
The lag-adjusted registration rate only counts people identified at least 14 days earlier, so recent leads do not look like failures.

**Backtest (slide 3).** Run weekly with no look-ahead: Creators STOP on 22 Feb and 1 Mar (CPR ₹220 = 1.86× portfolio); Paid Social SCALE on 15 Feb, CHANGE to 8 Mar, STOP from 15 Mar. Acting on the second consecutive read, **₹50.8k (19% of spend)** still went into the two channels afterwards.

---

## 6. The AI copilot

**Design: the model never writes data and never invents numbers.** A deterministic router (`src/chat.js`) maps a question to one of 14 tools (`src/tools.js`) that run over the live dataset and rules: `get_metric`, `compare_campaigns`, `goal_progress`, `trend`, `diagnose`, `recommend`, `what_if`, `required_to_hit`, `behaviour`, `list_tasks`, `propose_tasks`, `lookup_person`, `data_quality`, `plan_scenario`. Every answer carries its definition, the as-of date, and an **evidence vs assumption** note.

- **Follow-ups** ("and for paid social?", "why is it flagged?") reuse remembered metric, campaign and date.
- **Changed data:** answers recompute from the current dataset (tested by logging spend, deleting a registration and importing new targets).
- **Calculations:** ratios, gaps, required run-rates, what-if moves.
- **Says "the data cannot answer"** for things the records do not hold (ticket revenue, pricing), and for attendance before the event opens (no check-ins exist yet).
- **Writes only through confirmed proposals:** "create tasks for the fixes" drafts tasks with owner and due date and shows *Confirm / Dismiss*. Nothing is created until Confirm; tasks that duplicate an open one are skipped.
- **Engines:** *Built-in* (default; deterministic, works offline). *Claude* (inside the Claude artifact viewer only; the model calls the same 14 tools). *Gemini* (optional, bring your own key, stored in your browser; **experimental and untested**, and it cannot run inside the artifact sandbox).

**One complete workflow** (date 22 Mar 2025, 21 days to the event). Real output from the built app:

1. *"Which campaigns should we scale, change or stop?"* → Ambassadors, Colleges, Referrals, Organic, Community: **SCALE**; Paid Social: **STOP** (cancel 9.1% ≥ 8%, opt-out 10.7% ≥ 6%); Creators: **STOP** (CPR ₹226 = 1.96× the ₹115 portfolio). Notes that ₹81,900 of budget remains.
2. *"Why is paid social flagged?"* (follow-up) → signal table vs portfolio, plus "why a channel performs differently is not in the data".
3. *"What if we move 20000 from creators to college partnerships?"* → net +37 registrations, +32 attendees, labelled as an assumption-based direction.
4. *"What was ticket revenue?"* → declined: "The data cannot answer that."
5. *"Create tasks for the fixes"* → 8 drafted tasks (freeze Paid Social and Creators, scale five channels with guard-rails, retarget 795 unregistered leads); **Confirm** puts them on the Actions board.
6. Log ₹10k extra spend on **Data & Edits**, ask *"What is our spend?"* → the answer, Command Center and Decisions all move; **Undo** restores them.

---

## 7. Setup

Nothing to install. Node 18+ is only needed to rebuild or test.

```bash
# Option A: just open it (works from file://, fully offline)
open index.html           # or dist/index.html

# Option B: tiny static server
node server.js            # http://localhost:8080

# Rebuild the single-file app from src/
node tools/build.js       # writes dist/index.html (dataset embedded)
node tools/build.js --artifact   # hosting variant: dist/artifact/index.html + dataset.json beside it

# Tests (the e2e ones need Playwright + Chrome)
node tools/test_engine.js     # 780 assertions vs independent pandas ground truth
node tools/flow.js            # UI + chat + data-edit + persistence flow
node tools/flow2.js           # imports, restore, delete/undo flow

# Slides: set NAME to put your name on slide 1
NAME="Your Name" node slides/build.js && node slides/render.js   # -> slides/Growth_Strategy_Slides.pdf
```

Optional (pandas): `python3 tools/build_dataset.py data data/dataset.json` regenerates the compact dataset from the CSVs; `python3 tools/ground_truth.py` (run from the repo root) recomputes `data/ground_truth.json` independently of the JS engine.

---

## 8. Tools used, and what was reused / modified / verified

- **Built with Claude (Anthropic) as an AI coding and analysis assistant:** the engine, UI, copilot, slides and this README were drafted with it, then tested as below. The author should review the numbers, assumptions and wording before submitting.
- **Code:** all hand-written vanilla JavaScript/CSS; **no third-party libraries**. Charts are inline SVG written for this app. Font: Inter (SIL OFL), used only in the PDF.
- **Test and build tooling:** Node 22, headless Google Chrome via Playwright (screenshots, e2e tests, PDF rendering), pandas (independent ground truth).
- **Reused:** the dataset and its Read-me rules, unchanged (original files are kept in `data/` and in `data/original/`). Nothing else copied from elsewhere.
- **Modified:** CSVs converted to a compact `dataset.json`; timestamps kept as IST strings; duplicates removed at load (not in the source files).
- **Verified:**
  - Engine vs independent pandas: 780 assertions, 0 mismatches, at multiple dates including point-in-time snapshots.
  - Final 2025 numbers match ground truth: 3,625 identified, 2,800 registered, 2,050 attended, ₹274,000 spend.
  - E2E (`flow.js`, `flow2.js`): chat goals; follow-up; decline; pre-event attendance gating; confirm and dismiss of proposals; edits flowing into dashboard and chat; undo; CSV import; restore original; persistence across reload; all 8 pages render with no console errors (light, dark, and 390 px mobile width).
  - Sourced facts re-checked against their pages (section 2).

---

## 9. Known limitations (read these)

1. **The 2026 numbers are a model, not a forecast.** Elasticities (A3), caps (A4), lever sizes (A5) and confidences (A8) are judgement. Each channel has a single 2025 data point, so α cannot be estimated. Slide 3's thresholds exist to learn these weeks before the event.
2. **Observational data.** Show-up differences by lead time or event questions are correlations, not proven effects; the A/B holdouts in slide 2 are how to prove them. Attribution is not causal.
3. **Hindsight in one default.** The Command Center's projection uses a 77% show-up of confirmed registrations, which equals the 2025 final value. That is a hindsight benchmark when browsing earlier dates in 2025. It is editable and labelled on the Method page.
4. **The dataset is synthetic placeholder data** for a fictional 2025 event, and has no city, ticket price or revenue, so those questions are declined rather than guessed.
5. **Audience pool sizes and venue capacity are assumptions** (A1, A2, A7). The AISHE enrolment figure is itself contested (see the Telangana Today opinion piece).
6. **The Gemini engine is untested**, and the Claude engine only runs inside the Claude artifact viewer. The built-in engine is the one verified end to end.
7. **No multi-user backend.** Data persists per browser (localStorage/IndexedDB); there is no shared server or authentication. Export/import CSV is the way to move data.
8. **The chatbot's router is deterministic.** Unfamiliar phrasing can fall to the "I can answer…" help message, which lists what it can do. It never guesses a number.

## 10. Folder map

```
README.md                      this file
Growth_Strategy_Slides.pdf     the 3 slides
index.html                     the app (self-contained, ~2 MB; same file as dist/index.html, at the root so GitHub Pages can serve it)
dist/index.html                build output of tools/build.js
server.js  package.json        optional static server and scripts
src/                           engine.js (data rules, metrics, decisions, plan model), tools.js (14 copilot tools),
                               chat.js (router), ui.js (charts), app.js (shell, state), pages1.js, pages2.js, style.css
data/                          dataset.json, original CSVs, ground_truth.json, original/Attendee_Dataset.xlsx
slides/                        build.js (HTML from engine numbers), render.js (PDF), numbers.js
tools/                         build.js, tests, dataset and ground-truth scripts, screenshot helper
```
