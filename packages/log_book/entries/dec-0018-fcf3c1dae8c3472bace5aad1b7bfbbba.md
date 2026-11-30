---
id: dec-0018-fcf3c1dae8c3472bace5aad1b7bfbbba
type: decision
timestamp: 2026-11-30T17:13:40Z
last_updated: 2026-11-30T17:13:40Z
author: Claude Coffer Maker
contributors: ["Claude Coffer Maker"]
tags: []
---

## Decision: gap requirements accepted in principle; spill containment is sized to one large serving

**Decided by the engineer**, reviewing NOTE-0008.

1. **The proposed gap requirements are accepted** (UR-B-05 spills and drips, UR-B-06 safe everyday use, UR-B-07 operating conditions, UR-G-13 clearing effort). They are **not in the model yet**; adding them is a separate step, following the field mapping in DEC-0012, once the engineer asks.
2. **Spill containment is sized to one large serving.** The system shall be able to hold the liquid of one large serving, so that a **misplaced or missing cup** does not lead to liquid reaching the surrounding surface. This answers tuning question 1 in NOTE-0008 (per serving, not per period).

**Revised wording for UR-B-05 (as understood; supersedes the UR-B-05 row of NOTE-0008)**
The system shall contain the liquid of **one large serving** (the volume of the largest serving the system offers, **TBD** mL) delivered when no vessel is in place, so that it does not reach the surrounding surface. With a vessel in place, the liquid that spills or drips outside it shall not exceed **TBD** millilitres per serving under normal use. The measurement conditions shall be defined: vessel, serving volume, and the time over which drips are collected.

**Rationale:** "lack of mess" is the thesis (DEC-0005), and a serving delivered with no cup in place is the credible worst case for a spill.

**Consequences**
- The containment capacity is tied to the **largest serving size**, which is a value to be set with the capability *Tailor the serving to the occasion* and UR-B-01 to UR-B-03. If the largest serving changes, the containment size follows.
- UR-B-05 and UR-G-13 would both be satisfied by *Contain and clear spills and drips*.
- As understood, "one large serving" means the largest serving the system offers; confirm if a different size was meant.

**Open:** the other tuning questions in NOTE-0008 (the safety standards statement, the operating ranges, which standards apply).
