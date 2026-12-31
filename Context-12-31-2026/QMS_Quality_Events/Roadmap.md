# Quality Events Platform (QMS): Roadmap

What is left to build in the Quality Events app, in the order to build it. `Documentation.md` describes what the app does today; this document describes where it is going. Field-level detail lives in `Form_Specs/` and `SharePoint_List_Schema_v01.md`. Build each form from its spec, not from this summary.

**Background:** before the split, the combined app had an App Guide (`QMS_Platform/docs/QMS_Platform_AppGuide_v01.md` in the Document Control repository). It describes the original static prototype and is out of date for this app. This roadmap keeps the parts that still apply to Quality Events.

---

## Goal

Replace the lab's paper and Word quality-event records with SharePoint lists, one per existing form: Complaints (QP-12), Nonconforming Work (QP-13), Risks & Opportunities and Improvement (QP-15), Corrective Actions (QP-16), Audits (QP-17) and Management Review (QP-18). The app digitizes the lab's existing processes and links the records together; it does not invent new ones.

**What "done" means:** an assessor can open a complaint, follow its `NCWRef` to the nonconforming-work record it raised, follow that record's `CARef` to the corrective action, see the extent-of-condition check, and follow the `DCRRef` to the document change request in Document Control. Each link is a real, clickable lookup, not narrative text. A Management Review record shows live counts pulled from these lists, not typed-in numbers.

---

## Where it stands

- All six quality-event forms create records in SharePoint, with sequential IDs. A record opens in a record view where each step is started, saved and submitted, moving it through its statuses. Roles, sign-offs and the status rules (branches, closing results, closing conditions) are built, except the rules listed under step 1.
- Person and lookup fields on the current forms use people and record pickers and are saved, so a corrective action can point to its NC and a risk plan to its source record, an audit finding included.
- Child lists are filled as repeating grids for Corrective Actions (participants, action items, effectiveness controls), Risks & Opportunities (impact assessment, deliverables), the audit agenda and the programme's schedule lines. The report's findings and Management Review's inputs and outputs are cards too. The person Responsible for a corrective action's action item fills its Actual Date without owning the step.
- The complaint, NCW, Risks & Opportunities, Corrective Actions and Improvement forms have every field of their specs, including the Record-Control retention and confidentiality fields.
- Audits has its tab structure, a finished notification (`LS_QP1701r01_AuditNotification`), the yearly programme (`LS_QP1704r01_AuditProgram`), the checklist (`LS_QP1702r01_AuditChecklist`), with the requirements of ISO/IEC 17025:2017, and the report with its findings (`LS_QP1703r01_AuditReport`).
- Management Review has its own tab, with its inputs, meeting, outputs and printable minutes.
- Open records show their age and escalation state (On Track, Due Soon, Overdue, Escalated), and complaints carry the lab's deadlines: acknowledgement in 1 business day, resolution in 29 days.
- A My Work tab lists the records waiting for the signed-in user and their open action items, with a count on the tab and a dashboard card, 25 records at a time and a Refresh button. The Laboratory Director also gets a Lab overview with all of the lab's open work.
- Each record has a History tab: who changed what and when, from the list's version history, with its signatures. Every user sees it.
- The app writes a notification event (subject, body, recipients, link) to `LS_QE_Events` for each step submitted, signature needed, return, cancellation, closure, assignment and creation, and keeps each record's `PendingRoles`. Two Power Automate flows send them: one emails each event, the other a daily summary to each person (complaints to acknowledge, escalated items, records and rows waiting for them). Both work on the dev site, in test mode. See `Power_Automate_Flows.md`.
- Client emails are done (step 8): the two lists, the template editor, the record's Client contact tab, the compose window with attachments, the client details of Complaints, NCW and CA, the "notified another way" entry and the prefill of the notification fields. The `QMS-QE_CustomerEmails` flow sends the queued emails with their attachments and writes back Sent or Failed; it works on the dev site, in test mode.
- A closed complaint gets its closing report, in the lab's format (FM QP12.01), as a PDF kept with its files and ready to attach to a client email. Its cover page and the boxes the app does not record stay blank until QA answers.
- Evidence files (complaints, NCW evidence, root-cause worksheets, FMEA and deliverable evidence, auditor competence, audit checklist) are saved to the `LS_QE_Files` library, one folder per record.
- On the dashboard, the five count cards show open records, with the year's total underneath, and the attention banner and Recent Activity feed are live. The Next Assessment date, Forms & Records count, ISO clause count are hardcoded; the Management Review card reads the reviews.

---

## Build order

### 1. Record detail, editing and status

Done: the record view with a stepper, the forms split by step, and step progression (creating a record submits step 1; Start, Save and Submit step move it through its statuses in order, as updates of the same item). Still to do:

- **Roles:** done: each step is worked on by its roles from `LS_QE_Users` (owners partly inferred, pending the lab's review). Done too: the notice in the record view saying which role a step is waiting for. Done too: sign-offs on Complaints, NCW and CA Closing and Risks Approval, logged in `LS_QE_Signatures`. Done too: Return, and Cancel on the lists that have the status. Done too: Correct, on the record's current step (earlier signed steps wait for the lab's answer). Done too: "Edited after signing", which flags changes made outside the app to a signed step. Done too: an NCW's steps by its classification. Done too: one signature per person on a step, and a notice for role combinations one person shouldn't hold. Still to do: the hard lock of signed records; sign-offs for the audit programme, checklist and report (step 4; the notification's are done), the NCW resumption authority and the complaint's independent reviewer (today they are named on the record and required before closing, but do not sign).
- **Status rules:** done for Complaints, NCW, Corrective Actions, Risks & Opportunities and Improvement: branches, skipped steps, the other closing results and the closing conditions. Done too: the NCW's Impact Assessment as its own step. Done too: the Director's authorization of risk plans with a High residual risk, and every deliverable finished before Effectiveness, its dates filled by whoever verifies it; the FMEA file on every risk plan; a linked plan for new risks found at the follow-up; an audit's notification date before its start, and agenda dates from the day number, within the audit; evidence on a checklist's C rows, and QA's review shown as next; the improvement's technical and standards reviews; a corrective action's effectiveness recorded by QA, with its closing under its own status. Audits and Management Review rules come with steps 4 and 5.

### 2. Lookups, people-pickers and the bridging actions

- People and record pickers: done for the current forms' person and lookup fields; reuse them for the fields of each new step.
- Record picker, parts that wait for other work:
  - Lookup fields of later steps have their pickers on Complaints, NCW and Corrective Actions, for linking existing records. `ExtentActionsRef` (Corrective Actions) holds the action items ticked as extension actions; related CAs use `RelatedCARef`.
  - Stricter per-field rules (for example offering only NCWs that need a CA and have none) once the lab confirms the processes; until then every record of the target list is offered except cancelled ones and the record itself.
- The spec's bridging actions: done for Complaints (Create NCW, Create Corrective Action, Raise Improvement), NCW (Create Corrective Action), Corrective Actions (Raise related CA, Raise Risk Plan), Risks & Opportunities (Create linked Action Plan) and Improvement (Promote to Action Plan), with a Linked records strip on every record. Still to do: **Raise DCR**, once its fields are agreed with Document Control; audit findings and weak points (step 4); Management Review outputs (step 5).
- The Corrective Action's `DCRRef` points to Document Control's `LS_QP1402r01_ChangeRequests`. This is a data link between the two apps' lists, not a link between the pages (the apps stay unlinked by decision). Both apps' lists are on the same site, so a normal lookup column works.

Steps 1 and 2 together deliver the traceability chain in the goal above.

### 3. Child lists

Done: the repeating grid, used for Corrective Actions (`…a_Participants`, `…b_ActionItems`, `…c_EffectivenessControls`), Risks & Opportunities (`…a_ImpactAssessment`, `…b_Deliverables`), the Audit Notification (`…a_AuditAgenda`) and the Audit Programme (`…a_ScheduleLines`). Still to do: reuse it for the findings and Management Review (inputs, outputs), and add views across records such as "my open action items".

### 4. Audits as four lists

Split Audits into its real structure: Program (QP-17.04) → Notification (QP-17.01) → Checklist (QP-17.02) → Report (QP-17.03).

Done: the tab's sub-tabs, the strip on an audit's view, the notification's flow, signatures and checks, the programme with its month grid and links to audits, the checklist with its marking screen and QA review, and the report with its findings, closing signatures and write-back to the audit and programme. Done too: the audit's five stages across its records, and the Internal Audit source on risk plans. The audits rework is complete.

- `REF_ISO17025_Clauses` has the standard's text on the dev site (233 rows, 141 to mark). QA has to compare it with the standard before the first real audit.
- Done: findings from NC rows, **Raise NCW** and **Raise Corrective Action** on each finding, **Create OFI** from weak points, and `PriorFindingsInput` on the programme's schedule lines.

This is the largest gap between the app and the specs.

### 5. Management Review

Done: its own tab (it was a sub-tab of Audits), the review with its 15 fixed inputs (filled from the lists in the page), the meeting with QA's and the Director's signatures, outputs that raise linked records and close the review, printable minutes, and the dashboard card. Still to do: automated flows to fill the inputs and to generate the signed minutes from the lab's Word template, Raise DCR from an output, escalation of overdue actions, and the complaint trend analysis (8.6.2).

### 6. Dashboard

- Replace the hardcoded Next Assessment date with list data.
- The ISO clause count needs a data source before it can be live (a clause-map list).
- Recent Activity could later say what changed and who changed it, from list version history and the Person fields.
- The Forms & Records count (`86`, on the doc-stats strip and in the compliance text) also needs a data source before it can be live.

### 7. Record control and e-signature (go-live gate)

Apply the Record-Control block from `Form_Specs/PlatformValidation_DataIntegrity_v01.md` (Appendix A) to every list. The validation package treats this as a requirement for go-live, not a finishing touch.

Done: the retention period and confidentiality class on every main record (set at step 1, defaults in `RECORD_CONTROL`), and the explicit approve action recording `ApprovedBy`, `ApprovedDate` and `SignatureMeaning` through the sign-offs. The audit trail shows in each record's History tab (its versions and signatures). Still to do: the confidentiality class restricting who sees a record, retention labels enforcing the retention period (a Microsoft 365 setting), versioning on every list, and the hard lock of signed records (edits after signing are flagged, not yet prevented). The same document's IQ / OQ / PQ test protocol is the sign-off before production.

### 8. Client emails

Emails to clients from a complaint, nonconforming work or corrective action, from templates per process that the users write. The Laboratory Director, Laboratory Manager, QA Manager and Customer Support edit the templates and send, at any status. The email can be edited, take a Cc and attachments (the record's files or new ones), and is sent from the lab's mailbox by the `QMS-QE_CustomerEmails` flow. Contacts made another way (phone, in person) are logged next to the emails, and the step's notification fields are prefilled from the latest contact. Sending does not count as a complaint's acknowledgement.

Done: the lists `LS_QE_EmailTemplates` and `LS_QE_ClientContacts` (schema §3.14, §3.15), and the template editor with the placeholders per process (opened from My Work and from a record), and the record's Client contact tab (its contacts as cards with their count on the tab, Refresh, and entries in History), and the compose window (Email client: a card per template, the finished email with a box for each missing value, an editor for its text, To and Cc, queued in the contact log). Attachments: the record's files or new uploads to its folder, 20 MB in total, renamed on a clash. Client details: Complaints (To from the submitter's email, name and company from the complaint) NCW (the external reporter, or else the submitter of the complaint escalated to it) and CA (its referenced NCW, or a complaint escalated straight to it). Notified another way: a short form that logs a phone, in-person or other contact as a Logged row. Prefill: the notification fields of Complaint Closing, NCW Evaluation and CA Closing fill from the latest contact that did not fail. Flow: `QMS-QE_CustomerEmails` sends each queued email from the lab's mailbox, with its attachments, and sets it Sent or Failed with the error (see `Power_Automate_Flows.md`).

---

## Dependencies on Document Control

- The dashboard's documentation stats and compliance text read Document Control's `LS_QP1401r01_DocumentRegister` and `LS_SOPProcessSteps` (read only).
- A corrective action's `DCRRef` links to a Document Control change request: the app reads `LS_QP1402r01_ChangeRequests` (read only) for its picker. Requests are created in Document Control; a "Raise DCR" button (step 2) waits until its fields are agreed with that app.
- Changes to those lists' columns in Document Control can affect this app.

---

## Production go-live

- Copy the lists from the dev site, then check the lookup columns and indexed columns.
- Upload the dashboard SVGs to `SiteAssets/QMS_DashboardImages/`.
- Add the `ClosingSummary` column to the complaints list, upload `Logo_Vertex_Full_transparent.png` to `SiteAssets`, and check that the lab's network allows `cdnjs.cloudflare.com` and `cdn.jsdelivr.net` (closing report).
- Load `REF_ISO17025_Clauses` with `load_iso_clauses.js`, which also removes the example rows. The script is stored outside the repository because it contains the standard's text. Delete any test checklists.
- Copy the email templates the lab wants to keep; leave `LS_QE_ClientContacts` empty (its dev rows are test contacts).
- Move the flows to production and take them out of test mode (`Power_Automate_Flows.md`, Go-live).
- Complete step 7 and the validation sign-off.
