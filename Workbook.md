# Adapting the Sports workbook

German XLSX and ODS templates translate sheet names, section titles, column headings and standard choices.
Sports accepts either language regardless of the Obsidian UI language. Internal table names,
user IDs and Garmin type keys stay stable. This guide uses the English labels.

Use this guide to fill the supplied template or adapt a workbook. For daily
recording, see [Tracking](Tracking.md); for note navigation and integrations, see
[Using Sports](Using-Sports.md).

In **Settings → Sports**, open **Workbook guide → Open guide**, then choose a
starting point. Choose **Language and calculation mode**, then download either the
blank template or example as XLSX or ODS. The calculation mode selects the matching pair.

| Option | Contents | Choose it when |
| --- | --- | --- |
| **Blank template** (`Training-Template.xlsx`) | Empty plan, linked Daily layout and catalogue Library | Prepare with the website or CLI; recommended |
| **Example workbook** (`Training-Example.xlsx`) | CLI-prepared 12-week plan with empty results | Adapt a completed example |
| **Standalone template** (`Training-Template-Standalone.xlsx`) | Empty plan with live formula extraction | Work entirely in the spreadsheet |
| **Standalone example** (`Training-Example-Standalone.xlsx`) | The same plan with live formula extraction | Try the alternative without CLI preparation |

All four options are available as XLSX and ODS, in English and German.
Choose **Partial** for website/CLI preparation or **Maximum** for live calculations
inside the spreadsheet. Use ODS with LibreOffice Calc.
The latest XLSX files have the updated layout, zero-weight defaults and technique
plan below. ODS downloads retain their earlier layout and defaults; existing ODS
workbooks remain supported.

Use this guide with either file. Adapt goals, exercises, schedule, equipment and
training volume before uploading and syncing. The example is not a personalized
recommendation. Sports reads plans and results. On an editable Nextcloud share it
writes back weekly reviews and the final plan recap, leaving training inputs and
formulas unchanged (see [Weekly](#weekly) and [End-of-plan recap](#end-of-plan-recap)).

## In this guide

- [Fill the blank template](#fill-the-blank-template)
- [Check the workbook](#check-before-returning-the-workbook)
- [Workbook contract](#keep-the-workbook-contract)
- [Strategy](#strategy), [Recurring](#recurring), [Daily](#daily), and [Weekly](#weekly)
- [Protect recorded history](#protect-recorded-history)
- [Scoring and Library](#scoring-and-library)
- [ODS imports](#ods-imports)

## Fill the blank template

1. In Strategy, edit the plan name, timezone and Monday start date. Goals and
   Parts are optional. If you use Parts for reusable titles, fill their ID,
   name, title and prescription together.
2. Use the twelve Week plans rows in order. Enter week number, Phase and Focus;
   Start follows the plan's start date. Write exercise lines in A, B, T1 and T2.
   Daily retains its compact layout and linked plan/title fields. Empty plans
   do not create dated sessions. You can also enter a custom dated Daily session.
3. Keep each exercise on its own actual line, for example
   `A) Pull-up: 4 x 6`. Use Notes for warm-ups, rests and other prose. Result
   fields stay empty until training. Use the Library's unit for entered results.
4. Choose website/CLI preparation or the Standalone formulas described below.
   Do not fill Scoring a second time manually. Reprepare the preferred file
   after a plan change; ordinary result and weight edits recalculate directly.
5. Add any recurring activities in Recurring, without duplicating them in Daily.
   The blank template has no preset recurring activities or equipment.
6. Recalculate, save and verify the file, then upload it and select Sync now.

Both formats retain six sheets, linked input slots and a curated Library.
Keep the section labels, headers, native tables and formulas. Leave unused data
cells blank.

## Optional sections and sheets

Optional means their **use** can be declined, not that an agent should delete
provided structure. Keep every supplied section and sheet unless removal is
explicitly requested. Report which features are configured, unused or awaiting
input. Do not silently choose a reduced workbook.

| Area | When unused | When enabled |
| --- | --- | --- |
| Goals and Parts | Keep labels/headers; leave unused data empty | Fill goals, prescriptions and their ID links |
| Week plans | Keep labels/headers | Fill weekly dates, focus, targets and minutes |
| Plan summary | Keep Metric/Value headers and metric labels | Add summary formulas suited to the plan; unrecorded performance stays blank |
| Plan recap | Keep Prompt/Response headers and prompts | Leave future reflections blank; record useful setup decisions without inventing outcomes |
| Recurring | Keep weekdays and headers; leave Activity empty only when no schedule is agreed | Fill the repeating activities and identify where results are recorded |
| Scoring | Keep title, headers, native table and any supplied settings area | Add agreed calculations and cached results; no fabricated actual performance |
| Library | Keep exercise/equipment/interval headers | Add references actually used, with ratings only when scoring needs them |
| Daily Weight | In XLSX, keep the default 0 kg when no weight is added | Enter kg for the section and update it to the weight used before completing the session |

Unused Cal-Intervals or set inputs can remain blank without erasing their headers.
If removal or a new tracking layout is requested, check formulas, table ranges,
validations and import mappings before changing structure.

### Fill it with a chatbot

Attach the workbook and this guide. For example:

```text
Use Workbook.md to fill the attached Training-Template workbook for my needs.
Ask for missing goals, availability, experience, equipment and starting levels.
Agree on recurring activities and whether/how to calculate intensity and scoring.
Keep all supplied sheets, tables, section labels, header rows, formatting and
controls. Leave unused data blank; do not delete structure unless I request it.
Do not invent completed workouts, measured baselines, equipment kg or results.
Leave future actuals blank. Recalculate and save any formulas you add.
Check the entire workbook against the original template, including unused areas.
Return the workbook and a short list of configured features, unused features,
assumptions and any missing input. Do not call the plan complete if requested
features are still missing.
```

### Check before returning the workbook

Compare every supplied sheet with the original, including all Strategy sections,
Scoring's headers and tables, Library sections and Daily Weight fields. Preserve native Excel
tables and their header ranges, not just visible text. Write beneath headers;
equipment entries belong beneath the Equipment column headings, not in the title or header row.

Verify dates and stable session/part references, the agreed recurring schedule,
equipment and planned intensity/scoring coverage. Check that Recurring activities
have not also been generated as Daily sessions. Scoring summaries belong only to
Daily sessions; do not invent Daily rows just to score a recurring activity. There is no need to make up
load rows for bands or write future recap answers merely to fill empty cells.
With scoring enabled, verify every dated session has its intended summary. A
future session can have planned intensity and Planned metrics; its Result and
Performance must stay blank, with Scored metrics 0. Test a completed session in a
disposable copy: results, performance and coverage must update and save correctly.
Check that clearing results returns them to blank, rather than a fabricated zero.

For an existing plan, also preserve recorded history. Report a missing input or
unsupported metric rather than deleting the affected table. Successful import
alone does not establish that the requested workbook is complete.

## Reading the filled example

The filled example has three weekly strength/movement sessions and optional
easy technique practice. In the XLSX example, every T session combines technique
and five rounds of Cal-Intervals, including deload weeks. Weeks 4 and 8 reduce
volume; week 12 records tests. XLSX Weight fields default to 0 kg; change them for
added load or assistance, or clear them when the load is unknown.

Daily's A/B plan text references that week's blocks in **Strategy!H:I**.
Edit those blocks to change the shared exercise text. Warm-up and rest instructions
remain in Daily. In the preferred route, prepare the workbook again after changing
these prescriptions. Standalone files update Scoring targets directly; recorded
set inputs remain unchanged.

## Example workbook color key

| Color | Meaning | How to use it |
| --- | --- | --- |
| Green, alternating tones | Editable entry cells | Enter or adjust your training values. |
| White / light gray, alternating tones | Reference information and formulas | Read the plan and preserve formulas. |
| Neutral blue-gray | Headings | Keep structural column names; exercise group names are customizable. |

Both editable and reference areas alternate row tones to help you follow a session
across the sheet. Colors are cues, not access restrictions.

In **Daily**, actual minutes, Session done, exercise-group entries, Cal-Intervals, Notes,
Notes topic, and effort inputs are editable. Dates, plans, titles and planned minutes stay
neutral. In **Recurring**, start/end times, activity, recorded-by and notes are
green; the calculated Minutes column and all headings stay neutral.

## Keep the workbook contract

- Save as `.xlsx` or `.ods`, under 5 MB. Do not add macros or external workbook links.
- Keep the tabs **Strategy**, **Recurring**, **Daily**. Under **Settings → Sports → Sources → Workbook → Sheets**, select
  **Strategy** as the strategy sheet and **Daily** as the tracking sheet.
  Select **Recurring** as the weekly schedule sheet. Each mapping accepts an exact
  tab name; leave a mapping blank to disable that import. Older workbooks with **Training log** remain supported.
- Keep section names alone in column A. Put their exact headers on the next row.
  A section name alone in column A begins the next table. Do not insert blank
  rows inside a Strategy table; they end that table.
- Do not put decorative titles, legends or commentary inside the data tables.
  Extra Daily columns must follow the supported names below.
- Keep identifiers unique and nonempty. Use simple IDs such as `pull-strength`.
  Preserve references when changing IDs in a new, unrecorded plan.
- Use real dates formatted `yyyy-mm-dd`, or explicit `YYYY-MM-DD` text. Use
  nonnegative numbers for minutes. Blank means unrecorded, not zero.
- The blank template has no cell formulas. If you add formulas or adapt the
  filled example, calculate and save their cached results before returning the
  file. The plugin reads saved values, not formula expressions.

## Strategy

The XLSX and ODS templates and filled examples retain these sections and headers.
Leave unused section data empty; remove structure only at the user’s request:

| Section | Headers |
| --- | --- |
| Plan | `schema_version`, `plan_id`, `plan_name`, `timezone`, `start_date`, `hr_zone_boundaries` |
| Goals | `goal_id`, `title`, `benchmark`, `baseline`, `test`, `category`, `garmin_types` |
| Parts | `part_id`, `name`, `title`, `prescription`, `goal_ids` |
| Week plans | `Week`, `Start`, `Phase`, `Focus`, `Targets`, `Advance when`, `Minutes`, `A`, `B`, `T1`, `T2` |
| Plan summary | `Metric`, `Value` |
| Plan recap | `Prompt`, `Response` |

**Plan:** exactly one row. Keep `schema_version` equal to `1`. Use a valid IANA
timezone, such as `Europe/Berlin`. Choose a stable `plan_id`; switching an imported
plan ID requires clearing the cached plan. `start_date` stays at **E3**. Set a
Monday before recording history. Plugin-created workbooks start next Monday in
the user's local calendar and use the user's local timezone.

`hr_zone_boundaries` holds four increasing cutoffs in bpm, separated by spaces,
for example `120 140 160 180`. A cutoff starts the next zone: below 120 is zone 1,
120–139 is zone 2, and so on. When recorded zone times are missing, Sports estimates
the zone from each workout's average heart rate. This does not recover time spent
in each zone. Available recorded zone times take priority; leave the field blank
to show only recorded zones.

**Goals:** use `milestone` for skills to achieve or `maintenance` for abilities to
maintain. Baselines and results must reflect actual information; do not invent
measurements or achievements.

Each goal creates a note at `Goals/<goal_id>.md` under the configured Sports notes
folder. Keep the ID stable so reviews stay attached when renaming a goal. The
review area is outside the generated section and is preserved on every sync.
Goal category and Garmin types appear in note properties;
baseline, target and test standard stay in the body. These properties follow the
workbook on sync. Edit their values in Strategy; unrelated custom properties are preserved.

Tracking results and Garmin activities are independent sources available to every goal.
Results match the goal ID/title and the muscle-up, HSPU and pistol aliases when
there is one unambiguous match. Nonempty results are copied with date, session
status and shared session notes.

- `garmin_types`: comma-separated stable Garmin activity type keys. `running`
  matches running, track/trail/indoor/treadmill running and supported run variants.
  `swimming` matches pool and open-water swimming. Other keys match exactly.
  Activity names such as German `Laufen` do not determine the match. Without an
  explicit mapping, goals named/identified as running or swimming are detected.
  Custom goals should use explicit type keys to avoid guessing from goal prose.
- A running aspiration can have `Running result` and `running`; a swimming
  maintenance goal can have `Swimming result` and `swimming`. The corresponding result column must exist in Daily.
- The example includes swimming as a maintenance goal. Its starting routine is
  reported background, not a recorded performance or a change to Recurring.

**Parts:** `part_id` identifies a training block. Daily `Block` refers to that ID.
`name` is the routine note name, without a path or `.md` extension; for example,
`T` with `Technique` creates `Routines/Technique.md`. `title` describes the workout.
Keep names unique. In `goal_ids`, separate existing goal IDs with commas,
for example `muscle-up, pistol`. You do not need a version column.

**Week plans:** use unique positive week numbers and unique Monday Start dates.
In the filled example, Start formulas link to `$E$3`; preserve or adapt those
when using that example. Enter explicit Start dates in the formula-free template.
`Minutes` is the manual training
budget; recurring tracker activities are separate. `A` and `B` contain strength
prescriptions; `T1` and `T2` hold the two weekly technique variants, both linked to
Part T, including Cal-Intervals in the current XLSX example. X identifies the fixed
Cal-Intervals circuit in Library; it need not be scheduled as a separate session. These columns feed Daily Plan formulas. Changing block names or adding
other block columns requires adapting the Daily formulas as well. The plugin
imports A, B, T1 and T2 as weekly prescriptions. Keep a full description in
Parts and Daily Plan for any other blocks.

## Recurring

Keep `Weekly schedule` in A1 and these headers in row 2:

`Day`, `Time Start`, `Time End`, `Minutes`, `Activity`, `Recorded by`, `Notes`.

Use English weekday names. Additional rows can repeat the day or leave it blank
to inherit the preceding day. A blank Activity creates no event; blank spare rows
are allowed. Use native spreadsheet times formatted `hh:mm`, or `HH:mm` text.
With text times, replace the duration formula with a positive numeric duration.
The example's formula uses native times, leaves incomplete times blank, and
supports overnight activities. Equal start/end times produce zero and must be
corrected for an activity. Keep duration positive or blank; missing cached duration
can be derived from valid start/end times during import.

Recurring activities are planned events, not completed sessions. They appear in
the strategy note; enable **Show schedule** for the dashboard and weekly
notes. Keep the weekly schedule in Recurring only. For legacy workbooks with a `Weekly schedule` section in Strategy, select
**Strategy** as the weekly schedule sheet as well. Only the selected schedule is imported.

## Daily

The current XLSX workbooks use one row per manual session and three header rows:
the full-width Training log title, the exercise groups and the column labels.
Existing workbooks with two header rows remain supported.
XLSX titles span their tables; cells align at the top left. Data rows share a
height within each table, while title and column-header rows fit their own text.
The current downloads use groups A–E in both the blank template and the example.
Older templates may show only A/B/C.
These group names, Cal-Intervals, and five numbered set fields are examples, not required
exercise names or limits. Keep this layout when filling the template; see
[Tracking](Tracking.md#alternative-daily-layouts) when redesigning it.

| Field | Current download columns |
| --- | --- |
| Date, Block, Plan, Title, Planned minutes, Actual minutes | A–F |
| Session done | G |
| A/B/C set inputs 1–5 | H–L, N–R, T–X |
| D/E set inputs 1–5 | Z–AD, AF–AJ |
| Weight per group | M, S, Y, AE, AK |
| Cal-Intervals rounds | AL |
| Notes, Notes topic | AM–AN |
| Planned intensity, Effort rating | AO–AP |

The same column positions apply to XLSX and ODS. Preserve group headings and
subcolumn alignment when adding or moving fields.

**Session identity:** Date plus Block identifies a session unless you add an
explicit Session ID. Use distinct stable IDs for sessions sharing a date and
block. Block refers to a Strategy Parts `part_id`. Blank or `empty` Block means no linked strategy part.

**Plan:** put each exercise on its own actual line, with its group name matching
the input columns. Session Block A/B and exercise groups A–E are separate labels.
Keep warm-up, tempo, rest, and other instructions on separate lines:

```text
18:00; warm up 5 minutes.
A) Band squat: 3 x 10
B) Band bent-over row: 3 x 10
C) Band chest press: 3 x 10
Rest 60 seconds between sets.
```

Visual wrapping is not a line break. Check that each prescription produces the
intended group, set count, unit, and target in the comparison. The blank template
has no automatic dates or prescriptions; enter these directly or build formulas
for your own plan.

**Completion:** the supplied files use Session done and have no Status column.
Other layouts can use Status: `planned`, `in-progress`, `completed`, `skipped`,
or `cancelled`. Exercise-specific Done flags record exercise results without
completing a session. Without explicit completion, recorded results imply
`in-progress`. Recording rules and Notes topic destinations are in
[Tracking](Tracking.md#record-a-session-in-the-supplied-workbook).

## Weekly

The **Weekly** tab holds one row per week with your weekly review. **Week start** is
the Monday of the week. The other columns match the sections of the week note:
**What improved**, **Recovery and comfort**, **Repeat or progress** and **What to adjust**.
**Reviewed** (TRUE or FALSE) matches the note's `reviewed` property, which the dashboard
shows as reviewed. Each bullet in the note is one line in the cell. Only the review columns and **Reviewed** are green input cells.

In the example, **Week start**, **Program week** and **Phase** are formulas linked to
**Strategy → Week plans**, so the tab follows your start date. In the blank template
these cells start empty; Sports fills them from your week plans on the first sync.

Sports keeps the tab and your week notes in step:

- A review written in the note appears in the sheet, and the other way round. Only weeks
  the tab lists or the strategy plans are synced.
- A row for a week without a note creates that week's note.
- If you delete a review on one side, or change the same section differently on both sides
  before the next sync, Sports changes neither side. It lists these reviews with both
  versions and lets you choose **Keep notes** or **Keep workbook** for all of them.

Writing to the sheet needs a Nextcloud share link that allows editing. With a
password-protected share, add the password under **Settings → Sports → Sources →
Workbook → Share password**. A weekly-review sync changes only the Weekly tab and checks the rest of
the file before uploading. While the file is open in Nextcloud Office, Sports checks again
every minute and updates it once you close it.
Nextcloud keeps earlier versions of the file if you need to go back. Other links
import the tab into your notes without writing to the sheet. Writing works for XLSX
and ODS workbooks. Sports writes only the review cells, fills empty reference cells,
and adds rows only for strategy weeks the tab doesn't list yet. Reviews of other weeks stay
in your notes. It never changes formulas or existing rows' order.

To add the tab to an existing workbook, add a sheet named **Weekly** with the column
titles above in one row. Choose another name under **Weekly review sheet**, or leave
it blank to turn the sync off.

## Protect recorded history

Never shift the start date, change session identity, or rewrite completed training
when adapting future weeks. Preserve completed rows, dates, IDs and results.
Keep a part's workout definition unchanged once it has completed history; adjust
future targets in Week plans. Routine names can change without changing the linked
training history. Missing completed sessions remain cached. Stable explicit
Session IDs make those checks more reliable.

Write reflections outside generated sections in Obsidian. Sync protects those
sections against accidental edits; change plans in the workbook instead.

## Scoring and Library

The recommended XLSX files are prepared with the catalogue website or CLI.
It reads the Daily plan, resolves exact Library IDs and fills Scoring. After
changing exercises, sets or targets, prepare that workbook again. Results,
signed weights and Library coefficients still recalculate in the spreadsheet.

The Standalone files read plan changes inside the spreadsheet. They use the
same Library and scoring rules as the CLI example. Their current layout supports
48 sessions, slots A–E with up to five sets each, and one four-station workout.
Keep the reserved Scoring rows in order. Collapsed columns on the same exercise
row contain the reading steps; leave these formulas intact. Recalculate and save
before syncing. The CLI is the reference when the two routes disagree.

Each date has six fixed calculation slots (A–E and the fixed workout), followed
by one blank spacer row. Unused slots stay empty.

Scoring has exercise calculations in **A:Q** and a separate session summary in
**S:X**, one row per session. **C** contains the exact exercise ID; **D:G** contain
unit, sets, amount and total target. **H:I** show result and exercise performance.
**J:O** contain difficulty, kg, weight factor, loaded intensity, set weight and
contribution. The session summary supplies planned intensity, median performance
and scored/planned metric counts. Daily links to that summary. Session dates and
titles stay linked to Daily.

Exercise performance is result ÷ target × 100, rounded to one decimal. A result
counts only after Session done is selected and at least one result is recorded.
An entered zero counts; an empty result stays unrecorded. Effort rating is a
separate optional report of how training felt.

### Exercise library and added load

Library includes the example's curated catalogue selection. It is not the whole
catalogue. The main table uses **A:H**: exercise, unit, exact ID, force, numerical
difficulty, weight factor, primary muscles and secondary muscles. Keep IDs stable
when translating names. Unknown or ambiguous references need correction; they
are never guessed. Custom exercises can use unique local IDs.

Fixed workouts are at **L1:S3**, stations at **L6:T11**, equipment at **L14:P16**
and resources at **V1:Y3**. The example uses **workout_fixed_1** for Cal-Intervals.
Keep that ID when replacing its four station definitions. In a plan, the ID can
be used directly: `workout_fixed_1: 5 rounds`.

In the example, every T session combines technique and Cal-Intervals. Both
technique columns in Strategy end with `Cal-Intervals`; this means five rounds,
including deload weeks. Daily takes the complete prescription from Strategy.
Explicit round targets remain supported for previous plans or other workouts.

Difficulty and weight factor are editable planning assumptions. They are not
measurements of physiological demand. Units and per-side conventions come from
Library. Do not assign numerical metadata to an exercise just to remove an
unknown marker.

### Exercise weights

Use the Weight cell beside each slot's sets: positive kg for added load,
negative kg for estimated assistance and zero for explicitly unassisted work.
Leave unknown load blank. Notes can describe a band or other assistance. Blank
load does not create an actual zero-weight record; planned scoring can use the
unweighted baseline. Cal-Intervals remains unweighted.

### Duration units

Enter numeric results in the Library unit: repetitions, seconds, metres or
rounds. For example, enter `120` for two minutes when the Library unit is seconds.
Use one plan line per exercise, such as `A) Pull-up: 4 x 6`. Variable targets can
use `A) Pull-up: 8/6/4`. A fixed workout uses its own line without a slot letter.
Contradictory unit suffixes and unsupported plan lines must be corrected.

### Load-adjusted intensity formula

Added load multiplies the base difficulty by `1 + kg × factor`. Assistance
divides it by `1 + ABS(kg) × factor`. Each result is capped at 10. Session
intensity is the set-weighted mean, rounded to one decimal. Workout rounds
multiply the station count; station intensity is weighted by work time, excluding
rest. Missing scoring metadata leaves the score unavailable.

### End-of-plan recap

At the bottom of Strategy, **Plan summary** shows planned/completed sessions,
recorded manual minutes, and median recorded performance. **Plan recap** has six
short response fields for goal progress, what worked, changes, recovery, load
observations, and the next plan. Completion uses **Session done** in the provided files, or explicit **Status** in other
layouts. Tracker imports and exercise-specific Done flags do not complete a session.

In the final plan week, **Finish plan** in the dashboard opens `Summary.md` with
these totals and prompts. Answers sync with Strategy’s Plan recap table. Return
to **Archive plan** after writing; Sports attempts another recap sync before
archiving. Conflicts, locks and transfer failures stop the move. Read-only shares
keep the summary in the archived notes. Finishing the last workout does not open
a popup automatically.

## ODS imports

Both calculation modes are available as ODS. Their downloads retain the earlier
layout, load defaults and technique prescriptions; the latest changes described
above apply to XLSX. Plugin examples start next Monday. Sports imports saved
values from either format; it does not evaluate formulas. Recalculate and save in
LibreOffice Calc before syncing. For website/CLI preparation, use the XLSX file
and convert the prepared result to ODS if needed.
