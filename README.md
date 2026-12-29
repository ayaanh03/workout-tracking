# Workout tracking

Hybrid v11 starts **Sunday, October 25, 2026**, with the first leg session. The regular W1 calendar remains October 26–November 1, through January 3, 2027. The agent generates workouts and records results; the static dashboard displays them. No backend or build.

Every workout answers three questions:

1. **Why this workout today?** Calendar slot, achieved stage, and evidence behind changes.
2. **Exactly what do I do?** Ordered exercises, effective sets/reps/load/RIR/rest, or endurance duration, pace, effort and recovery.
3. **Was the adaptation correct?** Previous comparable actuals → applicable rule → today's decision, distinguishing observed recovery from the athlete's standing good-recovery assumption.

After each session, report actual load/reps/RIR per set or interval paces/final RPE. The assistant logs it and generates/publishes the next scheduled workout automatically, assuming ordinary recovery is good. Report poor recovery or new symptoms when they occur so the next workout can be adjusted. Future sessions are labeled previews; active injury limits remain. See the [standing workflow](program/readiness.md). The dashboard's lift form formats a report to paste into chat; it does not save records itself.

| Start here | Purpose |
|---|---|
| [program.md](program.md) | Current prescription, split by decision and training day |
| [Tracker.md](Tracker.md) | Entry point to current state |
| [state/baseline.md](state/baseline.md) | Tiny carry-forward: dated loads, 5K result, unresolved injuries |
| [history/](history/) | This block's actuals, injury reports and decisions |
| [docs/workflow.md](docs/workflow.md) | Generate, log and verify adaptations |
| [docs/dashboard.md](docs/dashboard.md) | Cache format and Watch export |
| [archive/README.md](archive/README.md) | Old records and unabridged source; excluded from ordinary generation |

Monday Upper A · Tuesday intervals · Wednesday delts/arms + bike · Thursday Upper B · Friday delts/arms + bike · Saturday intervals during normal build weeks · Sunday legs.

[Winter cardio maintenance](program/winter-cardio.md) runs January 5–March 31, 2027. One Tuesday run and two easy post-lift rides leave Saturday free. W10 finishes as scheduled.

Matching lifts carry over their previous working weights as starting loads, adjusted for the new reps/RIR. New or unmatched equipment stays uninitialized. Each slot progresses independently. While the ab strain recovers, use the bodyweight-only ab substitutions. Recovery was reported good October 25; subsequent actual response governs adjustments.

`index.html` reads `latest-workout.json` and `week-ahead.json`. Host the root on GitHub Pages (Settings → Pages → intended branch). `tools/workoutgen.py` builds Watch workouts in `runs/`; its fixtures/tests remain available. License: [LICENSE](LICENSE).
