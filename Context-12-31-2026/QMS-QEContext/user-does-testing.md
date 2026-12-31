---
name: user-does-testing
description: "Don't start test servers or browser checks for the QMS app; review the code and leave testing to the user"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6eedb19e-4723-41ed-bd52-e8f7f1173457
  modified: 2026-12-10T00:00:00.000Z
---

Don't open local test servers, scratch pages or the built-in browser to test changes to the Quality Events app. Review the code (logic, syntax check, line endings) and give the user short test steps; they test on the SharePoint dev site themselves.

**Why:** the user said so after I spun up a local server to test `clearForm()` (2026-10-26): "You don't have to open test servers. I can do the testing."

Repeated 2026-12-10 after I served a local copy and took screenshots to check a new field: "Try not to take screenshots or do that kind of testing, I could test the visuals, just try to make it logically correct" (to save credits). This overrides CLAUDE.md's "Check visuals yourself".

**How to apply:** after an edit, a `node --check` syntax pass and a quick logic check of pure functions in the scratchpad are fine; no screenshots or visual checks; anything that needs a DOM or a browser goes to the user as test steps. Related: [[qms-commit-segmentation]].
