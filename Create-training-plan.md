# Create a training plan

Use the [Sports Catalog](https://trnvnt.com/en/export/#plan) to turn your goals into a plan with an exercise library, training log and reviews. You need a browser and Excel or LibreOffice Calc. Your XLSX file stays on your device during processing.

For a ready-made twelve-week layout in XLSX or ODS, use the [manual workbook](Workbook.md). The catalog uses its own starter and sizes the diary to your plan.

## 1. Fill in Strategy

- Download the **starter workbook** from the catalog and save a working copy. If you start with ODS, save the copy as XLSX in Calc before the first catalog step. Start with the file containing **Strategy** and **Library**.
- In **Strategy → Plan**, enter an ID, name, time zone, start date, breaks in seconds and duration in weeks. Select **kg** or **lb**. Start on a Monday to align reviews with Obsidian calendar weeks.
- Add a row per goal under **Goals**. Record your baseline, target and how you will test it.
- In **Exercise groups** (column G), enter all groups for a goal in one cell. End each group name with a colon. List one exercise per line from easiest to hardest. Leave a blank line between groups.

Example for a muscle-up goal

```text
Muscle-up:
Pull-up
High pull-up
Assisted muscle-up

Dips:
Parallel-bar dip (upright torso)
```

- Under **Parts**, give each routine an ID, name and title. Enter groups in training order in D, goal IDs in E and weekdays in F. Separate entries with commas.

| ID | Name | Title | Exercise groups | Goal IDs | Weekdays |
| --- | --- | --- | --- | --- | --- |
| A | Pull strength | Pull strength and dips | Muscle-up, Dips | muscle-up | Mon, Thu |

**Optional circuit** · Enter fixed workouts and numbered stations on the right of Library. Use the same ID and name in Parts. Leave D empty. A formula such as `=$F$15` in F adds the circuit to the session in row 15. Its round count stays fixed.

## 2. Build the library

Save your file. In the [catalog](https://trnvnt.com/en/export/#plan), select **1 · Build exercise library**, choose your file and click **Prepare workbook**. If prompted, select the exact variation and choose your own name or the catalog name. Run the step again and download the result.

Unmatched exercises get a local ID. Complete the green cells in **Library**, including the unit, movement pattern, difficulty and time per unit. Group names in Strategy now link to Library.

## 3. Set training targets

Under **Strategy → Training targets**, fill in the green cells for sets, start and goal per set for each phase. For example, three sets of five to eight pull-ups over four weeks produce 3 × 5, 3 × 6, 3 × 7 and 3 × 8.

The longest group determines the number of phases. Allow at least one week per phase. Earlier phases get any extra weeks first. Shorter groups repeat their last exercise. A single-week phase uses the starting value.

**Added weight** applies throughout the phase. Leave it blank for a diary load of 0. For example, perform three sets of parallel-bar dips. Build from 6 to 8 reps in the first phase and from 8 to 10 in the second. In the target phase, add 13.23 lb and work back up from 6 to 10 reps.

In **Review**, you can enter a **Focus** and **Weekly goal** for each week. When you generate the training log, empty fields get suggestions you can edit later.

- **Planned minutes** automatically adds up the week’s sessions from the training log.
- **Focus** is the group with the most planned sets. Fixed circuits count toward time only.
- **Weekly goal** uses the hardest exercise with a planned increase over the previous week. In the first week or without an increase, it uses the hardest planned exercise.

## 4. Generate the training log

Recalculate and save the workbook. In the [catalog](https://trnvnt.com/en/export/#diary), select **2 · Create training log** and choose the file with the completed targets. Select **Prepare workbook**. For added weight, choose the equipment, such as the **Weighted vest** (13.23–22.05 lb). Select **Prepare workbook** again and download the result. Check dates and targets in **Daily** and the **Plan summary** below your training targets.

Keep the targets file separately. Generating a fresh log does not transfer earlier results.

## 5. Connect to Obsidian

1. Recalculate and save the finished file to your cloud storage. Connect its link under **Settings → Sports → Sources → Workbook → Cloud file** and sync as described in [Using Sports](Using-Sports.md).
2. Adjust the prefilled sets, rounds and minutes in Daily. Enter 0 for skipped sets and for no extra load. Optionally select effort (1–5) and a notes topic. Select **Done → Yes** or enter `x` to count the session as completed.
3. In **Review**, answer the weekly questions and finish the plan recap after the last week. Recalculate, save and sync. Writing answers back from Obsidian requires a supported writable share.

## Optional terminal workflow

With Node.js 24 or later, you can run the two catalog steps in a terminal. Save the filled starter as `Strategy.xlsx`.

```sh
npx sports-plan phase-1 Strategy.xlsx Targets.xlsx
```

Open `Targets.xlsx`, complete exercises and targets as in step 3, save and close it. Then generate the log.

```sh
npx sports-plan phase-2 Targets.xlsx Training.xlsx
```
