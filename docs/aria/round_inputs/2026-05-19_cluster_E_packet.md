# Cluster E Reaction Packet — Rejected approaches / GRAVEYARD.md / closing-the-loop

**Purpose:** Self-contained packet for GPT / Reed reacting to Cluster E. Contains everything needed without reading the full 5000+ line round file.

**Read at HEAD:** see ARIA repo HEAD when you fetch (stamp it in your reply)

**Source files for context (optional, if you have time):**
- `docs/aria/ROUND_2026-05-19_FRESH_EYES.md` — full round (large, may truncate)
- `docs/aria/round_inputs/2026-05-19_fresh_eyes_raw.txt` — verbatim 2725-line raw paste
- `docs/aria/live/ACTIVE_DESK.md` — current live state

**THIS FILE IS SUFFICIENT** for Cluster E reaction.

---

## Primary signal rule

**Caleb's verbatim annotations are PRIMARY SIGNAL.** When in tension with AI proposals, Caleb's annotation wins on direction. Compressed summaries are scan-aids only.

---

## Cluster E items (60–65) — what was proposed

Compressed form for quick scan. Verbatim primary-source quotes follow.

60. [BUILD NOW / UNIQUE / ★ GEM] Fresh AI — **GRAVEYARD.md** — rejection record. Format: short name · rejected date · the idea · why it seemed right · why wrong · **the signal it's coming back** (last field nobody adds; the one that pays off). Counter to AI behavior drift surfacing rediscovered-bad-ideas.

61. [BUILD NOW] Fresh AI — DECISIONS.md mandatory field: **"why the alternative was rejected."** Reason against matters more than reason for. **THE SINGLE HIGHEST-LEVERAGE FIX in this whole round** per multiple sources.

62. [BUILD NOW] Fresh AI — DECIDED + CLOSED tag. When AI relitigates, paste the line: "decided, here's why, move on."

63. [BUILD NOW / UNIQUE] Fresh AI — `CHALLENGED.md` — pressure-release valve for legitimate reconsideration. Separates real challenge from circular drift.

64. [BUILD NOW] Fresh AI — Session rule: any AI proposing an approach must check DECISIONS.md and say why raising it again. Makes re-litigation explicit, not accidental.

65. [SAVE ONLY] Fresh AI — DON'T lock decisions so hard reconsideration becomes impossible. CHALLENGED.md is the release valve — use it.

---

## CALEB VERBATIM ANNOTATIONS — PRIMARY SIGNAL

Read these as primary. Raw line numbers from `docs/aria/round_inputs/2026-05-19_fresh_eyes_raw.txt`.

**Raw line 1619 — re: clever thing you're missing (rejection record / GRAVEYARD):**
> "if we are missing this great point what else are we missing.? or are we missing it? id so what else"

Caleb's annotation is genuine open-question — he didn't dismiss the GRAVEYARD idea, he asked "what else might we be missing." Translation: he wants the GRAVEYARD AND a check for what other patterns might apply. The annotation is light because the proposal itself is dense — there wasn't much for him to push back on; the idea was new.

---

## VERBATIM PRIMARY SOURCE — the full GRAVEYARD proposal

Raw lines 1622–1639 from the COLLECT+ source. This is the unique gem one fresh AI produced. Multiple other AIs in cross-react identified it as the highest-leverage of the round.

> **A permanent record of why you rejected things.** Not what you built. What you didn't build, and why. You have commits, changelogs, CONTEXT.md, decision logs — those track what won. Nothing tracks what lost. Six months from now every rejected approach, every architectural dead end, every "we tried that and it broke X" lives only in your head or in stale conversation history that nobody reads. Including the AI sessions that surface the same bad idea again and again because they have no memory of the funeral. The compounding problem isn't losing track of decisions. It's **re-litigating closed questions** — with yourself, with new AI sessions, with collaborators if this ever gets one. Every time you re-open a settled question you pay full price again. You re-explore the branch. You rediscover why it fails. Sometimes you almost commit to it before something stops you. That tax compounds. The non-obvious part: **this is also your protection against AI behavior drift.** Claude Code in six months is a different model than Claude Code today. GPT too. New sessions, new models, smarter-seeming reasoning — they'll confidently resurface the exact approaches you already rejected, with better arguments than before. Without a rejection record, you have no fast counter. With one, you have a sentence.

**What it looks like in practice** — A file called `GRAVEYARD.md` in the repo root (or `docs/system/`). Not a log — a reference document. Format is fixed:

```
## [Short name for the rejected approach]

**Rejected:** [date]
**The idea:** one sentence
**Why it seemed right:** one sentence
**Why it's wrong for this project:** one or two sentences — specific, not vague
**The signal that it's coming back:** what does it look like when someone (or an AI)
is about to propose this again
```

> That last field is the one nobody thinks to add. It's the one that actually pays off. Because bad ideas don't come back wearing the same clothes — they come back reframed. If you've written down what the re-emergence looks like, you catch it in the first paragraph instead of the fifth conversation.

**Example entry:**

```
## Shared state via global context object

**Rejected:** 2025-11
**The idea:** single global store passed through all modules for simplicity
**Why it seemed right:** fewer props, faster to prototype
**Why it's wrong:** kills testability, creates invisible coupling,
  the meta-system and the app can't share state safely
**The signal it's coming back:** any suggestion that starts with
  "what if we just had one place where..." or proposes a singleton
```

> You start every new AI session that touches architecture with: "read GRAVEYARD.md before proposing solutions." Takes three seconds to add to a prompt. Saves the twenty minutes where a confident AI walks you back to a dead end you already mapped. Six months from now that file is institutional memory. A year from now it's the thing that makes the difference between a project that compounds and one that circles.

---

## VERBATIM PRIMARY SOURCE — DECISIONS.md "why the alternative was rejected" field

Different fresh AI, same round, related proposal (raw lines ~2630–2648):

> **DECISIONS.md, append-only, with one mandatory field you're probably not including: `why the alternative was rejected`. The reason against matters more than the reason for. An AI that understands why Option B was rejected won't suggest it again. One that only knows Option A was chosen will keep rediscovering Option B.**

> **Single highest-leverage fix:** The `why the alternative was rejected` field in DECISIONS.md. This one change eliminates most re-litigation, improves AI orientation, and forces you to think more clearly at decision time. It costs 30 extra seconds per decision and pays compound returns for months.

Plus the `CHALLENGED.md` valve:

> Add a `CHALLENGED.md` as a pressure valve. When an AI or you have genuine reason to think a closed decision should be reopened, it goes in CHALLENGED — not relitigated in session, not ignored. It gets a proper review at a scheduled time. This separates legitimate reconsideration from circular drift.

**Important caveat (raw, do not skip):**

> Do NOT lock decisions so hard that legitimate reconsideration becomes impossible. The goal is friction against drift, not a ban on changing your mind. CHALLENGED.md is the right release valve — use it.

---

## Cluster-E-adjacent items from other clusters

Items that aren't numbered as Cluster E but bear directly on the rejection-record problem:

- **#176** — Event-sourcing principle for decisions: "we decided X because Y on [date]" closes the question. Append-only. (Reed framing in the original round.)
- **#177** — Roads-not-taken are invisible. Distinct from decision log — a "didn't-do / why" map. (Cluster K context — connects to GRAVEYARD directly.)
- **#178** — Model updates will silently invalidate governance. Periodic probe runs, dated baseline. Connects because GRAVEYARD is part of the protection against model drift surfacing rediscovered-bad-ideas.

---

## What's already built (so BUILD-NOW shouldn't duplicate)

- **`docs/SESSION_LOG.md`** — log of confirmed patches. Forward-only history of what was DONE. Does NOT track rejections, alternatives, or "why not."
- **`docs/system/CURRENT_HANDOFF.json`** — current state + queue. Has `next_step` and `unresolved_threads`. Does NOT have a structured rejection field.
- **`docs/system/LOCKED_ATTRIBUTES.md`** — promoted rules with rationale. Has "why" baked in but only for rules that became locked.
- **`docs/system/CANDIDATE_ATTRIBUTES.md`** — pending review + promoted (which is forward-only) + rejected (which is barely used). The "## Rejected" section exists but is sparse and unstructured.
- **`docs/aria/live/ACTIVE_DESK.md`** — within-session state. PARKED section holds "set aside" things but not "rejected approaches."

**The actual gap:** there is no place that says *"we considered X and didn't do it because Y, and the signal X is coming back is Z."* Closest existing structure: `CANDIDATE_ATTRIBUTES.md` `## Rejected` section — but it's not structured for the use case, has no "signal it's coming back" field, and isn't referenced at session start.

Three live validation events from this session alone where GRAVEYARD would have helped:
1. **GPT proposed adding Gemini as a "cold critic"** mid-substrate-round 2026-05-19. Caleb had already vetoed Gemini. If a GRAVEYARD entry existed, GPT could have read it and skipped the proposal.
2. **GPT proposed building the Cluster E packet itself** (or so its Reed-substrate counterpart did) — autonomous next-step execution that was already implicitly rejected by Only One Executor. GRAVEYARD entry would have caught it.
3. **Reed's wikilink conversion idea** wasn't rejected, but Code and Reed both missed that concepts-as-sections meant the wikilinks would break. A GRAVEYARD entry for "in-file [[wikilinks]] without per-concept files" would have prevented the round of broken stubs we just cleaned up today.

These three events ALONE — same session — make the case for GRAVEYARD empirical, not theoretical.

---

## Reaction format (10 fields)

```
CLUSTER E REACTION (packet-driven)
Items: 60–65 + Cluster E-adjacent + verbatim primary sources
Read at HEAD: [stamp it]
Reactor: [GPT or Reed — name yourself]

1. Core problem this cluster is naming (engage with verbatim, not summaries)
2. Strongest repeated signal across items
3. Best unique idea
4. Conflict or risk inside the cluster
5. Caleb signal — quote his actual sentence(s) that anchor your reading
6. BUILD NOW — what compounds on existing files; smallest concrete next move
7. SAVE ONLY — keep but not act on
8. DEFER / REJECT — one-sentence reason
9. Smallest next action (file / command / protocol — not abstract)
10. Code prompt if needed (exact paste-ready text for PowerShell Code)
```

---

## Rules

- Caleb annotations = PRIMARY SIGNAL.
- Engage the real fork: the "single highest-leverage fix" framing (multiple AIs said so) creates promotion pressure. Be honest — is it actually the highest-leverage? Or is GRAVEYARD itself the higher-leverage piece (which doesn't require modifying every decision retroactively)?
- Look for the practical objection: GRAVEYARD requires retroactive thought about EVERY rejected approach this project has ever had. That's potentially a large up-front cost. How do we make it incremental?
- Consider naming: "GRAVEYARD" is morbid — Caleb's naming-flag from the desk (raw line 1318 "DESK? what?") applies. What would Caleb naturally say? "Don't" / "Tried-and-failed" / "Rejected" / "Closed Doors" / something else?
- READ-ONLY (especially Reed). Do not commit.
- Gemini excluded per Caleb 2026-05-19.
- No synthesis. This is your reaction lane. Synthesis happens after Caleb says SYNTHESIZE+.

Post your full reaction in chat. Caleb relays to PowerShell Code.
