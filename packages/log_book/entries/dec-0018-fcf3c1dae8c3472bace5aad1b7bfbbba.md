---
id: dec-0018-fcf3c1dae8c3472bace5aad1b7bfbbba
type: decision
timestamp: 2026-11-30T17:13:40Z
last_updated: 2026-11-30T21:28:15Z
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

---

**Update: the four requirements are in the model (local commit `b0f31d40`, not pushed at the time of writing).** At the engineer's request, UR-B-05, UR-B-06 and UR-B-07 were added to the "Base User Requirements" module and UR-G-13 to the "Reach Requirements" module, using the field mapping in DEC-0012: ID as name and prefix, short title in the long name, the statement as text, and rationale, capability to satisfy, verification, evidence and source in the description. UR-B-05 uses the revised wording above.

| Requirement | Title | UUID | Capability to satisfy (link to draw in Capella) |
|---|---|---|---|
| UR-B-05 | Spill and drip containment | `a6b27b20-ed5b-442c-9bbf-4e7b4053aeb1` | Contain and clear spills and drips |
| UR-B-06 | Safe everyday use | `6df41463-15ae-48c0-890b-4f581d8f33af` | Operate safely around heat, electricity and sharp parts |
| UR-B-07 | Operating conditions | `51de8dc9-b1d8-42c9-acbb-d9600af0a3ea` | Operate across a range of conditions |
| UR-G-13 | Clearing effort for spills and drips | `0ae068bc-8780-4314-b200-46989e8c88ca` | Contain and clear spills and drips |

The model now has **20 requirements** (7 base, 13 reach), and `verify_model(OA)` is clean. The four satisfy links are drawn by the engineer in Capella (patching them gives the wrong direction; DEC-0015). With them, every capability would have at least one requirement.

---

**Update: pushed.** Commit `b0f31d40` (the four requirements UR-B-05, UR-B-06, UR-B-07 and UR-G-13) was pushed to the model repo's `master` branch with the engineer's confirmation. The engineer's check in Capella 6.1 and the four satisfy links are pending.
