---
name: controls-not-configurable
description: "Integrity controls (e.g. one role per person) are switched in code tied to the site, not by a SharePoint JSON/settings value"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 96e7ad2e-885b-49ad-8546-1694bcfabcdf
  modified: 2026-12-18T00:10:56.733Z
---

A switch that can weaken a data-integrity control (one signature per person, VER-1342) must not live in a SharePoint JSON or settings file, even though the user does that for harmless settings in other apps. Anyone with edit rights could turn it off, which is an audit issue. Decided 2026-12-17: hardcode it, tied to the site address (off only on `/sites/Vertex_Dev_Testing_Site`, on everywhere else), so turning it off takes a code change.

**Why:** the user raised the audit concern themselves; ISO 17025 data integrity needs change control on controls.

**How to apply:** for any new control with a testing switch, use the same pattern (`ONE_ROLE_OFF_SITES` style) and no console or list override that can turn it off. Harmless display options may still be settings. See [[user-does-testing]].
