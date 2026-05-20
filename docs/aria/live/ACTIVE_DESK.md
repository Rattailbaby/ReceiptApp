# ARIA Active Desk

Live within-session working-memory layer. Overwritten freely as work
moves. Written for tired Caleb and the next AI, not for archival
completeness.

This is NOT a log — `docs/SESSION_LOG.md` is the log.
This is NOT between-session continuity — `docs/system/CURRENT_HANDOFF.json` is that.
This IS the desk: what is on Caleb's working surface right now.

**Boundary vs CURRENT_HANDOFF.json:**
- Handoff JSON = between-session, structured, slow to change, audited.
- Active Desk = within-session, prose, overwritten freely, ephemeral.
- They overlap deliberately. When in tension, handoff wins on facts;
  desk wins on attention.

**Rules:**
- Keep it short. One screen if possible. Past one screen = pruning needed.
- Overwrite freely. Previous state is lost. That is intentional.
- Do not turn it into a history log.
- Use plain names Caleb would naturally understand.
- Capture only what is active, parked, waiting, where to return, and
  what must not be lost.

---

**LAST UPDATED:** 2026-05-20 — Branch Card schema + shorthand triggers + identity-aware recap framing + design constraints (cluster C closed-by-convergence)

---

## ACTIVE

- Fresh-eyes cluster-pass reaction round — Cluster C just closed; Cluster E (GRAVEYARD.md) is the next default

## OPEN BRANCHES

### 🫧 Cluster C — Branching / bubbles / safe exploration
> Why opened: Caleb needs a way to follow side ideas without losing the main thread.

- **State:** Closed-by-convergence 2026-05-20. Branch Card schema (this format) IS the build.
- **Changed:** Verbatim Caleb annotations (raw 318, 951, 1011, 1017, 1223) revealed the destination is a live visual branching surface — but it must be a TREE (causal/temporal), not another web. Branch information shape proven as markdown first; UI earned later.
- **Next:** Use this 🫧 format for OPEN BRANCHES as remaining cluster reactions land (E/F/P/O/M/R).
- **Return to:** Fresh-eyes cluster-pass plan; default next is Cluster E.
- **Do not lose:** Branch Card now, bubble UI later. The card is the seed of the future bubble. Tree-vs-web distinction must be preserved when the visual surface is eventually built.

### 🫧 Cluster E — Rejected approaches / GRAVEYARD.md
> Why opened: Multiple sources flagged "why the alternative was rejected" + GRAVEYARD.md with "signal it's coming back" as the single highest-leverage fix in the whole round.

- **State:** Queued; not yet reacted to.
- **Next:** Run packet-driven cluster pass (build the Cluster E packet first).
- **Return to:** Fresh-eyes plan.
- **Do not lose:** Without this, AIs will keep proposing already-rejected approaches and you'll re-litigate from scratch.

- Cluster F — Context drift / staleness (extends Read-at-HEAD candidate; queued)
- Cluster P — Semantic verification gap (Pass-3 gem; queued)
- Cluster O — Governance belief-system risk (Pass-3 gem; queued)
- Cluster M — Identity drift / Voice Document (Pass-3 gems; queued)
- Cluster R — Pushbacks to current architecture (5 real challenges; queued)
- Fresh-eyes synthesis round (after priority clusters reacted)
- ARIA graph rebuild (deferred 6-step plan in `docs/aria/web/BUILD_QUEUE.md`)
- Re-triage Clusters A, D, G, H, I, J, K, L, N, Q, S, T, U (queued behind the 8 priority clusters)

## PARKED

- Uncrumple flagged-transaction flow inspection (`CURRENT_HANDOFF.json` `next_step` — original app work)
- Full 1–179 flat reaction pass (superseded by cluster-pass discipline)
- Bubble UI / browser-tab live working-memory surface (build protocol first per #138; UI earned after 2 weeks)
- Claude Code Web ROUNDTABLE write-lane decision (open round, needs evidence from read-only use first)
- ROUNDTABLE 6-input brain-state round (parked by Caleb earlier, still open)

## PROTOCOL — triggers, recap framing, design constraints

### Branch Card rules
- If a Branch Card gets long, it is failing.
- If there are too many Branch Cards, close or park branches before opening more.
- Branch Cards should use Caleb-recognizable names, not AI-coined jargon unless Caleb uses that name naturally.

### Shorthand triggers — vocabulary Caleb already says

Single words or short phrases Caleb may use mid-conversation. Code recognizes and acts:

- **"park"** or **"park: [thing]"** — Caleb pauses current ACTIVE to switch to [thing]. Capture current ACTIVE as a Branch Card under OPEN BRANCHES (use 🫧 format above). Set ACTIVE to [thing]. Commit.

- **"back"** or **"back to [name]"** — Caleb returns to a paused branch. Read its Branch Card from OPEN BRANCHES; restore as ACTIVE; remove that card from OPEN BRANCHES. Commit.

- **"sidequest"** — equivalent to "park", but the resulting Branch Card name is tagged `[sidequest]`.

- **"soc"** — Caleb has a stream-of-consciousness idea. Add a compact `[soc]`-tagged ONE-LINE entry under OPEN BRANCHES (NOT a full Branch Card — just: `- [soc] [name] — [the idea, one sentence] — return: [current ACTIVE]`). Do NOT change ACTIVE. SOC captures without focus-shift (honors raw 851: tangents are sometimes the actual flow).

- **"+"** — triggers a Blind Trio Round on the current ACTIVE (already convention; documented for completeness).

- **"pt"** or **"pressure test"** — enter Pressure Test mode for the current ACTIVE. Code's next response: no enthusiasm, no expansion, attack assumptions, simplify, ask what breaks. Mode ends when ACTIVE closes or Caleb redirects.

- **"desk"** — Code prints current ACTIVE_DESK.md contents (read-only display, no modification).

### Recap framing — identity-aware writing (raw 1223)

Every Branch Card's "Do not lose" and "Return to" fields are written FROM past-Caleb TO future-Caleb. NOT generic state descriptions. When Code populates them, ask: *what would past-Caleb want future-Caleb to know to pick up this thread cleanly?* Write THAT.

Principle from raw line 1223: "a ppop up for this is what you should know now because your the one who made it lol."

### Design constraints

- **Caleb-initiated only:** Park-this and sidequest are ALWAYS Caleb-initiated. Code never auto-parks based on tangent detection (raw 851 — tangents are sometimes the actual flow that produces the best ideas).
- **Friction-only auto-prompt:** Code MAY surface "want to park this?" ONLY on explicit friction signals (looped repetition, lost-thread questions). Never on tangent detection alone.
- **Case-insensitive triggers:** Triggers accept case-insensitive matching and trailing punctuation.
- **Visual destination is a TREE:** The eventual visual surface for these branches is a TREE (causal/temporal), not another web. Per raw 1011: "different ways of thinking made into their real world structures." The ARIA web is for concepts; the branch surface is for threads.

### Naming flag — "DESK"

Raw 1318 flags "DESK" as not yet a word Caleb naturally says. The file is named ACTIVE_DESK.md as the closing decision from cluster B. Re-triage the file name after 2 weeks of lived use. Do NOT rename now.

## WAITING ON

- Caleb to direct next cluster (E by default — GRAVEYARD.md)
- GPT and Claude Code Web for remaining cluster reactions (E/F/P/O/M/R)

## RETURN TO

- After Cluster C build → Cluster E packet → reaction round → SYNTHESIZE+ → build → next cluster

## DO NOT LOSE

- **Working memory is the missing live layer between chat and long-term graph.** ARIA's spine, not a feature. (Cluster B thesis.)
- **Branch Card now, bubble UI later.** The card is the seed of the future bubble. Tree-vs-web distinction preserved.
- **Build protocol/file first, UI later** (per #138 cluster R pushback).
- **2-week audit pre-commitment:** if this file stays unused after 2 weeks, the answer was never "make a file" — something else Cluster B didn't name.
- **Convergence Trap (LOCKED 39):** strong convergence might mean shared blind spot. Watch for it.
- **Caleb Signal Stays Verbatim candidate** — extension of LOCKED 27 to user input. Two live validation events in 24 hours (compression-shifted-the-answer + before-after-packet pattern). Strong promotion candidate.
- **Read-at-HEAD candidate** — two live validation events today. Strong promotion candidate.
- **Substrate test PASSED** — Claude Code Web is a usable read-only Claude-role substrate.
- **ACTIVE_DESK tutorial owed to Caleb** — once the current build wave closes (Cluster E build at least, maybe through R), walk Caleb through how Active Desk works in practice: what each section is for, when to use each trigger, how to read a Branch Card, when soc vs park vs sidequest, what a session-close should look like. He explicitly asked for this 2026-05-20 and deferred it to not break the build flow.
