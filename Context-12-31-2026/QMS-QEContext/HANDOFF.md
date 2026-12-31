# Handoff note: QMS Quality Events

Written 2026-12-28, to continue in another chat or on another computer. It holds only what is not in the other files yet. Delete it once its pending parts are done.

**Read first, in this order:** `CLAUDE.md` (working rules and pitfalls), the saved notes (memory), this file, `docs/Roadmap.md`, and the last entries and "Current state summary" of `docs/Documentation.md`.

---

## 1. Where things stand

- **Last change: complaint trends (VER-1151).** Built in `src/QMS_QualityEvents.aspx`. The logic checks pass. The user has **not tested it** on the dev site, and it is **not documented**. Test steps in section 2, documentation text in section 3.
- **Everything before it** (up to Change 136, confirmations in the app's own window) is tested by the user and documented.
- **Next Change number:** 137, reserved for the trends (section 3).

### Files and branches

- The work is in the worktree `.claude/worktrees/repository-identification-6e9219` (branch `claude/repository-identification-6e9219`), all uncommitted there by design. The user copies the files to the main folder and commits them on `feature/VER-1091-functionality-features`.
- On 2026-12-28 that feature branch existed only on the user's computer: GitHub had only `main`, 129 commits behind.
- Not on the feature branch yet:
  - `src/QMS_QualityEvents.aspx`: the trends. The branch has the page as it was just before them.
  - 9 files in `docs/Form_Specs/`: the worktree has the newer ones (updated 2026-12-23 with the lab's answers); the branch still has the July originals. They are Improvement, Corrective Action Plan, Audit Notification, Audit Checklist, Audit Report, Audit Program, Management Review, `PlatformValidation_DataIntegrity_v01.md` and `README_FormSpecs_Index.md`.
  - `CLAUDE.md`, `docs/Meeting_Minutes_QA_Requests.md` and `docs/Meeting_Minutes_QA_Requests_2026-12-18.md`: only in the worktree.

---

## 2. Test the trends (VER-1151)

**What it is:** a Trends sub-tab in Complaints. It counts a period's complaints and feedback by category, company, channel, outcome and escalation, next to the previous period, and raises an improvement from a trend. No SharePoint changes are needed.

**Before starting:** upload `src/QMS_QualityEvents.aspx` to the dev site's `SiteAssets`. About 10 varied complaints are enough. New complaints get today's date, so to fill an earlier period change `ReceivedDate` on a few in SharePoint, then reload the page.

1. **Sub-tabs.** Open Complaints: the table shows as before. Open Trends and go back.
   - Then open Audits and switch between Audits and Programme. Each tab must switch only its own panels.
2. **Period.** Switch between Quarter, Half-year and Year, and choose an earlier period in "Which one".
   - The columns show the chosen period, the one before it and the change.
   - The current period says it has not ended.
3. **Totals.** Compare the total with the Complaints table filtered to the same dates.
   - They match except for cancelled records, which Trends leaves out and mentions under the totals.
4. **Records.** Switch between complaints and feedback, only complaints, and only feedback.
   - "By complaint category" is hidden for feedback alone, since feedback has no category.
5. **Company names.** Have two complaints from the same company written differently, for example "Acme, Inc." and "ACME Inc".
   - They count as one company.
6. **Records behind a count.** Click a category, then one of its complaints.
   - The list opens under the row, newest first, and the link opens the record. Clicking the name again closes the list.
7. **Recurring.** Have 4 complaints of the same category in one period.
   - The category shows "Recurring". With 3 it does not.
8. **Raise an improvement.** On a category or company with 2 or more records, click "Raise improvement from this trend".
   - The form opens with the idea, the description (count, period and record IDs), Source "Feedback Trend Analysis" and the theme filled in.
   - Choose the impact and save. The improvement opens.
   - Back in Trends, the same category lists it under "Improvements already raised".
   - With only 1 record the button does not show.
9. **The other linked records still work.** This change moved the code that fills a form from a record. Open a complaint at Closing and click Raise Improvement (or Create Corrective Action from an NCW).
   - The form opens filled in and with the blue "Linked to" notice. Cancel goes back to the record.

---

## 3. Documentation to add once it is tested

Add these only after the user says it works. If something changes during testing, change the text first. `docs/Documentation.md` keeps CRLF line endings; the other files use LF. No em dashes.

### 3.1 `docs/Documentation.md`, before "## Current state summary"

```markdown
### Change 137: Complaint and feedback trends

**Problem:** ISO 17025 (8.6.2) asks the lab to analyse its feedback and use it to improve. The app could raise an improvement from one complaint, but gave no way to see what repeats across them.

**Fix:** the Complaints tab has two sub-tabs, Complaints and Trends. Trends counts the records received in a quarter, half-year or year, next to the previous period and the change between them (`renderTrends()`, with the breakdowns in `TREND_BY`):

- **Breakdowns:** by complaint category, company (the first 10, or all), channel, outcome and escalation to NCW or CA, for complaints, feedback or both.
- **What counts:** records by their date received. Cancelled ones are left out, since many are duplicates, and their number is shown. Company names that differ only in capitals, accents, commas, periods or spaces count as one.
- **Recurring:** a category or company with 4 or more records in the period is marked (`TREND_MIN`, the number proposed to QA for recurrent complaints, pending their answer).
- **Records:** clicking a name lists its records, each with a link.
- **Raise improvement from this trend:** on a category or company with 2 or more records, opens the improvement form with its idea, description (the count, both periods and the record IDs), source "Feedback Trend Analysis" and theme filled in. The improvements already raised for that theme are listed there.

**Not done in this change:** a recurring category or company is only marked, it does not create an NCW. Feedback has no topic to be grouped by. The Management Review's inputs keep their own counts. Who reviews the trends and how often is not recorded; the improvement raised is the evidence of the review.

---
```

### 3.2 `docs/Documentation.md`, in "Current state summary", after the **Tables** line

```markdown
- **Trends:** the Complaints tab's Trends sub-tab compares a period's complaints and feedback with the previous one, by category, company, channel, outcome and escalation, marks what recurs, lists the records behind each count and raises an improvement from a trend.
```

### 3.3 `CLAUDE.md`, under Gotchas, after the **Audits tab** note

```markdown
- **Complaint trends:** the Trends sub-tab of Complaints (`s-trends`, `renderTrends()`, redrawn by `renderOps()`), with its choices in `TREND`. `TREND_BY` holds the breakdowns: `of(item, row)` gives the names a record counts under, and `theme` makes one able to recur and to raise an improvement. `trendRecords()` leaves out cancelled records and `trendKey()` joins company names written differently. `TREND_MIN` waits for QA. A trend's improvement is recognized by its Source and `FeedbackTheme`. `openFilledForm()` opens a creation form with values, and is shared with the linked records. A `.subtab` click switches only the panels of its own `.subtabs`.
```

### 3.4 `docs/Roadmap.md`

- **Step 5, Management Review:** in "Still to do", remove "and the complaint trend analysis (8.6.2)", leaving "Raise DCR from an output, and escalation of overdue actions" at the end of the list.
- **"Where it stands":** add this line after the one on Management Review:

```markdown
- The Complaints tab has a Trends sub-tab (8.6.2): a period's complaints and feedback against the previous one, with improvements raised from a trend. The number that counts as recurring waits for QA.
```

### 3.5 Linear

The user updates Linear. VER-1151 goes to In Review, with a comment saying what was built and that the recurring number (4) waits for QA.

---

## 4. What to work on next

Titles and statuses as in Linear on 2026-12-28 (project "QMS - Quality Events", team "Vertex IT Team").

**Can be done now, in this order:**

1. VER-1338 Responsive QMS - QE design: the tables as cards on narrow screens.
2. VER-1122 Views under the lookup limit: the user does it in SharePoint; Claude lists which columns to remove from each view.

**Waiting for QA's answers** (a meeting with QA was expected the week of 2026-12-28):

- VER-1118 Make "Next Assessment" KPI card live
- VER-1119 Make the Clause and forms-records strip values live
- VER-1150 Tracking register views and export
- VER-1152 Limit people picker results. The user decided to limit no picker until QA answers.
- VER-1155 Limit record picker options
- VER-1195 Flow to generate signed Management Review minutes
- VER-1206 Evidence and description on each action item
- VER-1356 Unscheduled audits
- VER-1359 Director's approval of improvements above a budget. QA's latest answer replaces the budget with High impact, scope change or new service.
- VER-1360 Sample Receiving and Document Specialist roles
- VER-1361 Management review minutes in the lab's format
- VER-1362 Tracking logs' columns (FE QP12.02, FE QP13.01, FE QP15.02)
- VER-1376 Impartiality check on every process
- VER-1456 Deferred improvements go back to review

**On hold for another reason:**

- VER-1144 Export to CSV or Excel button: after the processes are settled.
- VER-1169 Hard lock record editing: better after the QA meeting.
- VER-1176 Create remaining linked actions: waits for Document Control.
- VER-1194 Flow to fill Management Review inputs from the lists: adds little now, since the page already fills them.
- VER-1365 to VER-1369 and VER-1384: ideas. Compare VER-1367 (Customer feedback trends) and VER-1365 (Automatic NC after recurring complaints) with what the trends already do before starting either.
- The go-live test protocol (IQ / OQ / PQ) has no issue yet.

---

## 5. Questions still open for QA

The full list is in the saved note `lab-questions-sent.md` and in section 4 of the 2026-12-18 minutes. Check both before drafting a question, so none is asked twice. These came up with the trends (given to the user in chat, not confirmed as sent):

- **Recurrent complaints:** is 4 the right number, and in what period? What makes two complaints "the same": category, client or both? The SOP asks for them to be investigated as nonconforming work: should the app raise the NCW or only warn?
- **Feedback topics:** should feedback have its own topics, so it can be grouped too?
- **Trend review:** who does it, and how often?

**Also pending from QA:** comparing the loaded ISO clauses with the standard before the first real audit.

---

## 6. Other loose ends

- **Not tested by the user:** correcting only a grid row with the Correct button (no other field). Its log row in `LS_QE_Signatures` should have `ItemVersion` "n/a", and the step should not show as edited after signing.
- **ISO clauses script** (`load_iso_clauses.js`): it has to be run on the production site. It is in the scratchpad's `iso` folder and contains the standard's text, so it never goes in the repository.
- **Move of Sample Management to Azure SQL:** checked on 2026-12-28. This app does not read or write any of its 14 lists; it only stores sample IDs and report numbers as typed text. Review later, nothing to change now.

---

## 7. The test scripts

They are not in the repository. On the original computer they are in `C:\Users\abner\AppData\Local\Temp\claude\s\821246471912\scratchpad`, a temporary folder, so copy it somewhere safe. They need Node.js and Python.

- `run_sims.py`: checks the page's line endings, ASCII and syntax, and runs every `sim_*.js` except `sim_crep*`. Run it from the project folder after every change to the page, with the path to where the scripts are:

```powershell
python "<scripts folder>\run_sims.py" src\QMS_QualityEvents.aspx
```

- `sim_trends.js`: the checks for the trends. `minidom.js` is the small page simulation some of the scripts share.
- `sim_crep*.js`: the complaint closing report. They are run on their own, only when that report changes. Each takes more arguments than the page (the scripts folder, and for `sim_crep.js` also the logo and a folder with pdfmake installed): see the `process.argv` lines at the top of each.
- `before_*.aspx`: the page before each change. `before_1151.aspx` is the one before the trends.
