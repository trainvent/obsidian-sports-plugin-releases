# Adapting the Sports workbook

**Want the catalog to find exercises and generate your diary?** Follow [Create a training plan](Create-training-plan.md) and use the catalog starter workbook.

**Prefer to work directly in Excel or LibreOffice Calc?** Open **Settings → Sports → Sources → Workbook → Setup → Create manually**. Choose XLSX or ODS. Both include formulas for your diary and calculations.

| File | When to use it |
| --- | --- |
| Example workbook | See how exercises, timing and goals fit together. All 48 sessions are planned and still open. |
| Blank template | Fill the same layout with your own goals and exercises. Use the gear to include a weekly schedule if needed. |

Sports follows Obsidian’s language by default. Change the workbook language under **Advanced**. When creating an XLSX in Sports, choose kilograms or pounds. ODS files and direct downloads use kilograms.

## Test the example in two minutes

1. Open a copy. In **Strategy → Training targets**, row 24 starts the high pull-up at four sets of three reps.
2. In the first **Daily** session, enter 3, 3, 3 and 0 under **Exercise A**. Leave the fifth slot empty. Select **Done → Yes** and recalculate.
3. The first exercise in **Calculations** now shows **Target 12**, **Result 9** and **Performance 75%**. The session score can differ. Close the test copy before starting your own plan.

## Fill in Strategy and Library

1. **Plan** · Keep the schema version. Check the plan ID, name, time zone, start date, heart rate zone boundaries, rest times, duration and weight unit. Start on a Monday. The layout covers twelve weeks.
2. **Goals** · Give each goal a unique ID such as `muscle-up`. Record the baseline, benchmark and test. List the exercise groups you want to follow on that goal page.
3. **Library** · Give each variation a unique name. Enter its unit, movement pattern, difficulty from 0 to 10, weight factor, seconds per unit, muscles and equipment. Order variations within an exercise group by progression stage. Give your own exercises unique IDs such as `local:arm-circles`.
4. **Equipment** · Add equipment on the right, with an ID and a weight range where relevant. Keep the `catalog:` prefix on catalog exercise and equipment IDs. The **Trnvnt** source link is on the far right.
5. **Parts** · Use rows 15–18 for up to four sessions per week. Enter each ID, name, title, exercise groups, goal IDs and one weekday spelled out in full. Separate multiple groups or IDs with commas. Reserve row 19 for an optional circuit.

## Set training targets

In **Strategy**, fill the rows for each block in each phase. Copy exercise names exactly from Library. The blank template looks up each group and unit. Enter **Sets**, **Start per set** and **Goal per set**. Leave the goal empty for a constant target. If you adapt the example, check the references after recalculating.

| Phase | First exercise in block A | Parallel-bar dips in A |
| --- | --- | --- |
| Base, weeks 1–4 | High pull-up | 3 sets of 6 to 8 reps |
| Build, weeks 5–8 | Chest-to-bar pull-up | 3 sets of 8 to 10 reps |
| Target, weeks 9–12 | Assisted bar muscle-up | 3 sets of 6 to 10 reps with a 6 kg vest |

The example pairs strength on Monday and Wednesday with technique on Tuesday and Friday. T1 covers wrist and shoulder mobility, handstand holds and bear crawls. T2 includes lower body mobility, handstand walking and scapular pull-ups throughout the twelve weeks.

- **Circuit** · Enter the first fixed workout on the right in Library with rounds, work and rest times. Number its stations under the same workout ID. Copy its ID and name to Strategy row 19 and list the matching session weekdays. The example adds five rounds of Cal-Intervals to both T1 and T2.
- **Recurring** · Use this optional sheet for activities such as swimming. Fill in the weekday, start, end and activity. Enter each session only once.
- **Review** · Check planned weekly minutes and add a focus and weekly goal. The six plan recap questions follow the twelve weekly rows.

## Scoring and Library

**Calculations** reserves six rows per session for five exercises and one workout. Exercises A through C each have five set slots, D and E have four each. Leave unused slots empty. Catalog plans adapt the row count to the plan.

Planned time includes the target amount, seconds per unit, set rest and block transitions. After completion, each exercise score divides the result by the target. Session performance is the median of the available percentages. **Plan summary** below the training targets shows planned sessions, completed sessions, recorded minutes and performance.

### Exercise weights

Use **Added weight** for the phase and enter **Added equipment** beside it. A blank weight becomes 0 in Daily. Use 0 for bodyweight, positive numbers for added weight and negative numbers for assistance. Load applies to all sets of the exercise. Calculated intensity uses difficulty and weight factor. Your personal effort rating from 1 to 5 is separate.

## Keep the workbook contract

- Preserve sheet names, headers, IDs and formula cells. Edit only the values that differ from the plan in Daily. Leave **Done** empty for future sessions. See [Record your training](Tracking.md).
- Recalculate, save and close the workbook. Connect its HTTPS download link under **Sources → Workbook → Cloud file** in Sports. Sync and check the first week. See [Troubleshooting](Troubleshooting.md) for help.
- Older files with **Weekly** and **Strategy → Plan recap** remain supported. Keep your existing file for an ongoing plan.

## Protect recorded history

Never shift the start date, change session identity, or rewrite completed training
when adapting future weeks. Preserve completed rows, dates, IDs and results.
Keep a part's workout definition unchanged once it has completed history; adjust
future training targets in Strategy. Routine names can change without changing the linked
training history.

During automatic sync, select **Review changes**. Compare changes to routines,
exercises and goal assignments with the previous plan. Choose **Apply** to
confirm or **Cancel** to leave the previous plan unchanged.

For changed or missing completed workouts, Sports compares the workbook
with the last import. **Keep workbook** also accepts deletions. **Keep notes**
retains the affected workouts in Obsidian and leaves workout data in the
file unchanged. You can choose again at the next manual sync.

Write reflections outside imported sections. If you edit an imported section,
Sports compares the changes with the workbook and backs up the note locally
before replacing that section.
