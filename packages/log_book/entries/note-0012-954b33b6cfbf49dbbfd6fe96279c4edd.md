---
id: note-0012-954b33b6cfbf49dbbfd6fe96279c4edd
type: note
timestamp: 2026-12-01T12:48:55Z
last_updated: 2026-12-01T12:48:55Z
author: Claude Coffer Maker
contributors: ["Claude Coffer Maker"]
tags: []
---

## Practice: creating a quality attribute scenario (QAS) diagram in Capella

**Contributed by the engineer**, from the way the first scenario diagram was built for this project. It applies the quality attribute scenario pattern in the reference post (OBS-0011) and the decision in DEC-0023. Written so it can be reused on other models; it may be worth promoting to the Capella Modeling Practices notebook later (the engineer's call).

### When to use it
For each quality attribute scenario that has a functional chain as its backbone and a measurable response measure held in a property value group (see NOTE-0011).

### The steps
1. **Create a Blank diagram and name it for the scenario.** On this project the diagram is a System Architecture Blank, named in the form **"[SAB] QAS-n Name"**, for example *[SAB] QAS-1 Cycle Time*.
2. **Open the diagram and set its Contextual Element to the relevant functional chain.** This brings the chain, with its functions and exchanges, onto the diagram.
3. **Copy the layout from another diagram if desired,** so scenario diagrams look alike and are easy to compare.
4. **Show the property values** of the chain's property value group on the diagram, so the response measure is visible next to the scenario.

### Why it works
- **One diagram per scenario** makes each scenario reviewable on its own, with the chain (the stimulus and response path) and the measurable response together.
- **The measure lives in the model, not only on the picture:** the diagram displays the property value group that sits on the chain, so the numbers shown are the model's numbers and change in one place.
- **It sets up the next steps** the engineer described: a sequence diagram can be initialized from the same chain, and each customer requirement (NOTE-0011) can be linked to the chain that realizes it.

### Before the first step
- The functional chain exists (here it came from the transition of the operational processes).
- The **property value group** with the response measure is on the chain. The agent can create it by patch (Compat finding 24); it can equally be created in Capella.
- The scenario is written in the six-part form (NOTE-0010).

### What each side can check
- **Engineer, in Capella:** the layout and which elements and properties are shown. Only Capella shows the picture as drawn.
- **Agent, from the repository:** that the diagram exists, its name, its viewpoint, how many elements it holds, and that the property value group on the chain carries the expected values. The agent cannot read what a rendered diagram shows element by element; creating diagrams is not part of the patch tool's scope (not tested).

### Example on this project: [SAB] QAS-1 Cycle Time
- **Model commit `b8423dc`** ("Added diagram [SAB] QAS-1 Cycle Time", committed in Capella 6.1 on 2026-12-01, 07:47 US Eastern).
- **Read back:** the diagram is in the System Analysis viewpoint, has a stored layout (it was drawn in Capella), and holds 13 elements. A rendered view was produced for the engineer to open.
- **Chain and group:** *Prepare a Serving of Coffee* with the group *QAS-1 Cycle time* (thresholds for the ready, idle or cold, and consecutive cases, and a goal for the ready case; values TBD).
- **Still to confirm by the engineer:** that the four property values show on the diagram.

### Status of the pilots
- **QAS-1 Cycle Time:** diagram built.
- **QAS-5 Spill Containment:** diagram to be built by the engineer with the same steps, on the chain *Contain Spills and Drips*, whose group *QAS-5 Spill containment* is already in the model.

### Other System Analysis diagrams now in the model (for the record)
[MCB] Capabilities; [MCB] Capabilities and base requirements; [MCB] Capabilities and reach; [SAB] Operation; [SAB] Support; and [SAB] QAS-1 Cycle Time.

### Notes
- Use the same name pattern for every scenario, so the diagrams list in order and each matches its group: *[SAB] QAS-5 Spill Containment* next.
- If values change from text to numbers later, the diagram follows the group; nothing on the picture needs re-entering.
