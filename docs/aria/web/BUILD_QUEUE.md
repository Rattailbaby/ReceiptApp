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
### Relationship chip why
- Goal: show the edge `why` inside the node panel's connection chips.
- Why it matters: node panels should explain not just what connects, but why.
- File scope: docs/aria/web/ARIA_WEB.html
- Success test: a connected-node chip can reveal the edge `why` when one exists.
- Status: READY — next up.

### User marks
- Goal: let Caleb mark nodes as understood / fuzzy / important / revisit.
- Why it matters: the first personal cognition overlay (the "mark" channel).
- File scope: docs/aria/web/ARIA_WEB.html, localStorage only.
- Success test: marks persist locally across reload; ARIA_GRAPH.json unchanged.
- Status: READY.

## DONE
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
### Graph currentization / rebuild
- Goal: bring ARIA_GRAPH.json current — add the ~12 post-2026-05-15 concepts as nodes and wire their edges to existing nodes, so the web shows ARIA's real evolution instead of a frozen 2026-05-15 snapshot.
- Why it matters: the graph froze at 29 nodes; it no longer represents the project (selection-under-abundance, relationship meaning, concept governance, personal overlays are all missing).
- File scope: docs/aria/web/ARIA_GRAPH.json (data). Triaged spec: docs/aria/web/GRAPH_REBUILD_SPEC.md (the cleaner 12 nodes + connections). Raw candidate pool (~60, needs triage): docs/aria/web/GRAPH_CURRENTIZATION_NOTES.md. Narrative: docs/aria/ARIA_REAL_STORY.md.
- First sub-step: triage the candidate pool — promote / merge / glossary-only / defer / discard — before any node is added.
- Approach (GPT's rule): add concepts GRADUALLY, not all 12 at once; preserve uncertainty; the graph should show the response chain, not just 12 new bubbles. Multi-step — scope into its own thread when ready.
- Status: DEFERRED — sourced and ready; needs scoping into steps before it runs.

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
