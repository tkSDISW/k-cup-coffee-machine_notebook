---
id: dec-0027-5b9988bf5df746cdaaab69691afcf9ce
type: decision
timestamp: 2026-12-01T14:47:07Z
last_updated: 2026-12-01T14:47:07Z
author: Claude Coffer Maker
contributors: ["Claude Coffer Maker"]
tags: []
---

## Decision: touchable surface limit is 48 °C, and the safety standards are confirmed

**Decided by the engineer**, reviewing NOTE-0015.

1. **The limit on touchable surfaces is 48 °C**, not the proposed 55 °C. It becomes the single limit for every surface the drinker can touch, including a surface held for a long time such as a handle. Basis: the burn threshold for long skin contact is about 43 to 48 °C (NOTE-0015), so 48 °C is the conservative choice; the standards in CR-07-D may set their own limits.
2. **The safety standards are confirmed:** IEC 60335-1 and IEC 60335-2-15.

**What changed in the model** (commits `d5a13ce5` and `51e209ad`, pushed): the property `max_touchable_surface_temp_c` is "48"; the text and description of **CR-07-A** and of **UR-B-06** say 48 °C; the property `standards` and **CR-07-D** no longer say "to confirm". `verify_model` is clean for SA and OA.

**State of the scenarios** (all stored as text values with units, all with the group on a chain and customer requirements linked to the OA requirements)
| Scenario | Chain | Customer requirements | Diagram | Status |
|---|---|---|---|---|
| QAS-1 Cycle time | Prepare a Serving of Coffee | CR-01-A, B, C, G | built | values filled |
| QAS-5 Spill containment | Contain Spills and Drips | CR-05-A, B, C | built | values filled |
| QAS-6 Clearing effort | Contain Spills and Drips | CR-06-A to D | built | values filled |
| QAS-7 Safe everyday use | Operate Safely | CR-07-A to D | built | values filled |
Not yet done: QAS-2 temperature, QAS-3 strength, QAS-4 variety, and QAS-8 to QAS-12 (NOTE-0010).

**The push-first rule worked:** after QAS-7 was pushed before the engineer built the diagram, the next pull was a clean fast-forward, with no divergence (Compat finding 28).

**Open**
- The engineer draws the satisfy links from the chains and functions to the customer requirements (all scenarios).
- The links from CR-01-B, CR-01-C and CR-01-G to different OA requirements than planned (DEC-0025), still to be confirmed.
- Whether a numeric type for the property values is wanted (Compat finding 27).
- The exact K-Duo variant behind the reference figures (the Gen 2 guide and the other guide differ, for example on drip tray capacity).
