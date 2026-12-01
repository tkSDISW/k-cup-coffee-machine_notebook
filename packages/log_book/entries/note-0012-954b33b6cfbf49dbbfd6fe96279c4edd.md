---
id: note-0012-954b33b6cfbf49dbbfd6fe96279c4edd
type: note
timestamp: 2026-12-01T12:48:55Z
last_updated: 2026-12-01T14:13:01Z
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

---

## The rendered view of the first scenario diagram, preserved

**Permanent link (does not expire):** [[SAB] QAS-1 Cycle Time, rendered view, model commit b8423dc](https://app.cartenza.ai/viewer?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiJjYjBjN2Q4NS02ZTBiLTRlZGQtOTFmOC01M2U1MGY3ZWI1YTIiLCJleHAiOjE3OTYxMzE0ODMsImFpZCI6IjE5ZDI5ODhmLTc1MGItNGY3Mi04YjI2LTJjNDQwZDg2ZmY4ZSJ9.6JN2v0vVWL74Hl7CFNHT2aTqxJwv4wlqxUblD4QA3gw&package=capella_views&artifact=c1dad947-20b8-4367-8432-45f4ab4456b3&repo_url=https%3A%2F%2Fgithub.com%2FtkSDISW%2Fk-cup-coffee-machine_notebook&branch=workspace%2Fcapella-views-2026-12-01)

**Where it is kept:** as an HTML artifact in the package `capella_views` on the notebook repository's branch `workspace/capella-views-2026-12-01` (file `_xUNZIO2DEfGh-LZ-MCLfCg__diagram__b8423dc.html`), drawn from model commit `b8423dc`. The notebook's main branch is untouched. The render tool's own link expires after about four hours; this one is a signed pointer to the stored page.

**What the engineer saw** (from a screenshot of the rendered page)
- The diagram draws as expected in the main: swimlanes for the Coffee Drinker (with the actor icon), the System and Utilities Supply; the chain's functions inside them; the chain's exchanges as highlighted lines with their names; and an element table below the picture.
- **The property value group is drawn as a plain box titled "QAS-1 Cycle time", with no property names or values in it,** so the measure and the thresholds are not visible in the render.
- Dashed lines run from the box to the elements the group applies to, with the group's name and the chain's name repeated along them. In the crowded System lane the lines and labels overlap and are hard to read.
- Whether the overlap in the System lane comes from the stored layout (which was copied from another diagram) or from the renderer cannot be told from the render alone.

**What this means for the practice (step 4, "show the property values")**
- In Capella the engineer sets what is shown. **The rendered view is not a reliable way to review the property values**; read them from the model instead (the property value group on the chain), as in NOTE-0011.
- The picture is useful for the structure of the scenario (who does what, in which lane, with which exchanges).
- Logged as a possible improvement for the tool maintainer: Compat finding 25.

**How a view is preserved (for next time)**
1. Render it (`render_diagram_view`).
2. Save the page as an HTML artifact by giving the render link to the workspace tool, so the page never passes through the conversation.
3. Generate the durable link with a readable label, and cite it in the note.
The same steps will be used for the *[SAB] QAS-5 Spill Containment* diagram once the engineer has built it.

---

## Second example: [SAB] QAS-5 Spill containment

The engineer built the second scenario diagram with the same four steps (model commit `8dd6d37`, "Added QAS-5", committed in Capella 6.1 on 2026-12-01, 08:04 US Eastern; touched up in the later commits `440bdc9a` and `41c0a5f`).
- **Diagram:** *[SAB] QAS-5 Spill containment* (`_yTfkgO2GEfGh-LZ-MCLfCg`), System Architecture Blank, System Analysis viewpoint.
- **Read back:** a stored layout (drawn in Capella) with **22 elements**, against 13 for QAS-1, which is consistent with the Contain Spills and Drips chain bringing in its functions, exchanges and the property value group.
- **Chain and group:** *Contain Spills and Drips* with the group *QAS-5 Spill containment* (capacity with no vessel in place, and the limit on liquid escaping a vessel; values TBD until filled, see NOTE-0013).
- **Rendered view:** the engineer chose not to preserve a rendered copy of this one; the permanent link above for QAS-1 shows what a render looks like.
- **A small refinement the engineer made to QAS-1:** a `Units` property (Seconds) was added to its property value group, which keeps the unit visible with the values. The same idea suits QAS-5 (Millilitres).

---

## Sequencing rule learned with QAS-6: push before building

For each new scenario, **the agent's model additions (the property value group and the customer requirements) should be pushed before the engineer builds the diagram.** Otherwise the engineer cannot see the group or the requirements in Capella, and the two sides commit independently, which makes the histories diverge (Compat finding 28; model files are not merged automatically). For QAS-6 the engineer's diagram was built while the agent's four commits were still local, so the pull reported "diverged" and the agent's commits had to be reapplied on top of the engineer's version. The order that works: **1.** agent adds the group and requirements and pushes; **2.** engineer pulls and builds the diagram, showing the group's property values; **3.** engineer draws the satisfy links.
