# ARIA WEB BUILD QUEUE

Purpose: keep already-approved ARIA web tasks visible and ordered, so
ideas don't pile up faster than they get built. The file is the channel
— Code self-feeds from here instead of Caleb relaying each prompt.

## Rule
- Only ONE item in DOING at a time.
- New ideas go to DEFERRED (or `ARIA_IDEAS.md`) unless they directly
  unblock the current item.
- Every item carries: goal / why it matters / file scope / success test
  / status.
- `ARIA_IDEAS.md` = undecided ideas. This queue = decided + scoped tasks.
  An item only belongs here once it is greenlit and fully scoped — Code
  must never have to improvise on a queue item.

## Safety net (how a queue run works)
- One commit per item.
- Validate after each item: script syntax check, 29 nodes / 47 edges
  still load, and START HERE / node panels / glossary / drag / undo /
  save-reset still work.
- Stop on the FIRST failure — do not continue to the next item.
- Stop if an item needs a decision that has not been made.
- On return, Code gives a briefing: commits made (with HEADs), what
  changed in plain English, what to test on the live Pages URL, what (if
  anything) broke and the rollback option, and the next item.
- Batch only small single-file renderer tasks. NEVER batch: schema
  changes, data migrations, new modes, mobile work, or anything touching
  multiple files.

## DOING
(none — awaiting "go on DOING item")

## READY
(empty — all queued renderer items shipped. Next up is the graph rebuild; see DEFERRED.)

## DONE
### Relationship chip why — commit 4b2f280
Node-panel connection chips show the edge why on hover (title attribute)
when one exists; a dotted underline marks which chips have a why. Pending
Caleb's live test.

### User marks — commit 98b5117
The node panel has a YOUR MARK row — understood / fuzzy / important /
revisit. Marks persist in localStorage (aria_web_marks) and show as a
colored dot on the node's corner; ARIA_GRAPH.json untouched. Pending
Caleb's live test.

### Category hide/show — commit 908d70e
Category buttons became hide/show toggles (hide a category, click again to
show; "all" clears all hidden). Replaces the old single-category isolate.
Pending Caleb's live test.

### Edge click card — commit 9075999
Edge explanations changed from hover to intentional click-to-reveal.
Confirmed working live.

### Edge type-color highlight (C + A) — commit 2bffbf4
Clicking a typed edge highlights the line in its relationship-type color;
the card shows the same type word in the same color. Confirmed working.

## DEFERRED
### Graph currentization / rebuild — 6-step plan
Why: the graph froze at 29 nodes on 2026-05-15 and no longer represents the project — selection-under-abundance, relationship meaning, concept governance, and personal overlays are all missing. This rebuild makes the web show ARIA's real evolution.
Sources: ARIA_REAL_STORY.md (narrative lineage), GRAPH_REBUILD_SPEC.md (clean 12-concept spec), GRAPH_CURRENTIZATION_NOTES.md (raw ~60-candidate pool), GPT_PRE_CLONE_MISSING_STORY.md (20 layers), docs/system/GPT_CLONE_2026-05-18.md.
GPT's rule: add nodes GRADUALLY (3-5 at a time, never ~40 at once); preserve uncertainty; the graph should show the response chain, not just new bubbles.
Status: DEFERRED — scoped and ready. Steps 1-2 are decision work that needs Caleb; run as its own focused thread.

**Step 1 — Consolidate harvest files**
- Goal: merge the 5 overlapping harvest files into one clean rebuild source.
- File scope: one new consolidated source file in docs/aria/web/; the 5 harvest files stay as archive.
- Success test: one file holds every candidate concept once, deduplicated, each with a confidence note.
- In the loop: Caleb (light) — confirm nothing important got dropped.

**Step 2 — Triage candidates**
- Goal: for each candidate, decide — promote to node / merge into an existing node / glossary-only / defer / discard.
- File scope: the consolidated source (annotate decisions); no graph change yet.
- Success test: every candidate has a decision; the promote list is finalized.
- In the loop: Caleb (heavy) — promote-vs-merge is a judgment call; this is a sit-down decision pass.

**Step 3 — Add nodes in small batches**
- Goal: add promoted concepts to ARIA_GRAPH.json as nodes, 3-5 at a time.
- File scope: docs/aria/web/ARIA_GRAPH.json (nodes); each new node needs a fixed_position.
- Success test: per batch — JSON valid, web still loads, new nodes render in place.
- In the loop: Code builds; Caleb tests each batch live.

**Step 4 — Wire edges with causal direction**
- Goal: for each batch's new nodes, add edges with type + why + correct causal direction.
- File scope: docs/aria/web/ARIA_GRAPH.json (edges).
- Success test: each new edge has type + why; direction matches the harvest's causal account.
- In the loop: Code — directions sourced from the harvest files, not inferred.

**Step 5 — Update start_paths**
- Goal: revise start_paths so the guided walk reflects the new story shape (the response chain).
- File scope: docs/aria/web/ARIA_GRAPH.json (start_paths).
- Success test: START HERE walks a coherent, updated story.
- In the loop: Caleb — confirm the path tells the story right.

**Step 6 — Renderer pass (if needed)**
- Goal: any renderer change the larger graph needs — e.g. a narrated story mode, family-grouping visuals.
- File scope: docs/aria/web/ARIA_WEB.html.
- Success test: the bigger graph stays readable and navigable.
- In the loop: Caleb tests feel.

### Edge Direction Indicators
- Goal: show CAUSAL direction on edges as a small pointed tip on the source node's circle, rotating to point toward the target node.
- Why it matters: plain lines can't show which idea produced which; causal direction makes the graph readable as logic, not just geometry.
- File scope: docs/aria/web/ARIA_WEB.html (renderer) + docs/aria/web/ARIA_GRAPH.json (direction verification pass first).
- Prerequisite: an edge-direction data pass — verify each edge's from->to matches CAUSAL direction (A produced/revealed/caused B), not layout convenience. This pass comes before any render work.
- Direction type: CAUSAL, not chronological (decided 2026-05-18).
- Status: DEFERRED — move to READY only after the edge-direction data pass.

- Save-as / named layout versions
- Auto-arrange / cleanup layout modes
- Edge-node collision avoidance (no line through unrelated nodes)
- Curved or bundled lines
- Phone card / re-entry mode
- Visual theme presets (3 curated: warm-dark / light / high-contrast)
- Thought Sandbox / Playable Cognition
- Research notes folder
- Full aria_state.json overlay
