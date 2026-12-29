# Winter aerobic maintenance

[Decision #571](../history/adjustments.md#2026-12-29--schedule-winter-cardio-maintenance) applies **January 5 through March 31, 2027**, inclusive in New York. Preserve aerobic capacity even if running pace slips. Keep W10 and its swaps through January 3. Review the lifting block separately. Carry the dated [schedule override](../state/block.json) and [running state](../state/running.json) `winter_maintenance` across the boundary.

## Generate

Use the local workout date for each day, including previews. Apply explicit moves first, then this cardio schedule, then the standing split. Preserve lift selections, limits and progression. The initial maintenance week totals 78 minutes.

| Day | Prescription |
|---|---|
| Tuesday | 10 min easy, **3 × 4 min at 6:35/mi**, 3 min easy jog/walk only between reps, 10 min easy. Total 38 min. Aim for RPE 7–8 and slow as needed to finish at ≤8. |
| Wednesday and Friday | **20 min Zone 2 after lifting**, conversational RPE 3. Include saved bike settings. Keep the `cycling.wednesday` and `cycling.saturday` histories respectively. |
| Saturday | **Full rest**. Pause the longer run (`friday`). No skip, missed-work penalty, makeup, mileage, test or export. |

For outdoor runs [export and decode-check](../docs/dashboard.md#apple-watch-export) the actual prescription. Work alerts are 6:30–6:40/mi. On a treadmill start work at 9.1 mph and 1% incline, adjusting to effort. No Watch download for treadmill or bike. Recheck the [15-mile weekly ceiling](endurance.md#running-mileage-ceiling) including all easy running.

[Spacing](schedule.md#constraints-that-affect-selection), symptoms, [return and fatigue](run-return.md) and stricter recovery limits still apply. Read current targets from `winter_maintenance.run` and `winter_maintenance.bike`. Keep normal baselines separate. Log actuals and update last-completed dates on the existing tracks, tagging winter work with `schedule_override_id`. Log only confirmed running miles to shoes under the usual rules.

## Review

Pause ordinary hits, misses, pace awards and automatic volume increases. Retain the [December 16 and 25 evidence](../history/adjustments.md#2026-12-25--log-treadmill-intervals-and-preview-saturday) for a possible **6:30/mi** normal 3 × 4 after reassessment. Do not spend or duplicate it. Illness, qualifying interruptions and other mandatory resets still apply.

Review **January 26, February 23, March 23 and March 31**, plus any two-week follow-up. Review after logging the due day's session or at the next check-in if missed. Compare like-for-like runs (pace, effort, rest, surface) and rides (same bike and setup, power and effort). Use heart rate when available and Watch VO₂max as supporting evidence. Compare with a stable baseline for each activity. A decline means lower output at similar effort or higher effort at similar output.

1. Hold for stable or improving fitness, a decline in only one activity, or insufficient comparable evidence. Apply recovery cuts immediately when indicated.
2. At the starting dose, if the last two comparable, well-recovered sessions **in each activity** show decline, raise both rides to **25 min**. Keep Tuesday unchanged. Set `follow_up_due` 14 days after the first longer ride performed.
3. Only after those two weeks, if both declines persist on fresh evidence under the same rule, increase Tuesday to **4 × 4** at the same pace and effort. Three recoveries give **45 min** total. Keep both rides at 25 min. No further increase.

Record each review once in `winter_maintenance.review.history` with the date, source sessions, recovery basis, decision and resulting dose. Update only maintenance targets, clear a resolved follow-up and append the numbered decision. Re-evaluate corrections in place.

**March 31 is the exit review.** Reassess the next cardio plan before resuming build progression or Saturday running. Measure gaps from each track's last actual interval session, including the paused longer track. [Recalibrate after more than 28 days](run-return.md#missed-work-illness-and-return). A rest day never validates a return.
