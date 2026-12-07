---
id: obs-0031-58bfc9b0ccd340fd853e7bff7fdb0b83
type: observation
timestamp: 2026-12-07T19:32:39Z
last_updated: 2026-12-07T19:33:02Z
author: Tony Komar
contributors: ["Tony Komar"]
tags: []
---

## Compat finding 31: creating a group and its requirements in one patch, then their links in a second, worked for four scenarios in a row (confirmation, pushed)

**Result:** worked as expected for QAS-9 to QAS-12. A group, the customer requirements and the filled OA values were created and linked with two patches per scenario, with no refusals other than the one in Compat finding 29.

1. **Tool and calls, per scenario**
   - **Patch 1:** one entry `parent: !uuid <functional chain>` / `extend: property_value_groups:` (a group with `name` and `property_values`, text values), and one entry `parent: !uuid <requirement module>` / `extend: requirements:` with `name`, `prefix`, `long_name`, `text` and `description` for each customer requirement.
   - **Look-up:** `search_model_objects(phase="SA", object_type="Requirement", name_query="CR-09")` to get the UUIDs of the new requirements.
   - **Patch 2:** for each requirement, `parent: !uuid <CR>` / `extend: relations:` with `_type: InternalRelation` and `target: !uuid <OA requirement>`; and `set: text:` on the OA requirement to fill its TBD values.
   - Then `verify_model` on SA and OA, and `push_model_changes`.
2. **Context:** Capella 6.1 model `K Cup Coffee Maker.aird`, branch `master`. Model commits `caf99318` and `2c7192d2` (QAS-9), `3853722b` and `8b73965c` (QAS-10), `31882d5b` and `83f786c4` (QAS-11), `0cf56b19` and `06f8baef` (QAS-12).
3. **Totals**
   - 4 property value groups on functional chains (the QAS-9, QAS-10, QAS-11 and QAS-12 groups).
   - 10 customer requirements, with `prefix` set at creation, and 10 `InternalRelation` links to OA requirements.
   - 7 OA requirement texts changed by `set: text:` (UR-G-01 to UR-G-07).
   - 9 accepted patches, 1 refused (Compat finding 29), 4 pushes, all `ok`. `verify_model` returned no findings for SA and OA after each batch.
4. **Why two patches:** the new requirements have no UUIDs until they exist, and the tools do not return the UUIDs of created elements, so a look-up by name sits between the patches. The `promise_id:` / `!promise` forward reference described in the tool's description was **not tried** for the relation's parent, so a single patch may be possible; this is untested rather than known to fail.
5. **Long text and special characters:** requirement descriptions of several hundred characters, and texts with a degree sign (`20 °C`), were stored and read back intact, as in Compat finding 27.
6. **Reproduction:** the patches above, in order, on any requirement module and any functional chain.
7. **Scope:** none observed.
8. **Tool version or build:** not known (open item in DEC-0007).

**Suggestion to the tool maintainer, optional:** return the UUIDs of created elements in the patch result, or confirm that `!promise` works as the parent of an `extend: relations:` entry, so a scenario can be created in one call.
