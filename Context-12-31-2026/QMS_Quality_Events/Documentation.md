# Quality Events Platform (QMS) v5.2 (SharePoint Online)

**Primary file:** `QMS_QualityEvents.aspx`
**System:** Quality Events Platform (QMS), ISO/IEC 17025:2017
**Hosting:** SharePoint Online, intended for **SiteAssets** deployment (also works from Site Pages)
**Sibling app:** Document Control (`QMS_Platform.aspx`, separate repository). The two apps are independent pages, and there is deliberately **no link between them**.
**Last updated:** December 17, 2026

This document describes what the Quality Events page _actually does today_. It was split out of the original single-page `QMS_Platform.aspx` on October 21, 2026. This change log starts at the split; changes made before it are in the Document Control repository's own `Documentation.md`, which numbers them separately. For what is left to build, see `Roadmap.md`; for the target data model, see `SharePoint_List_Schema_v01.md`.

---

## Current build state

The page reads **live SharePoint lists only**; there is no embedded seed data. On load it resolves the site URL, fetches a request digest, and reads every list in `LIST_MAP`. An empty list shows as empty ("No records yet." in its table, 0 on the dashboard). A list that is missing or unreachable also shows as empty, with a console warning and an on-page alert naming it. If SharePoint can't be reached at all, an alert says the records could not be loaded. A load with no problems shows no message. `DATA_SOURCE[key]` is `'sp'` when the list loaded (even if empty) and `'none'` when it did not. Renderers only ever call `SP.items(name)`.

**All 7 quality-event forms (Complaints, Nonconforming Work, Corrective Actions, Risks & Opportunities, Improvement, Audits, Management Review) write to SharePoint when reachable**, each with client-side sequential ID generation (`nextSequenceId()`) and the form kept open with its answers if the write fails (opened without SharePoint, the page keeps records in the current session only). The emails and daily reminders are sent by Power Automate flows that read what the page writes (see `Power_Automate_Flows.md`).

---

## What this page does

**9 tabs** (`data-tab`), all visible:

- **Dashboard:** 6 KPI cards (`renderDashboard()`): Open NCW, Open CAPAs, Open Complaints (top row of 3) and Open Risks & Opportunities, Open Improvements, Next Assessment (bottom row of 3, same size as the top row). The five count cards show records whose status is not an end state (`openItems()`, see Change 6); their second line is the card's description plus the year's total, open or not (for example "Nonconformances · 12 this year"). Each card renders background art from `SiteAssets/QMS_DashboardImages/<slug>.svg` over a white base, plus a small category icon from the `brand-icons.svg` sprite; if an image fails to load the card falls back to plain white with just the icon. Above the count cards, a My Work card says what is waiting for the user (see Change 64). Below the cards: a documentation-coverage strip (`docStats`: procedures, forms/records, ISO clause areas, process steps), a static compliance-statement paragraph, a Management Review card read from the reviews (see Change 56), and a Recent Activity feed (`recentActivity()`): up to 6 records changed in the last 30 days across the six lists, newest first, each with a status-colored dot, the record ID in bold ("Complaint **CMP26004** logged.", or "updated, now" plus its current status when it changed after creation) and a relative time. The Forms & Records count (`86`, also used in the compliance text) and the ISO clause count (`20 / 20`) are hardcoded in `renderDashboard()`, since neither has a list behind it. The **Next Assessment** value (`May 2026`) is hardcoded. Above the cards, an attention banner (`renderBanner()`) shows one pill per group, each opening its tab: open records past their due date (one pill per list), complaints still "New" 5 or more days after they were received, CAPAs in "Verification", and audits starting in the next 30 days. Its headline ("N items need attention") counts each record once, and the banner is hidden when nothing applies.
- **My Work:** the records and open items waiting for the signed-in user, and for the Laboratory Director the whole lab's open work (see Changes 64 and 70).
- **Complaints, Nonconforming Work, Corrective Actions, Risks & Opportunities, Improvement, Audits, Management Review:** each has its own tab with a table (`renderOps()`) and a data-entry modal that writes to SharePoint. Above each table, a Search & Filter panel has a search box and filters (see Changes 20 and 21). Tables list records newest first, 10 at a time, with a Load More button (see Change 19); the ID and Date headers sort the table (see Change 22). Clicking a row (or pressing Enter on it) opens the record in the record view (`openRecord()`, see Change 17), where its steps are filled in and submitted (see Change 29). Audits has Audits and Programme sub-tabs, and an audit's checklist and report open from it (see Changes 50 to 54). The Improvement form's `Source` field conditionally shows the complaint picker or the feedback-theme field.

**Not present:** anything from Document Control (register, SOP viewer, change requests), which lives in the other app. The page only reads its register, process steps and change requests, for the documentation strip and a corrective action's change request picker. The **Pending DCRs** card was removed from the dashboard for that reason.

---

## Deployment (SharePoint Online)

- **Recommended location:** upload `QMS_QualityEvents.aspx` to the site's `SiteAssets` library, matching the other apps on the site.
- **Dashboard card images:** upload the 7 SVGs to `SiteAssets/QMS_DashboardImages/`: `open-ncw`, `open-capas`, `customer-complaints`, `risk-and-opportunities`, `improvements`, `pending-dcrs`, `next-assesment` (that last spelling is intentional and must match the code). `pending-dcrs.svg` is no longer used by this app.
- **Shared assets:** `SiteAssets/brand-icons.svg` (icon sprite) and the two logo files, fetched at runtime. No local fallback exists for the icon sprite, so if it fails to load, all icons break.
- **Closing report:** the complaint report's logo is `SiteAssets/Logo_Vertex_Full_transparent.png` (without it the report has no logo). Its PDF library and font come from `cdnjs.cloudflare.com` and `cdn.jsdelivr.net`, so the lab's network must allow both. Without the library no report can be made; without the font it uses another one.
- **How it resolves the site:** `resolveSiteUrl()` tries `_spPageContextInfo.webAbsoluteUrl`, then strips `/SiteAssets` or `/SitePages` from the page URL, then falls back to `location.origin`.

---

## SharePoint lists used (REST)

| Key          | SharePoint list                  | Used for                                       | Status                                                        |
| ------------ | -------------------------------- | ---------------------------------------------- | ------------------------------------------------------------- |
| `complaints` | `LS_QP1201r01_Complaints`        | Complaints tab, Improvement's complaint picker | Read + **live create and step updates** (`saveComplaint`)                      |
| `ncw`        | `LS_QP1301r01_NonconformingWork` | Nonconforming Work                             | Read + **live create and step updates** (`saveNCW`)                            |
| `ca`         | `LS_QP1601r01_CorrectiveActions` | Corrective Actions                             | Read + **live create and step updates** (`saveCA`)                             |
| `risks`      | `LS_QP1501r01_ActionPlans`       | Risks & Opportunities                          | Read + **live create and step updates** (`saveRisk`)                           |
| `ofi`        | `LS_QP1503r01_Improvement`       | Improvement                                    | Read + **live create and step updates** (`saveOFI`)                            |
| `audits`     | `LS_QP1701r01_AuditNotification` | Audits                                         | Read (Notification list only) + **live create and step updates** (`saveAudit`) |
| `register`   | `LS_QP1401r01_DocumentRegister`  | Dashboard doc-stats strip and compliance text  | **Read only**, owned by Document Control                      |
| `steps`      | `LS_SOPProcessSteps`             | Dashboard doc-stats strip (count only)         | Read only, owned by Document Control                          |
| `dcr`        | `LS_QP1402r01_ChangeRequests`    | A corrective action's Document Change Request picker | **Read only**, owned by Document Control                      |
| _(users)_    | `LS_QE_Users`                    | People pickers, header position and roles, step owners | Read only                                              |
| _(signatures)_ | `LS_QE_Signatures`             | Signature log of the sign-off steps            | Read + **live create** (one row per signature)                |
| _(child)_    | `LS_QP1601r01a_Participants`, `LS_QP1601r01b_ActionItems`, `LS_QP1601r01c_EffectivenessControls` | Corrective Actions grids | Read + **live create, update, delete** |
| _(child)_    | `LS_QP1501r01a_ImpactAssessment`, `LS_QP1501r01b_Deliverables` | Risks & Opportunities grids | Read + **live create, update, delete** |
| _(child)_    | `LS_QP1701r01a_AuditAgenda`      | Audit agenda grid                              | Read + **live create, update, delete**                        |
| `programme`  | `LS_QP1704r01_AuditProgram`      | Audits, Programme sub-tab                      | Read + **live create and step updates** (`saveProgramme`) |
| `lines`      | `LS_QP1704r01a_ScheduleLines`    | Programme month grid and an audit's Programme Line picker | Read + **live create, update, delete** |
| `checklists` | `LS_QP1702r01_AuditChecklist`    | An audit's checklist                           | Read + **live create and status updates** |
| _(child)_    | `LS_QP1702r01a_ChecklistItems`   | Checklist rows, read per checklist             | Read + **live create and update**, one row at a time |
| `reports`    | `LS_QP1703r01_AuditReport`       | An audit's report                              | Read + **live create and step updates** |
| `findings`   | `LS_QP1703r01a_Findings`         | Report findings grid, links on NCWs and CAs, programme picker | Read + **live create, update** |
| _(reference)_ | `REF_ISO17025_Clauses`          | Rows copied into each new checklist            | Read only |
| `reviews`    | `LS_QP1801r01_ManagementReview`  | Management Review tab, dashboard card          | Read + **live create and step updates** (`saveReview`) |
| `routputs`   | `LS_QP1801r01b_ReviewOutputs`    | Review outputs grid, next review's input (d), dashboard card, links on raised records | Read + **live create, update** |
| _(child)_    | `LS_QP1801r01a_ReviewInputs`     | Review inputs grid (15 fixed rows)             | Read + **live create, update** |

---

## Data model notes (important behaviors)

- **Writes:** `saveComplaint()`, `saveNCW()`, `saveCA()`, `saveRisk()`, `saveOFI()`, `saveAudit()` each mint a sequential ID via `nextSequenceId()` (takes the highest number from the rows loaded in this session and from a fresh read of the list; if it can't be read, the save stops), create the record through `createRecord()`, then re-render. If the save fails, the form stays open with its answers and says why (Change 88). Without a SharePoint context the row is kept in-session with an explanatory toast. Dates are sent through `spDate()` (noon UTC) so the list shows the day that was picked. Steps after creation are saved as updates of the same item from the record view (`saveWork()`, Change 29).
- **People fields:** inputs marked `data-people` are people pickers (Change 25): `EvaluatedBy`, `ImmediateResponsible`, `ResumptionAuthorizedBy` (NCW) and `AuditTeam`, `Auditees` (Audits). They offer the active users of `LS_QE_Users` and save the picked SharePoint user IDs as `<Field>Id` (a list for multi-person columns).
- **Lookup fields:** inputs marked `data-record` are record pickers (Change 26): `ReferenceNC` and `RelatedMethodSOP` (Corrective Actions), the Source Record and `RelatedMethodSOP` (Risks), and `SourceComplaintRef` (Improvement). They save the picked item's SharePoint ID as `<Field>Id`. A risk plan's Source Record saves into `SourceRefComplaint`, `SourceRefNCW` or `SourceRefCA` according to its Source.
- **Lookups:** a risk plan's Source Record saves into the `SourceRef*` column of its Source, an audit finding (`SourceRefFinding`) for Internal Audit (Change 55). Auto-populated "current user" fields (`ReportedBy`, `RecordedBy`, `PreparedBy`, `Initiator`, `Submitter`) are saved by user ID (for example `ReportedById`) from the header user lookup, and the read-only ones show the signed-in user's name.
- **Value formats on save:** multi-choice columns (`NCCategory`, `RCAToolUsed`) are sent as plain lists, Yes/No columns (`ExternallyDetected`) as true/false, and Hyperlink columns (`MinutesDocRef`) as `{Url, Description}`, only when filled in. With `odata=nometadata` the older `{results: [...]}` form is rejected with a 400.
- **Reserved column name:** the Risks & Opportunities form posts `PlanType`, not `Type`, because `Type` is reserved by SharePoint.
- **List size:** each list is read in full at load, in pages of up to 5,000 items following `odata.nextLink`, without server-side filters, so the list view threshold does not apply. Sorting, search and filters run in the browser and only the visible rows are drawn, so hundreds of records per list are fine. Every column is read (the read-only view needs them); if lists reach several thousand records, load only the columns the tables need and fetch the full record when one is opened, or load recent records only.
- **Lookup column limit:** SharePoint allows at most 12 Person and Lookup columns to be joined in one query ("Created By" and "Modified By" count when shown). `LS_QP1201r01_Complaints` has 13 (9 Person, 4 Lookup), so a list view showing all of them fails with a lookup threshold error. The app is not affected today: it reads items without `$select` / `$expand`, so these columns come back as IDs (for example `ReceivedById`), and writes by ID don't count either. The limit does apply to:
  - **List views:** keep 12 or fewer of these columns per view. For Complaints, the default view leaves out `EvaluatedBy` (no longer used, Change 94) and `NotifiedBy` (`SubmitterNotified` already shows whether the customer was told); a separate view can show the sign-offs.
  - **Future app requests** that expand these columns to show names or linked record IDs: 12 or fewer per request, or split the request, or look up names from the user IDs instead of expanding.
  - **Filters through a lookup's fields** (for example `NCWRef/RecordID`), which need the column expanded. Filtering by the ID alone (`NCWRefId`) does not.
- **Choice values use an en dash.** Options such as `Internal – Scheduled`, `Confirmed – auditors do not audit their own work` and `Yes – found elsewhere` must match the list's Choice values exactly, so they keep the en dash used in the schema.
- **Modal alerts render inside the open modal.** `showAlert()` moves the alert element into the open modal's body and smooth-scrolls to it, since the default spot in `<main>` sits behind a modal overlay.
- **Header identity:** the user name comes from SharePoint's current user; the position (and the roles, as a tooltip) from the user's entry in `LS_QE_Users` (Change 32).
- **Step owners:** each step in `STEPS` lists the roles that work on it (`roles`, names from `ROLE`, matching the `Roles` choices of `LS_QE_Users`); `delegates` lists roles that may act in the owners' place. `canWork()` checks the signed-in user's roles (Change 33), and `pendingText()` writes the notice for everyone else (Change 34).
- **Sign-offs:** `SIGNOFFS` lists, per process, the steps that end with signatures and their signers in order (meaning, roles, the record's own column). A record's rows in `LS_QE_Signatures` are read when it opens (`recordSignatures()`); `signInfo()` works out the next signature, ignoring rows before the record's last return or cancellation (Change 35).
- **Repeating grids:** `RGRIDS` defines each grid (child list, parent lookup, columns, minimum rows, due column); a form marks its place with `<div class="rgrid" data-rgrid="key">`. A record's rows are read when it opens, filtered by the parent lookup (`recordGridRows()`), and saved with the step (`rgSaveBlocks()`), one request per added, changed or removed row (Change 36). The parent lookup columns should be indexed.
- **REST helpers:** `getRequestDigest`, `spGet`, `spPost`, `spGetAll` follow the `ReceivedSamples.aspx` pattern (`odata=nometadata`, `credentials:'include'`); `spGetAll` follows `@odata.nextLink` pagination. `spPost` takes extra headers for updates (`X-HTTP-Method: MERGE`, `IF-MATCH`), and the request digest is reused until shortly before it expires (Change 30). All of them send through `spSend()`, which retries brief failures (Change 88).
- **Leftovers from the split:** some document-control CSS (`.dcr-*`, `.matrix`) remains. Harmless; safe to trim later.

---

## Change log

### Change 1: Split out of the Document Control app

**Problem:** Quality Events lived in the same page as Document Control (`QMS_Platform.aspx`), although the two areas are largely independent, and the lab manager asked for them to be separate apps.

**Fix:**

- Created this app from `QMS_Platform.aspx` v5.2 (October 21, 2026) by keeping the Dashboard and the six quality-event tabs and removing everything that belongs to document control: the register, SOP viewer, relationships network, clause map, the DCR modal and workspace, Pending Approvals, Lab Compass, the site-owner check (`checkSiteOwner`), and the `dcr` / affected-documents loading.
- Removed the **Pending DCRs** KPI card from the dashboard, since it counts document-control data. That count now appears in neither app, and the dashboard has 6 cards.
- No link to the Document Control app, by decision.
- The split was scripted with edits anchored on unique markers that abort if the source has drifted, then checked for dangling function and element-ID references and exercised in a browser (every tab and form modal).
- The history before the split (Changes 1–16) stays in the Document Control repository's `Documentation.md`.

**Not done in this change:** the embedded seed JSON and the `MAPPERS` table still carry document-control keys this page never reads (removed in Change 5); the dashboard's documentation-stats strip and compliance text still read the Document Register and process steps from SharePoint (a read-only dependency on the other app's lists), and the ISO clause count still came from the seed data (hardcoded in Change 5); the page title and header were left unchanged here (renamed in Change 3).

### Change 2: Dashboard KPI cards: bottom row matched to the top row, art fills the card

**Problem:** Two things were off once the Pending DCRs card was removed. (1) The bottom row (Risks & Opportunities, Improvements, Next Assessment) became a 3-column grid but kept the old 4-card row's shorter height (155px), so those cards were shorter than the three above them (190px). (2) The background art did not fill its card: `background-size:100% 100%` does not stretch an SVG (SVGs keep their own aspect ratio inside the box), so the art was letterboxed, leaving light strips at the sides whenever the card's proportions differed from the file's. That affected every card: the top-row art is 438×190, the bottom-row art 323×155, and the cards change width with the window.

**Fix:**

- The bottom row now uses the same `metrics-row-3` layout as the top row, with the same column widths, the same 190px minimum height, and the same single-column layout on phones. The now-unused `metrics-row-4` styles and the temporary 3-column modifier added during the split were removed.
- `.metric-card.has-bg` now uses `background-size:cover` with `background-position:center`. The art scales to fill the card at any width, keeps its own aspect ratio (no distortion), and any overflow is cropped evenly instead of leaving a gap. On narrow cards (phone, single column) the crop trims a little off both sides.

### Change 3: Renamed to Quality Events Platform (QMS)

**Problem:** The page and its documentation still carried the combined app's name ("Quality Management System Platform" / "QMS Platform").

**Fix:** The browser title now names "Vertex Analytical Labs" and "Quality Events Platform (QMS)", the header reads "Quality Events Platform (QMS)" (shortened to "Quality Events (QMS)" on narrow screens), and this document's title and System line match. The "ISO/IEC 17025:2017" subtitle is unchanged.

**Not done in this change:** the descriptive paragraph on the dashboard still says "Quality Management System". That is body text about the lab's management system, not the app name.

### Change 4: Em dashes removed from the page text

**Fix:** Em dashes in the page text and this document were replaced with colons, commas or parentheses (the browser title is now "Vertex Analytical Labs | Quality Events Platform (QMS)"). The `saveAudit()` fallback values for `AuditType` and `AuditorIndependence` now use an en dash, matching the form options and the Choice values.

### Change 5: Seed JSON fallback removed; the app reads live lists only

**Problem:** The page carried about 66 KB of embedded seed JSON from the combined app and fell back to it whenever a list was empty, not only when SharePoint was unreachable. On the live site that meant an empty quality-event list showed two sample records (for example CMP26001 and CMP26002), the dashboard counted them, and the first real record was numbered after the samples (NC26004 instead of NC26001). Most of the seed was Document Control data this page never displays, and the page also loaded `LS_SOPRelationships` on every visit without ever showing it.

**Fix:**

- Removed the seed JSON block and every fallback to it. An empty list now loads as empty; a missing or unreachable list also shows as empty, with a console warning and an alert naming the list. With no SharePoint connection at all, every list shows as empty.
- ID numbering now starts from the list itself, so the first record in an empty list gets 001.
- Empty tables show "No records yet.", and the Improvement form's complaint picker shows "No complaints logged yet" when there are none.
- The dashboard's ISO Clause Areas figure ("20 / 20") and the four Recent Activity entries came from the seed data but have no list behind them. They are now hardcoded in `renderDashboard()`, so the dashboard looks the same as before.
- Removed `edges` (`LS_SOPRelationships`) from `LIST_MAP` and `MAPPERS`, and the unused `dcr` mapper.
- Messages that mentioned "seed mode" now say the record was kept in this session only.

**Not done in this change:** the "3 items need attention" banner, Next Assessment date, ISO clause count, Management Review card and activity feed are still hardcoded.

### Change 6: Open-status and date helpers for the dashboard

**Fix:** Groundwork for the live dashboard, with no visible change yet.

- `CLOSED_STATUSES` lists each quality-event list's end states, taken from the form specs. Any other status counts as open, including "Escalated to NCW" and "Escalated to CA" (the complaint or NCW still needs its own closure). Improvement's "Deferred" counts as closed.
- `isOpen()` / `openItems()` apply that rule. Statuses are compared ignoring case, spacing and en dash vs. hyphen, so "Closed – Resolved" matches however SharePoint returns it.
- `daysFromToday()`, `isOverdue()` (past `DueDate` and still open) and `isThisYear()` (by the record's own date, falling back to when it was created).
- The six quality-event mappers now also keep the raw `Status`, `DueDate`, `Created` and `Modified` on each row.

**Not done in this change:** nothing uses the helpers yet; the KPI cards, banner and activity feed are unchanged. Rows created in the current session (before a reload) carry no due date.

### Change 7: Due dates on the Complaint and Improvement forms

**Fix:** The Complaint form has an optional **Target Resolution Date** next to Company, and the Improvement form an optional **Target Decision Date** next to Estimated Impact. Each pair shares a two-field row that stacks on narrow screens. Both save to the list's `DueDate` column (left empty when blank), like the NCW, CA and Risk forms already did. Rows created in the current session now keep their due date too, for every form that has one.

### Change 8: Dates saved as the local day

**Problem:** The forms sent dates as a bare `yyyy-mm-dd`. SharePoint reads that as midnight UTC and shows it in the site's time zone, so on a site behind UTC a record saved on October 30 could show October 29 in the list (including date-only columns, which only hide the time).

**Fix:** A new `spDate()` helper sends each date as noon UTC (`2026-10-30T12:00:00Z`), which is the same calendar day from UTC-11 to UTC+11. All 18 dates the six forms send use it: received, submitted, reported, occurred, evaluation, immediate action, recorded, initiation, audit start, end and notification, the NCW external report date, and the due dates. Reading dates back is unchanged.

**Not done in this change:** the Corrective Action form's "Date" field (`RecordedDate`) is still ignored on save; the record always gets today's date.

### Change 9: Record dates on NCW and Corrective Actions are read-only

**Problem:** QP-13 and QP-16 define the record date (`ReportedDate` on NCW, `RecordedDate` on Corrective Actions) as "Today (auto-populated)", and each record's age is counted from it. The two forms handled it differently: the NCW form let the user pick any date and saved it, while the Corrective Action form showed an editable date but ignored it and saved today.

**Fix:** Both "Date" fields are now read-only and show today's date, refreshed each time the form opens (`openModal()` fills any field marked `data-today`). Both forms save today's date, so a record always carries the day it was recorded.

### Change 10: KPI cards count open records

**Problem:** The five count cards showed every record in their list, so "Open NCW" and "Open CAPAs" kept growing as records were closed, and the other three gave totals with no sense of pending work.

**Fix:** The cards now count open records only, using the end states from Change 6, and three titles say so: "Open Complaints", "Open Risks & Opportunities" and "Open Improvements". Each second line keeps its description and adds the year's total by the record's own date, for example "Nonconformances · 12 this year" (`cardSub()`). Next Assessment is unchanged.

### Change 11: Live attention banner

**Problem:** The banner above the KPI cards was sample text: "3 items need attention" with pills for a May 2026 surveillance assessment, CAR26001 and NC26003, none of them read from the lists.

**Fix:** `renderBanner()` builds it from the lists on every dashboard render:

- **Overdue:** open records past their `DueDate`, one pill per list (for example "2 overdue NCWs").
- **Not acknowledged:** complaints still "New" 5 or more days after they were received.
- **Awaiting verification:** CAPAs in "Verification".
- **Upcoming audits:** open audits starting in the next 30 days ("AUD-26-002 starts in 9 days", or "3 audits in the next 30 days").

Each pill opens its tab. The headline counts each record once, even when it appears in two pills. With nothing to flag the banner is hidden (`.notif-banner[hidden]` overrides the class's `display: flex`). The assessment pill was removed, since no list holds that date.

### Change 12: Live Recent Activity

**Problem:** The Recent Activity card showed four sample entries (QP-16 Rev02, NC26003, CAR26001, AUD-26-01) with fixed times.

**Fix:** `recentActivity()` builds the feed from the six quality-event lists: up to 6 records (`ACTIVITY_MAX`) whose last change is in the last 30 days (`ACTIVITY_DAYS`), newest first, by `Modified` (or `Created`). The layout is unchanged: a dot in the record's status color (the same colors as the tables), the text with the record ID in bold, and the time underneath ("Just now", "N minutes ago", "N hours ago", "Yesterday", then a date such as "Oct 11").

- A record not changed since it was created reads "Complaint **CMP26004** logged." (initiated, submitted or scheduled for the other lists); one changed afterwards reads "updated, now" plus its current status.
- Records created in the current session show at once ("Just now"): `appendLocal()` now stamps new rows with a creation time.
- With nothing in the last 30 days the card reads "No activity in the last 30 days."

**Not done in this change:** the feed shows the current status, not what changed, and not who changed it (that needs the Person fields expanded; see "Lookup column limit").

### Change 13: Error alerts styled

**Fix:** Error alerts had no style and showed as plain text. They now have a light red background, dark red text and a red left bar, like the success and info alerts. Inside a form, alerts use tighter spacing, and all alerts now hide after 6 seconds instead of 4.

### Change 14: Forms fully reset after a save

**Fix:** `clearForm()` now returns each dropdown to its default option (for example Estimated Impact and Risk Level back to "Medium", not "Low"), unticks every checkbox (NC Category, Root-Cause Tool(s) Used), and re-runs each dropdown's show/hide rule so dependent fields (external reporter, auditor independence notes, Improvement source fields) hide again. Before, the next record could inherit the previous one's ticked boxes.

### Change 15: NCW, Corrective Action and Risk saves fixed

**Problem:** Saving from these three forms failed with "SharePoint save failed (POST 400)". Each sent at least one value in a format its list column rejects: NCW sent `ExternallyDetected` (a Yes/No column) as text and `NCCategory` as `{results: [...]}`; Corrective Actions sent `RCAToolUsed` as `{results: [...]}` and `RelatedMethodSOP` (a Lookup) as text; Risks & Opportunities sent `RelatedMethodSOP` as text and `FMEARef` (a Hyperlink) as plain text. The error message also left out SharePoint's explanation.

**Fix:**

- `ExternallyDetected` is sent as true/false, and `NCCategory` / `RCAToolUsed` as plain lists.
- `RelatedMethodSOP` is left out of the save on both forms, like the other free-text Lookup and Person fields, until there is a lookup picker.
- `FMEARef` is sent as `{Url, Description}`, only when filled in.
- `spPost()` reads SharePoint's error from `odata.error`, so a failed save now shows its reason, for example "POST 400: The property 'X' does not exist...".

**Not done in this change:** the "Related Method / SOP" text typed on the Corrective Action and Risk forms is not saved.

### Change 16: Read-only user fields show the user's name

**Fix:** Reported By (NCW), Recorded By (Corrective Actions), Initiator (Risks & Opportunities) and Prepared By (Audits) now show the signed-in user's name when the form opens (`openModal()` fills fields marked `data-current-user`). Without a SharePoint connection the placeholder still shows. The save is unchanged: it sends the user's ID.

### Change 17: Read-only record view

**Problem:** A record could be created but not opened again from the app; the tables only show an ID, a short text, the status and a date.

**Fix:** Clicking a table row, or pressing Enter on it, opens the record in a read-only view (`m-view`, built by `renderView()`):

- The header shows the list and record ID (for example "Nonconforming Work: NC26004") with the form's subtitle, and stays in place while the content scrolls. The record's status comes first, as a badge.
- The content follows the record's own form: its section titles and field labels, each field as "Label: Value". The view reads the form's markup each time, so a field added to a form appears in the view automatically. Fields side by side in the form sit side by side in the view (one column on narrow screens); long text keeps its line breaks; empty values show a grey dash.
- Checkbox groups (NC Category, Root-Cause Tools) show every option as a disabled checkbox, ticked where saved.
- Info boxes are left out, and fields in a block that a dropdown shows or hides (external reporter, auditor independence notes, Improvement source fields) only appear when they have a value.
- Person fields show names: the signed-in user's straight away, others from the site's user list, loaded once.
- Values come from the SharePoint item (kept on each row as `_item`), or for a record created in this session, from what was posted. Yes/No values read Yes or No, links show their address, and rich-text values (returned as HTML) are shown as plain text with their line breaks.

**Not done in this change:** editing, status changes and change history; the tables still insert their short text without escaping.

### Change 18: Table text escaped

**Fix:** The tables now escape each row's short text (description, idea, goal, scope) and status, so text such as `<b>` shows exactly as typed instead of breaking the row. Rich-text values are converted to plain text first (`htmlToText()`), in the tables and the read-only view; only SharePoint's rich-text wrapper (`<div class="ExternalClass...">`) is treated as HTML, so plain text that looks like a tag is left as typed.

### Change 19: Table paging

**Fix:** Each tab's table now lists records newest first (by record ID) and shows 10 at a time (`PAGE_SIZE`). A Load More button under the table adds the next 10 and disappears once every record is shown. The number shown per tab is kept when the tables re-render (after a save or a data reload), and each row still opens its own record.

### Change 20: Search & Filter panel with search

**Problem:** The tables had no way to find a record other than scrolling.

**Fix:** Each tab has a Search & Filter panel above its table, styled like the Received Samples app's Master List (title with the search icon, gold underline, flexible field row). Its search box filters the table as you type:

- Every word typed must appear, in any order, ignoring case and accents ("mendez" finds "Méndez").
- It matches the record ID, the table's short text and, per tab (`SEARCH_FIELDS`): complaints' company, contact, email, description, related sample and test report; NCW's description, related sample, internal ID, test report and external reporter and company; corrective actions' problem statement, root cause, related sample, test report and equipment; risks' goal, rationale and equipment; improvements' idea, description and feedback theme; audits' scope, objectives and criteria. So it also finds text the table does not show.
- Results are paged like the full table (10, then Load More); a new search starts again at 10. With no matches the table reads "No records match your search."
- Only the table redraws while typing (`renderTable()`), so the box keeps its focus, and the search text is kept when the tab re-renders.

**Not done in this change:** the other filters (status, date, category-type values, people), a Clear Filters button and export.

### Change 21: Table filters

**Fix:** The Search & Filter panel now also has:

- **Status:** all statuses, the groups All open, All closed and Overdue (same rules as the dashboard; Overdue is not offered on Audits, which have no due date), then each status of the list.
- **Date From / Date To:** on the record's own date (the table's Date column).
- **Per-tab filters** (`FILTERS`): Complaints category and received through; NCW category, risk level and externally detected; corrective action source and root cause identified; risk plan type and trigger / source; improvement source, affected area and impact; audit type.
- **Clear Filters:** resets the search and every filter on the tab.

The options come from each list's Choice values in SharePoint, loaded once after the lists (`loadFilterChoices()`), so a choice added in SharePoint appears in the filter. If that request fails, the category filters use the form's own options and Status uses the statuses of the loaded records. Yes/No columns offer Yes / No. Filters combine with each other and with the search, restart the table at 10 rows, match a multi-choice value when any ticked option matches, and compare choices ignoring en dash vs. hyphen.

**Not done in this change:** filters on people and on fields that are not saved yet (linked records, closing details); export.

### Change 22: Column sorting

**Fix:** Clicking the ID or Date column header sorts the table by it, ascending first, and clicking it again flips the direction (same behaviour as the Test Results Reporting app). The default is ID descending (newest first). A chevron next to the active header shows the direction; it is drawn inline because the shared icon sprite has no chevron. Records with the same date fall back to newest ID first. The headers also work with Tab and Enter and announce their sort direction (`aria-sort`). Sorting combines with the search, filters and Load More.


### Change 23: Forms save only what was entered

**Problem:** Records were saved with answers nobody gave. A new complaint was stored as valid, proceeding, not needing an NCW, evaluated today by whoever logged it, with "Pending evaluation" rationales, although the complaint form has no evaluation fields. On the other forms almost every decision dropdown opened on a real answer (for example "Does the NC proceed?" Yes, "CA required?" No, Risk Level and Impact Medium, Auditor Independence Confirmed), so a dropdown left untouched was saved as if chosen, and the saves filled empty fields too (NCW evaluation and immediate action dates as today, the audit notification date as today and end date as the start date). The specs define no such defaults; the evaluation and later decisions are made by the Lab Manager or QA at their step.

**Fix:**

- Complaint creation saves only the intake (category, received through, received date and by, submitter, description, due date, status New). The evaluation columns stay empty until that step.
- Decision dropdowns on all six forms start on "Select..." (24 dropdowns), and the code no longer fills empty fields. The only defaults kept are the two the schema defines, both on NCW: "Externally Detected?" No and Related Sample "N/A" when left blank.
- A shared check (`checkRequired()`) runs first in every save: each field whose label has the red * must be filled, and a checkbox group needs one ticked. The error names the missing fields. Read-only fields, fields in a hidden block, and free-text Person / Lookup fields that are not saved yet (`NOT_SAVED_YET`) are skipped.

**Not done in this change:** the NCW and Corrective Action forms still include later-step sections, so their starred fields are required at creation until the forms are split by step. Many later-step columns are still marked Required in the SharePoint lists; making them optional there is a separate list-setup task.

### Change 24: Error alerts stay longer

**Fix:** Error alerts now stay up 12 seconds (other alerts 6), so a message listing several missing fields can be read.


### Change 25: People picker

**Problem:** Person fields were plain text boxes and were left out of the save, so a record could not say who evaluated it, who was responsible or who was on the audit team.

**Fix:** A people picker (same behaviour as the R&D Portfolio app's) for the person fields the forms have today: Evaluated By, Responsible and Authority for Resumption (NCW), and Audit Team and Auditee(s) (Audits, several people each).

- Options come from a new list, `LS_QE_Users` (see the list schema): its active users, ordered by name, read once after the other lists. The signed-in user comes first, marked "(you)", even if not in the list. Each option shows the name, position and email.
- Typing filters by name or email (accents and case ignored); arrow keys, Enter and Esc work. A full name or email typed and left counts as picked. Multi-person fields show the picks as chips with a remove button; Backspace in the empty box removes the last one.
- The picked SharePoint user IDs are saved as `<Field>Id` (a list for multi-person columns). The read-only view shows the names.
- `checkRequired()` now requires a pick for starred people fields and rejects text that was typed but not picked ("Choose a user from the list for: ...").
- If `LS_QE_Users` cannot be read, these fields fall back to free text, are not saved and are not checked.

**Not done in this change:** person fields of steps that are not built yet (complaint sign-offs, CA and risk reviewers, Management Review); narrowing options by role (`Roles` is in the list but not used yet).

### Change 26: Record picker

**Problem:** Lookup fields (a corrective action's reference NC, the related method / SOP, a risk plan's source record, an improvement's source complaint) were plain text boxes, or a dropdown that was never saved, so records could not link to each other.

**Fix:** A record picker, built on the people picker (same menu, search, keys and checks), for the lookup fields the forms have today:

| Form | Field | Picks from | Saved as |
| --- | --- | --- | --- |
| Corrective Actions | Reference Nonconformance | Nonconforming Work | `ReferenceNCId` |
| Corrective Actions, Risks & Opportunities | Related Method / SOP | Document Control's register | `RelatedMethodSOPId` |
| Risks & Opportunities | Source Record | Complaints, Nonconforming Work or Corrective Actions, by Source | `SourceRefComplaintId`, `SourceRefNCWId` or `SourceRefCAId` |
| Improvement | Source Complaint / Feedback (Source = Customer Feedback) | Complaints | `SourceComplaintRefId` |

- Options show the record ID with its status badge, then the short text and date (documents: ID, status and title), newest first (documents by ID). Search matches the ID and short text. Cancelled records and records not yet saved to SharePoint are not offered; closed records and superseded documents are.
- Once a record is picked, a "View ..." link under the field opens it in the read-only view on top of the form. In the view, linked records show as links; following one opens it in the view with a "Back" button to return.
- In every single-value picker (record or person), typing only searches: the picked value stays until another option is chosen, and leaving a half-typed search puts the picked value back. Emptying the box removes the pick. Typed text that was not picked is rejected on save ("Choose from the list for: ...").
- Risk plans show Source Record only for Sources that have one: a picker for Complaint / Feedback, Nonconforming Work and Corrective Action, plain text for Internal Audit (not saved until audit findings exist); it is hidden for the other Sources and cleared when the Source changes (`toggleRiskSourceRef()`).
- The Improvement form's old complaint dropdown (`populateOfiComplaintOptions()`) was removed; the picker reads the complaints itself.

**Not done in this change:** lookup fields of steps that are not built yet (complaint escalation and traceability, NCW CA decision, corrective action follow-through); the audit programme line and the Internal Audit source; stricter per-field rules (for example only NCWs that need a CA).

### Change 27: Process stepper

**Problem:** Nothing showed that each record goes through several steps, or which step a record is at.

**Fix:** A stepper with the same look and step rule as the Received Samples app's entry stepper: numbered circles joined by lines, done and active steps in blue (the active one with a soft ring), later steps grey, labels hidden on phones. It sits between the modal header and body, full width, with a bottom border, and stays in view while the form or record scrolls.

- **Creation forms:** every form shows its process's steps with step 1 active (`initFormSteppers()`).
- **Read-only view:** shows the record's current step, worked out from its Status (`stepState()`), in `#viewStepper`.
- **Steps per process** (`STEPS`, from each form spec's sections): Complaints Intake, Acknowledgement, Evaluation, Escalation, Closing; NCW Reporting, Validation, Immediate Actions, CA Decision, Closing; Corrective Actions Problem, Root Cause, Action Plan, Effectiveness, Closing; Risks & Opportunities Initiation, Impact Assessment, Approval, Deliverables, Effectiveness; Improvement Submission, Review, Implementation; Audits Preparation, Notification, Audit, Report.
- A closed record has every step done. A record that stopped early (`STEP_STOPS`: a rejected risk plan at Approval, a rejected or deferred improvement at Review) has the steps before that done and no active step; a cancelled record has none.
- `setStepper()` marks the steps before the current one done and the current one active (and `aria-current`), ready for the step workspace to use.

**Not done in this change:** clicking a step, collapsing earlier steps or greying out later ones, and moving a record between steps. Skipped steps (for example Escalation on a complaint that never escalated) show as done; audits will need steps across their four lists.

### Change 28: Forms split by step

**Problem:** The NCW, Corrective Action and Risk forms asked for several steps at once at creation (for example an NCW's validation, immediate actions and CA decision), although the specs give those steps to other people later. Since Change 23 that also made their starred later-step fields required at creation.

**Fix:** Each section of those forms, and of the Complaint and Improvement forms, is wrapped in its step (`form-step`, `data-step`). Creation forms show only step 1; later steps stay in the markup, hidden, for the step workspace. A step can hold several sections when the same person fills them together (NCW Reporting and Description; the CA's follow-through and traceability, both closing).

| Form | Step 1 (creation) | Hidden, by step |
| --- | --- | --- |
| Complaints | General Information | 3 Evaluation: Target Resolution Date |
| Improvement | Idea | 2 Review & Decision: Target Decision Date |
| NCW | Sections 01 Reporting and 02 Description | 2 Validation (with Target Closure Date), 3 Immediate Actions, 4 Corrective Action Decision |
| Corrective Actions | Section 01 Problem Statement, including root cause identified, root cause and Target Closure Date | 2 Root Cause Analysis & Extent of Condition (tools used, similar NCs, findings), 3 Action Plan, 5 Closing (systemic follow-through, traceability) |
| Risks & Opportunities | Section 01 Initiation | 2 Impact Assessment, 3 Conclusions & Approval (with Target Completion Date) |

- Due dates sit at the step of the role that manages the record (the specs do not say when they are set): NCW at Validation, risk plans at Approval, improvements at Review, complaints at Evaluation; a corrective action's at creation, since its owner creates it. The CA's root-cause tools moved to step 2, where the spec puts them; its root cause stays at creation (spec Section 01).
- The required check skips hidden steps, so creation only requires step 1's starred fields.
- The read-only view shows a hidden step's fields only when they have a value (older records keep showing their later-step answers), and a hidden step's title only when one of its fields shows.

**Not done in this change:** showing and filling later steps (step progression). Until then, new NCW, risk, improvement and complaint records have no due date, so the overdue checks only catch corrective actions and older records. Some steps have no section yet: complaint Acknowledgement, Escalation and Closing; NCW Closing; CA Effectiveness; risk Deliverables and Effectiveness; improvement Implementation.

### Change 29: Step saving and submission

**Problem:** After creation a record could only be read: its later steps' fields were hidden with no way to fill them, and nothing moved a record through its statuses.

**Fix:** The record view is now where a record's steps are worked on, and creating a record opens it there instead of closing the form.

- **Steps on screen:**
  - Done steps are collapsed read-only sections ("Step N: Label", same look as the Received Samples app's accordions), opened from their header or from the stepper. A done step with no fields in the app yet says so.
  - The current step is an open form with that step's own fields, filled from the record. Its blocks move from the form into the view, so dropdown rules and pickers work as in the form; they go back, emptied, when another record or a form opens. Read-only fields (who recorded it, when) show the record's values, not today's date and the current user.
  - Later steps are not shown, unless they already hold values (for example from before Change 28), then as read-only sections.
  - Closed, rejected and cancelled records show read-only sections only, with no buttons.
- **Step 1:** creating a record submits it. The record keeps the spec's starting status (Logged, New, Initiated, Submitted, Draft), which means it waits for the next role. Step 1 shows open and read-only with a **Start** button named after the next step (for example **Start Validation**), which sets step 2's status and opens step 2.
- **Later steps:**
  - **Save** stores the step's changed fields and keeps the status, so a step can be filled over several sittings.
  - **Submit step** checks the step's starred fields (`checkRequiredIn()`), asks for confirmation ("Submit Validation? The status changes to Immediate Actions.") and sets the next step's status (`enter` in `STEPS`). After the last step it sets the closing status (`STEP_CLOSE`): Complaints Closed – Resolved, NCW Closed, Corrective Actions and Risks Closed – Effective, Improvement Implemented, Audits Completed. Status names follow the list's own Status choices when they were read.
  - A step with no status of its own (Complaints and Corrective Actions Closing, Audits Report) opens together with the step before it, tagged "Submitted with step N", and is submitted with it.
- **Stepper:** steps with a section on screen are clickable (pointer and hover ring; Enter or Space from the keyboard). A done step opens its section and scrolls to it; the current step scrolls to its form.
- **Saving to SharePoint:** an update (`MERGE`) of the same item with only the fields changed since the step was filled, plus `Status` when a step is started or submitted.
  - Values use the same formats as creation (see "Value formats on save" under Data model notes). Fields in a block hidden by its dropdown are sent empty, since their answer no longer applies; changing a risk plan's Source clears the other source record fields.
  - The item is read again first. If someone else saved it since it was loaded (its Modified time changed, or SharePoint answers 412), nothing is sent: the record is reloaded and the user is asked to check it and save again.
  - After a save the item is read back, and its table, the dashboard and the view refresh. Without SharePoint the change is kept in the session only.
- Field code finds other fields from its own step (for example `riskSourceSelect()` for the risk Source rule), since the step may be shown in the view. The Audits form, which has no step blocks, counts as all step 1. A "View ..." link under a picker in the view keeps Back.

**Not done in this change:**

- Roles: anyone can Start, Save or Submit, and nothing says which role a step is waiting for.
- Status rules: statuses inside a step (for example NCW Impact Assessment and Root Cause), branching (an NCW's CA decision and Proceeds = No, rejected or deferred plans and ideas), the other closing results (Closed – Justified, Closed – Not Effective) and closing gates. Moving an NCW into CA Decision sets Escalated to CA before the decision is made.
- Corrections: step 1 cannot be changed after it is submitted (amendments belong to record control). A Draft audit is read-only as soon as it is created.
- Steps with no fields in the app yet only have their buttons. Typing that was not saved is lost, without a warning, when the view is closed.

### Change 30: Loading overlay while saving

**Problem:** Saving showed little feedback while several requests ran one after another, and the page could still be clicked: a link or step clicked mid-save could leave the view on another record when the save finished.

**Fix:** A loading overlay, same as the Received Samples app's: a white layer over the whole page (82% opacity, above the modals) with a blue spinner and a message. It shows during creation saves ("Saving to SharePoint...") and during the record view's Start ("Starting Validation..."), Submit step ("Submitting Validation...") and Save, and closes on success, on an error and on a conflict. To shorten the wait, the request digest is reused until a minute before it expires (SharePoint gives its lifetime, usually 30 minutes; a rejected one is fetched again), and a step save fetches it while reading the item again.

**Not done in this change:** the first load of the lists has no overlay.

### Change 31: Muted sections for steps not reached

**Problem:** The record view only showed the steps done so far and the current one, so it did not show what was left.

**Fix:** Each step a record has not reached shows as a muted section: its number and title in grey, with a tag on the right, nothing to expand, and not clickable in the stepper. The tag reads **Not started** for steps still ahead on an open record (including steps 2 onward while a record waits for Start), and **Not reached** for steps a rejected, deferred or cancelled record never got to. When a step becomes current its section turns into the form, and once submitted into a read-only section. A later step that already has values (from records created before Change 28, or edited directly in the list) still shows read-only. Creation forms do not show muted sections.

### Change 32: Header position from LS_QE_Users

The header (and the mobile menu) shows the signed-in user's name from SharePoint and, under it, the Position from their entry in `LS_QE_Users`, instead of `PTS_Users`, which is no longer read. Hovering over the name shows the user's roles ("Roles: ..."). With no entry, or no Position, the line under the name stays empty.

### Change 33: Steps worked on by their roles

**Problem:** Anyone could start, save or submit any step of any record, whatever their job.

**Fix:** Each step lists the roles that work on it (`roles` in `STEPS`), from the step ownership table drafted from the specs' Roles & Permissions sections. Owners the specs do not name are marked as inferred in the code and wait for the lab's review.

- The signed-in user's roles come from their `LS_QE_Users` entry (`myRoles()`). `canWork()` lets them work on a step when they hold one of its roles.
- In the record view, Start (for step 2's roles), Save and Submit step show only to those users; anyone else sees the current step read-only and open, with no buttons.
- Step 1 is open to all, so anyone can create a record. The Laboratory Director can act where the specs allow delegation (NCW and CA Closing) and on risk Approval (high-impact plans).
- A user with no entry or no roles can view and create records but not work on steps. If `LS_QE_Users` cannot be read, the same applies to everyone, and an alert says the user roles could not be loaded. Without SharePoint (a local preview) nothing is restricted.

**Not done in this change:** a notice telling other users whose turn it is; sign-offs and the approve action; Return and Cancel; checking a risk plan's impact before the Director approves it; the "Pending my action" queue. The checks are in the app only: SharePoint list permissions still decide who can edit the lists directly.

### Change 34: Notice of whose turn a step is

**Problem:** A user who could not work on the current step saw no buttons and no reason why, and whoever submitted a step was not told who would take it next.

**Fix:** The record view shows a notice under the Status line when the current step belongs to another role: on opening the record, right after creating it, and right after submitting a step (`pendingText()`).

- It names the step and its roles, for example "Pending Validation: Laboratory Manager"; several roles are joined with "or". While a record waits for Start, it names step 2's roles.
- A role held by only one person in `LS_QE_Users` shows that person's name, for example "Laboratory Manager (J. Kim)".
- NCW and CA Closing now list the Laboratory Director as a delegate (`delegates` in `STEPS`) rather than an owner, so the notice reads "Pending Closing: Quality Assurance Manager (or Laboratory Director as delegate)". The Director can still act on those steps.
- Users who can work on the step, and closed, rejected or cancelled records, get no notice.

**Not done in this change:** notifying anyone outside the app (the notice only shows to whoever opens the record).

### Change 35: Sign-offs

**Problem:** The specs and the validation package require an explicit signature (who, when and what it means) on the steps that close or approve a record. Submitting a step only changed `Modified By`, which records who last edited, not "I approve".

**Fix:** The steps that end with signatures now take them in order, each from its own role (`SIGNOFFS`, partly inferred, pending the lab's review):

| Step | Signers, in order | Record columns filled |
| --- | --- | --- |
| Complaints Closing | The investigator (Reviewed), Laboratory Director (Authorized); two signatures since Change 96 | `QASignoff` or `MgrSignoff` (by the investigator's role), `DirectorSignoff` |
| NCW Closing | Laboratory Manager (Reviewed), then QA Manager for Analysis / Process or Laboratory Director for QMS (Approved), since Change 98 | `ReviewedBy`, `ApprovedBy` |
| Corrective Actions Closing | Laboratory Manager (Reviewed), QA Manager (Approved; Director as delegate) | `ReviewedBy`, `ApprovedBy` |
| Risks & Opportunities Approval | Laboratory Manager (Reviewed), QA Manager or Laboratory Director (Approved) | `Reviewer`, `Approver` |

- The first signer owns the step: they fill its fields, can Save, and sign with "Review and sign" (or "Approve and sign"). After the first signature the step's fields lock; only the next signer gets a button ("Approve and submit" on the last one) and everyone else sees "Pending Closing: approval by Laboratory Manager".
- Each signature asks for confirmation ("Your signature is recorded as Reviewed (Quality Assurance Manager)"), fills the record's own column with the signer and writes a row to the new `LS_QE_Signatures` list: step, meaning, role signed as, position, the statuses before and after, and the record's version after the save. The row's `Created` is the signature time. The last signature also moves the status and fills the Record-Control `ApprovedBy`, `ApprovedDate` and `SignatureMeaning`.
- Signatures show under their step's read-only fields, for example "Reviewed by J. Kim (Quality Assurance Manager, QA Lead), 2026-11-03 14:05".
- A record's signatures are read when it opens; until they arrive a sign-off step shows "Loading signatures...", and if they cannot be read nobody can sign and a notice says so. If the record saves but its signature row does not, an error says so.
- Step owners that changed with this: Corrective Actions Effectiveness and Closing and Risks Approval now belong to the Laboratory Manager (the first signer); the Laboratory Director's delegation moved from the NCW and CA Closing steps to their approval signatures.

**Not done in this change:** "Edited after signing" (comparing a signed step's fields with its signed version), the hard lock of signed records in SharePoint, Return and Cancel, stopping the same person from signing twice on one step, and sign-offs for audits, the NCW resumption authority and the complaint's independent reviewer (their fields or lists are not in the app yet). Without SharePoint (a local preview) signatures are not stored.

### Change 36: Repeating grids (child lists)

**Problem:** Several steps are mostly a table of rows (a corrective action's action items, a risk plan's deliverables), which the specs keep in child lists. The app had no way to show or fill them, so those steps had no fields or only a note pointing to the child list.

**Fix:** A repeating grid: a table inside a step, one row per item of a child list, each row linked to the record by the child list's parent lookup (`CARRef`, `PlanRef`, `AuditRef`).

| Form | Step | Grid (child list) |
| --- | --- | --- |
| Corrective Actions | 2 Root Cause | Participants (`LS_QP1601r01a_Participants`) |
| Corrective Actions | 3 Action Plan | Action Items (`LS_QP1601r01b_ActionItems`) |
| Corrective Actions | 4 Effectiveness | Effectiveness Controls (`LS_QP1601r01c_EffectivenessControls`) |
| Risks & Opportunities | 2 Impact Assessment | Impact Assessment (`LS_QP1501r01a_ImpactAssessment`) and planned Deliverables (`LS_QP1501r01b_Deliverables`) |
| Risks & Opportunities | 4 Deliverables | Deliverables completion: the planned cells read-only, Actual Date and Verified By editable, no rows added or removed |
| Audits | Creation form | Agenda (`LS_QP1701r01a_AuditAgenda`), saved right after the audit is created |

- The table uses the app's table style, with a dashed "+ Add row" button and a remove button on each row; on phones each row becomes a card with the column names as labels. Header asterisks are white on the blue header; inputs are at least 39px tall. Multi-line cells (action item, control, identified risk, deliverable, activities) sit on a full-width, labelled line under the rest of their row.
- Cells follow the column type: text, multi-line text, date, number, dropdown with the schema's choices, and the people picker (several people for the agenda's auditors). A participant already in one row is not offered in the others.
- A record's rows are read when it opens ("Loading rows..." meanwhile, a plain message if they cannot be read). They save with the step's Save or Submit step: only added, changed and removed rows are sent, and empty new rows are ignored. Rows save before the step's fields and status; if any fails, nothing else changes, the grid keeps what was typed, and rows already saved are not sent again on the next try.
- Submit step (and creating an audit) checks the required cells, typed names not picked, and at least one row for action items, effectiveness controls, impact assessment and deliverables (a hint under those grids says so).
- Rows past their scheduled date (review date for controls) with no actual date get a red edge and an "Overdue" badge.
- Each row saved gets a `Title` in its child list: the record's ID and the row's own text (for example `CAR26003: Retrain analysts on SOP-12`, or `AUD-26-04: Day 1, 2026-11-10` for the agenda), cut to 100 characters, so rows read well in the list's own views. It is refreshed whenever the row is saved again.
- Done and signed steps show the rows as a read-only table in their section.
- The CA, risk and audit forms' section numbers now follow their specs, since the grid sections were added. `initPicker()` sets up one picker input, so cells added later get the same picker.

**Not done in this change:** requiring every action or deliverable to be done before its step is submitted (a status rule), the grids of the audit rework and Management Review, and "my open action items" across records. Signed steps' rows are not yet covered by an "Edited after signing" check.

### Change 37: Complaint form completed from its spec

**Problem:** The complaint form only had the intake fields and a due date. Its Acknowledgement, Escalation and Closing steps had no fields, and the evaluation, independence, traceability and closing answers the spec asks for could not be recorded.

**Fix:** Every field of the complaint spec is now in the form, in its step (section numbers as in the spec):

| Step | Sections | Fields added |
| --- | --- | --- |
| 1 Intake | 01 General Information, 02 Submitter, 03 Description | Received By and Date Received (read-only, filled automatically), Contact Person, Email, Phone, Address |
| 2 Acknowledgement | 08 Acknowledgement | Receipt acknowledged? (Yes / No / N/A (anonymous)), Acknowledgement Date |
| 3 Evaluation | 04 Evaluation | Is the information valid?, Evaluated By (validity), Why?, Does the complaint proceed?, Impact, Performed By, Position, Date of Evaluation (with the existing Target Resolution Date) |
| 4 Escalation | 05 Nonconforming Work & Corrective Actions | Requires a Nonconforming Work investigation?, Why?, Nonconforming Work and Corrective Action record pickers |
| 5 Closing | 06 Independence & Traceability, 07 Improvement Feedback, 08 Closing | Independent reviewer, Independence confirmed?, Related Sample ID, Related Test Report #, Related Method / SOP picker, Improvement Raised picker, Actions Taken, Submitter notified?, Notified By, Means and Means (other) |

- The spec's form rules: Company is not required for feedback, and the spec's anonymous-feedback guidance shows; Impact is required when the complaint proceeds and hidden for "N/A (Feedback)"; the Nonconforming Work picker is hidden when no investigation is required; "Means (other)" shows only for Other. The rules find their fields from their own step, so they work in the creation form and in the record view (`toggleCmpCategory()`, `toggleCmpProceeds()`, `toggleCmpNcw()`, `toggleCmpMeans()`; `setRequired()` adds or removes a field's red *).
- Creating a complaint also saves the submitter's contact, address, email and phone. The independence note moved from the intake to Section 06.
- `NCWRef`, `CARef`, `ImprovementRef` and `RelatedMethodSOP` are record pickers, for linking existing records. The new person fields show names in the read-only view.

**Not done in this change:** the spec's status changes and closing gates (Proceeding – Investigation, the escalation statuses, Closed – Justified, the conditions for Closed – Resolved, the independent reviewer check and the "single handler" block), which go with the status rules; the "Create NCW" and "Raise Improvement" buttons (linked records); age and escalation state (aging). Closing has no required fields, as in the spec.

### Change 38: Steps submitted together are easier to notice

When a step with no status of its own is worked on together with the one before it (complaint Escalation and Closing, CA Effectiveness and Closing, audit Audit and Report), the tags now name each other ("Current step · submitted together with Closing below", "Submitted together with Escalation"), a plain submit button names both steps ("Submit Escalation and Closing"; sign buttons keep their label and their confirmation names both), and the confirmation starts with "Nothing has been filled in Closing yet." when the second step has no answers or grid rows. The warning does not block the submission.

### Change 39: NCW form completed from its spec

**Problem:** The NCW form missed several spec fields (external address, the "other" category, evidence, customer notification details, recall scope, resumption date and conditions, the CA references) and had no Closing fields at all. Impact was always required, even when the NC did not proceed.

**Fix:** Every field of the NCW spec is now in the form, in its step:

| Step | Fields added | Rule |
| --- | --- | --- |
| 1 Reporting | Address (External) | In the external block, shown when externally detected |
| | Category (other) | Shown when Other is ticked |
| | Related Method / SOP (record picker), Related Equipment | The spec does not place them in a section; they sit with the related sample, internal ID and test report |
| | Evidence Attached (text) | |
| 2 Validation | Impact | Required when the NC proceeds, hidden when it does not |
| | Customer Notified By, Date of Notification | Shown when customer notification is Yes |
| 3 Immediate Actions | Evidence Attached (immediate actions) | |
| | Risk Level hint | Choosing High shows "Consider halting the work and reviewing the reports and certificates already issued" (spec 7.10.1 b) |
| | Recall / Withholding Scope | Shown and required unless "None required" |
| | Authority for Resumption, Resumption Authorized Date, Conditions for Resumption, with the spec's guidance | Shown only when work was Halted |
| 4 CA Decision | Corrective Action Reference, Root Cause Analysis Reference (record pickers) | |
| 5 Closing (new section) | Notify customer? (closing), Is a follow-up audit required?, Follow-up Scope, Follow-up Date | Scope and Date shown when the audit is Yes; Scope is then required (Date stays optional, as in the spec) |

- The rules find their fields from their own step (`toggleNcwOther()`, `toggleNcwProceeds()`, `toggleNcwNotify()`, `toggleNcwRisk()`, `toggleNcwRecall()`, `toggleNcwHalted()`, `toggleNcwFollowUp()`). Ticks with a rule (the "Other" category) now re-run it when a form is reset or filled from a record, as dropdowns already did.
- Creating an NCW also saves the external address, the "other" category text (only when Other is ticked), the evidence, the related equipment and the related SOP. External details are saved only when "Externally Detected" is Yes; otherwise they are saved empty (spec: "hide and null").
- Date of Closing (`ClosingDate`) is set to the day of the last Closing signature, with the approval columns (`CLOSING_DATE_LISTS`; NCW only for now). Reviewed By and Approved By come from the Closing signatures.
- Customer Notified By shows its name in the read-only view.

**Not done in this change:** the spec's status changes and closing gates (Proceeds = No closing as justified, CA not required going straight to Closing, Escalated to CA only when a CA is linked, the Impact Assessment and Root Cause statuses, customer notification and resumption required before closing, the linked CA at Verification), which go with the status rules; "Create Corrective Action" (linked records); evidence files (attachments); notifying Customer Support of a recall; passing a follow-up audit to the audit programme (audits rework).

### Change 40: Risks & Opportunities form completed from its spec

**Problem:** The impact assessment was a free grid instead of the spec's eight fixed areas, and the form missed the follow-up audit details, the approval decision, the explicit acceptance of a high residual risk and the whole Follow-up / Effectiveness section.

**Fix:**

| Step | Change | Spec |
| --- | --- | --- |
| 2 Impact Assessment | The impact grid always shows the eight areas (Scope & Test Methods, QMS, Personnel, Equipment, Facilities & Environment, Business, Regulations, Other), one row each, the area read-only and no rows added or removed. Each row needs an Impact Level and a Treatment Decision to submit the step, except "Other", which is only checked (and saved) once something is filled in it | Section 02 Logic 1 |
| | Impact Level in color: Low green, Medium amber, High red, in the grid and as badges in the read-only view | Logic 2 |
| | Any High level shows "FMEA needed (QP-15 §5.4)" above the FMEA link | Logic 2 |
| 3 Approval | Follow-up Scope and Scheduled Follow-up Date, shown when a follow-up audit is Yes; Scope is then required | Section 04 |
| | "Is the action approved?" (`ApprovalDecision`) is read-only and set to Approved by the final approval signature | Section 04 |
| | With a High residual risk, the approval confirmation says "approving accepts it" and the signature row's reason is "High residual risk accepted" | Section 02 Logic 3 |
| 5 Effectiveness (new section) | Was the action effective?, Have risks been successfully addressed?, Effectiveness Comments, Comments (risks addressed), Were new risks introduced?, and New Risks Detail (shown and required when new risks were introduced) | Section 05 |

- New grid settings: `fixed` / `fixedCol` (one row per value, saved rows fill their value's row, untouched new rows are not saved), `optionalFixed` (fixed rows checked only once used), `colors` (a dropdown's values in color) and `onChange` (runs when a cell changes, used for the FMEA hint).
- New sign-off settings: `sets` (other columns a signature fills, such as `ApprovalDecision`) and `accept` (what a signature also accepts, added to its confirmation and logged as its `Reason`).
- "Other" being optional when left empty is a reading of the spec, which says every row needs a level and a decision; it waits for the lab's confirmation.

**Not done in this change:** Not Approved / Rejected and Closed – Not Effective (today the last step always closes as Closed – Effective), the "Follow-up" status and Director-only approval of high-impact plans, which go with the status rules; "Create linked Action Plan" for new risks and "Promote to Action Plan" from Improvement (linked records); passing the follow-up audit to the audit programme and the Internal Audit source (audits rework).

### Change 41: Link fields checked before saving

Link columns (`FMEARef` on risk plans, `AuditorCompetenceRef` on audits) only take a web address, and SharePoint rejected anything else with a 400 ("invalid URL"). Save, Submit step and creating an audit now check them first and stop with "Enter a full web address (starting with https://) for: ..., or leave it empty." (`badLinks()`, `linksOk()`).

### Change 42: Corrective Actions form completed from its spec

**Problem:** The Corrective Action form missed the links its spec asks for (risk plan, document change request), the customer notification and follow-up details, the conclusions and the RCA evidence. Its follow-through and closing fields were also mixed together.

**Fix:**

| Step | Change |
| --- | --- |
| 1 Problem | Root Cause is required when "Was the root cause identified?" is Yes |
| 2 Root Cause | RCA Evidence (text: the record ID of each worksheet), shown when a tool is ticked. Extent of condition is always required; when similar nonconformities are "No", its label becomes "Rationale (no similar nonconformities)". The extent-of-condition guidance moved here |
| 5 Closing, Section 06 Systemic Follow-through | Risk / Opportunity Plan picker (`RiskRef`), shown when a risk update is required. Document Change Request picker (`DCRRef`), shown when a management-system change is required, with a note that the change itself is made in Document Control |
| 5 Closing, Section 07 Closing | Organized as in the spec: Notify customer? (with Notified By and Date of Notification when Yes), Follow-up audit (with Scope, required, and Date when Yes), Conclusions, and Traceability (adding Related Personnel, several people) |

- The change request picker reads Document Control's `LS_QP1402r01_ChangeRequests` read-only (`dcr` in `LIST_MAP`), like the register. It offers the DCR number, title and stage. The read-only view shows "DCR-26001: title (stage)"; records of Document Control's lists are shown, not opened in this app (`EXTERNAL_RECORDS`).
- Date of Closing (`ClosingDate`) is set by the final Closing signature, as on NCW. Reviewed By and Approved By come from the Closing signatures. As in the spec, no Closing field is required; the warning for an empty Closing covers it (Change 38).
- The rules find their fields from their own step (`toggleCaRootCause()`, `toggleCaEvidence()`, `toggleCaExtent()`, `toggleCaRisk()`, `toggleCaDcr()`, `toggleCaNotify()`, `toggleCaFollowUp()`).

**Not done in this change:** the status rules (every action done before Verification, In Progress, "Not Effective" blocking Closed – Effective, no closing while a required risk plan or change request is missing or still open); linked records ("Create Corrective Action" from an NCW, "Raise related CA" with `ExtentActionsRef`, which needs a picker for several records, "Update / Raise Risk", "Raise DCR"); Analysts updating only their own action items; attaching the root-cause worksheets.

### Change 43: Improvement form completed from its spec

**Problem:** The Improvement form only had the submission fields and a due date. Its Review had no fields and its Implementation step had none at all, so a decision's reasoning and what was implemented could not be recorded.

**Fix:** The form's sections now use the spec's names and numbers:

| Step | Change |
| --- | --- |
| 1 Submission | Submitter (name) and Date Submitted, read-only and filled automatically. Only Idea and Impact stay required |
| 2 Review & Decision | Decision Rationale, Reviewed By (people picker) and Review Date, next to the Target Decision Date. None are required yet: the rationale only becomes required with the Deferred and Rejected decisions |
| 3 Closure (new section) | Implementation Note, required because submitting the step sets Implemented. Closed Date, set automatically |

- Closing dates: the app fills the closing date of any list that has one when the record closes, with or without signatures (`CLOSING_DATE_FIELD`: `ClosedDate` here, `ClosingDate` on NCW and Corrective Actions).
- Fields the app sets (Closed Date, Date of Closing, the risk plan's "Is the action approved?") do not show while a step is being filled, and show in its read-only section once they have a value (`.app-set`). NCW and Corrective Actions now display their Date of Closing this way.
- `LS_QP1503r01_Improvement` now has the Record-Control block in the list schema (its columns were added to the list). The app does not use them yet.

**Not done in this change:** the reviewer's decision (Approved, Deferred, Rejected, with the rationale required for the last two; submitting Review always moves to Approved), which goes with the status rules; "Promote to Action Plan" with `SourceOFI` and `LinkedActionPlan` (linked records); the feedback trend review (8.6.2); retention and confidentiality on the form.

### Change 44: Linked records

**Problem:** Records could point to each other only through pickers, by hand. The spec's actions that create the next record from the current one did not exist, the "Escalated to" statuses were set on entering a step rather than when a record was actually raised, and nothing showed a record's links in one place.

**Fix:** A button on a record saves the current step (without the required check, so nothing typed is lost), opens the other list's creation form prefilled, with a note saying what it will be linked to. Saving creates the record, writes the link and any status back, and returns to the original record. Cancel returns to it too (`LINK_ACTIONS`, `openLinkForm()`, `afterCreate()`).

| On | Button | Shown when | Result |
|---|---|---|---|
| Complaint, Escalation | Create NCW | NCW required = Yes, none linked | Description, impact, sample and report prefilled. Fills `NCWRef`; status Escalated to NCW |
| Complaint, Escalation | Create Corrective Action | No CA linked | Source = Complaint, problem from the description. Fills `CARef`; status Escalated to CA |
| Complaint, Closing | Raise Improvement | None linked | Source = Customer Feedback, `SourceComplaintRef` set. Fills `ImprovementRef` |
| NCW, CA Decision | Create Corrective Action | CA required = Yes, none linked | Reference NC, problem and Source = Nonconforming Work prefilled. Fills `CARef` and `RootCauseRef`; status Escalated to CA. A complaint that raised the NCW also gets the CA (and Escalated to CA if still open) |
| Corrective Action, Root Cause | Raise related CA | Similar nonconformities found or possible | Same source and reference. Added to `RelatedCARef` |
| Corrective Action, Closing | Raise Risk Plan | Risk update required, none linked | Source = Corrective Action, `SourceRefCA` set. Fills `RiskRef` |
| Risk plan, Effectiveness | Create linked Action Plan | New risks introduced | New risk detail as rationale, `SourcePlan` set |
| Improvement, Review | Promote to Action Plan | Always; highlighted with a hint when Impact is High | Type = Improvement, goal and rationale from the idea, `SourceOFI` set. Fills `LinkedActionPlan` and Closed Date; status Promoted to Action Plan |

- **Linked records strip:** under the status of every record, the records linked to it in both directions, as links that open them with Back (`linkedRecordsHtml()`, `RECORD_LINKS`), worked out from the lists already loaded. So an NCW shows the complaint that raised it although it has no column for it, and a plan its source improvement. Document Control's change requests show as plain text.
- **New columns** (`SharePoint_List_Schema_v01.md`): `RelatedCARef` on Corrective Actions (several records; the spec's `ExtentActionsRef` points to the action items list, so it stays unused) and `SourcePlan` on risk plans. The record picker supports several records (`data-multi`, with chips), and a record is not offered in its own pickers.
- **Statuses while deciding:** submitting a complaint's Evaluation now sets Proceeding – Investigation, which means "at Escalation". An NCW's CA Decision opens together with Immediate Actions under that status (`withPrevious` in `STEPS`), and submitting them goes to Awaiting Closure; creating a CA moves the NCW to Escalated to CA, first requiring Immediate Actions to be complete, since that step becomes read-only (`requireSteps`).
- The complaint's NCW reads "Not Applicable" in the read-only view when none is required.

**Not done in this change:** linking an existing record with a picker does not change the status or pass a CA on to the complaint (status rules); blocking a submit when a required link is missing (status rules); "Raise DCR" (its fields must first be agreed with Document Control); the links from audit findings and Management Review outputs (with those features); `ExtentActionsRef`.

### Change 45: Cancel a record

**Problem:** A record entered by mistake or a duplicate could not be ended from the app, although Complaints, NCW, Corrective Actions and Audits have a Cancelled status.

**Fix:** A **Cancel record** button on the left of the record view's footer (`cancelRecord()`).

- **Who:** the current step's owner (step 2's for a record waiting on Start) or the Quality Assurance Manager at any step, on open records of those four lists (`CANCEL_LISTS`). It also shows after a step's first signature.
- **Reason:** a small dialog requires one and warns that anything not saved in the current step is lost (`askReason()`, reusable for other actions). Escape closes only the dialog.
- **Saving:** the status becomes Cancelled, with the same check as other saves for someone else's changes, and a row goes to `LS_QE_Signatures` with the meaning Cancelled, the role, position, step, version, statuses and reason. If the row fails, an error says so.
- **Afterward:** a red notice under the status says who cancelled it, when and why. All steps are read-only with no buttons, and the stepper stops at the step it was cancelled on, with earlier steps done and later ones "Not reached".

**Not done in this change:** Risks & Opportunities and Improvement have no Cancelled status, so they do not show the button until the lab says how to handle a plan or idea entered by mistake. Who may cancel is the default above, also pending the lab's answer.

### Change 46: Return a record

**Problem:** Whoever received a step had no way to send it back when something was wrong or missing. The specs define no send-back; their Rejected and Cancelled statuses are end states.

**Fix:** A **Return** button next to Cancel, for whoever is up now (the current step's owner, or the next signer on a signed step), on all six processes. It uses the reason dialog, which says where it goes ("Returns to Validation (Laboratory Manager), with your reason."), and needs no new status.

| Record is at | Goes back to | Status |
|---|---|---|
| A later step | The previous step, its form editable and pre-filled for its owner | That step's starting status |
| Steps worked together (for example CA Effectiveness and Closing) | The step before them | That step's starting status |
| Step 2, or waiting on Start | Step 1, for its creator to correct | The starting status (Logged, New, and so on) |
| A signed step with some signatures | The same step, back to its first signer, with its fields unlocked | Unchanged |
| NCW Closing with no CA linked | Immediate Actions and CA Decision | Immediate Actions |

- **Log:** a row in `LS_QE_Signatures` with the meaning Returned and the reason. An amber notice under the status says who returned it (role, position), when and why, until the step moves forward or is signed again (the last row is a return and the record still has the status it left it with).
- **Signatures:** those of a step that reopens stop counting and must be given again; the log keeps them. Its sign-off columns are cleared (`Reviewer`, `Approver`, `ReviewedBy`, `ApprovedBy`, `MgrSignoff`, `QASignoff`, `DirectorSignoff`, `ApprovedDate`, `SignatureMeaning`, `ApprovalDecision`), so they do not name someone whose signature no longer applies.
- **Step 1 correction:** its creator (`AuthorId`) or the Quality Assurance Manager gets step 1 editable with Save and **Resubmit**; everyone else sees "Pending correction: name". Resubmit checks the required fields and logs a row with the meaning Resubmitted, since the status does not change, and the record waits on Start again.
- `recordAction()` changes a record outside a step's form and logs it, shared with Cancel. The Return dialog's buttons are Cancel and Return; the Cancel record dialog's are Keep record and Cancel record.

**Not done in this change:** a status of its own for returned records (a question for the lab); returning a closed record (amendments belong to record control); notifying the person a record was returned to.

### Change 47: Status rules

**Problem:** Records moved through their statuses in a straight line. Every record of a process ended with the same closing status, branches such as Proceeds = No had no path, and nothing stopped a record from closing with its spec's conditions unmet.

**Fix:** A table of rules per process (`STATUS_RULES`), applied on Save, Submit and every signature. Complaints step 4 is renamed "NCW / CA Decision", since it is a decision rather than always an escalation.

| Process | Paths and closing status | Needed before moving on |
|---|---|---|
| Complaints | Proceeds = No or N/A (Feedback): step 4 is skipped and Closing opens with Evaluation. Proceeds = No closes as Closed – Justified, otherwise Closed – Resolved. At step 4, saving a linked NCW or CA sets Escalated to NCW or Escalated to CA, and clearing them goes back to Proceeding – Investigation. | NCW required = Yes: the NCW is linked. Resolved: Actions Taken. Unless Feedback: submitter notified = Yes. Complaint: independence confirmed, with a reviewer other than who received, validated or evaluated it ("No – single handler" blocks). |
| NCW | Proceeds = No: steps 3 and 4 are skipped and Validation goes to Awaiting Closure. CA required = No goes to Awaiting Closure. A picked CA goes to Escalated to CA, fills an empty Root Cause Reference and passes the CA to the complaint that raised the NCW, then Submit goes to Awaiting Closure. Clearing the CA at Escalated to CA goes back to Immediate Actions. | CA required = Yes: the CA is linked. To close (unless Proceeds = No): customer notification details when the customer must be notified, resumption authority and date when work was halted, and the linked CA at Verification or closed. |
| Corrective Actions | Saving the first Actual Date moves Action Planning to In Progress. Any control Not Effective closes as Closed – Not Effective, otherwise Closed – Effective. | Action Plan: every action has its Actual Date. Effectiveness: every control is Effective or Not Effective. Closed – Effective: the linked risk plan is closed and the change request is Issued or Closed, when each is required. |
| Risks & Opportunities | The approver can Reject the plan. Was the action effective = No closes as Closed – Not Effective, and also offers Create linked Action Plan. Yes closes as Closed – Effective. | Effectiveness: answered Yes or No (Pending blocks). |
| Improvement | A new required Decision at Review sets the status: Approved, Deferred or Rejected. Promoted to Action Plan skips Implementation. | A decision, with its rationale when Deferred or Rejected. |

- **Blocked submit:** the conditions run on Submit and on every signature, including the first. An error lists all of them and nothing is saved. Save is never blocked, and changes the status only where the table says one follows from what was saved.
- **Required marks:** fields these conditions need show the red `*` when they apply, and change as the answers change. The table columns Actual Date and Effectiveness show it too, but are checked only on Submit, so a plan can be saved before its actions are done.
- **NCW Closing:** resumption and customer notification belong to earlier steps, but the spec only needs them before closing. When Closing finds them missing, it shows those fields as required, so they can be filled without a Return. Once saved they leave Closing and show at their own step. Hidden, these repeated fields never change the saved values.
- **Reject:** on Risks & Opportunities, after the Reviewed signature, the approver has a Reject button with a required reason. The status becomes Rejected, Approval Decision becomes Not Approved, a row with the new meaning Rejected goes to `LS_QE_Signatures`, and a red notice shows who rejected it and why. The stepper stops with Approval done and later steps "Not reached".
- **Stopped records:** Rejected and Deferred improvements show Review done and Implementation "Not reached".
- **An answer that changes the steps:** if a complaint's answer changes which steps open together, Submit only saves and reopens the right steps, so no condition or signature applies to the wrong step.
- **Rows not loaded:** a submit or signature that depends on table rows still loading stops with an error, since the closing status could otherwise be wrong.

**Not done in this change:** NCW Impact Assessment and Root Cause statuses, Director-only approval of high-impact plans, and deliverables finished before Effectiveness all wait for the lab. Audits and Management Review rules come with those builds. The Improvement Decision is not a column, so only the status keeps it, and it starts empty again if the idea returns to Review.

### Change 48: Skipped steps look different

**Problem:** With the status rules, some steps do not apply to a record (for example step 4 of a complaint that does not proceed). They looked like steps not reached yet, or done, as if something had been missed or completed.

**Fix:** A step that does not apply has a dashed grey circle and grey label in the stepper, with the line passing through once the record is past it. Its section is muted and tagged "Not needed", not clickable, unless it has values, which still show read-only. Return passes over these steps, so an NCW at Closing with Proceeds = No returns to Validation.

### Change 49: Approver comment on retained high-impact areas

**Problem:** The Risks spec requires an approver comment before approval when an impact area has Level = High and Decision = Retain, as evidence of accepting the risk. The app approved these plans without one.

**Fix:** When the approver clicks Approve and submit on such a plan, a dialog names the areas and requires a comment, then the usual confirmation follows. Cancel stops the approval and nothing is saved. There is no comment column, so the comment goes in the signature row's `Reason` in `LS_QE_Signatures` (for example "High impact retained (Personnel): ...") and shows with the signature under Approval. A High residual risk acceptance on the same plan is logged beside it, separated by a semicolon. The reason dialog's empty-field message now reads "Please fill this in.", since it also serves this comment.

### Change 50: Audits tab and notification flow

**Problem:** The Audits tab was a single table with no place for the programme, checklist and report still to come. The notification moved through its statuses without signatures or checks: Notified was set before anyone approved it, nothing checked independence before the audit started, and the end date could be before the start date. A noted conflict also saved `Conflict noted`, which is not one of the list's choices.

**Fix:**

- **Tab:** Audits & Reviews has two sub-tabs, Audits and Programme (the programme is not built yet and says so). An audit's view has a strip at the top, Notification | Checklist | Report, with the last two greyed out until they exist. A checklist and a report belong to one audit, so they open from it rather than from sub-tabs of their own.
- **Flow:**

| Status | Who | Button | Result |
|---|---|---|---|
| Draft | Anyone | Create Audit | The form is filled in and read-only afterward |
| Draft | Quality Assurance Manager | Approve and sign | Signature (Approved) in `ApprovedBy`, `ApprovedDate` and `SignatureMeaning`. Status Notified |
| Notified | Laboratory Manager | Acknowledge and submit | Signature (Acknowledged) in `ManagerAck`. Status Scheduled |
| Scheduled | Lead Auditor (inferred) | Start Audit | Independence check. Status In Progress. The stepper shows Audit as current, "Waiting to start" |
| In Progress | Lead Auditor (inferred) | Submit Audit and Report | Status Completed |

- **Independence:** Start Audit needs Confirmed, or Conflict noted with Independence Notes on how independence is preserved. The notes are also required when the audit is created. The value now saved matches the list's choice, `Conflict noted – see notes`.
- **Dates:** the end date cannot be before the start date, checked on creating and on resubmitting a correction.
- **Locked terms:** the form is read-only after creation. Return is offered only at Draft, to the creator, so the notified objectives, scope and criteria stay as notified. After that, an audit whose terms must change is cancelled.
- **Read-only view:** Laboratory Manager (acknowledgement) shows under Preparation once given, and the Notification step explains that it holds the signatures.
- **New columns on the notification list:** `ApprovedBy`, `ApprovedDate` and `SignatureMeaning` (the Record-Control approval columns).

**Not done in this change:** Completed once the report is closed, and the checklist and report themselves (with those builds); the programme and the programme line picker; correcting a draft other than through Return (a question for the lab). When Scheduled applies is inferred and waits for the lab's review. An audit saved earlier with a conflict and no notes cannot start, and has to be cancelled and created again. The app does not inform the audit team and auditees when an audit is notified.

### Change 51: Audit programme

**Problem:** The yearly audit programme (QP-17.04) did not exist in the app. Nothing showed whether every clause group was planned, an audit's Programme Line was a free-text box that was not saved, and follow-up audits asked for on other records had nowhere to go.

**Fix:** The Programme sub-tab has a table of programmes and a form, on the new lists `LS_QP1704r01_AuditProgram` and `LS_QP1704r01a_ScheduleLines`. There is one programme per year, with the ID `PM05-YYYY`.

- **Month grid:** clause groups as rows and months as columns. Clicking a month plans it (P), and clicking it again takes it back. Each P is one schedule line, so an area can be planned more than once. C marks the month a line's audit was completed. A mark's color is its coverage status, and a clause group with no plan is red, with a count above the grid.
- **Lines:** while filling, each line is a horizontal card with its clause, month, importance and rationale, so the details stay in one piece without a table header. Read-only views show the grid and then a regular table.
- **Flow:**

| Status | Who | Button | Result |
|---|---|---|---|
| Draft | Anyone | Create Programme | Needs the basis and every clause group planned. Read-only afterward |
| Draft | Quality Assurance Manager or Laboratory Manager | Approve and submit, or Return | Signature (Approved) in `ApprovedBy` and `ApprovalDate`. Status Approved. Return sends it to the creator to correct |
| Approved | Automatic | | Status In Progress when the first audit links to a line |
| Approved or In Progress | Quality Assurance Manager (inferred) | Save, Close Programme | See below. Close sets Completed |

- **During the year:** approved months stay as they are. The Quality Assurance Manager can mark a line Deferred or Not Covered, edit its importance and rationale, and add a line by clicking an empty month. Closing warns about lines still Planned or Scheduled, naming them, without blocking.
- **Superseded:** approving a programme marks an earlier open one Superseded.
- **Programme lines on an audit:** `ProgramLineRef` is now a record picker that holds several lines, since one audit can cover several clause groups. It offers only lines with no audit, from approved or in-progress programmes. Picking fills Scope from the clause groups and topics, fills an empty Criteria with `ISO/IEC 17025:2017`, and shows the planned months under the picker. The dates stay empty, because a line holds only a month.
- **What audits do to lines:** linking sets the line to Scheduled with the audit in `AuditEventRef`. Completing the audit sets Completed and the C, in the month of the audit's end date. Cancelling the audit, or removing the line in a correction, puts it back to Planned.
- **Follow-up requests:** an open programme lists the follow-up audits asked for on NCWs, corrective actions and risk plans for its year, with the source record, date and scope, so they can be added as lines by hand. A line needs a clause group, which those records do not have, so they are not added automatically.
- **Schema change:** `ProgramLineRef` allows multiple values, unlike the spec's single lookup. Number fields in a step now save as numbers.

**Not done in this change:** `PriorFindingsInput`, which needs the findings list. `ClauseTopic` stays empty for clause 5 and does not mention 8.9, which the spec's contents map leaves out. A programme cannot be saved with gaps at creation, which is stricter than the spec, since it only requires the basis at approval and does not say when coverage must be complete. When In Progress and Superseded apply, and the owner of the Execution step, are inferred and wait for the lab's review.

### Change 52: Audit checklist

**Problem:** An audit had nowhere to record its results. The specs call for a checklist per audit with every ISO/IEC 17025:2017 requirement marked Conform, Nonconform or Not Applicable, with evidence, which is too long for the app's repeating grid.

**Fix:** A checklist for each audit, on `LS_QP1702r01_AuditChecklist` and `LS_QP1702r01a_ChecklistItems`, reached from the strip on the audit's view.

- **Generate Checklist:** a button in the strip while the audit is Scheduled or In Progress, for the Audit Team, Auditors, Lead Auditors and the Quality Assurance Manager. It creates `CHK-{AuditID}` and copies the rows of `REF_ISO17025_Clauses`, a few requests at a time, showing progress. Rows that still fail after retries are reported, and **Finish generating** adds only the missing ones, so nothing is duplicated. A checklist with rows missing cannot be completed.
- **Marking screen:** a window of its own, with the requirements grouped under the five sections. Only open sections draw their rows, which keeps about 400 rows fast. Headings and notes show as titles, with no marks, so they are not counted as requirements. The clause and requirement text cannot be edited.
- **Marking:** C, NC and NA buttons on each requirement, and the row takes the mark's color. Clicking the current mark takes it back. A marked row shows Comments (required for NC) and Objective Evidence Sampled, plus NA Justification for NA.
- **Who can mark:** the Audit Team, Auditors and Lead Auditors, while the audit is In Progress. Anyone else sees the rows read-only, with a notice saying why.
- **Saving:** each row saves by itself: a mark when it is clicked, a text when its field is left. A failed save shows on the row with **Try again**.
- **Filters and counts:** All, Nonconformities only, NA and Unmarked, plus a section dropdown, with live counts overall and for each section. The counts are worked out from the rows and are not stored, as the schema says.
- **Flow:**

| Status | When | Who |
|---|---|---|
| Not Started | When generated | Automatic |
| In Progress | At the first mark | Automatic |
| Completed | **Complete Checklist**: blocked by unmarked requirements, NC without comments, NA without a justification, rows not saved or rows missing. Rows become read-only | Audit Team, Auditors, Lead Auditors |
| Reviewed | **Review and submit**, logged in `LS_QE_Signatures` as Reviewed | Quality Assurance Manager |

- **Return:** the Quality Assurance Manager can return a completed checklist with a required reason, logged as Returned. It goes back to In Progress with every mark and text kept.
- **Read at a time:** rows are read per checklist through the indexed `ChecklistRef`, and sorted in the page.

**Not done in this change:** **Raise Finding** on NC rows, which needs the findings list (Change 53 creates findings from NC rows instead). An audit can still reach Completed without its checklist being done, which belongs with the report's closing rule (Change 53). `REF_ISO17025_Clauses` holds example rows with filler text until the lab provides FM QP17.02 and confirms the text can be stored, so whether list items and notes are rows of their own may change. Who can generate is inferred. A change made after a return is not shown row by row, unless the list keeps versions.

### Change 53: Audit report and findings

**Problem:** An audit had no report, so its nonconformities had nowhere to be followed up, and nothing closed the audit. The notification's own Report step had no fields and completed the audit by a submit.

**Fix:** A report for each audit, on `LS_QP1703r01_AuditReport` and `LS_QP1703r01a_Findings`, opened from the strip on the audit's view and with the same strip on the report.

- **Create Report:** a button in the strip once the checklist is Reviewed, for the Lead Auditor or the Quality Assurance Manager. It fills Execution Dates from the audit's dates, Objectives, Scope and Criteria from the notification, Plan Followed from its agenda, and the Lead Auditor (the signed-in user if they hold that role, otherwise the team's first person). The audit team and auditees show read-only from the notification.
- **Findings from the checklist:** every NC row becomes a finding, with its clause and comments, and the row's `FindingRef` points to it; the checklist then shows the finding on the row. This replaces the checklist spec's **Raise Finding** button: a finding needs its report, which only exists once the checklist is done, and the report spec has every NC become a finding. **Add missing NC findings** adds any that failed, without duplicates.
- **Findings as cards:** No. and status on the first line, then Clause and Severity, Description and Corrective Action, Responsible and the dates. In the Findings step, **Raise NCW** and **Raise Corrective Action** sit on their own line (Source = Audit Finding for a CA), and a linked record shows as a link instead of its button. Findings are kept in number order. Clause and Description are required; a saved finding cannot be deleted, since an NC row may point to it, while one not saved yet can be removed. An added card left empty stops Issue Report or a signature.
- **A finding's status** follows what it holds: Open, Action Assigned once it has a Responsible, In Progress once an NCW or CA is linked, and Closed once it has its Confirmation of Closing date and any linked record is closed. It shows on opening the report and is stored with the next save.
- **Steps:**

| Step | Status | Who | What happens |
|---|---|---|---|
| Draft | Draft | Lead Auditor, Quality Assurance Manager | The report and its findings are edited; **Issue Report** checks the required fields |
| Findings | Issued, Findings Open, Findings In Progress | Lead Auditor, Quality Assurance Manager | Objectives, Scope and Criteria are locked; findings stay editable, as in the spec, with Confirmation of Closing and the Raise buttons added. The status follows the findings: Issued with none, Findings Open while any is Open, otherwise Findings In Progress |
| Closing | (none) | Lead Auditor, then Quality Assurance Manager | Opens only once every finding is closed. The Lead Auditor signs (Reviewed), and the Quality Assurance Manager's approval closes the report with its Date of Closing |

- **Closing the report** marks the audit Completed and sets each of its programme lines to Completed, with the C in the month of the audit's end date. A report with no findings can close as soon as it is issued.
- **The notification:** its Report step is gone. An audit In Progress has no Submit, and its Audit step says it completes when its report closes, or that it was completed once it is. Cancelling an audit cancels its open report.
- **Weak points:** **Create OFI** in the Draft opens an improvement with Source = Audit Output and the weak points as its description. Neither list has a column to link the two, so the report is named in the text only.
- **Programme:** schedule lines gained **Prior Findings Considered**, a picker over the findings.
- **New columns on the report list:** `ApprovedBy`, `ApprovedDate` and `SignatureMeaning`.

**Not done in this change:** the Responsible person and auditees acting on their own findings (only the Lead Auditor and the Quality Assurance Manager edit them); choosing which NCs become findings, or grouping several into one, which waits for the lab's answer. An issued finding can be reworded, as the spec allows, with no record of it in the app beyond the list's versions. Linking a finding to an NCW or CA is optional until the lab says whether every finding must raise one. The finding and report status rules beyond Closed, who creates the report and cancelling the report with its audit are inferred.

### Change 54: Audit stages

**Problem:** An audit's stepper followed only its notification's status, which stays In Progress from the start of the audit until its report closes. With the checklist and report as records of their own, it no longer said where the audit was, and the Audits table showed the same status for an audit being marked as for one waiting on its findings.

**Fix:** Five stages worked out from the audit's records (`auditStage()`):

| Stage | Current while | Done when |
|---|---|---|
| Planned | (never current) | The audit has a programme line; without one it shows dashed, not needed |
| Notified | The notification is Draft, Notified or Scheduled | The audit is started |
| Audit | The audit is In Progress and its checklist is not Reviewed | The checklist is Reviewed |
| Report | From the checklist's review until the report closes | The report is Closed |
| Closed | (end) | The report is Closed and the audit Completed |

- **On the notification:** the stages replace its three-step stepper, and each one opens its record: the programme, the notification's own section, the checklist or the report. The notification's sections, buttons and owners are unchanged.
- **On the checklist and the report:** a line of the five stages, with done ones ticked, replaces the Notification | Checklist | Report strip; each stage links to its record except the one shown. Their own steppers stay.
- **Audits table:** a Stage column next to Status, for example Audit or "Cancelled at Report". A cancelled audit stops at the stage it reached.

**Not done in this change:** the stages only show progress; who acts at each point is unchanged.

### Change 55: Internal Audit source on risk plans

A risk plan whose Source is Internal Audit now picks an audit finding in Source Record and saves it in `SourceRefFinding`, like the other Sources. Each option shows the report and finding number (for example `RPT-AUD-26-01: Finding 3`), its clause and its status; the plan's Linked records strip lists the finding. Every person and lookup field on the current forms now uses a picker.

### Change 56: Management Review

**Problem:** Management Review (QP-18, clause 8.9) had no tab, form or record in the app, and its dashboard card was hardcoded.

**Fix:** A Management Review sub-tab in Audits & Reviews, on `LS_QP1801r01_ManagementReview` with its inputs (`LS_QP1801r01a_ReviewInputs`) and outputs (`LS_QP1801r01b_ReviewOutputs`). Reviews are numbered `MR-YY-##`.

| Step | Status | Who | What happens |
|---|---|---|---|
| Inputs | Planned, Inputs Compiled | Quality Assurance Manager | The header and the 15 inputs (8.9.2 a to o), shown as fixed cards, each needing its summary. **Fill from the lists** writes the summaries of inputs d, e, f, i, j, k and m for the review's period. **Compile Inputs**, then **Start Meeting** |
| Meeting | In Meeting | Quality Assurance Manager, then Laboratory Director | Discussion on each input, the outputs (8.9.3) and the conclusion. QA signs (Reviewed), which locks the meeting; the Director approves (Approved) or returns it to QA with a reason |
| Actions | Actions Open, Closed | Quality Assurance Manager, Laboratory Manager | Each output can raise a corrective action, risk plan or improvement, linked back. The review closes on save once every output is closed |

- **Filling the inputs:** summaries are counts for the period: the previous review's actions (d), audits and their findings (e), corrective actions and NCWs (f), feedback (i) and complaints (j), improvements (k) and risk plans (m), with the record IDs in Source Records. The others, and QC / PT data (n), are written by QA. Running it again replaces those summaries.
- **Outputs:** cards with their category, decision, responsible person and due date. An output's status follows what it holds: Open, In Progress once a record is linked, Closed once it has its Closed Date and any linked record is closed. A review with no outputs closes at the Director's approval.
- **Minutes:** **Print minutes** (from In Meeting on) opens the record as formatted minutes (header, inputs, outputs, conclusion and signatures) to print or save as PDF; its link goes in Signed Minutes (`MinutesDocRef`).
- **Dashboard:** the Management Review card shows the last closed review, the next open one and the open actions, from the lists. Reviews on the same date are ordered by number.

**Not done in this change:** filling the inputs and generating the signed minutes from the lab's Word template, which the spec gives to automated flows; **Raise DCR** from an output; escalating overdue actions to the Chair (overdue outputs are flagged); the complaint trend analysis (8.6.2); `RetentionPeriod` and `ConfidentialityClass`, left empty until the record-control fields. The owners of the Actions step are inferred.

### Change 57: Extension actions on a corrective action

**Problem:** The spec records a corrective action's extension actions (the action items that address the nonconformity where it exists or could occur elsewhere, 8.7.1 b) in `ExtentActionsRef`, a lookup to the action items list. The app left that column unused, so nothing showed which action items covered the extent of condition.

**Fix:**
- **Extension action tick:** the Action Items grid (Action Plan) has an **Extension action** column while Similar NCs is one of the "Yes" answers. Saving writes the ticked rows to the CA's `ExtentActionsRef`: rows added in the same save are included, and removed rows drop out. With the answer "No" the column is hidden and the next save of the plan empties the lookup. No column was added to the lists.
- **Prompts:** the extent-of-condition guidance (Root Cause) says to plan extension actions, as ticked action items or a related corrective action for another area. At the Action Plan, a note above the grid asks for the ticks while the answer is "Yes".
- **Read-only view:** the column shows "Yes" on the ticked rows.
- **Layout:** Verified By moved to the row's second line, beside the Action Item, to give the row room for the new column.

**Not done in this change:** a submit check that a "Yes" has an extension action or a related CA (the spec only prompts for them).

### Change 58: Record-control fields

**Problem:** The record-control block (Appendix A of the validation package, ISO 17025 4.2 and 8.4) gives every main quality record a confidentiality class and a retention period. The lists had the columns (except the four audit lists), but no form filled them, so every record was saved without them.

**Fix:**
- **Record Control section:** every creation form (Complaints, Improvement, NCW, Corrective Actions, Risks & Opportunities, Audit Notification, Programme, Management Review) ends step 1 with **Confidentiality** (required) and **Retention Period**, preselected with the record type's default: `Customer-Confidential` for Complaints and `Internal` for the rest, and `6 years` (the spec's default). Like the rest of step 1, they are fixed once it is submitted. The read-only view shows them under step 1.
- **Defaults in one place:** `RECORD_CONTROL` holds the defaults per record type and `RC_CHOICES` the choices, so a decision on retention or confidentiality changes only that table.
- **Checklist and report:** the app writes the defaults when it creates them. The report shows them under its header.
- **Audit lists:** the Notification got `RetentionPeriod` and `ConfidentialityClass`, and the Checklist, Report and Programme the whole block.
- **Approval columns:** the programme's approval now also fills `ApprovedDate` and `SignatureMeaning`, and QA's review of a checklist fills `ApprovedBy`, `ApprovedDate` and `SignatureMeaning` (Reviewed).
- **Records saved before this change** keep empty values. The Management Review records were filled with `Internal` and `6 years`, since that list requires the confidentiality class.

**Not done in this change:** using the confidentiality class to restrict who sees a record; enforcing the retention period with Microsoft 365 retention labels; versioning, the amendment rule and the hard lock of signed records. The defaults wait for the lab's answers: who may see complaints, how long each record type is kept (QP-14), and whether improvements get a formal sign-off.

### Change 59: Evidence files

**Problem:** The evidence fields (NCW Evidence Attached, the immediate actions' evidence, a corrective action's RCA Evidence) only took a text description. The files themselves (photos, records, root-cause worksheets) had nowhere to go in the app, and complaints and audits had no place for supporting files either.

**Fix:** Files are saved to a document library, `LS_QE_Files`, in one folder per record named by its ID (for example `NCW26003`). The library's `EvidenceField` column says which field each file belongs to, so a record's two evidence fields keep their files apart. List attachments are not used.

| Record | Files block | Step |
|---|---|---|
| Complaints | Supporting files | 1 Intake (creation form) |
| NCW | Evidence files (under Evidence Attached) | 1 Reporting (creation form) |
| NCW | Evidence files (immediate actions) | 3 Immediate Actions |
| Corrective Actions | Root-cause worksheets (under RCA Evidence, shown with the tools) | 2 Root Cause |
| Audit checklist | Audit evidence (in the checklist window) | While it can be marked |

- **Each block** has a drop zone ("Drop files here, or browse", up to 250 MB per file) and a table of the field's files: name, size, who uploaded it and the date. Names open the file in a new tab; Word, Excel and PowerPoint files open in Office for the web.
- **Creation forms:** the picked files are listed as "Uploads when saved" and upload once the record is created; the save message says how many did. A file that fails does not stop the record, and the message names it so it can be added from the record.
- **Record view:** at the step being worked on, files upload and are removed at once. A file with a name already in the record asks before replacing it (the previous copy stays in the file's version history). Removing asks first and sends the file to the site's Recycle Bin. At every other step, a field's files show as links, only when there are some.
- **If the library cannot be read**, each block says so instead of failing.

**Not done in this change:** files on the audit report or its findings, and the Risks FMEA spreadsheet (a link, as in the spec); permissions on the library that follow a record's confidentiality class; changing a submitted step's files (the amendment rule).

### Change 60: NCW closes only once its corrective action is closed

The lab confirmed (QP-13) that a nonconforming work record with a linked corrective action closes only once that CA is closed. The NCW's closing gate now needs the linked CA at Closed – Effective or Closed – Not Effective; Verification is no longer enough (the spec's Logic 2 left this gate configurable). The message reads "The linked corrective action must be closed first."

### Change 61: NCW category names as on the lab's form

The lab confirmed the NCW categories, with the names on its form. Six of the form's checkboxes and the list's `NCCategory` choices were renamed: Instrumentation and Equipment, Documentation and Record Keeping, Personnel Training and Competence, Environmental conditions, Reporting errors (Test Reports) and Supplier related. Procedural, Sample Handling, Quality Control, Safety and Other are unchanged. Records saved before were converted to the new names.

### Change 62: The Responsible person fills their own action items

**Problem:** Only the owners of a corrective action's Action Plan step (the Laboratory Manager) could record that an action was done. The spec gives analysts "action-item execution", but an analyst named Responsible for an action saw the step read-only and had to ask the owner to fill its Actual Date. The spec also says completing every action moves the CA to Verification, while the app waited for the owner to submit the step.

**Fix:**
- **Own rows:** while a CA is at Action Planning or In Progress, someone who does not work on that step but is Responsible on one of its action items gets the Action Items grid live, under "You can fill the Actual Date of your action items." Only the Actual Date of their own rows is editable, until someone fills the row's Verified By. Other rows and columns stay as text, and rows cannot be added or removed. Their **Save** saves those dates and applies the CA's status rule, as the owner's Save does. There is no Submit or Return for them.
- **Grid option:** `own` in `RGRIDS` (the person column, the columns they may edit and the column that locks the row), turned on for the CA action items only.
- **Verification:** when a save leaves every action item with its Actual Date and the plan narrative is written, the CA moves to Verification, whoever saved it. The first action done still moves it to In Progress.

**Not done in this change:** the same for Risks deliverables (the Risks spec only lets analysts start a plan, so it waits on the lab); evidence files per action item; a CA owned by an analyst (with the CA owner decision). Analysts also need edit rights on the action items list and the CA list in SharePoint for their save to go through.

### Change 63: Aging, escalation and complaint deadlines

**Problem:** The specs give Complaints, NCW, Corrective Actions, Risks & Opportunities and Improvement an age and an escalation state (On Track, Due Soon, Overdue, Escalated), calculated rather than stored (schema 0.1b). The app only knew overdue, in the banner and its filter. The lab also set two complaint deadlines (QP-12): acknowledgement within 1 business day, resolution within 30 calendar days.

**Fix:**
- **Escalation state**, for open records of those five lists, from the due date: On Track (more than 7 days away, or no due date), Due Soon (within 7 days), Overdue (up to 7 days past due) and Escalated (more than 7 days past due). Both windows are in `ESCALATION` and wait on the lab.
- **Age:** days since the record's own date (received, reported, recorded, initiated or submitted), while open.
- **Where they show:** a Due Soon, Overdue or Escalated badge beside the status in the tables (nothing while on track), and Due Soon and Escalated in the status filter next to Overdue. The record view's status line shows the escalation state with its due date and the age. The banner's overdue counts include escalated records.
- **Complaint resolution:** a new complaint's Target Resolution Date is set to Date Received + 30 days; it can still be changed.
- **Complaint acknowledgement:** a complaint still New after the next business day (Monday to Friday) is flagged "Ack overdue" in its table and in its view. The banner's "not acknowledged" count uses this rule instead of "New after 5 days".
- The record view's status line is now one row.

**Not done in this change:** notifying QA or anyone else when a record escalates (with the notification flows); holidays in the business-day count (a question for the lab); due dates on complaints saved before this change.

### Change 64: My Work

**Problem:** To find what was waiting for them, a user had to open each tab and each record. Action items, deliverables, findings and review actions could only be seen inside their own record.

**Fix:** A **My Work** tab after Dashboard, with the number of things waiting next to its name, and a dashboard card above the count cards ("2 records and 1 action item are waiting for you", with **Open My Work**). Both are hidden when nothing is waiting.

- **Records waiting for you:** the records at a step the signed-in user can work on or sign, by the same rules as the record view (step owners, the next signer, a record returned to its creator), across every process. Checklists count for the audit's team while the audit runs and for QA once completed. Each row says what to do (for example "Validation", "Start Acknowledgement", "Approve Closing", "Correct and resubmit"), with the status, last change and due date with its escalation badge. Escalated come first, then overdue, due soon and by due date. A row opens its record (a checklist opens its window).
- **My open action items:** the rows where the user is Responsible and that are not done, on open records: corrective action items and effectiveness controls, risk deliverables (without an Actual Date), audit findings and review actions (not closed). A row opens its record.
- **Loading:** the user's rows and the signatures of open records are read once per list when the page loads and each time the tab opens; saves update the count from what is already read.
- **Lists:** `Responsible` is indexed on the five child lists, so the lookups keep working past 5,000 items.

**Not done in this change:** a lab-wide view (for example all overdue deliverables, for QA or the Director); notifications of what is waiting (with the notification flows).

### Change 65: Change history

**Problem:** The record view showed a record's current values and its signatures, but not who changed what and when. The signature log (`LS_QE_Signatures`) records deliberate actions (signatures, returns, resubmissions, cancellations) with their role and reason, not which fields a save changed.

**Fix:** The record view has a **Details | History** switch under its title. Details is the view as before, and every record opens on it. History replaces the steps with the record's timeline and hides the stepper and the step buttons; it is read the first time it is opened (and again after a save), and switching back keeps what is being typed.

- **Saves:** from the list's version history, newest first: the version, when, who saved it, and the fields that changed with their old and new values (labels from the form; people and linked records by name and ID).
- **Signatures:** each one under the version it was given at (`ItemVersion`), with its role and reason; one with no matching version stands on its own at its time. Their colour says what they were: green for reviews, approvals and acknowledgements, amber for returns, red for cancellations and rejections.
- **Lists without versioning:** the app checks the list's versioning setting first; when it is off, History shows the record's creation, its last change and its signatures, with a note saying so.

**Not done in this change:** the history of grid rows and evidence files (each keeps its own versions); who may see the history (a question for the lab, so anyone who can open the record sees it for now).

### Change 66: Edited after signing

**Problem:** In the app a signed step cannot change: its fields lock after the first signature. Anyone with edit rights on a list can still change a record directly in SharePoint (the list's form, "Edit in grid view", Excel), skipping those locks, and the signature would still look valid.

**Fix:** Each signed step is compared with the version its first signature locked, from the list's version history (the same data the History tab reads, read once when a record with signatures opens).

- **What is compared:** the step's own fields. Left out: the columns signing fills (Reviewed By, Approved By, Approved Date, Signature Meaning, `sets`, `dateField`), Status, fields the app fills itself (read-only fields, closing dates) and fields a later step repeats and edits (`step-carry`). Signatures before the record's last return or cancellation do not count, so a returned step is free to change until it is signed again.
- **What is flagged:** every later save that changes those fields and carries no signature (saves with a signature are the app's own). Each is listed in an amber notice in the signed step's section, for example "Edited after signing: Follow-up audit required?: Yes → No, changed by J. Kim on 2026-11-09 (version 7.0).", and marked "(edited after signing)" in red in the History tab.
- **Grid rows:** rows of the step's own grids changed or added after the signature are listed with who and when. A grid a later step completes (Management Review outputs) is left out.
- **Lists without versioning:** the step says that edits after signing cannot be checked.

**Not done in this change:** preventing those edits (the hard lock); rows deleted after signing, which the lists cannot show.

### Change 67: Notification events

**Problem:** Nobody was told when something waited for them: a step submitted, a signature needed, a record returned or cancelled, an action item assigned. People had to open the app and check My Work.

**Fix:** After each change, the app writes a row to a new list, `LS_QE_Events`, with the finished message and who should get it. A separate sender (outside the app) reads new rows and emails them. Plain saves write nothing.

| Event | Written when | To |
|---|---|---|
| `StepSubmitted` | A step is submitted or started, or a status follows from a save (including a Responsible person's own-row save) | Whoever acts now (the step's roles) |
| `SignatureNeeded` | A signature that is not the step's last | The next signer's roles |
| `Returned`, `Cancelled`, `Rejected` | Return, Cancel, Reject (with the reason) | Whoever it went back to; the creator and the roles that had it; the creator |
| `Closed` | A record reaches a closing status | Its creator |
| `Created` | Any record is created | Whoever acts next, plus the Laboratory Manager and QA for complaints, NCWs and improvements |
| `ReviewPlanned` | A management review is created | Its chair, QA coordinator and attendees |
| `Assigned` | A grid row is given to someone else (action items, effectiveness controls, deliverables, findings, review outputs) | That person |
| `AuditNotified` | An audit notification moves to Notified | The audit team and auditees, and the Laboratory Manager |
| `ChecklistCompleted` | A checklist is completed | QA |
| `Decision` | An improvement is approved, deferred, rejected or promoted | Whoever submitted it |
| `CustomerNoticeNeeded`, `WorkHalted` | An NCW is saved with the customer to notify or reports to recall or withhold, or with work halted | Customer Support; the Laboratory Manager |

- **Messages:** each row carries an English subject (`Summary`) and body (`Details`) with the values filled in: who did what and when, the reason or decision, what is expected, and a block with the record's description, status and due date. The wording waits for the lab's review.
- **Who acts now** is one rule (`whoActs()`), shared by My Work, the notifications and `PendingRoles`.
- **`PendingRoles`:** a new column on the main lists, kept by the app with the roles that must act now (`Creator` for a correction, empty when nothing is pending), for daily reminders. Writing it adds a version without visible changes, so the History tab now leaves out saves that change none of the form's fields.
- **Link to a record:** the page opens a record from its address, `QMS_QualityEvents.aspx?record=NCW26004` (a checklist opens its window); each event's `Link` uses it.
- A failure to write an event or `PendingRoles` never stops a save; the message then says "Its notification could not be recorded."

**Not done in this change:** status changes the app makes on other records (a complaint getting the CA of its NCW, an audit completed when its report closes) write no event; the emails themselves, the daily reminders and the emails to customers, which are sent outside the app; edits made outside the app write no event.

---

### Change 68: Events for records moved by other records

**Problem:** Some saves also move another record: a complaint goes to Escalated to CA when its NCW gets a corrective action, an audit notification is completed when its report closes, and the programme goes In Progress when its first audit is linked. That other record wrote no event and kept its old `PendingRoles`, so nobody was told it now waited for them, and the daily reminders read the wrong roles. Two smaller problems were in the same area: the email's record block showed a complaint's company as its "Description", and a complaint created without a due date was saved with none.

**Fix:**

- **Other records' events:** the follow-on updates (`rowUpdates()`) and the linked-record write-backs now write the moved record's events and update its `PendingRoles`, with the same rules as a save on that record. `relatedBefore()` keeps its status before the update, and `relatedNotify()` then calls `notifyAfter()` with `related`.
- **No repeats:** for a moved record, "your turn" is written only if the roles waiting on it changed. Its `Closed` event is written with no recipients, since its creator did not close it.
- **Record block:** each list's email shows its own fields from the record (`EVENT_FIELDS`): Company and Description for complaints, Description for NCWs and improvements, Problem for corrective actions, Goal for risk plans, Programme basis, the report's Scope and the checklist's Audit scope. Audits and reviews add none, since their texts already give the scope or period.
- **Complaint due date:** a new complaint saves the form's Due Date, or 30 days from its creation when the field is empty, so its aging and the reminders see it.

**Not done in this change:** edits made outside the app still write no event; complaints created before this change without a due date keep it empty.

---

### Change 69: Every version in History

**Problem:** History skipped version numbers (1.0, 3.0, 5.0...). Since Change 67, each save is followed by a second one that only updates `PendingRoles`, and History left out versions with no form field changed, so the numbers looked like something was missing.

**Fix:** those versions now show as a short grey line, with no person named (the editor is only whoever made the save that caused it): "Version 2.0 · Pending: Laboratory Manager (automatic)", or "no one", "the creator, to correct it" and "any role". A version that changed only columns not on the form shows "No change to the fields shown here".

---

### Change 70: Lab overview

**Problem:** My Work shows each person only their own work. The Laboratory Director asked to see all of the lab's open work, and who it is waiting for, without opening every tab.

**Fix:** A third My Work section, **Lab overview**, below "Records waiting for you" and "My open action items", shown only to the roles in `LAB_VIEW_ROLES` (the Laboratory Director, from `LS_QE_Users`).

- **Totals:** open, overdue (past due, escalated included) and escalated (more than 7 days past due), in the dashboard's stats style, red when not zero.
- **"Waiting for" chips:** one per role, person or group (Audit team, Any role, No one now, Unassigned), with its count and how many are overdue, busiest first. A click filters the table; a second click clears it. A person's chip counts their action items and the records returned to them to correct.
- **Filters:** process and state (Escalated, Overdue, Due Soon, On Track, No due date).
- **Table:** every open record, open checklist and open action item (action items, effectiveness controls, deliverables, audit findings, review actions), with its record, process, what is to be done, who it waits for, due date with its badge, and age. Most urgent first, 25 rows at a time with Load More; a row opens its record or checklist.
- **Who it waits for** comes from the same rule as My Work, the notifications and `PendingRoles` (`whoActs()`); an action item waits for its Responsible person.
- The tab's count and the dashboard card still count only the user's own work. All open action items are read only for the users who see the section.

**Not done in this change:** the section for other roles (QA, the Laboratory Manager), which waits for the lab's answer and is one entry in `LAB_VIEW_ROLES`; a lab-wide line on the dashboard card.

---

### Change 71: Management Review in its own tab

**Problem:** Management Review was a sub-tab of Audits & Reviews, although it is a process of its own (QP-18, clause 8.9) that takes inputs from every process, not only audits. QA asked for it to have its own tab.

**Fix:** A **Management Review** tab after Audits, with its own page heading and the same reviews table, form and records as before. The Audits tab is renamed **Audits** and keeps its Audits and Programme sub-tabs. The tab text is 14px instead of 15px, with less space around it, so the nine tabs fit on one line from about 1320px wide (a 1366px laptop) instead of scrolling sideways.

---

### Change 72: Email template editor

**Problem:** Emails to clients (complaints, nonconforming work, corrective actions) are to be written from templates, per process, that the users write themselves; the app had no place to keep or edit them.

**Fix:** An **Email templates** window (`m-tpl`, `tplRender()`) over `LS_QE_EmailTemplates`, only for `EMAIL_ROLES` (Laboratory Director, Laboratory Manager, QA Manager, Customer Support).

- **List:** templates grouped by process (Complaints, Nonconforming Work, Corrective Actions, General), with a process filter and "Show turned-off templates". Each row has up and down arrows, Edit and Duplicate. Templates are turned off (Active), never deleted.
- **Order:** a new template goes to the end of its process. Moving one numbers its process again (10, 20, 30...) and saves only the templates whose number changed.
- **Editor:** Name, Process, Subject, Body and Active, with Edit and Preview tabs. Process has no default; a new template is Active. Leaving with unsaved changes (Cancel, Back, the close button, a click outside the window or Escape) asks first.
- **Placeholders:** one table, `MAIL_FIELDS`, gives each placeholder, the processes that can fill it and the record column it reads: six shared by every process (`{{RecordID}}`, `{{ClientName}}`, `{{ClientCompany}}`, `{{Today}}`, `{{SenderName}}`, `{{SenderPosition}}`) and the process's own. The buttons right above the body (so they show without scrolling) insert the chosen process's placeholders at the cursor (in the subject or the body); General offers only the shared ones.
- **Checks:** a placeholder the process can't fill is flagged as it is typed and stops the save (`mailBadTokens()`); name, process, subject and body are required, and the subject can't have line breaks.
- **Preview:** the email as it will look (a blank line starts a paragraph, `mailHtml()`), with sample values in green in place of the placeholders and those the process can't fill in red.
- **Opening it:** an Email templates button at the top of My Work, next to Refresh (Change 73), shown to the email roles. The window opens over the record view without disturbing it, and Escape closes only it.

**Not done in this change:** a Manage templates button in a record's Client contact section (the My Work button stays), and filling the placeholders from a record, which comes with the compose window.

---

### Change 73: My Work, Load More and Refresh

**Problem:** "Records waiting for you" listed every record at once, which gets long for the people most records wait for. And My Work only showed records as they were when the page loaded: opening the tab read signatures and action items again, but not the records, so a record created or moved by someone else did not appear until the page was reloaded.

**Fix:**

- **Load More:** "Records waiting for you" shows the 25 most urgent records (`MY_PAGE`), with a Load More button for the next 25, as in the Lab overview.
- **Refresh:** a button at the top right of My Work (`myRefresh()`) reads every list again and draws the dashboard, the tables and My Work again, as a page load does, with the loading overlay meanwhile. It sits next to Email templates, both aligned with the bottom of the page's description; on phones they move under it.

**Not done in this change:** "My open action items" still shows every item.

---

### Change 74: Alerts in the top window

An alert raised while a window is open over the record view (the reason dialog, the template editor) now shows in that window. It went to the first open window, the record view underneath, out of sight.

---

### Change 75: Client contact section on the record

**Problem:** Emails to clients and other contacts with them are kept in `LS_QE_ClientContacts`, but a record had no place to show them, so nobody could see from the record what the client was told, when, by whom, or whether an email went out.

**Fix:** A **Client contact** section at the end of the record view's Details, for the lists in `CONTACT_LISTS` (Complaints, Nonconforming Work, Corrective Actions).

- **Rows:** the record's contacts, newest first by contact date, read by `RecordID` (an indexed column) and checked against the record's list and item ID. Each is a card: on top the date, channel, To and Cc (or the person contacted), who sent or logged it, and the status (Queued, Sent with its time, Failed, Logged); below, the subject or summary, the note, the error of a failed email, the template used and links to the attached files (`AttachmentFolder`, `AttachmentNames`). With no rows, it says so.
- **Refresh:** reads the rows again without redrawing the steps, since the email flow changes their status later. They are also read again each time the record opens.
- **Manage templates:** opens the Email templates window, for the email roles. The button on My Work stays.
- **History:** each contact is an entry at the time it was written, colored by status like the signatures (green Sent, amber Queued, red Failed).

**Not done in this change:** the Email client and Notified another way buttons, which come with the compose window and the logged contact entry.

---

### Change 76: Email client (compose window)

**Problem:** The email roles could write templates and see a record's contacts, but there was no way to write an email to the client from the record.

**Fix:** An **Email client** button in the Client contact section, for the email roles, at any status (closed records included), shown while `EMAIL_ENABLED` is on. It opens a window (`m-mail`) over the record view.

- **Template:** a choice of the process's active templates, then General's, or no template. Choosing one fills the subject and body; if text was already typed, it asks first.
- **To and Cc:** To is required and takes several addresses separated by `;` (or `,`); Cc is optional. Every address is checked.
- **Recipients:** the client's email, name and company come from the list's `CONTACT_SOURCE` entry. No process has one yet, so To starts empty and `{{ClientName}}` and `{{ClientCompany}}` have no value.
- **Fields:** the process's field buttons sit above the body. Each placeholder is filled from the record (`mailValue()`): its column in `MAIL_FIELDS`, the record ID, today's date, or the sender's name and position.
- **Checks while writing:** a field the process can't fill, and a field this record has no value for, are listed in a warning under the body. Both stop the send: an empty field would leave broken text ("Hello ,"), so the sender replaces it with text or rewords the sentence.
- **Preview:** the email as the client will get it, with the record's values in green, fields with no value in yellow and fields the process can't fill in red.
- **Send:** asks to confirm the recipients, then fills the placeholders (as escaped text) and writes a `Queued` row to `LS_QE_ClientContacts` with the final subject and body (text and HTML), the template name ("(edited)" if its text was changed) and the sender as `RequestedBy`, with their email in `RequestedByEmail` for the Reply-To. A message confirms it is queued and the section refreshes. The app now reads the signed-in user's email for this.
- **Leaving** with unsaved text (Cancel, the close button, a click outside or Escape) asks first.

**Not done in this change:** attachments, the client details per process (`CONTACT_SOURCE`), and the sending itself: until the `QMS-QE_CustomerEmails` flow exists, queued emails stay Queued.

---

### Change 77: Email attachments

**Problem:** An email to the client often needs a file (a corrected report, a photo, a letter), and the compose window could only send text.

**Fix:** An **Attachments** block under the body of the Email client window.

- **The record's files:** every file in the record's folder in `LS_QE_Files`, whatever step it belongs to, with a checkbox. Ticked files are referenced, not copied; a ticked row turns light blue.
- **New files:** Upload files adds files to the email, marked New, each with a remove button. They are uploaded when the email is sent, to the record's folder with `EvidenceField = Email`.
- **Size:** each row shows its file's size, and the footer the total against the limit, `MAIL_ATTACH_MAX` (20 MB in all), in red when over. A file over the limit is not added, and a total over it stops the send.
- **Names:** a new file whose name is already in the folder (case ignored) gets the next free number, `photo (2).jpg`; its row says "Saved as ..." while writing. On Send the folder is read again, so a file added meanwhile by someone else is not overwritten.
- **Send:** the new files are uploaded first, one at a time. If one fails, nothing is queued and the files already uploaded for this email go to the recycle bin; the same happens if the row can't be written. The row stores the folder in `AttachmentFolder` (site-relative, e.g. `LS_QE_Files/CMP26039`) and the file names in `AttachmentNames`, one per line; both stay empty without attachments. The Preview lists the attachments, and the Client contact card links to them.

**Not done in this change:** a file whose upload worked but whose `EvidenceField` could not be set is not removed on failure, since the same error can mean another file already had that name.

---

### Change 78: Complaints client details

The Email client window of a complaint now starts with To set to the submitter's email (`SubmitterEmail`) and fills `{{ClientName}}` and `{{ClientCompany}}` from Contact Person (`SubmitterContact`) and Company (`SubmitterCompany`), through the complaints entry in `CONTACT_SOURCE`. Sending an email is not the acknowledgement: `AcknowledgementSent` and `AcknowledgementDate` stay manual. NCW and CA have no entry yet.

---

### Change 79: NCW client details

An NCW's Email client window takes the client's email, name and company from the external reporter (`ExtReporterEmail`, `ExtReportedBy`, `ExtCompany`, saved when Externally Detected is Yes). When none of the three is filled, it takes them from the submitter of the complaint escalated to the NCW (the complaint whose `NCWRef` is this NCW); if even one is filled, all three come from the NCW, so they can't mix two people. An internal NCW with no such complaint has no client details. CA has no entry yet.

---

### Change 80: CA client details

A corrective action's Email client window takes the client's email, name and company from its source chain: the referenced NCW (`ReferenceNC`, with the NCW's own rule: its external reporter, or else the complaint escalated to it), or else a complaint escalated straight to the CA (its `CARef`). With no source, To starts empty for the sender to fill in and the client placeholders have no value.

---

### Change 81: Notified another way

**Problem:** A client is often told by phone or in person, and that contact left no trace on the record.

**Fix:** A **Notified another way** button in the Client contact section, for the email roles (whether or not emails are enabled), opens a short form (`m-note`): Date (required, not in the future, no default), Means (Phone, In person or Other, required, no default), Person contacted (optional) and Note (required, what was communicated). Leaving with typed text asks first. Log contact writes a `Logged` row to `LS_QE_ClientContacts` with the means as `Channel`, the date as `ContactDate`, `ContactPerson`, `Note`, the user as `RequestedBy` and a title such as "Client notified (phone): Ray Smith". The row shows as a card with a grey Logged badge and in History with its note; Logged rows are never sent. Email client stays available next to it.

**Not done in this change:** filling the record's notification fields from the latest contact.

---

### Change 82: Notification fields filled from the client contacts

**Problem:** After emailing or calling the client, the user still had to type who notified them, how and when in the record's notification fields.

**Fix:** When the step with those fields is being worked on and they are all empty, they are filled from the record's latest contact that did not fail (an email Queued or Sent, or a Logged contact):

- **Complaint Closing:** Submitter notified = Yes, Notified By = who sent or logged it, Means = Email or Phone; In person becomes Other with "In person" in Means (other), and Other becomes Other.
- **NCW Evaluation** (and its repeat at Closing): Customer Notified By and Date of Notification, when Notify customer? is Yes.
- **CA Closing:** Notified By and Date of Notification, when Notify customer? is Yes.

Choosing Notify customer? = Yes while the step is open fills them then. A blue info box above the fields says where they came from ("From the email sent 2026-12-07 by ... Check it before saving."). The fields stay editable and are only filled in the form: the step's Save or Submit writes them, so nothing is saved on its own and the edited-after-signing check is not triggered. Leaving without saving asks first, as for any change. Cleared values are not filled again while the step stays open.

---

### Change 83: Client contact as a tab of the record

**Problem:** The Client contact section sat at the end of Details, so on a record with several finished steps it was reached only by scrolling past all of them, and nothing showed that a record had contacts or a failed email. A busy SharePoint (a 503 answer) also left the section with an error message that carried a whole HTML page.

**Fix:**

- **Tab:** Client contact is now a tab of the record view, between Details and History, on Complaints, NCW and CA. It holds the cards and the Email client, Notified another way, Manage templates and Refresh buttons; like History, it hides the stepper and the step's buttons, and text typed in a step stays when switching tabs. Details ends with the last step.
- **Count:** the tab's label shows how many contacts the record has (read when the record opens), in red when an email failed, with how many were not sent on hover.
- **Busy server:** reading the contacts tries once more after 1.5 seconds when SharePoint answers 429 or 5xx. If it still fails, the message gives only the status (for example "GET 503") and says to press Refresh.

---

### Change 84: Complaint categories

**Problem:** QA classifies every complaint into one of its categories, and the category decides who investigates it (QA or the Laboratory Manager). The complaint form only asked whether it was a complaint or feedback, and a category chosen at registration must not change afterwards.

**Fix:**

- **Field:** choosing Complaint at Intake shows a required Complaint Category (`ComplaintCategory`) with QA's nine categories. Feedback has none, and a category picked before switching to Feedback is not saved.
- **Fixed once saved:** a saved category is greyed out in the record's form, with "Set when the complaint was registered; it can't be changed.", also when the complaint is returned to Intake. A complaint saved before this change has none, so it can still be filled then. Any field with `data-fixed` (holding that text) behaves this way.
- **Investigator:** `COMPLAINT_INVESTIGATOR` maps each category to the role that investigates it. Nothing reads it yet.
- **Table:** the complaints table has a Category column after Type, a Complaint Category filter, and the search finds the category.

**Not done in this change:** the Evaluation and NCW / CA Decision steps are still owned by the Laboratory Manager for every complaint; they will follow the category's investigator. "No first call resolution", on the meeting's list but not on QA's written one, waits for QA.

---

### Change 85: Complaint closing rules

**Problem:** Closing a complaint always asked for an independent reviewer, even when QA investigated it with no conflict, and any person not involved could be picked. A complaint could also close while the nonconforming work or corrective action it raised was still open, and nobody was told when that record closed.

**Fix:**

- **Independent reviewer:** required only when the investigator was involved: a category the Laboratory Manager investigates (it concerns QA), a declared conflict (`ConflictDeclared`, once that column exists), or a complaint saved before categories. Then the reviewer must hold the Laboratory Manager or Laboratory Director role and still not be who received or evaluated the complaint. Otherwise the two fields have no `*` and are optional; a reviewer picked anyway must still not be involved. The Closing section's note says so.
- **Closing after the linked records:** the Closing submit and each closing signature are refused while the complaint's NCW or corrective action is open (or not found), naming it ("The nonconforming work NCW26001 must be closed first."). Feedback waits too. A cancelled record counts as closed.
- **Ready to close:** when an NCW or corrective action closes, each open complaint raised from it with nothing else open gets a `ReadyToClose` event to whoever acts on it now. A cancellation writes none (its own Cancelled event goes out).

**Not done in this change:** the Closing step is still owned by the Laboratory Manager for every complaint, so QA closing the complaints it investigated comes with the step owners by category. A reviewer chosen by the Laboratory Director who is not a Laboratory Manager or the Director waits for the Director's assignment and QA's answer.

---

### Change 86: Who works each complaint step

**Problem:** Every complaint was evaluated, decided and closed by the Laboratory Manager, and acknowledged by Customer Support only. QA's procedure gives each category its investigator (QA or the Laboratory Manager), lets QA or Customer Support acknowledge, and asks the investigator to declare any conflict of interest, with the Laboratory Director assigning someone else when there is one.

**Fix:**

- **Acknowledgement:** Customer Support or the QA Manager.
- **Evaluation, NCW / CA Decision and Closing:** owned by the role that investigates the complaint's category (`COMPLAINT_INVESTIGATOR`); feedback and complaints with no category stay with the Laboratory Manager. The first closing signature ("Approved") goes to that owner, so QA closes the complaints it investigated (and signs "Reviewed" too, until the closing signatures are settled).
- **Conflict of interest:** the Evaluation step starts with "Do you have a conflict of interest with this complaint?", required for complaints and fixed once saved (`ConflictDeclared`). A Yes needs the details (`ConflictNotes`); saving hands the step to the Laboratory Director, who picks the `Investigator` (only the Director can fill it). That person then owns Evaluation, NCW / CA Decision and Closing, first closing signature included, with the Director as delegate. The Evaluation can't be submitted until an investigator is assigned.
- **Owners per record:** a step's `owners()` decides who works it from the record (roles, people, delegates), and everything that reads step owners follows it: who can act, My Work, the Lab overview, the pending notice, returns, Cancel, the events and `PendingRoles` ("Investigator" plus the delegates for an assigned person). A save that hands the step to someone else also tells them, like a submitted step.

**Not done in this change:** the independent reviewer assigned by the Director waits for QA's answer. The assigned investigator is not checked against the people involved in the complaint.

---

### Change 87: Business-day windows, holidays and 5-year retention

**Problem:** Due soon and escalated used 7 calendar days each, the complaint acknowledgement deadline skipped weekends but not holidays, and records defaulted to a 6-year retention. The lab's procedures use business days (due soon 3 before the due date, escalated after more than 1 past it), skip the lab's holidays, and keep records 5 years (QP-14).

**Fix:**

- **Holidays:** `isHoliday()` works out the lab's holidays for any year (January 1, July 4, the first Monday of September, the fourth Thursday of November and the Friday after it, December 25; one on a weekend gives no other day off), and `isBusinessDay()` skips them and weekends. `nextBusinessDay()` uses it, so a complaint received the day before Thanksgiving is acknowledged by the following Monday.
- **Windows:** `ESCALATION = { dueSoonDays: 3, escalateAfterDays: 1 }`, in business days. Due Soon is due within the next 3 business days, today included; Overdue is up to 1 business day past due; Escalated is more than that. `dueState()` decides it from a due date, and both the tables (`escalationState()`) and the Lab overview (`labDueState()`) use it. The overview reads "more than 1 business day overdue".
- **Retention:** the Retention Period choices and the default are "5 years" instead of "6 years".

**Not done in this change:** records saved with "6 years" keep it. Attachments stay as they were: no type restriction, 250 MB per upload, 20 MB in total for a client email.

---

### Change 88: Saves retry by themselves, with clearer errors

**Problem:** Submit and Save sometimes failed with a SharePoint error and worked after one or more clicks. Requests were never retried, so any brief refusal by SharePoint reached the user. The error's cause was not always clear, it always said "Nothing was changed" (even when table rows had been saved), and it went away after 12 seconds. A creation form closed after a failed save and kept the record only until the page was refreshed. And when the list could not be read, the next ID was guessed from the loaded rows, which could repeat one.

**Fix:**

- **Retries:** every read and save goes through `spSend()`:

  | Failure | What it does |
  |---|---|
  | 403, digest rejected | Gets a new digest and tries once more. A lack of permission is not retried |
  | 429 or 503, SharePoint busy | Waits the time SharePoint asks for (up to 30 seconds) and tries up to twice more |
  | No answer, 500, 502 or 504 | Tries once more, only for reads and for changes to existing rows |
  | 409, two saves at once | Tries once more on an existing row, then shows as changed by someone else |

- **Nothing is created twice:** when the answer to a new row is lost, `spCreateOnce()` looks for the row before sending it again. It covers records, grid rows, signatures, checklists and their rows, reports and their findings, client emails and logged contacts. If it can't look either, the next try does: a creation form reuses the same ID (`CREATE_DOUBT`), a grid row is looked for first (`row.doubt`), and an email asks the user to check the Client contact tab.
- **Unconfirmed saves:** when the answer to a Save, Submit, return or cancel is lost, trying the same action again finishes it, including its signature and notifications, instead of reporting a change by someone else (`finishes()`).
- **Creation forms:** all eight stay open with their answers when a save fails (`createFailed()`). If the list can't be read for the next ID, the save stops instead of guessing it.
- **Messages:** errors give the reason in plain words (`spReason()`) and say what was saved: the record, only its table rows, or nothing. An error from a failed request stays until it is closed or the user moves on, and **Copy details** copies the time, record, request, status, SharePoint's code and message, and its request ID.

**Not done in this change:** the cause of the failures seen in testing is not confirmed, since their text was not kept; Copy details will show it if they return. When someone else changed the record first, it still reloads and unsaved answers on that step are lost. File uploads and notification events are not sent again after a lost connection.

---

### Change 89: Windows close only on a full backdrop click

Pressing inside a window and releasing outside it (selecting text, for example) closed it by accident. A window now closes from the backdrop only when the press and the release are both on it. This applies to every window; the close button, Cancel and Escape work as before.

---

### Change 90: Closing with unsaved changes asks first

**Problem:** Closing an open record lost its unsaved changes without a warning the next time any record was opened. A creation form kept its answers after closing, but only until the page was reloaded, and the next record started with them.

**Fix:** an "Unsaved changes" window (`m-leave`, `askUnsaved()`) opens when something would be lost:

| Window | Choices |
|---|---|
| Open record | Keep editing, Close without saving, Save and close |
| Creation forms | Keep editing, Close without saving |
| Client email | Keep editing, Discard email |
| Contact notified another way | Keep editing, Close without saving, Log contact |
| Email templates | Keep editing, Close without saving, Save and close |

- **When it asks:** on the close button, Cancel, a click on the backdrop and Escape (`askClose()`), and when leaving a record for another one: a link, Back, an audit's stages, or its checklist and report buttons (`leaveView()`). There the buttons read "Leave without saving" and "Save and continue". With nothing changed, the window just closes.
- **What counts as a change:** on a record, the same fields and rows Save would send, including a person's own action item dates; fields the app filled from the client contacts don't count (`viewUnsaved()`). On a creation form, anything different from when it opened (`formState()`).
- **Save and close:** saves the step as its Save button does. If it fails, the record stays open with its changes and the error.
- **Creation forms** have no save choice, since saving there creates the record and submits its first step. Once closed, a form starts empty the next time.
- **Escape** does nothing while something is being saved, and closes one window at a time.
- **Layout:** two buttons sit on the right; with three, the one that doesn't save is on the left. Up to 600px wide it takes its own row, and up to 420px every button does.

**Not done in this change:** reloading or closing the browser page doesn't ask, and neither do Return, Reject and Cancel record.

---

### Change 91: A record created from another one stays open

**Problem:** After creating a record from another one (for example a corrective action from a complaint), the app went back to the first record with a message that hid after 6 seconds and no way back to the new one.

**Fix:**

- **The new record opens** once it is saved and linked, with "Back to CMP26001" at the top. The Back link now names its record everywhere.
- **A notice** says it was created and linked and, if the first record still waits for the same user, what it needs ("CMP26001 still needs its NCW / CA Decision step submitted."). It stays until it is closed or the user leaves the record (`VIEW_NOTE`).
- **If the link fails,** the new record still opens, and the notice says why it isn't linked and where to link it.

This applies to every button that creates a record from another one, including those on audit findings and management review actions.

---

### Change 92: Complaint target date of 29 days at most

A complaint should be resolved within 29 days, but its Target Resolution Date was set to 30 and could be changed to any date. A new complaint now gets 29 calendar days after the Date Received (`RESOLUTION_DAYS`). At Evaluation, the date can't be before the Date Received or after that limit: the calendar shows only those days, and Save and Submit check it too, with a message naming the first or last valid date. Complaints that already have a later date keep it until someone changes it, and the field can still be left empty.

---

### Change 93: Retention period without "Per accreditation cycle"

Retention Period offers only "5 years" (the default) and "Permanent" (`RC_CHOICES`). Records saved with another value, such as "Per accreditation cycle" or "6 years", show it as saved.

---

### Change 94: One evaluator on complaints, positions from the person

**Problem:** A complaint's Evaluation asked for "Evaluated By (validity)" and "Performed By", which are the same person. Positions were typed by hand, so they could differ from the person's title or be left inconsistent.

**Fix:**

- **One evaluator:** "Performed By" (`EvaluatedBy`) is no longer on the complaint, and "Evaluated By (validity)" (`ValidatedBy`) is now "Evaluated By". The independent reviewer check compares Received By and Evaluated By.
- **Positions:** on the complaint's and the NCW's Evaluation and the corrective action's Participants, picking a person fills the Position from their `Position` in `LS_QE_Users`, or their roles when they have none. It is then read-only (grey) and still saved. Changing the person updates it and clearing the person clears it. With nothing to fill (no person, neither in the list, or the users list unread), it is typed as before. A field marked `data-pos-of="<person field>"` (or `posOf` on a grid column) does this (`posSync()`, `posAll()`).
- **Saved positions** stay as they were when a record opens; once its person is in the users list they are read-only, and picking the person again refreshes them.
- **Layout:** the complaint's Evaluation starts with Evaluated By and Position, then "Is the information valid and reliable?" and the conflict of interest question, with the conflict fields below them.

**Not done in this change:** the `EvaluatedBy` values already saved on complaints stay in the list, unused.

---

### Change 95: Notification fields locked when filled from the client contacts

**Problem:** The notification fields filled from a client contact (Change 82) stayed editable, so the record could disagree with the contact log.

**Fix:**

- **Lock:** the fields filled from the contact are disabled (grey) and still saved with the step. This applies to the complaint's Closing, the NCW's notification fields and the CA's Closing. A field the contact leaves empty (Means (other) for an email) stays editable. The blue note now reads "From the email sent 2026-12-07 by ..., so they can't be edited here."
- **Reopening:** when the step opens again and its saved values match the latest contact, they are locked again with the note. Values typed by hand, or that differ from the latest contact, stay editable.
- **No contact:** with no contact, or only failed emails, the fields are filled by hand as before.

---

### Change 96: Complaint closing signed by the investigator, then the Director

**Problem:** Closing a complaint took three signatures: the step's owner, QA and the Director. When QA investigated, QA signed twice.

**Fix:**

- **Two signatures:** the investigator who owns the Closing step signs "Reviewed", then the Laboratory Director signs "Authorized", which closes the complaint and fills `DirectorSignoff`, `ApprovedBy`, `ApprovedDate` and `SignatureMeaning`. Feedback takes the same two.
- **Column by role:** the first signature fills `QASignoff` when signed as the QA Manager and `MgrSignoff` when signed as the Laboratory Manager. An assigned investigator with neither role is recorded only in the signature log. A `SIGNOFFS` entry does this with `byRole` (pairs of role and column) instead of `field` (`signField()`); returns clear every column it can fill (`signFields()`).

**Not done in this change:** complaints already partway through Closing with the earlier signatures must be returned to Closing to be signed again.

---

### Change 97: NCW Impact Assessment as its own step

**Problem:** The NCW's impact assessment was a status inside the Validation step, and its field was filled with the validation. Root Cause was an NCW status, although the root cause belongs to the corrective action.

**Fix:**

- **Six steps:** Reporting, Validation, Impact Assessment, Immediate Actions, CA Decision, Closing. Impact Assessment has the status "Impact Assessment" and is worked on by the Laboratory Manager (inferred, as Validation).
- **Fields:** Validation keeps validity, Proceeds, the rationale, the evaluator with position and date, and the Target Closure Date. Impact Assessment has the impact (now always required at that step) and Notify customer? with who notified and when (moved with the impact, pending QA's confirmation).
- **Rules at the new numbers:** an NC that does not proceed skips steps 3 to 5 and goes to Closing; the CA Decision gate is step 5; the Closing gate and signatures are step 6. CA Decision still opens with Immediate Actions.
- **Statuses:** Validation has only "Under Validation", CA Decision only "Escalated to CA". "Root Cause" is no longer used by the NCW (the choice stays in SharePoint, unused). Records at "Impact Assessment" open at the new step.

**Not done in this change:** records at "Root Cause" must be moved to "Escalated to CA" by hand.

---

### Change 98: NCW classification decides the closing approver

**Problem:** An NCW had no analysis / process or QMS classification, and its closing was always reviewed by QA and approved by the Laboratory Manager, with the Director as delegate. QA asked that analysis / process records be approved by QA and QMS records by the Laboratory Director.

**Fix:**

- **Classification:** Validation asks for it ("Analysis / Process" or "QMS", `RecordClass`), required to submit the step. Unlike a complaint's category, it stays editable.
- **Closing:** owned by the Laboratory Manager, who signs "Reviewed" first. The approval comes from QA for "Analysis / Process" and from the Laboratory Director for "QMS"; neither can give the other's, and there is no delegate. A `SIGNOFFS` entry does this with `rolesOf(item)`, resolved in `signInfo()`, so the pending notice, My Work and the events name the right approver.
- **Correcting it at Closing:** the Classification shows again at the top of Closing with a note that it decides who approves, so the Laboratory Manager can confirm or correct it before signing (a return to Validation would take one return per step). It locks with the Laboratory Manager's signature; changes show in History. A record with none can't be signed.
- **Wording:** Closing's customer notification note says it was decided at Impact Assessment.

---

### Change 99: Owner of the corrective action

**Problem:** A corrective action had no owner. Its Root Cause and Action Plan belonged to the Laboratory Manager role, although QA said the owner can be the Laboratory Manager or any analyst trained in the SOP, and that person fills in the root cause analysis and the action plan.

**Fix:**

- **CA Owner** (`CAOwner`): required when a corrective action is created. It offers only people with the Laboratory Manager or Laboratory Analyst role (`data-people-roles`), and starts with the signed-in user when they hold one (`data-people-me`).
- **Who works the steps:** the owner works Root Cause and Action Plan, with the Laboratory Manager as delegate (`caOwners()` as the steps' `owners`); other analysts and QA see them read-only. The pending notice, My Work and the events go to the owner. A corrective action with no owner stays with the Laboratory Manager.
- **Changing the owner:** CA Owner shows at the top of Root Cause and Action Plan; only the Laboratory Manager can change it (greyed out for others). The change shows in History.
- **People pickers:** the signed-in user's own entry now keeps their roles, so role-filtered pickers offer them.

**Not done in this change:** whether the owner is trained in the SOP is not checked; it needs the training records.

---

### Change 100: Action items assigned by chain of command

**Problem:** Anyone filling a corrective action's plan could make anyone Responsible for an action item, so an analyst could assign work to a manager, QA or the Director.

**Fix:**

- **Analysts:** someone whose only role is Laboratory Analyst sees only analysts (themselves included) in an action item's Responsible picker. Saving is refused while one of the rows they changed names a manager, QA or the Director: "An analyst can't assign an action to a manager, QA or the Laboratory Director (Action Items, row 2: <name>). Choose an analyst."
- **Everyone else:** the Laboratory Manager, QA, the Director, and anyone who holds one of those roles besides analyst, assign anyone. Rows a manager assigned earlier don't block an analyst's save while unchanged.
- **Who it checks:** the person saving, not the corrective action's owner. A grid column marked `chain` does this (`rgChainCheck()` in the record view's save).

---

### Change 101: Root cause tool and evidence required

**Problem:** A corrective action's Root Cause could be submitted with no root-cause tool, no evidence description and no worksheet, so nothing showed how the root cause was found.

**Fix:** Root-Cause Tool(s) Used, RCA Evidence and Root-cause worksheets show the red `*`. Submit asks for a tool, then the evidence text (shown once a tool is ticked), then at least one worksheet file ("Add at least one root-cause worksheet file."); if the files could not be read, it asks to try again. Save still works with them missing, and corrective actions past Root Cause are not affected. A files block marked `data-req` shows the `*`; the step's gate checks the files.

---

### Change 102: Action items in stages: assign, complete, verify

**Problem:** One person could fill in a corrective action's item from start to finish with no review: whoever worked Action Plan could fill every column at once, including Actual Date and Verified By. QA wants each action assigned, completed by its Responsible, then verified by someone else.

**Fix:**

- **Assign (Action Planning):** the owner fills in Action Item, Responsible and Scheduled Date, at most 29 days from the day it is assigned (`CA_ACTION_DAYS`, checked on every save that sets it and again on assigning). Save keeps a draft and tells nobody (`holdAssign`); the submit button reads **Assign actions**, moves the corrective action to In Progress and sends every Responsible an `Assigned` event.
- **Complete (In Progress):** the Responsible opens the record and clicks **Mark as done** on their item. It saves the item's `SubmittedDate` at once, locks the item and sends `ActionSubmitted` to whoever verifies it; past its Scheduled Date, they write the reason for the delay first (`LateReason`). A Responsible who does not work the step sees the items read-only, with the button on their own.
- **Verify:** only an item marked as done opens Actual Date (it starts as the day it was done), Verified By and Reason for delay. Saving refuses an Actual Date in the future, a late item with no reason, and a Verified By who is the Responsible or may not verify it. Who verifies (`caVerifiers()`): the owner, with the Laboratory Manager as delegate; the Laboratory Manager when the owner is the Responsible; QA when the Responsible is the Laboratory Manager. QA then gets the item in the record without working the step.
- **Return:** the verifier can return an item with a reason (`ReturnReason`). It opens again, its Actual Date is cleared and the Responsible gets `ActionReturned`.
- **Moving on:** the corrective action moves to Verification when every item is verified (the plan's description written), and the step's gate asks for the same.
- **Status of each item:** a Status column shows Assigned, Returned (with the reason), Done (the date, to verify) or Verified (late when the Actual Date is after the Scheduled Date). An item is overdue until it is marked as done.
- **Who it waits for:** at In Progress, the record says whose items are still to be marked as done and who verifies the ones that are.
- **Layout:** while no item is done, the verification columns are left out: one line per item at Action Planning (two when the line doesn't fit), and the Action Item on a second line with the buttons once assigned. The full layout comes back with the first item done, the buttons at the end of each item's second line.
- **My Work:** an item is open for its Responsible once assigned, until it is marked as done.

**Not done in this change:**

- QA does not see a corrective action under "Records waiting for you" when it has the Laboratory Manager's item to verify (QA gets the email and the item in the record).
- Assigning also tells the step's owner it is their turn, as any status change does.
- Someone who is not in `LS_QE_Users` shows as an empty field where the app lets you edit it.

---

### Change 103: Risk deliverables: the Responsible fills the finish date

The lab confirmed that a deliverable's Responsible records the date they finished it. At the Deliverables step, someone who doesn't work the step sees "You can fill the Actual Date of your deliverables." and edits only the Actual Date of their own rows, with their own Save, until Verified By is filled (`own` on `riskDeliverables`). Own rows now also work on a grid that completes planned rows (`complete` mode), not only on one where rows are planned. The Laboratory Manager can still change Actual Date and Verified By while the step is open.

---

### Change 104: Risk plan approval by residual risk, and deliverables before the follow-up

**Problem:** QA or the Director could approve a risk plan, whatever risk was left after treatment, and the Deliverables step could be submitted with deliverables unfinished. QA confirmed that QA approves, that the Director also intervenes when the residual risk is High, and that every deliverable must be finished before the effectiveness follow-up.

**Fix:**

- **Approval:** after the Laboratory Manager's "Reviewed", only QA signs "Approved". With a Low or Medium residual risk, that signature submits the step.
- **High residual risk:** after QA, the plan waits for the Director's "Authorized", and the record's "Pending" line names the Director. The confirmation says authorizing accepts the risk, and the Director can decline instead, like QA (the plan ends as Rejected). The Director's signature fills the final Approved By and is in the signature log; the plan has no column of its own for it.
- **A signature only some records need:** a signer can apply only to the records it picks (`only` in `SIGNOFFS`); on the others, the signature before it is the last.
- **Deliverables:** Actual Date and Verified By show the red `*` at the Deliverables step, and Submit is refused until every deliverable has both: "Every deliverable needs its Actual Date and Verified By before the follow-up." Save still works without them.

---

### Change 105: Evidence files on risk plan deliverables

A risk plan's Deliverables step (where an improvement promoted to an action plan also ends up) has a "Deliverable evidence" files area below the table (`DeliverableEvidence`). Whoever works the step adds and removes files while it is open; afterwards they show as links. The files belong to the plan, not to a row, so a line under the title asks to name each file after its deliverable (`data-hint` on a files block). A deliverable's Responsible who does not own the step does not upload files.

---

### Change 106: Audit notification prepared by QA and accepted by the Laboratory Manager

**Problem:** Anyone could create and prepare an audit notification, and the Laboratory Manager's signature only acknowledged it. The lab confirmed that QA prepares and approves the notification, and that the Laboratory Manager accepts the audit's dates and scope.

**Fix:**

- **Creating:** only QA sees Schedule Audit (`NEW_ROLES`, a list's create button by role), and the Preparation step is QA's.
- **Acceptance:** the Laboratory Manager's signature is "Accepted" (Accept and sign). Its confirmation says "I accept the audit's dates and scope as stated in this notification.", and the same text is saved in the signature row's Reason. The audit moves on as before.
- **Wording:** the Notification step's text, the field label (Laboratory Manager (acceptance)) and the notification email say accept instead of acknowledge.
- Notifications already signed as "Acknowledged" still count as signed.

---

### Change 107: Audit notification edited while in draft

**Problem:** A notification at Draft opened read-only, so correcting its dates, scope or agenda before notifying meant returning it to its creator.

**Fix:** At Draft, QA edits the Preparation fields and the agenda and saves them as often as needed (`editable` on the step). **Approve and sign** saves any pending edits with QA's signature and moves it to Notified, as before; the step's checks still apply. After that the fields are read-only. An editable step 1 whose next step starts with a signature (`signOnStart`) submits with that signature. A notification no longer offers Return at any status: the draft no longer needs it, and the notified terms stay as notified (spec Data Integrity Rule).

---

### Change 108: Audit dates within the programme month, and a return with proposed dates

**Problem:** A notification linked to a programme line could take dates in any month, and the Laboratory Manager could only accept the notified dates. The lab wants the audit held in the month the programme planned, and the Laboratory Manager able to propose other dates.

**Fix:**

- **Dates within the month:** when a notification has a Programme Line, Audit Start Date and Audit End Date must fall in that line's planned month of the programme's year (from the first month to the last with several lines). The date pickers offer only those days, updated as lines are picked, and creating, saving or notifying with dates outside them is refused with a message naming the month (`auditMonthSpan()`, the audits' `dates` rule and gate). With no line there is no limit.
- **Return with proposed dates:** at the Notification step, the Laboratory Manager can return the notification instead of accepting it. The dialog asks for a proposed start date (required), an end date (optional), both within the same month, and a note. It goes back to Draft for QA, logged as "Returned" with the reason "Proposed: <start> to <end>. <note>", and QA's approval no longer counts.
- **Back at Draft:** the top of the record shows the return with the proposal. QA changes the dates, saves and approves again, which starts a new round of signatures.
- A return of a signature that started its step (`signOnStart`) goes back to the step before it, which works on it again.

**Not done in this change:** limits on the Notification Date (not after the audit starts, a minimum notice) and on the agenda's dates (within the audit's dates), asked to the lab.

---

### Change 109: Management review chaired by QA, actions approved by the Director

**Problem:** The review assumed the Director chaired it: the Chair field said "Top Management", QA's signature only reviewed the minutes, and the Director approved them with no say on the actions. The lab confirmed that QA chairs the review and writes the minutes, the Director approves the actions and who carries each one out, and QA follows them up.

**Fix:**

- **Chair:** the field is labelled "Chair" (QA), with no preselected value.
- **QA's signature:** "Prepared" (Prepare and sign): QA wrote the minutes.
- **The Director, before approving:** once QA has signed, the Director fills or changes each action's Responsible and Due Date on the output cards (`own` on `reviewOutputs`), with their own Save. Approving is refused while an action has no Responsible or Due Date. The Director's "Approved" confirmation says "I approve the actions and the people responsible for them.", saved in the signature row's Reason.
- **Saved with the signature:** a signer's own rows not saved yet are saved first when they click to sign (`rgOwnSave()` before `saveWork()`), so the check reads them.
- **Actions step:** QA only.
- **Printed minutes:** the signatures read "Chaired and prepared by" (QA) and "Approved by" (the Director).

**Not done in this change:** QA still fills Responsible and Due Date on each output before signing, since they are required there; the Director can change them.

---

### Change 110: Improvement evaluated by the Laboratory Manager and QA

**Problem:** Either the Laboratory Manager or QA reviewed an improvement and chose the decision alone, with no signature. The lab confirmed that both review it: the Laboratory Manager checks that it has sound technical support, and QA checks that it meets the standard (ISO/IEC 17025:2017).

**Fix:**

- **Evaluation step:** step 2, renamed from Review. The Laboratory Manager starts it by signing a technical review, with a written assessment (`signOnStart`, `comment`); the signature fills `ReviewedBy` and `ReviewDate`, and the status moves to Under Review. QA is then told.
- **QA's standards review:** QA gets the step's form (Decision, Rationale, Target Decision Date) with Save, and signs with a written standards review, which submits the decision and sets the status as before. As the last signature it fills `ApprovedBy`, `ApprovedDate` and `SignatureMeaning`. The decision can't be chosen before the technical review.
- **Form:** the Reviewed By and Review Date inputs are gone; the signatures under the step show who reviewed and when, with both comments.
- **Return:** QA's Return goes back to Submitted and clears the technical review, so the Laboratory Manager reviews it again.
- **Sign-offs in general:** a later signer can be marked `form` (fills the step after the earlier signatures, which then don't lock it; the edited-after-signing check starts from their signature). A signature that starts a step can ask for a comment, and the comment window's title can be set per signer. A return also clears a signature's own date column (`dateField`, the programme's `ApprovalDate` too).

**Not done in this change:** Promote to Action Plan still moves the idea without QA's signature, as it did before.

---

### Change 111: Cancel risk plans and improvements

**Problem:** Risk plans and improvements had no Cancelled status, so one entered by mistake or duplicated stayed open. The lab answered that QA or the Laboratory Manager should be able to cancel them.

**Fix:** both lists have the Cancelled status, as a closing status (`CLOSED_STATUSES`), and are in `CANCEL_LISTS`. On them only QA and the Laboratory Manager get Cancel record, at any open status (`CANCEL_ROLES`), with the required reason. A cancelled record drops out of the open counts, My Work and aging, its stepper stops at the step it was cancelled on, and its links stay. The status filters list Cancelled from the lists' choices.

**Not done in this change:** the creator cancelling a duplicate before anyone works on it (next change).

---

### Change 112: The creator cancels a duplicate

**Problem:** Someone who entered a record by mistake or twice had to ask the step's owner or QA to cancel it. The lab answered that whoever created it should be able to cancel it, with a justification.

**Fix:**

- **Who:** on every list with Cancel, the record's creator gets Cancel record while it waits for its next step to start (a complaint still New, an improvement still Submitted), whatever their role. Once someone starts the next step, the usual rules apply. The cancellation logs the creator's own role.
- **Reason:** for the creator it starts with "Duplicate of " (`value` in `askReason()`), which they complete or replace; the suggested text alone is refused.
- **New records:** a record opened right after it is created now knows its creator (`afterCreate()` sets it), so the button shows without reopening the record.

**Not done in this change:** a link to the original record; its ID goes in the reason.

---

### Change 113: One role per person

**Problem:** The lab answered that one person must not hold two roles, and the app must not show one person acting as two, except the QA Manager who may also be Lead Auditor and the Laboratory Manager who may also be Auditor. A user with several roles could give two signatures on the same step, for example reviewing as Laboratory Manager and approving as QA.

**Fix:**

- **One signature per step:** someone who already gave a valid signature on a step can't give another one on it, under any role. They see "You already signed <step> as <role>. Another person must sign it as <role>." instead of the button, and the record leaves their My Work. Signatures on other steps of the record, and on a step reopened by a return, are not affected.
- **Role combinations:** only the pairs in `ROLE_PAIRS_ALLOWED` may go together. A user holding any other pair sees "About your roles" at the top of My Work ("Some of the roles on your account (...) are meant to be held by different people. Please contact the site administrator."). The Lab overview lists every active user holding such roles, one per line. Nothing is blocked: the roles are corrected in `LS_QE_Users`.
- **Where it applies:** on every site except the dev site (`ONE_ROLE_OFF_SITES`), where one test account holds every role. Turning it off anywhere else takes a change to the app's file, not a setting.

**Not done in this change:** whether the Laboratory Manager and the Laboratory Director can be one person is asked to the lab; until then that pair is not allowed.

---

### Change 114: Change history visible only to managers, the Director and site owners

**Problem:** Every user saw a record's History tab and the edited-after-signing notice. The lab wants the change history visible only to the Laboratory Director, the Laboratory Manager and the QA Manager.

**Fix:** the History tab and the edited-after-signing notice show only to the roles in `HISTORY_ROLES` and to the site's owners (`canSeeHistory()`). A site owner is anyone who can manage the site's permissions (Full Control, or a site collection administrator), read once when the page loads (`loadOwnerFlag()`); if that can't be read, the user is not treated as an owner. For everyone else the tab is hidden, a view left on it moves to Details, and the record's versions are not read. Signatures, the stepper, the notices of returns and cancellations and the Client contact tab are unchanged.

**Not done in this change:** SharePoint's own version history of the lists stays open to anyone who can open them; restricting it needs SharePoint permissions.

---

### Change 115: FMEA as an attached file

**Problem:** A risk plan's FMEA (spreadsheet FE QP15.01) was a link (`FMEARef`), which breaks when the file is moved or renamed. The lab asked whether a link or a file is better.

**Fix:** Impact Assessment has an evidence files block, "FMEA Risk Assessment (FE QP15.01)", in place of the link: files go to the record's folder in `LS_QE_Files` with `EvidenceField` = `FMEA`, and show as links on the other steps. The block is always shown; the amber hint that appears when an area's level is High now asks to attach the spreadsheet, and stays a hint. `FMEARef` is no longer saved or shown.

---

### Change 116: NCW classification chosen at Reporting

**Problem:** An NCW's Classification (Analysis / Process or QMS) was asked at Validation. QA confirmed that who validates the record depends on it, so it has to be known before that step.

**Fix:**

- **Reporting:** Classification is required when the record is registered, with nothing preselected.
- **Validation:** shows it read-only at the top, with a note to return the record to Reporting when it is wrong. The person who created the record (or QA) corrects it and resubmits.
- **Closing:** unchanged; the Laboratory Manager can still correct it before signing. A record from before this change with no classification gets it there, or by returning it to Reporting.

**Not done in this change:** Validation still goes to the Laboratory Manager for both classifications. The choices have no explanation, since the lab has not given a definition of each.

---

### Change 117: NCW steps worked by QA or the Laboratory Manager by classification

**Problem:** The Laboratory Manager worked every step of an NCW after Reporting. QA confirmed that Validation and Immediate Actions depend on the classification, and that the Laboratory Director may also act where the Laboratory Manager is the owner.

**Fix:** the steps take their owner from the record's `RecordClass` (`ncwOwners()`):

| Step | Analysis / Process | QMS |
| --- | --- | --- |
| Validation | QA Manager | Laboratory Manager (Director as delegate) |
| Impact Assessment | Laboratory Manager (Director as delegate) | Laboratory Manager (Director as delegate) |
| Immediate Actions, CA Decision | Laboratory Manager (Director as delegate) | QA Manager |

- **Where it shows:** who can work the step, the pending notice, My Work, the Lab overview, the notification events and `PendingRoles` all follow it.
- **No classification:** a record from before Change 116 stays with the Laboratory Manager.
- **Returns and cancellations (every list):** the Return window names the step's owner on that record, and the log keeps the role the user acts with there. Both used the step's general role before.

**Not done in this change:** Impact Assessment and CA Decision are not in QA's answer. The first stays with the Laboratory Manager and the second goes with Immediate Actions, since they open together; both are asked to QA. So is whether the Director may act for the Laboratory Manager in the other processes. The `PendingRoles` of an NCW already open is updated on its next change.

---

### Change 118: Risk deliverables: only the verifier fills the Actual Date

**Problem:** Since Change 103, the Responsible of a deliverable filled its Actual Date. QA has now asked that only the person who verifies it does.

**Fix:** at the Deliverables step, Actual Date and Verified By are filled together by whoever verifies the deliverable, never by its Responsible (`dlCanVerify()`):

| Responsible | Who fills Actual Date and Verified By |
| --- | --- |
| Anyone else | Laboratory Manager |
| The Laboratory Manager | QA, or another Laboratory Manager |

- **QA's rows:** QA doesn't work the step, so they edit only the Laboratory Manager's deliverables, with their own Save.
- **Verified By:** the Responsible is not offered, and a save that names them is refused.
- **What it waits for:** while one of the Laboratory Manager's own deliverables is open, the record's "Pending" line names QA, and so does the message of a refused Submit.

**Not done in this change:** QA verifying the Laboratory Manager's deliverables is not in the lab's answer; it follows the corrective action's items and is asked to QA. QA gets no email or My Work entry for them. The Responsible has no way in the app to say a deliverable is finished, so it stays in their open action items until it is verified.

---

### Change 119: Auditor goes with any role

QA confirmed that any role may also be Auditor, not only the Laboratory Manager. The role notices of Change 113 (My Work and the Lab overview) no longer count Auditor (`ROLE_WITH_ANY`). The QA Manager as Lead Auditor is the only other combination allowed (`ROLE_PAIRS_ALLOWED`), and one signature per person on a step still applies.

---

### Change 120: Correcting a record without returning it

**Problem:** A mistake in a submitted or signed step could only be fixed by returning the record, which reopens the step and clears its signatures. QA asked that QA or the Laboratory Manager can correct it with a justification, with the correction shown on the record and in its History.

**Fix:** a **Correct** button on open records, for QA and the Laboratory Manager (`correctRole()`).

- **When it shows:** on the current step, when the user doesn't have it open to work on: submitted and waiting for the next step to start, returned to its creator, signed and waiting for the next signature, or worked on by someone else with something already filled in.
- **Correcting:** the step's form opens with **Save correction** and **Stop correcting**. Saving asks for the reason. A step already submitted or signed must stay complete: its required fields and conditions are checked.
- **What doesn't change:** the status and the signatures. A returned record still waits for its creator to resubmit it.
- **Record of it:** each step corrected gets a "Corrected" row in `LS_QE_Signatures` with the person, role, reason and version. The step shows "Corrected by (name, role), date: reason", and History marks the version as "(correction)". It is not flagged as edited after signing; changes made outside the app still are.
- **Tables:** their rows can be corrected too, with each table's own rules on who fills what. The versions don't hold rows, so the reason names the tables changed.
- **Audits and Management Review:** only QA corrects the programme, reports and reviews (`CORRECT_ROLES_BY_LIST`), since the Laboratory Manager is one of the people audited. A notification that was sent has nothing to correct.
- **Not in a correction:** evidence files, which upload and delete at once with no reason; creating linked records; and the NCW's classification at Closing once the Laboratory Manager has signed, since it decides who approves.

**Not done in this change:** earlier steps already signed wait for QA's answer. Also asked to QA: whether only QA should correct audits and reviews, whether someone may correct a record that concerns them, and whether the person who filled the step should be emailed.

---

### Change 121: FMEA required on every risk plan

**Problem:** The FMEA file was optional, and its notice showed only when an area's impact was High. QA asked for it on every plan.

**Fix:** the FMEA files block at Impact Assessment shows the red `*`, and the step can't be submitted without a file ("Attach the FMEA spreadsheet (FE QP15.01)."). Save still works without it. The notice always shows, and no longer depends on the impact levels.

**Not done in this change:** it applies to every plan type, including opportunities and improvements promoted to an action plan; whether those need it is asked to QA. Plans already past Impact Assessment are not asked for it unless they return to that step.

---

### Change 122: New risks need their own action plan

**Problem:** At a risk plan's follow-up, "Were new risks introduced?" could be Yes with no plan for them, or be left empty. QA asked that the new plan be raised.

**Fix:** at Effectiveness:

- **Required answer:** the question shows the red `*`, so the step can't be submitted without it.
- **Yes needs a plan:** the submit is refused until a plan is created from this one with "Create linked Action Plan" ("Create the linked action plan for the new risks first."). A cancelled plan doesn't count. Save still works.
- **Why the button shows:** a text next to it says "Required" for new risks, or "Optional" when the action was not effective, which also shows the button.
- **Once created:** the step shows the plan's ID as a link, with its status, instead of the button. If that plan is cancelled, the button comes back; the Linked records line still lists it.

**Not done in this change:** plans already closed are not checked. Making the question required was not in QA's request; without it, the rule could be skipped by leaving it empty.

---

### Change 123: Audit notification and agenda dates

**Problem:** The notification date and the agenda's dates were not checked against the audit's dates, and each agenda date was picked by hand. QA confirmed that the notification comes before the audit starts, that the agenda stays within the audit, and that its dates follow the day number.

**Fix:** on the audit notification:

- **Notification date:** must be before the Audit Start Date. The calendar offers only earlier days, and creating, saving or submitting with a later one is refused, also when only the start date changes.
- **Agenda date:** worked out from the day number (day 1 is the start date) and read-only. Changing the start date moves the agenda's dates, which are saved with the audit.
- **Agenda limit:** a row whose day falls after the Audit End Date is marked, and stops the save with its row and day, also when the end date is shortened later.

**Not done in this change:** the maximum length of an audit (4 days), which waits for QA to say whether they are calendar days. Drafts with agenda dates that don't match their day number show the corrected date and store it on the next save; notifications already sent are not checked.

---

### Change 124: Checklist evidence on C, and QA's review shown as next

**Problem:** A checklist row marked C could be completed with no evidence. After completing it, the auditor only saw a short message, and the audit's page still said it waited for the Lead Auditor. QA asked for the evidence and for a notice that the review is theirs.

**Fix:**

- **Evidence on C:** "Objective Evidence Sampled" shows the red `*` on a row marked C, and Complete Checklist is refused while a C row has none ("C needs its evidence:", naming the clauses). Rows still save one by one without it.
- **Notice in the checklist:** while it is Completed, the checklist says it waits for review by the Quality Assurance Manager; for QA, that the review is theirs, with Review and submit or Return.
- **On the audit:** while its checklist is Completed, the audit's page says "Pending Checklist: review by Quality Assurance Manager" in place of the Lead Auditor.

**Not done in this change:** the evidence is text on each row; files under Audit evidence belong to the whole checklist and don't count. The audit stays in the Lead Auditor's My Work, and its pending role stays the Lead Auditor, while QA reviews; QA has the checklist in My Work. Checklists completed before this change are not checked again unless returned.

---

### Change 125: Findings without the corrective action text

An audit report's findings no longer have "Corrective Action (rationale / plan)" (`CorrectiveActionText`), at QA's request: the actions are in the linked corrective action. The Description takes its place on the card. Text already saved stays in the list but is no longer shown.

---

### Change 126: Complaint closing report

**Problem:** A closed complaint had no report. Its information is spread over the record's steps, and QA needs the lab's form FM QP12.01 filled in, to send to the client and to keep.

**Fix:** a complaint with status Closed – Justified or Closed – Resolved shows **Closing report** at the top of its record, to the roles that send client emails:

- **Actions summary:** opens with a default text in English that can be edited and is required. It lists the immediate actions of the linked nonconforming work and the action items of the linked corrective action, each under its ID, and leaves out a record with no actions. With neither, it uses the complaint's own closing actions. Feedback, and complaints that don't proceed, have a sentence that says so. "Use the default text" brings the default back.
- **Preview:** opens the PDF in a new tab. Nothing is saved.
- **Save report:** saves the summary on the complaint (`ClosingSummary`) and the PDF with its files, in `LS_QE_Files`, as `<ID> Complaint Report.pdf` (`EvidenceField` = `ClosingReport`). If it fails, the complaint stays closed and it can be tried again.
- **Once saved:** everyone who sees the complaint gets **Open report**, and the button becomes **Make the report again**, which replaces the file (the library keeps the earlier versions). It can be attached to a client email like the complaint's other files.
- **What it holds:** the form's fields from the complaint, the last Closing signature as the approval, and the form's cover page with its fields empty. Conflict of interest details and return reasons are never included.

The PDF is made in the browser, with a library and a font loaded from two public sites (`cdnjs.cloudflare.com` and `cdn.jsdelivr.net`) when it is needed. No complaint data is sent to them.

**Not done in this change:** the boxes the app does not record stay blank (who notified the receipt and how, the notice of the evaluation's results, the date of the closing notice, Internal ID #). The form's revision and effective date are fixed in the code (`CR_FORM`). Those boxes, the cover page's content, the footer's text and the sentences for feedback and complaints that don't proceed are asked to QA. In History, saving the summary shows as a change with no form field.

---

### Change 127: Auditor competence as attached files

On an audit's notification, Auditor Competence Evidence is now an evidence files block in place of a typed link, at QA's request. Files picked while scheduling the audit upload once it is created, to its folder in `LS_QE_Files` with `EvidenceField` = `AuditorCompetence`; they can be added or removed during Preparation and show as links afterwards. If one fails to upload, the audit is still created and the message names it. The evidence stays optional. `AuditorCompetenceRef` is no longer saved or shown, so a link saved before this change has to be attached again as a file.

---

### Change 128: Complaints are Internal, and history is visible to everyone

QA answered that everyone in the lab may see complaints and any record's change history. New complaints now start as Internal, like every other record (`RECORD_CONTROL`); the three options stay, and complaints already saved keep their value. The History tab and the edited-after-signing notice show to every user on every record, which reverses Change 114: `HISTORY_ROLES`, `canSeeHistory()` and the site owner check (`loadOwnerFlag()`) are removed.

**Not done in this change:** the confidentiality class is still a label. Whether a record marked Customer-Confidential should be seen by fewer people is asked to QA.

---

### Change 129: QA records the effectiveness

**Problem:** A corrective action's Effectiveness and Closing opened together under Verification, both for the Laboratory Manager. The lab answered that QA records the effectiveness, the Laboratory Manager reviews the closing and QA approves it.

**Fix:**

- **Effectiveness** belongs to QA, at Verification. It can be submitted once every control is Effective or Not Effective.
- **Closing** has its own status, Awaiting Closure (a new choice in the list's `Status`), and still belongs to the Laboratory Manager, who reviews it before QA or the Director approves it. The pending notice, My Work and the notification events follow this order.
- **Return:** the Laboratory Manager returns a closing to QA, at Verification. QA, at the approval, returns it to the Laboratory Manager.
- Corrective actions that were already at Verification now wait for QA, and keep what was written in their closing.

**Not done in this change:** whether QA can own a corrective action about the management system or from an external audit is asked to the lab.

---

### Change 130: The checklist has the standard's requirements

**Problem:** `REF_ISO17025_Clauses` held example rows with filler text, so no real audit could use the checklist. In the programme, the clause 5 groups had no topic and 8.8–8.9 left out management reviews.

**Fix:**

- **Requirements:** the list now has the text of ISO/IEC 17025:2017, sections 4 to 8, which QA and the Laboratory Manager approved using as it is. It has 233 rows: 141 requirements to mark, 46 headings and 46 notes.
- **Lettered items:** they are part of their clause's text, on lines of their own, and are marked together with it. In the example rows each one was a row to mark.
- **Source:** the checklist's header shows "Requirements from: ISO/IEC 17025:2017", kept in each checklist's `TemplateVersion`.
- **Programme topics:** 5.1–5.3 and 5.4–5.7 are "Structural Requirements", and 8.8–8.9 is "Internal Audits; Management Reviews". A line saved before this change gets its topic the next time it is saved.
- **Loading script:** `load_iso_clauses.js`, run in the browser console, sends the example rows to the recycle bin, adds the real ones and compares the list with the source text at the end. It can be run again safely. It is not in this repository because it contains the standard's text: it is stored separately, and is needed again for the production site.

**Not done in this change:** checklists generated before keep their example rows. QA still has to compare the loaded list with the standard before the first real audit.

---

### Change 131: Client emails from a template card

**Problem:** the Email client window showed everything at once (template list, addresses, subject, body, field buttons and attachments), although most of the time the user only wants to choose a template and send it.

**Fix:** the window (`m-mail`) now has three views:

| View | What it shows |
| --- | --- |
| Templates | A card per template with its subject, the process's own first and then the general ones. **Write without a template**, at the bottom, opens the editor empty |
| Finished email | To, Cc, the attachments and the email as the client will get it, read-only |
| Edit text | The full editor, with its Preview, for this email's text |

- **Missing values:** where the record has no value for a field, the finished email has a box to type it. What is typed fills that field everywhere in this email, and is not saved on the record.
- **Send email:** with a box empty, it shows an error that names the missing values, marks the boxes in red and sends nothing. An empty or invalid To works the same way.
- **Edit text** keeps what was typed in the boxes, as part of the text. The contact log marks the template as "(edited)" only when the text was changed there.
- **Going back to the templates** keeps To, Cc and the attachments, and asks first when written text would be lost. Closing after only choosing a template no longer asks.
- **No client email:** a note under To says the record has none.

---

### Change 132: No message when the lists load

The green "Loaded x list(s) from SharePoint." message is gone, on page load and on My Work's Refresh, and so are the routine console messages. The page also no longer asks SharePoint for all the site's lists before loading, a request that was only used for those messages. The error naming a list that could not be loaded stays, with its console warning. If SharePoint can't be reached on page load, an error now says so; before, the page only looked empty.

---

### Change 133: Windows open at the top

A window (form, record, checklist, emails, closing report) could open scrolled down to where it was last left. Every window now opens at the top, and so do the views inside the client email and email templates windows, and a record when its correction is stopped. An error shown on the page, with no window open, scrolls the page up to it. Closing a window leaves the page behind it where it was.

---

### Change 134: A warning before closing the page with unsaved changes

**Problem:** closing a window in the app asked about unsaved changes, but closing or reloading the browser tab lost them without a word.

**Fix:** the browser asks before the page closes, reloads or goes somewhere else (`pageUnsaved()`) when something would be lost:

- Changes in an open form, in a record's step or table rows, in a client email, an email template, a logged contact, the closing report's summary, or a reason being written.
- A checklist row that could not be saved, or a text still being typed in one.
- A save still waiting for SharePoint's answer, including the notifications written after it.

With nothing unsaved, the page closes without asking.

**Not done in this change:** the question's text is the browser's own and can't be changed. Browsers skip it when the user has not clicked or typed on the page.

---

### Change 135: Filter the tables by person

**Problem:** the tables could be filtered by status, dates and categories, but not by the people on the records, such as who received a complaint or who owns a corrective action.

**Fix:** each table's header has a person picker and, next to it, a list of that process's person fields (`PERSON_FILTERS`):

- **Person alone:** finds the records where that person is in any of those fields. Choosing a field narrows it to that one, for example Received By. The fields include those filled automatically with the signed-in user, those chosen in the forms, and the signatures.
- **Who it offers:** the active users, with the signed-in user first, then the people on that table's records who are not active users, marked Inactive, so the records of someone who left can still be found. The forms still offer only active users.
- **Clearing:** the x in the person box clears the person and the field. Clear Filters clears them with everything else. The person filter works together with the search and the other filters.

**Not done in this change:** the people on a record's inner tables (for example, the Responsible of an action item) are not searched, since those rows are not loaded with the tables. Each person sees their own open ones in My Work.

---

### Change 136: Confirmations in the app's own window

**Problem:** submitting, signing and other actions asked for confirmation with the browser's own dialog, with only "OK" and "Cancel" to choose from and its warnings mixed into the text.

**Fix:** they all use the window that asks about unsaved changes (`askConfirm()`, built on `askUnsaved()`). Its title is the question and its button names the action, for example "Approve and submit".

- **Where:** starting, submitting, resubmitting and signing a step; Mark as done on an action item; generating, completing and reviewing a checklist; creating the audit report; filling the management review's inputs; sending a client email and going back to the templates; replacing and removing files.
- **Notices:** a warning (a step left empty, programme lines never completed) and what a signature accepts (such as a High residual risk) show in their own boxes above the text.
- **Checked again:** the browser's dialog stopped the page and this one doesn't, so after a yes to a submission or signature the app checks the record again, and asks again if the result would be different.
- **Accidental answers:** the second click of a double click is ignored, and Tab stays inside the window.
- **Repeated files:** when new files are added together with some the record already has, there is a third choice, to add only the new ones. Cancel now adds none.
- **Empty step warning:** "Nothing has been filled in Closing yet" didn't show when the only values were the ones the app filled from the client contacts. Those no longer count.

**Not done in this change:** the question before closing or reloading the page is still the browser's, which doesn't allow another (Change 134).

---

## Current state summary

- **Forms:** 7 of 7 quality-event forms working with SharePoint persistence; if a save fails, the form stays open with its answers. Forms save only what was entered: decision dropdowns start empty and starred fields are required. Creating a record submits its first step and opens it in the record view; later steps are started, saved and submitted there, as updates of the same item, moving the record through its statuses in order. Saving shows a loading overlay. The complaint, NCW, Risks & Opportunities, Corrective Actions and Improvement forms have every field of their specs (except the Record-Control retention and confidentiality fields; `ExtentActionsRef` is unused, since it cannot hold related CAs). Every record type has its form.
- **Unsaved changes:** closing a window, or leaving a record for another one, asks first when something would be lost, with the choice to save where there is a Save. The browser also asks before the page is closed or reloaded with unsaved changes or a save on its way.
- **Confirmations:** submitting, signing, sending and removing ask first in the app's own window, with a button that names the action and any warning in its own box.
- **Data:** live SharePoint lists only, no seed data. Empty or unreachable lists show as empty.
- **Failed requests:** brief SharePoint failures are retried without the user noticing, and nothing is created twice. An error that remains gives its reason and what was saved, with a button that copies the technical details.
- **Dashboard:** live open counts on the 5 count cards, with the year's total underneath, a live attention banner and a live Recent Activity feed; the Next Assessment date, Forms & Records count, ISO clause count are hardcoded, and the Management Review card reads the reviews.
- **My Work:** a tab and a dashboard card list the records waiting for the signed-in user and the open action items where they are Responsible, with a count next to the tab's name. Records show 25 at a time with Load More, and a Refresh button reads the lists again. The Laboratory Director also sees a Lab overview: every open record and action item of the lab, with who it waits for, totals, and filters by role, person, process and state.
- **Change history:** a record's History tab, visible to every user, shows each save with the fields it changed, and its signatures at their version, from the list's version history. Every version appears: those that only changed who the record waits for show as a short "Pending" line.
- **Edited after signing:** a signed step lists every change made to its fields or grid rows after its signature (outside the app; corrections are not listed), with who and when; History marks those versions.
- **Client emails:** the email roles write templates per process in the Email templates window (opened from My Work or a record), with placeholders checked against the process and a preview. Complaints, NCW and CA records have a Client contact tab listing their emails and other contacts with the client, with their count (red when an email failed), also in History. The email roles send an email to the client from the record (Email client): they choose a template, see the finished email with a box for each value the record doesn't have, and can edit its text and attach the record's files or new uploads. The client's email, name and company come from the record or its source, and the email is queued in the contact log. They can also log a contact made another way (phone, in person). The notification fields of a step fill from the latest contact and are then locked. The queued emails are sent outside the app, which marks each one Sent or Failed (with the reason) on its card.
- **Complaint closing report:** a closed complaint's report is made in the lab's format (FM QP12.01) as a PDF, with an actions summary that is reviewed and edited first. It is kept with the complaint's files and can be attached to a client email.
- **Notification events:** every step submitted, signature needed, return, cancellation, closure, assignment and creation is written to `LS_QE_Events` with its message and recipients, including records moved by a save on another record, and each record keeps its `PendingRoles`; a link opens any record by its ID. The events are emailed, and a daily summary sent, outside the app.
- **Cross-app dependency:** the dashboard's documentation stats read the Document Register and process steps owned by Document Control, and a corrective action's picker reads its change requests.
- **Tables:** newest first, 10 at a time with Load More, a per-tab search box, status, date, category and person filters, and sortable ID and Date columns. Complaints show their complaint category, set at registration and fixed afterwards.
- **Aging and escalation:** open complaints, NCWs, corrective actions, risk plans and improvements show their escalation state (Due Soon, Overdue, Escalated) in the tables and their age and state in the record view; a complaint not acknowledged by the next business day is flagged. A complaint's target date is 29 calendar days after its receipt, or earlier. The windows are in `ESCALATION`, in business days (due soon 3, escalated after more than 1), skipping weekends and the lab's holidays.
- **Steps:** a stepper in every form and in the record view shows each process's steps and the record's current step; in the view, steps with a section are clickable. Done steps show as collapsed read-only sections, the current step as a form, and steps not reached as muted sections ("Not started", or "Not reached" on a stopped record). A step that does not apply to the record shows dashed in the stepper and "Not needed" in its section.
- **Positions:** next to a person on the complaint's and NCW's Evaluation and the corrective action's Participants, the position fills from `LS_QE_Users` (or the person's roles) and can't be typed.
- **NCW steps:** Reporting, Validation, Impact Assessment, Immediate Actions, CA Decision, Closing; an NC that does not proceed goes from Validation to Closing. Closing is reviewed by the Laboratory Manager and approved by QA (Analysis / Process) or the Laboratory Director (QMS), from the classification chosen at Reporting.
- **Corrective action owner:** each corrective action names an owner (Laboratory Manager or analyst) who works Root Cause and Action Plan, with the Laboratory Manager as delegate. An analyst assigns action items only to analysts. Root Cause needs a tool, the evidence text and a worksheet file before it is submitted. Action items are assigned by the owner, marked as done by their Responsible and verified by someone else; the corrective action moves to Verification once they are all verified. QA then records the effectiveness, and the Laboratory Manager reviews the closing (Awaiting Closure) before QA approves it.
- **Roles:** each step is worked on by its roles from `LS_QE_Users` (owners partly inferred, pending the lab's review); others see it read-only, with a notice of whose turn it is. A complaint's Evaluation, NCW / CA Decision and Closing follow its category's investigator, or the person the Laboratory Director assigns after a declared conflict of interest. An NCW's Validation, Immediate Actions and CA Decision go to QA or the Laboratory Manager by its classification, with the Director as the Laboratory Manager's delegate on them and on Impact Assessment. The header shows the user's position and roles from the same list.
- **Sign-offs:** Complaints (the investigator, then the Director), NCW and CA Closing, Risks Approval (the Director too when the residual risk is High), the Improvement's Evaluation (the Laboratory Manager's technical review, then QA's standards review with the decision), the Audit Notification (QA approves, the Laboratory Manager accepts), the programme's approval, the checklist's review and the report's closing take signatures in order from their roles, one per person on a step (except on the dev site); each is logged in `LS_QE_Signatures` and shown under its step, and the last one moves the status (on the notification, each one does).
- **Record control:** every main record has its confidentiality class and retention period, set at step 1 with a default per record type (`RECORD_CONTROL`; Internal for all, complaints included; retention 5 years or Permanent, 5 years by default). They are labels for now: they do not restrict access or enforce retention.
- **Evidence files:** complaints, NCW evidence, a corrective action's root-cause worksheets, a risk plan's FMEA and deliverable evidence, an audit's auditor competence evidence and the audit checklist take files, saved to the `LS_QE_Files` library in a folder per record. They can be changed only while their step is being worked on.
- **Grids:** Corrective Actions (participants, action items, effectiveness controls), Risks & Opportunities (impact assessment, deliverables), the audit agenda, the programme's schedule lines and the report's findings are filled as repeating grids saved to their child lists, with overdue rows flagged. A corrective action's action items can be ticked as extension actions (`ExtentActionsRef`). Without owning the step, the Responsible of a corrective action's action item marks it as done. A risk plan's deliverable gets its Actual Date and Verified By from the Laboratory Manager, or from QA when the Laboratory Manager is its Responsible.
- **Linked records:** buttons on Complaints, NCW, Corrective Actions, Risks & Opportunities and Improvement create the next record prefilled and link it back. The new record opens, with a Back to the first one, and every record shows its links in both directions.
- **Cancel:** the current step's owner or the QA Manager can cancel an open complaint, NCW, corrective action or audit, and QA or the Laboratory Manager an open risk plan or improvement; the creator can cancel any of them until its next step starts. A reason is required, logged in `LS_QE_Signatures` and shown on the record.
- **Return:** whoever is up can send a record back with a required reason, logged and shown on the record. Reopened signatures must be given again, and a record returned to step 1 goes to its creator to correct and resubmit.
- **Correct:** QA or the Laboratory Manager (only QA on audits and management reviews) can correct the current step with a required reason, without returning it. The status and signatures stay, and the correction shows on the step and in History.
- **Audits:** the tab has Audits and Programme sub-tabs, with a Stage column, and an audit shows five stages across its records (Planned, Notified, Audit, Report, Closed), each linking to its record. On the notification, QA edits the draft and approves it, with dates within the programme line's month, a notification date before the start date and an agenda whose dates follow its day numbers, the Laboratory Manager accepts it or returns it with proposed dates, and the Lead Auditor starts the audit once independence is confirmed or a conflict is explained. The yearly programme shows clause groups by month, with coverage, and an audit links to its lines, which then follow it to Scheduled and Completed. Each audit can generate a checklist with the requirements of ISO/IEC 17025:2017 (233 rows, 141 of them to mark), marked C, NC or NA by its team, with each row saved as it is marked (evidence required on C), and reviewed by QA, which the checklist and the audit show as next once it is completed. The report then turns each NC into a finding, followed up through NCWs and corrective actions, and closing it, with the Lead Auditor's signature and QA's approval, completes the audit and its programme lines.
- **Management Review:** its own tab, with the reviews' 15 fixed inputs (filled from the lists in the page), the meeting chaired by QA, who prepares the minutes, and the Director, who sets each action's Responsible and Due Date and approves them, outputs that raise linked records and close the review, and printable minutes.
- **Status rules:** each process's branches, closing results and closing conditions are applied on Save, Submit and signatures for Complaints, NCW, Corrective Actions, Risks & Opportunities and Improvement. A complaint closes only after the NCW or corrective action it raised, and needs an independent reviewer only when its investigator was involved. A blocked submit lists what is missing, the fields needed show the red `*`, and the approver of a risk plan can reject it, and must comment before approving one that retains a High impact area. A risk plan needs its FMEA file to leave Impact Assessment, and its deliverables must all be finished and verified before its follow-up. New risks found at the follow-up need their own linked plan before it closes.
- **Known gaps:** no hard lock of signed records (edits made outside the app are flagged, not prevented), Audits has all four of its lists. People and record pickers exist for every person and lookup field the forms have today. See `Roadmap.md` for the build order.
- **Permissions** are checked in the app only; SharePoint list permissions still decide who can edit the lists directly.
