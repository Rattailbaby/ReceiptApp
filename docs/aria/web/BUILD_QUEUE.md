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
### Category hide/show
- Goal: let Caleb hide individual categories while keeping the rest visible.
- Why it matters: reduces visual noise without forcing full single-category isolation (different from the existing isolate filter).
- File scope: docs/aria/web/ARIA_WEB.html
- Success test: each category can be hidden and restored; graph, START HERE, drag, and panels still work.
- Status: READY — next up.

### Relationship chip why
- Goal: show the edge `why` inside the node panel's connection chips.
- Why it matters: node panels should explain not just what connects, but why.
- File scope: docs/aria/web/ARIA_WEB.html
- Success test: a connected-node chip can reveal the edge `why` when one exists.
- Status: READY.

### User marks
- Goal: let Caleb mark nodes as understood / fuzzy / important / revisit.
- Why it matters: the first personal cognition overlay (the "mark" channel).
- File scope: docs/aria/web/ARIA_WEB.html, localStorage only.
- Success test: marks persist locally across reload; ARIA_GRAPH.json unchanged.
- Status: READY.

## DONE
### Edge click card — commit 9075999
Edge explanations changed from hover to intentional click-to-reveal.
Confirmed working live.

### Edge type-color highlight (C + A) — commit 2bffbf4
Clicking a typed edge highlights the line in its relationship-type color;
the card shows the same type word in the same color. Confirmed working.

## DEFERRED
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
