---
name: client-email-decisions
description: "Decisions (2026-12-07) for the client email feature, modelled on the CRM_Lite outbox; check before building any of its issues"
metadata:
  node_type: memory
  type: project
  originSessionId: 924fd469-37aa-478b-a62f-650a678af996
  modified: 2026-12-08T00:11:48.114Z
---

Client email feature, decided with the user on 2026-12-07 (approved by the Lab Manager in the QA meeting). The user tracks it as issues VER-1324 to VER-1334 (lists, template editor, contact section, compose, attachments, flow, notified another way, prefill, Complaints, NCW, CA, in that order; renumbered 2026-12-07 so each depends only on earlier ones); nothing built yet.

- Model: the CRM_Lite outbox design, latest on its branch `feature/VER-1072-email-attachments` (main CRM_Lite checkout). Same sender mailbox as the CRM.
- Processes: Complaints, NCW and Corrective Actions (not only complaints).
- Roles that edit templates and send: Laboratory Director, Laboratory Manager, QA Manager, Customer Support. Sending is not tied to a step, at any status, closed included.
- Templates: per process (Complaints / NCW / CA / General), English, created by users (no starter templates).
- Placeholders: option A, a fixed set per process (no internal analysis fields like root cause).
- CC optional, as in the CRM. Attachments: pick from the record's evidence files and upload new ones; uploads go to `LS_QE_Files` in the record's folder.
- Sending does not count as the complaint acknowledgement.
- "Notified another way": option B, a logged contact entry next to the emails; the email button stays available.
- The step's notification fields (complaint Closing, NCW Evaluation, CA Closing) are prefilled from the latest email or logged contact, with a note. Since the QA meeting of 2026-12-11 the prefilled ones are read-only (first asked for on the complaint's Closing).

**Why:** these were settled over several turns; re-asking them wastes the user's time.

**How to apply:** build the issues to these decisions; flag anything that contradicts them. See [[lab-questions-sent]] for the meeting they came from.
