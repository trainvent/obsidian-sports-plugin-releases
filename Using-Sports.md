# Using Sports

Start in **Open dashboard**, or add a `sports-dashboard` block to your own homepage. Plan in weekly notes, record results
in the workbook, and write personal commentary outside generated sections.

The dashboard shows Monday through Sunday. Use the arrows to move by a week,
**Today** to return to today, and a day in the strip to jump to its sessions.
**This week**, **Analytics**, **Log**, and **Plans**
open the weekly note, trends, training log, and plans. The gear opens Sports settings;
Finish, restore, and guide commands are available through the command palette.

Workbook, calendar and watch imports work independently. Use any one source or combine them:

- A workbook supplies your training plan and manually recorded results.
- A calendar supplies scheduled workouts and weekly planning.
- A watch supplies recorded activities and the measurements available for each activity.

Navigation and newly generated notes follow the available data. Calendar plans alone do not create measurement charts; missing pace, heart-rate or strength results do not create empty chart sections. Existing notes and personal writing are retained. Without a source, the dashboard offers settings to help you get started.

## Settings

**Sources** contains **Workbook**, **Schedule**, **Smartwatch**, and **Sync**. Under Smartwatch, choose
your **Device** first; only that device's settings are shown. Several devices can be active at once. Select **Workbook → Setup → Open catalog** for guided planning.
To build the spreadsheet yourself, expand **Create manually** for the workbook guide, blank template and example. Use **Sheets** to set sheet names.
**Display** controls the notes folder, charts and the dashboard. **Advanced → Set defaults** restores sync and display preferences, selects **Training plan** when available, and sets the Garmin and Google Health history to 90 days ago. It also restores the Obsidian language for workbook downloads and collapses properties in open Sports notes. Your notes folder, source setup, training data and personal writing stay intact. **Advanced** also contains recovery tools.

**Connect workbook** opens these settings directly, expands **Workbook**, and focuses the cloud-link field. Setup uses the same controls as later changes.

Sports starts with Obsidian's language and saves its language per vault. Changing Obsidian’s language does not rename notes automatically; use **Adapt to …** under **Sources** to adopt it explicitly. Sync finishes partial moves to the saved language and removes only empty old folders, preserving custom locations and personal writing.

Under **Advanced → Workbook language**, **Same as Obsidian** follows the current Obsidian language. You can also choose German or English. This setting applies to the catalog, both Markdown downloads, templates and examples. **Open guide** uses the Sports interface language.

## In this guide

- [Your notes](#your-notes)
- [Properties and tags](#properties-and-tags)
- [Training charts](#training-charts)
- [Schedules and calendars](#schedules-and-calendars)
- [Garmin activity sync](#garmin-activity-sync)
- [Google Health activity sync](#google-health-activity-sync)
- [Workout files (Apple Watch and other watches)](#workout-files-apple-watch-and-other-watches)
- [Finish or restore a plan](#finish-or-restore-a-plan)

## Your notes

Use your homepage embed or dashboard for recent progress and upcoming training, Log for past training days, and Analytics for trends. The four Analytics notes share navigation and a date-range selector. The default **Training plan** range uses the start date from Strategy through today, including watch activities in that period. Without a dated plan, the default is **Last 30 days**. A different range you select stays selected until you change it or reset preferences. Sync the workbook after changing its start date. Plans and Strategy stay under Structure.

Workbook workout tiles show the training block and status in one compact header. Expand **Exercises**, **Results**, or **Context**; opening one closes the others. Results keeps the Plan/Result graph, while Context contains the related routine links and session notes. The dashboard and both homepage widgets share this layout.

The default notes folder is `Sports/`. Files are created as their source data becomes available.

After reflecting on a week, tick **reviewed** in the weekly note's properties. The Sunday review button changes to **✓ Week reviewed** in the dashboard and full widget. Untick it to restore the reminder. Sync preserves your choice.

| Path | Contents |
| --- | --- |
| `Structure/Sports.base` | Weeks, routines, days and weekly reviews |
| `Analytics/Heatmap.md` | Calendar and stacked daily columns with selected-day workouts |
| `Analytics/Overview.md` | Combined weekly volume and sport composition |
| `Journal/Weeks/YYYY-MM-DD.md` | Primary weekly planning, results, and review |
| `Structure/Plans.md` | Goals, weekly progression, and upcoming sessions |
| `Structure/Strategy.md` | Program structure and recurring schedule |
| `Log.md` | Training entries: select the date for its day note, or the training name for its routine |
| `Journal/Days/YYYY-MM-DD.md` | Session details, sets, recordings, and personal reflections |
| `Analytics/Strength.md` | Progress by movement pattern and isolated muscle; strength volume and prescription comparisons |
| `Analytics/Endurance.md` | Recorded endurance volume, running pace and swimming pace |
| `Goals/<goal_id>.md` | Goal targets, mapped results, matching activities, and reviews |
| `Routines/` | Routine explanations, exercises, and progressions; linked from Plans and Log |

Weekly notes cover the current week, imported sessions, and the weeks listed in **Review**.
Day notes under Journal cover today and earlier dates with workbook or watch
entries, plus enabled calendar events. Opening a future day in the dashboard also creates its planned day note. Start in Journal/Weeks for planning; use Log to find recorded days.
Goal categories distinguish aspiration and maintenance; either can use workbook
results and watch activities. Configure their source mappings in Strategy.

Imported training is managed by Sports. Write personal observations in the reflection or review sections below it. Workbook completion, watch recordings, and goal achievement are independent.

You can rename or move managed notes within this vault. Delete an optional generated note to stop updating it; **Settings → Sports → Advanced → Recreate missing notes** restores deleted pages. Routines appear only when represented in your plan or imported training. When a routine disappears, Sports removes its unchanged note using your Obsidian deletion preferences. Notes with personal edits are kept in `Archive/Previous routines/`. Selecting an exercise as a note topic does not create another routine.

The earlier root-level `Overview.md`, Calendar, routines index and separate days index are no longer generated. The current overview is `Analytics/Overview.md`. An unchanged Overview with no personal writing is removed; customized copies are archived. Other existing managed copies are preserved in `Archive/Previous pages/`, including personal writing. Strategy and detailed chart pages remain available.

## Properties and tags

Sports collapses Properties when you open a Sports note, including in restored tabs. If you expand Properties, they stay open until you switch notes or reset preferences.

The dashboard and your homepage embed provide navigation. Overview and guides use **related** properties for connected notes; Plans links to routines and dated sessions. Keep links where they describe a relationship: goal links in routine
properties, a weekly-note link on each day, and dated links in logs and plans.

| Note | Managed properties | Source |
| --- | --- | --- |
| `Analytics/Overview.md` | `related` (Strength, Endurance and Heatmap links) | Detailed chart pages |
| `Goals/<goal_id>.md` | `goal_id`, `category`, `garmin_types` | Goals table and resolved source mappings |
| `Routines/<name>.md` | `targets` (list of goal links) | Part/goal relationships; running and swimming goal mappings |
| `Journal/Days/YYYY-MM-DD.md` | `date`, `week` (weekly-note link) | Entry date and its Monday-start week |
| `Journal/Weeks/YYYY-MM-DD.md` | `week_start`, `week_end`, `program_week`, `phase` | Calendar dates and matching plan week |

Goal categories appear as **Aspiration** or **Maintenance**. Baseline, target, and
test standard remain in the goal body. Empty optional properties are omitted;
for example, a week outside the plan has no program_week or phase.

A routine's properties can look like this:

```yaml
---
targets:
  - "[[Sports/Goals/muscle-up|Muscle-up]]"
  - "[[Sports/Goals/pistol|Pistol squat]]"
tags:
  - sports/planning
  - sports/goals
---
```

Sports uses your configured notes folder in the links. Sync updates the managed
properties from imported data. Change goal mappings and plan metadata in the
workbook; changes to those properties in Obsidian are not written back.
Unrelated custom properties are preserved.

| Shared tag | Pages |
| --- | --- |
| `sports/planning` | Plans, Strategy, routines, weeks |
| `sports/goals` | Plans, goals, routines |
| `sports/training` | Log, days, weeks |
| `sports/analytics` | Overview, Heatmap, Strength, Endurance |
| `sports/guide` | All four guides |
| `sports/running`, `sports/swimming` | Matching routines and goals with those resolved Garmin types |

Use Obsidian's tag pane or search a tag such as `tag:#sports/planning` to find
related notes. Sports refreshes these tag groups on sync, removing stale managed
tags and keeping your custom tags. Use your own tag names for personal grouping.

### Browse weeks and routines

On the first plan import, Sports creates `Structure/Sports.base` if no Base exists.
If your plan has numbered weeks, the new Base opens with **Program weeks**.
It shows planned and actual minutes for each week in order from the start of the plan.
**Program days** lists existing day notes for those weeks through today, newest first.
Each day links to its week. Use **All weeks** and **All days** to browse the full journal.
Without numbered weeks, **Weeks** and **Days** show the full journal directly.

**Routines** links to training goals. **Weekly reviews** shows the **Reviewed** checkbox and four answers for each
program week. Edit these in the week note. Sports copies the answers to note properties and embeds
this view in the plan summary. Existing Bases keep their own views.
To try the new layout, rename `Structure/Sports.base` to `Sports-previous.base`
in the same folder and sync your plan. You can compare the new Base with your
saved views. Check any links that still point to the previous Base.

Enable Obsidian's **Bases** core plugin to use these sortable tables. Only notes
in your current Sports folder are included; backups and the routine index are excluded.

The base reads existing properties and needs no separate sync. Customize its
columns, sorting and filters freely: Sports preserves existing Base views and updates their folder references during migration. Workbook-managed property edits made through
a base are still replaced on sync. Edit the workbook to change those values.

### Embed training in another note

Use the full widget for today, upcoming sessions, and **This week**, **Overview**, and **Log** links:

````markdown
```sports-dashboard
```
````

Enable **Settings → Sports → Display → Show recent training** to include recent results and the seven-day summary.

For just today’s training, without navigation, recent results, or upcoming sessions:

````markdown
```sports-today
```
````

Both render in Reading view and Live Preview. Select a date to open its day note, even when no training is planned or recorded.
Existing `sports-today` blocks now show only today; change them to `sports-dashboard` to keep the full widget.

## Training charts

Exercise comparisons show explicit targets and recorded results, with each unit
kept separate. Day notes include set tables and plan/result charts: accent outlines
show plans; green bars show results. Each plot supports two unit types with independent left and right axes.
Reps/rounds share a count axis; time uses min:ss. A third unit type gets a separate plot.
Exercise order stays unchanged within each plot; heights across different units are not comparable. Row-based tracking uses the configured aggregation
(total by default); individual set values remain available. Partial totals are labelled.

**Overview** combines recorded workbook minutes and unmatched watch minutes in
weekly sport stacks and a sport-share donut. A/B/T/X count as Strength & technique.
A watch recording is excluded from minute totals only when one positive-duration
workbook entry and one recording clearly match on date and recognized sport.
Ambiguous matches stay separate. Source accounting and effort/HR comparisons are
available in collapsed sections.

**Heatmap** shows one column per day. Its height gives the total training minutes, with the longest sport at the bottom. Select a day in the calendar or chart to see its workouts. Empty cells mean no minutes were recorded.

**Strength** groups exercises by their primary movement pattern in the Library.
**Isolation exercises** shows progress for each primary muscle, such as the hamstrings.
If the muscle is missing, the card uses the exercise name. Older plans without
movement patterns may show Pull, Push and Static instead.

Sports compares the best daily value in reps, seconds or metres for the same
variation, unit and recorded added load. Missing load differs from zero. The
median of the latest three comparable days is compared with the preceding three;
with only four or five dates, two days are compared with two. A 5% tolerance is a
display heuristic, not a validated physiological strength-loss threshold.
Conflicting exercise directions give Mixed. Changed or ambiguous loads, results
older than 28 days and insufficient observations leave the conclusion open.
Lower prescribed reps do not automatically imply strength loss. Expand a card
for the contributing values, sample counts, recorded load and latest day note.

Garmin Cal-Intervals remains in strength volume even when imported as HIIT/cardio.
Recorded minutes and heart rate alone do not supply rep-based strength progress.
Exercise difficulties are not ranked or converted into invented strength scores.

Strength's collapsed **Prescription comparisons** uses workbook scores. At 100%,
the scored exercise amount matches its prescription; missing results are omitted.
Session scores and daily summaries use medians, not percentages of goal completion.
The secondary scaled chart plots performance × planned intensity / 100, so the
lines coincide at 100%. Felt effort uses a separate 1–5 scale from planned
intensity's 0–10 scale. The raw comparison uses a 0–200% axis; higher values remain
in point labels. Goal pages keep exercise-specific measurements separate by ID,
unit and load. Missing or ambiguous exercise matches are omitted.

**Endurance** shows suitable recorded endurance activities and their running and
swimming pace/HR trends. Faster pace is higher on the pace axis; HR zones use a
separate axis. Lines connect available measurements. Watch recordings do not
complete manual workbook sessions. See [Scoring and Library](Workbook.md#scoring-and-library)
for workbook calculation inputs.

Charts render locally in Reading view or Live Preview with Sports enabled.
Source mode shows readable code blocks; no external chart service is used.

HR zones use recorded zone times where available. Otherwise Sports estimates
a zone from workout-average heart rate using the four **hr_zone_boundaries**
in Strategy. This describes the average, not a measured time-in-zone distribution.
Planned intensity uses a dashed line with two target ticks; smaller recorded
points sit in front. The dashed line leaves the space between the ticks clear.

## Schedules and calendars

Enable **Show schedule** to include the selected schedule in the dashboard and
weekly notes. It is off by default; changing **Schedule source** enables it.
Choose **Workbook** or **ICS calendar**. The inactive source is
not synchronized or displayed. Recurring entries describe plans, not completions.

### Connect an ICS calendar

In **Settings → Sports → Sources → Schedule**, select **ICS calendar** as the schedule source and add an ICS subscription link from a dedicated training calendar, then select **Sync now**. For Google Calendar, use the calendar’s secret address in iCal format. For Nextcloud, paste the public calendar share link or an ICS subscription/export link. Public calendar share links are converted to ICS exports automatically; private CalDAV URLs requiring login are not supported. HTTPS and `webcal://` links are supported (`webcal` is downloaded over HTTPS).

Calendar events appear in the dashboard, embedded widgets and weekly notes. Refresh uses **Sync on startup** and **Sync interval**. Changes and deletions replace the cached calendar events after a successful download; failed downloads retain the previous cache. ICS is read-only: create, move and delete events in Google Calendar or Nextcloud. It does not mark workouts completed or change the workbook.

Each refresh imports event start dates from the past 30 days through the next 365 days, including recurring events and exceptions. Timed events use the device’s timezone; all-day events retain their calendar date. Multi-day events appear on their starting day. Dates beyond this window require a later refresh. Feeds are limited to 5 MB and recurrence expansion to 50,000 occurrences per refresh.

The subscription URL and imported event details are stored locally in the vault’s plugin data and may be copied by vault sync or backups. Treat a secret subscription link like a password. Requests go directly to the configured calendar provider; no vault data is uploaded. Clear the link and sync to disconnect and remove imported events from generated notes. Generated notes follow the usual edit-protection rules.

### Match calendar plans and watch recordings

Weekly notes, daily notes, the dashboard and embedded widgets group a watch activity inside its scheduled workout tile when the sport is compatible and the recording substantially overlaps the planned time. For example, an 08:00–09:00 swim can contain an 08:10–09:00 Garmin recording. The tile keeps planned minutes and recorded measurements separate. Unmatched activities get their own tiles; equally plausible matches remain separate. All-day events and entries without a duration are not matched automatically.

Matching supports both ICS calendar events and the workbook’s weekly schedule. Links are recalculated from the current source data after refresh; they do not edit the calendar, Garmin records, manual completion, or analytics totals. Several recordings can belong to one planned event, but a recording is shown only once. Existing note edits and reflections keep their usual protections.

### Calendar goal links

Add a line to an event’s description to associate it with a Strategy goal:

```text
goal-id: swimming
```

Use the exact `goal_id` from Strategy, rather than its display title. Multiple goals use `goal-ids: swimming, running`. The event appears on that goal’s page and in routines connected to it through Strategy’s part-to-goal links or Garmin type mapping. For example, a custom goal with Garmin types `swimming` feeds **Routines/Swimming**. These links also help match Garmin recordings when an event has a generic title such as “Morning practice.”

Exact Strategy goal IDs in descriptions also work without a label: `swimming` or `Tsve swimming`. IDs must stand alone, separated by whitespace, commas or semicolons; partial words are not matched. A labelled `goal-id:` takes priority. Only these IDs route calendar events to goals and routines. Event titles and goal display titles can use any language; descriptions without a known ID stay unassigned. Events remain visible in the main calendar regardless. The key line is hidden in workout tiles. On routine and goal pages, matching recordings share the event’s dated table row. Weekly and daily notes keep them inside the event tile.

### Exercise progress on goal pages

In **Strategy → Goals → Exercise groups**, list the relevant groups from Library to choose the exercises shown on a goal page. For example, you can track handstand walks for your handstand goal even when the routine also includes pull-ups.

The chart shows the exercise result first, such as distance in metres. Added weight and assistance are separate choices. Weight series that stay at zero throughout the selected period are hidden.

### Compact sport pages

Routine and goal pages use compact tables. **Recurring schedule** lists each calendar series once with its weekdays, time and recurrence. **Dated sessions** contains one-off events, moved occurrences, and recorded sessions; a linked Garmin recording stays on its planned event’s row. Unrecorded recurring occurrences are not repeated as dated rows. Weekly and daily notes retain their workout tiles.

## Garmin activity sync

On desktop, select **Settings → Sports → Sources → Smartwatch**, choose **Garmin** as device, then select **Connect Garmin**. Sign in with your
Garmin email and password, then enter the verification code if requested. No Python,
terminal commands or separate installation are required. This connection is experimental
until sign-in, MFA and token refresh have been checked with a live account.

Connecting explicitly enables network access to Garmin and starts an activity import.
Passwords and verification codes are held only in the sign-in dialog and are never
saved. Session tokens are saved through Obsidian's secret storage, separately from
plugin settings and generated notes. Obsidian 1.11.4 or later is required.

The bundled [garminconnect-js](https://github.com/DynamicsNinja/garminconnect-js)
client uses unofficial Garmin Connect endpoints. It also downloads public OAuth
application keys from `https://thegarth.s3.amazonaws.com/oauth_consumer.json`; no
credentials or activity data are sent to that host. This is JSON data, not remote
executable code. Garmin can change these endpoints or limit sign-ins. This feature
currently supports Garmin accounts on garmin.com, not garmin.cn.

Set **Garmin history start** to the first date to import. The initial default is 90
days ago. While Obsidian runs, automatic sync checks Garmin at most once an hour,
using the configured sync timer. **Sync now** requests an immediate refresh.
Garmin refreshes independently when workbook import fails or no workbook is selected.

Activity ID, local date/time, name, type, duration, distance, average heart
rate and heart-rate zone summaries are cached in the vault's plugin data and shown in **Log**, weekly notes and the
dashboard. No GPS routes or complete account responses are retained. Activities use
Garmin's local start time; GMT-only records use the plan's timezone, or your local
timezone without a plan. Garmin records never mark manual sessions complete.

Each successful refresh replaces the selected date range, so activity edits and
deletions do not create duplicates. On failure the previous snapshot remains visible
with a warning. **Disconnect** clears the saved tokens and stops Garmin requests;
cached activities remain available. **Clear cached data** removes the imported
activity cache while keeping connection settings. Generated notes and reflections
keep their existing edit protection.

### Optional Garmin Coach plans

Enable **Show Garmin Coach plans** to include published adaptive Coach workout
summaries for the next 28 days in Plans. This is off by default and
still needs live-account verification. Full workout steps, self-scheduled workouts,
and static training plans are excluded. Check Garmin Connect for the current prescription.
Failed refreshes retain cached summaries with a warning. Turning the setting off
stops Coach requests; disconnecting stops all Garmin requests.

## Google Health activity sync

Workouts recorded in Google Health, for example from a Fitbit or Pixel Watch, come
through your Google account. First set up the Google Health app on your phone with
that account. Then, on desktop, select
**Settings → Sports → Sources → Smartwatch**, choose **Google Health** as device, then select **Connect Google Health** and sign in to
Google in your browser. Sports only asks to read your activity and fitness data.

Sign-in tokens are kept in Obsidian's secret storage, separately from plugin settings
and notes. Sports requests workouts from Google at most once an hour, from
**Google Health history start** (90 days ago by default). It keeps the start time, sport,
name, active duration, distance and average heart rate; routes are never requested.
**Disconnect** removes the saved sign-in; cached activities stay until you clear them.

While the Google app is in testing, only invited accounts can connect, and Google asks
you to sign in again every 7 days. See the [privacy policy](https://sports.trainvent.com/privacy/) for details.

## Workout files (Apple Watch and other watches)

Apple Watch and most other watches can't connect directly, but they can save
workouts as FIT, TCX or GPX files. Keep those files in a shared cloud folder
and paste its share link into **Cloud folder** under **Settings → Sports → Sources → Smartwatch**
after choosing **Apple Watch and others** as device. Subfolders are included.

For Apple Watch, the iPhone app HealthFit can save each new workout automatically to Dropbox.
In Dropbox, share the folder HealthFit saves to and copy its link. The link must allow
downloads without a login or password. Google Drive, OneDrive and iCloud Drive links
don't work, because their folders can't be downloaded without signing in.
Polar, Suunto, Coros, Wahoo and Strava offer similar exports.

On desktop, Sports downloads the folder at most once an hour and reads the files in memory;
nothing is written to your vault. Sports keeps the start time, sport, duration,
distance and average heart rate; routes and individual track points are never kept.
Heart-rate zones aren't imported from files. Workouts stay imported after you delete
their files from the shared folder, so you can remove old files to keep the download
small. The folder download is limited to 100 MB. Activities appear wherever other watch
activities do: in Log, day and week notes, routines, charts and the dashboard.
If the same workout comes from Garmin and from a file, or from two files, it's shown once.
Files that can't be read are skipped with a warning; other activities stay visible.

## Finish or restore a plan

In the final plan week, select **Finish plan** in the dashboard calendar or run
the command. Sports creates and opens `Summary.md` with the **Weekly reviews** table, totals and six recap
prompts. Write your answers below the headings. Sports syncs them with **Plan recap**
on the **Review** or **Strategy** sheet, depending on your workbook template.
Completing the last workout does not open a popup.

Select **Archive plan** at the bottom of the summary. Sports syncs the recap once more
before moving the notes. Resolve conflicting answers first; locks and transfer
errors stop the move. Read-only shares keep the summary in the notes. This is
not a full refresh of every source: sync new training data before archiving.

The destination defaults
to `Archive/<plan name>` and can be changed. **Finish and move notes** moves the
current notes there (including managed notes moved elsewhere in the vault), disconnects the workbook, and clears the active plan.

Each finished folder includes `settings.md`, which keeps its original workbook
link, sheet names, imported plan, and generated-note baselines. These saved plans
are separate from the 10 rotating recovery copies and do not expire automatically.
The workbook itself, watch connections, and plugin preferences are retained.

When no workbook is active, select **Settings → Sports → Sources → Workbook → Setup → Restore from folder**.
You can also run **Sports: Restore from folder** from the command palette. Enter the archived folder
and select **Read saved plan**. You can copy its workbook link without restoring: click the link field to select it, then use Ctrl+C (Cmd+C on macOS).
**Restore plan** moves the notes back and restores the saved plan and link.
After a successful restore, Sports removes `settings.md` using your Obsidian deletion preferences. Archiving the plan again creates a fresh copy.
Finish any active plan first; existing destination folders are never overwritten.
Workbook sync stays paused until you select **Sync now**, so you can inspect or
replace the recovered link first. Calendar and watch sync continue during this pause and after archiving a plan. To start a new plan instead, select a workbook.

For cloud downloads, sync timing, and recovery, see [Troubleshooting](Troubleshooting.md).
