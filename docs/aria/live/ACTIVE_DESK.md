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
- Capture only what is active, parked, waiting, queued, recently done,
  and what must not be lost.

---

**LAST UPDATED:** 2026-05-24 — Cluster F complete; Cowork Claude established as cross-substrate seat; two insights captured; Reed session still down; surfacing queue to Caleb

---

## ACTIVE

- **Waiting on Reed / deciding next cluster** — Cluster F is fully wrapped. Reed's cloud session is stuck on the violation branch — needs Caleb to restart before Cluster E reaction round can run (both GPT and Reed needed). Computer Use relay experiment deferred per the revised test sequence (manual relay validated first, Computer Use only after briefing format proven — it passed). Cowork Claude is live as the fourth seat (cross-substrate audit role). Next queued cluster is E (Junk Drawer / "why rejected" / GRAVEYARD.md signal). When Reed is back: build Cluster E packet → GPT + Reed reaction round → synthesize → build. While waiting: see QUEUE below for things that don't need Reed.

## OPEN BRANCHES

### 🫧 [sidequest] LoadBlock setup (paused 2026-05-24) — Trio adopted, awaiting LBclaude reply + Dex Tk question

> Why opened: New Python/Tkinter app to test ARIA primitives on a fresh project from day 1; informs ARIA's "Portable Primitives, Local Shape" through real cross-project friction.

- **State:** Trio adopted (Dex sole committer, Reed drafter, Caleb approves). SESSION_LOG.md created on LoadBlock side. Team protocol committed there. Dex idle, waiting on Caleb response to Tk 8.6 doc-drift SESSION_LOG-line question. LBclaude reply pending on the outside-perspective 5-question fill-in Caleb pasted 2026-05-22.
- **Changed:** "Portable Primitives, Local Shape" principle emerged from this work (Code+GPT convergence 2026-05-24; attribution corrected in commit `92884ad`). New ARIA vibe traps shared with LoadBlock as awareness only — at-clear ritual NOT pushed (deferred until LoadBlock earns it via real drift events). LoadBlock-Reed signs as `-Reed [LoadBlock]` to disambiguate from ARIA-Reed.
- **Next:** Answer Dex's Tk 8.6 question. Read LBclaude reply when it lands. Do not push new structure to LoadBlock.
- **Return to:** When Cluster F test + recap wrap, return here.
- **Do not lose:** Dex is sole committer; LoadBlock has its own VIBE_CODE_TRAPS.md (awareness adopted, structural at-clear ritual NOT adopted — intentional per the Portable Primitives principle); naming collision with ARIA-Reed handled via project-suffix signatures.

### 🫧 Cluster E (done — moved to SESSION_LOG)

(Junk Drawer built, round closed 2026-05-21 at HEAD `2b12a3a`. Full record in SESSION_LOG.)

- [soc] Briefing Room + Claude Computer Use relay design (revised 2026-05-24 after Reed [r19] + Claude [outside-read-1] pushback) — Code drafts briefing section in round file; Reed audits independently as the read-only catch layer; "Caleb-proxy catches" framing dropped (was Code grading own synthesis = trap #9); replaced with "Code's own uncertainty" (Code surfaces what it's least sure about, never speaks as Caleb's judgment). Plain operational role names: Caleb=decision maker / Code=executor / GPT=planner / Claude=sensemaker / Reed=read-only reviewer (no CEO/President roleplay — corrected by GPT). Principle candidate: "no hidden AI meetings without a Caleb-readable briefing." Test sequence: Step 1 manual relay + briefing draft + Reed audit (validates briefing format with Caleb still reading raw). Step 2 Computer Use relay ONLY if briefing format proves trustworthy. Don't test both variables on same first run. — return: [sidequest] LoadBlock (paused in OPEN BRANCHES)

### 🫧 Cluster E (DONE earlier in queue list — placeholder removed; live cluster work continues with F)


> Why opened: Multiple sources flagged "why the alternative was rejected" + GRAVEYARD.md with "signal it's coming back" as the single highest-leverage fix in the whole round.

- **State:** Queued; not yet reacted to.
- **Next:** Build the Cluster E packet (focused, with verbatim annotations as PRIMARY SIGNAL — same pattern as Cluster C packet), send to GPT + Reed in parallel.
- **Return to:** Fresh-eyes plan.
- **Do not lose:** Without this, AIs will keep proposing already-rejected approaches and you'll re-litigate from scratch.

- Cluster F — Context drift / staleness (queued)
- Cluster P — Semantic verification gap (queued)
- Cluster O — Governance belief-system risk (queued)
- Cluster M — Identity drift / Voice Document (queued)
- Cluster R — Pushbacks to current architecture (queued)
- Fresh-eyes synthesis round (after priority clusters reacted)
- ARIA graph rebuild (deferred 6-step plan in `docs/aria/web/BUILD_QUEUE.md`)
- Re-triage Clusters A, D, G, H, I, J, K, L, N, Q, S, T, U (queued behind priority 8)

## QUEUE (do next, when current closes)

Concrete future tasks, distinct from PARKED (held aside long-term) and OPEN BRANCHES (paused threads returnable via `back`). Triggered by `later`, `q`, or `queue`.

- [ ] **ACTIVE_DESK tutorial for Caleb** — once the build wave closes (Cluster E build at least, maybe through R), walk Caleb through how Active Desk works in practice: each section, each trigger, how to read a Branch Card, when soc vs park vs sidequest, what a session-close looks like. Explicitly asked 2026-05-20, deferred to not break build flow.

- [ ] **Split CONCEPT_GLOSSARY into per-concept files** (Reed's full Option C from the 2026-05-21 Obsidian round) — ~30 new files in `docs/aria/concepts/`, one per concept. CONCEPT_GLOSSARY.md becomes an index. Real activation of Obsidian graph view as a concept-web prototype. **Trigger to build:** when Caleb actually wants to navigate concepts in Obsidian and the single-file structure becomes the bottleneck. Don't build because "the idea sounded good in a round." Build when there's a real navigation pain.

## PARKED

- Uncrumple flagged-transaction flow inspection (`CURRENT_HANDOFF.json` `next_step` — original app work)
- Full 1–179 flat reaction pass (superseded by cluster-pass discipline)
- Bubble UI / browser-tab live working-memory surface (build protocol first; UI earned after 2 weeks)
- Claude Code Web (now Reed) write-lane decision (open round, needs evidence from read-only use first)
- ROUNDTABLE 6-input brain-state round (parked by Caleb earlier, still open)

## DONE (recent)

Recently completed threads. Check the box `[x]` in your editor or split-view preview (with Markdown All in One installed) and save with `Ctrl+S` — Code detects the `[x]` on disk and archives the entry to `SESSION_LOG.md`. Acknowledged entries are removed from this section.

- [ ] **Cluster F — Context drift / staleness reaction round** — GPT + Reed reacted independently to the Cluster F packet. Both named the same core problem (AIs sounding confident from stale data). Both picked the same best idea (cold-read test — our files are written for people who remember the context, not for a cold reader). They disagreed on the fix: GPT wanted a `state check` command you type; Reed wanted every response to automatically show "I'm N commits behind." Caleb picked both (Option 3). Three things shipped: (1) `state check` trigger in ACTIVE_DESK PROTOCOL; (2) Read-at-HEAD stamp extended to show the origin-delta; (3) briefing rules for tired-Caleb clarity. Reed audited Code's briefing and caught real bias (Code's summary quietly favored Reed's proposal over GPT's — same Claude substrate). The bias didn't affect Caleb's decision but would have on a pick-one choice. Briefing format now locked with audit step permanent. Cowork Claude joined as the fourth seat (cross-substrate auditor). Two insights from their tool inventory captured to ARIA_IDEAS. Key thing to know: GPT is now the only non-Claude seat in the four-seat trio; three-Claude convergence is a stronger red flag than two-Claude was.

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

- **"soc"** — Caleb has a stream-of-consciousness idea. Add a compact `[soc]`-tagged ONE-LINE entry under OPEN BRANCHES (NOT a full Branch Card — just: `- [soc] [name] — [the idea, one sentence] — return: [current ACTIVE]`). Do NOT change ACTIVE. SOC captures without focus-shift (honors raw 851: tangents are sometimes the actual flow). **`soc` is locked to this meaning — never repurposed for concrete deferred tasks.**

- **"later"** / **"q"** / **"queue"** / **"queue: [task]"** — Caleb has a CONCRETE future task to surface when current ACTIVE closes. Add a `- [ ] **[task name]** — [one-line description]` entry to the QUEUE section. Do NOT change ACTIVE. Distinct from `soc` (fuzzy idea, no concrete task) and `park` (focus shift). When the current ACTIVE chain closes, surface the next QUEUE item to Caleb.

- **"+"** — triggers a Blind Trio Round on the current ACTIVE (already convention; documented for completeness).

- **"pt"** or **"pressure test"** — enter Pressure Test mode for the current ACTIVE. Code's next response: no enthusiasm, no expansion, attack assumptions, simplify, ask what breaks. Mode ends when ACTIVE closes or Caleb redirects.

- **"desk"** — Code prints current ACTIVE_DESK.md contents (read-only display, no modification).

- **"state check"** (added 2026-05-24 via Cluster F round, GPT [r30] proposal + Caleb option 3) — Caleb is unsure what is current, or wants to verify an AI is reasoning from current reality (not stale state). AI responds with:
  - **Current:** what is active right now (the current ACTIVE thread)
  - **Read:** files / HEAD / sources actually loaded into context
  - **Not read:** important files or context that wasn't checked
  - **Stale risk:** anything that may be out of date (especially after a `/clear` or context summary)
  - **Next:** one recommended next move

  Plain version: *"show me what reality you are using before we decide."* Distinct from `desk` (which prints the desk file's literal contents). `state check` describes what the AI itself has actually loaded and what it's not sure about.

### Done detection (no trigger needed — auto-detected by Code)

When a thread/cluster completes (Caleb says "we just finished," "moving on," "cluster X is built," or context makes completion obvious), Code does this without asking:

1. Writes a short summary (3-5 lines, ELI5 grade) of what was accomplished and key things Caleb should know
2. Adds the entry to the DONE (recent) section as `- [ ] **[Thread name]** — [summary]`
3. Logs the full record to `SESSION_LOG.md`
4. Removes the corresponding Branch Card from OPEN BRANCHES (if it was there)
5. Caleb reads the summary in MPE preview; checks the box if MPE write-back is on, OR tells Code "I read it"
6. Next session, the acknowledged entries rotate out of DONE

The desk stays glanceable. Permanent record stays in SESSION_LOG.

### Backburner (Caleb-initiated trigger)

- **"backburner"** or **"backburner [name]"** — moves a current ACTIVE or OPEN BRANCH to PARKED with a long-term-hold note. Distinct from `park` (short-term pause, returnable via `back`). Backburnered items don't auto-return; they require explicit pickup.

### Recap framing — identity-aware writing (raw 1223)

Every Branch Card's "Do not lose" and "Return to" fields are written FROM past-Caleb TO future-Caleb. NOT generic state descriptions. When Code populates them, ask: *what would past-Caleb want future-Caleb to know to pick up this thread cleanly?* Write THAT.

Principle from raw line 1223: "a ppop up for this is what you should know now because your the one who made it lol."

### Design constraints

- **Caleb-initiated only:** Park-this, sidequest, backburner, later/q/queue are ALWAYS Caleb-initiated. Code never auto-parks based on tangent detection (raw 851 — tangents are sometimes the actual flow that produces the best ideas).
- **Auto-done is the only auto-trigger.** When context makes completion obvious, Code auto-writes a DONE entry. Caleb acknowledges by checkbox or verbal confirm.
- **Friction-only auto-prompt:** Code MAY surface "want to park this?" ONLY on explicit friction signals (looped repetition, lost-thread questions). Never on tangent detection alone.
- **Case-insensitive triggers:** Triggers accept case-insensitive matching and trailing punctuation.
- **Visual destination is a TREE:** The eventual visual surface for these branches is a TREE (causal/temporal), not another web. Per raw 1011: "different ways of thinking made into their real world structures." The ARIA web is for concepts; the branch surface is for threads.

### Briefing rules (added 2026-05-24 — first earned via Cluster F round)

When Code drafts a briefing/recap section for Caleb (round closeouts, multi-AI synthesis, audit results):

- **Plain language is mandatory.** Briefings must pass the Caleb-readable test. If Caleb says "doesn't make sense" or asks "what is X?" — rewrite in plain English with terms defined when used. First test 2026-05-24 (Cluster F round): first draft failed (too much AI-internal jargon — Read-at-HEAD, items #66-#74, Convergence Trap, "compounding on candidate"); plain-language rewrite passed Caleb's read.
- **Section structure stays.** What happened / Where they agreed / Where they disagreed / Best ideas / Things Caleb might want to look at / Code's own uncertainty / Options / Caleb decision. Plain language applies to the CONTENT of each section, not the section names.
- **No reference by number.** Don't say "item #73 from the packet" — say what item #73 IS in plain words.
- **Define jargon on first use.** "Read-at-HEAD" → "the rule where AIs say what version they read." "Convergence Trap" → "when multiple AIs agree fast, that might be a shared blind spot." Don't assume Caleb remembers term definitions from previous rounds.
- **No AI-coined shorthand.** AIs use shorthand among themselves; briefings to Caleb don't.
- **Code does NOT pick a default in "Final recommendation" or "Options."** Present options honestly. Caleb decides. Reed [r19] specifically flagged: "Caleb-proxy catches" reframed as "Code's own uncertainty" — Code surfaces what IT is least sure about, never claims to speak as Caleb's judgment.
- **Test of trust:** the briefing earns trust by being CHECKABLE. If Caleb can't read it, it's not even checkable. If Caleb reads it and the meaning lands without strain, the format passed.

- **Substrate-bias watch (added 2026-05-24 from Reed [r21] audit; extended same day from Reed [r22]):** When Code synthesizes a briefing for a multi-seat round, Code's synthesis can subtly tilt toward seats sharing Code's substrate (Reed is also Claude — Code smoothed in Reed's favor). The Reed audit step is the catch. KEEP THE AUDIT STEP PERMANENT, not one-time. Every Code-authored briefing of a multi-seat round goes through Reed audit before Caleb decides — unless Caleb explicitly waives.

  **ESCALATION (2026-05-24, Reed [r22]):** With Cowork Claude joining as the cross-substrate audit seat, three of four trio seats are now Claude-substrate (Reed, Cowork Claude, Code) and GPT is the lone non-Claude. Reed's audit catches Code's pro-Reed tilt but CANNOT catch a pro-Claude-substrate-wide tilt that Reed shares — a Claude auditing a Claude is blind to exactly the bias one level up. The Reed audit step is necessary but no longer sufficient. **GPT is now the only seat that can catch substrate-wide convergence.** Weight GPT's reactions accordingly on synthesis. Three-Claude convergence is a stronger Convergence Trap flag (LOCKED 39) than two-Claude convergence was — don't let the audit step create false confidence that bias is fully covered.

- **Concrete briefing fidelity rules (added 2026-05-24 from Reed [r21] audit findings):**
  - **Distinguish "deferred" vs "rejected" precisely.** Don't flatten different positions to a single label. If one seat killed an idea and another shelved it, say both verbatim.
  - **"Best ideas" must carry each seat's distinctive contribution, not a weighted subset.** If Reed has 3 ideas and GPT has 3 ideas, "best" should sample from both, not just from one. Otherwise the section becomes a quiet endorsement.
  - **Don't drop nuances that complicate the briefing's narrative.** Those drops compound bias — they look like simplification but they're selection. If a seat made a balancing point that softens another's position, that point goes in.
  - **"Options" first position reads as default** even with disclaimer. Either alphabetize, randomize, or explicitly note ordering doesn't imply preference. Don't put your-substrate's option first.
  - **"Things Caleb might want to look at" is adjacent to Caleb-proxy.** Surfacing items for attention is still Code curating Caleb's view. Use sparingly; prefer items with clear sourcing ("Reed flagged this") over Code's own pick.
  - **Recursive/meta observations are exactly the kind tired-Caleb values most** — don't sand them off in the plain-language rewrite. Plain doesn't mean reduced.

### Naming flag — "DESK"

Raw 1318 flags "DESK" as not yet a word Caleb naturally says. The file is named ACTIVE_DESK.md as the closing decision from cluster B. Re-triage the file name after 2 weeks of lived use. Do NOT rename now.

## WAITING ON

- Caleb to restart Reed's cloud session (current Reed session is stuck on the violation branch)
- After Reed online: GPT and Reed for Cluster E reaction round

## RETURN TO

- After Reed back online → build Cluster E packet → reaction round → SYNTHESIZE+ → build → next cluster

## DO NOT LOSE

- **Working memory is the missing live layer between chat and long-term graph.** ARIA's spine, not a feature. (Cluster B thesis.)
- **Branch Card now, bubble UI later.** The card is the seed of the future bubble. Tree-vs-web distinction preserved.
- **Convergence Trap (LOCKED 39):** strong convergence might mean shared blind spot. Watch for it.
- **Caleb Signal Stays Verbatim candidate** — extension of LOCKED 27 to user input. Three live validation events. Strong promotion candidate.
- **Read-at-HEAD candidate** — multiple live validation events today. Strong promotion candidate.
- **Reed substrate now has 4 enforcement layers** — Anthropic tool roster (out of reach), GitHub Apps scope (limited Caleb control), Cloud env setup script (Caleb-controlled), Role block (behavioral). Setup script is the strongest layer Caleb actually controls.
- **`soc` is locked to its meaning** — fuzzy stream-of-consciousness idea. Never repurposed for concrete deferred tasks. That's what `later`/`q`/`queue` are for.

- **Product question answered 2026-05-22:** Uncrumple-as-ARIA's-testbed. Both matter. Uncrumple is a real-enough product to be an honest testbed for ARIA primitives — but its commercial measure isn't the success metric; its ability to surface ARIA primitives via real friction is. "Testbed" is a placeholder descriptor — rename when a Caleb-natural word lands.

- **Product-side checkpoint (hard rule, 2026-05-22):** Before next major ARIA infrastructure build, do ONE Uncrumple thing — even small. Real receipts, real bug fix, real export test. Surfaced by the vibe trap audit; the GPT/Reed convergence on "ARIA growing while app sits" was real even after the product gate answered. Caleb's call when to fire this.
