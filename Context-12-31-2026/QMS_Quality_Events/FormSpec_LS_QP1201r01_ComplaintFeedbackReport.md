# Form Specification: Complaint & Feedback Report

**Master SOP:** QP-12 – Management of Complaints and Feedback  
**Form ID:** LS*QP1201r01 *(digital successor to FM QP12.01)\_  
**Form Title:** Complaint / Feedback Report  
**SharePoint List:** `LS_QP1201r01_Complaints`  
**ISO/IEC 17025:2017 Reference:** Clause 7.9 – Complaints  
**Document Status:** Draft (rev 02 — gap-analysis actions incorporated)  
**Updated:** 2026-12-23, from the lab's answers of November and December 2026: complaint categories, who investigates each one, conflicts of interest, the closing rules and signatures, the closing report, and complaints are Internal.

**Purpose:** To receive, evaluate, and resolve complaints and feedback from customers and other interested parties, and to generate objective evidence that each complaint has been acknowledged, investigated for validity, assessed for impact, and closed with the submitter notified. This form is the entry point of the quality-event chain: from here a valid complaint can branch into a Nonconforming Work investigation (QP-13) and/or a Corrective Action (QP-16), and feedback can seed an Improvement (QP-15/8.6). Feedback that does not proceed is retained as evidence of the evaluation decision.

---

## 1. Data Schema

_SharePoint List column definitions._

| Internal Name            | Data Type                                 | Required | Display Label                                         | Options / Default Value                                                                                                                                                |
| ------------------------ | ----------------------------------------- | -------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RecordID`               | Single Line Text                          | Yes      | ID #                                                  | Auto-generated `CMP{YY}{###}` (e.g., `CMP26001`), computed client-side by the app on submission. Read-only.                                                            |
| `Category` | Choice | Yes | Category | `Complaint`, `Feedback` |
| `ComplaintCategory` | Choice | No | Complaint Category | One of the nine categories in Section 01. No default. Required when `Category == "Complaint"`, empty for feedback. Fixed once saved; decides who investigates (section 3). |
| `ReceivedThrough`        | Choice                                    | Yes      | Received Through                                      | `Phone`, `Email`, `Letter`, `Website`, `In-Person`                                                                                                                     |
| `ReceivedBy`             | Person                                    | Yes      | Received By (Personnel)                               | Current user (auto-populated)                                                                                                                                          |
| `ReceivedDate`           | Date                                      | Yes      | Date Received                                         | Today (auto-populated)                                                                                                                                                 |
| `SubmitterCompany`       | Single Line Text                          | Yes      | Company                                               | —                                                                                                                                                                      |
| `SubmitterContact`       | Single Line Text                          | No       | Contact Person                                        | —                                                                                                                                                                      |
| `SubmitterAddress`       | Multiple Lines                            | No       | Address                                               | —                                                                                                                                                                      |
| `SubmitterEmail`         | Single Line Text                          | No       | Email                                                 | —                                                                                                                                                                      |
| `SubmitterPhone`         | Single Line Text                          | No       | Phone                                                 | —                                                                                                                                                                      |
| `Description`            | Multiple Lines                            | Yes      | Description of Complaint / Feedback                   | Plain text. Free description of the event as received.                                                                                                                 |
| `IsValid`                | Choice                                    | Yes      | Is the information valid and reliable?                | `Yes`, `No`                                                                                                                                                            |
| `ValidityRationale`      | Multiple Lines                            | Yes      | Why? (from analysis)                                  | Justification for the validity decision.                                                                                                                               |
| `ValidatedBy` | Person | Yes | Evaluated By | The complaint's one evaluator. |
| `ConflictDeclared` | Choice | No | Do you have a conflict of interest with this complaint? | `No`, `Yes`. No default. Required for complaints. Fixed once saved. |
| `ConflictNotes` | Multiple Lines | No | Conflict details | Required when `ConflictDeclared == "Yes"`. |
| `Investigator` | Person | No | Investigator (assigned by the Laboratory Director) | Filled only by the Laboratory Director, after a declared conflict. Required then. |
| `Proceeds`               | Choice                                    | Yes      | Does the complaint proceed?                           | `Yes`, `No`, `N/A (Feedback)`                                                                                                                                          |
| `ImpactAssessment`       | Multiple Lines                            | No       | Impact of the Complaint (incl. previous services)     | Required when `Proceeds == "Yes"`.                                                                                                                                     |
| `EvaluatedBy` | Person | No | Performed By | No longer used: it was the same person as `ValidatedBy`. |
| `EvaluatorPosition` | Single Line Text | Yes | Position | Position of `ValidatedBy`, filled from the users list. |
| `EvaluationDate`         | Date                                      | Yes      | Date of Evaluation                                    | —                                                                                                                                                                      |
| `NCWRequired`            | Choice                                    | Yes      | Does this require a Nonconforming Work investigation? | `Yes`, `No`                                                                                                                                                            |
| `NCWRationale`           | Multiple Lines                            | Yes      | Why? (from analysis)                                  | Justification for the NCW/CA branching decision.                                                                                                                       |
| `NCWRef`                 | Lookup → `LS_QP1301r01_NonconformingWork` | No       | Nonconforming Work Report ID                          | `Not Applicable` if `NCWRequired == "No"`.                                                                                                                             |
| `CARef`                  | Lookup → `LS_QP1601r01_CorrectiveActions` | No       | Corrective Action Report ID                           | Linked if a CA is raised.                                                                                                                                              |
| `ClosingActions` | Multiple Lines | No | Actions Taken to Address the Complaint | Numbered list of actions performed. |
| `ClosingSummary` | Multiple Lines | No | Actions summary | Plain text. The closing report's actions summary, reviewed by the user and saved with the report (Section 09). |
| `SubmitterNotified`      | Choice                                    | No       | Was the submitter notified of the outcome?            | `Yes`, `No`                                                                                                                                                            |
| `NotificationMeans`      | Choice                                    | No       | Means                                                 | `Phone`, `Email`, `Other`                                                                                                                                              |
| `NotificationMeansOther` | Single Line Text                          | No       | Means (other)                                         | Visible when `NotificationMeans == "Other"`.                                                                                                                           |
| `NotifiedBy`             | Person                                    | No       | Notified By / On                                      | —                                                                                                                                                                      |
| `AcknowledgementSent`    | Choice                                    | No       | Receipt acknowledged to complainant? (7.9.3)          | `Yes`, `No`, `N/A (anonymous)`                                                                                                                                         |
| `AcknowledgementDate`    | Date                                      | No       | Acknowledgement Date                                  | Timestamp receipt was acknowledged to the submitter.                                                                                                                   |
| `IndependentReviewer` | Person | No | Outcome Reviewed/Approved By (independent) | Required only when the investigator was involved (Section 06). A Laboratory Manager or the Laboratory Director who did not receive or evaluate the complaint (7.9.6). |
| `IndependenceConfirmed`  | Choice                                    | No       | Independence confirmed?                               | `Yes – reviewer not involved in original work`, `No – single handler` (blocks closure until an independent reviewer is assigned).                                      |
| `RelatedSampleID`        | Single Line Text                          | No       | Related Sample ID                                     | Traceability.                                                                                                                                                          |
| `RelatedTestReport`      | Single Line Text                          | No       | Related Test Report #                                 | Traceability.                                                                                                                                                          |
| `RelatedMethodSOP`       | Lookup → `LS_QP1401r01_DocumentRegister`  | No       | Related Method / SOP                                  | Traceability.                                                                                                                                                          |
| `ImprovementRef`         | Lookup → `LS_QP1503r01_Improvement`       | No       | Improvement Raised                                    | Set when feedback/complaint is turned into an improvement opportunity (8.6.2).                                                                                         |
| `DueDate` | Date | No | Target Resolution Date | 29 calendar days after `ReceivedDate`, or earlier. Drives aging/escalation. |
| `AgeDays`                | Calculated                                | No       | Age (days)                                            | `TODAY − ReceivedDate` while open. Read-only.                                                                                                                          |
| `EscalationState`        | Calculated Choice                         | No       | Escalation                                            | `On Track`, `Due Soon`, `Overdue`, `Escalated`.                                                                                                                        |
| `Status`                 | Choice                                    | Yes      | Status                                                | `New`, `Acknowledged`, `Under Evaluation`, `Proceeding – Investigation`, `Escalated to NCW`, `Escalated to CA`, `Closed – Justified`, `Closed – Resolved`, `Cancelled` |
| `MgrSignoff` | Person | No | Laboratory Manager Sign-off | First closing signature, when the investigator signs as the Laboratory Manager. |
| `QASignoff` | Person | No | Quality Assurance Sign-off | First closing signature, when the investigator signs as the QA Manager. |
| `DirectorSignoff` | Person | No | Laboratory Director Sign-off | Second and last closing signature. |
| **Record control**       | —                                         | —        | —                                                     | See common Record-Control block (retention, confidentiality, audit trail, e-signature) in `PlatformValidation_DataIntegrity` resources. A complaint starts as `Internal`, and everyone in the lab may see it.                                |

> **Data Integrity Rule:** Once `Status` moves past `"Under Evaluation"`, the `Description` and `Category` fields become read-only to preserve the original record of what was received. Validity and proceed decisions, once signed, are appended rather than overwritten (version history retained).

---

## 2. Form Layout & Logic

### Section 01 – General Information

**Fields:** `Category`, `ComplaintCategory`, `ReceivedThrough`, `RecordID`, `ReceivedBy`, `ReceivedDate`  
**Logic 1:** `RecordID`, `ReceivedBy`, and `ReceivedDate` are auto-populated and read-only. `Category` and `ReceivedThrough` render as radio buttons.  
**Logic 2 – Complaint category:** IF `Category == "Complaint"`, THEN `ComplaintCategory` is mandatory. It can't be changed after the complaint is registered, not even when it is returned. The category decides who investigates it:

| Complaint category | Investigator |
| --- | --- |
| Long wait times (technical team turnaround) | QA Manager |
| Documentary errors in test reports | QA Manager |
| Quality of Service: laboratory services | QA Manager |
| Poor customer service (technical team or Customer Support) | QA Manager |
| Poor customer service (QA personnel) | Laboratory Manager |
| Nonconforming work or CAPA not effective | Laboratory Manager |
| Delivery times related to QA | Laboratory Manager |
| Methods or procedures (written, reviewed or approved by QA) | Laboratory Manager |
| Complaint process (acknowledgement or closing late) | Laboratory Manager |

Feedback goes to the Laboratory Manager.

---

### Section 02 – Submitter

**Fields:** `SubmitterCompany`, `SubmitterContact`, `SubmitterAddress`, `SubmitterEmail`, `SubmitterPhone`  
**Logic:** Always active. If `Category == "Feedback"` and submission was anonymous, submitter fields may be left blank (guidance text: _"Complete as much submitter information as available; anonymous feedback is permitted."_).

---

### Section 03 – Description

**Fields:** `Description`  
**Logic:** Always active during intake. Becomes read-only after evaluation begins.  
**Guidance text:** _"Record the complaint or feedback exactly as received, including dates, references, and the nature of the concern."_

---

### Section 04 – Evaluation

**Fields:** `ValidatedBy`, `EvaluatorPosition`, `IsValid`, `ValidityRationale`, `ConflictDeclared`, `ConflictNotes`, `Investigator`, `Proceeds`, `ImpactAssessment`, `EvaluationDate`  
**Logic 1:** `IsValid` and `Proceeds` render as radio buttons.  
**Logic 2:** IF `Proceeds == "Yes"`, THEN `ImpactAssessment` becomes mandatory and `Status` is set to `"Proceeding – Investigation"`.  
**Logic 3:** IF `Proceeds == "N/A (Feedback)"`, THEN hide `ImpactAssessment`; the record proceeds directly to Closing.  
**Logic 4 – Conflict of interest:** the investigator declares whether they have a conflict with the complaint. IF `ConflictDeclared == "Yes"`, THEN `ConflictNotes` is mandatory and the section passes to the Laboratory Director, who assigns another `Investigator`. That person works the evaluation, the NCW / CA decision and the closing, with the Director as delegate. The evaluation can't be submitted until someone is assigned.

---

### Section 05 – Nonconforming Work & Corrective Actions

**Fields:** `NCWRequired`, `NCWRationale`, `NCWRef`, `CARef`  
**Logic 1:** `NCWRequired` renders as radio buttons with mandatory `NCWRationale`.  
**Logic 2:** IF `NCWRequired == "Yes"`, THEN display a **"Create NCW"** action button that pre-populates a new `LS_QP1301r01` record (bridging `RecordID`, `Description`, `ImpactAssessment`) and stores the returned ID in `NCWRef`; set `Status = "Escalated to NCW"`.  
**Logic 3:** IF a Corrective Action is raised (directly or via the linked NCW), store its ID in `CARef` and set `Status = "Escalated to CA"`.  
**Logic 4:** IF `NCWRequired == "No"`, `NCWRef` displays `Not Applicable`.

---

### Section 06 – Independence & Traceability _(7.9.6)_

**Fields:** `IndependentReviewer`, `IndependenceConfirmed`, `RelatedSampleID`, `RelatedTestReport`, `RelatedMethodSOP`  
**Logic 1 – Independence (7.9.6):** The outcome must be reviewed/approved by a person **not involved in the original laboratory activities** in question. An `IndependentReviewer` is required only when the investigator was involved: a category the Laboratory Manager investigates, or a declared conflict. The reviewer is a Laboratory Manager or the Laboratory Director, and never who received or evaluated the complaint. In the other cases both fields are optional. When a reviewer is required, IF `IndependenceConfirmed == "No – single handler"`, closure is blocked with the prompt: _"Assign an independent reviewer (not involved in the original work) to approve the outcome before closing."_  
**Logic 2 – Traceability:** Optional lookups link the complaint to the specific sample, test report, and method/SOP concerned.

---

### Section 07 – Improvement Feedback _(8.6.2)_

**Fields:** `ImprovementRef`  
**Logic:** For feedback (and complaints revealing improvement potential), offer **"Raise Improvement"** → creates a `LS_QP1503r01` OFI (`Source = "Customer Feedback"`) and stores it in `ImprovementRef`. Trend analysis of complaint/feedback categories feeds the Management Review (8.9.2 i/j).

---

### Section 08 – Acknowledgement, Aging & Closing

**Fields:** `AcknowledgementSent`, `AcknowledgementDate`, `ClosingActions`, `SubmitterNotified`, `NotificationMeans`, `NotificationMeansOther`, `NotifiedBy`, `DueDate`, `AgeDays`, `EscalationState`, `MgrSignoff`, `QASignoff`, `DirectorSignoff`  
**Logic 1 – Acknowledgement (7.9.3/7.9.5):** On creation for a non-anonymous submitter, Power Automate prompts/records `AcknowledgementSent` + `AcknowledgementDate` and sets `Status = "Acknowledged"`.  
**Logic 2:** IF `NotificationMeans == "Other"`, show `NotificationMeansOther`.  
**Logic 3:** Record cannot be set to `Closed – Resolved` until `ClosingActions` is populated, `SubmitterNotified == "Yes"` (unless `Category == "Feedback"`), `IndependenceConfirmed == "Yes"` (when Section 06 requires a reviewer), and the NCW and CA the complaint raised are closed.  
**Logic 4 – Aging:** `EscalationState = "Overdue"` when `DueDate < today` and not closed; escalates to QA.  
**Logic 5 – Signatures:** the investigator signs first (Reviewed), then the Laboratory Director (Authorized), which closes the record. Feedback takes the same two.  
**Formatting:** Display `Status` with color coding – New (gray), Acknowledged (sky), Under Evaluation (blue), Proceeding (amber), Escalated to NCW/CA (red), Closed – Justified/Resolved (green), Cancelled (slate).

---

### Section 09 – Closing Report _(FM QP12.01)_

**Fields:** `ClosingSummary`; the report's PDF, kept with the complaint's files  
**Logic 1 – When:** available once `Status` is `Closed – Justified` or `Closed – Resolved`, for complaints and feedback alike. The client and the lab get the same report; there is no separate internal version.  
**Logic 2 – Actions summary:** starts with a default text and is reviewed and edited before saving; it can't be empty. The default lists the immediate actions of the linked NCW and the action items of the linked CA, each under its ID. With neither, it uses `ClosingActions`. Feedback, and a complaint that does not proceed, get a sentence that says so.  
**Logic 3 – Report:** a PDF in the format of FM QP12.01, filled from the record. It can be made again, which replaces the file and keeps its earlier versions, and attached to an email to the client.  
**Logic 4 – Left out:** conflict of interest details and return reasons never go in the report.

---

## 3. Roles & Permissions

| Role                      | Permission Level                             |
| ------------------------- | -------------------------------------------- |
| Customer Support          | Contribute (create, intake) + Acknowledge    |
| Laboratory Manager        | Contribute (create, edit) + Investigate, by category + first closing signature |
| Quality Assurance Manager | Contribute + Acknowledge + Investigate, by category + first closing signature |
| Laboratory Analyst        | View                                         |
| Laboratory Director       | View + Assign the investigator after a conflict + last closing signature |

**Approval Workflow:**

1. Complaint/feedback received → Customer Support or Lab Manager creates record → `Status = "New"` → Power Automate notifies Lab Manager and QA, then Customer Support or QA records the acknowledgement to the submitter.
2. The investigator (by category, or assigned by the Director) completes validity + proceed evaluation → `Status` updates per Section 04 logic.
3. IF NCW/CA required, records are branched and `Status` reflects escalation.
4. Independent reviewer approves outcome when required (7.9.6); closing actions completed, submitter notified, linked NCW and CA closed; the investigator signs, then the Laboratory Director → `Status = "Closed – Resolved"` (or `"Closed – Justified"` when the complaint does not proceed).
5. The Laboratory Director, Laboratory Manager, QA Manager or Customer Support makes the closing report (Section 09) and sends it to the client.

---

## 4. Integration Points

| Direction  | Target / Source                                                        | Details                                                                                                                                       |
| ---------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Feeds into | `LS_QP1301r01_NonconformingWork`                                       | When `NCWRequired == "Yes"`, bridges `RecordID`, `Description`, and `ImpactAssessment` into a new NCW record; stores returned ID in `NCWRef`. |
| Feeds into | `LS_QP1601r01_CorrectiveActions`                                       | When a CA is raised from the complaint, links via `CARef`.                                                                                    |
| Feeds into | `LS_QP1503r01_Improvement`                                             | Feedback/complaint turned into an improvement opportunity (8.6.2) via `ImprovementRef`.                                                       |
| References | `LS_QP1401r01_DocumentRegister`                                        | Traceability lookup `RelatedMethodSOP`.                                                                                                       |
| Feeds into | `LS_QP1801r01_ManagementReview`                                        | Complaint volume/categories and outcomes are a management-review input (8.9.2 i/j).                                                           |
| Related    | `FM QP12.02 Customer Feedback Survey` / `FE QP12.02 Feedback Tracking` | Survey-sourced feedback is logged here with `ReceivedThrough == "Website"` or `"Email"`; tracking register is a downstream reporting view.    |
| Triggers   | Power Automate: _Complaint Intake Router_                              | On creation, notifies Lab Manager + QA and starts the SLA clock for acknowledgement.                                                          |
| Feeds into | Dashboard UI                                                           | Primary data source for the **Customer Relations** tab and the complaint metric cards.                                                        |
