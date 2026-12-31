---
name: no-doc-entries-for-layout
description: "Don't add a Documentation.md Change entry for small layout/style tweaks"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 96e7ad2e-885b-49ad-8546-1694bcfabcdf
  modified: 2026-12-15T18:35:27.760Z
---

Don't add a "Change N" entry in docs/Documentation.md for small layout or style tweaks (moving a field into the same row, spacing). The user removed "Change 99" (NCW Target Closure Date beside Date of Evaluation) on 2026-12-15 as "just a small style change".

**Why:** the change log is for behaviour changes; pure visual tweaks clutter it.
**How to apply:** when the user says "Update the documentation", leave out layout-only edits (mention to the user that they were left out); still document wording or behaviour changes per [[user-does-testing]] project rules.
