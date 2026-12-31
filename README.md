<img align="right" src="assets/LeLogo_white.svg" alt="Trainvent logo" width="64" height="64">

[Create your own training plan in the browser](Create-training-plan.md)

## Sports

Workbook generation and integration, the Custom Workout Flow specification, Sports Base views, related plugin features, tooling, the English CLI sandbox simulation, tests and documentation were created or revised with AI assistance from OpenAI.

<p><strong>Your training. Your progress. Your Obsidian vault.</strong></p>

<p>Plan in a spreadsheet. Track your workouts. Make every week count.</p>

<p>
  <a href="https://obsidian.md/">
    <img src="https://img.shields.io/badge/Obsidian-1.11.4%2B-7C3AED?style=flat-square&amp;logo=obsidian&amp;logoColor=white" alt="Obsidian 1.11.4 or later">
  </a>
  <a href="https://github.com/trainvent/obsidian-sports-plugin-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/trainvent/obsidian-sports-plugin-releases?style=flat-square&amp;color=16A085&amp;label=release" alt="Latest release">
  </a>
  <a href="#guides">
    <img src="https://img.shields.io/badge/notes-Markdown-374151?style=flat-square" alt="Markdown notes">
  </a>
</p>

<p>
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="#get-started">Get started</a> &nbsp;·&nbsp;
  <a href="#guides">Guides</a> &nbsp;·&nbsp;
  <a href="#optional-connections">Connections</a> &nbsp;·&nbsp;
  <a href="#help-and-support">Get help</a> &nbsp;·&nbsp;
  <a href="README.de.md">Deutsch</a>
</p>

<p>Built by <a href="https://github.com/trainvent">Trainvent</a></p>

---

Sports connects your **training plans, workout results, calendars, and watch
recordings** in one Obsidian dashboard, with linked notes for goals, progress,
and weekly reflections. Review weekly training volume, a sport-minute breakdown,
and a daily activity heatmap; follow comparable exercise results on goal pages. Bring an XLSX or ODS workbook and make it your own—from
calisthenics and street workout to running, swimming, and other sports.

Sports keeps its selected language when Obsidian's language changes. Use the
**Adapt to …** button in **Settings → Sports → Sources** to update the Sports
interface and notes. Existing vaults choose their language there once after this update.
The catalog and workbook downloads follow Obsidian by default. Override this under
**Settings → Sports → Advanced → Workbook language**.

## Install

Sports is available in Obsidian's community plugins directory.

1. Open **Settings → Community plugins → Browse**.
2. Search for **Sports**, select **Install**, then **Enable**.
3. Open **Settings → Sports** to set up your workbook, calendar, or watch.

Requires **Obsidian 1.11.4 or later** on desktop. Mobile is not supported.
Garmin integration is experimental and uses unofficial endpoints.

## What you can do

- **Plan:** connect goals, training parts, weekly targets, and dated sessions.
- **Record:** enter sets, time, rounds, added weight, and other measurements in your workbook.
- **Review:** compare plans and results, follow training trends, and write weekly reflections.
- **Combine sources:** see workbook sessions, recurring activities, calendar events, and watch recordings (Garmin, Google Health, workout files) together.
- **Keep your notes:** browse ordinary Markdown files with space for your own commentary.
- Open a new [Sports Base](Using-Sports.md#browse-weeks-and-routines) to browse program weeks and days or switch to the full journal.

Plans and results flow **workbook → Obsidian**: edit them in your spreadsheet and
write reflections in Obsidian. Weekly reviews and the final plan recap sync both ways
on editable Nextcloud shares. Catalog plans and both manual formats keep both tables in **Review**.
Older workbooks can use **Weekly** and **Strategy → Plan recap**.
Sports changes only the review and recap cells; plans and recorded results stay in the workbook.
Charts render locally without another community plugin or chart service.

## Get started

Select **Connect workbook** on an empty dashboard to open Sports settings with
**Workbook** expanded and the cloud-link field focused. Setup and later changes
use the same controls.

For a guided plan, open **Settings → Sports → Sources → Workbook → Setup**.
Select **Create a training plan → Open catalog**.
The download button beside it saves the [short guide](Create-training-plan.md).
The catalog processes your file locally in the browser. After generating the diary, continue at step 4 below.

1. To adapt a spreadsheet directly, select **Setup → Create manually → Workbook guide → Open guide**. Read
   [Workbook.md](Workbook.md) before adapting a file; **Open guide** shows it on
   [sports.trainvent.com/docs](https://sports.trainvent.com/docs/), and **Download** saves it as a file.
2. Under **Create manually**, download the XLSX or ODS
   **Blank template** to build your own plan or **Example workbook** to learn from a filled plan.
3. Use the guide to fill or adapt the file to your goals, availability, equipment,
   and preferred activities. You can do this yourself or give the file and guide
   to your chatbot. Leave **Done** empty for future sessions.
4. Upload the completed file to Nextcloud or another service with an HTTPS
   download link. Paste it into **Cloud file**; add the **Share password** if the share has one.
   Keep the sheet mappings under **Sheets** and **Schedule** at **Strategy**, **Daily**,
   **Weekly**, and **Recurring**. Sports recognizes **Review** automatically in current files. **Recurring** is optional.
5. Select the sync icon at the top of **Sources**, then run **Sports: Open dashboard**
   from the command palette or the ribbon.
6. Record training in the workbook, recalculate and save if it uses formulas,
   then sync again.
7. **Optional: use [Calcrow](https://calcrow.com/) for everyday Daily-sheet edits.**
   Calcrow is made by Trainvent. Save changes to the cloud workbook before syncing Sports.

## Add training to your dashboard

For today’s training, upcoming sessions, and links to This week, Overview, and Log:

````markdown
```sports-dashboard
```
````

For today’s training only:

````markdown
```sports-today
```
````

Both work in Reading view and Live Preview. Select the date to open its day note,
even on a day without training. Existing `sports-today` blocks now show only today;
use `sports-dashboard` to keep the full widget. See [embed options](Using-Sports.md#embed-training-in-another-note).

## Guides

| Guide | Use it for |
| --- | --- |
| [Workbook](Workbook.md) | Fill the template, define goals and sheets, configure scoring, validate a plan |
| [Tracking](Tracking.md) | Record workouts, handle completion and weights, customize Daily layouts |
| [Using Sports](Using-Sports.md) | Navigate notes, read charts, connect calendars and watches, finish or restore plans |
| [Troubleshooting](Troubleshooting.md) | Cloud links, sync timing, missing data, note conflicts, and recovery |

The guides are also on [sports.trainvent.com/docs](https://sports.trainvent.com/docs/). Open the
workbook guide in settings or any guide from the command palette. Guide notes from earlier versions
stay in your vault as your own notes; Sports no longer updates them.

| Starting point | XLSX | ODS |
| --- | --- | --- |
| Blank template | [XLSX](templates/Training-Template.xlsx) | [ODS](templates/Training-Template.ods) |
| Example plan | [XLSX](templates/Training-Example.xlsx) | [ODS](templates/Training-Example.ods) |

These are standalone files. They include **Daily**, **Calculations** and **Review**. The example has 48 sessions over 12 weeks, 30 exercises and no completed workouts. Try the [two-minute check](Workbook.md#test-the-example-in-two-minutes) on a copy. The gear beside **Blank template** in Sports lets you include **Recurring**. For a diary sized to your own plan, start with the [catalog starter](Create-training-plan.md).

The files linked here use kilograms. To use pounds, create an XLSX in Sports
and choose **Pounds (lb)**.

## Optional connections

- **Garmin:** connect under **Sources → Smartwatch → Garmin** to import recorded activities. This can run
  without a workbook. See [Garmin activity sync](Using-Sports.md#garmin-activity-sync)
  for setup, stored data, and the experimental Coach option.
- **Google Health (Fitbit, Pixel Watch):** connect under **Sources → Smartwatch → Google Health** with your Google account. See
  [Google Health activity sync](Using-Sports.md#google-health-activity-sync).
- **Apple Watch and other watches:** save workouts as FIT, TCX or GPX files to a shared cloud folder,
  for example with HealthFit and Dropbox, and paste its link into **Cloud folder** under **Sources → Smartwatch → Apple Watch and others**. See [Workout files](Using-Sports.md#workout-files-apple-watch-and-other-watches).
- **Calendar:** select **ICS calendar** under **Sources → Schedule** for a Google Calendar,
  Nextcloud, or other ICS training feed. See [Schedules and calendars](Using-Sports.md#schedules-and-calendars).

## Finish a plan

In the final week, select **Finish plan** in the dashboard calendar. In `Summary.md`,
check the weekly reviews and **Reviewed** boxes, then answer the six recap questions.
Select **Archive plan** at the bottom of the summary and choose a folder.
Sports syncs the recap again before moving the notes together. A lock or failed
transfer stops the move. With a read-only link your answers stay in the notes.
If both copies changed, Sports asks which answers to keep before archiving.

## Current limits

- Desktop only, with one active workbook plan. Finish the current plan before starting or restoring another.
- Workbook write-back covers weekly reviews and plan recap answers on editable Nextcloud shares.
- No watch workout uploads, calendar write-back, or automatic coaching.
- Sheet names are configurable; arbitrary column mapping and import previews are not available.
- Recurring activities use a weekly schedule; per-occurrence edits and schedule-timezone conversion are not implemented.
- Completed sessions and their linked workout definitions are protected. Removed completed sessions remain cached; removed unfinished rows leave the active plan.
- Generated-note conflicts require manual recovery; there is no conflict-resolution interface.

Development is maintained in a separate private repository.

## Privacy

External requests start after you add a cloud file, select an ICS
calendar with a subscription link, add a cloud folder, or connect Garmin or Google Health. Google Health data is read from Google's
Health API (`health.googleapis.com`) with read-only access to activity and fitness data. Cloud folder syncs download only the configured HTTPS source and never upload to or edit it.
Cloud file sync downloads the workbook; when its Nextcloud share allows editing, Sports also uploads it
with only weekly review cells or plan recap answers changed. A share password is kept in Obsidian's secret storage. Share URLs are saved in plugin settings and may grant access to
anyone with the link. The generated template is offered as a browser download;
the plugin does not read or write files outside the vault.

Imported training data, sync preferences, and generated-block baselines are stored
in vault-local plugin settings. These may travel with your vault sync provider.
Generated notes and guides are written through Obsidian's vault API.
If a note is missing, Sports checks cached properties in the configured notes folder
and its standard Sports subfolders. It also checks the active note and notes you open
while a match is missing. Recovery requires matching `sports_folder`, `sports_id` and
`sports_uid`. It never lists the whole vault or reads note contents to find a match.
Sports does not read or write the system clipboard.
Finished-plan `settings.md` files retain the workbook link, imported plan, and
generated-section baselines in the archive folder. Recovery copies retain full
note contents in hidden plugin storage. These files may travel with vault sync
or backups; remove private links and training data before sharing them.
Garmin and Google Health tokens use Obsidian secret storage; credentials are never saved.
See the full [privacy policy](https://sports.trainvent.com/privacy/) and the [Sports homepage](https://sports.trainvent.com/). No
telemetry is collected. **Settings → Contact** has a link to [GitHub Sponsors](https://github.com/sponsors/leonmarq); there are no other ads. Plugin settings and compiled output are excluded from
version control.

## License and attribution

Based on the [Obsidian sample plugin](https://github.com/obsidianmd/obsidian-sample-plugin).
The original copyright notice and 0-BSD license are retained in [LICENSE](LICENSE).
Bundled dependency licenses and attribution are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
and included in the distributed `main.js`, including fflate, read-excel-file, its
saxen-derived parser, worker-f, garminconnect-js, and ical.js.

## Help and support

[Report an issue](https://github.com/trainvent/obsidian-sports-plugin-releases/issues) with
your Obsidian and Sports versions, the error, and steps to reproduce it. Remove
private share links, credentials, and personal training data from attachments.
You can also use [Trainvent support](https://next.trainvent.com/en/software-support/?app=obsidian-sports)
or [sponsor development](https://github.com/sponsors/leonmarq).
