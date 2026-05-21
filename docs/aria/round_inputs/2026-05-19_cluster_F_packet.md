# Cluster F Reaction Packet — Context drift / staleness / file citation

**Purpose:** Self-contained packet for GPT / Reed / Claude reacting to Cluster F. Contains everything needed without reading the full 5000+ line round file.

**Read at HEAD:** see ARIA repo HEAD when you fetch (stamp it in your reply per Read-at-HEAD candidate)

**Source files for context (optional, if you have time):**
- `docs/aria/ROUND_2026-05-19_FRESH_EYES.md` — full round (large, may truncate)
- `docs/aria/round_inputs/2026-05-19_fresh_eyes_raw.txt` — verbatim 2725-line raw paste
- `docs/system/CANDIDATE_ATTRIBUTES.md` — Read-at-HEAD Stamping candidate already lives here
- `docs/aria/live/ACTIVE_DESK.md` — current live state

**THIS FILE IS SUFFICIENT** for Cluster F reaction.

---

## Primary signal rule

**Caleb's verbatim annotations are PRIMARY SIGNAL.** When in tension with AI proposals, Caleb's annotation wins on direction. Compressed summaries are scan-aids only.

---

## What's already in place (don't propose duplicates)

- **Read-at-HEAD Stamping candidate** (saved earlier in this session, multiple live validation events): every repo-aware AI states the HEAD commit hash it read at when quoting or reasoning from repo files. Already operationally used by Reed and GPT.
- **Caleb Signal Stays Verbatim candidate** (related — preserve user input through AI reaction phases without compression)
- **Independent First / VS Second** candidate
- **Cross-React Always Required** candidate (2-pass minimum, 3rd-pass conditional)
- **`JUNK_DRAWER.md`** (Cluster E synthesis — read-hook now in CLAUDE.md and REED_ROLE.md)
- **`ACTIVE_DESK.md`** with Branch Card schema and shorthand triggers (Cluster B+C synthesis)

---

## Cluster F items (66–74) — what was proposed

Compressed form for quick scan. Verbatim primary-source quotes follow.

66. [REPEATED] Code — **STATE OF PLAY command (`sop`):** CURRENT / DONE / DOING / BLOCKED / READY / DEFERRED / RISKS / NEXT BEST MOVE. Tiny, stable. Caleb's annotation: needs intuitive name — "I wouldn't naturally say SOP."

67. [BUILD NOW] Fresh AI — **Drift detection at session start.** Paste literal prompt — "Read DECISIONS.md and STATE.md. Tell me if anything you're about to do conflicts with an existing decision. If yes, flag it before touching anything." Turns 20 min of explaining into 2 min of AI reading + flagging.

68. [REPEATED/EXPAND] Fresh AI — **Biggest risk = context drift disguised as agreement.** Each AI reasoning from slightly different reality, none of them know it. Outputs look coherent locally, diverge globally.

69. [REPEATED] Fresh AI — **Context contamination masquerading as efficiency** — AIs sound grounded but mix committed state with priors and conversational history. Confidently wrong.

70. [BUILD NOW] Fresh AI — **Every AI that reads the repo cites specific file and line** when claiming current state. Make it a rule, not a preference.

71. [BUILD NOW] Fresh AI — **Context stamp at session start**: "As of [date], you have seen: CORE.md, NOW.md, DECISIONS.md. You have not seen: [anything else]." Doesn't stop drift, makes it visible.

72. [BUILD NOW] Fresh AI — **`CONTEXT_VERSION` field** in NOW.md / ACTIVE_DESK.md (integer, increments per meaningful update). AI referencing outdated version gets flagged, not trusted. (Related to Read-at-HEAD candidate — same mechanism, different anchor.)

73. [UNIQUE/BUILD NOW] Fresh AI — **Context files are written for your memory, not for cold reconstruction.** Monthly cold-test: paste files into fresh session, ask "what's ambiguous, what's assumed but not stated."

74. [SAVE ONLY] Fresh AI — DON'T assume because all AIs read same file they reached same understanding. Same input, different priors, different outputs.

---

## CALEB VERBATIM ANNOTATIONS — PRIMARY SIGNAL

**Raw line 188 — re: item #66 SOP command:**
> "what would this do? and i need something that i would come up with SOP.. idk if i myself would call it that it needs to be more intuitive to me"

Caleb's only direct Cluster F annotation. He's flagged the naming issue ("SOP" isn't natural to him). The rest of Cluster F items lacked Caleb annotation in the raw — they were proposed by fresh AIs as concrete proposals.

**Cluster F-adjacent annotation (raw line 1616, from earlier — re: context drift disguised as agreement):**
> "code does this sometimes but hes right... this is a scary possibility and should be locked in.. or out?"

Caleb directly endorsed item #68's framing of the biggest risk — and named Code's tendency to confidently say things from inference rather than file-read. This validates the Cluster F problem statement empirically.

---

## LIVE VALIDATION EVENTS — this session, Cluster F failure modes happening live

The substrate has been generating Cluster F evidence in real time. The reaction round should engage these directly, not theoretically.

### Event 1 — GPT stale-instruction event (2026-05-19)

GPT instructed Caleb to tell Code to ship a patch that had **already shipped 5 minutes earlier** in commit `6b8e705`. GPT didn't know because GPT did not stamp the HEAD it read at, and the new commit was not relayed.

This is item #68 ("context drift disguised as agreement") + item #71 ("context stamp at session start") in one event. GPT's recommendation was internally consistent but globally wrong because its world model lagged the repo.

### Event 2 — Reed's persistent sandbox staleness (2026-05-20 → 2026-05-21)

Reed has been at HEAD `9a00d01` in its sandbox for the entire multi-day session. Every cluster round, Reed has had to use `git show <hash>:file` to read committed files because its working tree is stuck on the violation branch. Reed has stamped this transparently in every reaction:

> "(read the file from the committed object via `git show`; my working tree is still at `9a00d01`)"

This is item #66 (state-of-play) + item #71 (context stamp) working as designed. Reed names the staleness explicitly every time. Without that discipline, Reed would either silently reason from stale state OR silently fetch and overwrite. The Read-at-HEAD candidate has earned multiple validation events from this exact pattern.

### Event 3 — Code's wikilink mistake (2026-05-21)

Code proposed converting `Related:` to `[[wikilinks]]` without verifying that each concept had its own file. The concepts were sections in one file. Result: broken stub-file links in Obsidian. Reed also proposed this independently.

This is item #69 (context contamination masquerading as efficiency) + item #74 (different priors → different outputs). Code and Reed both assumed per-concept files existed because the relationships were already written; verification was skipped because the proposal felt low-risk.

### Event 4 — Reed sandbox got stale even WITHIN the round it was reacting to

Reed reacted to Cluster E at HEAD `7540f0b`. By the time Reed reacted to the next prompt (`p1.1` cross-react), the round file had moved to `81cf4f9` — and Reed's sandbox was STILL at `9a00d01`. Reed correctly fetched + git-show'd, but the gap between Reed's working tree and origin/main is now multi-day-old.

This is item #72 (CONTEXT_VERSION field). If the round file had a "this is version N" tag at the top, Reed would have caught the staleness at the very top of reading instead of mid-fetch.

---

## Cluster-F-adjacent items from other clusters

Items not numbered as Cluster F but bear directly on context-drift / staleness:

- **#178** — Model updates will silently invalidate governance. Periodic probe runs, dated baseline. Connects because model drift is a different flavor of "AI's understanding has shifted relative to reality."
- **#179** — Asymmetries map between AIs. Caleb's translation layer in his head. Related to staleness because the asymmetries aren't documented; when they change (e.g., Claude getting GitHub MCP enabled), nobody knows the new state.
- **Read-at-HEAD Stamping candidate** (already saved). Cluster F is the cluster that CREATED this candidate's evidence. Cluster F's job is to extend it with concrete mechanisms.

---

## Reaction format (10 fields)

```
CLUSTER F REACTION (packet-driven)
Items: 66–74 + Cluster F-adjacent + four live validation events from this session
Read at HEAD: [stamp it]
Reactor: [GPT, Reed, or Claude — name yourself]
for [p1] in [r30]

1. Core problem this cluster is naming (engage with verbatim + live events)
2. Strongest repeated signal across items
3. Best unique idea
4. Conflict or risk inside the cluster
5. Caleb signal — quote his actual sentence that anchors your reading
6. BUILD NOW — what compounds on Read-at-HEAD candidate already in place
7. SAVE ONLY — keep but not act on
8. DEFER / REJECT — one-sentence reason
9. Smallest next action (file / command / protocol — not abstract)
10. Code prompt if needed (exact paste-ready text for PowerShell Code)
```

Sign your response with `-<Name> [r<N>]` at the end. Per the new signature rule (strengthened 2026-05-21): every response, every phase, every time, no exceptions.

---

## Rules

- Caleb annotations = PRIMARY SIGNAL.
- The Read-at-HEAD candidate already exists — your BUILD NOW should compound on it, not duplicate.
- This session has FOUR live validation events for Cluster F failures. Engage them concretely, not just theoretically.
- "SOP" as a name is rejected by Caleb (raw 188). If you propose a command-style state-of-play primitive, propose a name Caleb would naturally say (per the naming governance rule).
- Naming for any new file/command: Caleb's word wins. AI-coined jargon is the failure mode.
- Watch the Convergence Trap (LOCKED 39): all the Cluster F items point in the same direction; that's exactly when shared blind spots hide.
- READ-ONLY (especially Reed). Do not commit.
- No synthesis. Independent answers first. Cross-react after Caleb relays all three.
- After all three independent answers land + Caleb relays them, this round goes to cross-react (per Cross-React Always Required candidate). Then closing review (3rd-pass conditional). Then SYNTHESIZE+. Don't skip phases.

Post your full reaction in chat. Caleb relays to PowerShell Code.
