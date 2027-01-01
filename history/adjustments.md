# Decisions — Hybrid v11

## 2026-10-24 — adoption

429. Adopt `hybrid-2026-10-26-v11` for October 26. Archive prior records verbatim under `archive/pre-hybrid-2026-10-24/` (SHA-256 manifest); retain [baseline](../state/baseline.md). Initialize stage A, 33 independent uninitialized lift slots, Tuesday 3×4 min at 6:50/mi and Friday 3×6 min at 7:25/mi, no progression credit or completed new-block exposure. Keep M6/T7/L1 omitted pending ab review; stage-A effective sets Mon/Wed/Thu/Sat/Sun = 9/7/10/6/9 (41). Current Achilles status and post-race recovery remain unknown; confirm readiness before prescribing the first hard run. Correct the old October 12 Achilles label: #416 inferred clean by default, not an explicit recovery report. Baseline 5K report is logged once under its stable result ID. October 25 remains rest. Split and condense the approved prescription without changing its progression rules; all future decisions cite current module + dated actuals.

430. Athlete instruction, 2026-10-24: carry over previous working weights for the same lifts. This supersedes #429’s all-uninitialized loading policy. Carry 160 lb incline baselines to M1a/M1b/T1; 35 lb laterals to M3/WE1/T3, 40 lb to S1; pulldown 170 to M5; chest-supported row 80 to M7; unilateral preacher 75 to WE2; bilateral rope pushdown 50 to T5. Sources/dates/actuals are in `state/lifting.json` and the archived tracker. Slots remain independent, marked `carried_unvalidated`; no new-block actuals, anchors, exposure counts or qualification credit are created. Apply the new stage/reps/RIR before issuing the effective workout: incline 160×3 RIR 1 on October 13 and a taper single on October 21 do not establish 160 for the new targets. Derive M1b from the effective top-set load and select T1 independently. Rear-delt 145 remains a conditional reference because the reverse-pec-deck equipment match is unconfirmed. New calves/abs and other unmatched movements remain uninitialized; injury, readiness and stage gates are unchanged.

## 2026-10-24 — requested Monday preview

431. Generate and publish the requested **2026-10-26, Hybrid v11 W1 Monday Upper A** preview from stage A. This is prescribed work, not a completed session. Keep the live block scheduled/Pre-block, all actuals and progression unchanged. Apply the unresolved M6 omission: 11 baseline sets minus 2 crunch sets = **9**. Numeric loads below are starting estimates, adjusted to about 3 RIR; new exercises require first-exposure load selection. Rules: `program/monday.md`, `program/ramp-and-return.md` and `program/lift-progression.md`; sources: `state/lifting.json` carry-over records.

| Slot | Exercise | Sets × reps | Planned load | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline BB — top set | 1×4–6 | 145 lb | 3 | 3 min |
| M1b | Incline BB — back-off | 1×6–8 | 135 lb | 3 | 3 min |
| M2 | Incline DB curl | 1×8–12 | Calibrate | 3 | 2 min |
| M3 | DB lateral raise | 2×12–20 | 35 lb | 3 | 2 min |
| M4 | Overhead cable triceps extension | 2×10–15 | Calibrate | 3 | 2 min |
| M5 | Lat pulldown | 1×8–12 | 165 lb | 3 | 3 min |
| M7 | Chest-supported row | 1×8–12 | 80 lb | 3 | 3 min |

Adaptation review: October 13 incline 160×3 at RIR 1 estimates about 181 lb e1RM; 145 is a provisional 4–6-rep load at RIR 3, with 135 back-off 6.9% lighter. October 17 pulldown first set 170×8 at RIR 2 supports reducing to 165 for the extra reserve; use the next lower available setting if 165 is unavailable. Retain lateral 35 (October 13, 3×12 at RIR 3) and row 80 (October 17 first set 10 at RIR 2), stopping within the ranges at RIR 3; roughly 9 row reps is an estimate, not an actual. New incline curl/overhead extension loads stay unknown. Keep all old equipment/load conventions. Ab omission persists; actual response and current recovery remain unverified. W1 week cache is explicitly a preview with all days upcoming; future run listings are conditional plans, not clearance of the pending first-hard-run readiness gate.

## 2026-10-24 — bodyweight ab work restored

432. Athlete reports the ab strain is recovering and explicitly requests ab work without weight. Replace #431’s ab omission in the unperformed Monday preview with **M6: bodyweight decline crunch, 2×10–15, RIR 3, rest 2 min**, positioned between pulldown and chest-supported row. The other seven rows from #431 are unchanged: Monday is now **11 working sets**. Apply the same temporary bodyweight substitute to T7/L1 while recovering; stage-A Mon/Wed/Thu/Sat/Sun totals become **11/7/12/6/11 = 47**. Keep normal program cable/hanging exercise identities intact; effective substitutions, 2-set ceiling, minimum 3 RIR and no-added-load constraint live in `state/recovery.json`. Reduced-work rules may reduce further. This is a symptom-informed prescription update, not full injury clearance or a completed workout. Follow-up response remains pending; no added load, extra sets or harder baseline ab movement until reviewed. Do not transfer substitute performance into baseline exercise progression. Rebuild both preview caches and publish under the existing dashboard authorization.

## 2026-10-25 — start on Sunday

433. Athlete requests starting today, reports all recovery metrics good, and explicitly confirms Sunday should be the first leg day. Activate the existing block on October 25 and generate **Sunday Legs, bodyweight abs and calves**, stage A. This supersedes the old October 25 rest instruction. Preserve the stable block/program IDs and the October 26 calendar anchor: Monday remains Upper A, W1 is October 26–November 1, and later assessment/single/end dates do not shift. Today is a separate opening exposure, not completion of the November 1 leg session and not a completed manageable week. No stage, actuals, qualification or progression counts advance merely from activation. General recovery gate satisfied; bodyweight ab substitution and Achilles history retained.

| Slot | Exercise | Sets × reps | Planned load | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | 2×10–15 | BW | 3 | 2 min |
| L2 | Leg-press calf raise | 2×10–15 | Calibrate | 3 | 2 min |
| L3 | Hack squat | 2×6–10 | Calibrate | 3 | 3 min |
| L4 | Seated leg curl | 2×8–12 | Calibrate | 3 | 2 min |
| L5 | Leg extension | 2×10–15 | Calibrate | 3 | 2 min |
| L6 | 45-degree back extension | 1×8–12 | Calibrate | 3 | 2 min |

Total: **11 working sets**. All five other leg/calf slots are new setups with no supported starting weights; calibrate within the prescribed range at RIR 3, preserving actuals as unknown until reported. Do not transfer the old seated-calf stack. L1 uses the documented bodyweight decline-crunch override. No cardio today. The weekday schedule permits Monday Upper A and Tuesday intervals; actual leg/calf recovery can modify subsequent work. Publish today’s cache with a clearly dated seven-day forward window October 25–31. Monday’s complete unperformed prescription remains recorded in #431/#432; do not mark it completed or move it to today.

## 2026-10-25 — opening session logged

434. Record the athlete’s completed **Hybrid v11 Opening Sunday** against #433: L1 BW×15/15 at RIR 4/3; L2 365×10/10 at 3/3; L3 95×6/6 at 3/3; L4 85×8/8 at 3/3; L5 100×12/15 at 3/3; L6 25×12 at 3. All **11 sets** meet prescribed rep ranges and reserve targets. Detailed actuals and original prescription are in `history/lifting-log.md`.

Apply `program/ramp-and-return.md` (stage A–C: keep appropriate loads stable) and `program/lift-progression.md` (ramp earns no progression/plateau credit): initialize L2–L6 from Calibrate → **365/95/85/100/25 lb**, then hold. L6 reaching 12 does not earn an increase; L5 did not reach 15 on both sets, independently of the ramp exclusion. Record raw exposure counts only; ordinary qualification/comparison/anchor state remains empty. Use the same equipment and reported load notation; unspecified setup details stay unknown. WE5 and other slots receive no actuals or credit from this session.

Store L1’s decline-crunch actual separately from the uninitialized hanging-leg-raise baseline. Hold **BW, maximum 2×10–15, minimum RIR 3**, with the October 24 restrictions intact. `program/adjustments.md#missing-evidence`: completed performance is not symptom clearance. Lower-ab/Achilles response was not reported, follow-up requested once, next-day recovery pending. Hold dependent restoration/clearance; do not invent pain-free tolerance, adverse symptoms or a manageable week.

Mark October 25 opening completed; remain at A with no tolerated/manageable week established. Monday Upper A and W1 October 26–November 1 remain unchanged. Preserve #433’s actual prescription in today’s dashboard, add the exact reported results, show Sunday done and update the working-load list. Do not advance the dashboard to tomorrow or mark any future session complete.

435. Follow-up to #434, same date: asked how lower abs/Achilles felt during and after the opening session; athlete answers **“Both felt fine.”** Record both local responses as tolerated during/after this exposure, superseding the corresponding pending response fields. Continue the current permitted bodyweight ab dose and established L2 calf load, subject to later recovery. Keep the bodyweight-only instruction, 2-set ceiling and minimum 3 RIR; this report does not authorize weighted abs or baseline hanging/cable work. Retain Achilles history with the explicit current symptom-free exposure. Next-day recovery remains unknown, and no full manageable week, stage advancement or progression credit is established. Rule: `program/adjustments.md` (reported evidence and separate restoration review), `program/ramp-and-return.md` (manageable week).

## 2026-10-26 — Monday Upper A

436. Athlete reports **“Recovery metrics look good.”** Record next-day general recovery as good after the completed opening leg session; no numeric or new site-specific symptom report supplied. Keep October 25’s explicit tolerated ab/Achilles exposure and all active ab limits. Move the calendar to **W1 October 26–November 1**, with Stage A unchanged: one opening session does not establish a manageable week. Generate today’s **Monday Upper A**, not completed, prescription ID `hybrid-2026-10-26-mon-upper-a-436`.

| Slot | Effective exercise | Sets × reps | Planned load | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 1×4–6 | 145 lb | 3 | 3 min |
| M1b | Incline barbell bench — back-off | 1×6–8 | 135 lb | 3 | 3 min |
| M2 | Incline DB curl | 1×8–12 | Calibrate | 3 | 2 min |
| M3 | DB lateral raise | 2×12–20 | 35 lb | 3 | 2 min |
| M4 | Overhead cable triceps extension | 2×10–15 | Calibrate | 3 | 2 min |
| M5 | Lat pulldown | 1×8–12 | 165 lb | 3 | 3 min |
| M6 | Decline crunch — bodyweight | 2×10–15 | BW | 3 | 2 min |
| M7 | Chest-supported row | 1×8–12 | 80 lb | 3 | 3 min |

**11 working sets; no cardio.** Retain the effective Monday loads from #431/#432 after reconciling Sunday’s actuals and today’s recovery. Source/rule review: `program/monday.md`, `program/ramp-and-return.md`, `program/lift-progression.md` and dated carry-over sources in `state/lifting.json`. October 13 incline 160×3 at RIR 1 estimates 181.3 lb e1RM: provisionally choose 145 for 4–6 at RIR 3 and 135 for 6–8, a 6.9% back-off. October 17 pulldown 170×8 at RIR 2 supports 165 for extra reserve; use the next lower setting if 165 is unavailable. Retain lateral 35 (October 13, 3×12 at RIR 3) and row 80 (October 17 first set 10 at RIR 2), stopping at RIR 3; approximately 9 row reps is an estimate, not a recorded actual. M2/M4 need independent calibration. Preserve existing apparatus and load conventions.

October 25 bodyweight decline crunch 15/15 at RIR 4/3 felt fine during/after; good general recovery today supports repeating the permitted dose in M6. Keep BW, two-set ceiling and minimum 3 RIR; no transfer of Sunday actuals or progression credit into M6, no weighted/baseline ab restoration. All numeric carry-over prescriptions remain provisional until performed; no new actuals, qualification, anchors or stage advancement created.

Publish current-day caches with Monday marked today and six upcoming W1 days, including a separate November 1 leg session. Preserve the October 25 actuals/opening completion and established lower-body loads. Future work remains subject to its current recovery review.

## 2026-10-26 — Monday actuals logged

437. Record all **11 sets** against #436: M1a 145×6 RIR 3; M1b 135×8 RIR 3; M2 20×12 RIR 3; M3 35×15/12 RIR 3/3; M4 35×10/10 RIR 3/3; M5 165×8 RIR 2; M6 BW×15/15 RIR 3/3; M7 70×12 RIR 3 with note “I misplaced this”. Detailed original prescription and actuals are in `history/lifting-log.md`. All rep ranges met; 10 of 11 sets met the intended RIR 3.

Apply `program/ramp-and-return.md` and `program/lift-progression.md`: M1a/M1b carried 160 baselines → established **145/135**, M2 uninitialized → **20**, M3 carried 35 → established **35**, M4 uninitialized → **35**. Hold these appropriate loads; ceiling reps do not earn ramp progression credit. Raw exposure counts increment once; qualification/comparable/anchor state stays empty. No actuals or credits transfer to Thursday, Wednesday or Saturday slots.

M5 carried 170 → performed **165**, but 8 reps at RIR 2 reached the floor with one fewer rep in reserve than prescribed. Save actual 165 separately from the next calibration proposal: **160 lb if available, otherwise next lower setting**, to meet 8–12 at RIR 3. Re-evaluate if the target changes. Do not count the proposed load as performed or classify one calibration mismatch as decline/fatigue.

M7 carried/prescribed 80 → reported **70×12 RIR 3**. Preserve 70 as reported with clarification pending; do not infer an entry error, changed order or mid-session load reduction from “I misplaced this”. Ask once and hold final next-prescription judgment pending the answer. M6 stores separate temporary BW actuals; cable baseline remains uninitialized, with two-set/minimum-3-RIR/no-added-load limits intact. Monday ab response and next-day recovery remain pending; ask once for during/after ab symptoms.

Mark Monday completed, keep Stage A, and preserve Sunday’s actuals/completion. No completed manageable week or progression award. Dashboard stays October 26, shows exact actuals alongside the unchanged #436 prescription, Monday done and six days upcoming.

438. Resolve #437’s follow-ups: athlete clarifies **“I misloaded it. I loaded it as 70 by mistake and then Left the gym”** and reports lower abs **“Felt fine”** during/after Monday crunches. Keep M7 actual **70×12 at RIR 3**, preserve original prescribed 80, and clear the pending clarification. No extra set was reported or prescribed to compensate. `program/ramp-and-return.md`: keep an appropriate load stable during A–C, so hold demonstrated 70 at the next comparable ramp target; re-evaluate stage/recovery when generating it. The loading error alone does not require restoring 80, establish decline or earn progression.

Update M6/current ab response to tolerated, retaining bodyweight-only, maximum two sets, minimum 3 RIR and the separate cable-crunch baseline. Next-day recovery remains pending. All actual set values, counts, original prescriptions, stage, pulldown correction and other slot progression remain unchanged. Refresh the dashboard to show both answers without stale pending-clarification/local-response labels.

## 2026-10-27 — first Tuesday intervals

439. Athlete asks for today’s workout and reports **“I’m over-recovered.”** Record good general next-day recovery after Monday and readiness for today; retain local restriction/clearance state. Generate **W1 Tuesday intervals**, prescription ID `hybrid-2026-10-26-tue-intervals-439`:

- 10 minutes easy running, conversational (guide 8:30–9:30/mi or slower). Up to 5 extra warmup minutes if needed; the Watch file encodes the planned 10.
- **3×4 minutes at 6:50/mi**, with **3 minutes easy jog/walk between reps only**: exactly two recoveries.
- Final-rep **RPE ≤8/10**; slow an unsuitable target rather than exceed the cap.
- **10 minutes easy jog/walk cooldown**. Planned total **38 minutes**, including **12 minutes of work** and **6 minutes of recovery**. No lifting or added running.

Apply `program/endurance.md`, `program/run-progression.md` and `program/run-return.md`: the reported 21:30 5K initializes 410 s/mi; W1’s starting dose and ceiling are 3×4. Strong readiness supports the full initial dose, but there is no completed Tuesday exposure/hit/comfortable pair and W1/W2 allow no faster target. No speed, work-minute, lifting-stage or progression-credit increase. The first run remains prescribed, not performed; adaptation validation awaits rep-average paces, final-rep RPE, total distance and next-day recovery. Prior ab/Achilles tolerance is dated evidence, not new local clearance.

Complete-week mileage audit includes Friday’s unchanged 3×6 at 7:25/mi with two 2-minute recoveries. Both runs with 10-minute warmups and cooldowns, easy running at 8:30/mi and work at exact target total **10.06541679428691 miles** as a planned upper estimate. Conservatively allowing both 5-minute warmup extensions and fast tolerance edges (Tuesday 6:45, Friday 7:20) gives **11.291146761734996 miles**, unrounded <15. Walking/slower easy running reduces running distance. No mileage cut.

Write `runs/2026-10-27.txt` and `.workout`: warmup 10, twice (work 4 + recovery 3), final work 4, cooldown 10; work-only current-pace alerts 6:45–6:55/mi. Decode-check the export against the brief. Preserve actual logs, all lift/run counters and Monday done; Tuesday today and future days upcoming. Publish both caches and the Watch download.

## 2026-10-27 — Tuesday interval actuals

440. Log the screenshots against #439: 10-min warmup, **3×4 min at 6:56 / 6:41 / 6:28 per mile**, exactly two 3-min recoveries, 10-min cooldown, 6 seconds open. Athlete confirms **4.27 miles, final-rep RPE 9, Vomero Plus**. Local date remains Tuesday October 27 despite UTC rollover; do not advance the calendar from logging. Full displayed segments and source caveats are retained in `history/cardio-log.md`; original prescription/Watch files remain unchanged.

`program/run-progression.md#classification`: all 12 work minutes were completed, but pace offsets are +6/−9/−22 s/mi and effort exceeded cap 8. **Pending next-day recovery**; if normal and comparable, eligible miss, not a hit/comfortable hit. The fast-rep no-count exclusion requires acceptable effort and does not apply at reported RPE 9; poor recovery/measurement/setup exclusions still take precedence. Keep counters zero and last successful normal null until review. `program/run-return.md` governs any subsequent poor-recovery report; no new fatigue/injury flag inferred now.

Hold normal Tuesday **3×4 at 6:50/mi** provisionally. The 6:28 closer at RPE 9 does not establish the intended 6:50 target as unsuitable. At the next prescription, review recovery and aim for even target pacing; slow/reduce if the intended pace or dose is actually unsuitable. No faster pace, extra rep, comfortable credit or stage advancement. Friday’s independent target/counters stay unchanged. Pre-run freshness does not establish post-run or next-day tolerance.

Restore only the small relevant shoe handoff: archived #422 baseline **340 miles, range 335–345 through October 16**, plus logged October 19 **3.76**, October 20 **3.52**, and today's confirmed **4.27** gives **351.55 miles (346.55–356.55 baseline range)**. Preserve legacy attribution/estimate caveats. The 21:30 5K's event date/shoe and extra race running remain unconfirmed and excluded; no double counting or planned miles. `state/shoes.json` keys additions by session ID.

Dashboard: Tuesday done with exact results before original prescription; Monday stays done and Wednesday onward upcoming. Complete-week running upper estimate becomes **10.136310160427808 miles** (Tuesday actual 4.27 + Friday's full maximum warmup/cooldown, recoveries and fast work tolerance), below 15. This includes all reported Tuesday distance conservatively; Friday remains unperformed.

## 2026-10-27 — final-effort correction

441. Athlete corrects Tuesday final-rep effort **9 → 8/10**, saying they could have completed **two more reps at 6:50/mi**. Update current actual effort and retain the exact report as perceived capacity, not performed work. Supersede #440’s effort-cap breach and conditional eligible-miss interpretation. Preserve all actual paces/durations/distance, original prescription, shoe accounting, completion and calendar.

Apply `program/run-progression.md#classification`: corrected effort meets cap 8; reps 2–3 are >5 s/mi faster than target at acceptable effort, so **no-count** applies before the first rep’s slight slow miss. Final classification stays **pending next-day recovery**, with no-count as the candidate. No hit/miss increment, comfortable tag, last-successful-normal record, or progression award. The hypothetical extra reps do not meet the separate Tuesday comfortable threshold of final RPE ≤6 or establish additional completed minutes.

Hold **3×4 at 6:50/mi** pending recovery; the corrected effort alone does not call for slowing. W1/W2 pace/volume limits and existing injury restrictions remain. Remove stale over-cap/RPE-9 conclusions from active state and dashboard; retain prior reports in append-only history with this explicit correction. No additional shoe mileage.

## 2026-10-28 — recovery review and Wednesday delts/arms A

442. Athlete reports **“Great recovery today. Let’s go. Update dash w today’s workout.”** Date is Wednesday October 28 in America/New_York. Record good next-day general recovery after October 27 intervals and current readiness; preserve unreported local symptoms and all bodyweight-only ab restrictions. Apply `program/run-progression.md#classification`: corrected final RPE 8 is within cap, but reps 2–3 were >5 s/mi fast, so finalize **pending → no-count** before considering the first rep’s slight slow miss. Hold Tuesday **3×4 at 6:50/mi**, zero hit/miss/comfortable credit, last successful normal null; no pace reduction, added mileage or extra completed reps. Friday remains independent and unchanged.

Generate **W1 Wednesday, Stage A — Delts/arms A + bike**, prescription ID `hybrid-2026-10-26-wed-delts-arms-a-442`:

| Slot | Exercise | Sets × reps | Planned load | RIR | Rest |
|---|---|---|---|---|---|
| WE1 | DB lateral raise | 2×12–20 | 35 lb | 3 | 2 min |
| WE2 | Unilateral machine preacher curl | 1×8–12 per arm | 75 lb | 3 | 2 min |
| WE3 | Reverse pec deck | 1×12–20 | Calibrate | 3 | 2 min |
| WE4 | Rope cable hammer curl | 1×10–15 | Calibrate | 3 | 2 min |
| WE5 | Leg-press calf raise | 2×10–15 | 365 lb on Sunday's setup | 3 | 2 min |

**7 working sets**, counting the unilateral preacher set once. Use the weaker arm’s load/reps for both arms. **After lifting: 20 minutes easy cycling at RPE 3/10 (2–4 acceptable), full-sentence conversation.** No outdoor run or Watch export today. No ab slot is scheduled Wednesday; the existing BW-only overrides remain for M6/T7/L1.

Load review under `program/wednesday.md`, `program/lift-progression.md` and `program/ramp-and-return.md`: WE1 inherits 35 from October 13 (3×12 at RIR 3) / October 21 (12 at RIR 5); WE2 inherits the same unilateral machine setting 75 from October 21 (10 at RIR 3). These support today's reps/effort. WE3 and WE4 have no confirmed matching load/setup and require calibration to their ranges at RIR 3; do not import an unconfirmed old rear-delt machine or another curl variant.

WE5 is a first Wednesday exposure: use Sunday's **L2 October 25, 365×10/10 at RIR 3/3**, with Achilles fine during/after, as a provisional same-lift load reference only. Use the same setup and load notation; recalibrate if setup differs or the target cannot be met. Keep WE5's actual load/history/counts uninitialized until reported; no transfer of L2 actuals, anchors or qualification. Today's general recovery is good, but it is not a new site-specific Achilles assessment.

Stage A remains unchanged: a completed manageable week is not yet established, and ramp work earns no ordinary progression credit. Bike 20 minutes is the W1 starting dose/ceiling under `program/endurance.md`; no previous completed Wednesday bike dose is fabricated. Maintain all 33 independent lift slots, existing actuals and local limits. Today's prescription is **not completed**.

Publish both caches for October 28 from the same snapshot: Monday/Tuesday done, Wednesday today, Thursday–Sunday upcoming. Running mileage stays **4.27 actual + Friday planned upper bound = 10.136310160427808 miles**, unrounded <15; cycling adds no running/shoe miles. Original Tuesday prescription/Watch files and append-only actuals remain intact.

## 2026-10-28 — Wednesday lifting and bike actuals

443. Log the athlete’s Wednesday session against #442: **WE1 35×15/12 RIR 3/3; WE2 unilateral machine preacher 75×8 RIR 3; WE3 reverse pec deck n/r; WE4 rope cable hammer 50×11 RIR 3; WE5 leg-press calf 365×11/11 RIR 3/3**. Six sets are confirmed and meet their rep/RIR targets. WE3 remains unresolved rather than presumed skipped/completed; clarification requested once. Keep its actual load and exposure unknown and preserve the original seven-set prescription.

Under `program/ramp-and-return.md` and `program/lift-progression.md`, WE1/WE2 carried baselines → established **35/75**, WE4 uninitialized → **50**, WE5 provisional 365 → established **365 lb**. Hold these appropriate loads during the ramp. Increment only those slots’ raw exposure counts; leave qualification/anchors/comparable sessions empty, no cross-slot actual/credit transfer. WE3 stays uninitialized. No completed manageable week or stage advancement is established.

Bike screenshot/text: **20:05 (1,205 s), average 130 W, displayed effort 4 — Moderate, average HR 143 bpm**. Effort's manual-versus-estimated source is unknown; do not derive RPE from heart rate. Displayed effort is within the prescribed 2–4 range. Under `program/endurance.md#cycling`, record completion while keeping later lifting/running tolerance and last-tolerated-duration validation pending; retain the **20-minute** planned dose, no watt/HR target or increase. No cycling distance, running/shoe mileage or sauna actual invented.

Current Achilles response and next-day recovery were not reported; follow-up requested. Replace stale current-exposure clearance with pending response for the new calf/bike exposure, retaining October 25's explicitly tolerated report. Morning good recovery is pre-session evidence; preserve all ab restrictions and existing run classifications. Athlete-local date is still October 28. Publish Wednesday as logged, with six reported sets and WE3 visibly unresolved, bike actuals before the unchanged original prescription, Monday/Tuesday done and Thursday–Sunday upcoming.

## 2026-10-28 — reverse pec deck clarification

444. Resolve #443’s missing WE3 result from **“12 reps were done”** and **“145lb rir 3”**: reverse pec deck **145 lb ×12 at RIR 3**. The session now has **7 confirmed working sets**, all within prescribed ranges at RIR 3. WE3 uninitialized → established **145 lb**, one raw exposure; hold under `program/ramp-and-return.md` and `program/lift-progression.md`. No ordinary qualification, anchor, progression or credit transfer to Saturday. Preserve the original Calibrate prescription and every other actual.

The athlete’s answer **“Should be fine”** to the combined Achilles/recovery question is tentative, with no explicit observed during/after symptoms; local time remains the same evening. Store the exact answer under current recovery, keep observed Achilles tolerance/next-day recovery and bike-duration validation pending, and retain existing restrictions. `program/adjustments.md#missing-evidence`: no assumed clearance or adverse recovery, no repeated symptom question. Update both caches with the complete lift results and resolved WE3 status; no calendar, stage, bike actual, run target or shoe mileage change.

## 2026-10-28 — Thursday October 29 preview

445. Athlete requests **“Just generate tomorrow’s workout. Recovery is fine.”** Current local date is Wednesday October 28; accept the explicit current general recovery report and publish **Thursday October 29, W1 Upper B — preview**, ID `hybrid-2026-10-26-thu-upper-b-445`. Keep live calendar `as_of` October 28, Stage A, prior actuals and all progression unchanged. The report is current same-evening recovery, not an invented next-day observation. No additional question or clearance blocks this preview.

| Slot | Effective exercise | Sets × reps | Planned load | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench | 2×6–8 | 135 lb | 3 | 3 min |
| T2 | Cable curl | 1×10–15 | Calibrate | 3 | 2 min |
| T3 | DB lateral raise | 2×12–20 | 35 lb | 3 | 2 min |
| T4 | Pull-up | 1×6–12 | Calibrate BW/assistance | 3 | 3 min |
| T5 | Cable pushdown | 2×10–15 | 50 lb | 3 | 2 min |
| T6 | Seated cable row | 1×8–12 | Calibrate | 3 | 3 min |
| T7 | Decline crunch — bodyweight | 2×10–15 | BW | 3 | 2 min |
| T8 | Straight-arm cable pulldown | 1×10–15 | Calibrate | 3 | 2 min |

**12 working sets; no cardio.** Pull-ups use bodyweight or sufficient assistance for 6–12 reps at RIR 3, no added weight. All new/unmatched loads are calibrated to the prescribed reps/reserve. Use the same known apparatus/load conventions.

Source/rule review: `program/thursday.md`, `program/ramp-and-return.md`, `program/lift-progression.md`, and recovery’s T7 override. **T1** inherited 160 lb is not a demonstrated 6–8-rep load: Monday October 26's 145×6 at RIR 3 followed by 135×8 at RIR 3 supports selecting **135 lb for two 6–8 sets**. This is a first Thursday load estimate, not an automatic linked increase or Monday actual/credit transfer. **T3** keeps 35 lb, supported by October 13's 3×12 at RIR 3 and October 26/28's 15/12 at RIR 3/3. **T5** keeps the same bilateral rope station's 50 lb from October 21, 12 reps at RIR 4; calibrate the second set to the current range/reserve. **T2/T4/T6/T8** have no matching established loads; do not copy hammer-curl, chest-supported-row or lat-pulldown settings into different exercises.

**T7** repeats permitted BW decline crunch 2×10–15, minimum RIR 3 and no added load. Monday's BW15/15 at RIR 3/3 felt fine; T7 remains a distinct first exposure, with cable-crunch baseline/progression untouched. Current good recovery supports full Stage A, without establishing a completed manageable week or earning progression.

Both caches use the actual generation timestamp and visible future-preview labels. Monday–Wednesday remain done; Thursday–Sunday upcoming. Preserve all 33 lift records, run/bike actuals, progression counters, Watch files and shoe mileage. Running upper estimate remains 10.136310160427808 miles including Tuesday actual plus Friday plan; Thursday adds none. The full original Wednesday prescription/actuals remain in the durable ledgers.

## 2026-10-29 — Thursday Upper B actuals

446. Log Thursday against #445: **T1 135×8/6 RIR 3/3; T2 42.5×12 RIR 3; T3 35×15/12 RIR 3/3; T4 0×12 RIR 3; T5 50×12/11 RIR 3/3; T6 120×8 RIR 3; T8 50×10 RIR 3**. Interpret pull-up zero as **BW, 0 lb added**, preserving reported notation and unknown body mass. Ten non-ab sets meet every prescribed rep/RIR target.

`program/ramp-and-return.md` and `program/lift-progression.md`: T1 carried160 → established135; T2 uninitialized →42.5; T3 carried35 →established35; T4 uninitialized →BW/0added; T5 carried50 →established50; T6 uninitialized →120; T8 uninitialized →50. Hold these appropriate loads. Only these seven slots receive raw exposure counts; no ordinary qualification/anchors/plateau credit or transfer to other weekdays. No added pull-up weight from the ceiling set, incline increase from 8/6, or load reduction from correctly performed rep-floor sets.

Athlete explicitly skipped T7’s **two BW decline-crunch sets** and did an **ab circuit instead**. Record that performed replacement separately with unknown exercise/dose/load/RIR/response; do not claim all12 prescribed sets, copy two sets into the circuit, or credit baseline cable crunch / the unperformed decline crunch. Asked once for circuit details and lower-ab response. Preserve active ab limits and the prior tolerated October26 exposure; no permanent exercise substitution or symptom clearance is inferred under `program/adjustments.md#missing-evidence`.

Calendar is now October29 locally. Mark completed Upper B with the original prescription plus actuals, remove preview labels, keep Monday–Thursday done and Friday–Sunday upcoming. All reported loads remain actuals, while circuit details/current response/next-day recovery stay pending. Preserve stage, earlier actuals, run/bike records, Watch files and shoe mileage. No automatic Friday generation or progression from completion.

## 2026-10-29 — ab-circuit details and symptom response

447. Follow-up to #446 confirms **no added weight, a 120-second plank hold, leg raises and no ab symptoms during/after**. Update the performed circuit separately from the skipped decline-crunch prescription. Total circuit dose, leg-raise variant/reps/sets, other exercises and effort remain unrecorded; do not invent a complete set count or equate these leg raises with baseline hanging raises. Non-ab actuals, raw counts and progression remain unchanged.

Resolve the pending local ab response as **bodyweight circuit tolerated** and retain the athlete’s **“I might’ve recovered completely”** as a tentative impression. Under `program/adjustments.md` and current recovery limits, continue the current bodyweight ab prescription without added load, extra prescribed sets or baseline restoration; no new symptom question or blanket omission. No next-day general recovery or stage advancement inferred. Update daily/weekly caches with the known circuit details and symptom-free response; keep October 29 completed, Friday upcoming, original prescription and all other state intact.

## 2026-10-30 — first Friday intervals

448. Athlete requests the next workout and reports **“recovery looks good.”** Local date is Friday October 30; record current good general recovery after Thursday at the actual early-Friday timestamp, without inventing an overnight sleep assessment or new site-specific clearance. Generate **W1 Friday — Longer intervals**, prescription ID `hybrid-2026-10-26-fri-intervals-448`:

- **10 minutes easy running**, conversational; guide 8:30–9:30/mi or slower. Up to 5 extra warmup minutes if needed; the Watch export contains 10.
- **3×6 minutes at 7:25/mi**, with **2 minutes easy jog/walk between reps only**: exactly two recoveries.
- Final-rep **RPE ≤7/10**; slow an unsuitable target to stay within the cap.
- **10 minutes easy jog/walk cooldown**, conversational, no pace target.
- **42 minutes planned**, including 18 minutes of work and 4 minutes of recovery; no lifting or added running.

Apply `program/endurance.md`, `program/run-progression.md` and `program/run-return.md`: Friday’s 445 s/mi target comes from the reported 21:30 5K, with initial W1 dose/ceiling 3×6. This is the first Friday exposure, so no prior Friday success/credit or dose increase exists. Tuesday October 27 remains no-count for fast reps at RPE 8 with good recovery; its outcome neither transfers credit nor requires slowing Friday’s independent starting target. No fatigue/return/assessment restriction reduces today’s dose, and Stage A remains unchanged. Actual paces/RPE/recovery are not yet available; no completion, hit/miss, comfortable pair or progression award is created.

Mileage: Tuesday confirmed 4.27 + Friday planned 18 work minutes at 7:25 and 24 easy minutes at 8:30 gives **9.520495703899536 miles** for the week. Conservatively allow the 5-minute warmup extension and 7:20 fast tolerance edge: **4.27 + 18/(440/60) + 29/8.5 = 10.136310160427808 miles**, unrounded <15. No mileage cut; do not add planned miles to the shoe ledger.

Write and decode-check `runs/2026-10-30.txt`/`.workout`: 10-minute warmup, twice (work 6 + recovery 2), final work 6, 10-minute cooldown. Work-only current-pace alerts 7:20–7:30/mi; no easy HR/cadence/power/pace alerts. Both caches show October 30 current-day work, Monday–Thursday done, Friday today, Saturday/Sunday upcoming. Preserve actuals, all 33 lift slots, current local limits and prior Watch files.

## 2026-10-30 — Friday interval actuals

449. Log screenshots and athlete RPE **5 / 6 / 7** against #448: 10-minute warmup, **3×6 at 7:27 / 7:13 / 7:16**, exactly two 2-minute recoveries, 10-minute cooldown and 8 seconds open. Completed work **18 minutes**; displayed total time **42:08**. Full segments retained in cardio history. Rounded distances suggest **about 4.96 miles**, not a confirmed total; total summary distance and shoe requested once. No shoe addition until both are confirmed.

Apply `program/run-progression.md#classification`: final effort 7 meets cap 7, pace offsets **+2/−12/−9 s/mi**. Fast reps 2–3 at acceptable effort trigger the **no-count candidate**, with final classification pending next-day recovery. Final RPE 7 does not meet Friday’s comfortable threshold ≤5; no hit/miss increment, comfortable credit, last-successful-normal record or pace/minute increase. Hold **3×6 at 7:25/mi** pending recovery; no effort-based slowdown. Tuesday and cycling records remain independent and unchanged.

Ask once for run-specific Achilles/lower-ab response and next-day recovery when available; preserve current restrictions and unknowns without inventing pain-free response, fatigue or stage advancement. Same local Friday date retained. Dashboard shows logged segments before unchanged original prescription/Watch link; Monday–Friday done, Saturday/Sunday upcoming. Replace the now-obsolete Friday planned-mileage estimate with confirmed Tuesday 4.27 plus approximate Friday 4.96 (= about 9.23 weekly), clearly pending exact total confirmation. No planned/unconfirmed miles become shoe actuals.

## 2026-10-30 — faster performance counts toward progression

450. Athlete explicitly directs: **“Progression in the faster direction should be counted ... Update the directive and then check progression.”** Update `AGENTS.md`, `program/run-progression.md`, `docs/workflow.md` and the Watch guidance in `docs/dashboard.md`: a rep passes pace at **target +5 s/mi or faster**, without a fast-side exclusion. Full work, prescribed recovery, effort cap, next-day recovery and other exclusions still apply. Faster reps receive the same ordinary/comfortable credit when eligible; actual pace does not replace the prescribed target for streak comparisons. Watch fast-side alerts remain pacing cues and do not invalidate credit. Preserve original Watch files and raw actuals.

Reassess both relevant runs using the new directive. **Tuesday October 27:** previous fast-rep no-count → **miss 1**, solely because first rep 6:56 is 1 second beyond the unchanged 6:55 slow cutoff; reps 6:41/6:28 now pass. Final RPE 8 and reported recovery meet their gates. Set Tuesday misses 0→1, hits 0, no comfortable pair or successful-normal award; one miss does not require slowing. **Friday October 30:** all reps 7:27/7:13/7:16 pass the new ≤7:30 pace gate and final RPE 7 meets cap 7. Change candidate no-count → **hit**, keep final classification pending until next-day recovery is reported; counters stay 0 while pending. Final RPE 7 is not a comfortable hit (Friday threshold ≤5).

Progression check: next week is W2, which still caps Tuesday at 12 work minutes and Friday at 18 and disallows faster prescribed targets. Therefore hold **Tuesday 3×4 at 6:50/mi and Friday 3×6 at 7:25/mi**. Friday can receive ordinary hit 1 on acceptable recovery; that credit counts normally toward later eligible progression. No immediate target increase, arbitrary average-pace reset, two-miss slowdown, stage advancement, or weakening of the separate slow-side/effort/recovery gates. No additional user question is needed for this rule change; existing recovery follow-up remains pending.

Append this correction rather than rewriting prior dated decisions. Replace superseded fast-rep disqualification claims in active state/daily/weekly views. Preserve all lift/bike records, recovery observations, mileage uncertainty and shoe ledger. Same October 30 completed-session dashboard; no future session marked performed.

## 2026-10-30 — Tuesday first-rep tracking exception

451. Athlete directs: **“Count the 6:56 as a pass. It didn’t track well but I’m sure I could’ve hit that number”**. Apply this explicit, session-specific qualification override to October 27 rep 1, superseding #450’s miss. Keep the screenshot pace **6:56 (416 s/mi)**, raw offsets **+6/−9/−22 s/mi**, all segment data and actual workload unchanged. No replacement numeric pace is supplied or inferred. Preserve separate measured checks **fail/pass/pass** and accepted qualification checks **pass/pass/pass**, with the athlete report and override provenance in running state. The general 5-second slow allowance and uncertain-measurement rules remain unchanged.

Reclassify Tuesday **miss → ordinary hit 1**, **misses 1→0**. Reps 2–3 already pass under #450; full 3×4 work and the two prescribed 3-minute recoveries were recorded, final RPE 8 meets cap 8, and good next-day recovery was reported October 28. Establish `last_successful_normal` as the **prescribed 3×4 at 6:50/mi, 12 work minutes**, dated October 27 with source session and override note; do not use an actual split or average as its pace. Final RPE 8 exceeds Tuesday’s comfortable threshold of 6, so no comfortable pair is earned.

Progression check under `program/run-progression.md`: the ordinary hit now counts normally, but **W2 remains 3×4 at 6:50/mi** because its 12-minute ceiling and no-faster-target restriction still apply. No immediate pace/minute increase. Friday remains an independent ordinary-hit candidate pending next-day recovery; all Friday actuals/counters, lifting/bike/recovery state, shoe mileage and Watch files stay unchanged. Update Tuesday’s block outcome and both dashboard views; append this correction without rewriting prior history.

## 2026-10-31 — first Saturday delts and arms B

452. Athlete requests today’s workout. Local date is **Saturday October 31, W1**. Generate **Stage A — Delts/arms B + bike**, prescription ID `hybrid-2026-10-26-sat-delts-arms-b-452`. No new recovery report accompanies the request: preserve October 30’s pre-run readiness as dated evidence and Friday’s pending post-run/local/next-day response. `program/adjustments.md#missing-evidence` holds dependent advancement rather than inventing poor recovery or blocking the current appropriate dose; the existing unanswered follow-up is not repeated.

| Slot | Exercise | Sets × reps | Starting load | RIR | Rest |
|---|---|---|---|---|---|
| S1 | DB lateral raise | 2×12–20 | 35 lb | 3 | 2 min |
| S2 | Incline DB curl | 1×8–12 | 20 lb | 3 | 2 min |
| S3 | Overhead cable triceps extension | 2×10–15 | 35 lb | 3 | 2 min |
| S4 | Reverse pec deck | 1×12–20 | 145 lb | 3 | 2 min |

**Six working sets. After lifting: 20 minutes easy cycling at RPE 3/10 (2–4 acceptable), comfortable full-sentence conversation.** Use the same equipment and load notation as each reference; recalibrate if the setup differs or the rep/RIR target cannot be met. No Saturday calves/abs or Stage-A forearms; no outdoor run or Watch file.

Load review under `program/saturday.md`, `program/ramp-and-return.md` and `program/lift-progression.md`: **S1 40 lb inherited → 35 lb prescribed**, because old Saturday October 17’s 40×12/12 at RIR 2/1 is too hard for the new 3-RIR target, while October 26/28/29’s 35×15/12 at RIR 3 supports the lower starting load. **S2** uses Monday October 26’s 20×12 at RIR 3; **S3** uses that Monday’s 35×10/10 at RIR 3; **S4** uses Wednesday October 28’s confirmed 145×12 at RIR 3. These same-lift results select provisional first-Saturday loads only. Keep S1’s carried baseline and S2–S4’s uninitialized actuals in state until reported; no cross-slot actuals, exposure counts, anchors or qualification transfer. No load increase from ceiling reps during Stage A.

Bike remains the W1 **20-minute** dose under `program/endurance.md#cycling`. Wednesday’s actual 20:05/displayed effort 4 is a reference, not an earned duration or power target. No Saturday completion/tolerance is claimed. Stage A remains unchanged pending a completed manageable week; current ab/Achilles restrictions and unknown responses persist without new clearance.

Publish both caches with the same actual generation timestamp: Monday–Friday done, Saturday today, Sunday upcoming. Preserve Tuesday hit 1/misses 0 and the #451 tracking exception, Friday’s pending hit candidate, all existing actuals and independent lift/bike records. Running mileage remains Tuesday confirmed 4.27 plus Friday approximate 4.96 (= about 9.23), pending Friday total/shoe confirmation; cycling adds no running/shoe miles. No new completed session is created.

## 2026-10-31 — Saturday lifting and bike actuals

453. Log the athlete’s Saturday report against #452: **S1 35×15/12 RIR 3/3; S2 25×9 RIR 3; S3 35×10/10 RIR 3/3; S4 145×15 RIR 3**. Six sets completed; every set meets its rep/RIR range. Preserve S2’s original **20 lb** starting prescription alongside the actual **25 lb**; no inferred misload or additional work.

Under `program/ramp-and-return.md` and `program/lift-progression.md`, establish **S1 carried 40 → actual 35; S2 uninitialized → 25; S3 uninitialized → 35; S4 uninitialized → 145 lb** and hold these appropriate working loads. S2’s heavier selection is first-Saturday calibration, not an earned progression award. Record one raw exposure per slot and no ordinary qualification, comparable anchor, plateau credit or cross-slot changes. Monday’s curl remains 20; forearms remain unintroduced and Stage A persists.

Stages console photo: **20:17 (1,217 s), average 131 W, displayed 10.1 km**. Use the AVG watts column, not the adjacent instantaneous 69 W. Follow-up **“2-3 HR was like 140-145 all Z2”** confirms **RPE 2–3**, approximately reported HR 140–145 and athlete-described Z2, with no measured HR average/zone-time breakdown. `program/endurance.md#cycling`: effort is within 2–4; hold planned 20 minutes while subsequent lifting/running response remains unvalidated. No new watt/HR target, added running/shoe mileage or duration increase from the 17 extra seconds.

The reply does not answer the local symptom question; keep Saturday’s Achilles/lower-ab response and next-day recovery unknown without another question now. Preserve Friday’s separate unanswered response in running state and `prior_pending_post_sessions` when updating recovery’s latest session. No new injury clearance, poor-recovery inference or manageable-week assessment.

Mark Saturday completed in block/daily/week views, display actuals before the untouched original lifting/bike prescription, and update only S1–S4 in the 33-slot load view. Local date remains October 31 despite UTC November 1: Monday–Saturday done, Sunday upcoming. Keep Tuesday hit 1/misses 0 and #451 exception, Friday pending hit candidate, all previous actuals, Watch files and shoe/mileage records unchanged. Both caches share the actual update timestamp.

## 2026-10-31 — Saturday local response confirmed

454. Athlete answers **“No Achilles or ab issues”** to the Saturday during/after symptom follow-up. Resolve Saturday’s pending local response as symptom-free in recovery, cycling state, block completion and both caches. Preserve the quoted report and session scope. Do not backfill Wednesday calf or Friday run responses; retain those dated unknowns separately. Saturday’s low-effort 20:17 bike now has a confirmed local symptom-free response, while next-day recovery and subsequent lifting/running tolerance remain pending.

Apply `program/adjustments.md#missing-evidence`, current ab limits and `program/endurance.md#cycling`: keep bodyweight-only abs, the two-set/minimum-3-RIR ceiling, Stage A, established loads and the 20-minute bike prescription. Saturday had no direct ab or calf sets; October 29 remains the last tolerated direct ab exposure and October 25 the explicit tolerated calf response. No automatic loaded-ab restoration, stage advance or longer bike. Preserve all actual metrics, Tuesday hit/exception, Friday pending classification, running/shoe mileage and original prescriptions. Append the follow-up without rewriting #453; publish the same completed October 31 session, Sunday still upcoming.

## 2026-11-01 — Sunday legs with good recovery

455. Athlete reports **“Recovery is good. Today?”** Resolve Sunday November 1 in America/New_York (DST has ended; generation timestamp uses **−05:00**). Record current good readiness and good next-day general recovery after Saturday’s lifting/bike. Preserve Saturday’s explicit symptom-free Achilles/ab response; no new injury-loading clearance or numeric metrics. Update Saturday’s completion/recovery and bike pending validation to await only later session tolerance. No completed later workout, manageable week, bike-duration increase or Friday-specific next-day recovery is inferred.

Generate **W1 Sunday — Legs, bodyweight abs + calves**, prescription ID `hybrid-2026-10-26-sun-legs-455`:

| Slot | Exercise | Sets × reps | Load | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | 2×10–15 | BW, no added weight | 3 | 2 min |
| L2 | Leg-press calf raise | 2×10–15 | 365 lb | 3 | 2 min |
| L3 | Hack squat | 2×6–10 | 95 lb | 3 | 3 min |
| L4 | Seated leg curl | 2×8–12 | 85 lb | 3 | 2 min |
| L5 | Leg extension | 2×10–15 | 100 lb | 3 | 2 min |
| L6 | 45-degree back extension | 1×8–12 | 25 lb added | 3 | 2 min |

**11 working sets; no cardio scheduled.** Preserve the same equipment/load notation as October 25; no invented plate/sled accounting. Apply `program/sunday.md`, `program/ramp-and-return.md`, `program/lift-progression.md`, and the persistent L1 override in recovery state.

Dated same-slot review: October 25 **L1 BW×15/15 at RIR 4/3** was tolerated, as were later bodyweight abs; keep the bodyweight decline-crunch substitute, two-set ceiling and minimum 3 RIR. No restoration of baseline hanging raises or added weight. **L2 365×10/10 at RIR 3/3** with Achilles fine supports holding 365; Wednesday’s separate WE5 result earns no Sunday credit. **L3 95×6/6 and L4 85×8/8 at RIR 3** met their rep floors, so hold those appropriate loads. **L5 100×12/15 and L6 25×12 at RIR 3** also fit the targets; ramp work earns no ordinary increase, including L6’s ceiling set. All 33 lift records and exposure/qualification counts remain unchanged until actual work is logged.

Stage A persists: the current W1 Sunday is unperformed and no completed manageable week is established. Opening October 25 is a separate prior exposure, not today’s completion. Publish Sunday’s prescription with Monday–Saturday done and Sunday today; retain the W1 October 26–November 1 window. Both caches use the same actual timestamp. No new Watch file, shoe mileage or running mileage: the confirmed/estimated weekly running snapshot remains unchanged. Preserve Tuesday’s hit/exception, Friday’s pending classification and all prior actuals. No repeated recovery question is needed to generate today.

## 2026-11-01 — Sunday actuals and ab-loading review

456. Log Sunday against #455: **L1 BW×15/15 RIR 3/3; L2 365×12/15 RIR 3/3; L3 95×6/7 RIR 3/3; L4 85×12 RIR 5 then 100×10 RIR 3; L5 100×15/15 RIR 3/5; L6 25×12 RIR 3**. All 11 sets meet their ranges with at least 3 RIR. Keep the original prescription unchanged and display actuals separately, including both leg-curl loads and both RIR 5 reports.

`program/ramp-and-return.md` and `program/lift-progression.md`: **L4 85→100 lb as next starting load** is effort calibration supported by 100×10 at RIR 3 after 85×12 at RIR 5. Only one 100 lb set is demonstrated; calibrate later sets to the current range/reserve. Hold L2/L3/L5/L6 at 365/95/100/25. Calf/hack rep improvement and extension/back-extension ceilings are retained without ordinary ramp progression awards. L2–L6 raw exposure counts and L1 substitute count become 2; no baseline hanging-raise actual, qualification, anchor or cross-slot credit.

Athlete says abs are fine with very minor soreness attributed to the earlier circuit and asks about reintroducing weights. Open the requested loading review and ask once about ordinary soreness versus original-strain pain/pulling and current Achilles response. Existing BW limits remain active pending clarification. Proposed next-ab-exposure trial only: **5 lb decline crunch 1×10–15 at ≥4 RIR, then BW 1×10–15 at ≥3 RIR, 2 min rest, total 2 sets**. Requires soreness settled, no original-strain symptoms and no worse next-morning response. Stop added loading for pain/pulling; review trial response before repetition/progression. No blanket clearance, baseline variant restoration, extra sets or loaded actual is created.

Reconcile Saturday bike follow-up: Sunday lifting now provides acceptable performance evidence, so it is no longer recorded as unreported. Preserve next-day-good recovery and raw 20:17/131 W/RPE 2–3. Current local response and later running tolerance remain pending; hold 20-minute dose. No running/shoe-mileage addition or Tuesday/Friday classification change.

All W1 sessions are logged: **45 known lifting sets plus Thursday’s BW circuit of unknown dose**. Opening October 25 is separate. Append the weekly outcome and retain Stage A pending final recovery/explicit manageable-week review. Sunday next-day recovery is not supplied by pre-session readiness. Publish the completed November 1 session, all seven current-week days done, original prescription and all 33 independent load records retained. No automatic Monday generation.

## 2026-11-01 — original-site ab symptoms defer loading trial

457. Follow-up: **“Achilles was fine. Abs also seemed ordinary. Minor strain on the og site but gone after a few reps”**. Resolve Sunday calf/Achilles response as comfortable and ab clarification as a transient original-site strain sensation, preserving the athlete’s description and time course without diagnosing reinjury. Numeric actuals, load calibration, exposures and progression credit remain unchanged.

Under `program/adjustments.md#local-response` and the #456 trial prerequisites, **defer the proposed 5 lb ab trial** because original-site symptoms were present. Keep BW overrides, max two sets and minimum 3 RIR, conditional on comfort; stop/reduce/omit aggravating work if pain/pulling recurs. Do not push through waiting for it to fade. Reconsider only after comfortable BW during/after and next-morning response plus a fresh review; no automatic Monday loading or full baseline restoration. Keep the inactive proposal for provenance, explicitly marked deferred/not authorized. Today’s completed BW sets stand, while October 29 is restored as the last explicitly symptom-free direct ab reference.

Update the current local response in recovery, L1 notes/next action, Saturday bike’s later-response review, block/week outcome and both caches. No symptoms are attributed to cycling, and no bike-duration award is created. Preserve Friday’s independent pending response, Tuesday’s hit/exception, W1 known 45 sets plus uncounted circuit, all prescriptions/raw sets, shoe mileage and stage. Sunday next-day/general manageable-week evidence is still missing; no new question is needed to record this clarification. Append the correction and publish the same completed November 1 session.

## 2026-11-02 — Stage B Monday Upper A

458. Athlete explicitly confirms W1 **“Yes, manageable overall”** in answer to the completed-week soreness/recovery/joint-response question; original ab site **“No discomfort today.”** Record both November 2 responses with their question scope. Under `program/ramp-and-return.md`, completed manageable Stage A earns **B**, last tolerated stage A. Calendar advances to W2, November 2–8; it does not itself earn advancement. Current good recovery supports today’s session. W1 actual count remains 45 known lifting sets plus an uncounted BW circuit, opening session separate.

Prescription ID `hybrid-2026-10-26-mon-upper-a-458`, **W2 Monday November 2 — Upper A**:

| Slot | Exercise | Sets × reps | Load | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 1×4–6 | 145 lb | 2–3 | 3 min |
| M1b | Incline barbell bench — back-offs | 2×6–8 | 135 lb | 2–3 | 3 min |
| M2 | Incline DB curl | 2×8–12 | 20 lb | 2–3 | 2 min |
| M3 | DB lateral raise | 3×12–20 | 35 lb | 2–3 | 2 min |
| M4 | Overhead cable triceps extension | 2×10–15 | 35 lb | 2–3 | 2 min |
| M5 | Lat pulldown | 2×8–12 | 160 lb | 3 | 3 min |
| M6 | Decline crunch — bodyweight | 2×10–15 | BW | ≥3 | 2 min |
| M7 | Chest-supported row | 2×8–12 | 70 lb | 2–3 | 3 min |

**16 working sets if abs remain comfortable; 14 if both ab sets are omitted. No cardio.** Under `program/monday.md` and ramp/lift rules, add one M1b/M2/M3/M5/M7 set; M1a/M4/M6 counts unchanged. October 26 same-slot actuals: top 145×6/back-off 135×8, curl 20×12, laterals 35×15/12, overhead extension 35×10/10, all RIR 3; hold appropriate loads as volume increases. Monday curl stays 20 despite independent Saturday 25×9. Row 70×12 RIR 3 was the confirmed accidental load; keep 70, not the unperformed 80. No ordinary progression, new actual, exposure or forearm-completion credit.

M5 October 26 actual 165×8 RIR 2 fits Stage B’s 2–3 range, but select **160** to target 3 RIR while adding a second set. If 160 is unavailable, use the next lower setting below 165, calibrated to rep floor/reserve. This is the previously proposed effort calibration reviewed for Stage B, not a failure of its target or a completed load change; actual 165 stays in state.

M6 retains the recovery override: BW only if comfortable, max 2×10–15 at ≥3 RIR. Sunday’s original-site sensation prevents automatic loading despite no discomfort today. Keep the 5 lb proposal deferred pending comfortable BW during/after and next morning plus fresh review; stop/reduce/omit for recurrent original-site pain/pulling. No new tolerated direct exposure, cable-crunch credit or full clearance.

Resolve Friday’s pending recovery via the explicit retrospective W1 report, dated November 2: full 18 min/rests, all paces passing target+5 or faster and final RPE 7 now establish **ordinary hit 1/misses 0**, normal 3×6 at 7:25. No comfortable credit. No invented Friday symptom detail or summary distance/shoe. Tuesday hit/exception unchanged. Wednesday 20 min bike validated by later Thursday lifting/Friday run plus week review; Saturday later-run tolerance still pending. W2 ceilings hold runs 12/18 min at 6:50/7:25 and bikes 20 min.

Publish current Monday prescription and W2 Monday–Sunday plan: **16/12/18/11/13 = 70** conditional lifting sets, including Saturday one set each reverse/wrist curl at 3–4 RIR. Forearm loads remain uninitialized. W2 has 0 recorded miles; planning estimate uses 10-min warmups/cooldowns, 3-/2-min between-rep recoveries and 8:30 easy pace. Upper planning envelope adds 5-min warmup/run and uses work alert fast edges 6:45/7:20; unrounded values remain below 15 mi. Faster actuals may exceed this estimate; recalculate when logged. No new Watch file, shoe miles, completed workout or altered historical raw data. Both caches share the actual America/New_York timestamp (−05:00).

## 2026-11-02 — replace overhead triceps work with pushdowns

459. Athlete requests replacing overhead triceps extensions **across the board** with pushdowns starting at **50 lb**, because overhead work stresses the tendons. Apply `program/adjustments.md#local-response` and the explicit user instruction to all active occurrences: **M4 Monday and S3 Saturday**, both now cable pushdowns. Update their program tables, active lift records, recovery restriction and daily/week dashboard. Thursday T5 was already pushdown 50 lb; preserve that independent slot unchanged.

**Current Stage B prescription for M4 and S3: 50 lb cable pushdown, 2×10–15, 2–3 RIR, 2 min rest.** Retain each slot’s A/B/C–D set allocation and applicable stage targets for future generation. This is an ongoing replacement, not temporary permission to resume overhead work after symptom improvement. Use only if comfortable; reduce or stop/omit if pushdowns reproduce irritation, and review before progressing aggravating work. No added sets or unsupported tendon diagnosis/location/side. Stage B and unrelated restrictions remain in force.

Evidence: M4 October 26 and S3 October 31 each performed **overhead extension 35×10/10 at RIR 3**. Preserve each complete former slot record under `exercise_history`, with original actuals also unchanged in append-only history. Initialize each replacement independently with **requested, unvalidated 50 lb**, no performed pushdown actual, zero replacement exposures/qualification and no comparable anchor. Thursday October 29 **pushdown 50×12/11 at RIR 3** supports the starting-weight choice as a same-exercise reference; it does not become Monday/Saturday actuals or transfer progression. Do not compare a 35 lb overhead setting to a 50 lb pushdown as an earned load increase.

Revise the unperformed Monday prescription #458 to `hybrid-2026-10-26-mon-upper-a-459`; change only M4 exercise/load, retaining 16 scheduled sets, including conditional BW abs. #458 remains the durable earlier prescription. Current daily/week timestamps match; W2 dates, statuses and planned totals remain unchanged. Preserve all completed workouts, Friday/Tuesday run credits, shoe mileage and archives. No workout completion or injury clearance is inferred.

## 2026-11-02 — Monday Stage B actuals and calibration

460. Log all **16 sets** against #459, retaining the original daily prescription and distinct reported actuals: **M1a 145×6@3; M1b 135×8/8@3/3; M2 22.5×12/8@3/3; M3 35×12/15/12@5/3/3; M4 pushdown 50×12/12@3/2; M5 160×9/8@3/1; M6 BW 15/15@10/3; M7 70×8/8@2/2**. All rep ranges met, but M5’s second RIR 1 misses the prescribed 3 and Stage-B 2–3 target. Preserve every effort value without correcting unusual RIR 5/10 reports or inventing warmup sets.

Under `program/ramp-and-return.md` and `program/lift-progression.md`: M2 **20 prescribed →22.5 actual/next working load** is supported calibration, not earned ordinary ramp progression. M4 **50 requested/unvalidated →50 established** is its first independent pushdown exposure; preserve former overhead record and all S3/T5 actuals/credit. M5 **165 prior actual →160 now performed**; propose **155 if available, otherwise next lower setting** at the next two-set exposure targeting 3 RIR. Preserve actual 160 until the lower setting is performed; no global fatigue or persistent-decline diagnosis. Hold M1a/M1b/M3/M4/M7 at 145/135/35/50/70. M7 RIR 2 is acceptable and does not trigger a reduction; ceiling bench reps earn no ordinary Stage-B increase.

Raw exposures: M1a/M1b/M2/M3/M5/M7 become 2, M4 pushdown becomes 1, M6 temporary BW becomes 2. No baseline cable-crunch actual, comparable ordinary anchor or qualification credit. Stage B remains; only Monday of W2 is completed.

Athlete **“No issues on abs or tendons.”** resolves current local response for this session. Under `program/adjustments.md#local-response`, move the ab-loading review to await next-morning response/fresh review after this symptom-free BW exposure; do not authorize the deferred 5 lb trial or remove limits from a high-RIR set. Keep ongoing overhead exclusion and symptom-aware pushdown use. No new Achilles-specific or general next-day recovery report; no repeated question before next morning.

Publish completed **W2 Monday November 2** with original #459 prescription intact, actuals first, Monday done and Tuesday–Sunday upcoming. Both timestamps use actual local −05:00 time; UTC November 3 does not advance the session or calendar. Update the affected eight current-load views and independent state, preserving all other actuals, run credits, mileage, Watch files and archives. No new workout generation or cardio completion.

## 2026-11-02 — Tuesday November 3 interval preview

461. Athlete requests **“Generate Tuesday. Recovery will be fine I’m confident this is no volume.”** Local generation date remains Monday November 2 (America/New_York, UTC−05:00). Generate and publish a clearly labeled **W2 Tuesday November 3 preview**, prescription ID `hybrid-2026-10-26-tue-intervals-461`. Store the confidence statement as expected readiness, without marking Monday next-day recovery normal, resolving the ab-loading gate or inventing a completed run.

Under `program/endurance.md` and `program/run-progression.md`, prescribe **10 min easy warmup; 3×4 min at 6:50/mi; 3 min easy jog/walk between reps only (two recoveries); 10 min easy cooldown**. **12 work minutes, 38 total minutes**; up to 5 extra warmup minutes if needed, making 43. Final-rep **RPE ≤8/10**; slow an unsuitable target rather than forcing the cap. Keep setup/recovery mode comparable, no extra rest, lifting, standalone easy run or finishing work. Actual poor recovery or recurrent Achilles/ab symptoms require reduction or stopping aggravating work.

Dated adaptation: October 27’s displayed 6:56/6:41/6:28, full 3×4, planned recoveries, final RPE 8 and good next-day recovery establish **ordinary hit 1**, including #451’s explicit first-rep tracking exception. Preserve raw actuals/exception and faster-rep credit. **W2 caps Tuesday at 12 work minutes and permits no faster target**, so hold 6:50/3×4. Final RPE 8 earns no comfortable tag (threshold ≤6). The dose/pace/format is unchanged, so no streak reset or new hit. Friday’s separate hit 1 and 3×6 at 7:25 stay unchanged. Stage B, assessments/return state and all lift loads remain unchanged.

Whole W2 planning: Tuesday 720/410+26/8.5 plus Friday 1080/445+24/8.5 = **10.065416794286913mi** at the selected easy-pace assumption. Upper planning envelope uses optional extra 5-min warmups and work alert fast edges: 720/405+31/8.5+1080/440+29/8.5 = **11.291146761734998mi**, below 15 unrounded. These are planned estimates, not recorded mileage or a guarantee against faster actual distance; recalculate actuals. No shoe additions.

Build `runs/2026-11-03.txt` and `.workout`: outdoor running, 10-min warmup, repeat 2 (work 4 min/recovery 3 min), final work 4 min, 10-min cooldown. Work alerts current 6:45–6:55/mi; no easy-section pace alerts or HR/cadence/power targets. Decode-check all three work reps and exactly two recoveries. Keep prior Watch files untouched.

Both caches use the actual generation timestamp and `preview:true`; daily date November 3, Monday done and Tuesday–Sunday upcoming in the current W2 week. Preserve live block as_of November 2 and all completed actuals; future publishing does not advance the calendar or supply recovery evidence. Persist the prescription here so the overwritten completed Monday cache does not erase #459 or its #460 actuals. Next-day outcomes remain pending until reported.

## 2026-11-02 — record right-elbow symptom

462. Athlete reports a **slight right-elbow nag**, described as tennis-elbow-like. Save the exact report in recovery state and injury history, with diagnosis, exact location, onset, provoking movements and relation to prior overhead symptoms unknown. Report date uses the active client date context; actual persistence timestamp is retained separately. Ask once for location/movement triggers without blocking the requested note.

Apply `program/adjustments.md#local-response`: consider the active symptom at the next lifting prescription, modifying/reducing/stopping movements that aggravate it. Flag S5/S6 for symptom review before their first introduction under `program/saturday.md#forearm-eligibility`; do not complete the later D/W6 eligibility review or mark unperformed forearm work as causal. No automatic blanket cut, new progression credit, global fatigue diagnosis or rollback. Preserve the existing overhead-to-pushdown replacement and all independent actuals/loads.

Add the current elbow note to daily/week views, without altering the Tuesday preview’s prescription ID, dose, pace, Watch file, mileage or completion status. Both cache update timestamps match. Preserve the earlier Monday symptom-free session report as historical evidence; the new report is not proof of delayed pain from that session or an observed next-day recovery assessment. Keep the symptom active pending clarification/resolution.

## 2026-11-02 — clarify suspected incline-curl trigger

463. Athlete says **“I think it happened during the incline bicep curls and it’s just lingering since.”** Update #462’s right-elbow note with a tentative incline-curl association and persistent nag. Keep diagnosis, precise location and onset/session date unknown. The location/trigger question is partly answered; no repeated question is needed to record it.

Under `program/adjustments.md#local-response`, mark **M2/S2** next actions for symptom review rather than automatically repeating their last loads. Keep performed **22.5/25 lb** and every actual/exposure/progression record intact. No load increase while unresolved; reduce/modify provocative incline curls or omit if irritation persists. Flag S5/S6 for review before introduction without assigning causation or performing the future D/W6 eligibility check. No blanket upper-body cut, stage rollback, unsupported numeric dose reduction or new substitution is created.

Update current symptom/next-action descriptions in state and both dashboard caches. Keep Tuesday’s exact preview prescription/Watch file, all run credits/mileage and completed records unchanged. Maintain the separate overhead-to-pushdown replacement; this report does not establish that pushdowns caused the right-elbow symptom. Preserve #462 and earlier no-issues reports as history rather than rewriting them.

## 2026-11-02 — biceps maintenance and dashboard history

464. Athlete requests holding all biceps weights/reps until symptoms resolve, and reorganizing the dashboard’s historical sessions and logging references. Under that instruction and `program/adjustments.md#local-response`, set persistent same-slot maintenance doses: **M2 22.5×12/8 (2 sets); WE2 75×8 (1 per arm); WE4 50×11 (1); T2 42.5×12 (1); S2 25×9 (1)**, all at ≥3 RIR and 2 min rest. Source dates November 2/October 28/October 28/October 29/October 31 respectively. These are ceilings for comfortable maintenance; no new load/reps/sets, near-failure work or forced reps through worsening symptoms. Supersede M2/S2’s review-only next action with the requested conditional maintenance. Preserve suspected cause and unconfirmed diagnosis.

Apply local set ceilings after the Stage-B baseline: **Mon 16/Wed 10/Thu 17/Sat 9/Sun 13 = up to 65 sets**, with conditional BW abs and one conditional wrist-curl set. Defer unintroduced **S5 reverse curls**; no existing dose exists to maintain. If S6 wrist curls cannot be tolerated, Saturday is 8 and the week 64. No automatic cut to unrelated pulls/presses/triceps, no new actual/qualification, no forearm eligibility review. Release only after reported symptom resolution and documented review.

Dashboard: add the current-block lifting actuals as `lifting-history.json`, keeping dated sessions, independent slot identity, all set weights/reps/RIR and explicit unknown/substituted work. Group historical sessions near the bottom, above the week summary; retain a latest-by-exercise reference in that area. Show the last earlier result for the same slot and effective exercise beside its logging fields, with the current prescribed rest. Do not treat prior overhead extensions as pushdown results or copy another day’s result. Preserve browser drafts, blank actual fields and the separation of reported sets from prescriptions.

The history view is derived from existing logs; no past result is newly performed, reclassified or overwritten. Preserve Thursday’s unknown-dose BW circuit, mixed leg-curl weights and literal RIR 10/5/1 reports. Current Tuesday interval dose/Watch/credits/mileage and completed-session statuses remain unchanged. Update both current caches from the held biceps plan and verify the history/logging views before publishing.

## 2026-11-03 — W2 Tuesday actuals and first Evo SL run

465. Log [Tuesday actuals](cardio-log.md#2026-11-03--hybrid-v11-w2-tuesday-intervals): **3×4 at 6:28/6:37/6:31, RPE 5/6/7**, two recorded 3-minute recoveries, ten-minute warmup/cooldown and ten seconds open. Segment times sum to 38:10. Athlete confirms **4.25 miles in new Evo SLs**, their first use. Asked about the apparent workout/elapsed-time gap; athlete says breaks were probably in warmup. Preserve this tentative attribution without inventing exact pause timing or a between-rep rest violation.

Against original #461 **3×4 at 6:50**, all paces pass the one-sided 6:55 cutoff and final effort meets cap 8. Under `program/run-progression.md#classification`, retain **ordinary hit 2 candidate, pending next-day recovery**; prior hit 1/misses 0 and October 27 successful normal dose stay intact. No fast-side penalty, new hit increment, miss, no-count or comfortable award is applied. Final RPE 7 is above Tuesday’s comfortable threshold of 6. Do not infer recovery or resolve existing ab/elbow restrictions from low perceived session difficulty.

Conditional November 10 step: **4×4 at 6:50/mi**, three 3-minute recoveries, if normal recovery finalizes this hit and W2 manageable/stage review, symptoms, assessment and complete-week mileage allow. Keep the current stored normal 3×4 prescription until generation/review; repeating Stage B would hold progression. No faster target or simultaneous pace/minute increase. Friday’s independent state stays unchanged. Saturday bike’s subsequent run-performance evidence is now present; post-run response remains pending, so planned bike duration remains 20 minutes.

Migrate shoe state to separate per-pair records: Evo SL starts at confirmed **4.25 miles**, once by this session ID; preserve the complete Vomero Plus record and its **351.55-mile estimate/range** unchanged. Both pairs remain listed; no retirement is inferred. Tuesday actual 4.25 plus planned Friday gives **9.500495703899537 miles**, upper planning estimate **10.116310160427808**, within 15 under the stated Friday assumptions.

Mark Tuesday complete in live state and both dashboard views, remove preview labels and show reported segments/RPE separately from the original prescription. Keep November 3 as the athlete-local date, with actual generation timestamps; do not generate Wednesday automatically. Preserve Monday’s unresolved post-session response separately, all lifting actuals, biceps maintenance ceilings and original Watch files. W2 has two completed sessions, not a completed manageable week.

## 2026-11-03 — recovery forecast and proposed Tuesday pace recalibration

466. Athlete questions the conservative pace and then says **“Recovery will be okay. I barely pushed myself today”** after the recommendation to evaluate **3×4 at 6:40/mi**. Record this as expected good recovery and low session difficulty, retaining actual RPE **5/6/7** and unknown next-day recovery. Preserve the previous readiness forecast separately. No fresh hit, symptom clearance or altered actual is inferred.

Replace #465’s conditional November 10 **4×4 at 6:50** with a **proposed 3×4 at 6:40**, two 3-minute recoveries, 10-minute warmup (+5 optional), 10-minute cooldown and final RPE guide **7–8, cap 8**. The observed faster paces at controlled reported effort justify reviewing the baseline. Hold work minutes. This remains a narrow proposed recalibration outside the usual five-second award and minutes-first pathway; no general progression directive or higher RPE cap is activated.

Keep current normal **3×4 at 6:50**, hit 1/misses 0, pending classification and last successful normal intact. On review, check actual recovery, W2 manageable/stage, priority lifting, symptoms, assessment/return and the complete week's mileage. If the exception is activated, document it and clear counters/comfortable credit before the first changed prescription, then count that exposure normally. Do not bank an earned award, silently apply the proposal to another date or transfer it to Friday. Update the dashboard's next-step explanation while preserving the completed November 3 prescription/results, Watch file, shoe totals and current W2 mileage.

## 2026-11-03 — adopt performance-based running progression

467. Athlete: **“We should change the progression for running such that if I’m blowing past the targets we speed up and only progress conservatively once I start stalling.”** Adopt a general pace-first directive for Tuesday and Friday independently. It replaces W1/W2’s speed prohibition, W3/W6 pace waits, comfortable-pair-only early advancement and automatic minutes-first priority. This supersedes #466’s proposed exception; authorization to change the rule is now explicit.

After a complete, comparable, normally recovered hit within the existing effort cap, use the first applicable route: **all reps at least 5 s/mi faster → `min(15, 5 × floor((target − slowest rep)/5))` s/mi faster**; **comfortable final effort ≤cap−2 → 5 s/mi after one hit**; otherwise **two consecutive comparable hits → 5 s/mi**. Use the original prescribed target and the slowest actual work rep. No fastest-rep/average shortcut, no stacked routes and no repeated use of one source. These bounded steps are programming choices. Preserve Tuesday cap 8/Friday cap 7 and never force effort to reach a target.

Pace steps hold work minutes. When no pace step is due, a hit with final effort ≤cap−1 may add one normal work-minute level within the calendar ceiling; otherwise hold. Retain the two-miss slowdown, failed-minute rollback and immediate response to unsuitable effort/poor recovery. Calendar ceilings cap minutes only. An unrelated local upper-body maintenance hold or stage repeat does not itself freeze running; actual systemic recovery, running-relevant symptoms and meaningful performance decline still govern. Manageability/priority-lifting reviews remain evidence checks, not automatic clearance or blanket elbow restrictions.

Generalize assessment carry to one unused **5–15-second** measured-pace step or **5-second** effort/pair step, preserving all eligibility, cancellation and first-opportunity use rules. Save exact route, source session(s), amount and original target/dose; existing awards keep their original amounts. Any new test replaces queued awards. Mark sources used and clear counters before a changed prescription’s first exposure; policy adoption alone neither consumes evidence nor resets it.

Reassessment: **Tuesday 410 − max(388,397,391) = 13 → 10-second step → 400 (6:40)** at unchanged 3×4/two 3-minute recoveries. Actual next-day recovery is pending, so normal pace 410, hit 1/misses 0, raw RPE 5/6/7 and last-successful normal stay unchanged. The next action is now an authorized-rule candidate pending recovery/eligibility, not pending a rule approval. **Friday 445 − 447 = −2**, final RPE 7 and one hit → hold 3×6 at 7:25. Do not infer Friday improvement from Tuesday.

Update rules, workflow/index pointers, running reviews and both dashboard caches together. Keep the current completed November 3 workout and its original Watch file; no future prescription is generated. Preserve all lifting/injury records, shoe mileage and current-week mileage arithmetic. Conditional future candidates must pass a fresh complete-week check when prescribed.

## 2026-11-04 — Wednesday delts and arms A plus bike

468. Athlete requests the next workout with expected good recovery and otherwise quiet current symptoms except a slight right-elbow nag. After date clarification, athlete explicitly selects **Wednesday, November 4 — delts/arms + bike**. Generate this current-date session, not a Thursday preview. Expected recovery remains a forecast; no completed manageable Stage B week or blanket tendon clearance is inferred.

Achieved **Stage B** remains. Baseline 12 sets minus one preacher and one hammer set under the biceps hold = **10 counted sets**. Target 3 RIR throughout (within Stage B 2–3; curls minimum 3). Prescription ID: hybrid-2026-10-26-wed-delts-arms-a-468.

| Slot | Exercise | Sets × reps | Load | RIR | Rest |
|---|---|---|---|---|---|
| WE1 | DB lateral raise | 3×12–20 | 35 lb | 3 | 2 min |
| WE2 | Unilateral machine preacher curl | 1×8 per arm | 75 lb | ≥3 | 2 min |
| WE3 | Reverse pec deck | 2×12–20 | 145 lb | 3 | 2 min |
| WE4 | Rope cable hammer curl | 1×11 | 50 lb | ≥3 | 2 min |
| WE5 | Leg-press calf raise | 3×10–15 | 365 lb | 3 | 2 min |

**Bike after lifting: 20 minutes at RPE 3, with 2–4 acceptable and comfortable full-sentence conversation.** No HR/power target. October 28 same-slot actuals support the loads: laterals 35×15/12; preacher 75×8 per arm; reverse pec deck 145×12; rope hammer 50×11; calves 365×11/11, all RIR 3. Added non-biceps sets follow already-earned Stage B; no ordinary loading progression credit. The biceps hold retains exact weights, reps and set counts until resolution/review. One unilateral set per arm counts as one. Maintain only if tolerable; reduce/modify/omit aggravating gripping/curling and calf work if Achilles irritation returns.

Wednesday bike's prescribed 20-minute dose is validated by subsequent W1 lifting/running and the manageable-week review. Actual 20:05 and 130 W do not create a longer dose or power target. Thursday and Friday remain upcoming; no extra abs, cardio or catch-up work.

Record current symptoms separately from forecast general recovery. Tuesday's classification and 6:40 candidate remain pending; no new hit, source consumption, pace activation or next-day general recovery claim. Preserve prior Vomero-associated Achilles irritation and retirement recommendation without inventing confirmed retirement or mileage. Update current calendar date to November 4, decision/injury records and both caches; leave achieved stage, completed sessions, all performed lifts/runs and original run files intact. Bodyweight ab limits and overhead exclusion persist.

## 2026-11-04 — elbow resolution reported and dose review

469. Athlete reports the **right elbow symptom-free again** after the earlier same-day nag. Accept current resolution and replace active-nag wording in state/dashboard; preserve #468 and earlier reports verbatim. Record unknown activity/working-load context and the single follow-up question. This is not a general next-day recovery report, diagnosis resolution or a completed lift.

Under the documented local-response/restoration review, retain today’s exact #468 **10-set prescription**, including preacher 75×8 per arm and hammer 50×11, one set each at ≥3 RIR. Keep current weights/reps/set counts for the first symptom-free working exposure; review adding Stage-B curl sets after the during/after response. Avoid immediately doubling direct-curl sets from two to four while symptoms have fluctuated within the day. This is a dose-management judgment, not a required waiting period or indefinite hold. The symptom-resolution part of the release gate is now satisfied; working-response/restoration review remains pending.

Update all five biceps next-action descriptions and S5’s deferral rationale without changing any actuals, loads, set ceilings, exposures, qualification, stage or counters. Preserve the separate permanent overhead replacement, ab restrictions and shoe history. Keep Tuesday run recovery pending, its 6:40 candidate unactivated, weekly arithmetic and all completion statuses unchanged. Update both dashboard timestamps and current elbow descriptions; preserve #468’s prescription ID/table and browser draft compatibility.

## 2026-11-04 — log Wednesday and release biceps maintenance

470. Log W2 Wednesday’s **10 lifting sets** and **20-minute bike at RPE2, average HR149**, preserving original #468 prescription and #469 decision. Actuals: WE1 35×13/12/12 @3; WE2 75×9 @3; WE3 145×12/15 @6/3; WE4 50×16 @3; WE5 365×12/13/13 @3. Keep over-target curl reps and all RIR values literally; only the five performed Wednesday slots gain raw exposures. Under `program/ramp-and-return.md` and `program/lift-progression.md`, hold current loads and award no ordinary ramp/shortened-work progression or plateau credit.

The athlete confirms **symptom-free throughout and after working curls**, completing #469’s stated review. Release #464’s temporary fixed-rep and set-count restrictions prospectively: M2 22.5lb 2×8–12; WE2 75lb 2×8–12 per arm; WE4 50lb 2×10–15; T2 42.5lb 2×10–15; S2 25lb 2×8–12 under achieved Stage B, targeting3RIR/rest2min. Preserve each slot’s independent last actual; no new load award or fixed waiting period. Under `program/saturday.md`, S5/S6 can each introduce one comfortable 15–20-rep set at3–4RIR with load Calibrate; no forearm exposure or W6 two-set eligibility is granted. Adjust if symptoms return, retaining the athlete-suspected incline-curl trigger.

Save bike settings in running state and today’s dashboard: **seat−2, possibly−1; handle+3; height9, possibly9.5**. Retain raw wording, uncertain alternatives and unknown machine identity/units. Under `program/endurance.md#cycling`, RPE2 is acceptable; planned duration stays20min with prior validated tolerance preserved. Later-session response remains unobserved; no inferred power, zones, distance or shoe mileage.

Mark November4 done without advancing the calendar. W2 known lifting total is **26** (Mon16 + Wed10), three scheduled sessions completed and20 bike minutes. Prospective week total is **up to68** (16+10+18+11+13), including two conditional Saturday forearm sets; without them66. Wednesday stays its actual10, not a retroactive12. Keep StageB, existing ab/overhead restrictions, Tuesday run recovery/counters/6:40 candidate, mileage and run exports unchanged. Refresh daily/week/history caches, same-slot loads and completed actual displays. General next-day recovery and W2 manageability remain unknown.

## 2026-11-04 — default recovery and Thursday Upper B

471. Athlete directs: **“Generate Thursday I’ll be fine on the recovery side. Assume recovery is always fine and always generate the next workout on logging. We’ll readjust if I wake up that morning and I’m cooked but 90% of the time I’ll be aight.”** Adopt the standing policy in `program/readiness.md`: assume normal general recovery for routine generation/progression unless a contradictory report is supplied. Do not require repetitive routine recovery questions or leave otherwise earned ordinary progression pending only for missing recovery confirmation. Keep assumptions explicitly separate from actual observations; existing injury/loading restrictions, return/test/workload rules and performance criteria still apply.

After a new session log, reconcile actuals and decisions, retain the completed original in history, then generate and publish the next scheduled uncompleted session. A future session is a dated preview; logging never creates future completion or advances the live calendar. Corrections refresh the same appropriate next session without duplicate progression/mileage or skipping. This is the assistant workflow, not a dashboard calculation engine or a background schedule.

**Thursday November 5 — W2 Upper B preview**, prescription ID `hybrid-2026-10-26-thu-upper-b-471`. Generated Wednesday evening in New York; live `as_of` remains November4. Achieved StageB, **18 sets**:

| Slot | Exercise | Sets × reps | Load | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench | 3×6–8 | 135 lb | 3 | 3 min |
| T2 | Cable curl | 2×10–15 | 42.5 lb | 3 | 2 min |
| T3 | DB lateral raise | 3×12–20 | 35 lb | 3 | 2 min |
| T4 | Pull-up | 2×6–12 | BW, 0 lb added | 3 | 2–3 min |
| T5 | Cable pushdown | 2×10–15 | 50 lb | 3 | 2 min |
| T6 | Seated cable row | 2×8–12 | 120 lb | 3 | 2–3 min |
| T7 | Decline crunch — bodyweight | 2×10–15 | BW | ≥3 | 2 min |
| T8 | Straight-arm cable pulldown | 2×10–15 | 50 lb | 3 | 2 min |

October29 same-slot evidence atRIR3: incline135×8/6; cablecurl42.5×12; laterals35×15/12; pull-upBW×12; pushdown50×12/11; row120×8; straight-arm50×10. Retain these loads under `program/ramp-and-return.md`; StageB provides the additional sets. November4 symptom-free working curls released the local hold in #470, so T2 returns to its normal two sets/range. T7 was skipped for a BW circuit on October29; no Thursday decline-crunch actual is invented. Keep BW-only abs, two-set ceiling and ≥3RIR under the existing local restriction. No Thursday cardio or Watch export.

Apply the new recovery decision basis to November3 Tuesday: full3×4 at6:28/6:37/6:31, finalRPE7 and recorded3-minute recoveries qualify **hit2, misses0** with recovery **assumed good**, not observed. Retain probable warmup-pause uncertainty. Slowest397 against original410 gives13s headroom → earned10s step to **3×4 at6:40**. Keep current normal6:50, counts and source-use history until that next prescription is generated; no simultaneous work-minute increase, no premature source consumption. Actual recovery fields remain null. The Saturday20-minute bike dose gains its deferred subsequent-run decision on this same labeled assumption; Wednesday’s future-session performance is still unobserved and does not block ordinary20-minute generation.

No lifting actuals/exposure counts, achieved stage, completed-set totals, shoes, original run files or current-week mileage change. W2 remains three completed sessions/26lifting sets; prospective total up to68 includes Thursday18 and conditional Saturday forearms. Update both caches with Thursday preview and retain Wednesday actuals in lifting history/state and bike history/state. Supersedes routine recovery-confirmation blockers from earlier decisions; known injury-specific requirements persist.

## 2026-11-05 — replace standard cable curl with machine preacher

472. Apply the athlete’s final scope: **only standard cable curls**, T2 in Thursday Upper B, are replaced with unilateral machine preacher curls. The athlete reports elbow irritation with the cables and explicitly freezes today’s November5 workout because it is already underway. Preserve #471, `latest-workout.json` and `week-ahead.json` exactly; do not regenerate today, alter the logging table, advance to Friday or infer completed sets from “halfway through.” Other curls, including WE4 rope hammer, S5 cable reverse and S6 cable wrist, are unchanged.

Schedule the replacement for **next Thursday, November12**, and subsequent T2 sessions: start from **75lb,8–12 reps per arm**, preserve **1/2/2 sets in A/B/C–D**, target **3RIR**, rest **2min**. While this local irritation remains unresolved, maintain at least3RIR and adjust or omit aggravating replacement work. WE2 November4 **75×9 atRIR3, symptom-free during/after**, supports a starting reference only; a lower later-set load may be needed. Do not copy its actuals, exposure count, qualification or anchor into T2.

Store the change as `T2.pending_replacement`, keeping the current cable-curl record active until today’s log is reconciled. At activation, preserve the complete former T2 record under `exercise_history`, including any November5 cable actuals; start the new preacher identity with no actuals, exposures or credit and a prescribed-unvalidated75lb starting load. If a later T2 workout is generated before today’s log arrives, apply the replacement prospectively without inventing today’s completion; any delayed cable log stays with the former exercise. The standing automatic-next-workout and assumed-recovery policy remains active, with this current-session freeze and specific future symptom adjustment respected.

Record the new elbow report without rewriting prior symptom reports or diagnosing tennis elbow. Only T2’s future exercise changes; the33-slot structure, all day/set totals, ordinary progression rules and forearm schedule remain unchanged. No completed lifting/run/shoe record, run pace/source use, bike settings, other injury restriction, or today’s dashboard cache changes. Commit/publish the future program and state amendment while leaving the current dashboard workout intact.

## 2026-11-05 — log Thursday and generate Friday

473. Log all18W2Thursday sets against original#471, preserving the frozen standard cable-curl prescription. Actuals, allRIR3: incline135×8/8/8; cablecurl42.5×10/12; laterals35×15/12/12; BWpull-up9/9; pushdown50×15/10; row120×8/9; BWdecline15/12; straight-arm50×12/10. Apply `program/lift-progression.md` and `program/ramp-and-return.md`: hold appropriate loads inStageB; no ordinary progression/plateau credit even though all three incline sets hit8. Keep all33slots independent.

Reconcile T2’s cable actuals first, then activate#472’s **standard-cable-only** replacement for future T2. Archive its full cable record, including November5 actuals and exposure2, under exercise_history. New preacher starts75lb prescribed-unvalidated with no actuals/credit; WE2’s November4 75×9@3 is a starting reference only. Hammer/reverse/wrist/DBcurl slots stay unchanged. T7 gets its first temporary BWdecline actual; baseline cable crunch and previous circuit history remain untouched. No new symptom answer or ab-loading clearance is inferred. Mark Thursday done and finish its in-progress freeze; W2 now has **4completed sessions and44lifting sets**, with9lifting sessions/100known sets in the active-block history cache.

Under `program/readiness.md`, assume good ordinary recovery and automatically publish **FridayNovember6 — longer intervals preview**, prescription ID`hybrid-2026-10-26-fri-intervals-473`:

- Warmup:10minutes easy,8:30–9:30/mi guide or slower; optional5extra minutes if needed.
- Work: **3×6minutes at7:25/mi**,18workminutes, final RPE≤7.
- Recovery: **2minutes easy jog/walk between reps only**, twice.
- Cooldown:10minutes easy. **42minutes total**,47if the full optional warmup extension is used.
- Watch pace alerts7:20–7:30/mi guide pacing; faster reps remain eligible under the one-sided pace rule. No easy-section HR/pace alerts.

October30 Friday actuals7:27/7:13/7:16 and RPE5/6/7 earned hit1 with recovery subsequently reported good. Slowest447 versus prescribed445 gives−2s headroom; final7 exceeds comfortable5, and no second comparable hit exists. No pace step or volume increase is earned; W2’s work-minute ceiling is18. Retain Fridayhit1/misses0 and normal445s/18minutes without source consumption/reset. Tuesday’s separate earned6:40 step remains unconsumed and its state unchanged. Use assumed good readiness for the new prescription, preserving active local restrictions.

W2 mileage is still Tuesday actual4.25 + Friday planned work/easy running: **9.500495703899537mi estimate**, **10.116310160427808mi planning upper**, below15. Upper uses7:20 work pace and29easy minutes including optional5-minute warmup extension; faster actuals may exceed it. No planned shoe mileage is added. Write only the new November6 run spec/export, preserving prior files. Wednesday bike gains Thursday performance evidence but Friday’s subsequent run is not yet performed; bike duration remains20minutes and settings unchanged.

## 2026-11-06 — confirmed morning recovery and quiet elbows

474. Athlete reports waking well recovered with elbows feeling fine. Under `program/readiness.md` and `program/adjustments.md`, record observed November 6 readiness and Thursday’s next-morning recovery, retaining the previous assumption/report history. Current elbow comfort does not establish symptoms during Thursday’s sets or clear independent ab/overhead limits. Retain the permanent T2-only preacher replacement and its starting prescription; do not restore standard cable curls or impose a new biceps hold.

Friday remains prescription `hybrid-2026-10-26-fri-intervals-473`: 10 minutes easy warmup (up to 5 extra if needed), 3×6 minutes at 7:25/mi, two 2-minute easy recoveries, 10 minutes easy cooldown, final RPE ≤7. Update its readiness basis to observed good and promote the preview labels to today; keep the dose, Watch export, progression counters and source-use records unchanged. This recovery follow-up does not complete Friday or generate Saturday. Live calendar is November 6; Stage B, W2 completed sessions/sets and all performed actuals/mileage remain unchanged.

## 2026-11-06 — swap Friday and Saturday

475. Athlete requests **“Swap today and tomorrow’s workout.”** New York date is November 6. Apply a one-time override: Saturday’s Delts/arms B + bike moves to **Friday November 6**; Friday’s longer intervals move to **Saturday November 7**. Sunday November 8 legs remain scheduled, and the regular weekday template resumes. Persist this override in block state so automatic next-workout generation after today’s log selects the moved run, not a duplicate Saturday lift. Keep S1–S6, Saturday cycling and Friday running progression identities; log actual calendar dates. This explicitly overrides weekday placement only. There is no same-day run/lift, direct leg/calf work before the moved run, or direct triceps the day before incline.

**November 6 — W2 Delts/arms B + bike**, prescription `hybrid-2026-10-26-sat-delts-arms-b-475`, Stage B, **11 sets**:

| Slot | Exercise | Sets × reps | Load | RIR | Rest |
|---|---|---|---|---|---|
| S1 | DB lateral raise | 3×12–20 | 35 lb | 3 | 2 min |
| S2 | Incline DB curl | 2×8–12 | 25 lb | 3 | 2 min |
| S3 | Cable pushdown | 2×10–15 | 50 lb starting | 3 | 2 min |
| S4 | Reverse pec deck | 2×12–20 | 145 lb | 3 | 2 min |
| S5 | Cable reverse curl | 1×15–20 | Calibrate | 3–4 | 2 min |
| S6 | Cable wrist curl | 1×15–20 | Calibrate | 3–4 | 2 min |

October 31 same-slot actuals at RIR 3: S1 35×15/12, S2 25×9, S4 145×15. Hold these loads while applying achieved Stage-B sets under `program/ramp-and-return.md`. S3’s 50 lb start is the existing athlete-requested overhead replacement; T5 November 5 50×15/10 at RIR 3 is a separate-slot reference only. Neither forearm slot has a performed baseline; calibrate one comfortable set each under `program/saturday.md`. Only T2 standard cable curls were replaced with preacher; S5/S6 remain unchanged. Current elbows are quiet and the biceps maintenance hold remains released. Existing symptom/loading restrictions persist.

Bike **after lifting: 20 minutes, RPE 3 (2–4 acceptable)**. October 31 actual 20:17 at RPE 2–3 and its accepted subsequent-response review support holding the dose at the W2 ceiling. Saved settings: **seat −2 (possibly −1), handle +3, height 9 (possibly 9.5)**. No new HR/power target. Today’s recovery is observed good under #474.

**November 7 — W2 longer intervals**, prescription `hybrid-2026-10-26-fri-intervals-475`, reschedules #473 without changing dose: **10 minutes easy warmup** (up to 5 extra if needed), **3×6 minutes at 7:25/mi**, **two 2-minute easy recoveries between reps**, **10 minutes easy cooldown**. Build toward RPE 6–7, final **≤7**; 42 minutes planned. Watch guidance stays 7:20–7:30/mi, with faster reps still eligible under the pace-first rule. The newly dated export is `runs/2026-11-07.workout`; retain the prior November 6 file as issuance history. Tomorrow’s recovery uses the standing good-recovery assumption, not a claimed future observation. Preserve the existing one-hit Friday pace decision and Tuesday’s separate earned step.

This is scheduling/prescription only: no completed session, exposure, qualification, source-use award or shoe mileage is added. W2 remains four completed sessions and 44 known lifting sets; projected maximum remains 68. Weekly running estimate remains 9.500495703899537 mi, planning upper 10.116310160427808 mi, below 15. Current dashboard shows the moved lift/bike; the week view shows the moved run tomorrow.

## 2026-11-06 — log moved delts and arms B; publish Saturday run

476. Log the moved Friday delts/arms B against #475: S1 35×12/12/13; S2 25×8/9; S3 pushdown 50×10/10; S4 reverse pec deck 145×12, all RIR 3. S5 cable reverse curl and S6 cable wrist curl each 25×15 with **RIR 10+**, explicitly corrected by the session note from pasted RIR 3. Ten known sets; second S4 set unreported and clarification requested. Preserve the original 11-set prescription and the S-slot identities. Add bike 20 minutes with reported Z2, leaving numeric effort/HR/power unknown. W2 becomes five logged sessions, 54 known lifting sets and 40 bike minutes; no early week completion or stage advancement.

Under `program/lift-progression.md` and `program/ramp-and-return.md`, establish the new S3 pushdown 50 lb and S5/S6 cable settings 25 lb without ordinary Stage-B progression credit. S1/S2/S4 raw exposures become two; S3/S5/S6 become one. S4’s single reported set cannot establish a full-dose comparison or decline. Respect the explicit slow-progression preference: repeat each forearm at **one 25×15**, ample reserve (at least 4 RIR; more is acceptable), then review comfort before gradual rep increases. Do not recalibrate sharply upward to chase 3–4 RIR, assume current pain from concern, or authorize two sets. No fixed waiting period or generalized biceps restriction is added.

Per `program/readiness.md` and the #475 schedule override, publish the already-issued **Saturday November 7 run**, prescription `hybrid-2026-10-26-fri-intervals-475`: **10 minutes easy warmup** (up to 5 extra if needed), **3×6 minutes at 7:25/mi**, **two 2-minute easy recoveries between reps**, **10 minutes easy cooldown**, final **RPE ≤7**. Planned duration 42 minutes; Watch guidance remains 7:20–7:30/mi with faster reps still eligible. Retain the existing November 7 Watch file and independent Friday running track. This log supplies no new run hit, pace headroom, source-use event or mileage; Tuesday’s earned step remains separate. Weekly running estimate 9.500495703899537 mi, planning upper 10.116310160427808 mi, below 15.

Generation occurs Friday evening in New York; live date stays November 6 and Saturday is a preview. Recovery is assumed good for tomorrow, with actual next-day recovery unknown. Mark the moved lifting/bike session done, retain Saturday run as unperformed and Sunday legs unchanged; do not generate another Saturday lift.

## 2026-11-06 — raise saved bike seat height

477. Apply the athlete’s requested seat height **about 10** for the next bike session, replacing 9 / possibly 9.5 in the shared equipment settings. Preserve the approximate wording, the prior setup snapshot, seat position −2 (possibly −1) and handle +3. This updates setup only; no completed setting, new ride, progression credit or workout-generation event is inferred. The active November 7 run preview and completed-session records stay intact.

## 2026-11-07 — confirm elbow response and publish today’s moved run

478. Athlete asks to generate today and reports no elbow issues from yesterday. Update the November 6 session response and forearm introduction records, preserving the earlier concern and deliberately easy 25×15 at RIR 10+. Keep the athlete-requested slow progression and next one-set 25×15 dose; no automatic load or set increase, new biceps hold, or reversal of ongoing exercise replacements. The second reverse-pec-deck set remains unreported. General recovery remains assumed good under `program/readiness.md`, not an observed metric.

Today is **Saturday November 7**, the longer run moved from Friday by #475. Promote the existing preview to the current day, retaining prescription `hybrid-2026-10-26-fri-intervals-475`: **10 minutes easy warmup** (up to 5 extra if needed), **3×6 minutes at 7:25/mi**, **two 2-minute easy jog/walk recoveries between reps**, **10 minutes easy cooldown**. Build toward RPE 6–7; final **≤7**. Planned duration **42 minutes**; Watch guidance 7:20–7:30/mi, faster reps still eligible. Reuse the unchanged `runs/2026-11-07.workout`.

Under `program/run-progression.md`, October 30 remains one qualifying Friday-track hit: 7:27/7:13/7:16 at RPE 5/6/7 against 7:25, no all-rep headroom and no comfortable-effort or second-hit route. No new run actual justifies a changed pace/minute dose. Preserve Tuesday’s separate earned step, all counters/source use, shoe mileage and the unchanged weekly estimate 9.500495703899537 mi / planning upper 10.116310160427808 mi, below 15. No completed November 7 run or new lifting exposure is inferred. Sunday legs remain scheduled; W2 stays in progress at Stage B with 54 known lifting sets and 40 bike minutes.

## 2026-11-07 — log moved run, award pace increase and generate Sunday

479. Log November 7 under the Friday running track and original #475 prescription: **3×6 at 7:10/6:58/6:56, RPE 6/7/7**, two displayed 2-minute recoveries, 10-minute warmup/cooldown plus 15 seconds open. Athlete confirms **5.1 mi in Evo SLs**, now the sole current pair. Keep the completed Watch file unchanged. Segment-time total 42:15 and HR-zone total 42:07 stay distinct; do not invent pauses or precise summary duration.

Apply `program/run-progression.md` and the standing recovery default: **hit 2/misses 0**, no comfortable tag. Slowest rep 430 versus original target 445 yields 15 seconds of headroom; bounded step `min(15, 5×floor(15/5)) = 15`. Earn **next Friday November 13: 3×6 at 7:10/mi**, same 18 work minutes and effort cap 7. Headroom route wins without stacking the two-hit route. Keep current normal target 445, hit count 2 and source unconsumed until that changed prescription is actually issued; no future run/Watch file is generated by this Sunday-generation step. Tuesday’s independent earned step remains unchanged.

Confirmed W2 mileage **4.25 + 5.1 = 9.35 mi**, below 15; Evo SL tracked total also9.35. Add the session once, retain all earlier shoe additions and the Vomero estimate/range. Record Evo as sole current pair and Vomero as inactive; no disposal story or mileage transfer. Reconcile Wednesday bike’s existing subsequent lifting/run review and the moved Saturday bike’s subsequent run response; Sunday lifting is still unperformed and bike duration remains20minutes.

Automatically generate **Sunday November 8 — Legs, bodyweight abs + calves preview**, prescription `hybrid-2026-10-26-sun-legs-479`, **13 Stage-B sets**:

| Slot | Exercise | Sets × reps | Load | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | 2×10–15 | BW | ≥3 | 2 min |
| L2 | Leg-press calf raise | 3×10–15 | 365 lb | 3 | 2 min |
| L3 | Hack squat | 2×6–10 | 95 lb | 3 | 2–3 min |
| L4 | Seated leg curl | 2×8–12 | 100 lb starting | 3 | 2 min |
| L5 | Leg extension | 2×10–15 | 100 lb | 3 | 2 min |
| L6 | 45-degree back extension | 2×8–12 | 25 lb | 3 | 2 min |

November 1 same-slot evidence: BW15/15; calf365×12/15; hack95×6/7; curl85×12RIR5 then100×10RIR3; extension100×15/15 atRIR3/5; back25×12RIR3. Hold suitable loads during the ramp; additional calf/back sets follow achieved StageB. The100lb leg-curl start is calibrated from one demonstrated set, so later sets may need adjustment. Keep L1’s BW/two-set/≥3RIR restriction after the prior original-site sensation; general recovery and quiet elbows do not establish loaded-ab tolerance.

W2 now has six completed sessions,54known lifting sets,40bike minutes and30running work minutes; Sunday is not complete and StageB does not advance yet. The second November6 S4 set remains unreported. Mark the two-day swap completed, resume the normal Sunday schedule, and keep live date November7 while presenting November8 as a preview.

## 2026-11-08 — publish Sunday legs as today’s workout

480. Athlete requests **“Generate Sunday.”** Local date is November 8. Promote #479’s Sunday preview to the current-day workout, retaining prescription `hybrid-2026-10-26-sun-legs-479`: BW decline crunch2×10–15 at≥3RIR; leg-press calf365lb3×10–15; hack95lb2×6–10; seated curl100lb starting2×8–12; extension100lb2×10–15; back extension25lb2×8–12. Other work targets3RIR; rest2min, or2–3min for hack. **13 Stage-B sets**, no cardio.

Keep November1-supported loads and the calibrated100lb leg-curl start; only one100lb set has been demonstrated, so later-set effort governs. StageB adds the calf/back sets and earns no ordinary loading credit. Bodyweight-only ab limits persist. Use the standing good-recovery assumption under `program/readiness.md`, without inventing a next-day run-recovery or symptom report. No new actuals, exposures, run-credit consumption, shoe mileage or completed week; stage review follows the completed Sunday log. Update live date and both dashboard labels together.

## 2026-11-08 — log Sunday, review W2 and generate Monday

481. Log all 13 Sunday sets against #479 at RIR 3: BW crunch 15/15; calf 365×14/15/12; hack 95×6/10; seated curl 100×12/12; extension 100×15/15; back 25×12/12. Interpret pasted “starting” as prescription text, not an unknown load. Preserve independent actuals/exposures and hold suitable loads under the ramp rules; ceiling reps do not earn ordinary increases. New BW exposure does not clear the ab-loading gate.

Under `program/ramp-and-return.md` and `program/readiness.md`, completed W2 is manageable on actual performance and the standing recovery assumption: seven sessions, 67 known lifting sets, 40 bike minutes, 30 run work minutes, 9.35 mi; stable/improved priority performance, latest quiet elbow response, no unresolved decline/global fatigue. One second S4 accessory set remains unreported. Documented judgment: that isolated uncertainty is not material missing performance for this overall week review; retain the unknown without inventing full-dose adherence. Advance one stage **B→C for November 9**, preserve local limits and record last tolerated B.

**Monday November 9 — Upper A preview**, prescription `hybrid-2026-10-26-mon-upper-a-481`, **18 effective Stage C sets**:

| Slot | Exercise | Sets×reps | Load | RIR | Rest |
| --- | --- | --- | --- | --- | --- |
| M1a | Incline barbell bench — top | 1×4–6 | 145 lb | 2–3 | 3–4 min |
| M1b | Incline barbell bench — back-offs | 2×6–8 | 135 lb | 2–3 | 3–4 min |
| M2 | Incline DB curl | 2×8–12 | 22.5 lb | 2–3 | 2 min |
| M3 | DB lateral raise | 4×12–20 | 35 lb | 2–3 | 2 min |
| M4 | Cable pushdown | 3×10–15 | 50 lb | 2–3 | 2 min |
| M5 | Lat pulldown | 2×8–12 | 155 lb starting | 3 | 2–3 min |
| M6 | Decline crunch — bodyweight | 2×10–15 | BW | ≥3 | 2 min |
| M7 | Chest-supported row | 2×8–12 | 70 lb | 2–3 | 2–3 min |

Use November 2 same-slot actuals. M3 adds its fourth set and M4 its third; keep 145/135/22.5/35/50/70 working loads. M5’s saved 155 lb effort calibration follows 160×9 RIR 3/×8 RIR 1; use the next lower available setting if 155 is unavailable, while actual 160 remains historical until the new load is performed. Row 70×8/8 RIR 2 fits 2–3 RIR and needs no invented reduction. M6’s persistent BW/two-set cap overrides the Stage C three-set baseline; no loaded abs or failure sets.

Generate W3 week preview with 82 effective sets after ab caps. Earned Tuesday 3×4 at 6:40 and Friday 3×6 at 7:10 remain queued, with 20-minute bikes. Do not consume run sources or change current normal targets merely to populate the week overview; recheck mileage/restrictions when each run is issued. Live date/calendar stays Sunday November 8/W2; no W3 work is completed. Dashboard history includes the Sunday actuals before replacing the daily view with Monday.

## 2026-11-09 — permanent Friday lifting and Saturday running

482. Athlete requests the Friday/Saturday swap for **all future weeks**. Make **Friday delts/arms B + bike** and **Saturday longer intervals** the standing schedule, first applying November 13–14. Retain this weekday preference for future block reviews; the current block still ends January 3 and no next-block workout is created automatically. Monday Upper A, Tuesday intervals, Wednesday delts/arms A + bike, Thursday Upper B and Sunday legs retain their days.

Record the effective recurring schedule in block state. Explicit dated overrides take precedence; the completed November 6–7 swap stays historical. Keep S1–S6, `program/saturday.md`, `cycling.saturday` and `running.friday` as stable identities so actuals, loads, exposure counts and progression sources remain attached to the same sessions. Update active day labels/rules and the dashboard’s S-slot working-load heading to Friday.

Move the already-earned longer-run action from November 13 to **Saturday November 14: 3×6 at 7:10/mi**, final RPE cap 7, with two 2-minute recoveries. Its original decision #479, source evidence and unconsumed status remain. This scheduling change awards no extra pace, minutes or sets. W3 still plans **82 lifting sets**, **40 bike minutes** and **30 running work minutes**; whole-week mileage estimates are unchanged. No future Watch file is created before that run is formally prescribed.

Optional 5Ks follow Saturday: early W3/W4 opportunities become November 14/21, default W5 becomes November 28, and W10 becomes January 2. Existing selection/eligibility and Wednesday calf-omission rules persist; no test is newly selected or attempted. The Friday arm session has no direct leg/calf work before Saturday running, and its triceps are not the day before incline. Sunday legs remain in place.

Refresh the live date to Monday November 9/W3 and display the already-issued 18-set Monday prescription `hybrid-2026-10-26-mon-upper-a-481` as current. Its exercises, loads, sets, effort and rest are unchanged; the schedule request reports no new actuals, recovery or injury clearance. Preserve prior history and publish the updated current/week views.

## 2026-11-09 — log Upper A and generate Tuesday intervals

483. Log all **18 Stage-C Monday sets** against prescription #481: top incline 145×6 at RIR 3; back-offs 135×8/8 at RIR 3; curl 22.5×11/10 at RIR 3; laterals 35×12/12/12/12 at RIR 3/3/3/2; pushdown 50×12/12/11 at RIR 3/2/2; pulldown 160×8/8 at RIR 3; BW crunch 15/15 at RIR 5/3; row 70×8/8 at RIR 3. All reps/effort fit their targets. Record 160 lb M5 as a deviation from the original 155 lb start; retain 160 because both actual sets now meet RIR 3, superseding the pending reduction. Preserve all independent actuals, former exercises and raw exposure counts. No ordinary ramp progression, plateau, new injury clearance or Stage-D advancement. The prior discussion of the ramp rule did not amend it.

Under the standing auto-next and recovery directive, generate **W3 Tuesday November 10 — Intervals, preview**, prescription `hybrid-2026-10-26-tue-intervals-483`. It remains Monday November 9 in New York. Monday is completed; Tuesday is unperformed.

- Warmup: **10 minutes easy**, with up to 5 extra if needed.
- Work: **3×4 minutes at 6:40/mi**.
- Recovery: **3 minutes easy jog/walk between reps only**, two recoveries.
- Cooldown: **10 minutes easy**.
- **38 minutes total; 12 work minutes; final-rep RPE ≤8.** Watch pace-alert range 6:35–6:45/mi; alerts are pacing guides.

Apply the saved November 3 source: original 6:50 target, work paces 6:28/6:37/6:31, RPE 5/6/7. Slowest 6:37 gives 13 s/mi headroom, rounded down to **10 s/mi faster** under the pace-first directive. Mark that source used once before changing the normal target from 410 to 400 s/mi, and reset counts/comfortable credit for the changed prescription. Preserve prior actuals, original target, prior hit count and last successful normal dose. No fourth rep, stacked two-hit award or new performance credit. Recovery uses the athlete’s default; local restrictions remain.

W3 full-week estimate **10.193980848153215 mi**, upper planning estimate **11.422784810126583 mi**, below 15: Tuesday at 6:40 plus 26 easy minutes, prospective Saturday at 7:10 plus 24 easy minutes; easy estimate 8:30/mi. Upper uses 5 s/mi faster alert boundaries and five extra warmup minutes per run. Saturday’s independent source and queued November 14 prescription remain unused. No mileage or shoe total changes. Preserve the permanent Friday lift/bike and Saturday run schedule. Save/decode-check `runs/2026-11-10.workout` from its text specification and publish the Tuesday preview, Monday history and week view.

## 2026-11-10 — log Tuesday intervals and generate Wednesday

484. Log `hybrid-2026-10-26-w3-tue-2026-11-10` against original prescription `hybrid-2026-10-26-tue-intervals-483`: three 4-minute reps at **6:44/6:35/6:31 per mile**, athlete RPE **7/8/8**, two displayed 3-minute recoveries, 10-minute warmup and 10-minute cooldown. Preserve screenshot metrics and the difference between 38:00 summed interval time and 38:01 summed HR-zone time; no exact elapsed duration, maximum HR or extra interval pause is invented. Athlete confirms **4.43 mi**; use the previously established sole-current Evo SL attribution and add once, **9.35→13.78 mi**. Rounded segment distances sum to 4.42 and do not replace the confirmed total.

Classify **Tuesday hit 1 at the new 6:40 target**, with ordinary recovery assumed under #471. All work paces satisfy ≤405 s/mi: 404/395/391; the first rep is inside the allowed 5-second slow tolerance. Final RPE 8 meets the cap. Preserve the already-consumed November 3 pace source and all previous actuals. Slowest-rep headroom is 400−404 = −4 s/mi, final RPE 8 exceeds the comfortable threshold 6, and this is only one hit at the changed target. The minute-increase threshold is final RPE ≤7. Therefore **hold next Tuesday November 17 at 3×4 at 6:40**, without slowing it or adding a fourth rep. Saturday’s independent earned November 14 step remains queued and unconsumed.

Generate **W3 Wednesday November 11 — Delts/arms A + bike, preview**, prescription `hybrid-2026-10-26-wed-delts-arms-a-484`, using Stage C and assumed ordinary recovery. Live date remains Tuesday November 10 in New York; completed work is Monday/Tuesday only.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| WE1 | DB lateral raise | 35 lb | 4×12–20 | 2–3 | 2 min |
| WE2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | 3 | 2 min |
| WE3 | Reverse pec deck | 145 lb | 2×12–20 | 2–3 | 2 min |
| WE4 | Rope cable hammer curl | 50 lb | 2×10–15 | 3 | 2 min |
| WE5 | Leg-press calf raise | 365 lb | 4×10–15 | 2–3 | 2 min |

**14 working sets**, counting unilateral sets once, followed by **20 minutes bike at RPE 3 (2–4 acceptable)**. Saved settings: height about 10, seat −2 (possibly −1), handle +3. No Watch file for cycling.

Use November 4 same-slot actuals. WE1/WE5 gain their fourth sets under Stage C. WE2/WE4 restore the second sets authorized in #470 after symptom-free working curls; prescribe rep ranges and retain 3 RIR for this first two-set exposure. This fits Stage C and does not reinstate the released maintenance hold. Hold all established weights; WE4’s prior 16 reps earn no ramp load increase. Reverse pec deck remains two sets. No W3 test was selected, so calves remain. No new lift actuals, raw exposures, stage advancement, symptom clearance or ab-loading changes.

W3 now records two completed sessions, **18 lifting sets, 12 running work minutes and 4.43 confirmed miles**. Including Saturday’s queued dose, planned week mileage is **9.76515731874145 mi**, upper planning estimate **10.382941176470588 mi**, below 15. Current-stage weekly lifting plan remains 82 sets; Friday lifting/Saturday running preference persists. Refresh the daily/week dashboard and preserve all prior Watch files and history.

## 2026-11-11 — log Wednesday and generate Thursday

485. Log `hybrid-2026-10-26-w3-wed-2026-11-11` against original `hybrid-2026-10-26-wed-delts-arms-a-484`: **14 sets**, preserving all loads/reps/RIR. Wednesday raw exposures become 3 each; no ordinary Stage-C progression or plateau credit. WE2 **90×8 at RIR 1 / 75×9 at RIR 3** is a recorded load/effort deviation, not a 90 lb promotion. Keep 75 lb with minimum 3 RIR for the next preacher exposure. The first lateral set at RIR 4 had extra reserve. All sets/reps are recorded; not all effort targets matched.

Log bike **20:25 (1225 seconds)** at **130 W average**, HR **145**, displayed Apple effort **4 Moderate**, 231 active/263 total calories. Zones: 89/1081/38/0/0 seconds; summed 1208 seconds leaves 17 seconds outside displayed zone totals. Athlete numeric RPE remains unknown; chart axis 154 is not a measured peak. Keep the ordinary dose and last tolerated duration at **20 minutes**; no 25-minute award. Subsequent lifting/run performance has not occurred. Preserve prior cycling snapshots, settings and both running tracks.

Apply the standing good-recovery assumption, without inventing an observed recovery or symptom response. Keep the ab cap, forearm caution and authorized exercise replacements. The targeted elbow question is pending; the RIR-1 set alone does not diagnose a recurrence or reinstate the old broad biceps hold.

Generate **W3 Thursday November 12 — Upper B, preview**, `hybrid-2026-10-26-thu-upper-b-485`, at Stage C. Live calendar stays November 11 in New York.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench | 135 lb | 3×6–8 | 2–3 | 3 min |
| T2 | Unilateral machine preacher curl | 75 lb starting | 2×8–12 per arm | ≥3 | 2 min |
| T3 | DB lateral raise | 35 lb | 4×12–20 | 2–3 | 2 min |
| T4 | Pull-up | BW (0 lb added) | 2×6–12 | 2–3 | 2–3 min |
| T5 | Cable pushdown | 50 lb | 3×10–15 | 2–3 | 2 min |
| T6 | Seated cable row | 120 lb | 2×8–12 | 2–3 | 2–3 min |
| T7 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| T8 | Straight-arm cable pulldown | 50 lb | 2×10–15 | 2–3 | 2 min |

**20 sets**, no cardio. T3 gains the fourth lateral set; T5 gains the third pushdown set compared with November 5. T1 stays 135 lb despite 8/8/8 at RIR 3, under the unchanged [ramp rule](../program/ramp-and-return.md); no authorized rule amendment. Other loads hold against November 5 same-slot evidence.
T2 starts the already-authorized standard-cable-curl replacement. November 11 WE2 75×9 at RIR 3 supports the 75 lb starting reference; 90×8 at RIR 1 does not. Lower load if needed to preserve 8–12 per arm and at least 3 RIR; reduce or omit aggravating work. T2 remains `prescribed_unvalidated`, `last_actual:null`, zero new exposures/credit. Preserve the former cable actuals in exercise history; no WE2 or former-cable credit transfers. Hammer/reverse/wrist/incline variations are unchanged.
W3 remains in progress: **3 completed sessions, 32 lifting sets, 12 run work minutes, 4.43 confirmed run miles and 20:25 cycling**. Stage C is not yet a completed manageable week. Full-week plan remains 82 lifting sets and 40 prescribed bike minutes; actual cycling is separate. Preserve Friday lifting/Saturday running, queued Saturday 7:10 target and source, next Tuesday 6:40 hold, mileage estimates 9.76515731874145/10.382941176470588, Evo SL 13.78 miles and all Watch files. Refresh daily/week/history caches, then verify and publish.

## 2026-11-11 — confirm elbow comfort and retain Thursday

486. Athlete answers the targeted November 11 preacher-curl during/after question: **“Ya elbows were perfect today.”** Record elbow comfort during and after the completed Wednesday session, including the 90 lb set, and resolve that pending question. Keep the prior broad biceps hold released and the ongoing T2-only standard-cable-curl replacement active. This is symptom evidence, not an observed next-morning recovery report or ab/Achilles clearance.

Retain Thursday November 12 Upper B prescription `hybrid-2026-10-26-thu-upper-b-485` exactly: **20 sets**, preacher **75 lb starting, 2×8–12 per arm at ≥3 RIR**. The painless 90×8 set still reached RIR 1 instead of prescribed 3; 75×9 at RIR 3 supports the working load. The unchanged Stage-C ramp rule grants no ordinary load progression. T2 stays unperformed and independent; no extra session/exposure, stage advance or schedule advance. Keep the live local date November 11 and Thursday preview. Reconcile current symptom state and dashboard notes; preserve all actual sets, running/cycling/shoe records, other restrictions and original historical entries. Publish the follow-up.

## 2026-11-12 — log Thursday and generate Friday

487. Log `hybrid-2026-10-26-w3-thu-2026-11-12` against original `hybrid-2026-10-26-thu-upper-b-485`: **20 sets, all in range at RIR 3**. Preserve actual 75 lb on both preacher sets despite the pasted “starting” label. First T2 preacher exposure establishes that load independently; retain former cable actuals, WE2 history and zero ordinary ramp credit. T1/T3/T4/T5/T6/T8 raw exposures become 3, T2 becomes 1, T7 substitute becomes 2. No actual set, exposure or credit is added to Friday slots.

Same-slot comparison to November 5: incline135×8/8/8 repeats; pull-ups9/9→10/10 and row8/9→9/10 improve at equal load/RIR. Fourth lateral and third pushdown sets complete the Stage-C dose. Hold suitable weights under [unchanged ramp rules](../program/ramp-and-return.md); no ordinary loading/plateau credit or early Stage D. BW15/12 remains within existing ab limits. Current symptom response is unreported; November 11 elbow comfort stays dated and ordinary recovery is assumed under #471.

Generate **Friday November 13 — Delts/arms B + bike, preview**, `hybrid-2026-10-26-fri-delts-arms-b-487`. Live local date stays Thursday November 12. Friday uses the permanent schedule and legacy S1–S6/cycling.saturday identities; Saturday remains the longer run.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| S1 | DB lateral raise | 35 lb | 4×12–20 | 2–3 | 2 min |
| S2 | Incline DB curl | 25 lb | 2×8–12 | 2–3 | 2 min |
| S3 | Cable pushdown | 50 lb | 3×10–15 | 2–3 | 2 min |
| S4 | Reverse pec deck | 145 lb | 2×12–20 | 2–3 | 2 min |
| S5 | Cable reverse curl | 25 lb | 1×15 | ≥4 | 2 min |
| S6 | Cable wrist curl | 25 lb | 1×15 | ≥4 | 2 min |

**13 lifting sets** followed by **20 minutes bike at RPE 3 (2–4 acceptable)**. Saved settings: height about10; seat−2(possibly−1); handle+3. No calves in this session and no Watch file for bike.

Use November 6 same-slot actuals: add fourth S1 lateral and third S3 pushdown sets under Stage C; hold35/25/50/145lb core loads. S4 second November6 set remains unreported, not skipped/completed or a decline. Repeat S5/S6 one25×15 at≥4RIR per the saved slow-progression preference despite priorRIR10+. No two-set forearm eligibility, automatic load jump or change to curl variants.

Thursday provides acceptable subsequent lifting performance after Wednesday cycling; Saturday November14 running remains unperformed and its validation pending. This does not block the established20-minute dose or authorize25minutes. Preserve all cycling actuals/settings and both running tracks, including queued Saturday7:10 and next Tuesday6:40. W3 now has **4 completed sessions, 52 lifting sets, 12 run work minutes, 4.43 confirmed run miles and 20:25 cycling**, with three sessions left. Full-week plan remains82sets/40prescribedbike minutes. Mileage estimates and shoe totals are unchanged. Refresh and publish daily/week/history caches.

## 2026-11-13 — Friday workout confirmed for today

488. Athlete requests “generate today.” Resolve today as **Friday November 13, America/New_York**. Review and retain prescription `hybrid-2026-10-26-fri-delts-arms-b-487` from #487; remove the preview label and mark Friday **today**, not completed. Keep the same prescription ID and exact dose so an existing logging draft still matches.

**13 sets**, rest **2 minutes** throughout: DB lateral raise **35 lb, 4×12–20**; incline DB curl **25 lb, 2×8–12**; cable pushdown **50 lb, 3×10–15**; reverse pec deck **145 lb, 2×12–20**, all at **2–3 RIR**. Cable reverse curl and wrist curl each **25 lb, 1×15, ≥4 RIR**, preserving the requested deliberately easy dose. **Bike 20 minutes after lifting, RPE 3 (2–4 acceptable)**. Saved settings: height about10, seat−2(possibly−1), handle+3.

No new actuals or symptom report changes #487’s assessment: same-slot November6 loads remain suitable, Stage C supplies the fourth lateral/third pushdown sets, and ordinary recovery uses the standing assumption. The unreported November6 S4 second set stays unknown; current local limits and prior symptom evidence remain. No exposure, credit, stage, completed-session count, bike actual, shoe mileage or run progression changes. Saturday remains the longer run. Refresh and publish current-day dashboard/state; preserve all completed history.

## 2026-11-13 — log Friday lifting and rowing; generate Saturday

489. Log `hybrid-2026-10-26-w3-fri-2026-11-13` against original `hybrid-2026-10-26-fri-delts-arms-b-487`: **13 lifting sets**. Preserve S1 RIR4/3/3/3; S2 actual**27.5×8/8 at RIR2**, S3**50×10/10/10 at RIR3**, S4**145×15/15 at RIR3**, S5/S6**27.5×15 at RIR4**. Original prescribed S2/S5/S6 loads were25lb. The heavier actuals fit rep/effort targets, so retain27.5 as a demonstrated reference rather than awarding progression. Hold other loads; forearms remain one15-rep set each at≥4RIR with no further load/rep increase now. No ordinary Stage-C loading/qualification/plateau credit. Raw exposures become S1/S2/S4=3, S3/S5/S6=2. November6’s unreported second S4 set remains unknown.

Record **20 minutes rowing**, average display **2:27.3**, in place of the planned20-minute bike. Pace denominator, RPE and current elbow response are unconfirmed; targeted clarification asked once. Keep cycling’s latest actual and last-tolerated20-minute dose intact. Rowing is separate workload, not bike completion/tolerance, shoe mileage or a permanent replacement. Use the standing good-recovery assumption without inventing observed recovery or injury clearance.

Generate **Saturday November14 — Longer intervals, preview**, prescription `hybrid-2026-10-26-sat-intervals-489`:

- Warmup: **10 minutes easy**;8:30–9:30/mi is a guide, slower is fine; up to5 extra minutes if needed.
- Work: **3×6 minutes at7:10/mi**.
- Recovery: **2 minutes easy jog/walk between reps only**, two recoveries.
- Cooldown: **10 minutes easy**.
- **42 minutes total,18 work minutes; final-rep RPE≤7.** Watch pace alerts7:05–7:15/mi guide pacing; faster reps can still count.

Apply the queued November7 source once: target7:25, actual7:10/6:58/6:56, RPE6/7/7. Slowest-rep headroom445−430=**15s/mi** earns the bounded15-second step under the pace-first rule. Mark source consumed before the changed exposure; normal target445→430seconds, hit/miss counters reset for the new target, and work stays18minutes. No stacked two-hit award, minute increase, Saturday actual or new source credit. Preserve last successful actual at its original target and keep Tuesday’s independent6:40 state unchanged. No early test, return or global-fatigue restriction applies.

W3 full-week running estimate **9.76515731874145mi**, upper **10.382941176470588mi**, below15: confirmed Tuesday4.43mi plus Saturday18work minutes at7:10 and24easy minutes at8:30; upper uses work at7:05 and five extra warmup minutes. Rowing adds no running/shoe miles. W3 now records **5 completed sessions,65 lifting sets,12 running work minutes,4.43 confirmed miles,20:25 cycling and20:00 rowing**. Saturday and Sunday remain unperformed; live date remains FridayNovember13, stageC and last-toleratedB unchanged. Save/decode-check the November14 Watch file, refresh daily/week/history and publish.

## 2026-11-14 — Saturday run confirmed for today

490. Athlete requests “Generate today.” Resolve today as **Saturday November 14, America/New_York**. Review and retain prescription `hybrid-2026-10-26-sat-intervals-489`: **10 minutes easy warmup, 3×6 minutes at 7:10/mi, two 2-minute easy recoveries between reps, 10 minutes easy cooldown**. Total **42 minutes**, with **18 work minutes** and final-rep **RPE ≤7**. Up to five extra warmup minutes remain optional; no mandatory HR target.

Remove preview labels, mark Saturday **today** and refresh planning readiness under the standing good-recovery default. No fresh symptom or observed recovery report is supplied. The November 7 pace source was already consumed once in #489 to move 7:25→7:10 while holding work duration; do not reapply it, reset counters again or create a result. Preserve the same prescription ID and Watch file, all actuals/counters/mileage/shoes, Stage C, completed-session counts and local limits. Friday rowing pace unit/RPE/elbow follow-ups remain unanswered; absence of those values is not adverse recovery evidence. Sunday remains upcoming. Publish the current-day dashboard.

## 2026-11-14 — log Saturday under poor recovery; Sunday recovery preview

491. Log `hybrid-2026-10-26-w3-sat-2026-11-14` against original `hybrid-2026-10-26-sat-intervals-489`: **3×6 minutes at7:13/7:06/7:06**, two2-minute recoveries,10-minute warmup/cooldown, plus15seconds open. Screenshot interval duration**42:15**; HR zones total**42:08**, preserved separately. Average HR**168**. FinalRPE and exact summary distance are unreported; ask once. Rounded segments4.98mi plus100ft estimate**4.998939393939394mi**, not a confirmed total. EvoSL remains the standing shoe; save pending mileage without changing its13.78tracked total.

The athlete explicitly reports **very sleep deprived and under-recovered today**. Apply exclusions before pace under [run progression](../program/run-progression.md): **no-count**, not miss or unresolved classification. All paces433/426/426s are≤435s (7:10+5s), but poor recovery blocks credit. Clear hits/misses/comfortable credit without a new award; preserve the normal430s/18min/3×6 dose and already-consumed November7 award. Do not invent poor next-day strikes, persistent global fatigue, illness or a fixed return protocol from this isolated current-day report. Wednesday bike’s subsequent-run result is completed but cannot validate clean tolerance while recovery is poor; no duration increase.

Generate **Sunday November15 — Recovery/rest, preview**, `hybrid-2026-10-26-sun-recovery-491`: **no programmed lifting or cardio**. Hold the planned17-set leg increase while the latest explicit readiness is poor. Sunday itself is not yet observed poor or marked skipped/rest-completed. A report of improved sleep, alertness and recovery can revise the provisional plan promptly. This is an acute adjustment, not seven-day OptionC or a stage rollback; StageC and the normal recurring schedule remain saved. Hold further increases while the acute exception is active, and leave W3 manageability unresolved until recovery and remaining work are reviewed.

W3 now has**6completed sessions,65lifting sets,30run work minutes,20:25cycling and20:00rowing**. Confirmed run mileage stays4.43; estimated completed mileage is**9.428939393939395mi** pending Saturday confirmation. Keep every prior lift actual, Watch file, Tuesday result and local injury limit intact. Refresh recovery/block/shoe-pending state and daily/week dashboard together, then publish.

## 2026-11-14 — confirm Saturday measurements and mileage

492. Athlete confirms **distance5.01mi, RPE7/7/7** for `hybrid-2026-10-26-w3-sat-2026-11-14`. Update the existing run and both current Wednesday-bike subsequent-run evidence copies, without another session/exposure. Pace and effort limits both passed; retain **no-count** because the prior poor-current-recovery report remains active. No new hit/miss, credit, source consumption, normal-dose change or next-day poor-recovery strike.

Resolve only the Saturday measurement question and pending shoe addition. Evo SL **13.78+5.01=18.79mi**, added once by sessionID; W3 confirmed running **4.43+5.01=9.44mi**. Preserve the rounded-segment estimate separately and all other shoe/actual histories. Keep Sunday preview `hybrid-2026-10-26-sun-recovery-491`, null lifting/cardio, and the acute recovery override unchanged. Refresh and publish dashboard mileage/effort details; no new recovery report or stage advance.

## 2026-11-15 — restore normal Sunday evening leg workout

493. Athlete reports a wearable recovery score **2 versus usual 6–8**, with only an unspecified HR metric off, then explicitly expects normal training this evening and requests the usual workout. Review #491’s provisional rest under [readiness](../program/readiness.md). Replace it with **Sunday November 15 — Legs, bodyweight abs + calves**, prescription `hybrid-2026-10-26-sun-legs-493`, for this evening. It is current-day planned work, not a future preview or completed session. This is a prospective readiness expectation, not a measured sleep/HR recovery claim; exact metrics and specific symptom responses remain unknown. No fixed wearable cutoff or persistent global-fatigue trigger is established.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| L2 | Leg-press calf raise | 365 lb | 4×10–15 | 2–3 | 2 min |
| L3 | Hack squat | 95 lb | 3×6–10 | 2–3 | 2–3 min |
| L4 | Seated leg curl | 100 lb | 3×8–12 | 2–3 | 2 min |
| L5 | Leg extension | 100 lb | 3×10–15 | 2–3 | 2 min |
| L6 | 45-degree back extension | 25 lb | 2×8–12 | 2–3 | 2 min |

**17 effective sets.** Same-slot November 8 actuals were BW15/15; calves365×14/15/12; hack95×6/10; curl100×12/12; extension100×15/15; back extension25×12/12, all RIR3. They support holding the established loads. [Stage C](../program/ramp-and-return.md) supplies one extra set each to L2–L5, four more than last Sunday’s13, while L1 stays capped at two and L6 already has its full two. Ramp rep ceilings do not earn ordinary load progression. Keep abs bodyweight-only/≥3RIR and modify any aggravating work; unusual fatigue or symptoms can still reduce the session.

Archive the acute rest hold as reviewed/superseded and update prospective running action to hold its saved normal7:10/mi,18-minute,3×6 dose for the next eligible generation. Saturday’s actuals, no-count classification, zero counters and consumed November7 source remain unchanged; no new hard run or pace/duration award. Tuesday is independent and unchanged. No global fatigue/return protocol starts or clears. Preserve all local injury limits, lift actuals, exposure counts, shoe mileage and completed-session totals.

W3 stays **six completed sessions,65 lifting sets,30 run work minutes,9.44 confirmed miles,20:25 cycling and20:00 rowing** until Sunday is logged. Stage C remains achieved, last-tolerated B and W3 manageable status remain unchanged; this request cannot advance to D. Update current-day block/recovery planning, daily and week caches together, show November8 same-slot actuals alongside logging, and publish.

## 2026-11-15 — log Sunday; close W3 actuals and preview Monday

494. Log `hybrid-2026-10-26-w3-sun-2026-11-15` against `hybrid-2026-10-26-sun-legs-493`: **17StageC sets**. Preserve all actuals: BW15/15RIR5/4; calves380×12/12/10/10RIR3; hack95×6RIR3,115×6RIR3,135×6RIR2; seatedcurl110×8/8/8RIR3/3/2; extension125×15/15/15RIR3; back25×12/12RIR3. All ranges/effort limits met. Original prescribed calves365, hack95, curl100, extension100 and back25 remain historical.

Retain demonstrated full-dose references **calves380, curl110, extension125**, without another increase or ordinary ramp credit. **Hack135 is one demonstrated work set**, not three validated sets: use135starting for the next same-slot calibration at6–10 and prescribed reserve, reducing if later sets cannot meet the floor/effort. Preserve the full95/115/135actual sequence. Hold back25 and BWabs. Raw exposures increment once to4 for L1substitute/L2–L6; no qualification, ordinary comparable anchor or plateau credit. Wednesday calves and all other slots remain independent.

W3actuals now total **7sessions,82lifting sets,30runwork minutes,9.44confirmed miles,20:25cycling and20:00rowing**. Review [ramp eligibility](../program/ramp-and-return.md) against the recent fatigue report: performance is complete and supports normal planning, but the earlier readiness update was prospective and the targeted post-session fatigue/ab/Achilles question remains unanswered. Keep manageability pending, achievedC, last-toleratedB and latestmanageableW2. This is not a failed week, fixed extra week, automatic global-fatigue response or new ordinary-recovery questionnaire. A response can resolve the review promptly. Local ab/Achilles limits remain; no symptom clearance is inferred.

Generate **MondayNovember16 — UpperA, preview**, `hybrid-2026-10-26-mon-upper-a-494`, **18sets**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 145lb | 1×4–6 | 2–3 | 3–4min |
| M1b | Incline barbell bench — back-offs | 135lb | 2×6–8 | 2–3 | 3–4min |
| M2 | Incline DB curl | 22.5lb | 2×8–12 | 2–3 | 2min |
| M3 | DB lateral raise | 35lb | 4×12–20 | 2–3 | 2min |
| M4 | Cable pushdown | 50lb | 3×10–15 | 2–3 | 2min |
| M5 | Lat pulldown | 160lb | 2×8–12 | 2–3 | 2–3min |
| M6 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2min |
| M7 | Chest-supported row | 70lb | 2×8–12 | 2–3 | 2–3min |

Same-slotNov9actuals: incline145×6+135×8/8RIR3; curl22.5×11/10RIR3; laterals35×12/12/12/12RIR3/3/3/2; push50×12/12/11RIR3/2/2; lat160×8/8RIR3; BW15/15RIR5/3; row70×8/8RIR3. These support the held loads; StageC rep ceilings do not earn ordinary load awards. Friday’s27.5curl does not transfer into Monday’s independent slot. No near-failure work or W4heavy single in this preview because normalD eligibility is pending. Preserve its opportunity for review before training rather than declaring a make-up date.

Live calendar remains SundayNov15/W3; next workout/week caches honestly show futureMondayNov16/W4 and upcoming days. Save Sunday in lifting history; no future completion, new run award, shoe mileage or bike dose change. Publish state, actuals and caches together.

## 2026-11-16 — Stage D Upper A and W4 incline single

495. Athlete requests today’s workout and reports **“Recovery is very good.”** Today is **Monday November 16, America/New_York, W4**. Review completed W3: all seven sessions and **82 lifting sets**, including Sunday’s full 17 sets within rep/effort limits. The current report resolves the pending general-fatigue concern; review W3 manageable and advance **C→D**, with last-tolerated stage C. Preserve the earlier poor-sleep/low-score evidence and all actuals. General recovery does not establish specific ab/Achilles/elbow responses, clear the ab-loading gate, or retroactively award Saturday’s no-count run. No global fatigue or return protocol was active.

Supersede unperformed preview `hybrid-2026-10-26-mon-upper-a-494` with current-day `hybrid-2026-10-26-mon-upper-a-495`, **Upper A + incline single**, **18 effective working sets**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — heavy single | 170 lb | 1×1 | 1–2 | 3–4 min |
| M1b | Incline barbell bench — back-offs | 135 lb | 2×6–8 | 2–3 | 3–4 min |
| M2 | Incline DB curl | 22.5 lb | 2×8–12 | 1–2, then 0–1 | 2 min |
| M3 | DB lateral raise | 35 lb | 4×12–20 | Sets 1–3: 1–2; final: 0–1 | 2 min |
| M4 | Cable pushdown | 50 lb | 3×10–15 | Sets 1–2: 2; final: 0–1 | 2 min |
| M5 | Lat pulldown | 160 lb | 2×8–12 | About 2 | 2–3 min |
| M6 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| M7 | Chest-supported row | 70 lb | 2×8–12 | About 2 | 2–3 min |

**Single basis:** November 9 M1a **145×6 at RIR 3** gives `145 × [1 + (6+3)/30] = 188.5 lb` estimated 1RM; `188.5/1.1 = 171.3636…`, rounded down to **170 lb**. Apply [W4 single rules](../program/lift-progression.md#heavy-single) now that normal D is earned, with no active fatigue/return restriction or reported relevant worsening symptoms. Prepare with **bar (45 lb)×10, 85×5, 120×3, 145×1**; warm-up response may lower the single. If 170×1 is **clearly ≥3 RIR**, perform **one further 175×1**, then stop. Target 1–2 RIR. Log every heavy exposure; if both are performed, the first is preparatory and only the final single counts as the working set. Keep the same incline setup. The single replaces only M1a; normal 145 lb/4–6-rep state remains intact, and no single is marked completed.

**Other loads:** November 9 M1b135×8/8; M2 22.5×11/10; M3 35×12/12/12/12; M4 50×12/12/11; M5 160×8/8; M6 BW15/15; M7 70×8/8. These support holding established same-slot loads as effort changes. Back-offs remain135 on single days. Stage C work cannot earn retrospective loading/qualification credit; retain zero counters and establish future normal-stage evidence from performed D work. Only the final M2/M3/M4 sets receive 0–1 targets, with rep ceilings retained. The broad elbow maintenance hold was previously released; unknown Friday symptom details alone do not recreate it. Preserve ongoing overhead/cable-curl substitutions and adjust any aggravating work.

Resolve the general-recovery portion of the Sunday follow-up while retaining unknown local responses and BW/max-two-set/minimum-3-RIR abs. The Thursday preacher minimum-3-RIR and cautious forearm limits persist separately. No new run dose, early test, bike increase, shoe mileage or completed session. Mark Monday today and later dates upcoming; update current state, stage evidence, exact prescription and dashboard together and publish.

## 2026-11-16 — log Monday and generate Tuesday

496. Log `hybrid-2026-10-26-w4-mon-2026-11-16` against original `hybrid-2026-10-26-mon-upper-a-495`, **18 Stage D working sets**. Preserve actuals: single170×1RIR1; back-offs135×8/8RIR3/2; curl22.5×12/11RIR3/0; laterals35×14/14/12/12RIR2/1/2/1; pushdown50×12/10/10RIR2/2/0; pulldown160×8/8RIR2; BWabs15/15RIR5/5; row70×10/8RIR2. Extra reserve on the first curl and abs remains literal, as do RIR0 finals. No optional175 single or preparatory sets are invented.

The **170×1 at RIR1** meets the single target and is stored as a separate heavy exposure. The conditional second attempt required ≥3RIR, so it was not called for. Preserve ordinary M1a145×6RIR3 history, load and progression separately. Raw M1a exposures total4: three ordinary and one single; no ordinary top-set credit from this exposure. All other reported Monday slots increment raw exposures once. No old ramp credit or unmatched-RIR decline comparisons transfer into normal-D evidence.

**M1b earns progression:** both135lb back-offs reached8 withRIR3/2, satisfying the normal-D rule. Next same-slot load is the smallest increment: **137.5lb if +2.5lb total is available; otherwise140lb if +5lb is smallest**. Store the award without treating a higher load as performed or raising the separate top/Thursday slots. Other loaded slots did not reach their ceiling on every set; hold22.5/35/50/160/70 and build reps. BW-ab limits remain independent despite reaching15/15 with reserve. Preserve unknown local responses; targeted single/arm-comfort question asked once, without blocking normal running.

Generate **Tuesday November17 — Intervals, preview**, `hybrid-2026-10-26-tue-intervals-496`:

- **10 minutes easy warm-up**, up to5 additional minutes if needed;8:30–9:30/mile is a guide, slower is fine.
- **3×4 minutes at6:40/mile**.
- **3 minutes easy jog/walk between reps only**, two recoveries.
- **10 minutes easy cooldown**.
- **38 minutes total,12 work minutes; final-rep RPE≤8.** Watch alerts6:35–6:45/mile guide pacing; faster reps can qualify when the other requirements pass. No easy-section HR/pace alerts.

November10 actuals6:44/6:35/6:31,RPE7/8/8 qualify the first hit at6:40 but have no all-rep headroom, comfortable-effort award or second ordinary hit. Hold pace and minutes under [run progression](../program/run-progression.md); W4’s ceiling is not automatic progression. Preserve all run actuals/counters, source-use history, Saturday’s independent7:10/3×6 reference and its November14 no-count. No early running test or new return restriction. Routine Tuesday recovery uses the standing assumption; Monday’s earlier very-good report is not an invented post-session or next-day observation.

Complete planned W4 mileage is **10.193980848153213mi**, upper **11.422784810126583mi**, below15. Include Tuesday12work minutes at6:40 plus26easy minutes and Saturday18work minutes at7:10 plus24easy minutes, easy budget8:30/mile. Upper uses6:35/7:05 work bands and five extra warm-up minutes per run. These are plans, not actual miles or shoe additions. Save and decode-check `runs/2026-11-17.workout`.

W4 has **one completed session and18lifting sets**; no completed running, bike or row work yet. Live calendar remains MondayNovember16/NewYork despite UTC beingNovember17. Tuesday is an upcoming preview, not today or completed. Update current state, dated actuals, lifting history and daily/week caches together and publish.

## 2026-11-17 — Tuesday run confirmed for today

497. Athlete requests “Generate today if needed.” Resolve today as **Tuesday November 17, America/New_York**. Retain the already-prepared prescription `hybrid-2026-10-26-tue-intervals-496`: **10 minutes easy warm-up, 3×4 minutes at 6:40/mile, two 3-minute easy jog/walk recoveries between reps, 10 minutes easy cooldown**. Total **38 minutes**, 12 work minutes, final-rep **RPE ≤8**. Up to five extra warm-up minutes remain optional; keep the existing Watch file and its 6:35–6:45 pace alerts.

Remove preview labels, mark Tuesday today and refresh planning readiness under the standing assumption. No fresh symptom or observed recovery report is supplied. November 10 remains the first qualifying hit at 6:40, with final RPE 8 and no all-rep headroom; there is no new pace/minute award. The prior full-week mileage estimate remains valid because the dose is unchanged. Preserve the prescription ID, Watch bytes, run counters/source-use, completed Monday actuals, lifting awards, shoe mileage, Stage D and local limits. No workout is marked completed by activation. Refresh and publish the current-day dashboard.

## 2026-11-17 — log Tuesday and preview Wednesday

498. Log `hybrid-2026-10-26-w4-tue-2026-11-17` against original prescription `hybrid-2026-10-26-tue-intervals-496`: **3×4 minutes at 6:37/6:30/6:33 per mile, RPE 7/8/8**, with two 3-minute recoveries and 10-minute warmup/cooldown. Screenshots include a 12-second open tail: **38:12 total interval time**, separately **38:05 measured zone time**, average HR **172**. The chart’s 194 label is not a measured peak. Athlete confirms **4.38 miles**; rounded segments are retained separately. Evo SL is the standing sole pair: **18.79 + 4.38 = 23.17 miles**, added once by session ID. Preserve the original Watch file and all actual paces, effort, power, cadence and HR.

**Tuesday progression:** all reps pass the one-sided target-plus-5 rule at 6:40; full work and prescribed recoveries are shown, with no extra work-block rest reported. Routine recovery uses the standing assumption; observed next-day recovery and local symptoms remain unknown. This is **hit 2, misses 0**, after November 10 at the same target/dose. Slowest-rep headroom is only 3 seconds and final RPE is at the cap, so neither measured-headroom nor comfortable-effort credit applies. The ordinary two-hit route earns one **5-second normal-pace candidate, 6:35/mile**, holding 12 work minutes.

Next Tuesday, November 24, is **W5 assessment week**. Recovered A/B uses **2×4 at the current 6:40**, with a single 3-minute recovery and the usual easy portions; C supersedes hard work if indicated. Keep normal 6:40/3×4, hit counters and source evidence unconsumed for now. At W5 start save at most the still-valid unused step under [assessment run credit](../program/run-credit.md). It cannot speed up assessment work. An eligible Option B week can preserve it for the first normal opportunity; **any test attempt cancels both run awards**, and a representative test recalibrates targets. No test option is selected by this log. Saturday’s independent target, counters and November 14 no-count remain unchanged.

Generate **Wednesday November 18 — Delts/arms A + bike, preview**, `hybrid-2026-10-26-wed-delts-arms-a-498`, **14 Stage D sets**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| WE1 | DB lateral raise | 35 lb | 4×12–20 | 2–3 | 2 min |
| WE2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | 3 | 2 min |
| WE3 | Reverse pec deck | 145 lb | 2×12–20 | 1–2 | 2 min |
| WE4 | Rope cable hammer curl | 50 lb | 2×10–15 | 3 | 2 min |
| WE5 | Leg-press calf raise | 365 lb | 4×10–15 | 1–2 | 2 min |

Same-slot November 11 actuals: lateral35×12/12/12/12 RIR4/3/3/3; preacher90×8 RIR1 then75×9 RIR3; reverse pec145×15/15 RIR3; hammer50×15/15 RIR3; calf365×12/12/12/12 RIR3/3/3/2. Keep these loads while applying earned Stage D effort; no retrospective progression credit from Stage C. The90lb preacher set missed reserve, and Sunday’s380lb calves belong to another slot. Keep curls at3RIR within Wednesday’s normal2–3 band, retaining saved targets before Thursday repeats these muscles; the broad elbow hold is released. Wednesday has no0–1RIR final sets. Preserve conditional Achilles work and all other local limits.

**Bike: 25 minutes after lifting, RPE3, acceptable2–4**, comfortable full-sentence conversation. Previous Wednesday20-minute prescription was completed as20:25 at130W, HR145, displayed effort4. November12 lifting was acceptable; November16 explicit very-good recovery resolves the acute general concern, and November17 qualifying running supplies fresh acceptable subsequent-run evidence. This supports progression within W4’s25-minute ceiling. Preserve November14’s poor-readiness/no-count review in history; do not recast it as clean or infer cycling caused it. Last tolerated dose stays20 until the new dose is completed and validated. Friday cycling remains independent. Saved settings: **seat−2 (possibly−1), handle+3, height about10**, the latter requested but not confirmed tested.

W4 now has **two completed sessions,18 lifting sets,12 running work minutes and4.38 confirmed miles**, with no bike/row completion. Full-week projection is **9.71515731874145 miles**, upper **10.332941176470587**, including Saturday’s unchanged3×6 at7:10 plus all easy sections and optional extra warmup in the upper budget. Both are below15. Live date remains TuesdayNovember17; Wednesday is upcoming, not performed. Save actuals, current state, exact preview and dashboard together; no new lift exposure or future shoe mileage is added.

## 2026-11-18 — activate Wednesday with good recovery

499. Athlete reports **“Recovery good today. Generate.”** Today is **Wednesday November 18, America/New_York, W4**. Record observed self-reported current general readiness and Tuesday’s next-day general recovery, preserving unknown site-specific responses and local limits. No additional progression credit, stage transition or completed work follows from the report.

Activate the existing `hybrid-2026-10-26-wed-delts-arms-a-498` prescription as **today**, retaining its identity, exact 14-set Stage D dose and all two-minute rests:

| Slot | Exercise | Load | Sets × reps | RIR |
|---|---|---|---|---|
| WE1 | DB lateral raise | 35 lb | 4×12–20 | 2–3 |
| WE2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | 3 |
| WE3 | Reverse pec deck | 145 lb | 2×12–20 | 1–2 |
| WE4 | Rope cable hammer curl | 50 lb | 2×10–15 | 3 |
| WE5 | Leg-press calf raise | 365 lb | 4×10–15 | 1–2 |

**Bike after lifting: 25 minutes, RPE 3 (acceptable 2–4)**. Saved settings: height about 10; seat −2 (possibly −1); handle +3. No completed use of the requested settings is inferred.

November 11 same-slot actuals and the #498 review continue to support these weights. Stage C sets do not earn ordinary load credit; 90 lb preacher at RIR 1 did not establish that load for the prescribed reserve. Wednesday calf365 remains independent of Sunday380. Stage D supplies 1–2 RIR on rear delts/calves; curls retain3RIR within Wednesday’s restrained target. The previously earned bike increase remains25, supported by subsequent lifting/running and now reinforced by reported good next-day recovery; last-tolerated dose remains20 until the new dose is completed and validated.

Remove preview labels, mark Wednesday today, and refresh both caches together. Keep Tuesday’s actuals, two hits, normal6:40/3×4 and unused6:35 candidate unchanged; W5 assessment/carry rules still apply. W4 remains two completed sessions,18lifting sets,12run work minutes and4.38miles. No new shoe mileage, lifting exposure, bike actual, injury clearance or Watch file. Publish the current-day dashboard.

## 2026-11-18 — log Wednesday and preview Thursday

500. Log `hybrid-2026-10-26-w4-wed-2026-11-18` against `hybrid-2026-10-26-wed-delts-arms-a-498`: **14 Stage D lifting sets**. Preserve literal results: lateral35×13/13/12/13 RIR4/3/3/2; unilateral preacher75×10/9 RIR3; reverse pec145×18/17 RIR2/1; hammer50×15 then57.5×11 RIR3; calves380×11/11/13/13 RIR2/2/1/1. Original prescribed hammer50 and calves365 remain in the dated prescription; do not rewrite them as the heavier actuals.

Hold lateral35, preacher75 and reverse pec145 while building reps. No slot reached every prescribed rep ceiling, so **no further ordinary load increase is earned**. Record **hammer57.5 as a demonstrated one-set starting calibration**, not a validated two-set dose or a further progression award; reduce if subsequent sets cannot meet10 at3RIR. Retain **Wednesday calf380** after all four sets met the10–15 range and1–2RIR target; specific Achilles response remains unknown. Sunday calves and other same-exercise slots stay independent. Raw WE1–WE5 exposures increment once to4; qualification remains0, and normal-D anchors retain actual reserve and load/setup context. Ramp sets supply no retroactive credit.

Record current elbow comfort from **“Going up in weight as the elbow tendon feels good.”** Broad biceps maintenance remains released, while the Thursday-only preacher effort floor remains for this immediate next-day prescription. No numeric pain, diagnosis, blanket injury clearance or answer to old session-specific symptom questions is inferred. Preserve BW/max-two-set/≥3RIR ab limits and conditional Achilles work. Thursday ordinary readiness is assumed under the standing directive; earlier good Wednesday recovery is pre-session evidence.

**Bike completed:25 minutes, reported Z2,115W average.** Numeric effort, HR and zone-time distribution remain unknown. Save **seat height10.5 as reported used**, with the previous about10 request retained in history; seat−2(possibly−1) and handle+3 stay unchanged. Preserve original25-minute prescription. Last-tolerated dose remains20 pending subsequent Thursday lifting and Saturday running; no further increase or automatic25-minute validation from completion alone. Next matching Wednesday is W5 with a15-minute ceiling, subject to its assessment/recovery review; this log does not prescribe that future ride. No run or shoe mileage added.

Generate **Thursday November19 — Upper B, preview**, `hybrid-2026-10-26-thu-upper-b-500`, **20 effective Stage D sets**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench | 135 lb | 3×6–8 | 2–3 | 3 min |
| T2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | 3 | 2 min |
| T3 | DB lateral raise | 35 lb | 4×12–20 | Sets1–3:1–2; final:0–1 | 2 min |
| T4 | Pull-up | BW,0 lb added | 2×6–12 | 2 | 2–3 min |
| T5 | Cable pushdown | 50 lb | 3×10–15 | Sets1–2:2; final:0–1 | 2 min |
| T6 | Seated cable row | 120 lb | 2×8–12 | 2 | 2–3 min |
| T7 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| T8 | Straight-arm cable pulldown | 50 lb | 2×10–15 | 1–2 | 2 min |

**No cardio Thursday.** November12 same-slot actuals were incline135×8/8/8; preacher75×8/8; lateral35×12/12/12/12; BWpullup10/10; pushdown50×10/10/10; row120×9/10; BWabs15/12; straightarm50×10/10, allRIR3. They support current loads. T1’s ceiling occurred in Stage C and earns no ordinary loading credit; Monday’s separate back-off award does not transfer. Stage D permits final0–1 sets on T3/T5; local T2/T7 limits take precedence. Wednesday’s new loads do not propagate to Thursday slots.

W4 now totals **three completed sessions,32 lifting sets,12 running work minutes,4.38 confirmed running miles and25 cycling minutes**. Lifting history has18 sessions/237 known sets; no Thursday actuals are added. Live date remains WednesdayNovember18 in NewYork; Thursday is an upcoming preview. Preserve Tuesday’s hit2/unused6:35 candidate, Saturday’s independent run state, prior Watch exports and EvoSL23.17 miles. Refresh current loads, same-slot history, daily/week caches and publish together.

## 2026-11-19 — activate Thursday with good recovery

501. Athlete reports **“Recovery good. What’s today?”** Today is **Thursday November 19, America/New_York, W4**. Record observed self-reported current general readiness and Wednesday’s next-day general recovery. Preserve the previously reported elbow comfort, local preacher/bodyweight-ab limits and all unreported site-specific responses. No new performance, qualification, stage transition or injury clearance is inferred.

Activate the existing `hybrid-2026-10-26-thu-upper-b-500` as **today**, retaining its prescription identity and exact **20-set Stage D Upper B**, with **no cardio**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench | 135 lb | 3×6–8 | 2–3 | 3 min |
| T2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | 3 | 2 min |
| T3 | DB lateral raise | 35 lb | 4×12–20 | First3:1–2; final:0–1 | 2 min |
| T4 | Pull-up | BW,0 lb added | 2×6–12 | 2 | 2–3 min |
| T5 | Cable pushdown | 50 lb | 3×10–15 | First2:2; final:0–1 | 2 min |
| T6 | Seated cable row | 120 lb | 2×8–12 | 2 | 2–3 min |
| T7 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| T8 | Straight-arm cable pulldown | 50 lb | 2×10–15 | 1–2 | 2 min |

The same-slot November12 results and #500 review still support these held loads. Those results occurred during Stage C and earn no retrospective ordinary increase; Monday back-off progression and Wednesday heavier curl/calf actuals stay independent. This first normal-D Thursday permits final0–1 sets on lateral raises and pushdowns, while the retained T2 effort floor and T7 substitution/ceiling take precedence. The general recovery update does not change those targets.

Update Wednesday’s next-day general recovery, but keep bike25-minute tolerance pending completed Thursday lifting and Saturday running; last-tolerated dose remains20. Preserve all actuals, counts, run targets/credit, shoe miles, saved bike settings and W4 totals of3 completed sessions/32lifting sets/12run work minutes/4.38miles/25bike minutes. Remove preview labels, mark Thursday today, refresh caches together and publish. No Thursday completion or new Watch file.

## 2026-11-19 — log Thursday and preview Friday

502. Log `hybrid-2026-10-26-w4-thu-2026-11-19` against `hybrid-2026-10-26-thu-upper-b-500`: **20 Stage D sets**. Literal actuals: incline135×8/8/8 RIR2; unilateral preacher75×9/8 RIR3; lateral35×12/13/12/12 RIR2/2/2/0; BWpull-up0added×12/12 RIR2; pushdown50×10/10/10 RIR2/2/1; row120×9/9 RIR2; BWdecline15/15 RIR5/5; straightarm50×12/11 RIR2. All rep/effort requirements met, including the eligible lateral/pushdown finals. No additional sets or cardio inferred.

**T1 incline earns the smallest increase:** all three normal-D sets reached8 withRIR2. Queue **137.5lb if +2.5lb total is available, otherwise140lb if +5lb is the smallest increment** for the next matching Thursday. Keep135 as the last performed load; this is an unused award, not a completed higher-weight session. **T4 pull-ups also qualify:** both sets reached12 withRIR2. Queue the **smallest available safely attachable added load**; its numeric increment is unreported and remains unselected. Keep0lb added as the actual baseline. Awards are independent of Monday incline and other slots; no retrospective ramp qualification is used.

Hold remaining Thursday loads while building reps. No other loaded slot reached every ceiling. BW15/15 withRIR5 does not override the separate ab-loading limit. Increment each Thursday raw exposure once, preserve old actuals and normal-D comparability conditions, and retain explicit unknown symptom/setup/rest details. Ordinary post-session recovery uses the standing assumption; the earlier November19 report was pre-session good recovery. No new elbow or original ab-site response is inferred.

Generate **Friday November20 — Delts/arms B + bike, preview**, `hybrid-2026-10-26-fri-delts-arms-b-502`, **13 Stage D sets**, all **2-minute rests**:

| Slot | Exercise | Load | Sets × reps | RIR |
|---|---|---|---|---|
| S1 | DB lateral raise | 35 lb | 4×12–20 | First3:1–2; final:0–1 |
| S2 | Incline DB curl | 27.5 lb | 2×8–12 | First:1–2; final:0–1 |
| S3 | Cable pushdown | 50 lb | 3×10–15 | First2:2; final:0–1 |
| S4 | Reverse pec deck | 145 lb | 2×12–20 | 1–2 |
| S5 | Cable reverse curl | 27.5 lb | 1×15 | ≥4 |
| S6 | Cable wrist curl | 27.5 lb | 1×15 | ≥4 |

Same-slot November13 actuals support held loads: lateral35×12/12/12/13 RIR4/3/3/3; inclinecurl27.5×8/8 RIR2; pushdown50×10/10/10 RIR3; reversepec145×15/15 RIR3; forearms27.5×15 RIR4 each. Those StageC sets earn no ordinary increase. NormalD now permits S1/S2/S3 final0–1 effort. The broad elbow hold is released and November18 elbow comfort is good; the unanswered older session-specific question alone does not create a new hold. Thursday’s local preacher floor does not transfer into S2. Forearms retain the cautious one-set/15-rep/≥4RIR prescription; no extra sets or W6 eligibility inference. No Friday calves.

**Bike after lifting:25 minutes atRPE3, acceptable2–4**, comfortable conversation. This Friday track’s own November6 prescribed20-minute dose has completed tolerance evidence from November7 running and November8 legs; W3 then capped it at20. Current priority performance and readiness support the W4 increase. Preserve November13 rowing as a substitution, not a bike actual. Do not transfer Wednesday’s unvalidated25-minute dose into Friday evidence. Friday last-tolerated dose remains20 until its new25-minute prescription is completed and reviewed. Settings: **height10.5, seat−2(possibly−1), handle+3**; no new settings-use actual.

Wednesday’s separate25-minute bike validation now has **acceptable Thursday lifting**: full20sets within ranges/effort, incline/pull-up ceilings met. SaturdayNovember21 running remains unperformed, so keep last-tolerated20 and pending run validation. Retain earlier general-recovery evidence and old review history; no duration award based only on future work.

W4 now has **four completed sessions,52 lifting sets,12 running work minutes,4.38 confirmed miles and25 bike minutes**. Lifting history totals19sessions/257known sets. Live date remains ThursdayNovember19 in NewYork; Friday is upcoming, not completed. Preserve run targets, hit/source credit, Watch exports and EvoSL23.17 miles. Refresh actual history, current-load notes, Friday prescription and week cache together and publish.

## 2026-11-20 — activate Friday workout

503. Athlete asks **“What’s today?”** Resolve today as **Friday November20, America/New_York, W4**. Activate prepared prescription `hybrid-2026-10-26-fri-delts-arms-b-502`, preserving its identity and exact **13-set Stage D delts/arms B plus25-minute bike**. Current ordinary recovery is assumed good under the standing directive; this request supplies no new observed recovery or symptoms.

All lifting rests remain **2 minutes**: S1 lateral35lb4×12–20, first3sets1–2RIR/final0–1; S2 inclineDBcurl27.5lb2×8–12, first1–2/final0–1; S3 pushdown50lb3×10–15, first2sets2RIR/final0–1; S4 reversepec145lb2×12–20 at1–2RIR; S5 reversecurl and S6 wristcurl each27.5lb1×15 at≥4RIR. Same-slot November13 actuals and #502 review support held loads; the first normal-D Friday changes eligible effort without retrospective ramp loading credit. Keep forearms deliberately easy, with no added set or load. No calves today.

Bike **25 minutes after lifting, RPE3 (acceptable2–4)**. Preserve #502’s independent Friday-dose evidence and W4 ceiling; no additional duration increase. Settings: **height10.5, seat−2(possibly−1), handle+3**. The ride is not marked completed or tolerated by activation. Wednesday25-minute validation still awaits Saturday running.

Remove preview labels, mark Friday today and refresh the caches. Keep all reported actuals, qualification/unused awards, local limits, run targets/credit, shoe mileage, prior Watch files and W4 totals unchanged: four completed sessions,52lifting sets,12run work minutes,4.38miles and25bike minutes. No new stage, symptom clearance, observed recovery or future completion. Publish the current-day dashboard.

## 2026-11-20 — log Friday and preview Saturday

504. Log `hybrid-2026-10-26-w4-fri-2026-11-20` against original prescription `hybrid-2026-10-26-fri-delts-arms-b-502` (activated #503): **13 Stage D sets**. Exact actuals: lateral35×15/14/14/14 RIR2/2/2/0; inclinecurl30×8/8 RIR2/0; pushdown50×10/10/10 RIR1/1/1; reversepec145×15/19 RIR3/1; reversecurl27.5×15 RIR4; wristcurl27.5×20 RIR4. Preserve prescribed incline27.5 and wrist15 separately from actuals.

The athlete reports **27.5-lb dumbbells unavailable**, explaining30lb incline curls. Both sets meet the prescribed8–12 range and their normal-D effort: retain30 as this Friday slot’s demonstrated working load, with no further increase until both sets reach12. Other days’ curl loads remain independent. Hold lateral35 and reversepec145 because all sets have not reached20. Hold pushdown50, restoring **2RIR on the first two sets,0–1 on the last**; actual first sets at1RIR were closer to failure than prescribed. Reduce load if needed to meet10reps at2RIR rather than forcing the rep floor.

Keep cautious forearms **27.5lb, one15-rep set each at≥4RIR** for prospective planning. Reversecurl15 meets the local dose but not the ordinary20 ceiling: zero qualifying exposures. Wristcurl20 is a preserved five-rep deviation from the issued dose and reaches the ordinary20 ceiling at full one-set count/reserve: **one qualifying exposure**, no load award because two are required. November13 StageC contributes no ordinary credit. No extra forearm set or W6 eligibility review. This preserves demonstrated performance without silently rewriting the cautious prescription. No new local symptom response accompanies this log; retain November18 elbow comfort, existing replacements and ab/Achilles limits. Ordinary recovery is assumed good under the standing directive, not newly observed.

**Bike:25:00/1500seconds,115W average, reportedZ2, RPE3 throughout.** Numeric HR is unknown. Save **seat position+4, handle+3**, retaining **height10.5** from November18; these are distinct settings. Previous seat−2(possibly−1) remains in settings history. Friday last-tolerated dose stays20 until subsequent **SaturdayNovember21 running and SundayNovember22 lifting** support the new25-minute dose. Wednesday25-minute validation also still awaits Saturday running. W5FridayNovember27 has a15-minute ceiling recommendation, not a new performed/prescribed ride. No running or shoe mileage from cycling.

Generate **SaturdayNovember21 — Longer intervals, preview**, `hybrid-2026-10-26-sat-intervals-504`:

- **10min easy warmup**, optional up to5 extra minutes.
- **3×6min at7:10/mi**, with **2min easy jog/walk between reps only** (two recoveries).
- **10min easy cooldown**. **42min total**, final-rep **RPE≤7**.
- Work-only Watch alerts **7:05–7:15/mi** are guidance; faster reps can qualify. No HR/cadence/power or easy-section alerts.

Hold normal18workminutes and7:10. November14’s7:13/7:06/7:06 atRPE7/7/7 passed pace but remains **no-count** because of explicit poor readiness: no new hit/miss or progression. Current acute recovery override is absent; this is ordinary full work, not a return-validation dose. November7’s15-second award was already consumed once. No early test was selected; W4’s ceiling does not force24minutes. Complete-week estimate: Tuesdayactual4.38mi plus this Saturday gives **9.71515731874145mi**; upper with7:05work and five extra warmup minutes is **10.332941176470587mi**, below15. Saturday remains unperformed; preserve Tuesday’s unused6:35 candidate, other slot awards and EvoSL23.17mi.

W4 now has **five completed sessions,65lifting sets,12running work minutes,4.38confirmed miles and50bike minutes/3000seconds**. Lifting history:20sessions/270known sets. Live calendar remains FridayNovember20 in NewYork; Saturday is upcoming. Refresh state, exact histories, current-load reference and both caches, build/decode-check the new dated Watch export, and publish.

## 2026-11-21 — log Saturday and preview Sunday

505. Log `hybrid-2026-10-26-w4-sat-2026-11-21` against `hybrid-2026-10-26-sat-intervals-504`: **3×6 minutes at 7:09/6:54/6:43 per mile**, athlete-confirmed **RPE 7/7/7** and **5.10 miles**. Screenshots show 10-minute warmup, two 2-minute recoveries, 10-minute cooldown and an 8-second open tail: **42:08 total**, with 18 work minutes. Preserve every displayed segment, HR/power/cadence and the partial HR-zone coverage in cardio history. Rounded distances are separate from the confirmed total. No extra interval rest or changed conditions reported; HR chart gaps alone do not establish a pause.

Classify **hit 1 at the unchanged 7:10 target**, using the standing good-recovery assumption. Each rep passes the one-sided 7:15-or-faster requirement, and final RPE 7 meets the cap. Faster reps count. Slowest rep429 versus prescribed430 gives **1 second headroom**, below the five-second pace route; one hit is short of the ordinary two-hit route, final RPE7 exceeds the comfortable threshold5 and volume threshold6. Thus **no new pace or minute increase**. Retain normal3×6 at7:10; next W5 longer-run work follows assessment selection/limits, not ordinary progression. Preserve November14 no-count, the consumed November7 source, Tuesday’s unused6:35 candidate and all other prior credit. No early test or completed future assessment is inferred.

Add the confirmed5.10mi once to the standing sole current pair, **Evo SL:23.17→28.27 tracked miles**. W4 running is **4.38+5.10=9.48mi**, below15, with no further running prescribed this week. No transfer to the inactive Vomero record.

Saturday’s completed qualifying run supplies the remaining subsequent-running evidence for **Wednesday November18’s25-minute bike**, alongside Thursday’s completed acceptable lifting. Validate Wednesday’s tolerated dose at25 using the standing ordinary-recovery assumption. Friday November20’s25-minute bike has this run but still awaits **Sunday November22 lifting**; keep its last-tolerated20 and pending25-minute validation. W5 retains its15-minute bike ceiling. No new cycling actual or observed symptom clearance is created.

Generate **Sunday November22 — Legs, bodyweight abs + calves, preview**, `hybrid-2026-10-26-sun-legs-505`. First Sunday at achieved Stage D; **17 effective sets, no cardio**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| L2 | Leg-press calf raise | 380 lb | 4×10–15 | 1–2 | 2 min |
| L3 | Hack squat | 135 lb starting | 3×6–10 | 2 | 2–3 min |
| L4 | Seated leg curl | 110 lb | 3×8–12 | 2 | 2 min |
| L5 | Leg extension | 125 lb | 3×10–15 | 1–2 | 2 min |
| L6 | 45-degree back extension | 25 lb | 2×8–12 | 2 | 2 min |

Retain November15 same-slot demonstrated loads. Hack135 was performed for **one set**, after95/115; treat it as a starting calibration and reduce later sets if six reps at2RIR cannot be maintained. The full three-set135 dose is unvalidated. Extension125×15/15/15 and back-extension25×12/12 were StageC: no retrospective loading award. Their first normal-D performance can earn ordinary credit independently. No failure targets for this day. Preserve BW/max-two-set/≥3RIR abs and comfortable-only calf work; silence does not clear local restrictions. No Sunday exposure, qualification, weight change or new symptom report is inferred by generation.

Live date remains **Saturday November21, America/New_York**. Sunday stays upcoming and labelled preview. W4 now has six completed sessions,65lifting sets,30running work minutes,9.48confirmed running miles and50bike minutes; Sunday and whole-week manageability remain uncompleted/unreviewed. Preserve prior Watch exports and lifting actual/history caches. Update state, daily/weekly views and source references together; verify and publish.

## 2026-11-22 — activate Sunday after good recovery

506. Athlete reports **“Recovery is good generate today.”** Today is **SundayNovember22, W4, America/New_York**. Record good current general readiness and next-day general recovery after Saturday’s run; preserve unknown site-specific responses, numeric metrics and active local limits. Saturday stays hit1 with no extra progression; Friday’s increased bike dose still needs today’s actual lifting before validation.

Activate `hybrid-2026-10-26-sun-legs-505` unchanged as today, removing preview labels. **17 Stage D sets, no cardio:** BWdecline2×10–15 at≥3RIR; calf380lb4×10–15 at1–2; hack135lb starting3×6–10 at2; seatedcurl110lb3×8–12 at2; extension125lb3×10–15 at1–2; backextension25lb2×8–12 at2. Rest2min throughout except hack2–3min.

Same-slot November15 actuals continue to support these weights. Hack135 remains a starting calibration with one set demonstrated; reduce if later sets cannot meet six reps at2RIR. Prior StageC ceiling reps earn no retrospective load increase. Preserve BW-only/max-two-set/≥3RIR abs and comfortable-only calf work. Good recovery does not add sets, change the stage or establish a new performed dose. Keep the original #505 prescription identity and all lifting histories/qualifications, run targets/credit, Watch files and EvoSL28.27mi. W4 remains six completed sessions,65lifting sets,30run work minutes,9.48mi and50bike minutes until Sunday is logged. Refresh both caches, mark Sunday today and publish.

## 2026-11-22 — skip Sunday and preview Monday

507. Athlete: **“Gonna skip today.”** Local time is SundayNovember22, America/New_York. Mark `hybrid-2026-10-26-w4-sun-2026-11-22` **skipped**, retaining original prescription `hybrid-2026-10-26-sun-legs-505` and its #506 activation. No17sets performed, new lift exposure, qualification or local tolerance. Record no reason; earlier good recovery stays valid dated evidence. No fatigue/illness diagnosis, stage rollback or make-up work. W4 closes with six completed/one skipped,65lifting sets,30run work minutes,9.48mi and50bike minutes; full manageable-D-week completion is not established.

Friday25-minute bike validation keeps acceptable Saturday running, records Sunday lifting skipped and awaits subsequent actual priority lifting (next scheduled Monday). Last-tolerated20 remains. No new bike dose, running credit or mileage; Wednesday25 tolerance remains validated. A skipped lift is not a missed run and does not by itself cancel the Tuesday pace candidate or create a run-return path.

Under the standing automatic-next workflow, issue **MondayNovember23 — W5 Upper A, preview**, `hybrid-2026-10-26-mon-upper-a-507`: **18 effective Stage D sets, no cardio**.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 145 lb | 1×4–6 | 2 | 3–4 min |
| M1b | Incline barbell bench — back-offs | 137.5 lb preferred; 140 if +2.5 total unavailable and +5 smallest | 2×6–8 | 2–3 | 3–4 min |
| M2 | Incline DB curl | 22.5 lb | 2×8–12 | First1–2; final0–1 | 2 min |
| M3 | DB lateral raise | 35 lb | 4×12–20 | First3sets1–2; final0–1 | 2 min |
| M4 | Cable pushdown | 50 lb | 3×10–15 | First2sets2; final0–1 | 2 min |
| M5 | Lat pulldown | 160 lb | 2×8–12 | 2 | 2–3 min |
| M6 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| M7 | Chest-supported row | 70 lb | 2×8–12 | 2 | 2–3 min |

Resume ordinary M1a145 from November9’s145×6RIR3; November16’s170×1RIR1 is separate W4 single evidence, not a top-set load award. M1b’s **November16 normal-D135×8/8RIR3/2** earned the smallest available increment: apply it once to this preview, retain conditional availability, reset qualification before the changed-load exposure and keep demonstrated load135 until actual performance. If the increment cannot support six reps at2–3RIR, use smaller loading if available or hold135 and review. No other Monday slot reached every ceiling; retain its own load rather than borrowing Fridaycurl30 or Thursday awards. Keep permanent pushdowns and BW/max-two-set/≥3RIR abs.

Monday ordinary readiness is assumed under the standing policy, separately from Sunday’s earlier observed good report. W5 retains achieved-stage lifting when recovered; routine endurance is reduced. The future overview uses Tuesday2×4 at current6:40 and recovered no-test Saturday2×6 at7:10 unless a5K is explicitly selected. Both bikes≤15. A test requires athlete choice/eligibility and would omit Wednesday calves; no test or omission selected here. Branch budgets, with ten-minute warmups/cooldowns: B8.168536251709988mi, upper9.379895755770661; optional exact5K A9.365679490598435, upper10.55733995225145. Both below15, neither completed mileage.

Live state remains SundayW4. Save a deferred **November23 W5-start carry review**: current unused Tuesday6:35 candidate remains unchanged, Saturday has no award, and assessment work cannot be sped up by the candidate. Do not apply future carry/reset early; counts reset at W5end. Keep all prior performance, Watch files, shoes and source histories. Refresh actual skip history and Monday/W5 caches, verify and publish.

## 2026-11-23 — one-week schedule change

508. Athlete approves the proposed rearrangement: **“Aight make those changes for this week.”** Today is **Monday November 23, W5, America/New_York**. Apply dated override `2026-11-23-week-five-reschedule` through November 29; restore the standing schedule November 30. This explicit instruction authorizes the rearrangement of missed leg work. Preserve November 22's skipped actual, all completed history and existing slot identities.

| Date | Effective session |
|---|---|
| Mon Nov 23 | Legs, bodyweight abs + calves, moved from Sunday |
| Tue Nov 24 | Upper A, moved from Monday |
| Wed Nov 25 | W5 short intervals, moved from Tuesday |
| Thu Nov 26 | Upper B |
| Fri Nov 27 | Delts/arms B + 15-minute bike |
| Sat Nov 28 | W5 assessment run; recovered no-test plan unless an eligible optional 5K is selected |
| Sun Nov 29 | Normal legs, bodyweight abs + calves |

**Omit the original Wednesday delts/arms A and bike entirely this week.** Do not redistribute their sets/minutes or create completed/skipped actuals for future work. Monday legs → Wednesday run and Tuesday Upper A → Thursday Upper B each leave an intervening day. Runs remain separate from lifts/bikes. Friday lifting and Saturday running retain the standing preference. Automatic next-workout generation follows these dated selections, then resumes the recurring schedule November 30.

Issue **today's 17-set Stage D leg workout**, `hybrid-2026-10-26-mon-legs-508`, with no cardio:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| L2 | Leg-press calf raise | 380 lb | 4×10–15 | 1–2 | 2 min |
| L3 | Hack squat | 135 lb starting | 3×6–10 | 2 | 2–3 min |
| L4 | Seated leg curl | 110 lb | 3×8–12 | 2 | 2 min |
| L5 | Leg extension | 125 lb | 3×10–15 | 1–2 | 2 min |
| L6 | 45-degree back extension | 25 lb | 2×8–12 | 2 | 2 min |

Same dose as #505/#506, now newly dated rather than backfilled as Sunday completion. November 15 actuals support these loads: calf 380×12/12/10/10 at RIR 3; seated curl 110×8/8/8 at RIR 3/3/2; extension 125×15/15/15 at RIR 3; back extension 25×12/12 at RIR 3. Prior Stage C ceiling reps earn no retrospective ordinary loading credit. Hack 135×6 at RIR 2 was only one set after 95/115: calibrate three sets at 135 starting, reducing if later sets cannot meet six reps at 2 RIR. Retain BW-only/two-set/≥3 RIR abs and comfortable-only calves. See [ramp/return](../program/ramp-and-return.md) and [lift progression](../program/lift-progression.md). Today's general readiness is assumed good under the standing policy; the latest explicit good report was Sunday. No new observed symptoms or clearance are inferred.

**Move prepared Upper A unchanged** from `hybrid-2026-10-26-mon-upper-a-507` to **Tuesday November 24**, `hybrid-2026-10-26-tue-upper-a-508`, preview, 18 sets and no cardio:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 145 lb | 1×4–6 | 2 | 3–4 min |
| M1b | Incline barbell bench — back-offs | 137.5 lb preferred; 140 if +2.5 total unavailable and +5 smallest | 2×6–8 | 2–3 | 3–4 min |
| M2 | Incline DB curl | 22.5 lb | 2×8–12 | First 1–2; final 0–1 | 2 min |
| M3 | DB lateral raise | 35 lb | 4×12–20 | First three 1–2; final 0–1 | 2 min |
| M4 | Cable pushdown | 50 lb | 3×10–15 | First two 2; final 0–1 | 2 min |
| M5 | Lat pulldown | 160 lb | 2×8–12 | 2 | 2–3 min |
| M6 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| M7 | Chest-supported row | 70 lb | 2×8–12 | 2 | 2–3 min |

Retain #507's adaptation review: November 9 ordinary top-set reference 145×6 at RIR 3 is separate from November 16's heavy single. M1b's November 16 normal-D 135×8/8 at RIR 3/2 already supplied the once-applied increase and qualification reset in #507. Migrate its applied prescription reference to Tuesday without a second award, source consumption or reset. Performed load stays 135. If the increment cannot support six reps at 2–3 RIR, use smaller loading if available or hold 135 and review. Other M slots retain their own November 16 evidence and local limits; no cross-slot awards.

**Wednesday November 25 run**, `hybrid-2026-10-26-wed-intervals-508`: 10-minute easy warmup (up to five extra minutes if needed), **2×4 minutes at 6:40/mi**, **one 3-minute easy jog/walk recovery between reps**, 10-minute easy cooldown; **31 minutes total, eight work minutes, final RPE ≤8**. Work-only Watch alerts 6:35–6:45/mi are guidance. Export `runs/2026-11-25.workout`. This is the W5 assessment reduction from normal 3×4, not a change to the normal target or credit from performed work.

At the now-live **W5 start**, follow [assessment](../program/assessments.md) and [run-credit](../program/run-credit.md) rules: save the still-valid Tuesday 6:35 candidate from November 10/17 as one conditional, unused carried award. Keep normal 6:40/12 work minutes and current counters until the W5-end reset. The carry cannot speed assessment work; use only after eligible completed B and the required post-assessment review, or cancel on a test/other clearing event. Saturday has no unused award. No 5K has been selected; Saturday's recovered no-test recommendation remains 2×6 at 7:10, one 2-minute recovery, ten-minute warmup/cooldown and final RPE ≤7, with normal 3×6 retained separately.

Friday's bike is prescribed separately as `hybrid-2026-10-26-fri-bike-508`: **15 minutes after lifting, RPE 3 (acceptable 2–4)**. Saved settings: height **10.5**, seat **+4**, handle **+3**. Wednesday's bike is omitted, not made up. Preserve its last-tolerated 25 minutes. Friday November 20's completed 25-minute ride retains Saturday's acceptable run evidence and Sunday's skipped lifting; its next actual priority-lift review now points to **Monday November 23 legs**, still unperformed. Keep Friday last-tolerated 20 until validation. No future bike is logged by prescription.

W5 planned lifting is **17 + 18 + 20 + 13 + 17 = 85 sets**, with the original Wednesday's 14 omitted and subsequent doses still subject to actual performance. No W5 work is logged. The moved-run no-test mileage estimate is **8.168536251709988 mi**, upper **9.379895755770661**; optional unselected exact-5K branch **9.365679490598435**, upper **10.55733995225145**. Estimates use ten-minute warmups/cooldowns and easy budgeting at 8:30/mi; uppers add five warmup minutes per run and faster work-alert bounds where applicable. Both branches stay below 15; neither is actual mileage.

Keep achieved Stage D, last-tolerated Stage C, all restrictions, exposure/qualification counts, performed loads, prior Watch files and Evo SL **28.27 miles**. Advance only the live date/week to November 23/W5. Refresh the daily leg workout and seven-day override view together; preserve all W4 outcomes and the skipped Sunday record. Verify dated references, effective doses, Watch timing and dashboard rendering, then publish.

## 2026-11-23 — log moved legs and preview Tuesday

509. Log `hybrid-2026-10-26-w5-mon-2026-11-23` against `hybrid-2026-10-26-mon-legs-508`: **17 normal Stage D sets**, performed Monday November 23 under the approved one-week schedule override. Keep November 22's skipped session distinct and unchanged. Exact actuals:

| Slot | Exercise | Load | Reps by set | RIR by set |
|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | BW | 15 / 15 | 4 / 4 |
| L2 | Leg-press calf raise | 380 lb | 12 / 13 / 13 / 13 | 2 / 2 / 2 / 1 |
| L3 | Hack squat | 135 lb | 6 / 6 / 6 | 2 / 2 / 1 |
| L4 | Seated leg curl | 110 lb | 9 / 10 / 8 | 2 / 2 / 2 |
| L5 | Leg extension | 125 lb | 15 / 15 / 15 | 2 / 2 / 2 |
| L6 | 45-degree back extension | 25 lb | 12 / 12 | 2 / 5 |

The pasted hack label “135 lb starting” denotes the reported 135-lb load, not a separate equipment or unit. Preserve the issued #508 targets separately from performance. No extra work, cardio, rest durations, equipment changes or symptoms are inferred.

**L5 and L6 earn independent increases.** Under [ordinary lift progression](../program/lift-progression.md#ordinary-progression), every prescribed set reached the ceiling with intended RIR **or more reserve**. Extension 125×15/15/15 at RIR 2 and back extension 25×12/12 at RIR 2/5 each satisfy the one-exposure rule. The RIR-5 back-extension set counts. Queue the smallest available increment for each next matching exposure, currently Sunday November 29; numeric increment availability is unreported and remains unselected. Keep demonstrated loads 125/25 and awards unused until a changed prescription applies them. Prior Stage C ceiling sets supplied no credit.

**Hold other leg loads.** Calves 380 and seated curl 110 meet the current dose but have not reached every rep ceiling. Hack 135 is now reported for all three sets, but the last set at RIR 1 was closer to failure than the prescribed about 2. Hold 135 as the starting load; keep about 2 RIR and reduce later-set loading if necessary to reach six reps at that reserve. No hack loading award or validated three-set dose at the intended reserve. Bodyweight crunches remain capped at two sets and ≥3 RIR; extra reserve does not authorize loading. Record each L slot's exposure once, with the temporary ab substitute separate from its baseline exercise and without changing other days' slots.

Ordinary recovery is **assumed good under the standing athlete directive**, not newly observed. No ab/Achilles/elbow response or next-day recovery accompanies the log; existing local restrictions remain. First normal-D leg performance establishes its own comparability, without retroactive Stage C progression or a new full-week manageability claim.

**Friday bike tolerance:** this completed 17-set lift supplies the outstanding priority-lift evidence for November 20's 25-minute ride, alongside the qualifying November 21 run. Every leg rep floor was met, with no demonstrated bike-related decline; the hack effort deviation alone does not establish interference. Validate Friday's last-tolerated dose **20 → 25 minutes** under assumed ordinary recovery and archive the pending review. This creates no cardio actual. W5 Friday November 27 remains **15 minutes after lifting, RPE 3 (2–4)** with saved height 10.5, seat +4 and handle +3. Wednesday's separate bike history and omission are unchanged.

Automatically show **Tuesday November 24 — Upper A, moved from Monday — preview**, retaining prepared prescription `hybrid-2026-10-26-tue-upper-a-508` and the exact #508 table: **18 effective sets, no cardio**. Top set 145 lb 1×4–6 at RIR 2; back-offs 137.5 lb preferred, or 140 if +2.5 lb total is unavailable and +5 is smallest, 2×6–8 at RIR 2–3; incline DB curl 22.5 lb 2×8–12; lateral raise 35 lb 4×12–20; pushdown 50 lb 3×10–15; pulldown 160 lb 2×8–12; BW decline 2×10–15 at ≥3 RIR; chest-supported row 70 lb 2×8–12. Curl/lateral/pushdown effort and all rests remain exactly as issued in #508.

The independent M1b increase was already applied in #507 and moved in #508: retain its source, applied status and reset without awarding or consuming it again. November 16's separate heavy single does not increase the ordinary 145-lb top set. Remaining M-slot loads stay supported by their own actuals; Monday's L-slot awards do not transfer. Keep the current prescription ID so the unchanged preview is not represented as another exposure.

Live date remains **Monday November 23, America/New_York**, despite UTC November 24. Tuesday is upcoming. W5 now has **one completed session and 17 lifting sets**, with zero W5 run/bike actuals. Achieved Stage D and last-tolerated Stage C remain unchanged. The override still sends the short run to Wednesday, omits the original Wednesday lift/bike and restores the recurring schedule November 30. Preserve W5 run doses/counters, saved unused carry, all Watch exports, W4 history and Evo SL 28.27 miles. Refresh lifting history, current-load notes, recovery provenance and daily/week views together; validate and publish.

## 2026-11-24 — log moved Upper A and preview Wednesday

510. Log `hybrid-2026-10-26-w5-tue-2026-11-24` against the preserved `hybrid-2026-10-26-tue-upper-a-508`: **18 normal Stage D sets**. The pasted “preview” label does not negate the reported completion. Exact actuals:

| Slot | Exercise | Load | Reps by set | RIR by set |
|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 145 lb | 6 | 2 |
| M1b | Incline barbell bench — back-offs | 140 lb | 6 / 6 | 2 / 2 |
| M2 | Incline DB curl | 25 lb | 12 / 11 | 2 / 0 |
| M3 | DB lateral raise | 35 lb | 15 / 13 / 12 / 13 | 2 / 1 / 1 / 0 |
| M4 | Cable pushdown | 50 lb | 10 / 10 / 10 | 1 / 1 / 0 |
| M5 | Lat pulldown | 160 lb | 10 / 8 | 2 / 2 |
| M6 | Decline crunch — bodyweight | BW | 15 / 15 | 5 / 5 |
| M7 | Chest-supported row | 70 lb | 12 / 12 | 2 / 2 |

**Earn independent M1a and M7 increases** under [lift progression](../program/lift-progression.md). The ordinary top set reached six at RIR 2: queue **147.5 lb, or 150 if +2.5 lb total is unavailable**, for the next matching Monday, November 30. This comes from today's ordinary set, not the separate November 16 heavy single. Row 70×12/12 at RIR 2 reaches both ceilings: queue the **smallest available increment**, numeric amount unreported. Keep performed loads 145/70; sources remain unused until applied to a changed prescription. No borrowed Thursday or other-slot credit.

**M1b 140 lb is now performed**, 6/6 at RIR 2 within the prescribed range/reserve. Preserve the original conditional 137.5/140 prescription and the November 16 source already applied once in #507 and migrated in #508. Logging does not re-award, re-consume or reset that source again. Hold 140 while building toward eight on both sets; no new ceiling award. Actual use of 140 does not establish the gym's availability of smaller increments.

**M2 establishes 25 lb**, performed instead of prescribed 22.5. Both sets meet 8–12 and their first 1–2/final 0–1 effort. Record the reason for the heavier choice as unreported; do not infer missing dumbbells, equipment changes or symptoms. Retain 25 as this slot's working load, resetting comparable load-specific state rather than importing 22.5-lb credit. No next increase until both sets reach 12. M3 lateral 35 and M5 pulldown 160 remain below every-set ceilings, so hold and build reps. Eligible final RIR 0 on curls/laterals is literal and permitted.

**M4 first-set effort needs correction:** 50×10/10/10 at RIR 1/1/0 versus about 2 on the first two sets and 0–1 on the final. Keep the 50-lb reference and target **2/2/0–1**, reducing load if needed to reach ten at the intended reserve. No loading award, extra set or decline diagnosis from unmatched effort. M6 BW15/15 at RIR 5 remains bodyweight only, maximum two sets and ≥3 RIR; extra reserve does not establish ab-loading clearance. Refresh its last exposure with unknown during/after and next-morning responses while preserving all restriction and symptom history.

Ordinary post-session recovery and Wednesday readiness use the standing **assumed-good** policy. No fresh elbow, shoulder, ab, Achilles or next-day response is supplied. Preserve ongoing exercise replacements, local restrictions, achieved Stage D, last-tolerated Stage C, unrelated slot awards and Monday's leg actuals. Increment each performed M slot once; the temporary ab substitute remains separate from baseline cable crunch. Live date is **Tuesday November 24, America/New_York**, despite UTC November 25.

Automatically publish **Wednesday November 25 — W5 short intervals, moved from Tuesday — preview**, retaining `hybrid-2026-10-26-wed-intervals-508` and its existing Watch file unchanged:

- **10 minutes easy warmup**, optionally up to five extra minutes.
- **2×4 minutes at 6:40/mile**, with **one 3-minute easy jog/walk recovery** between reps.
- **10 minutes easy cooldown**. **31 minutes total**, eight work minutes, final-rep **RPE ≤8**.
- Work-only pace alerts **6:35–6:45/mile**; no easy-section, HR, power or cadence alerts. File: `runs/2026-11-25.workout`.

[W5 assessment rules](../program/assessments.md) require the lighter endurance dose at the current target. Preserve normal 3×4/6:40 and the unused saved 6:35 award; assessment work cannot apply it or earn ordinary run credit. Review the carry after eligible completed B at the first normal opportunity; a test or other cancellation event cancels it. No test is selected and no early counter reset occurs. The no-test complete-week mileage estimate remains **8.168536251709988 miles**, upper **9.379895755770661**, below 15; these are plans, not actual mileage. Saturday's no-test 2×6 recommendation and Friday's 15-minute bike remain unchanged.

W5 now has **two completed sessions, 35 lifting sets, zero running/cycling actuals**. Wednesday is upcoming; the original Wednesday lift/bike remain omitted and the normal schedule resumes November 30. Preserve Sunday November 22's skip, all previous actuals, bike tolerance, run counters/sources, Watch files and Evo SL **28.27 miles**. Refresh exact lifting history, current-load notes, recovery provenance and both dashboard views; verify and publish.

## 2026-11-25 — log assessment run and preview Thursday

511. Log `hybrid-2026-10-26-w5-wed-2026-11-25` against `hybrid-2026-10-26-wed-intervals-508`. Athlete confirms **3.48 miles**. Screenshots show the full W5 assessment dose: **10-minute warmup, 4 minutes at 6:35/mi, 3-minute recovery, 4 minutes at 6:26/mi, 10-minute cooldown**. Eight work minutes and 31 minutes from the interval rows. Rounded segment distances total 3.47 mi; use the confirmed 3.48 for actual mileage. Preserve displayed segment HR/power/cadence, mile splits and HR zones in cardio history. The split rows total 30:58 and zones 30:55; these do not overwrite the interval durations or imply extra work/rest.

**Assessment completion, effort review pending.** Both reps meet the one-sided 6:45-or-faster check at the prescribed 6:40 target, and the intended work/recovery are recorded. RPE is not visible and was requested; store both rep efforts and cap result as unknown. Do not infer effort from heart rate or pace. [Assessment rules](../program/assessments.md) grant no ordinary hit/miss/comfortable credit for this planned reduced dose. Preserve the normal 6:40/3×4 reference, prior normal hit classification and count of two; reset at W5 end, not today. The saved unused **6:35** award remains conditional with effort validation pending, without creating, consuming or prematurely cancelling it. Its first normal opportunity remains December 1, subject to eligible W5 completion and the existing [carry rules](../program/run-credit.md#assessment-counters-and-carried-award).

Add the confirmed run once to the standing sole current pair: **Evo SL 28.27 → 31.75 miles**. Preserve the inactive Vomero record and all earlier additions. W5 now has **three completed sessions, 35 lifting sets, eight running work minutes, 3.48 confirmed running miles and no bike actuals**. Ordinary recovery is assumed good under the athlete directive; no new observed recovery or ab/Achilles/elbow response is supplied. Pending effort does not itself establish fatigue or a new injury.

Generate **Thursday November 26 — Upper B, preview**, `hybrid-2026-10-26-thu-upper-b-511`, **20 effective Stage D sets, no cardio**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench | 137.5 lb preferred; 140 if +2.5 total unavailable and +5 smallest | 3×6–8 | 2–3 | 3 min |
| T2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | ≥3 | 2 min |
| T3 | DB lateral raise | 35 lb | 4×12–20 | First three 1–2; final 0–1 | 2 min |
| T4 | Pull-up | Calibrate — smallest safely attachable added load available | 2×6–12 | 2 | 2–3 min |
| T5 | Cable pushdown | 50 lb | 3×10–15 | First two 2; final 0–1 | 2 min |
| T6 | Seated cable row | 120 lb | 2×8–12 | 2 | 2–3 min |
| T7 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| T8 | Straight-arm cable pulldown | 50 lb | 2×10–15 | 1–2 | 2 min |

**Apply T1 and T4's independent November 19 awards once.** T1 135×8/8/8 at RIR 2 reached all ceilings; prescribe the smallest available increment, preferably +2.5 lb total. T4 BW/0 added×12/12 at RIR 2 qualifies for the smallest safely attachable added load. Numeric pull-up increment/equipment availability is unknown, so prescribe calibration rather than fabricate pounds. Record actual added load when performed. If no suitable setup exists or the smallest increment prevents six reps at 2 RIR, retain BW and review. For incline, use a smaller increment if possible or hold 135 if the rep floor at intended reserve cannot be met. Mark these awards applied to this prescription and reset qualification counts before changed loading; keep actual loads 135/0 until performed. Monday-slot increases are independent.

Hold remaining Thursday loads from their own November 19 actuals: preacher 75×9/8 at RIR 3; lateral 35×12/13/12/12 at RIR 2/2/2/0; pushdown 50×10/10/10 at RIR 2/2/1; seated row 120×9/9 at RIR 2; straight-arm pulldown 50×12/11 at RIR 2. None reached every ceiling. Retain the local preacher floor ≥3 RIR, permanent cable-curl replacement and BW-only/max-two-set/≥3 RIR ab limit. T7 BW15/15 at RIR 5 does not clear loading. No new lift exposure, completed heavier load or stage advance is inferred by generation.

Live date is **Wednesday November 25, America/New_York**; Thursday is upcoming. The one-week override still omits the original Wednesday delts/arms A and bike, preserves Friday lifting/Saturday running and resumes the standing schedule November 30. No test is selected. Updated whole-week budget uses actual Wednesday 3.48 + planned Saturday: no-test **7.742653898768811 mi**, upper **8.350588235294118**; optional exact-5K branch **8.939797137657258**, upper **9.528032431774904**. Both below 15; only 3.48 is performed. Preserve prior Watch files, normal run counters/sources, bike tolerance, lifting actual history and all unrelated slot awards. Refresh state and both dashboard views, verify and publish.

## 2026-11-26 — confirm run effort and activate Upper B

512. Athlete confirms **“Rpe was 8,8 and then generate today if needed.”** Resolve **RPE 8/8, final 8** for the existing November 25 assessment run `hybrid-2026-10-26-w5-wed-2026-11-25`. Its two four-minute reps at 6:35/6:26, prescribed three-minute recovery and final effort cap ≤8 are now fully reviewed under the standing ordinary-recovery assumption. Preserve literal paces, all other screenshot metrics, confirmed 3.48 miles and the original `hybrid-2026-10-26-wed-intervals-508` prescription. This is an effort follow-up, not another run or shoe addition.

The W5 assessment session is complete with the effort requirement met. Under [assessment](../program/assessments.md) and [run-credit](../program/run-credit.md#assessment-counters-and-carried-award) rules, it adds no ordinary hit/miss, comfortable credit, pace increase or successful-normal-dose replacement. Keep normal 6:40/3×4, historical normal hit count two and saved unused 6:35 award. Resolve this run's effort gate, while retaining the remaining eligible-W5-completion and first-normal-opportunity review conditions. Do not apply, cancel or enlarge the award, or reset counters early. A test or other clearing event still governs the saved award. RPE confirmation does not supply observed recovery or local symptom clearance.

Today is **Thursday November 26, America/New_York, W5**. Activate the already-prepared `hybrid-2026-10-26-thu-upper-b-511` unchanged: **20 Stage D sets, no cardio**, same order and limits:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench | 137.5 lb preferred; 140 if +2.5 total unavailable and +5 smallest | 3×6–8 | 2–3 | 3 min |
| T2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | ≥3 | 2 min |
| T3 | DB lateral raise | 35 lb | 4×12–20 | First three 1–2; final 0–1 | 2 min |
| T4 | Pull-up | Calibrate — smallest safely attachable added load available | 2×6–12 | 2 | 2–3 min |
| T5 | Cable pushdown | 50 lb | 3×10–15 | First two 2; final 0–1 | 2 min |
| T6 | Seated cable row | 120 lb | 2×8–12 | 2 | 2–3 min |
| T7 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| T8 | Straight-arm cable pulldown | 50 lb | 2×10–15 | 1–2 | 2 min |

Retain #511's adaptation review: T1 November 19 135×8/8/8 at RIR 2 and T4 BW×12/12 at RIR 2 supplied their independent increases, already applied once to this prescription. Activation does not consume either source again, reset qualification again, update actual loads or create an exposure. Pull-up loading remains equipment-dependent calibration; if no suitable added load is available or six reps at 2 RIR cannot be maintained, use a smaller increment if available or retain BW and review. Other Thursday loads remain below their all-set ceilings; preserve the local preacher floor and bodyweight-ab ceiling. No cardio is added from the omitted Wednesday session.

Refresh current-day readiness using the standing assumed-good policy. Remove preview labels and mark Thursday today, while keeping it unperformed. Resolve the pending effort question in recovery state; retain all unrelated questions, observed recovery history and active local restrictions. The run remains November 25, live date advances to November 26, and Friday/Saturday/Sunday stay upcoming under the existing one-week override.

W5 totals remain **three completed sessions, 35 lifting sets, eight run work minutes, 3.48 miles and no bike actuals**. Evo SL remains **31.75 miles**. Preserve lifting history, all Watch files, normal running state, carried-award sources, bike tolerance and schedule restoration on November 30. Verify state/cache consistency and publish the activated dashboard.

## 2026-11-26 — log Upper B and preview Friday

513. Log `hybrid-2026-10-26-w5-thu-2026-11-26` against original prescription `hybrid-2026-10-26-thu-upper-b-511`, activated by #512. **20 Stage D working sets**, no cardio prescribed or reported. The [dated actuals](lifting-log.md#2026-11-26--hybrid-v11-w5-thursday-upper-b) preserve every set, original target and literal zero RIR. Ordinary post-session recovery uses the [standing assumption](../program/readiness.md); no new observed recovery or elbow/ab/Achilles response is supplied.

| Slot | Actual load × reps; RIR | Adaptation |
|---|---|---|
| T1 | 140×8/7/7; 3/2/2 | All sets support the heavier load. Hold 140 and build toward 8/8/8; no further award. Actual availability of 137.5 remains unreported. |
| T2 | 75×8/8 per arm; 3/3 | Hold 75 at ≥3 RIR. One fewer first-set rep than November 19 does not establish persistent decline. |
| T3 | 35×13/14/14/13; 2/1/1/0 | Hold 35; no all-set 20 ceiling. First set improves 12→13 at matched RIR2; later-set effort differs. Final0 is permitted. |
| T4 | +10×9/9; 2/2 | Establish 10 lb **added external load**, body mass/attachment unreported. Hold +10 and build toward 12/12. |
| T5 | 50×10/10/10; 1/1/0 | First two sets closer to failure than intended2; final0 permitted. Keep50 as reference, target2/2/0–1, reduce if ten reps cannot fit the reserve. |
| T6 | 120×10/8; 2/2 | Hold120. First set gains one rep, second loses one; total18 unchanged. Neither reaches12. |
| T7 | BW×15/15; 5/3 | Keep BW only, max two sets and ≥3RIR. No new loading clearance. |
| T8 | 50×12/11; 2/1 | Hold50. Same reps with a closer final set; neither reaches15. |

Under [ordinary lift progression](../program/lift-progression.md), no new load award is earned. T1/T4 complete the independent November19 awards already applied once by #511; preserve source-use metadata and do not consume them again. Record actual loads140/+10 without changing Monday incline state. Raw exposures increment once: T1/T3/T4/T5/T6/T8 become5, replacement T2 becomes3, BW T7 substitute becomes4. Qualifying counts remain0. Baseline T7 cable-crunch actuals/progression remain untouched.

Preserve old reference/history before new anchors at T1's changed load/first-set RIR, T4's added load and T5's changed first-set RIR. Append other same-load first-set observations; actual rest/setup remain unreported. No three-exposure plateau, persistent decline, local cut or extra-set trial is established by these results. Do not compare ramp work or different slots as ordinary matched exposures. All active local restrictions and permanent replacements remain.

Automatically prepare **Friday November27, W5 Delts/arms B + bike — preview**, prescription `hybrid-2026-10-26-fri-delts-arms-b-513`. Live date remains ThursdayNovember26 in America/New_York. Apply the [Friday template](../program/saturday.md), achievedD, current independent Friday loads and [W5 assessment ceiling](../program/assessments.md): **13 lifting sets + 15 minutes bike**.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| S1 | DB lateral raise | 35 lb | 4×12–20 | First three1–2; final0–1 | 2 min |
| S2 | Incline DB curl | 30 lb | 2×8–12 | First1–2; final0–1 | 2 min |
| S3 | Cable pushdown | 50 lb | 3×10–15 | First two2; final0–1 | 2 min |
| S4 | Reverse pec deck | 145 lb | 2×12–20 | 1–2 | 2 min |
| S5 | Cable reverse curl | 27.5 lb | 1×15 | ≥4 | 2 min |
| S6 | Cable wrist curl | 27.5 lb | 1×15 | ≥4 | 2 min |

November20 matching actuals support unchanged Friday loads: lateral35×15/14/14/14, incline curl30×8/8, pushdown50×10/10/10, reverse pec145×15/19. Curl30 is the full-dose demonstrated load after unavailable27.5s, not a new earned increase; T2's local minimum3RIR does not transfer to S2. Pushdown's own prior first two sets wereRIR1; keep2RIR there and lower load if needed for the10-rep floor. Today's similar Thursday deviation reinforces the effort reminder without transferring actuals or credit.

Cautious forearms remain one15-rep set each at27.5 and ≥4RIR. November20 reversecurl15 gives zero ordinary qualifications; wristcurl20 gives one of the two required. Preserve that one count, but do not silently raise the cautious rep prescription or add a W6-only second set. No calves in this session.

Bike **15 minutes after lifting, RPE3 (acceptable2–4)**; no mandatory wattage/HR target. Saved settings **height10.5, seat+4, handle+3**. Retain the already-issued bike prescription `hybrid-2026-10-26-fri-bike-508` linked to the new lifting preview. November20 normal25-minute tolerance remains validated by #509; W5's15-minute ceiling controls the current dose. Do not reset normal tolerance, add a completed ride, or make up omitted Wednesday minutes. No Watch file needed for cycling.

W5 now has **four completed sessions, 55 lifting sets, eight run work minutes, 3.48 confirmed miles and zero bike actuals**. Friday/Saturday/Sunday remain unperformed; no completed-week review yet. Saturday no-test assessment remains planned and the optional5K unselected. Normal recurring schedule resumesNovember30. All run actuals/targets/counters/carried credit, shoe mileage and existing Watch files remain unchanged. Refresh lifting history, state and both dashboard caches together, verify consistency and publish.

## 2026-11-27 — activate Friday delts/arms B

514. Athlete requests **“Generate today.”** Today is FridayNovember27 in America/New_York, W5. Activate the prepared `hybrid-2026-10-26-fri-delts-arms-b-513` unchanged: **13 Stage D lifting sets, then 15 minutes bike**. Use the [standing ordinary-recovery assumption](../program/readiness.md); this request supplies no observed recovery or new symptom clearance. Preserve the original prescription identity and all completed actuals.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| S1 | DB lateral raise | 35 lb | 4×12–20 | First three1–2; final0–1 | 2 min |
| S2 | Incline DB curl | 30 lb | 2×8–12 | First1–2; final0–1 | 2 min |
| S3 | Cable pushdown | 50 lb | 3×10–15 | First two2; final0–1 | 2 min |
| S4 | Reverse pec deck | 145 lb | 2×12–20 | 1–2 | 2 min |
| S5 | Cable reverse curl | 27.5 lb | 1×15 | ≥4 | 2 min |
| S6 | Cable wrist curl | 27.5 lb | 1×15 | ≥4 | 2 min |

Keep #513's adaptation review from November20 same-slot actuals: lateral35×15/14/14/14, curl30×8/8, pushdown50×10/10/10 and reversepec145×15/19 do not reach all rep ceilings. Retain the demonstrated30lb curl load. First two pushdowns target2RIR; reduce load if ten reps cannot fit that reserve, since the previous Friday and latest Thursday first two sets wereRIR1. Thursday actuals do not supply Friday progression credit. Final0–1 remains permitted for S1/S2/S3. Forearms remain deliberately cautious: one15-rep set each at27.5 and ≥4RIR, preserving wristcurl's one ordinary ceiling qualification without granting a load or W6 set increase. No calves in this session.

Bike remains **15 minutes after lifting, RPE3 (acceptable2–4)** under the [W5 assessment limit](../program/assessments.md). Saved settings: **height10.5, seat+4, handle+3**. Retain bike prescription `hybrid-2026-10-26-fri-bike-508` and validated normal25-minute tolerance; no completed ride, duration progression or replacement for omitted Wednesday cycling. No Watch file needed.

Mark Friday today in both dashboard views and activate S1–S6/bike metadata. Preserve loads, original prescription sources, actuals/exposure counts, qualification, anchors, local restrictions, running credit and shoe mileage. W5 totals remain **four completed sessions, 55 lifting sets, eight run work minutes, 3.48 miles and zero bike actuals**. Saturday/Sunday remain upcoming and normal recurring schedule resumesNovember30. Verify and publish.

## 2026-11-27 — log Friday, reset pushdowns and preview Saturday

515. Log FridayNovember27 W5 delts/arms B against `hybrid-2026-10-26-fri-delts-arms-b-513`, activated #514. [Lifting actuals](lifting-log.md#2026-11-27--hybrid-v11-w5-friday-deltsarms-b): **10 known working sets** of13 prescribed. Lateral35×15/12/13/13 RIR2/2/2/0; inclinecurl30×8/9 RIR1/0; pushdown30×10/10 RIR5/3; reversepec145×14/14 RIR2/1, with finalRIR1 confirmed by follow-up. Wrist/reverse curls explicitly skipped. Third prescribed pushdown set is unreported, not fabricated or labeled explicitly skipped. Preserve original50lb/three-set pushdown prescription and literal zeroRIR actuals. Bike15min/115Waverage/Z2 recorded separately; numericRPE remains unknown after the bundled follow-up answered only pec-deck RIR.

Hold lateral35, inclinecurl30 and reversepec145: none reached every rep ceiling. Friday exposures increment once for S1/S2/S3/S4 to5/5/4/5; S5/S6 remain3 each with their last performed actuals unchanged, including wristcurl's one prior qualification. S1 firstset remains15atRIR2, later total reps lower without a persistent-decline pattern. S2 firstsetRIR2→1 and S4 firstsetRIR3→2 require new reference anchors with old anchors preserved; no unmatched-effort decline or plateau finding. No new load award.

**Athlete directive: all pushdown instances restart at30lb and progress from there to rebuild triceps tendon strength.** Apply to M4/T5/S3 prospectively, preserving earlier50lb actuals. Friday's two30lb sets were confirmed **fine during and after**; this does not establish next-morning response, full three-set tolerance or a diagnosis. Record the local [pushdown rebuild](injury-log.md#2026-11-27--pushdown-rebuild-at-30-lb), mirrored in the [progression rule](../program/lift-progression.md#pushdown-rebuild-from-november-27) and all three day modules.

Next pushdown dose: **30lb starting, normal achieved-stage set count (three inD), 10–15reps, ≥3RIR on every set, rest2min**. The RIR floor is the coaching choice for this rebuild; the athlete explicitly requested the load reset. Suspend final0–1 for these slots while rebuilding. Preserve pre-reset actuals/anchors in history, reset qualification and collect fresh full-dose references; no old50lb credit or automatic return to50. Once every prescribed set in a slot reaches15 at≥3RIR with comfortable response, use the smallest available increment and update that slot's override independently. Thirty is a starting load, not a permanent ceiling. A lower load or stopping aggravating work takes precedence over forcing the rep floor. No stage rollback, broad biceps hold or running freeze follows from this local directive.

[Friday bike](cardio-log.md#2026-11-27--hybrid-v11-w5-friday-bike): **15minutes,115Waverage,Z2**, performed under `hybrid-2026-10-26-fri-bike-508`. RPEunreported; do not infer3 fromZ2. Preserve validated normal25-minute tolerance and equipment settings height10.5/seat+4/handle+3. Latest assessment-ride effort/subsequent tolerance remains distinct from established normal tolerance. Do not infer Friday symptoms from prior reports or count bike distance as running mileage.

Automatically prepare **SaturdayNovember28 W5 assessment OptionB — preview**, prescription `hybrid-2026-10-26-sat-intervals-515`, under the standing ordinary-recovery assumption. Live local date remains FridayNovember27, despite UTCNovember28. No test is selected. Exact workout:

1. 10minutes easy running; up to5 extra if needed.
2. 6minutes at7:10/mile.
3. 2minutes easy jog/walk recovery.
4. 6minutes at7:10/mile, finalRPE≤7; slow if needed to respect the cap.
5. 10minutes easy jog/walk cooldown.

**12work minutes,34minutes total** before optional extra warmup. November21's full3×6 at actual7:09/6:54/6:43 andRPE7/7/7 passed at the saved7:10target. W5 [assessment rules](../program/assessments.md) prescribe2×6 at that pace, not an ordinary pace/minute progression. Preserve normal430s/mi/18min/3×6 and hit1; no early counter reset, new ordinary credit or successful-normal-dose replacement. Tuesday's saved unused6:35award and existing eligibility conditions remain unchanged. Local pushdown rebuilding does not restrict this run.

Whole-week budget: confirmedWednesday3.48 + prescribedSaturday = **7.74265389876881mi**, upper **8.350588235294117mi**, below15. Upper includes7:05work fast-edge and5 extra warmup minutes; easy budget8:30/mi. Optional exact5K branch remains unselected. Future mileage is not logged or added to EvoSL. Build and decode-check [Saturday Watch workout](../runs/2026-11-28.workout), with work-only7:05–7:15 pace alerts and one recovery between reps; preserve all older files.

W5 totals: **five sessions reported,65known lifting sets,eight run work minutes,3.48confirmed miles,15bike minutes**; third Friday pushdown set remains unknown. Saturday/Sunday are unperformed, current manageability unreviewed, and the original Wednesday lift/bike stays omitted. Refresh all affected state, lifting history, current-load references and dashboard caches together; verify and publish.

## 2026-11-28 — swap weekend legs and run

516. Athlete: **“Swap tomorrow and today bro I can’t run today I’m not in the mood.”** Resolve today as SaturdayNovember28 in America/New_York. Amend this week's existing override for these two days only: **Saturday legs; SundayNovember29 the moved assessment run**. Preserve the superseded weekend entries, prior run prescription and original Watch files as rescheduled/unperformed history. This request reports preference, not fatigue, illness, injury, or completed/skipped training. Ordinary readiness remains assumed good; existing local limits stay active. The standing Friday-lift/Saturday-run schedule resumes with the normal week on November30.

Generate today's `hybrid-2026-10-26-sat-legs-516`, using the independent L-slot actuals from MondayNovember23, five days ago. **17 effective Stage D sets; no cardio:**

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| L2 | Leg-press calf raise | 380 lb | 4×10–15 | 1–2 | 2 min |
| L3 | Hack squat | 135 lb starting | 3×6–10 | 2 | 2–3 min |
| L4 | Seated leg curl | 110 lb | 3×8–12 | 2 | 2 min |
| L5 | Leg extension | Calibrate — smallest available increment above125 lb | 3×10–15 | 1–2 | 2 min |
| L6 | 45-degree back extension | Calibrate — smallest available increment above25 lb | 2×8–12 | 2 | 2 min |

**Apply the two earned increases once:** November23 L5 125×15/15/15 atRIR2 and L6 25×12/12 atRIR2/5 reached every ceiling with intended reserve or more. Their independent sources are now applied to #516 and qualification resets1→0 before changed loading. Numeric increments/implements remain unreported, so keep load selection as calibration. If the smallest increment prevents the floor at intended reserve, use a smaller increment if available or hold125/25 respectively and review. Preserve actual loads125/25 and existing anchors until new performance is logged; no heavier actual or extra exposure is invented.

Hold calves380 after12/13/13/13 atRIR2/2/2/1; continue only if Achilles comfortable. Hold hack135 starting after6/6/6 atRIR2/2/1, restoring about2RIR on every set and reducing later load if six reps cannot fit that reserve. Hold seatedcurl110 after9/10/8 atRIR2. None reached all ceilings. L1 remainsBW/two-set/≥3RIR despite15/15 atRIR4; no ab-loading clearance. Keep triceps30lb rebuild and all unrelated slot records unchanged.

[Move the assessment run to Sunday](cardio-log.md#2026-11-28--move-assessment-run-to-sunday), prescription `hybrid-2026-10-26-sun-intervals-516`: **10min easy +6min at7:10/mi +2min easy recovery +6min at7:10/mi +10min easy cooldown**, finalRPE≤7. Twelve work minutes,34minutes total; optional extra warmup remains at most5minutes. Tomorrow follows legs: use the effort cap and slow if needed, with no added work or forced pace. No5K selected. Preserve normal430s/mi/18min/3×6, counters, prior actuals and all carried awards; this is rescheduling, not progression or a no-count result. Old `runs/2026-11-28.*` stay verbatim; build/decode the date-correct [Sunday Watch workout](../runs/2026-11-29.workout).

The same-week mileage budget is unchanged: Wednesday3.48 actual + Sunday planned =7.74265389876881mi, upper8.350588235294117mi, below15. Do not add planned miles to shoe totals. Friday bike follow-up dates become Saturday lifting/Sunday running, both unperformed; its actuals and validated normal25-minute tolerance remain.

Update current-day and week dashboards from this amended schedule. W5 totals stay **five reported sessions,65known lifting sets,eight run work minutes,3.48confirmed miles,15bike minutes**, with Friday's third pushdown set still unreported. Today's legs and Sunday's run are not completed. After logging today's legs, generate the moved Sunday run next rather than a duplicate leg workout. Verify and publish.

## 2026-11-28 — log moved legs and preview Sunday run

517. Record the [Saturday leg session](lifting-log.md#2026-11-28--hybrid-v11-w5-saturday-legs-moved-from-sunday) against the original `hybrid-2026-10-26-sat-legs-516` prescription: **17 working sets**, with no cardio or new symptom report. Preserve the prescribed 110 lb curl and calibration instructions separately from performed loads. Actuals:

| Slot | Load × reps | RIR |
|---|---|---|
| L1 — Bodyweight decline crunch | BW×15 / BW×12 | 3 / 3 |
| L2 — Leg-press calf raise | 380×10 / 380×10 / 380×10 / 380×10 | 2 / 2 / 2 / 2 |
| L3 — Hack squat | 135×6 / 135×6 / 135×6 | 2 / 2 / 2 |
| L4 — Seated leg curl | 115×10 / 115×10 / 115×10 | 2 / 2 / 2 |
| L5 — Leg extension | 130×15 / 130×15 / 130×13 | 2 / 2 / 2 |
| L6 — 45-degree back extension | 26.2×12 / 30.8×12 | 5 / 5 |

Loads retain the existing pound convention, including both exact decimal back-extension loads. Increment each L-slot's raw exposure once, 5→6; L1 updates only its temporary bodyweight substitute. Preserve its baseline hanging-leg-raise record. All qualifying counts remain zero; this log earns no further load award under [ordinary progression](../program/lift-progression.md#ordinary-progression).

- **Calves:** hold 380 lb for 4×10–15 at 1–2 RIR. First-set reps fell 12→10 at the same reported RIR 2 versus November 23. Preserve that fixed reference. One drop is not the [persistent decline](../program/adjustments.md#compare-performance) required for a rollback; actual rest/setup and Achilles response are unreported. Monitor without diagnosing fatigue, cutting sets, lowering the reference or attributing the change to cycling.
- **Hack squat:** retain 135 lb for 3×6–10 at about 2 RIR. All three sets now meet the intended reserve; the previous final set was RIR 1. Build reps before another increase.
- **Seated curl:** retain the athlete's demonstrated 115 lb for 3×8–12 at about 2 RIR. This was above the prescribed 110, but all three sets fit range and reserve. Preserve the old-load reference and establish a new 115×10, RIR 2 reference; no additional award at ten reps.
- **Leg extension:** the increase already applied in #516 is now performed at 130 lb. Hold 3×10–15 at 1–2 RIR because the third set reached 13, not 15. Archive the 125 lb reference and establish 130×15, RIR 2. Do not consume the November 23 source again.
- **Back extension:** the #516 increase was performed at mixed 26.2/30.8 lb loads. Use **30.8 lb as the next starting load for 2×8–12 at about 2 RIR**. One set at 30.8 with extra reserve does not establish the full two-set dose or earn another increase. Preserve the old 25 lb reference and exact mixed-load calibration; a new full-dose reference at 30.8 remains pending. Reduce if the later set cannot reach eight with the intended reserve. Do not consume the November 23 award again.
- **Abs:** retain BW, maximum two sets of 10–15 at ≥3 RIR. No new symptom response or added-load clearance. The separate 30 lb pushdown rebuild and other slots remain unchanged.

Standing ordinary recovery is **assumed good**, not an observed report. This supplies next-workout readiness without clearing local restrictions. Record Saturday's completed lifting as follow-up to Friday's 15-minute bike, including the isolated calf drop. Bike numeric effort and Sunday's run remain pending; preserve the already-validated normal 25-minute cycling tolerance.

Automatically publish **Sunday November 29 — preview**, retaining the existing `hybrid-2026-10-26-sun-intervals-516` and unchanged [Watch workout](../runs/2026-11-29.workout): **10 minutes easy, 2×6 minutes at 7:10/mi with one 2-minute easy jog/walk recovery between, then 10 minutes easy cooldown**. Final-rep **RPE ≤7**; slow if needed after legs. Optional extra warmup is at most five minutes. This is the same W5 no-test assessment dose: **12 work minutes, 34 minutes total** before optional warmup. No additional ordinary progression credit or new test selection. Normal longer-run 7:10/18 minutes/3×6, counters, Tuesday's unused 6:35 award and its eligibility gates remain unchanged. No early assessment reset or W6 advancement.

Live local date remains Saturday November 28; logging does not advance it. W5 now has **six reported sessions, 82 known lifting sets, eight run work minutes, 3.48 confirmed miles and 15 bike minutes**. Friday's third pushdown set remains unreported and its forearms skipped. Sunday is upcoming and unperformed; week review remains open. The same projected weekly mileage (7.74265389876881 miles, upper 8.350588235294117) stays below 15; no planned mileage enters shoe totals. Normal recurring schedule resumes Monday November 30; the next normal matching leg date is Sunday December 6, with no duplicate legs tomorrow. Refresh history, state and both caches together, verify and publish.

## 2026-11-29 — skip run for tiredness

518. Athlete reports **“I’m tired. Can I skip the run?”** Resolve the live date as **Sunday November 29 in America/New_York**, despite UTC November 30. Skip today's moved W5 assessment run `hybrid-2026-10-26-sun-intervals-516` and rest. Preserve the original 2×6 at 7:10/mi prescription and dated Watch file as history, with no active run download. Record [nonperformance](cardio-log.md#2026-11-29--w5-sunday-run-skipped), not a performed run, pace miss or mileage. Missed work is not made up.

Apply the [readiness policy](../program/readiness.md): the explicit tiredness report supersedes assumed good current recovery. Record it as next-day general recovery after Saturday's legs without attributing cause or inventing local symptoms. There is no evidence of persistent widespread fatigue across sessions or multiple declining core slots, so no global-fatigue flag, automatic seven-day Option C, stage rollback or fixed two-exposure return is imposed. Preserve existing local restrictions. Review current readiness and each run's actual gap before prescribing resumed work under [run return](../program/run-return.md).

Close [W5 outcomes](weekly-summary.md#2026-11-29--w5-outcomes-and-readiness-review): **six reported sessions, 82 known lifting sets, eight run work minutes, 3.48 miles and 15 bike minutes**. Friday's third pushdown set remains unreported, both forearm exercises skipped, and the omitted Wednesday lift/bike stays omitted. Current tiredness leaves manageability unconfirmed. Live calendar remains W5/November 29 and achieved lifting Stage D remains unchanged.

Under [assessment credit](../program/run-credit.md#assessment-counters-and-carried-award), clear both prospective run hit/miss/comfortable counters at week outcome close. **Cancel the unused Tuesday 6:35 award permanently**: skipped prescribed assessment work and current poor readiness are explicit cancellation events. Preserve the November 10/17 sources and the prior validated Wednesday assessment result; do not label those completed runs as poor-recovery performances. A later recovery report cannot revive cancelled credit. Normal Tuesday **6:40/3×4** and longer-run **7:10/3×6**, last successful normal doses, actual dates and original classifications remain unchanged. No speed or volume penalty is fabricated.

Friday bike follow-up now records Sunday running as skipped. It supplies no running-tolerance validation; numeric bike effort remains unknown. Preserve recorded Saturday lifting, established normal 25-minute tolerance and saved equipment settings. No causal cycling attribution.

Generate the next scheduled day, **Monday November 30 — W6 preview**, as `hybrid-2026-10-26-mon-recovery-518`: **provisional rest/readiness review**, with Upper A still the next scheduled lift. If still tired, rest; if readiness improves, revise promptly to an appropriate Upper A prescription using saved performance and local limits. No full lifting dose or discretionary increases are issued while current tiredness remains unresolved. This follows the prior acute-readiness handling in #491 and does not automatically skip Monday, impose a fixed waiting period or make up Sunday's run. W6 week view shows the recurring schedule as conditional/unperformed, not seven issued workouts. Update state and caches together, validate and publish.

## 2026-11-30 — generate lighter Upper A

519. Athlete requests **“generate and publish today”**, Monday November 30, W6 in America/New_York. Yesterday's report was tiredness and the moved run was skipped. Ask once whether tiredness has cleared; no current recovery answer has arrived at generation. The training request supports preparing an appropriate session but does not establish symptom resolution or recovered normal-dose readiness. Replace the readiness-only preview with **today's lighter Upper A**, `hybrid-2026-10-26-mon-upper-a-light-519`, unperformed and not a preview. Sunday remains skipped; no makeup run.

Use the [reduced-lifting calculation](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) as a **one-session coaching adjustment** to the effective normal 18-set Monday snapshot: 1/2/2/4/3/2/2/2 → **1/1/1/2/1/1/1/1 = 9 sets**. Preserve achieved Stage D, last tolerated-stage evidence, last completed lift November 28 and matching Upper A November 24. This does not diagnose global fatigue, start seven days of Option C, impose a new gap-return sequence or permanently change the program. The acute readiness review remains active. If still markedly tired, rest; if recovery improves, the prescription can be revised promptly.

| Slot | Exercise | Starting load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 145 lb | 1×4–6 | About 4 | 3–4 min |
| M1b | Incline barbell bench — back-off | 135 lb | 1×6–8 | About 4 | 3–4 min |
| M2 | Incline DB curl | 25 lb | 1×8–12 | About 4 | 2 min |
| M3 | DB lateral raise | 30 lb | 2×12–20 | About 4 | 2 min |
| M4 | Cable pushdown | 30 lb | 1×10–15 | About 4 | 2 min |
| M5 | Lat pulldown | 160 lb | 1×8–12 | About 4 | 2–3 min |
| M6 | Decline crunch — bodyweight | BW | 1×10–15 | About 4 | 2 min |
| M7 | Chest-supported row | 70 lb | 1×8–12 | About 4 | 2–3 min |

No cardio, single or final 0–1 set. Starting loads are calibrated prescriptions: reduce them if the rep floor cannot fit about four reps in reserve. Back-off 135 and lateral 30 are temporary selections to increase reserve, not new performed loads or cancellations of established 140/35 references. November 24 first-set performance supports starting 145 top, 25 curl, 160 pulldown and 70 row with fewer reps/higher reserve, subject to today's response. M4 follows the athlete's 30 lb tendon rebuild, preserving the independent three-set normal dose and ≥3 RIR floor; no Friday performance is copied into Monday actuals. M6 stays bodyweight-only within its two-set/≥3 RIR ceiling.

November 24 **M1a 145×6 at RIR 2** and **M7 70×12/12 at RIR 2** earned independent increases. Save their normal actions and keep their qualifying counts at one, sources **unconsumed**; neither increase is applied to today's reduced session. Other Monday normal actions remain saved, including M1b's established 140 lb with no new award. This temporary dose earns no ordinary progression or plateau credit. Keep every actual, exposure, fixed reference, prior source-use record and unrelated slot unchanged.

Update the live calendar to W6/November 30 without stage advancement or completed work. W6 actual totals remain zero. The one-time W5 rearrangement has ended; retain its historical entries and six reported sessions/82 known sets/3.48 miles. W6 future days stay scheduled and unperformed, with exact doses pending their own readiness and restrictions. The cancelled Tuesday 6:35 carry stays cancelled; run normal references, Watch files, shoe totals and cycling tolerance remain unchanged. Publish the exact table, November 24 same-slot references, rest times and adaptation rationale together; verify before reporting success.

## 2026-11-30 — good recovery full Upper A

520. Athlete explicitly reports **“Today’s recovery is good. Generate the full program.”** Interpret this in context as today's full Monday Upper A, replacing the earlier unperformed lighter session. Resolve the isolated November 29 readiness issue using the current November 30 self-report. Archive the acute override and reduced snapshot as resolved/superseded, remove only the acute-readiness gate, and retain all local restrictions. No global-fatigue flag, illness/gap return sequence or stage rollback had been established, so no additional waiting period is needed. Current good recovery is not a retrospective claim that Sunday's recovery was good or that all W5 work was completed/manageable.

Issue `hybrid-2026-10-26-mon-upper-a-520`, **Monday November 30, W6, achieved Stage D: 18 effective working sets**, not a preview. The nine-set `hybrid-2026-10-26-mon-upper-a-light-519` is superseded without a reported completion; preserve it in history. No cardio, makeup run or heavy single.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 147.5 lb; 150 lb if +2.5 total unavailable | 1×4–6 | 2 | 3–4 min |
| M1b | Incline barbell bench — back-offs | 140 lb | 2×6–8 | 2–3 | 3–4 min |
| M2 | Incline DB curl | 25 lb | 2×8–12 | First 1–2; final 0–1 | 2 min |
| M3 | DB lateral raise | 35 lb | 4×12–20 | First three 1–2; final 0–1 | 2 min |
| M4 | Cable pushdown | 30 lb starting | 3×10–15 | ≥3 throughout | 2 min |
| M5 | Lat pulldown | 160 lb | 2×8–12 | 2 | 2–3 min |
| M6 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| M7 | Chest-supported row | Calibrate — smallest available increase above 70 lb | 2×8–12 | 2 | 2–3 min |

**Apply two independent earned increases once**, using [November 24 same-slot actuals](lifting-log.md#2026-11-24--hybrid-v11-w5-tuesday-upper-a-moved-from-monday) and the [lift progression rules](../program/lift-progression.md): M1a 145×6 at RIR 2 qualifies 147.5 lb, or 150 only if +2.5 total is unavailable. M7 70×12/12 at RIR 2 qualifies the smallest available equipment increment, whose exact value is unreported. Record each source consumed by #520 and reset qualification 1→0 before changed exposure. Keep actual loads 145/70 and original references until performance establishes the new loads; mark reference changes pending. If the increase prevents the rep floor at intended reserve, use a smaller increment if available or hold the previous load and review. Remove active deferred-action copies after restoring/applying them; preserve the copies in history so the sources cannot be reused.

M1b remains independently at 140 after 6/6 at RIR 2; its earlier award was already used, so no second increase. Hold M2 25 after 12/11, M3 35 after 15/13/12/13, and M5 160 after 10/8; none reached every ceiling. Normal final 0–1 is allowed only for today's M2/M3. M4 follows the athlete's ongoing 30 lb rebuild with three sets and ≥3 RIR throughout; last actual remains 50 lb and no other slot's 30 lb exposure is copied. M6 remains BW/two sets/≥3 RIR; good general recovery does not clear loaded ab work.

Update general/planning readiness as observed good. Resolve both run-state acute-readiness mirrors, leaving their next actions as dose/gap reviews rather than new run prescriptions. Preserve all actuals, normal targets, streak resets, Sunday nonperformance and the permanently cancelled Tuesday 6:35 carry. Friday bike's current readiness may improve, but its numeric effort stays unknown and skipped Sunday running cannot supply tolerance validation; established normal 25-minute tolerance remains unchanged. W5 totals and manageability remain unchanged, with current readiness now reviewed. W6 still has zero completed work; no stage advance, new exposure or shoe mileage. Refresh both dashboard caches, same-slot prior results and current-load notes; validate and publish.

## 2026-11-30 — log Upper A and preview Tuesday

521. Record [Monday November 30 W6 Upper A](lifting-log.md#2026-11-30--hybrid-v11-w6-monday-upper-a), session `hybrid-2026-10-26-w6-mon-2026-11-30`, against full prescription `hybrid-2026-10-26-mon-upper-a-520`. **All 18 working sets reported.** Preserve the original prescription, literal zero RIR and the exact mixed curl loads. The earlier lighter #519 session remains superseded/unperformed.

| Slot | Actual load × reps | RIR | Next matching action |
|---|---|---|---|
| M1a | 150×6 | 2 | Earn 152.5 lb, or 155 if +2.5 total unavailable |
| M1b | 140×6 / 140×7 | 3 / 2 | Hold 140; build toward both sets at eight |
| M2 | 25×12 / 30×11 | 4 / 0 | 30 lb starting calibration; full two-set dose pending |
| M3 | 35×15 / 35×16 / 35×13 / 35×12 | 2 / 1 / 1 / 0 | Hold 35; later-set progress recorded |
| M4 | 30×15 / 30×15 / 30×15 | 5 / 3 / 3 | Hold 30 per athlete; ≥3 RIR throughout |
| M5 | 160×10 / 160×8 | 2 / 2 | Hold 160 |
| M6 | BW×15 / BW×15 | 5 / 5 | BW only, maximum two sets, ≥3 RIR |
| M7 | 75×12 / 75×8 | 2 / 2 | Hold demonstrated 75 |

**M1a:** 150 is now the performed load, using an allowed #520 selection; availability of the smaller increment remains unreported. Mark that older award performed without consuming it again. The new normal top set independently reached six at RIR 2 and earns a **new unused** next-Monday increase under [incline progression](../program/lift-progression.md#incline-slots). Qualifying count becomes one; do not apply or consume this November 30 source until the changed prescription is issued. Keep the heavy-single record separate. Establish a new 150×6, RIR 2 reference, preserving the old 145 reference.

**M1b:** first-set RIR changed 2→3, so archive the old reference and establish 140×6 at RIR 3 rather than infer a decline. The second set improved to seven at RIR 2; no all-set ceiling. **M2:** retain both 25 and 30 actual loads. One 30×11 at RIR 0 supports 30 as the next starting calibration, not proof of two sets or another load award. Next matching normal prescription remains two sets of 8–12, first at 1–2 RIR and final at 0–1; reduce if the rep floor cannot fit that reserve. Preserve the old comparison window; new full-dose reference at 30 remains pending.

**M3:** total reps improved **53→56** at the same set count and reported effort pattern. Later-set progress counts; this is not a plateau or a load qualification because every set has not reached 20. Preserve its fixed first-set reference. **M5:** repeat 10/8 at RIR 2 is not three exposures without progress; retain its reference, load and two sets. **M7:** the #520 increase is now performed at 75. Establish that load's reference, hold 75 because the second set is eight, and preserve the already-consumed November 24 source. No further award.

**Pushdown directive:** [“Hold push down at 30”](injury-log.md#2026-11-30--pushdown-hold-at-30-lb) keeps the existing M4/T5/S3 rebuild at 30 lb and ≥3 RIR. Record M4's three-set ceiling performance, but grant no load award or banked qualification during the explicit hold. Current tendon response is unreported; Friday comfort does not establish Monday tolerance. Other pushdown days retain their own actuals and exposure counts. The hold is mirrored in the shared progression rule and active overrides. M6 remains a temporary BW substitute; do not change its baseline cable-crunch record or clear added ab loading.

Increment only reported Monday exposures once: M1a/M1b/M2/M3/M5/M6/M7 5→6; M4 pushdown 4→5. M1a ordinary exposures 4→5, heavy-single exposure unchanged. No new actuals for other slots. W6 becomes **one completed session, 18 lifting sets and zero cardio actuals**; live local date remains Monday November 30 despite UTC December 1. Ordinary recovery is assumed after the earlier explicit good report, without inventing observed next-day recovery or local comfort.

Automatically generate [Tuesday December 1 — preview](cardio-log.md#2026-11-30--w6-tuesday-preview-after-upper-a): **10 minutes easy + 3×4 at 6:40/mi, two 3-minute easy recoveries + 10 minutes easy**, final RPE ≤8. Twelve work minutes, 38 minutes total. Restore the last successful normal short-track dose after the planned W5 reduction; no short-track interruption or active return restriction exists. Counts remain zero; new credit requires actual completed normal work. The cancelled 6:35 carry cannot be reused. Saturday's separate missed-run review remains pending, with no makeup.

Whole-week prospective allowance estimates **10.193980848153215 miles**, upper **11.422784810126583**, below 15. It includes today's issued Tuesday prescription plus Saturday up to prior normal 3×6 only as a planning allowance; no Saturday workout or future miles are logged. Build/decode the date-correct Watch export, preserve all previous files, reconcile state/history/caches, validate and publish.

## 2026-12-01 — activate Tuesday with good recovery

522. Athlete reports **“recovery is good, generate today.”** Today is Tuesday December 1, W6 in America/New_York. Record good current general recovery and Monday’s observed next-day general recovery; no local symptom clearance or numeric metrics are inferred. Activate the existing unperformed preview **`hybrid-2026-10-26-tue-intervals-521`** without changing its dose, prescription identity or [Watch file](../runs/2026-12-01.workout).

**Exact workout:** 10 minutes easy warmup (up to five extra if needed), **3×4 minutes at 6:40/mi**, **two 3-minute easy jog/walk recoveries between reps**, then 10 minutes easy cooldown. **12 work minutes; 38 minutes total** before optional extra warmup. Final-rep **RPE ≤8**; slow if necessary. Work alerts 6:35–6:45/mi guide pacing and do not disqualify faster reps.

**Adaptation check:** preserve #521’s normal-dose restoration after the planned W5 assessment reduction. Last completed short-track intervals November 25 give a six-day gap, with no missed short-track workout or active return restriction. Calendar W6’s four-rep ceiling does not require a fourth rep. No new pace/minutes award: the cancelled 6:35 carry stays cancelled, counts remain 0/0, and fresh progression requires completed normal work. Good current recovery supports this prescription but does not retrospectively change November 25’s run-recovery evidence or validate Saturday’s skipped work. Saturday’s separate missed-run review remains pending.

The unchanged whole-week prospective allowance remains **10.193980848153215 miles**, upper **11.422784810126583**, below 15; Saturday’s allowance is not a prescription. Actual W6 running mileage remains zero. Preserve lift actuals, exposures, shoe mileage and all local restrictions. Update activation/readiness state and daily/week views together, retain Monday as done and Tuesday as today/unperformed, validate and publish.

## 2026-12-01 — log Tuesday and preview Wednesday

523. Log the athlete’s **4.42 miles, RPE 7/8/8** and three Apple Fitness screenshots as [Tuesday December 1, W6 intervals](cardio-log.md#2026-12-01--hybrid-v11-w6-tuesday-intervals), performed against `hybrid-2026-10-26-tue-intervals-521`. Work reps were **4 minutes each at 6:40/6:26/6:25**, with two displayed 3-minute recoveries. Ten-minute warmup/cooldown plus 1:19 open segment total **39:19**; preserve small display differences separately from the confirmed distance. Add the confirmed 4.42 miles once to Evo SL: **31.75 → 36.17 tracked miles**.

**Running adaptation:** full normal work passes the original 6:40 target plus five-second slow tolerance; both faster reps count. Final RPE8 meets the cap, with ordinary post-run recovery assumed under the standing directive and no extra interval rest reported. This is **fresh hit 1, misses 0** after the W5 reset. Hold normal **3×4 at6:40**: slowest rep400 seconds leaves zero all-rep headroom, final effort is above the comfortable ≤6 and volume-step ≤7 thresholds, and only one fresh hit exists. Do not resurrect the cancelled6:35 award or reuse November10/17 sources. No December8 run is issued yet; a further eligible hit can earn the next five-second pace step.

Automatically publish **Wednesday December2 — preview**, `hybrid-2026-10-26-wed-delts-arms-a-523`. Local calendar remains December1; no Wednesday work is completed. Last completed lifting was November30, so the last matching Wednesday date of November18 is not a lifting interruption. W5 deliberately omitted this session while other lifting continued; retain achieved StageD, with no makeup or return reduction.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| WE1 | DB lateral raise | 35 lb | 4×12–20 | 2–3 | 2 min |
| WE2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | 3 | 2 min |
| WE3 | Reverse pec deck | 145 lb | 2×12–20 | 1–2 | 2 min |
| WE4 | Rope cable hammer curl | 57.5 lb starting | 2×10–15 | 3 | 2 min |
| WE5 | Leg-press calf raise | 380 lb | 4×10–15 | 1–2 | 2 min |

**Fourteen lifting sets**, followed by **25 minutes bike at RPE3 (2–4 acceptable)**. Saved settings: **seat+4, handle+3, height10.5**. Resume the Wednesday normal25-minute dose validated under #505, matching W6’s ceiling. No makeup minutes or fresh duration award.

Use [November18 same-slot actuals](lifting-log.md#2026-11-18--hybrid-v11-w4-wednesday-deltsarms-a), without borrowing later Monday/Thursday/Friday credit: lateral35×13/13/12/13, preacher75×10/9, reversepec145×18/17 and calves380×11/11/13/13 have not reached every-set ceilings. Hold those loads. Hammer50×15 then57.5×11 atRIR3 supports57.5 as a starting calibration, **not a validated two-set dose or further increase**; reduce if10reps at3RIR cannot be maintained. Retain saved3RIR curl limits and conditional calf comfort. No new local response, qualification or lift exposure is inferred.

W6 now has **two completed sessions, 18 lifting sets, 12 running work minutes and4.42mi**; cycling remains zero actuals. Whole-week budget replaces Tuesday’s estimate with its confirmed distance and retains Saturday only as an unprescribed allowance up to3×6at7:10: estimate **9.75515731874145mi**, upper **10.372941176470588mi**, below15. Saturday’s missed-run review remains pending. Archive prior recommendations, update affected state/history/caches, preserve existing Watch files and verify publishing.

## 2026-12-02 — activate Wednesday with good recovery

524. Athlete reports **“Recovery is good. Generate today.”** Today is Wednesday December2, W6 in America/New_York. Activate the existing unperformed **`hybrid-2026-10-26-wed-delts-arms-a-523`** and remove its preview label, retaining the same dose and prescription identity. Record current good general recovery and observed next-day general recovery after Tuesday’s run; preserve the prior assumption and all local restrictions.

| Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|
| DB lateral raise |35lb|4×12–20|2–3|2min|
| Unilateral machine preacher curl |75lb|2×8–12 per arm|3|2min|
| Reverse pec deck |145lb|2×12–20|1–2|2min|
| Rope cable hammer curl |57.5lb starting|2×10–15|3|2min|
| Leg-press calf raise |380lb|4×10–15|1–2|2min|

**14 lifting sets**, then **25minutes bike at RPE3 (2–4 acceptable)**. Saved settings: **seat+4, handle+3, height10.5**. Retain #523’s November18 same-slot evidence and saved25-minute normal bike tolerance; W5’s planned omission causes no makeup or lifting-stage reset. Hammer57.5 remains a starting calibration for two sets, based on one demonstrated57.5×11RIR3 set; reduce if10reps with3RIR cannot be maintained. Other loads have not reached every-set ceilings, and calves remain conditional on comfort. No new exposure, qualification or stage progression is recorded.

Tuesday’s confirmed good next-day recovery replaces its assumption without adding another hit: **hits1/misses0**, target400s/mi,12work minutes unchanged. Update completion, actual/review/last-normal/next-action recovery mirrors consistently. Keep all measured run values, completed prescription, cancelled carry, Saturday’s pending review, shoe mileage and weekly actual totals unchanged. Daily/week views show Wednesday today and Monday/Tuesday done. Validate and publish.

## 2026-12-02 — log Wednesday and preview Thursday

525. Log [Wednesday December2, W6 delts/arms A](lifting-log.md#2026-12-02--hybrid-v11-w6-wednesday-deltsarms-a) against `hybrid-2026-10-26-wed-delts-arms-a-523`, activated by #524: **15 actual sets versus14 prescribed**, including one extra hammer-curl set. All reported weights/reps/RIR stay literal. Log [25-minute bike at105W, reportedZ2](cardio-log.md#2026-12-02--hybrid-v11-w6-wednesday-bike); numeric RPE/HR and next-day recovery remain unknown. Ordinary post-session recovery is assumed under the standing directive, separately from the earlier pre-session good report.

**Wednesday adaptation:** hold all five loads. WE1 lateral35×14/14/14/14RIR2 has not reached20 across every set. WE2 preacher75×11/9RIR3 improves its first set10→11 at matched reserve; retain its fixed reference and no plateau flag. WE3 reversepec145×20/15RIR1 has not reached20 on both sets. WE5 calves380×10/12/10/10RIR1 has not reached15 throughout. First-set RIR changed for WE1 (4→2), WE3 (2→1) and WE5 (2→1), so establish new comparison windows rather than diagnose decline from unlike effort.

WE4 hammer57.5×12/12/12RIR3 establishes performance of the prescribed two sets at57.5, plus a third actual set. Keep57.5 and **two normal sets of10–15 at3RIR** next time. Twelve is below15, so no load award; the added set does not create a permanent third set or approved trial. Keep the three-set exposure distinct from the normal two-set plateau window. Increment each Wednesday slot’s exposure once, not once per set, and retain other slots’ actuals/credit. No new local symptom response is inferred.

Automatically issue **Thursday December3 — Upper B — preview**, `hybrid-2026-10-26-thu-upper-b-525`, **20 sets**, achievedStageD. Athlete-local date remains December2; no Thursday work is completed.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench |140 lb|3×6–8|2–3|3 min|
| T2 | Unilateral machine preacher curl |75 lb|2×8–12 per arm|≥3|2 min|
| T3 | DB lateral raise |35 lb|4×12–20|First three1–2; final0–1|2 min|
| T4 | Pull-up |BW +10 lb|2×6–12|2|2–3 min|
| T5 | Cable pushdown |30 lb|3×10–15|≥3|2 min|
| T6 | Seated cable row |120 lb|2×8–12|2|2–3 min|
| T7 | Decline crunch — bodyweight |BW|2×10–15|≥3|2 min|
| T8 | Straight-arm cable pulldown |50 lb|2×10–15|1–2|2 min|

**No cardio.** [November26 independent Thursday actuals](lifting-log.md#2026-11-26--hybrid-v11-w5-thursday-upper-b) do not earn any additional load increase: incline140×8/7/7, preacher75×8/8, lateral35×13/14/14/13, pull-up+10×9/9, row120×10/8, straight-arm50×12/11. Pushdown30 is Thursday’s first issued exposure under the across-the-board rebuild/hold; preserve its last performed50lb record and do not copy Monday’s30lb actuals or credit. BW15/15 does not clear loaded abs. Retain preacher≥3RIR after Wednesday curls; the extra hammer set does not independently require a Thursday cut.

Bike normal25-minute tolerance stays established; latest-ride effort and subsequent lifting/running review remain pending before any future duration increase. W6 now has **three completed sessions,33 lifting sets,12 running work minutes,4.42 running miles and25 cycling minutes**. Keep running targets/counts, Watch files, shoe totals, Saturday pending review and all local restrictions unchanged. Update history/state/caches together, validate and publish.

## 2026-12-03 — activate Thursday with good recovery

526. Athlete reports **“Generate today. Recovery is good.”** Today is Thursday December 3, W6 in America/New_York. Record observed current general recovery and next-day general recovery after Wednesday’s 15 actual lifting sets and 25-minute bike. Activate the existing unperformed **`hybrid-2026-10-26-thu-upper-b-525`**, retaining its exact dose and original identity. No new progression or performed work is created.

| Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|
| Incline barbell bench | 140 lb | 3×6–8 | 2–3 | 3 min |
| Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | ≥3 | 2 min |
| DB lateral raise | 35 lb | 4×12–20 | First three 1–2; final 0–1 | 2 min |
| Pull-up | BW +10 lb | 2×6–12 | 2 | 2–3 min |
| Cable pushdown | 30 lb | 3×10–15 | ≥3 | 2 min |
| Seated cable row | 120 lb | 2×8–12 | 2 | 2–3 min |
| Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| Straight-arm cable pulldown | 50 lb | 2×10–15 | 1–2 | 2 min |

**20 sets, no cardio.** Preserve #525’s independent November 26 Thursday evidence: incline 140×8/7/7 has not earned another increase, and the other unrestricted lifts have not reached all-set ceilings. T5 remains the first Thursday exposure at the athlete-directed 30 lb hold; last performed Thursday load remains 50 lb. Keep preacher effort and bodyweight-ab limits. Good general recovery supports the full planned dose without adopting Wednesday’s extra hammer set as permanent volume or creating new local clearance.

Update current/planning readiness, Wednesday completion and lift/bike recovery follow-ups, Thursday slot activation and both caches together. Preserve prior assumptions in history. Wednesday bike’s numeric RPE remains unknown; subsequent Thursday lifting/Saturday running remain unperformed, with the established 25-minute tolerance retained and no duration award. Keep all actual sets, qualification/exposure counts, fixed references, running state, shoe mileage and weekly actual totals unchanged. Validate and publish.

## 2026-12-03 — log Upper B and preview Friday

527. Log [Thursday December3, W6 Upper B](lifting-log.md#2026-12-03--hybrid-v11-w6-thursday-upper-b), all **20 sets**, against `hybrid-2026-10-26-thu-upper-b-525`, activated by #526. Retain each reported load/reps/RIR. Earlier good general recovery was pre-session; ordinary post-session recovery is assumed under the standing directive. No new local symptom response is supplied.

**Thursday adaptation:** T5 pushdown30×15/15/15 atRIR3 establishes that slot’s full30lb performance dose, but the explicit30lb hold overrides an automatic increase; no banked qualification or transferred Monday/Friday credit. T2 preacher75×9/8 improves from8/8 atRIR3. T6 row120×10/10 improves the later set from8 to10 atRIR2; this is progress. T4 pull-up+10×10/8 redistributes the same18 total reps with a better first set; hold until both reach12.

T1 incline140×6/8/7, T3 lateral35×13/13/13/12 and T8 straight-arm50×12/10 have changed first-set RIR (3→2,2→1,2→3 respectively), requiring fresh comparison anchors rather than a decline diagnosis from unlike effort. No all-set ceiling for a new award. T7BW15/15RIR3 stays temporary bodyweight work with the baseline cable-crunch record intact. Increment each reported Thursday exposure once, preserving unrelated slots and all prior source-use records.

Automatically issue **Friday December4 — preview**, `hybrid-2026-10-26-fri-delts-arms-b-527`: **13 lifting sets plus25-minute bike**, achievedStageD. Live calendar remains ThursdayDecember3.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| S1 | DB lateral raise |35 lb|4×12–20|First three1–2; final0–1|2 min|
| S2 | Incline DB curl |30 lb|2×8–12|First1–2; final0–1|2 min|
| S3 | Cable pushdown |30 lb|3×10–15|≥3|2 min|
| S4 | Reverse pec deck |145 lb|2×12–20|1–2|2 min|
| S5 | Cable reverse curl |27.5 lb|1×15|≥4|2 min|
| S6 | Cable wrist curl |27.5 lb|1×15|≥4|2 min|

Use independent November27 Friday core actuals and November20 forearm actuals; no Monday/Thursday credit transfer. Friday’s third November27 pushdown set remains unreported, and forearms were explicitly skipped that day. Hold core loads because all prescribed-set ceilings were not met, with the pushdown hold overriding future automatic awards. No calves in this session.

The first normal-D W6 forearm review is now **requested and pending a specific elbow-response answer**. Retain one cautious set each under the athlete’s slow-progression preference; do not infer no worsening from general good recovery or classify silence as a completed adverse/uncertain review. Existing forearm actuals and S6’s single qualification stay unchanged. A later specific response may update eligibility and the effective prescription.

Bike resumes the established normal25-minute Friday dose (validated #509), within W6’s25-minute ceiling, atRPE3 (2–4 acceptable). Saved seat+4,handle+3,height10.5. Wednesday bike review now includes acceptable completed Thursday lifting; Saturday performance remains pending and no new bike increase is earned.

W6 now has **four completed sessions,53 lifting sets,12 running work minutes,4.42 running miles and25 cycling minutes**. Friday and Saturday remain unperformed; no new running/shoe mileage or source consumption. Update affected state/history/caches together, validate and publish.

## 2026-12-03 — forearm review and two-set prescription

528. The athlete answers the specific W6 forearm review **“No worsening from either exercise.”** Resolve the pending review using this report, under [forearm eligibility](../program/saturday.md#forearm-eligibility). Current stage is normalD inW6, with no active fatigue/return limit. This permits two sets each of cable reverse curls and wrist curls; no broader symptom clearance is inferred.

Revise the **unperformed Friday December4 preview** from `hybrid-2026-10-26-fri-delts-arms-b-527` to **`hybrid-2026-10-26-fri-delts-arms-b-528`**. Preserve the old13-set prescription as superseded without performance. The new total is **15 lifting sets**: unchanged11core sets plus4forearm sets.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| S1 | DB lateral raise |35 lb|4×12–20|First three1–2; final0–1|2 min|
| S2 | Incline DB curl |30 lb|2×8–12|First1–2; final0–1|2 min|
| S3 | Cable pushdown |30 lb|3×10–15|≥3|2 min|
| S4 | Reverse pec deck |145 lb|2×12–20|1–2|2 min|
| S5 | Cable reverse curl |27.5 lb|2×15|≥4|2 min|
| S6 | Cable wrist curl |27.5 lb|2×15|≥4|2 min|

Retain the cautious27.5lb/fixed15-rep/≥4RIR overlay while adding only the second set. The standard eligible two-set rule uses2–3RIR; the athlete’s gradual-progression preference supports keeping the existing higher reserve for this change. No new load award, near-failure forearm work or unplanned additional-set trial.

Reset ordinary qualification for the changed set count: **S5 0→0, S6 1→0**; archive the one-set comparison windows. This is not use of the previous single-set source to earn a load increase. **Retain the fixed first-set anchors**, since load, target reps and first-set RIR remain unchanged; later-set changes do not erase that reference under [comparison rules](../program/adjustments.md#compare-performance). Keep a separate pending two-set dose-validation record and collect new full-dose performance. All performed sets, exposure counts, verification dates and skipped-session records remain unchanged.

The **25-minute bike atRPE3 (2–4 acceptable)** after lifting is unchanged; saved seat+4,handle+3,height10.5. Update all Friday prescription-ID mirrors and caches together. Live date remains December3 and the workout remains a December4 preview. W6 actuals remain four completed sessions,53 lifting sets,4.42 run miles and25 bike minutes. Preserve general recovery, unrelated injury limits, pushdown hold, running state and shoe mileage. Validate and publish.

## 2026-12-04 — publish Friday lifting and omit bike

529. Athlete reports **“Recovery is good publish today but I have no time to bike.”** Today is Friday December4, W6 in America/New_York. Record observed current general recovery and next-day recovery after Thursday’s20-set Upper B. Revise the unperformed combined #528 preview to **`hybrid-2026-10-26-fri-delts-arms-b-529`**, active today: unchanged **15 lifting sets**, **bike omitted for time**. No completion or new progression is inferred from generation.

| Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|
| DB lateral raise |35 lb|4×12–20|First three1–2; final0–1|2 min|
| Incline DB curl |30 lb|2×8–12|First1–2; final0–1|2 min|
| Cable pushdown |30 lb|3×10–15|≥3|2 min|
| Reverse pec deck |145 lb|2×12–20|1–2|2 min|
| Cable reverse curl |27.5 lb|2×15|≥4|2 min|
| Cable wrist curl |27.5 lb|2×15|≥4|2 min|

Retain #528’s forearm two-set eligibility from explicit no worsening, with cautious load/reps/effort and fixed first-set anchors. The new full dose remains unperformed; update its pending-validation prescription references without another qualification reset. Keep independent Friday core loads and the explicit30lb pushdown hold; general good recovery supplies no new local symptom clearance.

Omit only this session’s bike at the athlete’s request. Preserve normal25-minute tolerance, last performed bike, equipment settings and future schedule; no makeup, new ride, fatigue flag or automatic running restriction. Record the omission separately from the unperformed lifting session. Saturday’s missed-run review remains pending. Update Wednesday bike review only with Thursday’s observed next-day lifting recovery; keep its dated bike recovery and unperformed Saturday requirement distinct.

Archive the superseded combined preview and prior assumed readiness, update current/post-session recovery, Thursday actual follow-ups, all Friday prescription IDs and daily/week caches. Live date becomes December4 while actual W6 totals stay four completed sessions,53 lifting sets,4.42 run miles and25 bike minutes. Validate and publish.

## 2026-12-04 — log Friday and preview Saturday

530. Log W6 Friday December 4 against the active lifting-only **`hybrid-2026-10-26-fri-delts-arms-b-529`**. The pasted “+ bike — preview” header is stale: the bike was omitted for time under #529 and no ride is reported. Save **11 known core sets against 15 prescribed**. Both forearm entries are **n/r**, with skipped versus performed-with-missing-results unresolved; ask once and preserve that uncertainty. Do not infer four completed sets, a skip, new forearm exposure or two-set validation.

| Slot | Actual | Adaptation |
|---|---|---|
| S1 lateral raise |35×15/15/15/15, RIR 2/1/1/0|Hold35. Final13→15 at the same RIR0; first15 atRIR2 unchanged. Middle reserve changed2→1, so total53→60 is not entirely matched-effort improvement.|
| S2 incline DB curl |30×10/9, RIR1/0|Hold30. First8→10 at matched RIR1; final9 unchanged. Neither reaches12.|
| S3 pushdown |30×15/15/13, RIR3/3/3|Establish this slot’s complete three-set performance reference; explicit30lb hold and≥3RIR remain. No qualification banked.|
| S4 reverse pec deck |145×14/14, RIR2/1|Hold145; matchesNovember27. Only two comparable normal exposures, not the three-exposure plateau criterion.|
| S5/S6 forearms |n/r|Keep actuals unresolved and prior actuals/anchors/exposure counts unchanged. Authorized27.5lb2×15≥4RIR remains unvalidated.|

Ordinary post-Friday recovery and Saturday readiness are assumed good under the standing directive. The earlier December4 observed good recovery was pre-session; no new post-session or local tendon response is invented. Keep all local restrictions. W6 now has **five reported sessions,64 known lifting sets,12 run work minutes,4.42 running miles and25 bike minutes**, with four Friday prescribed forearm sets unresolved.

Automatically issue **Saturday December5 — preview**, `hybrid-2026-10-26-sat-intervals-530`; live date remains December4:

- 10 minutes easy warmup; optional five additional minutes if needed.
- **3×6 minutes at7:10/mi**, with **two2-minute easy jog/walk recoveries between reps only**.
- 10 minutes easy cooldown. **42 minutes total,18 work minutes; final-rep RPE≤7.** Start no faster than7:10 and slow to respect the cap.
- Work-only Watch alerts7:05–7:15/mi guide pacing. Export `runs/2026-12-05.workout`.

**Dose/gap review:** last successful longer run November21 used this same3×6/7:10 dose. December5 is a14-day gap. November29 really was skipped for pre-run tiredness, resolved by explicit good recovery November30; it is not a pure scheduling miss. December1 normal3×4 completed atRPE7/8/8 with good next-day recovery December2, and good pre-lift recovery was reported December4. No illness, OptionC, ≥15-day gap, global fatigue or established isolated/repeated poor-post-run recovery pathway currently requires a reduced2×6 route. This is an individualized coaching decision using the [run-return](../program/run-return.md) no-credit normal-dose-validation safeguard, not a false claim of literal scheduling-miss eligibility.

This Saturday earns **no progression hit**. Controlled full intended dose and **reported normal next-day recovery** validate normal tolerance; only subsequent normal sessions count. Missing required recovery/uncertain conditions leave validation pending. Poor tolerance/recovery requires reassessment and a reduced route. Appropriate slowing within the effort cap alone does not fail validation; retain a slower target if needed. Preserve skipped assessment history, normal references, cleared0/0counts and cancelled credit; no makeup, pace/minute award or test.

Whole-week budget: confirmedTuesday4.42mi plus plannedSaturday5.33515731874145mi = **9.75515731874145mi**; upper **10.372941176470588mi** with optional extra warmup/fast alert edge, below15. Actual running and EvoSL mileage remain unchanged. Update state, logs, caches and Watch export together; verify and publish.

## 2026-12-04 — confirm skipped Friday forearms

531. Athlete clarifies **“Skipped both”** for W6 Friday cable reverse curls and wrist curls. Resolve the pending S5/S6 performance question: zero performed sets in each, **11 completed Friday sets out of15 prescribed**. Mark both exercises skipped in the lifting history and current-state mirrors; move the question to resolved details. Preserve the earlier n/r report in append-only history.

No new exposure, qualification, actual load, symptom clearance or forearm-dose validation. Retain December3 two-set eligibility and the cautious27.5lb2×15≥4RIR recommendation. The reason for skipping remains unreported; do not infer tendon discomfort or fatigue. All core actuals, their adaptation, pushdown30lbhold and ordinary recovery basis remain unchanged.

W6 stays **five reported sessions,64 lifting sets,12 run work minutes,4.42 run miles and25 bike minutes**. Keep SaturdayDecember5 preview **`hybrid-2026-10-26-sat-intervals-530`** and its Watch file/dose/validation requirements exactly as issued. This is a log clarification, not a new session or run-generation trigger. Update caches and publish.

## 2026-12-05 — swap weekend legs and run

532. Athlete requests **“Swap tomorrow’s workout w today. It’s better weather for running tomorrow.”** Resolve today as Saturday December5 in America/New_York. Make a one-time override: **Saturday legs moved from Sunday; Sunday longer run moved from Saturday**. Recurring Friday delts/arms B, Saturday run and Sunday legs remain unchanged after this weekend; normal MondayUpperA resumes December7. Weather preference supplies no new adverse recovery or symptom report.

### Saturday December5 — active legs

Prescription **`hybrid-2026-10-26-sat-legs-532`**,17 working sets, normal achievedD. Seven days since the matching November28 session; ordinary recovery assumed, with local limits retained.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| L2 | Leg-press calf raise | 380 lb | 4×10–15 | 1–2 | 2 min |
| L3 | Hack squat | 135 lb | 3×6–10 | 2 | 2–3 min |
| L4 | Seated leg curl | 115 lb | 3×8–12 | 2 | 2 min |
| L5 | Leg extension | 130 lb | 3×10–15 | 1–2 | 2 min |
| L6 | 45-degree back extension | 30.8 lb starting | 2×8–12 | 2 | 2 min |

Use November28 independent L-slot evidence. BW15/12 does not clear added ab loading; retain maximumtwo sets and≥3RIR. Calf380×10/10/10/10 is a single lower result, not persistent decline; keep380 without borrowing Wednesday credit. Hack135×6/6/6 meets reserve but not ceiling. Curl115×10/10/10 establishes115, without a further award. Extension130×15/15/13 has not reached all-set15. Back extension26.2×12 and30.8×12, bothRIR5, supplies only one set at30.8: use **30.8 as a starting calibration for both sets**, not another load award or validated full dose. No actuals, anchors, qualifications or exposure counts change merely from prescribing.

### Sunday December6 — preview return run

Prescription **`hybrid-2026-10-26-sun-intervals-532`** supersedes unperformed `hybrid-2026-10-26-sat-intervals-530`. Keep its original source/export as history; issue new `runs/2026-12-06.workout`.

**10min easy warmup →2×6min at7:10/mi, one2min easy jog/walk recovery between →10min easy cooldown.** Optional five extra warmup minutes. **34min total;12workmin; finalRPE≤7**. Work-only Watch alerts7:05–7:15 guide pacing; start no faster than7:10 and slow to respect the cap.

November21→December6 is **15days** on this run track. The explicit [15–28-day return rule](../program/run-return.md#missed-work-illness-and-return) now prescribes one level below the last successful normal18min3×6; the [dose ladder](../program/run-progression.md) gives12min2×6. This is the saved programming threshold, not a claim that fitness disappears overnight. November29pre-run tiredness remains resolved history; today’s weather swap is not new fatigue. No illness, global fatigue or isolatedpoor-postrun two-reduced-exposure protocol is inferred.

Preserve normal7:10/18min3×6, lastcompletedNovember21,0hits/0misses, canceled carry and all prioractuals. Archive #530normal-dosevalidation as supersededunperformed and replace it with reduced-return tolerance review. A controlled reduced exposure with reported normal next-day recovery permits **at most one level restored next time**; return and restoration earn no hits. The intended full3×6 still needs controlled completion and reported normalnextday recovery before subsequentnormal sessions count. Missing evidence stays pending; poor tolerance holds lower/omits. Saturday legs now precede the run; actual lower-body/Achilles response can revise Sunday without altering the saved normal prescription.

W6 remains64actual lifting sets,12runworkmin,4.42mi and25bike minutes. PlannedSunday4.26265389876881mi plus confirmedTuesday4.42 = **8.682653898768809mi**, upper **9.290588235294116mi** with optionalextra warmup andfastalert edge, below15. No makeup or futureactual mileage. Wednesday bike’s pending subsequent-run date follows Sunday; no new cyclingtolerance is awarded. Update dateoverride, recovery/return state, slotprescriptions, caches andnewWatchfile together; verify andpublish.

## 2026-12-05 — log legs and preview Sunday run

533. Log **all17sets** of W6 Saturday legs moved from Sunday against `hybrid-2026-10-26-sat-legs-532`. Preserve the effective prescription and literal actuals, including the above-ceiling extension20 and ascending130/135/140 loads. This log supplies no new symptom or observed next-day recovery report; ordinary post-session/Sunday readiness is assumed good.

| Slot | Actual | Next matching-slot decision |
|---|---|---|
| L1 BW decline |BW×15/15,RIR3/3|Bodyweight only,2×10–15,≥3RIR; local loading gate stays pending.|
| L2 leg-press calf |380×12/13/12/12,RIR2/2/1/1|Hold380,4×10–15,RIR1–2. Firstset10→12 at matchedRIR2; laterreserve differs. No all-setceiling or persistentdecline.|
| L3 hack squat |135×8/8/8,RIR2|Hold135,3×6–10,RIR2. All three sets improve6→8 at matching reserve.|
| L4 seated leg curl |115×12/12/10,RIR3/2/2|Hold115,3×8–12,RIR2; thirdset belowceiling. FirstsetRIR2→3 needs new comparisonreference.|
| L5 extension |130×20RIR3,135×15RIR3,140×15RIR2|Recognize140 as performed and next startingload for3×10–15,RIR1–2. One140set doesnotvalidate allthree oraward beyond140. Preserve20actualreps; future cap15.|
| L6 back extension |30.8×12/12,RIR4/4|Fulltwo-setdose nowestablished andceilingmet with extrareserve. Earn smallestavailable increment above30.8; exact nextload unknown. Keep2×8–12,RIR2; reduce if theavailable step prevents thefloor.|

L6’s previous “starting calibration” was a full normal-D prescription with unchanged equipment; it is not a ramp/reduced/return/changed-equipment exclusion. The prior instruction withheld a further increase until a qualifyingfull dose; this dose now qualifies. Preserve30.8 as performed, bank only this new same-slot award, and do not invent35lb or consume the source twice. The separate longer-run return doesnot impose a liftingreturn restriction. L5’s mixedloadperformance changes the prospective startingreference, without another loadaward or reuse of the old130source.

Update only the six performed legslots’ exposurecounts once, retain other27slots, and keep originalslot identities despite Saturdayplacement. No newtendon/ab clearance from completedperformance. W6 now has **six reported sessions,81lifting sets,12runworkminutes,4.42mi and25bike minutes**; Sunday is not completed and no stage/wholeweek advancement is inferred.

Automatically publish **SundayDecember6 preview**, retaining prescription **`hybrid-2026-10-26-sun-intervals-532`** and byte-identical Watch export: **10min easy warmup →2×6min at7:10/mi with one2min easyrecovery →10min easycooldown**,34min total,finalRPE≤7; optionalfiveextrawarmupminutes. Keep the15-daygap reduced-return route, savednormal3×6,0hits/0misses andreportednormalnextdayrecovery requirement before restoration. No new runcredit, source consumption, completedreturn or duplicatelegday. Update only current prospective readiness after the completedlegsession; localresponse remains unknown.

Wholeweek runningbudget remains expected8.682653898768809mi, upper9.290588235294116mi, below15. Actualrunning/shoemileage andbikeactuals unchanged. Verify andpublish caches with Sundayfuturepreview while the live date remainsDecember5.

## 2026-12-06 — log return run and preview Monday

534. Log W6 Sunday December6’s return run, moved fromSaturday, against **`hybrid-2026-10-26-sun-intervals-532`**. Screenshots show **3.72mi**,30:11workout and35:02elapsed. Athlete confirms work-rep **RPE7/7** and says warmup/cooldown were shortened because no time.

Actual intervals: **7:23warmup at8:02/mi;6:00work at6:45;2:00recovery at10:45;6:00work at6:44;8:50cooldown at10:28**. Preserve exact segment HR/power/cadence in runningstate/cardiohistory. Segmenttimes sum30:13 versus30:11summary; roundedsegmentdistance3.70mi doesnotreplace exactdisplayed3.72mi. Elapsedminusworkout is4:51; pauseplacement was asked withRPE butnotanswered. Do not infer additional intervalrest, uninterruptedwork orfatigue fromthegap. UserRPE answer resolves effortonly.

**Both prescribed six-minute work reps are completed** andRPE7 meetscap; fasterpaces pass theone-sided pacecheck. Shorter easysections are a timeconstraint deviation, not a reported recoveryproblem or automatic intervalfailure. Theexisting reduced-return exclusion still meansnoordinaryhit orpaceaward. Keep returntolerance pending reportednormalnextday recovery andintervalcontinuity clarification; nofailure presumed frommissingdata. Save lastcompletedDecember6 while retaining preinterruptionNovember21,normal3×6at7:10,clearedcounts,canceledcredit andunvalidatednormaldose. Atmostone-levelrestoration is conditional onthe requiredreview, notissued here.

Add **3.72mi once** toEvoSL:36.17→**39.89trackedmi**. W6 actualrunning8.14mi/24workmin, lifting81sets,bike25min. Allseven scheduledsessions are reported, withFridayforearm skips/bikeomission,Wednesdayextra hammer set andSundayshort easysections retained. Recordcompleted outcomes withoutcertifying pendingreturnrecovery oradvancingstage. Wednesdaybike follow-up receives thecompletedreducedrun metrics butno newdurationaward while continuity/recoveryreview remainsopen.

Automatically issue **MondayDecember7,W7UpperA — preview**, **`hybrid-2026-10-26-mon-upper-a-534`**,18working sets. Live date remainsDecember6; recurringnormal schedule resumesMonday.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 152.5 lb; 155 lb if +2.5 total unavailable | 1×4–6 | 2 | 3–4 min |
| M1b | Incline barbell bench — back-offs | 140 lb | 2×6–8 | 2–3 | 3–4 min |
| M2 | Incline DB curl | 30 lb starting | 2×8–12 | First: 1–2; final: 0–1 | 2 min |
| M3 | DB lateral raise | 35 lb | 4×12–20 | Sets 1–3: 1–2; final: 0–1 | 2 min |
| M4 | Cable pushdown | 30 lb | 3×10–15 | ≥3 | 2 min |
| M5 | Lat pulldown | 160 lb | 2×8–12 | 2 | 2–3 min |
| M6 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| M7 | Chest-supported row | 75 lb | 2×8–12 | 2 | 2–3 min |

ApplyNovember30 **150×6RIR2** once toM1a: preferred152.5lb,155onlyif+2.5totalunavailable. Archive/consume theearnedsource andresetprospectivecomparison atapplication, withoutchanging theperformed150lb oradding anexposure. M1b140×6/7 hasnotreached8onboth; hold140. M2’s mixed25×12RIR4/30×11RIR0 supports30startingcalibration, notafulltwo-setdose ornewaward. KeepM335,M5160,M775 fromtheirown results. M4staysexplicitly30lb at≥3RIR; M6BW-only,max2sets,≥3RIR. NoW7single. The separate longer-runreturn doesnot impose a liftingreturn orfreeze thisearned top-setincrease.

Publishexactprescription,datedsame-slotreferences/rests andadaptationcheck. W7futureendurance mileagewill bereviewed whenprescribed; do notdisplayW6actual8.14mi asW7mileage. PreservecompletedWatchfiles,actuals andlocalrestrictions. Verify andpublish.

## 2026-12-07 — log Upper A and preview Tuesday

535. Record **all18 sets** of W7 Monday Upper A against `hybrid-2026-10-26-mon-upper-a-534`. The user’s pasted preview title is a completed log, not a future session. Live calendar is December7/W7/Build; achieved stage remainsD. Ordinary recovery is assumed good under the standing directive; no observed local or next-day response is supplied.

| Slot | Actual load × reps, RIR | Next matching-slot decision |
|---|---|---|
| M1a |155×5,2|Prior prescribed fallback increase performed. Hold155 and build to6; no new award.|
| M1b |140×6/8,3/2|Hold140. Second set improves7→8; first still below8.|
| M2 |30×12/10,2/0|Full two-set30lb dose now established. Hold30; second set below12.|
| M3 |35×15/15/15/13,2/2/1/0|Hold35; not all four sets at20 and no two-exposure qualification.|
| M4 |30×15/15/15,3/3/3|Explicit30lb hold with ≥3RIR remains. No automatic or banked award.|
| M5 |160×9/9,2/2|Hold160. Total18 reps matches prior10/8; second-set improvement and no persistent decline.|
| M6 BW decline |BW×15/15,5/3|Keep bodyweight only, maximum two sets, ≥3RIR. No loading clearance.|
| M7 |75×12/10,2/2|Hold75. Second set improves8→10; both must reach12.|

[Independent-slot progression](../program/lift-progression.md) uses actual155 and actual30 for the new top-set/curl references without reusing the November30 incline award. Keep remaining fixed references when comparable and record changed first-set RIR where required. All eight Monday slots gain exactly one reported exposure; no other slot does. No extra set, single, new symptom, or performance decline is inferred. W7 totals are one session/18 lifting sets, with no run or bike actual yet.

Automatically prescribe **Tuesday December8 — preview**, `hybrid-2026-10-26-tue-intervals-535`: **10min easy warmup →3×4min at6:40/mi, with3min easy jog/walk between reps only →10min easy cooldown**. Final-rep **RPE≤8**;38min total,12work minutes. Up to5 optional extra warmup minutes. New Watch file: `runs/2026-12-08.workout`; work alerts6:35–6:45 are pacing guides, not fast-side disqualifications.

[December1](cardio-log.md#2026-12-01--hybrid-v11-w6-tuesday-intervals) completed6:40/6:26/6:25 atRPE7/8/8; December2 good recovery confirmed fresh hit1. The [pace-first rule](../program/run-progression.md#choose-the-next-normal-prescription) uses the slowest rep: headroom0. FinalRPE8 does not meet comfortable-hit or extra-minute thresholds, and there is only one fresh hit. Hold6:40/3×4; preserve hit1 and the cancelled W5 award. The seven-day Tuesday gap contains no missed Tuesday or new return restriction. Monday’s local arm/ab limits do not freeze this independent run.

Sunday December6’s longer-track return remains pending interval-pause clarification and reported normal next-day recovery. Do not turn Monday completion or ordinary planning readiness into that evidence. No Saturday prescription or restoration is issued. W7 mileage budget includes Tuesday plus conditional Saturday scenarios: repeated2×6 gives9.121477428180574mi expected/10.340431868950112 upper; restored3×6, only if separately cleared, gives10.193980848153213mi expected/11.422784810126583 upper. Both fit15mi under saved pace assumptions, including all easy running and optional warmup in the upper scenario. Recalculate when Saturday is prescribed or actuals change; planned mileage is not shoe mileage.

Save state, exact lifting history, next-workout cache, week view and new Watch export together. Preserve Sunday’s performed Watch file and all prior actuals; verify and publish.

## 2026-12-08 — swap Tuesday run and Wednesday lift

536. Athlete requests: “literally no mood to run today, swap tomorrow's lift with today's run”. Apply a **one-time December 8–9 swap**: Tuesday delts/arms A plus bike; Wednesday the Tuesday run. This is a scheduling preference, not a report of fatigue, illness or tendon symptoms. Ordinary recovery remains assumed good. The usual schedule resumes Thursday December 10. No session is marked completed or missed merely by moving it.

Today’s prescription is **`hybrid-2026-10-26-tue-delts-arms-a-536`**, using the independent Wednesday slots and achieved Stage D.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| WE1 | DB lateral raise | 35 lb | 4×12–20 | 2–3 | 2 min |
| WE2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | ≥3 | 2 min |
| WE3 | Reverse pec deck | 145 lb | 2×12–20 | 1–2 | 2 min |
| WE4 | Rope cable hammer curl | 57.5 lb | 2×10–15 | 3 | 2 min |

**10 working sets**, followed by **25 minutes easy bike**, target RPE 3 (acceptable 2–4), comfortable full sentences. Saved bike settings: **seat +4, handle +3, height 10.5**. Keep the validated 25-minute duration; the latest subsequent-run tolerance review is still pending, so no increase to the W7 ceiling is awarded. No watt or HR target is introduced.

**Omit WE5 calf raises for this swap only**, following the [schedule constraint](../program/schedule.md#constraints-that-affect-selection) against hard running the day after direct leg/calf lifting. Do not make up these four sets, move them elsewhere, or change the saved normal WE5 load/dose (380 lb, four sets). Sunday calves remain as scheduled. Retain Wednesday’s restrained arm/delt effort as this moved session follows Monday Upper A; no extra sets or failure targets are added.

Use [December 2 same-slot results](lifting-log.md#2026-12-02--hybrid-v11-w6-wednesday-deltsarms-a): lateral 35×14/14/14/14 at RIR 2; preacher 75×11/9 at RIR 3; reverse pec deck 145×20/15 at RIR 1; hammer 57.5×12/12/12 at RIR 3. None reached every prescribed set’s rep ceiling. Hold all loads. The extra third hammer set remains a performed deviation, not an adopted set increase: prescribe the normal two sets. Preserve actuals, fixed references, qualifications and exposure counts.

Move the unperformed Tuesday run from `hybrid-2026-10-26-tue-intervals-535` to **Wednesday December 9 preview**, **`hybrid-2026-10-26-wed-intervals-536`**: **10 min easy warmup → 3×4 min at 6:40/mi, with 3 min easy jog/walk between reps only → 10 min easy cooldown**. Final-rep **RPE ≤8**, 38 minutes total; up to five additional warmup minutes if needed. Preserve the old December 8 export as superseded/unperformed and issue `runs/2026-12-09.workout`. Watch work alerts remain 6:35–6:45 as pacing guides.

December 1 remains one fresh qualifying Tuesday hit; its slowest rep equals the 6:40 target and final RPE 8 earns no further speed or volume increase. An eight-day gap due to this authorized one-day move does not create a missed-run return or reset the hit. Preserve cancelled W5 credit. The separate December 6 longer-run return remains pending pause placement and reported normal next-day recovery; this swap supplies neither. No Saturday restoration or prescription is issued.

W7 mileage budget changes dates only: conditional full-week expected 10.193980848153213 miles and upper 11.422784810126583, including all easy running, assuming at most separately cleared Saturday restoration to 3×6. The repeated reduced Saturday scenario is lower. Actual W7 totals remain one completed session and 18 lifting sets, with no running or bike mileage/duration added. Shoe totals, completed lifting history, Sunday’s performed run, and all other days remain unchanged. Save the dated override, prospective state, caches and new Watch export together; verify and publish.

## 2026-12-08 — log moved lift and preview Wednesday run

537. Log W7 Tuesday’s moved delts/arms A plus bike against **`hybrid-2026-10-26-tue-delts-arms-a-536`**. All **10 effective prescribed lifting sets** are complete. The duplicated date/title in the pasted log does not create another session. WE5 calves were omitted in the prescription; this adds no calf actual or exposure and creates no missing-work or makeup obligation.

| Slot | Actual load × reps, RIR | Adaptation |
|---|---|---|
| WE1 | 35×15/15/15/15, 3/3/3/2 | Hold 35 lb. Total reps 56→60 with more reserve; first-set RIR 2→3 needs a new comparison reference. All sets have not reached 20. |
| WE2 | 75×12/9, 3/3 | Hold 75 lb at ≥3 RIR. First set improves 11→12; second remains nine. Preserve the matched first-set reference. |
| WE3 | 145×20/15, 2/1 | Hold 145 lb. First-set reserve improved from one to two; archive that comparison and set the new reference. Second set remains below 20. |
| WE4 | 57.5×12/12, 3/3 | Hold 57.5 lb for two sets. Normal two-set dose completed; no extra third set or load award. |

Apply [independent-slot progression](../program/lift-progression.md) without borrowing Monday results or treating changed RIR as identical conditions. Increment only WE1–4 exposures once. Close the one-time WE5 omission for this completed session, preserving its previous 380 lb/four-set normal recommendation, actuals, anchors and counters; the next matching session still needs generation.

Bike actual: **25 minutes, 110 W average, reported Z2**. Numeric RPE and heart rate remain unknown. Save the athlete’s used **height 11**, replacing 10.5 prospectively; preserve the prior settings in history. **Seat position +4 and handle +3** remain saved from earlier reports, not reconfirmed today. Retain previously validated 25-minute tolerance; the current ride’s subsequent Wednesday run and Thursday lift are unperformed, so no new 30-minute duration award.

No symptom or observed next-day recovery report accompanies this log. Apply the standing ordinary good-recovery assumption while preserving all local restrictions and the separate December 6 longer-run return evidence requirements. Completing this lift and bike does not establish Sunday’s pause placement, next-day recovery or normal-dose validation.

W7 actual totals: **two sessions, 28 lifting sets, 25 bike minutes, zero run work minutes/miles**. Mark only the December 8 lift/bike entry of the one-time swap completed. Keep the December 9 run uncompleted and the override active until that date is resolved; normal scheduling resumes Thursday December 10. No shoe mileage is added.

Automatically publish **Wednesday December 9 preview**, retaining **`hybrid-2026-10-26-wed-intervals-536`** and the byte-identical existing Watch export: **10 min easy warmup → 3×4 min at 6:40/mi, two 3-minute easy recoveries between reps → 10 min easy cooldown**. Final-rep **RPE ≤8**, 38 minutes total; up to five additional warmup minutes if needed.

The latest qualifying short-track run remains December 1: 6:40/6:26/6:25, RPE 7/8/8, with December 2 good recovery. Keep hit one, current pace/duration and cancelled W5 credit unchanged; no progression is earned by this lifting log. Whole-week running budget remains unchanged, including the conditional unprescribed Saturday scenarios. Verify state, exact lifting history, settings, caches and preserved run export; publish.

## 2026-12-09 — log moved run and preview Thursday

538. Log W7 Wednesday’s moved Tuesday run against **`hybrid-2026-10-26-wed-intervals-536`**. Screenshots supply **4.23 miles**, workout **35:46**, elapsed **42:25**. Athlete confirms work-rep **RPE 7/8/8** and that pauses were **only outside the interval block**. The 6:39 elapsed gap therefore does not constitute additional interval rest.

Actual intervals: **10:00 warmup at 9:11/mi; 4:00 work at 6:34; 3:00 recovery at 11:26; 4:00 work at 6:21; 3:00 recovery at 11:20; 4:00 work at 6:24; 7:46 cooldown at 10:11**. Segment times total 35:46, matching the summary. The rounded distance sum 4.20 does not replace summary distance 4.23. Cooldown was shorter than the selected 10 minutes but within the program’s allowed 5–10; no missing work, fatigue or reason for shortening is inferred.

This is **hit two at the unchanged 6:40/mi, 3×4-minute prescription**, following December 1. All work, two three-minute recoveries, effort and comparable interval continuity qualify; ordinary post-run recovery is assumed good under the standing directive. The [pace-first rule](../program/run-progression.md#choose-the-next-normal-prescription) uses slowest rep 394 s/mi versus target400: headroom6, so `min(15, 5×floor(6/5)) = 5` seconds. **Earn next target 6:35/mi, holding 12 work minutes (3×4)**. This measured-pace route is selected once; the coincident two-hit route does not add another step. Save the new award pending application at the next short-run generation; current performed target remains 6:40, counters remain two hits/zero misses, and source consumption/reset waits for the changed prescription. The cancelled W5 award stays cancelled.

Add **4.23 miles once** to Evo SL: **39.89→44.12 tracked miles**. W7 has three completed sessions, 28 lifting sets, 25 bike minutes and 12 running work minutes/4.23 miles. Close the December 8–9 swap; normal Thursday scheduling resumes. December 8 bike’s subsequent run is now acceptable, while its next lift is unperformed; retain 25-minute bike tolerance without a new duration award. December 6 longer-run return remains independent and unresolved: this run’s pause answer is not an answer about that run.

Automatically issue **Thursday December 10, Upper B — preview**, **`hybrid-2026-10-26-thu-upper-b-538`**, **20 working sets**. Live calendar remains December 9; no Thursday completion is inferred.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| T1 | Incline barbell bench | 140 lb | 3×6–8 | 2–3 | 3 min |
| T2 | Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | ≥3 | 2 min |
| T3 | DB lateral raise | 35 lb | 4×12–20 | Sets 1–3: 1–2; final: 0–1 | 2 min |
| T4 | Pull-up | BW + 10 lb | 2×6–12 | 2 | 2–3 min |
| T5 | Cable pushdown | 30 lb | 3×10–15 | ≥3 | 2 min |
| T6 | Seated cable row | 120 lb | 2×8–12 | 2 | 2–3 min |
| T7 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| T8 | Straight-arm cable pulldown | 50 lb | 2×10–15 | 1–2 | 2 min |

Use December 3 same-slot results, never Monday or moved-Wednesday credit. Incline140×6/8/7 has not reached8 on all three; preacher75×9/8 has not reached12/12; lateral35×13/13/13/12 has not reached20 on all four. Pull-up+10×10/8, row120×10/10 and straight-arm50×12/10 all remain below their all-set ceilings. Hold those loads. Pushdowns stay explicitly30 lb at≥3RIR despite15/15/15; BW abs remain maximum two sets at≥3RIR. No new load award, single, extra set, symptom clearance or lifting-return restriction is created.

Refresh exact prescriptions, same-slot references, rest times and adaptations. Preserve performed run exports and completed lifting history; no new future-run file or planned shoe mileage. Reconcile the full-week mileage budget using the actual4.23 miles plus Saturday’s still-conditional return scenarios, verify and publish.

## 2026-12-10 — activate Thursday Upper B

539. Athlete asks to generate today if needed. The December 10 Upper B preview is already correct, so activate **`hybrid-2026-10-26-thu-upper-b-538`** unchanged: **20 working sets**, with the exact table, dated references and adaptation evidence in [decision #538](#2026-12-09--log-moved-run-and-preview-thursday). Incline 140 lb; preacher 75 lb at ≥3 RIR; lateral 35 lb; pull-up BW+10 lb; pushdown 30 lb at ≥3 RIR; seated row 120 lb; bodyweight abs, maximum two sets at ≥3 RIR; straight-arm pulldown 50 lb.

Use the standing good-recovery assumption: this request supplies no observed recovery, symptoms or completed work. Advance the live date to December 10, remove preview labels, mark Thursday today, and refresh prospective readiness. Preserve all actuals, exposure counts, anchors, qualification, weekly completion totals and local limits. No new prescription ID, load award, set change, cardio session or Watch export. The earned 6:35/mi short-run step remains pending application; the separate longer-run return remains unresolved. Verify and publish.

## 2026-12-10 — log Upper B and preview Friday

540. Log all **20 sets** of Thursday Upper B against **`hybrid-2026-10-26-thu-upper-b-538`**, activated by #539. Preserve exact load deviations rather than replacing them with prescribed values. Ordinary recovery is assumed good; no observed next-day or new local response accompanies the log.

| Slot | Actual load × reps, RIR | Next matching-slot decision |
|---|---|---|
| T1 | 140×8/8/8, 3/3/2 | Earn the smallest next increment, preferably142.5 lb. Hold the award pending next Thursday’s generation; current performed load remains140. |
| T2 | 75×8/8, 3/3 | Hold75. First set nine→eight is one rep lower, not persistent decline or a reason to add sets. |
| T3 | 35×13/13/13/13, 2/2/2/1 | Hold35. First-set RIR1→2 changes comparison conditions; final set improved with more reserve. No all-set20 qualification. |
| T4 | BW+10×12/9, 2/2 | Hold added10; first set reaches12 but second remains below12. |
| T5 | 30×15,30×15,32.5×15; RIR3 each | Record the32.5 actual but retain explicit30lb hold and≥3RIR for every slot. No implied release or banked award. |
| T6 | 122.5×12/12, 2/2 | Establish actual122.5 and earn its next smallest increment,125 if a2.5lb step is available. No future125 actual invented. |
| T7 BW decline | BW×15/15, 3/3 | Keep bodyweight only, maximum two sets,≥3RIR. No new loading clearance. |
| T8 | 50×12/10, 2/1 | Hold50. Neither all-set15 qualification nor persistent decline; first-set RIR3→2 needs a new reference. |

[Ordinary independent-slot progression](../program/lift-progression.md) allows T6’s full normal two-set performance at a higher actual load to qualify; it is not a shortened, return or equipment-change session. Do not discard demonstrated122.5 or reuse old120 credit. T1 andT6 source awards remain unapplied until their next generated prescriptions. Reset matched-effort/load references where required while preserving prior evidence. Add exactly one exposure to each performed Thursday slot; Friday slots gain no actuals or credit.

The third pushdown set exceeded the athlete’s saved30lbhold. A targeted question asks whether32.5 was comfortable during and after; retain unknown response until answered. Performance at that weight alone does not release the hold, and missing response is not a pain report or global fatigue diagnosis.

W7 totals are **four completed sessions,48lifting sets,25bike minutes,12running work minutes and4.23miles**. The December8 moved Wednesday bike now has acceptable subsequent December9 running and December10 lifting; resolve the obsolete awaiting-Thursday review while preserving its unknown numericRPE and previously validated25-minute dose. Its next duration remains a generation review, not an automatic30-minute prescription.

Automatically issue **Friday December11 — preview**, **`hybrid-2026-10-26-fri-delts-arms-b-540`**, **15 lifting sets**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| S1 | DB lateral raise | 35 lb | 4×12–20 | Sets 1–3: 1–2; final: 0–1 | 2 min |
| S2 | Incline DB curl | 30 lb | 2×8–12 | First: 1–2; final: 0–1 | 2 min |
| S3 | Cable pushdown | 30 lb | 3×10–15 | ≥3 | 2 min |
| S4 | Reverse pec deck | 145 lb | 2×12–20 | 1–2 | 2 min |
| S5 | Cable reverse curl | 27.5 lb | 2×15 | ≥4 | 2 min |
| S6 | Cable wrist curl | 27.5 lb | 2×15 | ≥4 | 2 min |

Use December4 Friday core actuals independently: lateral35×15/15/15/15, curl30×10/9, pushdown30×15/15/13, reversepec145×14/14. Hold all four loads. The forearm two-set dose was authorized after the December3 no-worsening answer but skipped December4; retain27.5lb,2×15 each,≥4RIR and no simultaneous load/effort increase. No permanently omitted work, adopted extra sets or credit from skips.

Follow lifting with **25 minutes easy bike**, targetRPE3 (acceptable2–4), comfortable full sentences. Saved settings: **seat+4, handle+3, height11**. Resume Friday’s independently validated25-minute dose after December4’s time-only omission, with no makeup minutes or increase to the W7 ceiling. No new bike actual, shoe mileage or Watch export.

Preserve both run tracks, the unapplied earned6:35 short-run award, and the unresolved longer-run return. Thursday is logged; Friday remains a dated preview. Save state, exact actual history, next-session tables/rests and adaptations; verify and publish.

## 2026-12-11 — log Friday and preview Saturday

541. Log W7 Friday against **`hybrid-2026-10-26-fri-delts-arms-b-540`**: **11 performed core sets of15 prescribed total**, with both cable reverse curls and wrist curls explicitly skipped. The completed incline DB curl is not part of that skip. Preserve all exact sets, including mixed reverse-pec-deck loads.

| Slot | Actual load × reps, RIR | Next matching-slot decision |
|---|---|---|
| S1 | 35×18/15/15/15, 2/2/2/0 | Hold35. First set improves15→18 at matchedRIR2; all four have not reached20. |
| S2 | 30×10/10, 1/0 | Hold30. Final set improves9→10 at matching reserve; both remain below12. |
| S3 | 30×15/15/15, 3/3/3 | Retain explicit30lbhold and≥3RIR. No banked increase or symptom clearance. |
| S4 | 150×12,145×14; RIR1/1 | Keep145 for the next full two-set dose. The lower second-set load disqualifies a full150 qualification; no reason for reducing load is invented. |
| S5/S6 | Explicitly skipped | No performed sets or exposure increments. Preserve prior actuals and the authorized, still-unperformed two-set forearm dose. |

Maintain independent references. S4 changed load/first-set effort prevents an ordinary matched comparison with its old first-set anchor; retain history and establish a new full-dose comparison only after appropriate actuals. No progression award or persistent decline diagnosis. Four performed core slots gain one exposure each; the two skipped forearm slots do not.

Bike actual: **25 minutes at115W average, reportedZ2**. NumericRPE andHR remain unknown. Prior saved settings remain seat+4,handle+3,height11 without treating them as newly confirmed. Save subsequent Saturday-run/Sunday-lift review as pending; no new30-minute bike award from the ride alone.

W7 totals: **five reported sessions,59lifting sets,50bike minutes,12run work minutes and4.23miles**. No shoe mileage or future workout completion is added. Ordinary recovery uses the athlete’s standing default; no new tendon, ab or general-recovery observation is inferred.

Automatically prescribe **Saturday December12 — return preview**, **`hybrid-2026-10-26-sat-intervals-541`**: **10 min easy warmup →2×6 min at7:10/mi, one2-minute easy jog/walk recovery between →10 min easy cooldown**. Final-rep **RPE≤7**, **34 min total**, up to five extra warmup minutes if needed. Start at7:10 and slow as necessary for the cap. New Watch export: `runs/2026-12-12.workout`; work alerts7:05–7:15 guide pacing.

The December6 attempt completed both six-minute reps at6:45/6:44 andRPE7/7, but its interval-pause placement and required reported normal next-day recovery remain unconfirmed. Two targeted follow-ups were asked December11 before generation and remain unanswered. Under the [saved return rule](../program/run-return.md#missed-work-illness-and-return), repeat the reduced dose while the review stays pending. This is not a new15-day gap, failed attempt, poor-recovery diagnosis, or added two-exposure requirement. Preserve the original November21 reference, initial15-day gap, normal3×6 at7:10, and the single performed December6 reduced exposure. Confirmed tolerance may permit one restored level at a fresh review; no restoration or ordinary progression credit is issued here. The separate short-track earned6:35 target remains unapplied and unchanged.

Whole-week budget uses confirmed4.23 miles plus Saturday’s prescribed2×6: **8.492653898768811 miles expected,9.100588235294119 upper**, below15 under saved easy-running/optional-warmup assumptions. No hypothetical3×6 is presented as prescribed and no planned mileage enters the shoe ledger. Preserve all old Watch exports and completed actuals. Verify the log, return state, current settings, next-workout view and new export; publish.

## 2026-12-12 — weekend swap and return check

542. Athlete asks to swap today’s run with tomorrow’s lift. Issue a **one-time December 12–13 override**: full Sunday legs on **Saturday December 12**, longer intervals on **Sunday December 13**; the recurring schedule resumes **Monday December 14**. The unperformed December 12 run from #541 is superseded, not skipped or completed. Preserve its original Watch files. No new completed session, lift exposure, run mileage or bike tolerance is recorded.

The athlete also resolves both December 6 return checks: pauses were **only outside the interval block**, and **normal next-day recovery**, answering the question that included no worsening leg/Achilles symptoms. This is December 7 recovery reported retrospectively today, not current universal symptom clearance. Keep the December 6 actual **2×6 at 6:45/6:44, RPE7/7, 3.72 miles**, shortened easy sections and original 15-day-gap reason. It remains **no-count** for ordinary progression. Under [gap return](../program/run-return.md#missed-work-illness-and-return), one controlled, normally recovered reduced exposure permits **one restored level** toward the saved normal dose; the separate two-exposure poor-recovery rule does not apply.

**Today — `hybrid-2026-10-26-sat-legs-542`, 17 working sets:**

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| L1 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| L2 | Leg-press calf raise | 380 lb | 4×10–15 | 1–2 | 2 min |
| L3 | Hack squat | 135 lb | 3×6–10 | 2 | 2–3 min |
| L4 | Seated leg curl | 115 lb | 3×8–12 | 2 | 2 min |
| L5 | Leg extension | 140 lb starting | 3×10–15 | 1–2 | 2 min |
| L6 | 45-degree back extension | Smallest available increment above30.8 lb | 2×8–12 | 2 | 2 min |

Use [December 5 same-slot results](lifting-log.md#2026-12-05--hybrid-v11-w6-saturday-legs-moved-from-sunday) with [independent lift progression](../program/lift-progression.md). Calves380×12/13/12/12, hack135×8/8/8 and leg curl115×12/12/10 do not meet their all-set ceilings, so hold. Leg extension’s final140×15 atRIR2 supports140 as the next starting load; only one set is established there, so do not award another increase. Back extension30.8×12/12 atRIR4 qualifies the smallest available increase: consume that source once prospectively, keeping actual30.8 and the exact future load unknown. If the increment cannot produce eight atRIR2, use a smaller step if available or hold30.8 and review. Bodyweight abs stay maximumtwo sets at≥3RIR; no added-load clearance. Existing Achilles and pushdown restrictions remain. Ordinary current readiness is assumed good under the standing directive.

**Sunday preview — `hybrid-2026-10-26-sun-intervals-542`: 10 minutes easy warmup →3×6 minutes at7:10/mi with two2-minute easy jog/walk recoveries between reps →10 minutes easy cooldown. Total42minutes; RPE≤7.** Up to five extra warmup minutes if needed. Start no faster than7:10 and slow to respect the cap; Watch guides7:05–7:15. New export: `runs/2026-12-13.workout`. This restores minutes only, earns no hit or pace award, and awaits controlled full-dose completion plus reported normal next-day recovery before subsequent ordinary counting. Keep the separate short-run pending6:35 award unchanged and unapplied.

The explicit requested weekend swap is a **one-time exception to the usual no-hard-run-after-leg/calf spacing rule**, not a change to the recurring template. Retain the requested full leg workout and controlled Sunday restoration; shorten/omit the run if residual leg fatigue, gait-changing pain or worsening Achilles symptoms interfere. No future tolerance is presumed. Move Friday bike’s subsequent-work review to Saturday legs and Sunday run without granting a duration increase.

W7 actual totals remain **five sessions,59lifting sets,50bike minutes,12running work minutes and4.23miles**. The full-week budget with Sunday’s3×6 is **9.565157318741448 miles expected,10.182941176470589 upper**, below15; these are estimates, not shoe additions. Preserve EvoSL44.12 tracked miles and all completed histories. Refresh current leg logging/rests/last-time references, weekend schedule and the new Watch file; verify and publish.

## 2026-12-13 — log Saturday legs and activate Sunday run

543. Log the athlete’s **Saturday December12** session against **`hybrid-2026-10-26-sat-legs-542`**, with report received Sunday December13 in America/New_York. **11 working sets completed of17 prescribed.** “Skipped the extensions and curls” is resolved by the individual rows: **seated leg curl and leg extension skipped**; both back-extension sets were completed. Skip reason is unreported, not evidence of fatigue or injury.

| Slot | Actual load × reps, RIR | Next matching-slot decision |
|---|---|---|
| L1 | BW×15/15, 5/5 | Keep BW, maximumtwo sets, ≥3RIR. No loading clearance. |
| L2 | 380×12/10/10/11, 2/1/1/1 | Hold380; not all four sets reach15. |
| L3 | 135×10/9/8, 2/2/2 | Hold135; first set improves8→10 at matched effort, but final two sets remain below10. |
| L4 | Explicitly skipped | No exposure or qualification; retain115lb recommendation and December5 actuals. |
| L5 | Explicitly skipped | No exposure or full-dose validation; retain140lb starting recommendation from the prior mixed-load actuals. |
| L6 | 35×12/12, 4/4 | Establish35 and earn the smallest next increment, pending next matching generation. |

Under [independent lift progression](../program/lift-progression.md), L6 completes its full normal two-set prescription at the rep ceiling with more reserve than required. This supplies fresh qualification at35; unrelated skipped slots do not convert it into programmed reduced/return work. The December5 award was consumed by #542 and is not reused. Preserve actual35, archive its old30.8 reference, establish the new load anchor, and leave the new source unapplied. L1’s first-set RIR changes3→5: establish the appropriate restricted-substitute comparison without inferring loading clearance. L2’s first set remains12 atRIR2; total reps fall49→43, but no persistent first-set decline or new pain is established. L3 gains three matched-effort reps,24→27total. No added sets or cross-day credit.

Save exact results and explicit skips in lifting history; increment only L1’s substitute exposure and L2/L3/L6 exposures once. Preserve all other actuals, counters and established working weights. W7 now has **six reported sessions,70lifting sets,50bike minutes,12run work minutes and4.23miles**. Sunday is still unperformed, so the week remains in progress. No new shoe mileage; EvoSL stays44.12tracked miles.

Automatically activate **today, Sunday December13**, the existing **`hybrid-2026-10-26-sun-intervals-542`** unchanged: **10min easy warmup →3×6min at7:10/mi, with two2-minute easy jog/walk recoveries between reps →10min easy cooldown;42min total, RPE≤7**. Up to five extra warmup minutes if needed. Start no faster than7:10 and slow for the cap; retain work-only Watch guides7:05–7:15 and the byte-identical `runs/2026-12-13.workout`.

The December6 reduced return was validated in #542 and authorized this one-level restoration. Today’s activation is not another increase, hit or dose validation. Full normal work plus reported normal next-day recovery remains required before subsequent sessions can earn ordinary credit. Use assumed-good ordinary readiness, retain the explicit one-time legs-before-run schedule exception, and shorten or omit if actual residual leg fatigue, gait-changing pain or worsening Achilles symptoms interfere. No new symptom clearance is inferred. Recurring schedule resumes Monday December14.

Friday’s bike now has a subsequent partial lifting report,11/17sets, with skip reason unknown and ordinary recovery assumed. The Sunday run remains pending; no new30-minute cycling award. Preserve Tuesday’s pending6:35 pace award unchanged. Expected/upper full-week run estimates remain **9.565157318741448 /10.182941176470589 miles**, below15; no planned distance becomes an actual. Refresh current run, historical sets, independent working-load references and week statuses; verify and publish.

## 2026-12-14 — skip Sunday run and generate Monday

544. Athlete reports **“Skipped the run. Generate Monday.”** Record Sunday December13’s **`hybrid-2026-10-26-sun-intervals-542`** as explicitly skipped, reason unknown. No performed work, mileage, pace miss, failed tolerance attempt, new symptoms or fatigue is inferred. Preserve its original prescription and Watch files. Close the one-time weekend override with Saturday’s11/17legsets and Sunday’s skip; resume the recurring schedule today, with no makeup run.

Close [W7 outcomes](weekly-summary.md#2026-12-13--w7-outcomes): **six completed sessions,one skipped run,70lifting sets,50bike minutes,12running work minutes and4.23miles**. EvoSL remains44.12tracked miles. Start calendar **W8/Build**, keeping achievedStageD; no W8 actuals or automatic stage/volume advancement. Ordinary readiness is assumed good under the athlete’s standing directive; skip reason and current site-specific responses remain unknown.

Generate **Monday December14 — Upper A**, **`hybrid-2026-10-26-mon-upper-a-544`**, **18 working sets**:

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — top set | 155 lb | 1×4–6 | 2 | 3–4 min |
| M1b | Incline barbell bench — back-offs | 140 lb | 2×6–8 | 2–3 | 3–4 min |
| M2 | Incline DB curl | 30 lb | 2×8–12 | First1–2; final0–1 | 2 min |
| M3 | DB lateral raise | 35 lb | 4×12–20 | Firstthree1–2; final0–1 | 2 min |
| M4 | Cable pushdown | 30 lb | 3×10–15 | ≥3 | 2 min |
| M5 | Lat pulldown | 160 lb | 2×8–12 | 2 | 2–3 min |
| M6 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| M7 | Chest-supported row | 75 lb | 2×8–12 | 2 | 2–3 min |

Use [December7 same-slot actuals](lifting-log.md#2026-12-07--hybrid-v11-w7-monday-upper-a) and [independent lift progression](../program/lift-progression.md). Top155×5 atRIR2 stays155 until six; back-offs140×6/8 atRIR3/2 stay140 until both eight. Curl30×12/10 atRIR2/0 stays30 until both twelve. Lateral35×15/15/15/13 atRIR2/2/1/0 does not earn the two all-set20 exposures. Pulldown160×9/9 and row75×12/10 atRIR2 stay below their all-set12 thresholds. Pushdowns30×15/15/15 atRIR3 remain explicitly held at30 without banking credit. BWabs15/15 atRIR5/3 do not clear added weight. **No heavy single in W8**; eligible single weeks areW4/W9. No actual exposure or pending source is consumed by holding these loads.

The longer-run path remains separate from Monday lifting. December6’s controlled reduced2×6 and reported normal December7 recovery were confirmed in #542; retain that evidence and the original November21→December6 fifteen-day trigger. Sunday’s skipped normal restoration cannot validate3×6 or create a second reduced-dose requirement. Next regular SaturdayDecember19 is13days after actualDecember6; review the existing3×6 at7:10/RPE≤7 restoration then, with no new exact run or Watch file issued today. Normal-dose completion and reported normal next-day recovery still precede later ordinary credit. Preserve Tuesday’s entire independent state, including its unapplied earned6:35 candidate.

Friday’s25-minute bike has Saturday’s partial lifting report but no subsequent Sunday running. Keep its last validated25minutes; no30-minute award or invented intolerance. W7’s running budget closes at actual4.23miles. W8’s conditional two-run planning budget is **10.216765658279797miles expected /11.446153846153846upper**, below15, using Tuesday3×4 at candidate6:35 and Saturday3×6 at7:10, each10-minute warmup/cooldown and prescribed recoveries. Upper estimates include optionalfive extra warmup minutes for each and fast alert edges6:30/7:05. These are unissued planning estimates, not completed mileage or consumed pace credit.

Refresh today’s exact lifting/rest/last-time tables and the seven-day W8 schedule. Preserve all completed histories, skipped-slot actuals, shoes, prior Watch files and local restrictions. Verify and publish.

## 2026-12-14 — log Upper A and preview Tuesday

545. [Monday’s log](lifting-log.md#2026-12-14--hybrid-v11-w8-monday-upper-a) completes all 18 sets of `hybrid-2026-10-26-mon-upper-a-544` in normal Stage D. Compare with [December 7](lifting-log.md#2026-12-07--hybrid-v11-w7-monday-upper-a) under [lift progression](../program/lift-progression.md#ordinary-progression). Ordinary recovery is assumed good. No new symptoms or measured recovery were reported.

| Exercise | December 14 result | Next decision |
|---|---|---|
| Incline bench top set | 155×6 at RIR 2, up from five reps | Earn 157.5 lb on the next ordinary top set, or 160 if the 2.5 lb step is unavailable. Review the W9 single separately. |
| Incline back-offs | 140×8/8 at RIR 2/2, up from 6/8 | Both sets qualify for the smallest available increase, 142.5 lb if possible. |
| Incline DB curl | 30×12/10 at RIR 1/0 | Hold 30 until the second set also reaches 12. |
| Lateral raise | 35×15/15/15/15 at RIR 2/1/1/0 | The last set gained two reps at the same effort. Hold 35 until all four sets reach 20 twice. |
| Pushdown | 30×15/15/15 at RIR 5/5/5 | Keep the athlete’s 30 lb hold and at least 3 RIR. No automatic increase accrues during the hold. |
| Lat pulldown | 160×12/9 at RIR 2/2, up from 9/9 | Hold 160 until both sets reach 12. |
| Decline crunch | BW×15/15 at RIR 3/3 | Retain bodyweight only, two sets maximum and at least 3 RIR pending loading review. |
| Chest-supported row | 80×12/12 at RIR 2/2, up from 75×12/10 | Establish 80 lb as performed. Both sets at 80 qualify for the smallest available increase above 80. |

Keep the original 75 lb row prescription. The athlete completed the full dose at a higher weight. Establish a new comparison at 80. Changes in first-set reserve also require fresh comparisons for back-offs, curls, pushdowns and decline crunches. Keep bodyweight results separate from the baseline ab exercise. All three earned load changes await the next applicable prescription. If the [W9 single](../program/lift-progression.md#heavy-single) replaces the ordinary top set, preserve that top-set increase for its next eligible use.

Issue [Tuesday December 15’s preview](cardio-log.md#2026-12-14--preview-w8-tuesday-intervals), `hybrid-2026-10-26-tue-intervals-545`. Run 10 easy minutes, then **3 × 4 minutes at 6:35/mi** with two 3-minute easy jog or walk recoveries between reps, then 10 easy minutes. The planned total is **38 minutes**. Allow up to five extra warmup minutes if needed. Cap the final rep at RPE 8. [Watch file](../runs/2026-12-15.workout) with current pace guidance of 6:30–6:40/mi during work only.

[December 9](cardio-log.md#2026-12-09--hybrid-v11-w7-wednesday-intervals-moved-from-tuesday) yielded 6:34, 6:21 and 6:24/mi at RPE 7, 8 and 8 with no extra interval rest. The slowest rep beat 6:40 by six seconds. Apply the [five-second increase](../program/run-progression.md#choose-the-next-normal-prescription) once and keep 12 work minutes. The overlapping two-hit route adds no further step. Clear the prior counts before this new target and preserve actual results at their original pace. The cancelled W5 change stays cancelled.

The December 13 skip belongs to the separate longer run. Saturday remains conditional on review of the 3×6 restoration at 7:10/mi. Including that run, both warmups, recoveries and cooldowns, the week projects to 10.22 miles and an upper estimate of 11.45, below 15. W8 has one completed workout, 18 lifting sets and no logged cardio yet. Shoe mileage is unchanged.

## 2026-12-15 — rain swap for Tuesday and Wednesday

546. The athlete expects rain all day Tuesday. Move delts/arms A and its bike to **Tuesday, December 15**, and the short run to **Wednesday, December 16**. Resume the regular schedule Thursday, December 17 with Upper B. Ordinary readiness is assumed good. No new symptoms were reported. Both sessions remain unperformed.

**Tuesday · `hybrid-2026-10-26-tue-delts-arms-a-546` · 10 working sets** with 2 minutes between sets. Keep [Wednesday’s effort targets](../program/wednesday.md) after Monday Upper A. The [December 8 results](lifting-log.md#2026-12-08--hybrid-v11-w7-tuesday-deltsarms-a-moved-from-wednesday) support the same weights under [ordinary progression](../program/lift-progression.md#ordinary-progression).

| Exercise | Dec 8 reps | Today | RIR | Reason to hold |
|---|---|---|---|---|
| DB lateral raise | 15/15/15/15 | 35 lb × 4×12–20 | 2–3 | Requires four sets of 20 twice |
| Unilateral machine preacher curl | 12/9 | 75 lb × 2×8–12 per arm | ≥3 | Second set below 12 |
| Reverse pec deck | 20/15 | 145 lb × 2×12–20 | 1–2 | Second set below 20 |
| Rope cable hammer curl | 12/12 | 57.5 lb × 2×10–15 | 3 | Both sets below 15 |

Omit the four WE5 calf sets today under the [run spacing rule](../program/schedule.md#constraints-that-affect-selection). Keep 380 lb and four sets for the next regular Wednesday, subject to review. No redistribution or makeup. Sunday’s leg session remains scheduled.

**Cycle for 30 easy minutes after lifting**, target RPE 3, acceptable 2–4. Seat +4, handle +3, height 11. The [December 8 ride](cardio-log.md#2026-12-08--hybrid-v11-w7-tuesday-bike-moved-from-wednesday) was 25 minutes in Zone 2 at 110 W. The [December 9 run](cardio-log.md#2026-12-09--hybrid-v11-w7-wednesday-intervals-moved-from-tuesday) met its targets and the athlete completed [all 20 Upper B sets](lifting-log.md#2026-12-10--hybrid-v11-w7-thursday-upper-b) the next day. Under [cycling progression](../program/endurance.md#cycling), try five more minutes within the 35-minute ceiling. The last validated duration remains 25 minutes until the subsequent run and lift support 30.

**Wednesday preview · `hybrid-2026-10-26-wed-intervals-546`**. Run 10 easy minutes, **3 × 4 minutes at 6:35/mi** with 3 minutes of easy jogging or walking between reps, then 10 easy minutes. Final rep RPE ≤8. Total 38 minutes, with up to five additional warmup minutes if needed. The [Wednesday Watch workout](../runs/2026-12-16.workout) guides current pace at 6:30–6:40/mi on work reps only.

This replaces the unperformed December 15 prescription from [#545](#2026-12-14--log-upper-a-and-preview-tuesday). Retain the old export. The December 9 pace improvement was applied once in #545. Seven days between short sessions leaves the target, 12 work minutes and counters unchanged. Neither a missed run nor a new pace increase follows from the date change. The longer-run restoration remains conditional. W8 estimates stay at 10.22 miles expected and 11.45 upper, below 15. Only Monday’s 18 sets are logged in W8. No completed cycling, running, shoe mileage or lifting exposures are added.

## 2026-12-15 — log delts, arms and rowing, and preview Wednesday

547. [Tuesday’s lift](lifting-log.md#2026-12-15--hybrid-v11-w8-tuesday-deltsarms-a-moved-from-wednesday) completed all 10 sets in the [rain swap](#2026-12-15--rain-swap-for-tuesday-and-wednesday). Each of the four exercises received its full Stage D prescription. Compare with [December 8](lifting-log.md#2026-12-08--hybrid-v11-w7-tuesday-deltsarms-a-moved-from-wednesday) under [ordinary progression](../program/lift-progression.md#ordinary-progression).

| Slot | Dec 8 reps | Dec 15 load × reps, RIR | Next delts/arms A |
|---|---|---|---|
| WE1 lateral raise | 15/15/15/15 | 35 × 20/17/15/15, 3/3/3/2 | Hold 35 lb. Total reps rose from 60 to 67 at the same reserve. Progression requires all four sets at 20 twice. |
| WE2 preacher curl | 12/9 | 75 × 12/12, 3/3 | Increase from 75 lb. Both sets reached 12. Keep ≥3 RIR on the weaker arm. |
| WE3 reverse pec deck | 20/15 | 145 × 20/20, 3/2 | Increase from 145 lb. Both sets reached 20 with reserve. First-set RIR changed from 2 to 3, so start a new comparison. |
| WE4 hammer curl | 12/12 | 57.5 × 15/15, 3/3 | Increase from 57.5 lb. Both sets reached 15 at 3 RIR. |

Each increase is the smallest available step that preserves the rep floor and prescribed RIR, subject to elbow comfort on curls. The three increases remain unused and apply only to delts/arms A. WE5 remains at four sets of 380 lb when next scheduled if comfortable. The planned omission before intervals adds no calf exposure or makeup work.

[Rowing](cardio-log.md#2026-12-15--hybrid-v11-w8-tuesday-rowing-in-place-of-bike) replaced cycling for this session. W8 now has two completed sessions, 28 lifting sets, 30 minutes of Zone 2 rowing at a 2:27 average split, and no cycling or running. The [validated bike duration](../program/endurance.md#cycling) stays at 25 minutes.

**Wednesday, December 16 preview** · `hybrid-2026-10-26-wed-intervals-546`. Assume normal recovery under the [standing directive](../program/readiness.md). No new local symptom or recovery observations were reported. Keep the [Watch workout](../runs/2026-12-16.workout) from #546. Run 10 minutes easy, **3 × 4 minutes at 6:35/mi** with 3 minutes of easy jogging or walking between reps, then 10 minutes easy. Final rep RPE ≤8. Total 38 minutes plus up to 5 optional warmup minutes.

[December 9](cardio-log.md#2026-12-09--hybrid-v11-w7-wednesday-intervals-moved-from-tuesday) earned one [5 s/mi increase](../program/run-progression.md#choose-the-next-normal-prescription) from 6:40 at unchanged volume. [Decision #545](#2026-12-14--log-upper-a-and-preview-tuesday) already applied it. The W8 mileage forecast remains 10.22 miles expected and 11.45 upper, including Saturday’s conditional longer run. No running or shoe mileage is added.

## 2026-12-16 — activate Wednesday intervals

548. Activate [Wednesday’s preview](#2026-12-15--log-delts-arms-and-rowing-and-preview-wednesday) under the [rain swap](#2026-12-15--rain-swap-for-tuesday-and-wednesday). Keep prescription `hybrid-2026-10-26-wed-intervals-546` and the [December 16 Watch workout](../runs/2026-12-16.workout). Tuesday’s lift omitted calves as planned and included 30 minutes of Zone 2 rowing. Assume normal recovery under the [standing directive](../program/readiness.md). The regular schedule resumes Thursday.

**Today** · 10 minutes easy, **3 × 4 minutes at 6:35/mi** with 3 minutes of easy jogging or walking between reps only, then 10 minutes easy. Final rep RPE ≤8. Total 38 minutes, plus up to 5 optional warmup minutes. Work alerts cover 6:30–6:40/mi.

[December 9](cardio-log.md#2026-12-09--hybrid-v11-w7-wednesday-intervals-moved-from-tuesday) was 6:34, 6:21 and 6:24/mi at RPE 7/8/8 with both planned recoveries. The slowest rep beat 6:40 by 6 seconds per mile. [Decision #545](#2026-12-14--log-upper-a-and-preview-tuesday) already applied the [5 s/mi increase](../program/run-progression.md#choose-the-next-normal-prescription) at unchanged volume. Seven days since the last short run leaves the normal dose in place. The longer run still has its own return review. Including Saturday’s conditional run, W8 projects 10.22 miles with an upper estimate of 11.45, below 15. No completion, mileage or further progression recorded.

## 2026-12-16 — log Wednesday intervals and preview Thursday

549. [Wednesday’s run](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) completed the [rain swap](#2026-12-16--activate-wednesday-intervals) under `hybrid-2026-10-26-wed-intervals-546`. The athlete corrected all three 4-minute reps to **6:35/mi** due to GPS issues, with **RPE 8/8/8**. The Watch readings of 6:40, 6:35 and 6:38 also pass the 6:40 cutoff. Both 3-minute recoveries were complete. The athlete confirmed all 1:35 of pauses occurred outside the interval block. The 5:03 cooldown falls within the [5–10 minute range](../program/endurance.md).

**First hit at 6:35/mi** under the [standing recovery assumption](../program/readiness.md). The previous increase from 6:40 was applied once in [#545](#2026-12-14--log-upper-a-and-preview-tuesday). The corrected paces show no faster margin. Final RPE 8 meets the cap but exceeds the thresholds for a comfortable hit (6) and an extra rep (7). [Hold 3 × 4 at 6:35/mi](../program/run-progression.md#choose-the-next-normal-prescription) for the next short run, pending weekly review. A second comparable hit can earn 6:30/mi.

The summary’s 3.73 miles bring the Evo SL to 47.85 miles. W8 now projects 9.07 miles, up to 9.68 including Saturday’s conditional longer run. That run still needs its separate [return review](../program/run-return.md).

**Thursday December 17 · [Upper B](../program/thursday.md) preview · 20 working sets** · `hybrid-2026-10-26-thu-upper-b-549`. Resume the regular schedule. Apply [December 10 results](lifting-log.md#2026-12-10--hybrid-v11-w7-thursday-upper-b) under [independent progression](../program/lift-progression.md#ordinary-progression).

| Exercise | Load | Sets × reps | RIR | Rest | December 10 evidence and decision |
|---|---|---|---|---|---|
| Incline barbell bench | 142.5 lb | 3×6–8 | 2–3 | 3 min | 140 × 8/8/8 at 3/3/2 earned an increase |
| Unilateral machine preacher curl | 75 lb | 2×8–12 per arm | ≥3 | 2 min | 8/8 at 3/3. Tuesday’s increase applies only to delts/arms A |
| DB lateral raise | 35 lb | 4×12–20 | 1–2, final 0–1 | 2 min | 13/13/13/13 at 2/2/2/1. Need 4×20 twice |
| Pull-up | BW + 10 lb | 2×6–12 | 2 | 2–3 min | 12/9 at 2/2. Second set below 12 |
| Cable pushdown | 30 lb | 3×10–15 | ≥3 | 2 min | 30/30/32.5 × 15 at 3 RIR. Keep the [30 lb hold](../program/lift-progression.md#pushdown-rebuild-from-november-27) |
| Seated cable row | 125 lb | 2×8–12 | 2 | 2–3 min | 122.5 × 12/12 at 2/2 earned an increase |
| Decline crunch | BW | 2×10–15 | ≥3 | 2 min | 15/15 at 3/3. Added weight still requires an ab review |
| Straight-arm cable pulldown | 50 lb | 2×10–15 | 1–2 | 2 min | 12/10 at 2/1. Neither set reached 15 |

Use the smallest available increase for incline and seated row. If it prevents reaching the rep floor at the target RIR, keep the previous load. No new symptom clearance or Thursday completion is inferred.

## 2026-12-17 — activate Thursday Upper B

550. The rain swap is complete. Resume the regular Thursday schedule and activate the [20-set Upper B prescription from #549](#2026-12-16--log-wednesday-intervals-and-preview-thursday) unchanged under `hybrid-2026-10-26-thu-upper-b-549`. Assume normal recovery under the [standing directive](../program/readiness.md). No new symptoms or performance were reported.

On [December 10](lifting-log.md#2026-12-10--hybrid-v11-w7-thursday-upper-b), incline bench reached 140 lb × 8/8/8 at 3/3/2 RIR and seated row reached 122.5 lb × 12/12 at 2/2 RIR. Both [earned increases](../program/lift-progression.md#ordinary-progression) are already in the preview at 142.5 and 125 lb respectively. Keep Thursday preacher curls at 75 lb, pushdowns at 30 lb and crunches at bodyweight for at most two sets, all with at least 3 RIR. No additional progression or completion recorded.

## 2026-12-17 — log Upper B and preview Friday

551. [Thursday Upper B](lifting-log.md#2026-12-17--hybrid-v11-w8-thursday-upper-b) completed all 20 sets. Compare with [December 10](lifting-log.md#2026-12-10--hybrid-v11-w7-thursday-upper-b) using [independent lift progression](../program/lift-progression.md#ordinary-progression). [Normal recovery is assumed](../program/readiness.md). No site-specific response was reported.

- **Incline bench and seated row** both exceeded their prescribed loads. Hold bench at 145 lb after 6/6/6 at 3/2/2 RIR and rows at 140 lb after 10/8 at 2 RIR. Build toward 8/8/8 and 12/12 at the new loads. The December 10 increases were applied in #549.
- **Thursday preacher curls** improved from 8/8 to 12/12 at 75 lb and 3 RIR. Use the smallest available increase that permits at least 8 per arm with ≥3 RIR and comfortable elbows. This is independent of Tuesday’s increase.
- Laterals rose from 52 to 58 reps at 35 lb, pull-ups from 21 to 22 at BW + 10 lb and straight-arm pulldowns from 22 to 26 at 50 lb. Each still has sets below the rep ceiling. Hold all three loads.
- Pushdowns reached 3×15 at 30 lb and crunches reached 2×15 at bodyweight, all at 3 RIR. Keep the [30 lb hold](../program/lift-progression.md#pushdown-rebuild-from-november-27) and two-set bodyweight restriction. Neither earns a load increase.

**Friday, December 18 · [Delts/arms B](../program/saturday.md) + bike · preview** · `hybrid-2026-10-26-fri-delts-arms-b-551`. Complete 15 lifting sets with 2 minutes between sets. Use [December 11 results](lifting-log.md#2026-12-11--hybrid-v11-w7-friday-deltsarms-b) and the [saved forearm review](#2026-12-03--forearm-review-and-two-set-prescription).

| Exercise | Load | Sets × reps | RIR | Reason |
|---|---|---|---|---|
| DB lateral raise | 35 lb | 4×12–20 | 1–2, final 0–1 | 18/15/15/15. Need 4×20 twice |
| Incline DB curl | 30 lb | 2×8–12 | 1–2, final 0–1 | 10/10. Build toward 12/12 |
| Cable pushdown | 30 lb | 3×10–15 | ≥3 | 15/15/15 at 3 RIR. Hold remains active |
| Reverse pec deck | 145 lb | 2×12–20 | 1–2 | 150×12 then 145×14. Build both sets at 145 |
| Cable reverse curl | 27.5 lb | 2×15 | ≥4 | Last performed as one set of 15 |
| Cable wrist curl | 27.5 lb | 2×15 | ≥4 | Last performed as one set of 20 |

Both forearm exercises were last performed [November 20](lifting-log.md#2026-11-20--hybrid-v11-w4-friday-deltsarms-b) and skipped the last three Fridays. The December 3 elbow review permits two sets each. Keep the conservative effort limit for the first two-set session and omit aggravating work.

**Bike after lifting** for 30 easy minutes, target RPE 3 (acceptable 2–4). Seat +4, handle +3, height 11. After the [December 11 ride](cardio-log.md#2026-12-11--hybrid-v11-w7-friday-bike) of 25 minutes at 115 W in Zone 2, Saturday legs were partial and Sunday’s run was skipped. The [next completed run](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) met the targets and Thursday’s full lift met every rep and effort floor. That supports a five-minute trial under [cycling progression](../program/endurance.md#cycling). Keep 25 minutes as the validated duration until the subsequent run and lift support 30.

W8 now has four completed sessions, 48 lifting sets, 30 minutes of rowing and 3.73 running miles. No Friday work is logged. Saturday’s longer run remains subject to its separate return review.

## 2026-12-18 — activate Friday delts and arms B

552. Activate [Friday’s prescription from #551](#2026-12-17--log-upper-b-and-preview-friday) unchanged under `hybrid-2026-10-26-fri-delts-arms-b-551`. Assume [normal recovery](../program/readiness.md). Complete 15 sets with two minutes of rest. Keep pushdowns at 30 lb with ≥3 RIR. The [forearm review](#2026-12-03--forearm-review-and-two-set-prescription) allows two sets of 15 each at 27.5 lb with ≥4 RIR.

After lifting, try 30 easy minutes on the bike at RPE 3 (acceptable 2–4), seat +4, handle +3, height 11. The [December 16 intervals](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) and [December 17 Upper B](lifting-log.md#2026-12-17--hybrid-v11-w8-thursday-upper-b) support this [five-minute increase](../program/endurance.md#cycling). Keep 25 minutes as the validated duration pending the ride and subsequent run and lift. Today’s work remains unperformed.

## 2026-12-18 — log Friday and preview Saturday

553. [Friday’s lift](lifting-log.md#2026-12-18--hybrid-v11-w8-friday-deltsarms-b) completed 13 of 15 sets. The reverse pec deck was unavailable and the athlete [skipped cycling for time](cardio-log.md#2026-12-18--hybrid-v11-w8-friday-bike-skipped). Keep the 25-minute cycling reference until a longer ride and subsequent performance support a change. No makeup work. W8 has 61 lifting sets, 30 minutes of rowing and 3.73 running miles through Friday.

**Next Friday lift** · Apply [independent progression](../program/lift-progression.md#ordinary-progression) against [December 11](lifting-log.md#2026-12-11--hybrid-v11-w7-friday-deltsarms-b).

- Lateral raises improved from 63 to 66 total reps at the same effort. Hold 35 lb until all four sets reach 20 twice. Incline curls improved from 10/10 to 10/11 at 1/0 RIR. Hold 30 lb until both sets reach 12.
- Pushdowns reached 15/15/15 at 3 RIR. Keep the [30 lb hold](../program/lift-progression.md#pushdown-rebuild-from-november-27). Keep the last 145 lb recommendation for the pec deck. No new exposure there.
- Both forearm exercises met the [cautious two-set targets](#2026-12-03--forearm-review-and-two-set-prescription). If comfortable, repeat 27.5 then 35 lb on reverse curls and 35 lb on both wrist curl sets for 15 reps at ≥4 RIR. Only one reverse curl set used 35 lb. The ordinary requirement of two qualifying sessions at the 20-rep ceiling remains unmet.

**Saturday, December 19 · longer intervals preview** · `hybrid-2026-10-26-sat-intervals-553`. [Normal recovery is assumed](../program/readiness.md) for planning. The [December 6 return check](cardio-log.md#2026-12-12--december-6-return-check-and-sunday-restoration-preview) confirmed 2 × 6 at 6:45 and 6:44/mi, RPE 7/7, uninterrupted work and normal next-day recovery. December 13 was skipped. The 13-day gap permits [restoring one level](../program/run-return.md#missed-work-illness-and-return) to the usual 3 × 6 at 7:10/mi. No pace increase or ordinary credit. Controlled completion and reported normal next-day recovery are required before later longer runs count.

Run 10 minutes easy, **3 × 6 minutes at 7:10/mi**, with 2 minutes of easy jogging or walking between reps, then 10 minutes easy. Total 42 minutes plus up to 5 optional warmup minutes. Start no faster than 7:10 and slow as needed for final RPE ≤7. The [Watch file](../runs/2026-12-19.workout) uses 7:05–7:15/mi alerts during work only. Wednesday’s 3.73 miles and Saturday’s estimate bring the [week](../program/endurance.md#running-mileage-ceiling) to 9.07 miles expected and 9.68 upper, below 15. No planned mileage added to shoes.

## 2026-12-19 — swap legs and longer intervals

554. Move [Sunday’s leg session](../program/sunday.md) to Saturday, December 19 and the [planned longer run](#2026-12-18--log-friday-and-preview-saturday) to Sunday, December 20. This is a one-time exception to the [spacing rule](../program/schedule.md#constraints-that-affect-selection) at the athlete’s request. Resume the usual schedule Monday, December 21. Assume [normal recovery](../program/readiness.md) for planning. Check the response to legs before the run.

**Saturday · 17 working sets** · `hybrid-2026-10-26-sat-legs-554`. Follow [independent progression](../program/lift-progression.md#ordinary-progression) using [December 12](lifting-log.md#2026-12-12--hybrid-v11-w7-saturday-legs-moved-from-sunday) and [December 5](lifting-log.md#2026-12-05--hybrid-v11-w6-saturday-legs-moved-from-sunday) for the two skipped lifts.

| Exercise | Load | Sets × reps | RIR | Rest | Previous result and decision |
|---|---|---|---|---|---|
| Decline crunch | BW | 2×10–15 | ≥3 | 2 min | 15/15 at 5 RIR. Keep the two-set bodyweight limit |
| Leg-press calf raise | 380 lb | 4×10–15 | 1–2 | 2 min | 12/10/10/11. Hold if comfortable |
| Hack squat | 135 lb | 3×6–10 | 2 | 2–3 min | 10/9/8. Build toward 10/10/10 |
| Seated leg curl | 115 lb | 3×8–12 | 2 | 2 min | Dec 5 · 12/12/10. Hold for three sets |
| Leg extension | 140 lb starting | 3×10–15 | 1–2 | 2 min | Dec 5 · 130/135/140 × 20/15/15. Only one set at 140. Reduce if needed to reach 10 reps at 1–2 RIR |
| 45-degree back extension | Smallest step above 35 lb | 2×8–12 | 2 | 2 min | 35 × 12/12 at 4 RIR earned one increase. Keep 35 if the next load prevents 8 reps at 2 RIR |

Apply the December 12 back extension increase once. The exact increment remains unknown. No makeup sets or new actuals.

**Sunday preview** · `hybrid-2026-10-26-sun-intervals-554`. The [December 6 return check](cardio-log.md#2026-12-12--december-6-return-check-and-sunday-restoration-preview) confirmed a controlled 2 × 6 and normal next-day recovery. The [December 13 skip](cardio-log.md#2026-12-13--hybrid-v11-w7-sunday-run-skipped) leaves a 14-day gap to December 20. [Restore the normal dose](../program/run-return.md#missed-work-illness-and-return) without a pace increase. The new [Sunday Watch workout](../runs/2026-12-20.workout) replaces the unperformed Saturday preview. Keep the earlier file for history.

Run 10 minutes easy, **3 × 6 minutes at 7:10/mi** with 2 minutes of easy jogging or walking between reps, then 10 minutes easy. Total 42 minutes, plus up to 5 optional warmup minutes. Start no faster than 7:10 and slow as needed for final RPE ≤7. Work alerts cover 7:05–7:15/mi. Shorten or skip if residual leg fatigue interferes, Achilles symptoms worsen or pain changes gait. Controlled completion and reported normal next-day recovery are required before subsequent longer runs earn progression.

Wednesday’s 3.73 miles and Sunday’s plan still give 9.07 miles expected and 9.68 upper for W8, below 15. No mileage or progression credit added.

## 2026-12-19 — log W8 legs and preview Sunday’s longer intervals

555. [Saturday’s 17 sets](lifting-log.md#2026-12-19--hybrid-v11-w8-saturday-legs-bodyweight-abs--calves-moved-from-sunday) bring W8 to 78 lifting sets, 30 minutes of rowing and 3.73 running miles. Apply [ordinary progression](../program/lift-progression.md#ordinary-progression) against [December 12](lifting-log.md#2026-12-12--hybrid-v11-w7-saturday-legs-moved-from-sunday) and [December 5](lifting-log.md#2026-12-05--hybrid-v11-w6-saturday-legs-moved-from-sunday). Assume [normal recovery](../program/readiness.md) for planning.

- Hack squat increased from 10/9/8 to 10/10/10 at 135 lb and 2 RIR. Use the smallest available increase next time if it allows at least six reps at 2 RIR. The increase remains unused.
- Leg curls matched December 5 at 115 lb × 12/12/10. First-set reserve changed from 3 to 2. Keep 115 lb until all three reach 12. Leg extensions used 145 lb for 12/14/12 at 2/1/1 RIR, above the planned 140 lb start. Keep 145 lb until all three reach 15.
- Back extensions used 35 and 44 lb for 12 each at 10 and 4 RIR. The December 12 increase was applied once by #554. Start both sets at 44 lb next time and establish two sets there before any further increase.
- Keep crunches at bodyweight for at most two sets at ≥3 RIR. Both sets matched December 12 at 15 reps and 5 RIR. The original strain site still needs a separate loading review.
- Calf raises at 380 lb went from 49 to 43 to 40 total reps over December 5, 12 and 19. First sets went 12/12/10 at 2 RIR. This reaches the [three-session decline threshold](../program/adjustments.md#compare-performance) if conditions matched. Keep the November 23 reference and hold 380 lb only if comfortable while confirming setup, range, rest and Achilles response.

**Sunday, December 20 · preview** · Keep [the existing Sunday prescription](#2026-12-19--swap-legs-and-longer-intervals), `hybrid-2026-10-26-sun-intervals-554`, and [Watch workout](../runs/2026-12-20.workout). The [December 6 return check](cardio-log.md#2026-12-12--december-6-return-check-and-sunday-restoration-preview) and 14-day gap allow a [return to three reps](../program/run-return.md#missed-work-illness-and-return). Check legs and Achilles after Saturday’s four calf sets. Shorten or skip if fatigue interferes, symptoms worsen or pain changes gait.

Run 10 minutes easy, **3 × 6 minutes at 7:10/mi** with 2 minutes of easy jogging or walking between reps, then 10 minutes easy. Total 42 minutes plus up to 5 optional warmup minutes. Start no faster than 7:10/mi and slow as needed for final RPE ≤7. This run earns no pace increase. Controlled completion and reported normal Monday recovery are required before later longer runs can earn progression. W8 remains at 9.07 miles expected and 9.68 upper, below 15. No planned miles added to shoes.

## 2026-12-20 — skip longer intervals and preview W9 Upper A

556. Rest Sunday. The athlete [reported tiredness](injury-log.md#2026-12-20--tiredness-and-skipped-run) and [skipped the moved run](cardio-log.md#2026-12-20--hybrid-v11-w8-sunday-run-skipped) from [#554](#2026-12-19--swap-legs-and-longer-intervals). Close [W8](weekly-summary.md#2026-12-20--w8-outcomes) without a pace miss, mileage, makeup work or stage change. The [readiness rule](../program/readiness.md) overrides the usual recovery assumption while tired. One tired day alone does not trigger a [global fatigue reduction](../program/adjustments.md#global-fatigue).

**Monday, December 21 · Upper A readiness review** · `hybrid-2026-10-26-mon-recovery-556`. Rest if still tired. Review readiness before prescribing work, as in [#518](#2026-11-29--skip-run-for-tiredness). The [December 14 top set](lifting-log.md#2026-12-14--hybrid-v11-w8-monday-upper-a) of 155 × 6 at 2 RIR supports a possible 175 lb [W9 single](../program/lift-progression.md#heavy-single) only if recovered and otherwise eligible. No single or increases issued. Preserve the ordinary top-set, back-off and row increases earned in [#545](#2026-12-14--log-upper-a-and-preview-tuesday), the 30 lb pushdown hold and bodyweight-only abs.

**Running** · Keep [December 16’s first qualifying short run](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) at 3 × 4 minutes and 6:35/mi. December 26 would be 20 days after the [last completed longer run](cardio-log.md#2026-12-06--hybrid-v11-w6-sunday-return-run). The [15–28 day return rule](../program/run-return.md#missed-work-illness-and-return) calls for one level below the last successful 3 × 6. If recovered on that date, review 2 × 6 minutes starting no faster than 7:10/mi, with 2 minutes easy between and final RPE ≤7. Require controlled completion and reported normal next-day recovery before restoring the third rep. Validate the full dose and its recovery before subsequent longer runs earn credit. No W9 run issued yet.

## 2026-12-21 — W9 Monday Upper A

557. [Good recovery today](injury-log.md#2026-12-21--good-recovery-before-upper-a) replaces the [readiness preview](#2026-12-20--skip-longer-intervals-and-preview-w9-upper-a) with [Monday Upper A](../program/monday.md), `hybrid-2026-10-26-mon-upper-a-557`. Stage D, **18 working sets**. No cardio or makeup run. All work remains unperformed.

| Slot | Exercise | Load | Sets × reps | RIR | Rest |
|---|---|---|---|---|---|
| M1a | Incline barbell bench — heavy single | 175 lb | 1×1 | 1–2 | 3–4 min |
| M1b | Incline barbell bench — back-offs | 142.5 lb | 2×6–8 | 2–3 | 3–4 min |
| M2 | Incline DB curl | 30 lb | 2×8–12 | 1–2 then 0–1 | 2 min |
| M3 | DB lateral raise | 35 lb | 4×12–20 | 1–2 on sets 1–3, then 0–1 | 2 min |
| M4 | Cable pushdown | 30 lb | 3×10–15 | ≥3 | 2 min |
| M5 | Lat pulldown | 160 lb | 2×8–12 | 2 | 2–3 min |
| M6 | Decline crunch — bodyweight | BW | 2×10–15 | ≥3 | 2 min |
| M7 | Chest-supported row | Calibrate · smallest step above 80 lb | 2×8–12 | 2 | 2–3 min |

**Incline single** · The [December 14 top set](lifting-log.md#2026-12-14--hybrid-v11-w8-monday-upper-a) gives an estimated max of 155 × (1 + 8/30) = 196.33 lb. The [W9 rule](../program/lift-progression.md#heavy-single) divides the unrounded result by 1.1 and rounds 178.48 down to **175 lb**. The [W4 single](lifting-log.md#2026-11-16--hybrid-v11-w4-monday-upper-a-single) was 170 × 1 at 1 RIR. There is no active lifting return or global fatigue restriction. The joint response to the November 16 single remains unknown. Skip the single if pressing aggravates a joint or tendon, or if any joint issue from the November 16 single is still unresolved.

Use the same incline setup. Prepare with 45 × 10, 90 × 5, 125 × 3 and 150 × 1. Lower the single if needed. Only if 175 × 1 clearly leaves at least 3 reps, do one further 180 × 1 and stop. Record both if performed. Only the last counts. There is no regular top set today.

**December 14 results and [independent increases](../program/lift-progression.md#incline-slots)** · Keep the [earned ordinary top set](#2026-12-14--log-upper-a-and-preview-tuesday) of 157.5 lb, or 160 if a 2.5 lb increase is unavailable, for the next eligible normal session. Reduced W10 work cannot use that credit. Keep the back-off plan already earned by 140 × 8/8 at 2 RIR. Use 142.5 lb, or 145 if 5 lb is the smallest step. Rows at 80 × 12/12 at 2 RIR earned the smallest available step on the same apparatus. Apply the back-off and row increases once. If the new weight prevents the rep floor at the target RIR, use a smaller step or return to 140 and 80 lb respectively.

Curls at 30 × 12/10 and pulldowns at 160 × 12/9 still need 12 on both sets. Lateral raises at 35 × 15/15/15/15 need four sets of 20 on two Mondays. Keep the [pushdown hold](../program/lift-progression.md#pushdown-rebuild-from-november-27) despite 30 × 15/15/15 at 5 RIR. Bodyweight crunches reached 15/15 at 3 RIR. Keep them unweighted and comfortable with a two-set maximum.

The [December 20 skip](cardio-log.md#2026-12-20--hybrid-v11-w8-sunday-run-skipped) stands. Tuesday’s short intervals and Saturday’s reduced return are conditional plans. Together they project 9.14 miles, up to 10.36 with both optional warmups and fast alert edges, under the 15-mile ceiling. No W9 run or shoe mileage recorded.

## 2026-12-21 — log W9 Upper A and preview Tuesday

558. [Monday’s Upper A](lifting-log.md#2026-12-21--hybrid-v11-w9-monday-upper-a-single) completed all 18 sets from [#557](#2026-12-21--w9-monday-upper-a). Apply the athlete’s **5 lb minimum total increment** to [incline barbell bench](../program/lift-progression.md#incline-slots). Each of M1a, M1b and T1 still progresses separately.

- The [heavy single](../program/lift-progression.md#heavy-single) rose from [170 lb on November 16](lifting-log.md#2026-11-16--hybrid-v11-w4-monday-upper-a-single) to 175 lb at the same 1 RIR. The 180 lb attempt was unnecessary. The single leaves the [December 14 ordinary top set](lifting-log.md#2026-12-14--hybrid-v11-w8-monday-upper-a) of 155 × 6 at 2 RIR intact. Its earned increase becomes 160 lb for the next eligible normal top set.
- The 145 lb back-offs reached 6/6 at 3/2 RIR. Hold 145 until both reach eight at the target effort. Thursday’s separate 145 lb reference stays unchanged.
- Monday curls at 30 lb improved from 12/10 to 12/12 with 2/1 RIR. Both reached the ceiling and earned the [smallest available dumbbell increase](../program/lift-progression.md#ordinary-progression). Save this and the regular bench increase through [W10 reduced lifting](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c).
- Rows increased from 80 × 12/12 to 90 × 10/10 at 2 RIR. Hold 90 until both sets reach 12. Pulldowns repeated 160 × 12/9 at 2 RIR. Keep 160.
- All four 35 lb lateral sets reached 15 with more reserve on the last three sets than on December 14. Keep 35 until all four reach 20 on two qualifying Mondays. Keep pushdowns at 30 lb and crunches at bodyweight, both at ≥3 RIR. No local symptom clearance inferred.

**Tuesday, December 22 · [short intervals preview](cardio-log.md#2026-12-22--preview-w9-tuesday-intervals)** · `hybrid-2026-10-26-tue-intervals-558`. [Assume normal recovery](../program/readiness.md) for planning. [December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) was the first qualifying 3 × 4 at 6:35/mi. The corrected paces matched the target, and final RPE 8 met the cap. [Repeat pace and duration](../program/run-progression.md#choose-the-next-normal-prescription). A second qualifying run at this target can earn 6:30/mi. Sunday’s skipped longer run remains separate.

Run 10 minutes easy, **3 × 4 minutes at 6:35/mi** with 3 minutes easy jogging or walking between reps, then 10 minutes easy. Final RPE ≤8. Total 38 minutes plus up to 5 optional warmup minutes. [Watch file](../runs/2026-12-22.workout) with work alerts from 6:30 to 6:40/mi. Including Saturday’s conditional 2 × 6, W9 projects to 9.14 miles, up to 10.36 with both longer warmups and faster alert edges. No W9 miles logged.

## 2026-12-22 — swap Tuesday and Wednesday

559. By request, move delts/arms A and cycling to **Tuesday, December 22** and the short intervals to **Wednesday, December 23**. Resume the regular schedule Thursday with Upper B. Assume [normal recovery](../program/readiness.md) after Monday’s 18 sets. Both moved sessions remain unperformed.

**Tuesday · `hybrid-2026-10-26-tue-delts-arms-a-559` · 10 sets, 2 minutes of rest between sets.** Keep the [Stage D prescription](../program/wednesday.md) for all four upper-body exercises. Apply the three [increases earned on December 15](#2026-12-15--log-delts-arms-and-rowing-and-preview-wednesday) once, using the [smallest available increase](../program/lift-progression.md#ordinary-progression) on the same equipment.

| Exercise | [December 15](lifting-log.md#2026-12-15--hybrid-v11-w8-tuesday-deltsarms-a-moved-from-wednesday) · reps and RIR | Today’s load | Sets × reps | RIR |
|---|---|---|---|---|
| DB lateral raise | 20/17/15/15 at 3/3/3/2 | 35 lb | 4 × 12–20 | 2–3 |
| Unilateral machine preacher curl | 12/12 at 3/3 | Next setting above 75 lb | 2 × 8–12 per arm | ≥3 |
| Reverse pec deck | 20/20 at 3/2 | Next setting above 145 lb | 2 × 12–20 | 1–2 |
| Rope cable hammer curl | 15/15 at 3/3 | Next setting above 57.5 lb | 2 × 10–15 | 3 |

Both curls and the reverse pec deck reached the top of the range on both sets. Exact machine increments are unknown. Use 150 lb on the pec deck if it is the smallest step. If a step prevents the minimum reps at the listed RIR, use a smaller step if available or keep the prior weight. Match the weaker arm on preacher curls. [November 11](lifting-log.md#2026-11-11--hybrid-v11-w3-wednesday-deltsarms-a) at 90 lb left only 1 RIR for eight. Reduce or stop curls if elbow symptoms recur. Laterals need all four sets at 20 twice. Only the first set reached 20.

Omit the four WE5 calf sets under the [run spacing rule](../program/schedule.md#constraints-that-affect-selection). Keep Sunday’s regular calf work and the separate 380 lb WE5 reference. No makeup sets.

**After lifting, cycle for 30 easy minutes at RPE 3** (2–4 acceptable). Seat +4, handle +3, height 11. The [December 8 ride](cardio-log.md#2026-12-08--hybrid-v11-w7-tuesday-bike-moved-from-wednesday) of 25 minutes left the following intervals and Upper B manageable. [December 15](cardio-log.md#2026-12-15--hybrid-v11-w8-tuesday-rowing-in-place-of-bike) was rowing. Try the planned five-minute [cycling increase](../program/endurance.md#cycling) and review the following run and lift before advancing.

**Wednesday preview · `hybrid-2026-10-26-wed-intervals-559`.** Run 10 minutes easy, **3 × 4 minutes at 6:35/mi** with 3 minutes easy jogging or walking between reps only, then 10 minutes easy. Total 38 minutes plus up to 5 optional warmup minutes. [Watch alerts](../runs/2026-12-23.workout) cover 6:30–6:40/mi on work reps only. Keep final RPE ≤8. Shorten or stop if Achilles symptoms worsen, pain changes your stride or unusual fatigue returns.

This replaces the [December 22 preview](#2026-12-21--log-w9-upper-a-and-preview-tuesday). [December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) remains the first qualifying session at 6:35/mi. All three corrected paces met target at RPE 8/8/8. [Keep pace and minutes](../program/run-progression.md#choose-the-next-normal-prescription) after seven days. The swap preserves that result. W9 still projects 9.14 miles, up to 10.36 of 15 including Saturday’s conditional reduced return. No new actuals or mileage logged.

## 2026-12-22 — log delts arms and bike and preview Wednesday

560. [Tuesday’s lift](lifting-log.md#2026-12-22--hybrid-v11-w9-tuesday-deltsarms-a-moved-from-wednesday) completed eight of the ten sets in [#559](#2026-12-22--swap-tuesday-and-wednesday). Compare with [December 15](lifting-log.md#2026-12-15--hybrid-v11-w8-tuesday-deltsarms-a-moved-from-wednesday) under [ordinary progression](../program/lift-progression.md#ordinary-progression).

| Exercise | December 15 | December 22 | Next normal delts/arms A |
|---|---|---|---|
| DB lateral raise | 35 lb × 20/17/15/15 | 35 lb × 20/17/16/15 | Hold 35 lb. Set three gained a rep at 2 RIR versus 3. Increasing requires four sets of 20 twice. |
| Unilateral machine preacher curl | 75 lb × 12/12 at 3 RIR | 75 lb × 10/10 at 5 RIR | The athlete deferred the earned increase. Use the smallest step above 75 lb at ≥3 RIR per arm. The higher reserve changes the comparison. |
| Reverse pec deck | 145 lb × 20/20 at 3/2 RIR | Both sets skipped, no machine | Keep the earned step above 145 lb for the next eligible session with the machine. |
| Rope cable hammer curl | 57.5 lb × 15/15 at 3 RIR | 62.5 lb × 10/10 at 3 RIR | Both sets met the minimum after a 5 lb increase. Keep 62.5 lb and build to 15/15. |

Keep the [December 15 increases](#2026-12-15--log-delts-arms-and-rowing-and-preview-wednesday) for WE2 and WE3 available once each. [Week 10 reduced lifting](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) takes precedence. Thursday preacher curls and Friday rear delts keep their separate records. WE5 calves were omitted as planned. No makeup sets.

[Zone 2 cycling](cardio-log.md#2026-12-22--hybrid-v11-w9-tuesday-bike-moved-from-wednesday) lasted 10 of 30 minutes. Retain the previous [25-minute ride](cardio-log.md#2026-12-08--hybrid-v11-w7-tuesday-bike-moved-from-wednesday) as the normal reference. The [W10 bike ceiling](../program/endurance.md#calendar-ceilings) is 15 minutes. W9 totals are 26 lifting sets and 10 cycling minutes.

**[Wednesday, December 23 preview](cardio-log.md#2026-12-23--preview-w9-wednesday-intervals-moved-from-tuesday)** · Assume [normal recovery](../program/readiness.md). [December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) was the first qualifying run at 6:35/mi. The corrected reps met the target at RPE 8/8/8. The final rep reached the cap, so [repeat the pace and work duration](../program/run-progression.md#choose-the-next-normal-prescription). Another qualifying run can earn 6:30/mi for the next eligible normal session.

Keep `hybrid-2026-10-26-wed-intervals-559` and its [Watch file](../runs/2026-12-23.workout). Warm up for 10 minutes, run **3 × 4 minutes at 6:35/mi** with two 3-minute easy jog or walk recoveries, then cool down for 10 minutes. Final RPE ≤8. Total 38 minutes plus up to 5 optional warmup minutes. W9 still projects 9.14 miles, up to 10.36 of 15 including Saturday’s conditional reduced return. Upper B stays on Thursday.

## 2026-12-23 — move Upper B and combine runs

561. This week only, move [Upper B](../program/thursday.md) to **Wednesday, December 23** and combine the two scheduled runs on **Thursday, December 24**. Friday stays delts/arms B plus bike, Saturday is rest and Sunday stays legs. The [December 22 lift and bike](#2026-12-22--log-delts-arms-and-bike-and-preview-wednesday) stand. The unperformed December 23 run from [#559](#2026-12-22--swap-tuesday-and-wednesday) is superseded. Keep its export for history. No added work for prior missed runs.

**Wednesday · `hybrid-2026-10-26-wed-upper-b-561` · 20 working sets.** [Assume normal recovery](../program/readiness.md). [Tuesday](lifting-log.md#2026-12-22--hybrid-v11-w9-tuesday-deltsarms-a-moved-from-wednesday) had no direct triceps. Today has no direct leg or calf work before Thursday’s run. Keep the independent [Upper B progression](../program/lift-progression.md#ordinary-progression) from [December 17](lifting-log.md#2026-12-17--hybrid-v11-w8-thursday-upper-b).

| Exercise | Load | Sets × reps | RIR | Rest | December 17 and decision |
|---|---|---|---|---|---|
| Incline barbell bench | 145 lb | 3 × 6–8 | 2–3 | 3 min | 6/6/6 at 3/2/2. Build to 8/8/8 before adding 5 lb |
| Unilateral machine preacher curl | Smallest step above 75 lb | 2 × 8–12 per arm | ≥3 | 2 min | 12/12 at 3/3 earned this increase |
| DB lateral raise | 35 lb | 4 × 12–20 | 1–2 then 0–1 on set four | 2 min | 15/15/14/14 at 2/2/2/1. Need four sets of 20 twice. Aim for 1 RIR on the last set after Tuesday’s four sets |
| Pull-up | BW + 10 lb | 2 × 6–12 | 2 | 2–3 min | 12/10 at 2/2. Build to 12/12 |
| Cable pushdown | 30 lb | 3 × 10–15 | ≥3 | 2 min | 15/15/15 at 3. Keep the [tendon rebuild hold](../program/lift-progression.md#pushdown-rebuild-from-november-27) |
| Seated cable row | 140 lb | 2 × 8–12 | 2 | 2–3 min | 10/8 at 2/2. Build to 12/12 |
| Decline crunch | BW | 2 × 10–15 | ≥3 | 2 min | 15/15 at 3/3. Keep the bodyweight restriction |
| Straight-arm cable pulldown | 50 lb | 2 × 10–15 | 1–2 | 2 min | 13/13 at 2/1. Build to 15/15 |

Apply the [Upper B preacher increase](#2026-12-17--log-upper-b-and-preview-friday) once. Tuesday’s 75 lb × 10/10 at 5 RIR and deferred increase stay with delts/arms A. Match the weaker arm. If the smallest step prevents eight reps with ≥3 RIR, stay at 75 lb. Reduce or omit aggravating work for elbow symptoms. The actual increment remains unknown.

**Thursday preview · `hybrid-2026-10-26-thu-combined-intervals-561` · [one Watch workout](../runs/2026-12-24.workout).** The full version doubles the 12 work minutes in recent sessions. Use the following effort check for this combination only.

1. Run 10 minutes easy, with up to 5 extra warmup minutes if needed.
2. Run **3 × 4 minutes at 6:35/mi**, with 3 minutes easy jogging or walking between reps. Keep final RPE ≤8. The Watch guides 6:30–6:40/mi.
3. Continue **only** after all three reps with final RPE ≤7, no extra rest, normal legs and comfortable Achilles. Otherwise skip directly to a 10-minute cooldown for **38 minutes** total. The Watch cannot make that decision.
4. If continuing, take 3 minutes easy, then **2 × 6 minutes at 7:10/mi or slower**, with 2 minutes easy between. Keep RPE ≤7 even if that means going slower than the 7:10–7:20/mi alert. Cool down for 10 minutes, **55 minutes** total before any optional warmup. Shorten or stop for worsening tendon symptoms, altered gait or unusual fatigue.

[December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) was the first qualifying 3 × 4 at 6:35/mi with RPE 8/8/8. Keep that result. [Assess the first block](../program/run-progression.md#classification) only after logging, with full work, comparable conditions, prescribed rests and acceptable recovery after the whole session. The second block earns no pace credit.

Thursday is 18 days after [December 6](cardio-log.md#2026-12-06--hybrid-v11-w6-sunday-return-run), the last longer session. The [return rule](../program/run-return.md#missed-work-illness-and-return) reduces the [last normal 3 × 6](cardio-log.md#2026-11-21--hybrid-v11-w4-saturday-longer-intervals) to 2 × 6. Review full controlled completion and reported next-day recovery, including legs and Achilles, before restoring any longer work. A skipped second block leaves that review open. Saturday stays free either way.

Count one distance. The 55-minute session projects **7.14 miles**, up to **7.76** with five additional warmup minutes, easy running at 8:30/mi, faster reps at 6:30/mi and longer reps at 7:10/mi. This fits the [15-mile ceiling](../program/endurance.md#running-mileage-ceiling). No new completion or mileage recorded.

## 2026-12-23 — rain swap for Thursday and Friday

562. At the athlete’s request, swap Thursday and Friday for rain this week only. Keep [Wednesday’s Upper B](#2026-12-23--move-upper-b-and-combine-runs) and its 20-set logging form unchanged. The unperformed Thursday run is superseded. Saturday remains rest whichever run blocks are completed, and Sunday stays legs. No new workout, mileage or readiness report has been logged.

**Thursday, December 24 preview · `hybrid-2026-10-26-thu-delts-arms-b-562`.** Move [delts/arms B and its bike](../program/saturday.md) together. Assuming [normal recovery](../program/readiness.md), keep the [December 18 recommendations](#2026-12-18--log-friday-and-preview-saturday). Review Wednesday’s report before training. Rest 2 minutes between sets.

| Exercise | Load | Sets × reps | RIR | [December 18 result](lifting-log.md#2026-12-18--hybrid-v11-w8-friday-deltsarms-b) and decision |
|---|---|---|---|---|
| DB lateral raise | 35 lb | 4 × 12–20 | 1–2, final 0–1 | 16/16/16/18. Build to four sets of 20 twice |
| Incline DB curl | 30 lb | 2 × 8–12 | 1–2, final 0–1 | 10/11. Build to 12/12 |
| Cable pushdown | 30 lb | 3 × 10–15 | ≥3 | 15/15/15. Keep the [30 lb hold](../program/lift-progression.md#pushdown-rebuild-from-november-27) |
| Reverse pec deck | 145 lb | 2 × 12–20 | 1–2 | Unavailable. Keep 145 lb if available after [December 11](lifting-log.md#2026-12-11--hybrid-v11-w7-friday-deltsarms-b) at 150 then 145 |
| Cable reverse curl | 27.5 then 35 lb | 2 × 15 | ≥4 | 15/15 at 6/4 RIR. Repeat the same two loads |
| Cable wrist curl | 35 lb | 2 × 15 | ≥4 | 15/15 at 4/4 RIR. Repeat if comfortable |

Aim for 1 RIR on the last lateral raise and incline curl sets after consecutive upper-body days. Reduce or omit work if elbow symptoms recur. Keep both forearm exercises conditional on comfort. No leg or calf work before the run.

**Bike after lifting** for 25 easy minutes at RPE 3 (2–4 acceptable). Seat +4, handle +3, height 11. The [December 11 ride](cardio-log.md#2026-12-11--hybrid-v11-w7-friday-bike) established 25 minutes. The [December 18 trial](cardio-log.md#2026-12-18--hybrid-v11-w8-friday-bike-skipped) was skipped, so keep the established duration before the combined run.

**Friday, December 25 preview · `hybrid-2026-10-26-fri-combined-intervals-562`.** Use the [Friday Watch workout](../runs/2026-12-25.workout). The first block comes nine days after [December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday). The 19-day gap since [December 6](cardio-log.md#2026-12-06--hybrid-v11-w6-sunday-return-run) still calls for a [reduced return](../program/run-return.md#missed-work-illness-and-return). Keep both blocks and the effort check from [#561](#2026-12-23--move-upper-b-and-combine-runs).

1. Warm up 10 minutes easy, then 3 × 4 minutes at 6:35/mi with 3 minutes easy between reps. Final RPE ≤8.
2. Continue only with all three reps completed, final RPE ≤7, no extra rest, normal legs and a comfortable Achilles. Otherwise go straight to the 10-minute cooldown for 38 minutes total. The Watch follows the full sequence unless manually adjusted.
3. If continuing, take 3 minutes easy, run 2 × 6 minutes at 7:10/mi or slower and RPE ≤7 with 2 minutes easy between, then cool down 10 minutes for 55 minutes total. Both totals allow up to 5 additional warmup minutes. Shorten or stop if symptoms worsen, gait changes or unusual fatigue develops.

Count mileage once. The full session still projects 7.14 miles, up to 7.76 of 15. Keep the December 16 result for review after the run. The longer block earns no pace credit and still requires controlled completion and reported next-day recovery before any restoration.

## 2026-12-23 — log Upper B and preview Thursday

563. [Wednesday’s Upper B](lifting-log.md#2026-12-23--hybrid-v11-w9-wednesday-upper-b-moved-from-thursday) completed all 20 sets under [#561](#2026-12-23--move-upper-b-and-combine-runs). W9 now has 46 lifting sets across three sessions and 10 minutes of cycling. Apply [ordinary progression](../program/lift-progression.md#ordinary-progression) against [December 17](lifting-log.md#2026-12-17--hybrid-v11-w8-thursday-upper-b).

- Incline bench at 145 lb rose from 6/6/6 to 8/8/6 at 3/3/2 RIR. Keep 145 until all three sets reach eight at the required reserve. The next [5 lb step](../program/lift-progression.md#incline-slots) would be 150 lb.
- Upper B preacher curls used 75 lb × 10/11 at 3 RIR. The prior increase was prescribed, but the higher setting remains untested. Keep 75 lb and build to 12/12. The [delts/arms A deferral](#2026-12-22--log-delts-arms-and-bike-and-preview-wednesday) remains separate.
- Lateral raises at 35 lb rose from 58 to 66 reps with final RIR 1 then 0. Hold until all four sets reach 20 twice. Pull-ups repeated BW + 10 lb × 12/10 at 2 RIR. Hold until 12/12.
- Pushdowns reached 30 lb × 15/15/15 and crunches BW × 15/15, all at 3 RIR. Keep the [30 lb hold](../program/lift-progression.md#pushdown-rebuild-from-november-27) and two-set bodyweight limit. No new local symptom response was reported.
- Seated cable rows moved from 140 lb × 10/8 to 145 lb × 8/8 at 2 RIR. Both sets met the rep floor. Use 145 lb as the new reference and build toward 12/12.
- Straight-arm pulldowns rose from 50 lb × 13/13 at 2/1 RIR to 15/15 at 3/2 RIR. Both sets qualified for the smallest available increase above 50 lb at the next eligible normal Upper B. [W10 reduced lifting](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) takes precedence.

**Thursday, December 24 preview** · Keep the [rain swap and full prescription #562](#2026-12-23--rain-swap-for-thursday-and-friday), `hybrid-2026-10-26-thu-delts-arms-b-562`. [Assume ordinary recovery](../program/readiness.md). Use [December 18 delts/arms B results](lifting-log.md#2026-12-18--hybrid-v11-w8-friday-deltsarms-b) for these independent slots. Rest 2 minutes between all 15 sets.

| Exercise | Load | Sets × reps | RIR |
|---|---|---|---|
| DB lateral raise | 35 lb | 4 × 12–20 | 1–2, aim for 1 on the last set |
| Incline DB curl | 30 lb | 2 × 8–12 | 1–2, aim for 1 on the last set |
| Cable pushdown | 30 lb | 3 × 10–15 | ≥3 |
| Reverse pec deck | 145 lb if available | 2 × 12–20 | 1–2 |
| Cable reverse curl | 27.5 lb then 35 lb | 2 × 15 | ≥4 |
| Cable wrist curl | 35 lb | 2 × 15 | ≥4 |

Do forearm work only if elbows are comfortable. After lifting, ride 25 easy minutes at RPE 3 (2–4 acceptable), seat +4, handle +3, height 11. The [December 11 bike](cardio-log.md#2026-12-11--hybrid-v11-w7-friday-bike) remains the last full ride for this slot. Keep [Friday’s combined run](../runs/2026-12-25.workout) and its conditional second block unchanged. Saturday stays rest and Sunday stays legs. No future session or mileage logged.

## 2026-12-24 — rest Thursday and move delts and arms to Saturday

564. The [recovery request](injury-log.md#2026-12-24--recovery-day-after-upper-b) refers to the Thursday lift in [#563](#2026-12-23--log-upper-b-and-preview-thursday). After 18 + 8 + 20 = 46 sets on consecutive days through [Wednesday](lifting-log.md#2026-12-23--hybrid-v11-w9-wednesday-upper-b-moved-from-thursday), take Thursday off. The [readiness rule](../program/readiness.md#ordinary-recovery) overrides assumed readiness for this session. No [global fatigue](../program/adjustments.md#global-fatigue) trigger is established.

- **Thursday, Dec 24** — Rest. Move the unperformed lift and bike together under the [schedule rules](../program/schedule.md#constraints-that-affect-selection). No missed sets, additional exposure or change to progression.
- **Friday, Dec 25** — Keep the [#562 combined run](#2026-12-23--rain-swap-for-thursday-and-friday) and [Watch file](../runs/2026-12-25.workout) only if recovered, with normal legs and a comfortable Achilles. If still fatigued, rest. After 10 easy minutes, run 3 × 4 minutes at 6:35/mi with 3 minutes easy between and final RPE ≤8. Go directly to the 10-minute cooldown unless all three reps are complete, the third is RPE ≤7, no extra rest was needed, legs feel normal and Achilles is comfortable. If continuing, take 3 minutes easy, run 2 × 6 minutes at 7:10/mi or slower at RPE ≤7 with 2 minutes easy between, then cool down 10 minutes. The [19-day return](../program/run-return.md#missed-work-illness-and-return) still requires reported next-day recovery before restoration. No Saturday run.
- **Saturday, Dec 26** — If recovered, use `hybrid-2026-10-26-sat-delts-arms-b-564` with the [same 15 sets, loads, effort limits and rests](#2026-12-23--log-upper-b-and-preview-thursday). Hold pushdowns at 30 lb, keep forearm work conditional on elbow comfort and check leg and Achilles response before the 25-minute easy bike at RPE 3. Seat +4, handle +3, height 11.
- **Sunday, Dec 27** — Legs, bodyweight abs and calves as scheduled. The recurring schedule remains unchanged.

## 2026-12-25 — indoor treadmill intervals

565. At the athlete’s request, use `hybrid-2026-10-26-fri-treadmill-565` today. This replaces the unperformed [outdoor preview](#2026-12-23--rain-swap-for-thursday-and-friday). Preserve [Thursday’s recovery check](#2026-12-24--rest-thursday-and-move-delts-and-arms-to-saturday). Run only if recovered, with normal legs and comfortable Achilles. Otherwise rest. No new recovery or symptom report. Saturday stays delts/arms B plus bike, Sunday stays legs.

Use manual mode and the [program’s fixed 1% grade](../program/endurance.md). Assume 0.1 mph controls. The following times use a 10-minute warmup. Shift subsequent times by any extra warmup, up to 5 minutes.

| Elapsed | Segment | mph |
|---|---|---:|
| 00:00–10:00 | Warmup | 6.5 |
| 10:00–14:00 | Rep 1 | 9.1 |
| 14:00–17:00 | Recovery | 5.0 |
| 17:00–21:00 | Rep 2 | 9.1 |
| 21:00–24:00 | Recovery | 5.0 |
| 24:00–28:00 | Rep 3 | 9.1 |

Keep these reps at RPE ≤8. Continue only if rep 3 was RPE ≤7, all three reps were completed without extra rest, legs feel normal and Achilles is comfortable. Otherwise cool down at 5.0 mph from 28:00 to 38:00 and finish.

| Elapsed if continuing | Segment | mph |
|---|---|---:|
| 28:00–31:00 | Transition | 5.0 |
| 31:00–37:00 | Long rep 1 | 8.3 |
| 37:00–39:00 | Recovery | 5.0 |
| 39:00–45:00 | Long rep 2 | 8.3 |
| 45:00–55:00 | Cooldown | 5.0 |

- [December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) was one qualifying 3 × 4 at 6:35/mi at RPE 8/8/8. Keep 395 s/mi as the target. The nearest setting is 9.1 mph (395.60 s/mi). Check actual speeds, incline, rests, effort and recovery for [comparability](../program/run-progression.md#classification). Uncertain measurements or materially different conditions earn no progression.
- The [19-day gap](../program/run-return.md#missed-work-illness-and-return) since [December 6](cardio-log.md#2026-12-06--hybrid-v11-w6-sunday-return-run) keeps the longer block at a reduced 2 × 6. Use at most 8.3 mph (433.73 s/mi). At 8.4 mph the pace exceeds the 7:10/mi limit. Slow as needed to stay at RPE ≤7. Retain the separate next-day recovery, legs and Achilles check before restoration.
- Estimated [weekly mileage](../program/endurance.md#running-mileage-ceiling) at fixed speeds is 4.24 mi or 6.31 mi, up to 4.78 mi or 6.855 mi with five extra warmup minutes. Both fit 15 miles. Count only the confirmed distance once after logging. No outdoor download for treadmill work.

## 2026-12-25 — log treadmill intervals and preview Saturday

566. [Friday’s treadmill run](cardio-log.md#2026-12-25--hybrid-v11-w9-friday-treadmill-intervals) completed the [short option](#2026-12-25--indoor-treadmill-intervals) with 12 work minutes. The athlete clarified that no six-minute reps were done. The third short rep at RPE 8 met the short cap and correctly ended the work. Keep the approximate 5 mi report pending for exact shoe mileage. Apply the [ordinary recovery default](../program/readiness.md#ordinary-recovery) for planning without inferring observed recovery or symptom clearance.

- **Short intervals** — At 1% grade, the confirmed 9.1 mph belt setting implies 395.60 s/mi, within the 400 s/mi [cutoff](../program/run-progression.md#classification). Accept the same work and rests with final RPE 8 as comparable for this target. No faster measured pace credit. Together with [December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday), this is the second qualifying 3 × 4 at 6:35/mi. The [two-hit rule](../program/run-progression.md#choose-the-next-normal-prescription) supports 6:30/mi at the next eligible normal session, holding work at 12 minutes. [W10 pauses progression](../program/run-credit.md#assessment-counters-and-carried-award). Keep 6:35/mi for 2 × 4 if recovered, with no separate carried award. Review resets and block eligibility before using the pair.
- **Longer intervals** — No attempt, miss, progression or makeup. The [December 6 return](cardio-log.md#2026-12-06--hybrid-v11-w6-sunday-return-run) is still the latest longer session. January 2 would be a 27-day [gap](../program/run-return.md#missed-work-illness-and-return). The active return rules out a W10 5K. Review [Option B](../program/assessments.md#options) if recovered, otherwise C. The reduced 2 × 6 and next-day recovery check remain outstanding.

**Saturday, December 26 preview** · `hybrid-2026-10-26-sat-delts-arms-b-564`. Keep the [recovery swap](#2026-12-24--rest-thursday-and-move-delts-and-arms-to-saturday) and [December 18 loading decisions](#2026-12-23--rain-swap-for-thursday-and-friday). All 15 sets use 2 minutes of rest.

| Exercise | Load | Sets × reps | RIR |
|---|---|---|---|
| DB lateral raise | 35 lb | 4 × 12–20 | 1–2, aim for 1 on the last |
| Incline DB curl | 30 lb | 2 × 8–12 | 1–2, aim for 1 on the last |
| Cable pushdown | 30 lb | 3 × 10–15 | ≥3 |
| Reverse pec deck | 145 lb if available | 2 × 12–20 | 1–2 |
| Cable reverse curl | 27.5 then 35 lb | 2 × 15 | ≥4 |
| Cable wrist curl | 35 lb | 2 × 15 | ≥4 |

Keep both forearm exercises conditional on elbow comfort. If legs and Achilles are comfortable, ride 25 easy minutes after lifting at RPE 3 (2–4 acceptable), matching the [last full ride](cardio-log.md#2026-12-11--hybrid-v11-w7-friday-bike). Seat +4, handle +3, height 11. Sunday stays legs.

## 2026-12-26 — log delts and arms and preview Sunday

567. [Saturday’s delts/arms B](lifting-log.md#2026-12-26--hybrid-v11-w9-saturday-deltsarms-b-moved-from-thursday) completed 13 of 15 sets and the [25-minute Zone 2 ride](cardio-log.md#2026-12-26--hybrid-v11-w9-saturday-bike-moved-from-thursday). This closes the [one-week change](#2026-12-24--rest-thursday-and-move-delts-and-arms-to-saturday). W9 so far has 59 working sets, 35 minutes of cycling and 12 minutes of running work.

Apply [ordinary progression](../program/lift-progression.md#ordinary-progression) against [December 18](lifting-log.md#2026-12-18--hybrid-v11-w8-friday-deltsarms-b).

- Lateral raises at 35 lb went from 66 to 65 total reps. Keep 35 until four sets of 20 qualify twice. Incline DB curls at 30 lb improved from 10/11 to 12/12 at 2/0 RIR. Use the smallest increase for this slot at the next eligible normal session after [W10 reduced lifting](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c).
- Three 15-rep pushdown sets at 3 RIR retain the [30 lb hold](injury-log.md#2026-11-30--pushdown-hold-at-30-lb). The pec deck skip leaves [December 11](lifting-log.md#2026-12-11--hybrid-v11-w7-friday-deltsarms-b) as the last performed result.
- Both reverse curl sets used 35 lb and both wrist curl sets used 40 lb for 15 at 4 RIR. Keep these references for normal work if comfortable. Further increases need two qualifying exposures at the rep ceiling. Omit forearm work in W10. Keep 25 minutes as the normal bike reference, check subsequent tolerance and apply the [15-minute W10 ceiling](../program/endurance.md#calendar-ceilings).
- [Pause routine Achilles tracking](injury-log.md#2026-12-26--pause-routine-achilles-tracking) as requested. Keep the run-gap return and calf performance review separate.

**Sunday, December 27 preview** · `hybrid-2026-10-26-sun-legs-567`. Resume the [standing schedule](../program/schedule.md) with [normal recovery assumed](../program/readiness.md). Use the [December 19 results](lifting-log.md#2026-12-19--hybrid-v11-w8-saturday-legs-bodyweight-abs--calves-moved-from-sunday) for [Sunday’s Stage D workout](../program/sunday.md). Rest 2 minutes between sets, 2–3 minutes on hack squats.

| Exercise | Load | Sets × reps | RIR | Decision |
|---|---|---|---|---|
| Decline crunch | BW | 2 × 10–15 | ≥3 | Keep the unweighted limit after 15/15 at 5 RIR |
| Leg-press calf raise | 380 lb | 4 × 10–15 | 1–2 | First sets fell 12 → 12 → 10 at 2 RIR over three sessions. Hold while setup, range and rest comparability remain unclear |
| Hack squat | 140 lb | 3 × 6–10 | 2 | 135 × 10/10/10 at 2 RIR earned the smaller of the reported 140/145 options |
| Seated leg curl | 115 lb | 3 × 8–12 | 2 | Build 12/12/10 to three sets of 12 |
| Leg extension | 145 lb | 3 × 10–15 | 1–2 | Build from 12/14/12 to three sets of 15 |
| 45-degree back extension | 44 lb starting | 2 × 8–12 | 2 | One set of 12 at 44 with 4 RIR supports trying it for both sets |

Use 145 lb for hack squats only if 140 is unavailable and six reps at 2 RIR are feasible. Return to 135 if the smallest step prevents the rep floor. All 17 sets are prospective.

## 2026-12-27 — log legs, switch to seated calves and preview W10

568. Record [Sunday’s 17 sets](lifting-log.md#2026-12-27--hybrid-v11-w9-sunday-legs-bodyweight-abs--calves) against #567. Close [W9](weekly-summary.md#2026-12-27--w9-outcomes) with 76 of 80 sets. Apply [ordinary progression](../program/lift-progression.md#ordinary-progression) with [ordinary recovery assumed](../program/readiness.md).

- The athlete performed seated calf raises today and requests them for every calf slot. Replace leg-press raises in [L2](../program/sunday.md) and [WE5](../program/wednesday.md) now. Keep the set, rep, rest and effort rules. Retain the old records separately, including the unresolved leg-press comparison from December 19. Start fresh comparisons in each slot.
- L2 went 395 × 10 then 385 × 12/10/11 at 1 RIR. Equipment changed and load dropped. Use 385 lb as a reference on this machine, with no increase or plateau credit. WE5 has no seated exposure yet. Calibrate it separately. Both slots get 2 × 10–15 at about 4 RIR with 2 min rest in W10.
- Hack squats at 145 × 7/6/7 and leg extensions at 150 × 14/14/14 met the rep floors at 5 lb above plan. Build toward three sets of 10 and 15 respectively at those loads in normal work. Seated leg curls at 115 × 12/12/12 and back extensions at 44 × 12/12 reached their ceilings with reserve. Each earned the smallest available increase for eligible normal work. Keep crunches unweighted.

**Monday, December 28 · W10 Upper A deload preview** · `hybrid-2026-10-26-mon-upper-a-reduced-568`. Apply the [W10 reduction](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) once to the effective Stage D dose. Monday, Wednesday, Thursday, Friday and Sunday go from 18/14/20/15/17 to 9/7/10/5/7 sets, 84 to 38 total. Keep about 4 RIR, reducing load if needed. Omit heavy singles, near-failure sets and forearms. Preserve normal progression separately. Use the [December 14 regular top set](lifting-log.md#2026-12-14--hybrid-v11-w8-monday-upper-a) and [December 21 Upper A](lifting-log.md#2026-12-21--hybrid-v11-w9-monday-upper-a-single) for [Monday](../program/monday.md).

| Slot | Exercise | Load | Sets × reps | Rest | Basis |
|---|---|---|---|---|---|
| M1a | Incline bench, top | 150 lb | 1 × 5 | 3–4 min | 155 × 6 at 2 RIR earned 160 for normal work. The 175 single was separate |
| M1b | Incline bench, back-off | 140 lb | 1 × 6 | 3–4 min | From 145 × 6/6. Use 6.7% below today’s top set in 5 lb steps |
| M2 | Incline DB curl | 30 lb | 1 × 10 | 2 min | 12/12 earned an increase for normal work |
| M3 | DB lateral raise | 35 lb | 2 × 13 | 2 min | From four sets of 15 at 2/2/2/1 RIR |
| M4 | Cable pushdown | 30 lb | 1 × 14 | 2 min | Hold at 30 after 15/15/15 at 3 RIR |
| M5 | Lat pulldown | 160 lb | 1 × 10 | 2–3 min | From 12/9 at 2 RIR |
| M6 | Decline crunch | BW | 1 × 14 | 2 min | From 15/15 at 3 RIR. Ab loading review stays open |
| M7 | Chest-supported row | 90 lb | 1 × 8 | 2–3 min | From 10/10 at 2 RIR |

Use [Option B](../program/assessments.md#options) if recovered. January 2 is 27 days after the last longer run on December 6, so the return rule excludes the 5K and Wednesday retains calves. Preview Tuesday 2 × 4 at 6:35/mi and Saturday 2 × 6 no faster than 7:10/mi, 20 work minutes and about 8.18 miles (upper estimate 9.38). Each post-lift bike is capped at 15 minutes. Use C if recovery is inadequate. Recheck before each run. [W10 pauses run advancement](../program/run-credit.md). Review before prescribing beyond January 3.

## 2026-12-28 — log Upper A deload and preview Tuesday intervals

569. [Monday Upper A](lifting-log.md#2026-12-28--hybrid-v11-w10-monday-upper-a-deload) matched all nine sets of [#568](#2026-12-27--log-legs-switch-to-seated-calves-and-preview-w10) at 4 RIR. Activate the [scheduled reduction](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) once, from 84 to 38 weekly sets. Monday used 9 of the normal 18. The [reduced sets](../program/lift-progression.md#ordinary-progression) neither earn nor use ordinary progression. Keep the 160 lb regular incline top set and next dumbbell curl increase for eligible normal work. Maintain 30 lb pushdowns and bodyweight crunches.

[Tuesday, December 29 preview](cardio-log.md#2026-12-28--preview-w10-tuesday-intervals) · `hybrid-2026-10-26-tue-intervals-569` · [normal recovery assumed](../program/readiness.md). Use [W10 Option B](../program/assessments.md#options). Run 10 minutes easy, 2 × 4 minutes at 6:35/mi with one 3-minute easy recovery, then 10 minutes easy. Total 31 minutes before optional extra warmup. Keep final RPE ≤8. Option C omits hard running if recovery worsens.

- [December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) and [December 25](cardio-log.md#2026-12-25--hybrid-v11-w9-friday-treadmill-intervals) both met the regular 3 × 4 target with final RPE 8. [Pause progression](../program/run-credit.md#assessment-counters-and-carried-award) at two hits. Reassess 6:30/mi for the next eligible normal 3 × 4. Keep the evidence unused and create no separate carried award.
- Saturday falls 27 days after the [December 6 longer run](cardio-log.md#2026-12-06--hybrid-v11-w6-sunday-return-run). The [return rule](../program/run-return.md#missed-work-illness-and-return) rules out a 5K. Keep Wednesday calves. Review Saturday’s 2 × 6 at 7:10/mi or slower separately. The [weekly mileage check](../program/endurance.md#running-mileage-ceiling) gives 8.18 miles estimated and 9.38 upper including optional warmup time, below 15 miles.

## 2026-12-29 — swap Tuesday and Wednesday

570. By request, swap [delts/arms A and bike](../program/wednesday.md) with the [short run](#2026-12-28--log-upper-a-deload-and-preview-tuesday-intervals) this week only. [Assume ordinary recovery](../program/readiness.md) after [Monday’s nine sets at 4 RIR](lifting-log.md#2026-12-28--hybrid-v11-w10-monday-upper-a-deload). Upper B stays on Thursday. Neither moved session has been logged.

**Tuesday, December 29 · `hybrid-2026-10-26-tue-delts-arms-a-570`**. Five [deload sets](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) at about 4 RIR, resting 2 minutes between sets. Adjust down if needed. Use [December 22](lifting-log.md#2026-12-22--hybrid-v11-w9-tuesday-deltsarms-a-moved-from-wednesday) and [December 15](lifting-log.md#2026-12-15--hybrid-v11-w8-tuesday-deltsarms-a-moved-from-wednesday) results. Keep normal loads and earned increases separate from [reduced work](../program/lift-progression.md#ordinary-progression).

| Exercise | Load | Reps | Basis |
|---|---|---|---|
| DB lateral raise | 35 lb | 19 / 16 | First two sets were 20/17 at 3 RIR. Take one rep off each |
| Unilateral machine preacher curl | 75 lb | 11 per arm | 10/10 at 5 RIR. Match the weaker arm and defer the earned increase |
| Reverse pec deck | 145 lb | 19 | Unavailable December 22. December 15 gave 20/20 at 3/2 RIR. Save the increase for normal work |
| Rope cable hammer curl | 57.5 lb | 14 | 62.5 × 10 at 3 RIR was at the rep floor. December 15 gave 57.5 × 15 at 3 RIR |

[Run spacing](../program/schedule.md#constraints-that-affect-selection) removes the two WE5 seated calf sets before Wednesday’s intervals. W10 goes from 38 to 36 planned lifting sets. Keep two seated calf sets on Sunday. No makeup sets. WE5 remains uncalibrated.

After lifting, [cycle for 15 easy minutes](../program/endurance.md#cycling) at RPE 3 (2–4 acceptable). Seat +4, handle +3, height 11. The [December 22 ride](cardio-log.md#2026-12-22--hybrid-v11-w9-tuesday-bike-moved-from-wednesday) was 10 minutes in Zone 2. W10 caps this ride at 15 minutes.

**[Wednesday, December 30 preview](cardio-log.md#2026-12-29--move-w10-short-intervals-to-wednesday) · `hybrid-2026-10-26-wed-intervals-570`**. Keep [Option B](../program/assessments.md#options) five days after the [December 25 short run](cardio-log.md#2026-12-25--hybrid-v11-w9-friday-treadmill-intervals). Run 10 minutes easy, 2 × 4 minutes at 6:35/mi with 3 minutes easy between, then 10 minutes easy. Final RPE ≤8. Progression stays paused. Saturday’s conditional longer return stays in place. Projected weekly mileage stays at 8.18 miles, up to 9.38 of 15.

## 2026-12-29 — schedule winter cardio maintenance

571. The athlete chose [aerobic maintenance](../program/winter-cardio.md) from January 5 through March 31, 2027, accepting some loss of running pace. Finish W10 including the December 30 run and January 2 conditional return. Carry this cardio-only override across the block review. Lifting stays unchanged.

[December 9](cardio-log.md#2026-12-09--hybrid-v11-w7-wednesday-intervals-moved-from-tuesday), [December 16](cardio-log.md#2026-12-16--hybrid-v11-w8-wednesday-intervals-moved-from-tuesday) and [December 25](cardio-log.md#2026-12-25--hybrid-v11-w9-friday-treadmill-intervals) each supplied 12 hard minutes in a one-run week. Trial Tuesday 3 × 4 at 6:35/mi, RPE 7–8, with two 3-minute easy recoveries and 10 minutes easy at each end. Treadmill work starts at 9.1 mph and 1%. Cycle 20 minutes in Zone 2 at RPE 3 after Wednesday and Friday lifts. Saturday becomes full rest. Planned hard running drops from 30 to 12 minutes per normal week.

Pause ordinary progression. Preserve #566’s unused 6:30/mi evidence for reassessment. No new credit or Saturday misses. [Review](../program/winter-cardio.md#review) January 26, February 23, March 23 and March 31. Hold unless two comparable, recovered sessions in each activity show deterioration. Increase rides to 25 minutes first, then consider 4 × 4 only after two more weeks of continued decline. Retain [recovery and gap checks](../program/run-return.md) throughout and reassess before restarting longer intervals.

## 2026-12-29 — log delts arms and bike and preview Wednesday intervals

572. [Tuesday delts/arms A](lifting-log.md#2026-12-29--hybrid-v11-w10-tuesday-deltsarms-a-deload-moved-from-wednesday) and [15 easy minutes on the bike](cardio-log.md#2026-12-29--hybrid-v11-w10-tuesday-bike-moved-from-wednesday) matched [#570](#2026-12-29--swap-tuesday-and-wednesday). All five sets at 4 RIR. W10 now has 14 of 36 lifting sets completed. The planned calf omission requires no makeup.

[Reduced work](../program/lift-progression.md#ordinary-progression) earns no progression or plateau credit. Preserve the [December 15](lifting-log.md#2026-12-15--hybrid-v11-w8-tuesday-deltsarms-a-moved-from-wednesday) increases above 75 lb on preacher curls and 145 lb on the reverse pec deck for normal work. Keep the [December 22](lifting-log.md#2026-12-22--hybrid-v11-w9-tuesday-deltsarms-a-moved-from-wednesday) references of 35 lb for laterals and 62.5 lb for hammer curls. The bike met the [W10 ceiling](../program/endurance.md#cycling). Retain the normal 25-minute reference.

**Wednesday, December 30 preview** · [same run and Watch file](cardio-log.md#2026-12-29--move-w10-short-intervals-to-wednesday) · `hybrid-2026-10-26-wed-intervals-570`. With [normal recovery assumed](../program/readiness.md), keep [Option B](../program/assessments.md#options) five days after the [December 25 short run](cardio-log.md#2026-12-25--hybrid-v11-w9-friday-treadmill-intervals). Run 10 minutes easy, 2 × 4 minutes at 6:35/mi with a 3-minute easy jog or walk between, then 10 minutes easy. Total 31 minutes before any optional warmup. Final RPE ≤8. Hold the 6:30/mi candidate for reassessment. [Winter maintenance](../program/winter-cardio.md) starts January 5.

## 2026-12-30 — swap Wednesday and Thursday

573. The athlete wants to run Thursday. Swap the two pending sessions under the [dated schedule rule](../program/schedule.md). Keep [Tuesday’s five sets at 4 RIR](lifting-log.md#2026-12-29--hybrid-v11-w10-tuesday-deltsarms-a-deload-moved-from-wednesday), [15-minute ride](cardio-log.md#2026-12-29--hybrid-v11-w10-tuesday-bike-moved-from-wednesday) and planned calf omission under [#570](#2026-12-29--swap-tuesday-and-wednesday). With [ordinary recovery assumed](../program/readiness.md), Tuesday’s light work left a day between incline sessions. Today’s lift has no leg or calf work. Keep 14 of 36 W10 sets logged.

**Wednesday, December 30 · [Upper B](../program/thursday.md)** · `hybrid-2026-10-26-wed-upper-b-reduced-573`. The [W10 reduction](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) takes the 20 effective sets to 10 once. Aim for **4 RIR on every set**. Lower the load as needed, especially on preacher curls and laterals after Tuesday. Use [December 23](lifting-log.md#2026-12-23--hybrid-v11-w9-wednesday-upper-b-moved-from-thursday) for all eight Thursday slots.

| Slot | December 23 reps and RIR | December 30 target | Rest |
|---|---|---|---|
| T1 · Incline barbell bench | 145 lb × 8/8/6 at 3/3/2 | 145 lb · 2×7 | 3 min |
| T2 · Unilateral machine preacher curl | 75 lb × 10/11 at 3/3 | 75 lb · 1×9 per arm | 2 min |
| T3 · DB lateral raise | 35 lb × 15/16/18/17 at 2/2/2/0 | 35 lb · 2×13 | 2 min |
| T4 · Pull-up | BW + 10 lb × 12/10 at 2/2 | BW + 10 lb · 1×10 | 2–3 min |
| T5 · Cable pushdown | 30 lb × 15/15/15 at 3/3/3 | 30 lb · 1×14 | 2 min |
| T6 · Seated cable row | 145 lb × 8/8 at 2/2 | 140 lb · 1×8 | 2–3 min |
| T7 · Decline crunch — bodyweight | BW × 15/15 at 3/3 | BW · 1×14 | 2 min |
| T8 · Straight-arm cable pulldown | 50 lb × 15/15 at 3/2 | 50 lb · 1×14 | 2 min |

Trim reps for the extra reserve. Bench still needs 8/8/8 before adding 5 lb. Keep the 30 lb pushdown hold and bodyweight-only crunches. At 145 lb the row reached eight reps with two in reserve. [December 17](lifting-log.md#2026-12-17--hybrid-v11-w8-thursday-upper-b) supports 140 lb for eight at about 4 RIR after ten at 2 RIR. [Reduced sets](../program/lift-progression.md#ordinary-progression) earn no progression or plateau credit. Save T8’s earned increase above 50 lb for the next eligible normal exposure.

**Thursday, December 31 preview** · [short intervals and Watch export](cardio-log.md#2026-12-30--move-w10-short-intervals-to-thursday) · `hybrid-2026-10-26-thu-intervals-573`. Keep [Option B](../program/assessments.md#options) at 2 × 4 minutes at 6:35/mi, RPE ≤8. Friday’s light lift and easy bike separate the runs. Recheck recovery before [Saturday’s return](../program/run-return.md#missed-work-illness-and-return) after 27 days since the last longer intervals. Keep 2 × 6 at 7:10/mi or slower, RPE ≤7, only if recovered. Skip hard work if under-recovered. [Winter maintenance](../program/winter-cardio.md) still begins January 5.

## 2026-12-30 — log Upper B deload and preview Thursday intervals

574. [Wednesday Upper B](lifting-log.md#2026-12-30--hybrid-v11-w10-wednesday-upper-b-deload-moved-from-thursday) matched [#573](#2026-12-30--swap-wednesday-and-thursday) on all 10 sets at 4 RIR. W10 now has 24 of 36 lifting sets complete. This lift supports tolerance of [Tuesday’s 15-minute ride](cardio-log.md#2026-12-29--hybrid-v11-w10-tuesday-bike-moved-from-wednesday). The next run is still pending.

[Reduced work](../program/lift-progression.md#ordinary-progression) earns no progression or plateau credit. Keep the [December 23 normal references](lifting-log.md#2026-12-23--hybrid-v11-w9-wednesday-upper-b-moved-from-thursday). Incline at 145 lb still needs 8/8/8 at 2–3 RIR. The seated row drops to 140 lb for this deload only. Keep 145 lb for normal rows and the earned increase above 50 lb for the next eligible normal straight-arm pulldown session. The 30 lb pushdown hold and bodyweight ab limit remain active.

**Thursday, December 31 preview** · [unchanged prescription and Watch file](cardio-log.md#2026-12-30--move-w10-short-intervals-to-thursday) · `hybrid-2026-10-26-thu-intervals-573`. With [ordinary recovery assumed](../program/readiness.md), use [Option B](../program/assessments.md#options) six days after [December 25’s three reps](cardio-log.md#2026-12-25--hybrid-v11-w9-friday-treadmill-intervals). Run 10 minutes easy, then 2 × 4 minutes at 6:35/mi with a 3-minute easy jog or walk between. Finish with 10 minutes easy. Total 31 minutes plus up to 5 optional warmup minutes. Cap final RPE at 8 and skip hard work if under-recovered. Preserve both qualifying runs for reassessment. Recheck recovery before [Saturday’s return](../program/run-return.md#missed-work-illness-and-return).

## 2026-12-31 — indoor treadmill intervals

575. At the athlete’s request, `hybrid-2026-10-26-thu-treadmill-575` replaces the [outdoor preview](cardio-log.md#2026-12-30--move-w10-short-intervals-to-thursday) reviewed [after Wednesday’s lift](#2026-12-30--log-upper-b-deload-and-preview-thursday-intervals). Keep the December 31 Watch file for history only. [Ordinary recovery is assumed](../program/readiness.md) after [10 sets at 4 RIR](lifting-log.md#2026-12-30--hybrid-v11-w10-wednesday-upper-b-deload-moved-from-thursday). Skip hard work if under-recovered.

**Manual mode · 1% incline throughout · 31 minutes**

| Elapsed | Segment | mph |
|---|---|---:|
| 00:00–10:00 | Warmup | 6.5 |
| 10:00–14:00 | Rep 1 | 9.1 |
| 14:00–17:00 | Recovery | 5.0 |
| 17:00–21:00 | Rep 2 | 9.1 |
| 21:00–31:00 | Cooldown | 5.0 |

[December 25](cardio-log.md#2026-12-25--hybrid-v11-w9-friday-treadmill-intervals) was 3 × 4 at 9.1 mph and 1%, RPE 8/8/8. Repeat the same settings. On a treadmill with 0.1 mph steps, 9.1 mph (395.60 s/mi) is closest to 6:35/mi. [W10 Option B](../program/assessments.md#options) reduces work to two reps with one 3-minute recovery. Slow down to stay at or below RPE 8. [Pause progression](../program/run-credit.md#assessment-counters-and-carried-award) and preserve the December 16 and 25 results for reassessment.

If needed, add up to 5 minutes at 6.5 mph to the warmup and shift the later times accordingly. Estimated distance is 3.38 mi, up to 3.92 mi with the extra warmup. With Saturday’s conditional return, the [weekly projection](../program/endurance.md#running-mileage-ceiling) is 7.64 mi, up to 8.77 of 15. No completed run or shoe mileage recorded.

## 2026-12-31 — log treadmill intervals and preview Friday

576. [Thursday’s treadmill run](cardio-log.md#2026-12-31--hybrid-v11-w10-thursday-treadmill-intervals) completes the midweek swap. Both 4-minute reps at 9.1 mph and 1% incline met RPE 8 with the prescribed 3-minute recovery. [Option B](../program/assessments.md#options) and the [W10 pause](../program/run-credit.md#assessment-counters-and-carried-award) leave the two qualifying runs from December 16 and 25 intact. Reassess the unused 6:30/mi target at the next eligible normal session. [Winter maintenance](../program/winter-cardio.md) starts January 5. The standard settings imply 3.38 miles. The console total is pending, so no miles were added to the Evo SL.

Saturday’s longer run remains conditional. The 27-day gap since December 6 requires a separate [return check](../program/run-return.md) before 2 × 6 at 7:10/mi or slower and RPE ≤7. Recheck legs, recovery and total mileage. Thursday’s short intervals do not validate that longer dose.

**Friday, January 1 preview** · `hybrid-2026-10-26-fri-delts-arms-b-reduced-576` · [Assume ordinary recovery](../program/readiness.md). Use the [W10 reduction](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) for [delts/arms B](../program/saturday.md). Five working sets at 4 RIR with 2 minutes of rest. Reduce weight as needed. Keep the normal prescriptions saved.

| Slot | [December 26](lifting-log.md#2026-12-26--hybrid-v11-w9-saturday-deltsarms-b-moved-from-thursday) | January 1 decision |
|---|---|---|
| S1 DB lateral raise | 35 lb × 16/16/16/17 at 2/2/2/0 RIR | 35 lb × 14/14. Take two reps off the first two sets for 4 RIR. |
| S2 Incline DB curl | 30 lb × 12/12 at 2/0 RIR | 30 lb × 10. Defer the earned increase to the next normal session. |
| S3 Cable pushdown | 30 lb × 15/15/15 at 3 RIR | 30 lb × 14. Keep the tendon hold and leave one more rep in reserve. |
| S4 Reverse pec deck | Skipped. [December 11](lifting-log.md#2026-12-11--hybrid-v11-w7-friday-deltsarms-b) was 150 lb × 12 then 145 lb × 14, both at 1 RIR. | Try 145 lb × 12 if available. Use less for 4 RIR if needed. |
| S5/S6 Reverse and wrist curls | 35 and 40 lb respectively, each 2 × 15 at 4 RIR | Omit both during the deload. |

[December 26](cardio-log.md#2026-12-26--hybrid-v11-w9-saturday-bike-moved-from-thursday) was 25 minutes in Zone 2. [December 29](cardio-log.md#2026-12-29--hybrid-v11-w10-tuesday-bike-moved-from-wednesday) was 15 minutes as prescribed. Follow the [W10 cycling cap](../program/endurance.md#cycling) with 15 minutes after lifting, RPE 3 within 2–4. Seat +4, handle +3, height 11.

## 2027-01-01 — log Friday deload and preview Saturday return

577. [Friday’s lift](lifting-log.md#2027-01-01--hybrid-v11-w10-friday-deltsarms-b-deload) matched [#576](#2026-12-31--log-treadmill-intervals-and-preview-friday) on all five sets at 4 RIR. [W10](../program/ramp-and-return.md#reduced-lifting--w10-or-option-c) omits both forearm slots. Hold the normal 35 lb lateral and 145 lb rear delt references. [December 26’s curl increase](lifting-log.md#2026-12-26--hybrid-v11-w9-saturday-deltsarms-b-moved-from-thursday) remains available for the next eligible normal session. [Pushdowns stay at 30 lb](../program/lift-progression.md#pushdown-rebuild-from-november-27). Synced the existing [December 30 pushdown](lifting-log.md#2026-12-30--hybrid-v11-w10-wednesday-upper-b-deload-moved-from-thursday) into the tendon history before recording Friday’s identical 30 lb × 14 at 4 RIR. Neither reduced set earns progression or confirms a symptom response.

The [15-minute bike was skipped](cardio-log.md#2027-01-01--hybrid-v11-w10-friday-bike-skipped). The 75 minutes of sauna and cold plunge combined add no cycling minutes. Keep the [last tolerated ride](cardio-log.md#2026-12-26--hybrid-v11-w9-saturday-bike-moved-from-thursday) at 25 minutes and the week at 15 minutes. No makeup work.

[Saturday, January 2 preview](cardio-log.md#2027-01-01--preview-w10-saturday-return) · `hybrid-2026-10-26-sat-return-577` · [Assume ordinary recovery](../program/readiness.md). The [December 6 return](cardio-log.md#2026-12-06--hybrid-v11-w6-sunday-return-run) was 2 × 6 at 6:45 and 6:44/mi, RPE 7/7. [December 25](cardio-log.md#2026-12-25--hybrid-v11-w9-friday-treadmill-intervals) omitted the longer reps. [December 31](cardio-log.md#2026-12-31--hybrid-v11-w10-thursday-treadmill-intervals) was the short session only. The [27-day gap](../program/run-return.md#missed-work-illness-and-return) takes [November 21’s 3 × 6](cardio-log.md#2026-11-21--hybrid-v11-w4-saturday-longer-intervals) down to **2 × 6 at 7:10/mi or slower, RPE ≤7**, matching [W10 Option B](../program/assessments.md#options). No 5K or pace credit. Skip hard work if recovery or legs are poor.

With 22 easy minutes at 8:30/mi for planning, the run projects to 4.26 miles. The [weekly estimate](../program/endurance.md#running-mileage-ceiling) is 7.64 miles including Thursday’s estimated 3.38, up to 8.77 of 15 with both optional warmup extensions. Require controlled completion and reported normal next-day recovery before any restoration. [Winter maintenance](../program/winter-cardio.md) starts January 5. Recheck the gap before resuming longer runs.
