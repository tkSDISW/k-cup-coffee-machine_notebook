---
id: note-0016-cedd4c4eca3b4d7ab83f70cb058e7a45
type: note
timestamp: 2026-12-01T18:10:25Z
last_updated: 2026-12-01T18:10:25Z
author: Claude Coffer Maker
contributors: ["Claude Coffer Maker"]
tags: []
---

## QAS-2 Serving temperature and QAS-3 Strength: scenarios, requirements, properties and proposed values

**Status:** in the model and **pushed so the engineer can build both diagrams** (the push-first rule, NOTE-0012). Values marked "proposed" are for the engineer to confirm. Both scenarios are measured on the *served coffee* and use the chain *Prepare a Serving of Coffee*.

### QAS-2 Serving temperature (refines UR-B-02)
- **Source:** the Coffee Drinker. **Stimulus:** a serving request. **Artifact:** the System. **Environment:** normal operation, for every serving size the system offers. **Response:** the served coffee is delivered within a temperature window. **Measure:** temperature at the point of delivery.
| ID | Statement (short) | Property | Value | Verification |
|---|---|---|---|---|
| CR-02-A | at no less than the lower limit, any serving size | `min_temp_c` | **58 °C** | Test |
| CR-02-B | at no more than the upper limit, any serving size | `max_temp_c` | **65 °C** | Test |
| CR-02-C | measurement conditions defined | `measurement_vessel`, `probe_position`, `measurement_time_s` | **ceramic mug at room temperature (355 mL); centre of the liquid; within 10 s after delivery ends** | Inspection of the test procedure |
- **Values:** 58 and 65 °C were decided earlier (DEC-0025, NOTE-0013). **The measurement conditions are proposed** (an assumption): the sources distinguish the temperature at pouring from the temperature at tasting, and UR-B-02 asks for the point of delivery, so the conditions measure at delivery in a typical mug.

### QAS-3 Strength (refines UR-B-03 and UR-G-10)
- **Source:** the Coffee Drinker. **Stimulus:** a serving request for a chosen variety and strength setting. **Artifact:** the System. **Environment:** normal operation. **Response:** coffee of the requested strength. **Measure:** total dissolved solids (TDS), in percent, against the published reference and the project baseline.
| ID | Statement (short) | Property | Value | Verification |
|---|---|---|---|---|
| CR-03-A | strength measured as TDS in percent with a refractometer, sample cooled to 20 to 30 °C | `measure_method` | **refractometer, 20 to 30 °C sample** | Inspection of the test procedure |
| CR-03-B | regular setting within the published reference range | `published_reference_tds_min`, `_max` | **1.15 to 1.35 % TDS** | Test |
| CR-03-C | strong setting at least a stated strength | `strong_setting_tds_min` | **1.50 % TDS** (proposed) | Test |
| CR-03-D | repeatability across servings (refines UR-G-10) | `max_repeatability_pct_of_baseline` | **5 %** of the baseline (proposed) | Test |
| CR-03-E | documentation states strength against both baselines | `project_baseline_regular_tds` | **1.25 % TDS** (proposed) | Inspection |
- **Where the values come from.** The published reference range of 1.15 to 1.35 % TDS is the brewing control chart range (SCA, NOTE-0003): **S**. The measurement method comes from the coffee refractometer method, which cools a small sample to between 20 and 30 °C and lets it reach the instrument's temperature before reading: **S2** (patent literature describing the method). The **project baseline of 1.25 %** is proposed as the midpoint of the published range, so the two baselines agree for the regular setting: **A**. The **strong setting at 1.50 %** is an assumption of about 20 % above the baseline: **A, low confidence**. The **5 % repeatability** (about 0.06 percentage points TDS at the baseline) is an assumption: **A, low confidence**.
- **A data point for the baseline choice.** Patent literature on single-serve cups reports strengths near 1 % TDS for cups made in this format, and describes consumer strength bands of roughly 0.80 to 1.00 % (mild) and 1.00 to 1.15 % (medium). These figures are reported by the patents, not measured here. Setting the baseline at the published midpoint (1.25 %) rather than near the reported single-serve levels is the engineer's choice, and a lower baseline would move CR-03-B, CR-03-C and CR-03-D with it.

### In the model (pushed)
- **Groups on the chain:** *QAS-2 Serving temperature* and *QAS-3 Strength* (with `measure`, `refines`, the values above, and `Units`). Values are text (Compat finding 27).
- **Requirements** in *Customer Requirements*: CR-02-A (`b49add38-2ccb-4d8a-ac53-55a72e7abd43`), CR-02-B (`502c94e7-f775-41cf-9477-b22f5df2e2e1`), CR-02-C (`c66625a4-be49-4487-bf16-f6cbdad028be`), CR-03-A (`242594d8-66f2-4189-b89d-26e2a8028d07`), CR-03-B (`01c1bc52-5e95-4fe0-a35d-b00105317ff5`), CR-03-C (`9e07c17b-3518-49eb-9119-da10efbd01cf`), CR-03-D (`98aa4080-80e5-4e80-a27c-95bb73bf2d48`), CR-03-E (`9ba2419e-9910-4418-b727-eb275557ea3e`); each links back to UR-B-02, UR-B-03 or (CR-03-D) UR-G-10.
- **OA requirements filled to match:** UR-B-03 now states both baselines (1.15 to 1.35 % and 1.25 %), the measure and the method; UR-G-10 says 5 %; UR-B-02's description now says CR-02-A to CR-02-C define its measurement conditions.
- **Commits:** `bb1939bb`, `3a8181eb`, `f6ef6bbf`, `411767ce`. `verify_model` is clean for SA and OA.

### Observation: three scenarios now share one chain
*Prepare a Serving of Coffee* now carries three groups (QAS-1, QAS-2, QAS-3), and the engineer has put the QAS-1 wording into the chain's description. With several scenarios on one chain, the wording of each scenario would sit better in the **description of its own property value group** (currently empty) than in the chain's single description. Offered, not done.

### Open
- The engineer builds *[SAB] QAS-2 Serving temperature* and *[SAB] QAS-3 Strength*, shows each group, and draws the satisfy links to the eight requirements.
- The engineer confirms or changes the proposed values: the measurement conditions, 1.25 % baseline, 1.50 % strong, 5 % repeatability.
- CR-01-B, CR-01-C and CR-01-G still link to different OA requirements than planned (DEC-0025).
- Scenarios still to do: QAS-4 variety, QAS-8 to QAS-12 (NOTE-0010).
