# Memory — Matan (Selution/DEB rep)

## Fixed cath-lab days per hospital (for weekly scheduling)

Use these when building Matan's weekly schedule (לוז). Israeli work week: Sunday–Thursday.

| Hospital / Dept | Doctor | Cath day |
|---|---|---|
| Hillel Yaffe Cardio | Dr. Majdi | Monday |
| Kaplan Cardio | Dr. Haberman | Tuesday |
| Ichilov Cardio | Dr. Arbel | Tuesday |
| Carmel Endo | Dr. Nujidat / Dr. Hashem | Sunday |
| Meir Endo | Dr. Michail | Sunday / Monday |
| Shaarei Zedek Cardio | Dr. Juabeh | Wednesday |
| Kaplan Cardio | Dr. Gal Sela | Monday / Thursday |

Known constraint: Dr. Haberman is at the Kupat Holim clinic on Mondays (not at Kaplan).

### Cath days still unknown — find out and add above
- Dr. Zisman-Keren — Carmel Cardio
- Dr. Sheinman — Hillel Yaffe Cardio
- Dr. Alexei — Angio, Assaf Harofeh (Shamir)
- Dr. Saar Minha — Assaf Harofeh (Shamir) Cardio
*(Dr. Gal Sela — answered 5.11.2026: Monday and Thursday. Moved to the table above.
**Monday collides with Majdi at Hillel Yaffe, so Thursday is the day to join him.**)*

## Upcoming commitments
- Budapest course (22.10.2026, Dr. Galili / Hadassah vascular, Cordis workshop): done. Summary given 25.10.
  Follow-ups from it: Dr. Galili runs an industry-independent Israeli multicentre infra-inguinal
  registry (REDCap, ~6 centres, ~600 procedures, target ~5,000) comparing drug technologies; find out
  which centres take part and whether Selution cases are captured. BTK: no positive DCB RCT yet
  (SELUTION BTK still running), so do not promote Selution below the knee as proven.
- Cyprus (Nicosia) Cordis Central Cluster Selution SLR distributor training, 10–13.11.2026.
  Presenters: Vladan Radisavljevic (welcome, pipeline, 2027 cluster strategy), Kristie Vuong
  (technology, DeNovo, TCT data), Solène Ramsamy (quizzes, marketing resources), Jiri Paska
  (KOL checklist). Prep given 10.11.
- **4.11.2026 — presentation at Shaarei Zedek Cardio.** Date finally fixed after 23.9 and 30.9 were both missed.
- Athens course: done. Dr. Majdi, Dr. Haberman and Dr. Zisman-Keren flew; all logistics closed.

## Notes
- Carmel Cardio: joining procedures in the cath lab is NOT possible (insurance/access issue, unresolvable) — follow cases from the control room only. Dr. Zisman-Keren himself is open to Matan joining him, so ask him his cath day and arrange it.
- **Division of responsibility with Sigal: Matan owns Selution only.** The general Cordis
  catalogue, MYNX / EXOSEAL, and stock gaps / replenishment at Hillel Yaffe are Sigal's. Matan
  reinforces them in conversation when it comes up; he does not drive them. Do not put them on
  his task list.

## Standing rule — where to push

**Matan authorised pushing directly to `main` (11.10.2026), and it is the default from now on.**
This repo is memory, not code: a new cloud session clones `main`, so anything left on a side
branch is invisible to the next session — which already happened once and silently restored a
six-week-old CLAUDE.md. Fetch and merge `origin/main` before editing so a parallel session's
update is not overwritten, then commit and push to `main`.

## Standing rule — Hagar Ilan's daily activity report

Matan receives a **daily activity report from Hagar Ilan** covering the whole Cordis
catalogue. Whenever he says one has arrived, run the `selution-daily-report` skill:
a per-centre review of **Selution only** — usage, orders and forecast.

**Selution is exactly two SKU families, verified against the 09-2026 expiry report:**
`SC14*` (`SLR PTCA 014`, coronary) and `SE18*` (`SLR PTA 018`, peripheral). Every other
prefix in the catalogue — POWERFLEXPRO, SABER, SMART CONTROL, GENESIS, SMART FLEX,
OUTBACK, ANGIOGUARD, PRECISE PRO, OPTEASE — is Sigal's and must be filtered out, not
mentioned. Generic test: the product description contains `SUSTAINED LIMUS RELEASE` / `SLR`.

Ask for the report file itself if he only says it arrived — never analyse from memory
or from an older report.

## Standing rule — missing sizes (חוסרים במידות)

**At every hospital visit, check two things, not one: expired stock (rule below) AND whether
a Selution size the department actually uses is missing from the shelf.** Matan made this a
fixed item himself on 26.10.2026; put it in every weekly schedule and every meeting prep.

Why it is a standing rule: on **19.10.2026 at Hillel Yaffe**, Dr. Majdi — our most loyal user
in the country — prepared an LCX lesion properly with NC and a cutting balloon, asked for a
**2.75 DEB, and there was no Selution 2.75 on the shelf, so the case went to a paclitaxel
Prevail.** Nothing was wrong with the preparation, the operator or the evidence. The size was
missing. A separate "complete the missing sizes" task had been opened on 24.8, handed to Sigal
on 11.10, and the case was lost eight days later.

How to split it:
- **Which sizes belong on that shelf is a Selution question, so it is Matan's.** The size
  standard is his to raise and to correct.
- **The replenishment itself follows the normal division** — at Hillel Yaffe that is Sigal's.
  Hand it over, but **verify it was actually done.** "Passed to Sigal" is not "handled"; the
  precedent above is exactly that failure.
- Report a gap with the case behind it ("a 2.75 was asked for on 19.10 and went to a
  competitor"), never as a general request. A gap with a lost case attached gets acted on.

## Standing rule — expired stock collection (פגי תוקף)
Matan gets a consignment-stock expiry report (xlsx, per-warehouse: מחסן / product / qty / lot / expiry date).
1. IMPORTANT: items can only be collected AFTER their expiry date has passed — never suggest collecting an item before it expires. "Collect at visit" applies only to items already expired as of the visit date.
2. Every time a weekly schedule is built, for each location Matan visits add a task: collect the items at that site that will already be expired by the visit date (list them specifically from the latest expiry report).
3. For sites holding already-expired stock with no upcoming visit, and for items about to expire where no visit is planned shortly after the expiry date — raise an alert so Matan can plan a visit after the expiry or arrange things differently.
4. Ask for a fresh expiry report if the last one is more than ~2 weeks old.

## Standing rule — rescuing SHORT-DATED stock by transfer to Ichilov (קצרי תוקף)

There is an agreement with Ichilov: short-dated stock from other hospitals is **moved to
Ichilov**, which uses it before expiry so it is not written off. Matan carries the items.
Ichilov's `D06` warehouse (`השאלות-איכילוב צנתורים`) is that consolidation destination.

**This arrangement is deliberate and it works for the business — do not frame it as a failure.**
Ichilov are the only site that genuinely makes the effort to consume short-dated units, and they
work with us continuously; the price on short-dated stock is also very low. So `D06` holding far
more short-dated and expired units than anywhere else is the arrangement operating as intended,
not local neglect.

🔴 **The ILS figures in the expiry report are standard value, not what short-dated stock actually
costs.** Any shekel total computed from the report for `D06` therefore **overstates the real loss
by a wide margin.** Never present Ichilov's shekel figures as a loss, and never use them to rank
Ichilov against other sites.

**This is a different action from collection, and the two must not be confused:**

| State of the item | Action | Why |
|---|---|---|
| Already expired | **Collect** (remove from shelf) | Dead stock; cannot be used. Rule above. |
| Expiring within ~1 month, Matan visiting that department | 🚩 **Flag it and tell him to take it** | Still usable; transfer to Ichilov so it is consumed instead of written off. |

So: never suggest *collecting* an item before it expires (the rule above still holds), but **do**
flag a short-dated item for *transfer* while it is still live. Raise the flag in every
hospital-meeting-prep and weekly schedule for the department being visited.

**Scope as currently understood:** `D06` holds only coronary `SC14*` / `SLR PTCA 014` balloons,
so transfers there are coronary Selution balloons out of cath-lab warehouses. Whether peripheral
`SLR PTA 018` balloons, SABER/POWERFLEX or stents are also transferable (and to where) is NOT
confirmed — ask Matan before flagging those.

**Check Ichilov's holdings before flagging a transfer.** A transfer only rescues the unit if
Ichilov does not already hold that size. Where it does — often the *same lot with the same expiry
date* — the transfer just moves the unit, and local consumption is the better route: ask the
department to put it at the front of the shelf for the next suitable case. This is especially
true for a high-consumption account (Kaplan, where Dr. Sela alone runs ~20 balloons a week):
don't ship stock out of a site that will use it. As of the 09-2026 report `D06` is saturated in
a few sizes (9x 3.25x25, 8x 3.25x15, 7x 3.25x30, 6x 3.00x25, 6x 3.25x10) — that is information
for a conversation about transfer efficiency, not a reason to withhold a transfer on its own.

### Expiry snapshot (from report `/matan kandero/פגי_תוקף_קונסיגנציה_2026-09.csv`, generated ~30.9.2026)
Source xlsx was uploaded to chat on 5.10.2026; a CSV copy was written to the private Dropbox
folder under the standard name so future runs find it. Covers expiries up to 31.3.2027.
Totals: 161 lines, 228 units. **Expired as of 5.10.2026: 34 lines, 50 units.**
Shekel totals below are standard value; for `D06` they overstate the real cost (see above).

Expired stock by site (units / ILS / oldest expiry):
- **איכילוב D06 (השאלות, לא קונסיגנציה)** — 25 units / oldest 25.7 — the largest pile, and
  expected to be: it is the transfer destination. The report's ~31,900 ILS is standard value and
  materially overstates the real cost here (see the transfer rule above) — do not quote it.
- סורוקה צנתורים — 5 / ~6,940 / 11.9
- כרמל ח.נ כלי דם — 2 / ~3,019 / **4.1.2026 (9 months)**
- לניאדו אנגיו — 2 / ~2,773 / 19.9
- רבקה זיו צנתורים — 2 / ~2,576 / 25.4
- נהריה צנתורים — 2 / ~2,466 / 8.8
- מאיר אנגיו — 2 / ~1,710 / 31.7
- לניאדו כלי דם — 1 / ~1,569 / **4.1.2026**
- הדסה ח.נ כלי דם — 1 / ~1,479 / 19.6
- העמק צנתורים — 1 / ~1,139 / 25.7
- הלל יפה ח.נ כלי דם — 3 / ~1,074 / 31.5
- העמק אנגיו — 1 / ~371 / 31.7
- כרמל צנתורים — 1 / ~351 / 31.8
- מאיר ח.נ כלי דם — 1 / ~346 / 30.9
- בלינסון כלי דם — 1 / ~269 / 30.9

Clean (nothing expired): **שערי צדק** (all 4 units collected 30.9 — verified against this report), קפלן צנתורים, הלל יפה צנתורים, בני ציון.

Data-quality flags in this report:
- **Negative quantity**: `D06` איכילוב, `SC14225030` lot `L93732`, exp 15.8, qty **-1**. A stock-count error — raise with logistics.
- **מאיר**: `STENT SMART CONTROL 7X40` lot `18356548` (exp 31.7) is still listed, and Matan
  checked (12.10): it was **used in a patient before it expired**, not collected. So it is not a
  loss at all — but the warehouse record was never updated, which is why it keeps appearing as
  expired shelf stock. It needs booking out with logistics. A unit still on an expiry report is
  not proof it is still on a shelf.
- **כרמל**: the 3 expired items that the 23.8 visit was supposed to collect are all still listed.
- **הלל יפה צנתורים**: `SC14200020` lot `L93991` (exp 11.10) was not in the cath lab when Matan
  looked on 12.10 — presumably used.

⚠️ **Both items checked physically so far turned out to have left the shelf, not to be sitting
there expired** (the Meir stent and this one), in each case because the consumption was never
booked out. So the expired-unit count in this report may be materially inflated. Before chasing
an old expired item, have the warehouse or head nurse confirm it is physically there — and raise
with logistics how consumption gets recorded at all.

## Archive — cloud sessions (migrated 15.12.2026)
Summaries of the old cloud-environment sessions, by client and topic, live in `sessions-archive/`
(start at `sessions-archive/README.md`). They are history only — **this file and `state.md` stay the
source of truth.** Coverage is partial (final answers per turn, not full transcripts); the README says what was not read.
