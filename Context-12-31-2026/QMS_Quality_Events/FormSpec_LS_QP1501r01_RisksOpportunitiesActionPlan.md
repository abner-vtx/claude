# Form Specification: Actions to Address Risks & Opportunities

**Master SOP:** QP-15 – Actions to Address Risks and Opportunities  
**Form ID:** LS_QP1501r01 *(digital successor to FM QP15.01 Change Request; references FE QP15.01 FMEA Risk Assessment)*  
**Form Title:** Action Plan – Risk / Opportunity / Improvement  
**SharePoint List:** `LS_QP1501r01_ActionPlans`  
**ISO/IEC 17025:2017 Reference:** Clause 8.5 – Actions to Address Risks and Opportunities  
**Document Status:** Draft  
**Updated:** 2026-12-23, from the lab's answers of November and December 2026: approval by residual risk, the FMEA is required, only the verifier dates a deliverable, and new risks need their own plan.  

**Purpose:** To initiate, assess, plan, approve, and follow up actions that address risks and opportunities to the laboratory's activities and management system. The record captures the goal and rationale of a proposed change, a structured impact/risk assessment across all laboratory dimensions with a treatment decision per area, the resulting deliverables and their verification, and an effectiveness follow-up confirming whether risks were addressed and whether new risks were introduced. This list drives the **Risks & Opportunities** tab.

---

## 1. Data Schema

### 1.1 Parent list — `LS_QP1501r01_ActionPlans`

| Internal Name | Data Type | Required | Display Label | Options / Default Value |
|---|---|---|---|---|
| `PlanID` | Single Line Text | Yes | Plan # | Auto-generated `AARO{YY}{##}` (e.g., `AARO2601`). Read-only. |
| `Type` | Choice | Yes | Type | `Risk`, `Opportunity`, `Improvement`. The list's column is `PlanType`: SharePoint reserves `Type`. |
| `Initiator` | Person | Yes | Initiator | Current user (auto-populated). |
| `InitiationDate` | Date | Yes | Initiation Date | Today (auto-populated). |
| `Goal` | Multiple Lines | Yes | Action Plan / Goal | Statement of what the plan intends to achieve. |
| `Rationale` | Multiple Lines | Yes | Rationale | Why the action is worthwhile / the expected benefit. |
| `FollowUpAuditReq` | Choice | No | Is a follow-up audit required? | `Yes`, `No` |
| `FollowUpScope` | Multiple Lines | No | Follow-up Scope | Required if `FollowUpAuditReq == "Yes"`. |
| `FollowUpDate` | Date | No | Scheduled Follow-up Date | — |
| `ApprovalDecision` | Choice | No | Is the action approved? | `Approved`, `Not Approved`, `Pending` (default `Pending`) |
| `Reviewer` | Person | No | Reviewer | First signature: the Laboratory Manager. |
| `Approver` | Person | No | Approver | Second signature: QA. |
| `EffectivenessResult` | Choice | No | Was the action effective? | `Yes`, `No`, `Pending` |
| `EffectivenessComments` | Multiple Lines | No | Effectiveness Comments | — |
| `RisksAddressed` | Choice | No | Have risks been successfully addressed? | `Yes`, `No`, `N/A` |
| `RisksAddressedComments` | Multiple Lines | No | Comments | — |
| `NewRisksIntroduced` | Choice | No | Were new risks introduced? | `Yes`, `No`. Required to complete the follow-up. |
| `NewRisksDetail` | Multiple Lines | No | New Risks Detail | Required if `NewRisksIntroduced == "Yes"`. |
| `FMEA` | Attached files | Yes | FMEA Risk Assessment (FE QP15.01) | The FMEA spreadsheet, required on every plan to complete the Impact Assessment. Not a column: the files go to the `LS_QE_Files` library. It replaces the link `FMEARef`, no longer used. |
| `SourceOFI` | Lookup → `LS_QP1503r01_Improvement` | No | Source OFI | Set when the plan originates from an Improvement suggestion. |
| `SourcePlan` | Lookup → `LS_QP1501r01_ActionPlans` | No | Source Plan | The plan this one was created from, when an earlier plan introduced new risks. Read-only. |
| `Source` | Choice | No | Trigger / Source | `Management Review`, `Internal Audit`, `Complaint / Feedback`, `Nonconforming Work`, `Corrective Action`, `Change / New Activity`, `Staff Proposal` — traceability for management-review input 8.9.2(m). |
| `SourceRef` | Lookup (dynamic) | No | Source Record | Link to originating audit finding / complaint / NCW / CA. |
| `RelatedMethodSOP` | Lookup → `LS_QP1401r01_DocumentRegister` | No | Related Method / SOP | Traceability. |
| `RelatedEquipmentID` | Lookup / Single Line Text | No | Related Equipment | Traceability. |
| `ResidualRiskLevel` | Choice | No | Residual Risk After Treatment | `Low`, `Medium`, `High`. Assessed after the action. `High` also needs the Laboratory Director's authorization. |
| `DueDate` | Date | No | Target Completion Date | Drives aging/escalation. |
| `AgeDays` | Calculated | No | Age (days) | `TODAY − InitiationDate` while open. Read-only. |
| `EscalationState` | Calculated Choice | No | Escalation | `On Track`, `Due Soon`, `Overdue`, `Escalated`. |
| `Status` | Choice | Yes | Status | `Initiated`, `Impact Assessment`, `Awaiting Approval`, `Approved – In Progress`, `Follow-up`, `Closed – Effective`, `Closed – Not Effective`, `Rejected`, `Cancelled` |

### 1.2 Child list — `LS_QP1501r01a_ImpactAssessment` *(one row per laboratory dimension)*

| Internal Name | Data Type | Required | Display Label | Options / Default Value |
|---|---|---|---|---|
| `PlanRef` | Lookup → `LS_QP1501r01_ActionPlans` | Yes | Parent Plan | — |
| `Dimension` | Choice | Yes | Impact Area | `Scope & Test Methods`, `QMS`, `Personnel`, `Equipment`, `Facilities & Environment`, `Business`, `Regulations`, `Other` |
| `DimensionOther` | Single Line Text | No | Area – Other | Visible when `Dimension == "Other"`. |
| `Level` | Choice | Yes | Impact Level | `Low`, `Medium`, `High` |
| `IdentifiedRisk` | Multiple Lines | No | Identified Risk(s) | Description of the risk in that area (or "no risks identified"). |
| `Decision` | Choice | Yes | Treatment Decision | `Avoid / Eliminate`, `Change Likelihood`, `Retain`, `Transfer`, `N/A` |

### 1.3 Child list — `LS_QP1501r01b_Deliverables` *(effects on deliverables / action items)*

| Internal Name | Data Type | Required | Display Label | Options / Default Value |
|---|---|---|---|---|
| `PlanRef` | Lookup → `LS_QP1501r01_ActionPlans` | Yes | Parent Plan | — |
| `Description` | Multiple Lines | Yes | Deliverable / Action | — |
| `Responsible` | Person | Yes | Responsible | — |
| `ScheduledDate` | Date | Yes | Schedule | Planned date. |
| `ActualDate` | Date | No | Actual Date | Completion date. Filled by the person who verifies the deliverable, never by its `Responsible`. |
| `VerifiedBy` | Person | No | Verified By | Filled together with `ActualDate`. Can't be the `Responsible`. |

> **Data Integrity Rule:** `Goal`, `Type`, and the impact-assessment rows lock after `ApprovalDecision == "Approved"`. High-impact areas (`Level == "High"`) with `Decision == "Retain"` require an approver comment before approval (residual-risk acceptance evidence).

---

## 2. Form Layout & Logic

### Section 01 – Initiation

**Fields:** `Type`, `Initiator`, `InitiationDate`, `PlanID`, `Goal`, `Rationale`, `Source`, `SourceRef`, `RelatedMethodSOP`, `RelatedEquipmentID`  
**Logic:** `Type` renders as radio buttons. `PlanID`, `Initiator`, `InitiationDate` auto-populated/read-only. `Source` + `SourceRef` capture what triggered the risk/opportunity (audit, complaint, NCW, CA, management review) for end-to-end traceability; traceability lookups link affected methods/equipment.

---

### Section 02 – Impact Assessment *(repeating grid — child list 1.2)*

**Fields:** per row: `Dimension`, `Level`, `IdentifiedRisk`, `Decision`; plan-level `ResidualRiskLevel`, `FMEA`  
**Logic 1:** Present the eight dimensions as a fixed grid; each row requires a `Level` and a `Decision`.  
**Logic 2:** `Level` color-codes Low (green), Medium (amber), High (red). The FMEA spreadsheet (QP-15 §5.4) is attached on every plan, whatever its levels: the section can't be completed without a file.  
**Logic 3 – Residual risk:** After treatment, record `ResidualRiskLevel`; `High` residual requires explicit acceptance by QA and authorization by the Laboratory Director (documented residual-risk evidence, proportionate to impact per 8.5.3).

---

### Section 03 – Effects on Deliverables *(repeating grid — child list 1.3)*

**Fields:** per row: `Description`, `Responsible`, `ScheduledDate`, `ActualDate`, `VerifiedBy`  
**Logic 1:** Add/remove rows dynamically. Overdue rows (`ScheduledDate < today` and no `ActualDate`) are flagged.  
**Logic 2 – Verification:** `ActualDate` and `VerifiedBy` are filled together by the Laboratory Manager. IF the Laboratory Manager is the `Responsible`, QA or another Laboratory Manager fills them (not confirmed by the lab).  
**Logic 3:** The follow-up starts once every deliverable is finished and verified.

---

### Section 04 – Conclusions & Approval

**Fields:** `FollowUpAuditReq`, `FollowUpScope`, `FollowUpDate`, `ApprovalDecision`, `Reviewer`, `Approver`  
**Logic 1:** IF `FollowUpAuditReq == "Yes"`, `FollowUpScope` mandatory (passed to Audit Program).  
**Logic 2 – Signatures:** the Laboratory Manager reviews, then QA approves. IF `ResidualRiskLevel == "High"`, THEN the Laboratory Director also authorizes the plan after QA, accepting that risk. The last signature sets `Status = "Approved – In Progress"`.  
**Logic 3 – Not approved:** QA, or the Director when authorizing, can decline the plan, which ends as `Rejected`.

---

### Section 05 – Follow-up / Effectiveness

**Fields:** `EffectivenessResult`, `EffectivenessComments`, `RisksAddressed`, `RisksAddressedComments`, `NewRisksIntroduced`, `NewRisksDetail`  
**Logic 1:** IF `NewRisksIntroduced == "Yes"`, THEN `NewRisksDetail` is mandatory and a plan for the new risk must be created with **"Create linked Action Plan"** before the follow-up can be completed. A cancelled plan does not count.  
**Logic 2:** `EffectivenessResult == "Yes"` → `Status = "Closed – Effective"`; `"No"` → `Status = "Closed – Not Effective"` (prompts a new plan).  
**Formatting:** Display `Status` with color coding – Initiated (gray), Impact Assessment/Awaiting Approval (blue), Approved – In Progress (amber), Follow-up (purple), Closed – Effective (green), Closed – Not Effective / Rejected (red).

---

## 3. Roles & Permissions

| Role | Permission Level |
|---|---|
| Laboratory Analyst | Contribute (initiate) |
| Laboratory Manager | Contribute + Review |
| Quality Assurance Manager | Contribute + Approve |
| Laboratory Director | View + Authorize (High residual risk) |

**Approval Workflow:**  
1. Any staff member initiates a plan → `Status = "Initiated"`.  
2. Impact assessment completed → `Status = "Impact Assessment"` → `"Awaiting Approval"`.  
3. The Laboratory Manager reviews and QA approves; with a High residual risk, the Laboratory Director also authorizes → `Status = "Approved – In Progress"`; deliverables tracked.  
4. Effectiveness follow-up completed → `Status = "Closed – Effective"` / `"Closed – Not Effective"`.

---

## 4. Integration Points

| Direction | Target / Source | Details |
|---|---|---|
| Receives from | `LS_QP1503r01_Improvement` | Approved OFIs that require a managed action are promoted into an action plan (`SourceOFI` link). |
| Feeds into | `LS_QP1704r01_AuditProgram` | When `FollowUpAuditReq == "Yes"`, passes scope/date to the audit schedule. |
| References | `FE QP15.01 FMEA Risk Assessment` | Every plan's risks quantified via the FMEA spreadsheet, attached as a file (`FMEA`). |
| Related | `FE QP15.02 Action Plans Tracking` | Downstream tracking register / reporting view over this list. |
| Receives from | `LS_QP1601r01_CorrectiveActions` | CA "update risks & opportunities" (8.7.1 e) raises/updates a plan here. |
| Feeds into | `LS_QP1801r01_ManagementReview` | Results of risk identification are a management-review input (8.9.2 m). |
| Feeds into | Dashboard UI | Data source for the **Risks & Opportunities** tab (ID, Type, Description, Status, Action Plan). |
