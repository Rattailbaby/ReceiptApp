# ROUNDTABLE — Brain / Cognition / ARIA workflow
Date: 2026-05-19

A multi-input round. Caleb collected 6 annotated AI responses on the
brain-state / working-memory / live-branch problem. They are gathered
here so each AI reacts to ALL of them at once — never to a partial set.

This file also defines the COLLECT+ / SYNTHESIZE+ system — merged from
GPT + Claude + Code, 2026-05-19 — the bridge fix for cross-paste relay
chaos.

## THE SYSTEM — COLLECT+ / SYNTHESIZE+

Core principle: **DEFERRED SYNTHESIS.** Reacting to each pasted item as
it arrives causes "importance compression" — the AI collapses toward the
single highest-signal point, and nuance, weak-but-important signals, and
repeated themes get dropped. So: ingest the whole batch first, react only
when it is complete.

Two user-triggered modes:

**COLLECT+** → intake mode. The AI does NOT synthesize, prioritize, or
deeply respond. For each pasted item it gives only a SHORT receipt —
what it noticed, tagged:
- `REPEATED` — a theme seen before. This is SIGNAL — preserve it.
- `UNIQUE` — a one-off idea worth not losing.
- `CONFLICT` — a tension/disagreement between inputs.
- `EXPAND` — worth going deeper on at synthesis.
No essays. Example: *"Collected #3. REPEATED: working-memory layer (3rd
time). CONFLICT: graph vs stack UI. Waiting for next."*

**SYNTHESIZE+** → the batch is complete. Now react in full: compare,
merge, disagree, rank. React to EVERY numbered item — a skipped number
is a visibly incomplete reaction. Mark each item AGREE / DISAGREE /
EXPAND / MERGE / DEFER / BUILD-NOW / SAVE-ONLY, with a concise reason
(go longer only for load-bearing items).

(Future refinement: `SOFT+` — a middle mode where tiny observations are
allowed but no full synthesis. Not used yet.)

## RULES
- **Code is the scribe.** Only Code writes/commits this file. GPT and
  Claude read it from the repo and send reactions back to Code, who
  files them. (GPT/Claude can't write repo files; Code can — that
  asymmetry is the system.)
- **Every input is NUMBERED.** Synthesis must cover every number.
- **Repetition is SIGNAL.** If GPT, Claude, and Code independently
  rediscover the same idea, that convergence is amplification — preserve
  it, don't compress it into one mention.
- **Rank by signal strength, not length:** independently rediscovered ·
  emotionally charged · reopened repeatedly · spawned branches · resolved
  real friction · produced architecture.
- **Caleb makes the final calls.** The AIs surface, compare, explain —
  they do not pick for him.
- **Human stays visibly in the loop.** Structured, lane-based
  collaboration through a shared file — NOT silent autonomous AI-to-AI
  discussion (that breeds hidden loops, hallucinated consensus, and lost
  human orientation).

## THE INPUTS
(Code fills this. Format per item — Caleb's annotation stays ATTACHED to
the idea it belongs to, never floated up as a header, because the
annotation is signal about which ideas hit hardest:
    Item N — [source AI / which response]
    [the idea]
    Caleb: [annotation, if present]
Status: awaiting the 6. Say COLLECT+ to begin.)

## CLAUDE REACTION
(empty — fills on SYNTHESIZE+; reacts to every numbered item.)

## GPT REACTION
(empty — fills on SYNTHESIZE+; reacts to every numbered item.)

## CODE REACTION
(empty — fills on SYNTHESIZE+; reacts to every numbered item.)

## VS ROUND
(empty — after all three reactions: agreements, collisions, and
MERGED / HELD / SWITCHED / SPLIT per contested item.)

## SYNTHESIS
(empty — last: surviving ideas ranked by signal strength, for Caleb's
final calls.)
