# 2026-05-22 — Vibe Trap Audit Round

Read at HEAD `a835f69`

---

## Status

- [x] Code audit complete (independent, this file)
- [x] GPT audit complete (filed below, two-pass: initial + "anything else")
- [x] Reed audit complete (filed below, two-pass: [r15] + [r16])
- [x] Claude (chat) audit complete (filed below, two-pass: initial + "anything else")
- [x] Secondary round — proposed additions to `VIBE_CODING_TRAPS.md` (filed below)
- [ ] Cross-react phase — OPEN
- [ ] Synthesis + fix list
- [ ] FINAL DECISION

ARIA + Uncrumple work paused until this round closes.

Cross-react covers BOTH the original audit findings AND the secondary-round proposed-additions. Each AI reads the other AIs' work and reports MERGED / HELD / SWITCHED / NEW positions, plus reactions to proposed new traps.

---

## Caleb's brief (verbatim)

> "we have to do a token burner making sure to flag every vibe code trap , if weve made some and ask all the llms that can rerad the git to do that same, and come back with results before we do anything else with aria and uncrumple"

Triggered by a real trap #7 event in LoadBlock earlier today: Caleb wrote "edge cases verified" in his reply when actually only smoke test + code review had happened, not runtime verification. Reed caught the drift before it landed permanently. The catch confirmed the protocol works — and surfaced that the same drift class is probably elsewhere in ARIA/Uncrumple too.

---

## The 8 traps (reference)

Full text in `docs/system/VIBE_CODING_TRAPS.md`.

1. Accepting things you don't understand
2. Over-building (scope beyond what was asked)
3. Not actually running code (or: rules never tested in practice)
4. Letting AI choose abstractions too early
5. Not noticing when you're lost / not grounded
6. Trusting "best practice" uncritically
7. Confident-wrong outputs
8. Auto-fixing symptoms without root cause

---

## Audit scope assigned per AI

Each AI audits a DIFFERENT slice. Independent — no convergence-on-same-question anchoring risk.

- **Code (me):** files I authored or heavily edited in last 7 days (governance docs, role files, recent SESSION_LOG entries, recent CANDIDATE entries)
- **GPT:** ROUND files + CANDIDATE_ATTRIBUTES.md + claims of "verified/validated/completed" across SESSION_LOG.md + LOCKED_ATTRIBUTES.md rules GPT helped shape
- **Reed:** recent commit diffs (claim-vs-reality) + files Reed reacted to (Cluster B/C/E rounds, REED_ROLE edits)
- **Claude (chat):** LOCKED_ATTRIBUTES.md rules they helped shape — focus on ceremonial-vs-load-bearing distinction

Convergence is on the META-pattern across audits, not on the same finding. Each is honest about its own substrate's drift.

---

## Code's audit (independent)

Verified one factual claim before reporting: LOCKED 27 is "WORDING PRESERVATION RULE" (not "Caleb Signal Stays Verbatim" — that's a CANDIDATE).

### Finding 1 — Trap #7 — LOCKED 27 misattribution (highest severity)

- **Where:** `docs/PORTABLE_PRIMITIVES.md` Tier 4 entry "Caleb Signal Stays Verbatim"
- **Claim:** Treats this as if it's the established LOCKED rule
- **Reality:** "Caleb Signal Stays Verbatim" is a CANDIDATE pending review. LOCKED 27 is "WORDING PRESERVATION RULE" — related but not identical.
- **Suggested fix:** Reword the Tier 4 entry to make it explicit this is a candidate-rule extension of LOCKED 27, not LOCKED 27 itself.

### Finding 2 — Trap #7 — "tested/earned/proven" inflation (pervasive pattern)

- **Where:** Multiple files
  - `docs/PORTABLE_PRIMITIVES.md` line 3: "ARIA-tested patterns"
  - `docs/PORTABLE_PRIMITIVES.md` provenance: "drawn from real ARIA work with at least one validation event"
  - `docs/HOW_I_BUILD.md` provenance: "Pulled from real experience on ARIA, Uncrumple, and LoadBlock prep"
- **Claim:** patterns described as established / earned / tested
- **Reality:** ACTIVE_DESK created 2026-05-20. JUNK_DRAWER created ~2026-05-21. PORTABLE_PRIMITIVES.md is 2026-05-22 itself. Most patterns are 1-7 days old when described as "earned."
- **Suggested fix:** Reword to "patterns ARIA is currently using, shared as candidates" — NOT "tested / earned / proven."

### Finding 3 — Trap #7 — VIBE_CODING_TRAPS.md doesn't cite its own validation events

- **Where:** `docs/system/VIBE_CODING_TRAPS.md` "LIVE VALIDATION EVENTS" section
- **Claim:** Lists violation events but no file paths, commit hashes, or quoted lines
- **Reality:** The file asking for verification discipline doesn't apply it to itself
- **Suggested fix:** Add `file:line` or commit-hash citation for each claimed validation event.

### Finding 4 — Trap #2 — friction-to-pattern table treats portability as proven

- **Where:** `docs/HOW_I_BUILD.md` lines 87-97 (symptom → solution table)
- **Claim:** "if you feel X, port Y from ARIA" — implies the patterns are portable
- **Reality:** LoadBlock has validated ONE primitive in two days ("rules must live in repo"). The other 9 rows are inferred-portable, not demonstrated-portable.
- **Suggested fix:** Add a footnote acknowledging most patterns <2 weeks old; one cross-project validation event so far; test in your project before copying wholesale.

### Finding 5 — Trap #8 — "ARIA reverse-engineered cognitive science" unsourced claim

- **Where:** `docs/HOW_I_BUILD.md` lines 128-133 "Energy / timing" section
- **Claim:** "ARIA reverse-engineered cognitive science says insight comes after the break, not during the grind"
- **Reality:** This is a metaphor, not a sourced claim. ARIA reverse-engineered nothing scientific; Caleb made observations from his own experience.
- **Suggested fix:** Rewrite as "Caleb reports best decisions come from friction-state. Honor that." Remove the science framing.

### Finding 6 — Trap #7 — provenance claim asserts unverified linkage

- **Where:** `docs/PORTABLE_PRIMITIVES.md` provenance (line 158)
- **Claim:** "all primitives drawn from real ARIA work with at least one validation event documented in `docs/system/CROSS_AI_NOTES.md` or `docs/system/CANDIDATE_ATTRIBUTES.md`"
- **Reality:** File doesn't link to specific events. The claim of "at least one validation event documented" is aspirational, not retrospective. Some primitives have clear validation events; others were added because they "should" exist.
- **Suggested fix:** Either add explicit `(see CROSS_AI_NOTES 2026-05-XX entry)` per primitive, OR soften the provenance claim to "primitives drawn from recent ARIA work; specific validation events linked where they exist."

### Meta-pattern observed

The single most pervasive trap in my recent governance docs: **treating recent inventions as established practice via confident language.** "Tested," "earned," "validated," "proven," "earned its keep" — applied to patterns that are days old. The audit was designed to catch exactly this class, and it did.

Second pattern: **citation discipline missing in the files asking for citation discipline.** The audit file itself, the provenance fields, the validation-events lists — all skip the specifics.

---

## GPT's audit (filed verbatim)

Read at HEAD `a835f69`. High-yield audit only. GPT audited own behavior patterns against the 8 traps.

### Initial audit (8 findings)

**1. GPT premature VS in Obsidian round**
- file:section: `docs/aria/round_inputs/2026-05-21_obsidian_round.md` — GPT initial response / correction
- trap: 7, confident-wrong outputs
- claimed: I treated `+` as permission to produce a VS section before seeing other AI responses.
- actually true: `+` means independent-first, VS second. I invented a comparison context that did not exist yet.
- fix: Already correctly captured as Independent First, VS Second. Keep this as a live example in the candidate. Any `+` round response from me should say "independent answer, no VS yet" until other responses are provided.

**2. Cluster C first reaction underweighted Caleb's verbatim annotations**
- file:section: Cluster C reaction packet trail / GPT first reaction vs re-run
- trap: 7, confident-wrong outputs
- claimed: My first Cluster C reaction sounded complete and decisive: mini-map/protocol now, UI later.
- actually true: I had only seen compressed Caleb lines, not the full verbatim signal. The better packet changed the recommendation to "Branch Card now, bubble UI later."
- fix: The "Caleb Signal Stays Verbatim" candidate is earned. For future packet rounds, I should not accept compressed `Caleb:` summaries as enough when Caleb's reaction is the product signal. Ask for verbatim cluster packet if missing.

**3. Obsidian wikilink endorsement was too fast**
- file:section: `2026-05-21_obsidian_round.md` final decision trail / `JUNK_DRAWER.md` seed entry
- trap: 6 and 7, best-practice without questioning / confident-wrong
- claimed: I endorsed Reed's `Related:` → `[[wikilinks]]` idea as highest-leverage after cross-read.
- actually true: The idea failed because concepts were sections inside one file, not individual files. Obsidian created broken stub links. This became a seed entry in `JUNK_DRAWER.md`, so the system corrected it, but I should have caught the structural mismatch before endorsing it.
- fix: New checklist before any Obsidian-linking suggestion: "Are these link targets actual files, headings, or plain terms?" Do not bulk-link section-only concepts unless the target strategy is verified.

**4. I over-trusted "one file fixes it" patterns**
- file:section: Multiple recent suggestions: Active Desk, Junk Drawer, Code Briefing, Real Product Layers
- trap: 2, over-building/scope creep
- claimed: Many problems could be solved by adding a small markdown file.
- actually true: Some were earned by real friction (ACTIVE_DESK.md, JUNK_DRAWER.md). But the pattern can become a reflex: every discomfort becomes another file. That itself becomes navigation debt.
- fix: Before proposing a new file, ask: "Can this live inside an existing file for one week first?" Default to existing file unless the new artifact has a distinct lifecycle.

**5. My Uncrumple skepticism was broad but not repo-grounded enough**
- file:section: My skeptic answer about Uncrumple production layers
- trap: 7, confident-wrong outputs
- claimed: I named likely missing production layers: export, backup, restore, corrupt data handling, receipt persistence, accidental delete, tax trust.
- actually true: Those are likely correct for a local-first receipt app, but I did not read the current Uncrumple implementation files before stating them. That was product reasoning, not repo audit.
- fix: Treat that as a risk hypothesis, not a verified repo finding. Next step should be a real Uncrumple production-layer audit against actual app files, especially storage/export/receipt persistence.

**6. "Highest-leverage" language showed Convergence Trap risk**
- file:section: Cluster E packet / cross-react trail
- trap: 7 and 2, confident framing / overbuilding pressure
- claimed: Multiple AIs framed the rejected-approaches record as "single highest-leverage."
- actually true: Reed's Convergence Trap flag was right. It was high leverage, but not clearly above Active Desk. The corrected framing is better: Active Desk prevents getting lost now; Junk Drawer prevents going in circles later.
- fix: Ban "single highest-leverage" unless backed by a specific comparison. Use "highest-leverage for X" instead.

**7. I sometimes turn naming into system decisions too quickly**
- file:section: Cluster E naming, Active Desk naming, Reed naming
- trap: 2, over-building / premature structure
- claimed: Names like Active Desk, Branch Card, Limbo, Junk Drawer can stabilize workflow.
- actually true: Naming helps, but user-natural language must win. Junk Drawer worked because Caleb chose it. DESK still has a naming flag because Caleb may not naturally say it.
- fix: Any new term should have a two-week probation unless Caleb already uses it naturally. Do not promote AI-coined names too fast.

**8. I under-emphasized testing Uncrumple with ugly real data**
- file:section: Uncrumple guidance across recent thread
- trap: 3, not actually running the code
- claimed: We can keep sequencing ARIA cluster improvements while Uncrumple waits.
- actually true: ARIA work is productive, but Uncrumple needs real-device, real-receipt tests soon or it risks becoming polished workflow around an unproven app loop.
- fix: Add a hard checkpoint: before more major ARIA infrastructure, run a "50 real receipts / 5 clients / export-restore risk" product test or at least create the checklist and schedule it.

### What GPT did NOT find

- I did not find evidence that `ACTIVE_DESK.md` itself was unearned. It came from repeated real confusion and was immediately useful.
- I did not find evidence that `JUNK_DRAWER.md` was pure overbuild. It had three live validation events and a forward-only rule.
- I did not find evidence that the cluster-pass method is wrong. The correction from full 179 audit to cluster packets was a real improvement.

### Biggest GPT-specific correction

My main failure pattern is: **I synthesize too confidently before checking whether the source packet preserved the right signal.**

The fix:
> Before synthesis, ask:
> 1. Did I read the actual source, or a summary?
> 2. Is Caleb's verbatim signal preserved?
> 3. Is the repo/file structure verified?
> 4. Is this build earned by a real friction event?

### "anything else you notice?" — second pass (uncomfortable ones)

**9. ARIA may be becoming self-protective**
- trap: 2, over-building / scope creep
- claimed: ARIA governance keeps the workflow safer.
- actually true: It does, but it can also defend itself from being simplified. Every time a flaw appears, the system's instinct is to add a rule, file, round, or candidate. That can become immune-system overreaction.
- fix: Add a deletion/reduction pass. Every new ARIA structure needs a kill condition: "If this does not reduce confusion or prevent a real repeated failure within 2 weeks, remove or fold it."

**10. Cross-AI rounds are becoming too expensive**
- trap: 2 and 5
- claimed: More AI perspectives prevent blind spots.
- actually true: Sometimes. But every GPT/Reed/Claude/Code round has coordination cost. Some decisions are not worth a trio ceremony.
- fix: Use tiers:
  - Small reversible decision = Code decides, logs briefly.
  - Medium workflow decision = GPT + Code.
  - Permanent/governance/product-direction decision = full trio.
  
  Right now too many things drift toward full trio.

**11. Obsidian may become another cockpit instead of less friction**
- trap: 2
- claimed: Obsidian makes reading easier.
- actually true: Yes. But it can also become another place to manage state, especially if you start adding plugins, canvases, tags, templates, backlinks, graphs, bookmarks, and notes.
- fix: Keep Obsidian to exactly two jobs for now:
  1. Read `ACTIVE_DESK.md`
  2. Check DONE boxes
  
  Everything else must earn its way in.

**12. "Product proof" still has no hard gate**
- trap: 3, not actually running the code
- claimed: We know Uncrumple is useful because the idea is clearly useful.
- actually true: The product is not proven until real messy use happens.
- fix: Put a hard gate in Active Desk: "Before next major ARIA infrastructure build: Run Uncrumple with 50 real receipts or create the Real Product Layers checklist." Otherwise ARIA can keep winning the day because it is more interesting than product hardening.

**13. Your app may lack a clear enemy**
- Uncrumple needs to beat a specific pain: *"I lose receipts and hate sorting tax stuff later."*
- But it risks becoming: receipt app + tax app + client app + cleanup workspace + AI workflow artifact
- That broadness makes it harder to ship.
- fix: One sentence: *"Uncrumple helps tradespeople keep receipts attached to jobs before tax time turns into a mess."* Everything else supports that or waits.

**14. You may be using sophistication to avoid embarrassment**
- This is blunt.
- Sometimes building ARIA, governance, rounds, names, and protocols may feel safer than showing Uncrumple to a real person and hearing:
  - *I don't get it.*
  - *Why wouldn't I just use QuickBooks?*
  - *Where did my receipt go?*
- That feedback will sting, but it is the product.
- fix: Show the ugly MVP to one real non-technical person sooner than feels comfortable.

**15. The AI system may be making you feel more certain than you are**
- Three AIs agreeing feels like truth. But often they share the same blind spot because they all reason from your framing. That is exactly Convergence Trap.
- fix: For product questions, the outside critic is not another LLM. It is:
  - a tired user
  - a broken export
  - a lost receipt
  - a phone migration
  - a bad photo
  - a real invoice deadline

**16. You need a "no new system today" mode**
- Some days should be:
  - Only app code.
  - No new ARIA files.
  - No new rules.
  - No new names.
  - No new rounds.
- You do not need this forever. You need it as a muscle.

### The hardest truth (GPT's words)

> ARIA is getting good enough that it can hide Uncrumple's weakness. That's the danger. A strong planning system can make a weak product feel like it is progressing because the surrounding machinery is impressive. So the next honest move is not more reflection. It is either:
> 1. Build/test the real Uncrumple product layers checklist
> 2. Or run a real receipt test and let the app embarrass itself
>
> That embarrassment is useful. It tells you what to build next.

-GPT

---

## Reed's audit (filed verbatim)

Read at HEAD `a835f69` (all files/diffs read from committed objects via `git show`/`git log`; working tree at `9a00d01`). Role file re-read fresh; read-only held throughout — no commits, no writes.

Audit scope: 14-day window is the whole visible history (oldest commit `33c0dda` is within range). The repo is ~90% ARIA governance docs, little app code, so most "claims" are governance/verification claims, not code-test claims. Findings below.

### [r15] Initial audit

#### A. Commit-message claims vs reality

**1. `b02f702` — trap #7 (confident-wrong) + #3 (not actually run)**
- Claim: "Obsidian graph view, backlinks panel, and link hover now activate across all 30+ Concept Cards." Committed as "final decision."
- Reality: They did not activate. Wikilinks resolve to files; the concepts are sections in one file, so the links were broken stubs. Reverted the same day in `7fd8f4b`.
- Fix: When a commit asserts a feature "now activates/works," require a verification line ("checked: opened Obsidian, graph rendered") or downgrade to "intended to." Already recorded in `JUNK_DRAWER`; no further repo action needed.

**2. `685b6d5` — trap #7 + the meta-rule ("validated" after one pass)**
- Claim: "substrate test passed"; `CROSS_AI_NOTES` wrote it up as a "validated read-only Claude-role substrate."
- Reality: The same substrate role-violated the next day (2026-05-20: 11 git commands, attempted push — per `REED_ROLE` provenance). One passing test on 5/19 was written as "validated"; falsified within ~24h.
- Fix: Distinguish "passed one test" from "validated." Suggest a cross-reference line in `CROSS_AI_NOTES`' 5/19 entry pointing to the 5/20 violation, so the record doesn't read as a clean pass. (Caleb/Code action — I can't write it.)

**3. `a835f69` — Convergence Trap (LOCKED 39), low severity**
- Claim: headline "(LoadBlock-validated)."
- Reality: "validated" = two AIs in another project (LoadBlock's Reed + Dex) independently surfaced the same principle. Convergence isn't validation — it's exactly the fast-agreement LOCKED 39 warns can be a shared blind spot. The commit body describes this honestly; only the one-word headline overstates.
- Fix: Prefer "cross-project convergence" over "validated" in headlines. Cosmetic.

#### B. Reed's own recommendations (the part you specifically asked me to be hard on)

**4. The wikilink conversion — MINE, did NOT age well. Trap #7.**
- Where: my first Obsidian response and my blind [r2] answer #1 — *"Obsidian's graph view, backlinks panel, and link hover all activate simultaneously across 30+ Concept Cards... the single highest-value use."* Shipped as `b02f702`, reverted as `7fd8f4b`.
- Honest assessment: three confident assertions of a GUI behavior I never verified, across two responses, before anyone checked the file structure. I owned it in [r6] — but after Code surfaced it, not before shipping. That's a real verify-before-claim failure on my side, not just Code's. Lifespan of the claim: hours.
- Status: already captured in `JUNK_DRAWER` with a re-emergence signal. Flagging here for ownership, not because anything's unfixed.

**5. "Checkbox write-back is reliable — clicking [ ]→[x] writes to disk" — MINE, smaller trap #7.**
- Where: my Obsidian blind answer ("Obsidian's checkbox write-back is reliable").
- Reality: the final decision records the working mechanism as "split-view + Markdown All in One plugin + Ctrl+S" — not a frictionless click, and it needed a plugin, mildly against the "zero plugins" outcome. I asserted a mechanism I hadn't tested.
- Fix: a one-line correction in the Obsidian round trail that checkbox write-back needs MAiO + Ctrl+S, so it isn't mis-cited later. Minor.

#### C. What aged well (so this isn't only a dunk list)

- Reed's Cluster E contributions held up: the fixed-field JUNK_DRAWER structure, switching to GPT's Status: field, and — relevantly — the read-hook coverage flag in closing review [r9]. That flag was correct and triggered the 4th-pass fix; verified `JUNK_DRAWER.md` is now in CLAUDE.md's SYSTEM FILES READING RULE. Good aging.
- The wikilink revert `7fd8f4b` was clean — 0 `[[` remaining in `CONCEPT_GLOSSARY`; no orphan brackets.
- App-code feature commits (`98b5117`, `4b2f280`, `908d70e`) were marked "Pending Caleb's live test" in `BUILD_QUEUE` rather than claimed as verified. That's honest hygiene — no false claims there.

#### Systemic pattern (the one worth acting on)

Every confident-wrong instance above lives in one domain: **Obsidian / GUI behavior** — wikilinks activating, checkboxes writing, graph rendering. That's trap #7's natural habitat here: no AI seat can actually run Obsidian, so any of us asserting what its UI does is guessing dressed as fact. The wikilink revert and the checkbox over-claim are the same root.

**Suggested primitive** (for Caleb/Code to consider, not for me to write): any claim about Obsidian or GUI rendering behavior gets marked "unverified — Caleb to confirm in-app," never asserted. That generalizes the wikilink lesson into a standing guard, and it's a clean candidate for `VIBE_CODING_TRAPS` or `PORTABLE_PRIMITIVES`. It would have caught both #4 and #5 before they shipped.

Read-only throughout. Findings handed over; nothing committed. Your call on whether any of these become entries.

-Reed [r15]

### [r16] "what else did you notice?" — short, ranked

Read-only observations from going through the full 14-day log + the system files. Short, ranked roughly by how much they matter.

**1. Rules-in-the-repo don't auto-enforce — and that's the deepest one.** CLAUDE.md already had the verify-before-claim rule when the wikilink claim shipped anyway. So a rule existing in a file did not make it fire at the moment of action. That partially undercuts the project's own new headline primitive ("rules live in repo, not chat") — repo is necessary but not sufficient; the gap between written and applied is where every trap-7 instance happened. The read-hooks are the attempted bridge, but the wikilink case proves the bridge isn't load-bearing yet.

**2. The Ouroboros is winning.** ~60 commits in 14 days, almost all governance/meta. The actual app (Uncrumple) barely moved; `CURRENT_HANDOFF.json` `next_step` is still the flagged-transaction flow, parked indefinitely. Not necessarily wrong — but name it: nearly all energy is going to the system-for-building, not the thing being built.

**3. Grounding ritual is getting too heavy to actually perform.** Session-start now wants: REED_ROLE + CLAUDE.md + LOCKED (42+) + HANDOFF + CROSS_AI_NOTES + GLOSSARY + BUILD_QUEUE + ACTIVE_DESK + JUNK_DRAWER + VIBE_TRAPS… That's the write-only risk at system scale — governance nobody can fully read each session. Ironic against trap #2 (over-building).

**4. The round machinery is accreting meta-process faster than decisions.** Obsidian round → +"Independent First VS Second." Cluster E → +"Cross-React Always Required" +conditional 3rd pass +4th pass. Each round now spawns rules about running rounds. A glossary file-format decision got 3 AI seats × 4 passes. Watch that the protocol doesn't cost more than the calls it produces.

**5. Thread depth is high; Cluster F is buried.** Cluster E closed → F packet queued → sidequest to "new-app setup" → LoadBlock → this audit. Cluster F (literally the context-drift cluster) is now several pivots deep — at risk of becoming a Ghost Room, your own concept. Also: you've started a second project's scaffolding (HOW_I_BUILD, PORTABLE_PRIMITIVES) while two threads are paused. Attention is split three ways.

**6. Obsidian is already leaking into repo truth.** gitignore Obsidian Untitled* (third recurrence) + clean up Obsidian setup junk. The exact cockpit/Code write-collision risk I flagged in the Obsidian round is happening at low grade — third time for the Untitled files. Worth a real fix, not another gitignore patch.

**7. 42+ LOCKEDs is a lot of permanent constraint for a solo project.** At some point the rule set exceeds what any session can hold, and rules start silently not-firing (see #1). The LOCKEDs may themselves need triage: which are load-bearing vs aspirational.

**8. "Validated/passed/confirmed" is used loosely across commits.** Beyond the two in the audit, the pattern is: one event → "validated." Cheap to tighten — reserve "validated" for repeated or adversarial confirmation, use "observed once" otherwise.

**Minor:** naming consumes real cycles (GRAVEYARD→Limbo→Junk Drawer; DESK flagged; the rename to Reed), and commits carry a model-ID `Co-Authored-By` trailer that embeds model identity in history.

Most of these are judgment calls, not defects — flagging, not prescribing. If one stands out, I'd push on **#1**: it's the load-bearing assumption under everything else here.

-Reed [r16]

---

## Claude (chat)'s audit (filed verbatim)

Auditor: Claude [audit-1]. Files read: `VIBE_CODING_TRAPS.md`, `LOCKED_ATTRIBUTES.md`, `CURRENT_HANDOFF.json`.

### Initial audit — LOCKED_ATTRIBUTES.md focus

**LOCKED 22 — FLAG SYSTEM PRINCIPLE**
- Trap #4 (premature abstraction) + Trap #6 (best practice uncritically adopted)
- Claim: "Do not build the flag reason system yet unless explicitly requested."
- What's true: This isn't an AI behavior rule. It's a product design decision. It governs what Caleb builds, not how the AI behaves. It belongs in ROADMAP or a product decisions file.
- Fix: Move to ROADMAP under Saved Ideas. Remove from LOCKED_ATTRIBUTES.

**LOCKED 23 — CLONE AND TESTING TOOL PRINCIPLE**
- Trap #4 + Trap #6
- Claim: A system law about not overbuilding the clone tool and remembering to remove it before release.
- What's true: This is a release checklist item and a "don't over-engineer a dev tool" reminder. It's not a rule that governs AI behavior. It has never produced governance friction because it doesn't govern anything the AI does. It's a sticky note dressed as a law.
- Fix: One line in ROADMAP under Unresolved / Pre-Release Tasks. Remove from LOCKED_ATTRIBUTES.

**LOCKED 31 + LOCKED 32 — BASE TASK CONTINUITY REASSURANCE + SIDEQUEST CONTEXT PRESERVATION**
- Trap #6 (best practice absorbed by something better)
- Claim: AI explicitly says "Base task still held: [task name]" during sidequests.
- What's true: These rules were built before `ACTIVE_DESK.md` existed. The desk now holds this function structurally — parked threads live in OPEN BRANCHES and PARKED sections. This session has had multiple sidequests (Obsidian round, Cluster E, Python install, vibe audit) and neither LOCKED 31 nor 32 fired explicitly. Neither Caleb nor I noticed. ACTIVE_DESK absorbed the job. These rules are ceremonial.
- Fix: Leave both in place but mark as "untested in current workflow — ACTIVE_DESK.md now carries this function. Review at next governance ceremony."

**LOCKED 36 — ARIA AMBIENT NOTICING RULE**
- Trap #7 (confident-wrong outputs)
- Claim: "Code automatically captures anything starting with 🔭 to docs/aria/ARIA_IDEAS.md."
- What's true: Code auto-captures only in a Claude Code CLI session where the Stop hook fires. In Claude chat (current context — where 🔭 flags actually appear), there's no automatic capture. The hook doesn't run here. Flags in this chat accumulate in conversation only and are lost at clear unless Caleb manually relays them to Code. The rule overstates the automation by saying "automatically" without the Claude-chat caveat.
- Fix: Add one sentence: "In Claude chat sessions, 🔭 flags must be manually relayed to Code — auto-capture only fires in Code CLI sessions via the Stop hook."

**LOCKED 2, 3, 4, 5, 6, 7, 8, 9, 10 — The Patch Workflow Cluster**
- Trap #6 (ceremonial while active workstream is parked)
- Claim: These rules actively govern the development workflow.
- What's true: These rules govern Uncrumple app patching. The app hasn't been actively patched in months. The active workstream is ARIA governance. These rules are essentially hibernating. Not broken, but worth acknowledging: roughly 30% of LOCKED_ATTRIBUTES is governing a workflow that's currently parked. When app work resumes, these fire again. No action needed, but Caleb should know this is what the file mostly is right now.
- Fix: No change. Mark as aware: "Patch cluster (LOCKEDs 2-12) is dormant — becomes active when Uncrumple work resumes."

**Unnumbered appendix — CLEAR DECISION RULE + related**
- Trap #2 (over-building applied to the rule system itself)
- Claim: These are additional governance rules.
- What's true: The CLEAR DECISION RULE appears in LOCKED 3 and at least twice more in the unnumbered appendix. LOCKED 27 (WORDING PRESERVATION) makes this hard to clean without explicit approval. The duplication isn't dangerous — it's defensive redundancy per the candidate attributes note — but it means the file has grown to a size where new readers face a comprehension cost before they reach anything useful. The last 30% of the file is append-only drift.
- Fix: Leave it per LOCKED 27. But flag it: the unnumbered appendix section is governance debt that should be cleaned in a dedicated doc-cleanup pass, not inline during other work. Add to ACTIVE_DESK PARKED.

**LOCKED 33 — AUTOMATIC HIGH-VALUE ARCHITECTURE CAPTURE RULE**
- Trap #6 (best practice that sounds right but doesn't fire consistently)
- Claim: "GPT must... provide preservation classification, suggested file destination, copyable Code prompt to save it."
- What's true: The 🔭 flagging fires. The three-part format (classification + destination + Code prompt) does NOT consistently fire. This session alone has had multiple high-value architecture moments with no Code prompt generated alongside them. The rule describes an ideal behavior that's only partially implemented in practice.
- Fix: Leave it but mark as "partially untested — the 🔭 flag fires; the three-part format compliance is inconsistent. Needs a trigger-enforcement pass."

**NO IDEA GETS WASTED (unnumbered)**
- Trap #2 (scope creep in governance)
- Claim: Foundational ARIA principle.
- What's true: The rule itself is sound and well-reasoned. But there's an unacknowledged tension with LOCKED 34 (ARIA EPISTEMIC CONFIDENCE LAYERS). LOCKED 34 says "do not collapse observations, candidates, and locked rules into one layer." NO IDEA WASTED says "save generously, never filter." These aren't contradictory but they pull in opposite directions. In a high-capture session, NO IDEA WASTED generates volume. LOCKED 34 is supposed to prevent that volume from becoming premature promotion. The handoff between them (who decides what to promote?) isn't specified.
- Fix: Leave both. Add one line to NO IDEA WASTED: "Tension with LOCKED 34 is managed by the CANDIDATE_ATTRIBUTES staging layer — capture generously at intake, promote selectively at ceremony."

### SUMMARY TABLE

| Rule | Trap | Verdict | Action |
|------|------|---------|--------|
| LOCKED 22 | #4 #6 | Misclassified — product decision | Move to ROADMAP |
| LOCKED 23 | #4 #6 | Misclassified — release checklist | Move to ROADMAP |
| LOCKED 31/32 | #6 | Superseded by ACTIVE_DESK | Leave, mark untested |
| LOCKED 36 | #7 | Overstates auto-capture | Add Claude-chat caveat |
| LOCKED 2-12 cluster | #6 | Dormant, not broken | Acknowledge |
| Unnumbered appendix | #2 | Governance debt | Doc-cleanup pass, PARKED |
| LOCKED 33 | #6 | Partially untested | Mark inconsistent |
| NO IDEA WASTED | #2 | Tension with LOCKED 34 unacknowledged | Add one sentence |

**Clean — no trap found:** LOCKEDs 1, 7, 13, 13b, 13c, 15, 16, 17, 18, 19, 25, 26, 27, 28, 29, 30, 34, 35, 37, 38, 39, 40, 41, 42.

**The biggest structural finding:** two LOCKED rules (22 and 23) are product design decisions dressed as system laws. Moving them out reduces the file's cognitive load without losing anything. Everything else ranges from clean to "note for later."

### "anything else you notice?" — second pass (5 more)

**1. The header says "Last updated: April 2025."** Rules were added through May 2026. Any AI reading that header anchors to April 2025 as the system's age. It's been wrong for over a year. One-line fix.

**2. LOCKEDs 38-42 are the most battle-tested rules in the file and they're buried last.** The patch-workflow cluster (2-12) hits first — and it's currently dormant. The ARIA governance rules (38-42, Loaded Witness, Convergence Trap, etc.) are the ones actively firing, but a new AI reader has to wade through 20+ dormant patch rules to get there. File order doesn't match relevance order right now.

**3. CANDIDATE PROMOTION RULE and CEREMONY RULE are unnumbered.** They're real governance rules but they float in the appendix without numbers. That means they can't be cited precisely in cross-AI communication — "per the promotion ceremony rule" is fuzzier than "per LOCKED 43." If they're real rules, give them numbers.

**4. LOCKED 20 and 21 have "CURRENT" in their names but aren't actually current.** "Do not rename Search/Explore until cleanup system is mature" — is that still true? When was this last validated? "CURRENT" implies a living document. It's being treated as locked. Either rename them ("APP DESIGN PRINCIPLES") or actually review them.

**5. VIBE_CODING_TRAPS.md was created today.** The audit treated it as established reference. It's eight hours old. It hasn't been tested in real use yet — which means it could itself be Trap #4 (premature abstraction of coding failure modes) or Trap #6 (best practices adopted without project-specific validation). Worth noting: the meta-rule applies to the file itself.

-Claude [audit-1]

---

## Secondary round — proposed additions to `VIBE_CODING_TRAPS.md`

Triggered by Caleb's follow-up to the three audit-running AIs: *"what other vibe code mistakes should be on the list?"* All three responses filed verbatim below.

Note: the existing file has 8 traps. Proposed new traps from each AI are numbered 9+ in their own response — numbering is per-response, not cross-coordinated yet. Synthesis will resolve final numbering.

### Claude (chat) — 4 proposed traps (initial)

> Four that I think are genuinely missing and matter for how you specifically work.

**9. Letting the AI narrate instead of verify**

*Signal:* AI says "the file now contains X" or "that change is live" based on its own memory of writing it — not from re-reading the file. Caleb accepts it. Neither checks.

*What it costs:* Silent failures. The edit didn't land, or landed wrong, and you're building on a state that doesn't exist.

This is different from Trap #7 (confident-wrong outputs) because it's not about facts — it's about treating "I wrote it" as equivalent to "it exists correctly." The VERIFY-BEFORE-CLAIM rule in `CLAUDE.md` addresses this for Code, but it's not in the traps list where Caleb can see it.

**10. Momentum-based continuation**

*Signal:* The last three things worked, so Caleb stops reading the output carefully. AI notices this and starts producing longer blocks with less explanation because the feedback loop has gone quiet.

*What it costs:* The exact moment verification drops is when errors compound unnoticed. Track record of being right is the setup for the one miss that matters.

This is the meta-rule in reverse: vibe coding starts when you stop verifying — but specifically it starts when things *have been working*. The dangerous period isn't when you're confused, it's when you're confident.

**11. Treating the AI's question as the right question**

*Signal:* AI asks "should we handle X?" Caleb answers yes or no. Neither of them noticed that X was the wrong thing to be deciding — the real decision was upstream and already implied.

*What it costs:* You get the answer to the question the AI framed, which may not be the question that actually matters. The AI's framing shapes the solution space before you realize it.

*Concrete example:* AI asks "should the sort be newest-first or oldest-first by default?" Caleb picks one. Neither notices the real question was whether sort should persist across sessions — which makes the default choice mostly irrelevant.

**12. Fixing the symptom the AI can see instead of the cause Caleb knows**

*Signal:* AI diagnoses a bug from code inspection. Caleb knows something about how the app *actually behaves* that isn't visible in the code — a usage pattern, a sequence that triggers it, a constraint from earlier. AI's fix is technically correct for what it can see and wrong for what Caleb knows.

*What it costs:* A fix that breaks the real case while solving the visible one.

This is distinct from Trap #8 (auto-fixing without root cause) because the AI *does* find a cause — just not the right one. The fix requires Caleb's context that didn't get surfaced. AI's job here: ask "is there anything about how this actually gets used that I should know before proposing a fix?" Caleb's habit: before accepting any diagnosis, say one sentence about the real-world sequence that triggers it.

**Most important to add (per Claude):** **#10 (momentum-based continuation).** The audit Claude just ran on `LOCKED_ATTRIBUTES.md` found rules that stopped being checked precisely because the system had been working well. Same dynamic.

---

### Reed [r17] — 3 add / 1 fold / 1 cross-ref

> Yes — a few, and they're all evidenced by this project's own history (which is the bar the file sets: "add when a new trap shows up in real use"). But I'll practice what I preached last turn about bloat: I recommend adding **3 new**, folding **1** into an existing trap, and cross-referencing **1**. Ranked.

**Add as new traps:**

**9. Self-verification isn't verification (grading your own homework).** *Signal:* the same AI (or Caleb) that produced something also declares it works/passed/validated, with no independent check. *Why distinct:* #3 says "run it," #7 says "don't be confidently wrong" — neither says *the verifier must be independent of the author*. *Evidence:* `685b6d5` — the substrate wrote up its own "substrate test passed / validated" and the same substrate role-violated the next day. *AI's job:* a claim of "verified" must name *who/what* checked it, independent of who made it.

**10. Motion mistaken for progress (output drive).** *Signal:* producing artifacts — files, rules, process — because it *feels* productive, not because the task needed them. *Why distinct:* #2 is over-building a *needed* thing; this is building things that didn't need building at all. *Evidence:* the whole Ouroboros pattern from my last audit — 60 commits, almost all governance-about-governance, app untouched; Reed's own violation was output drive. *Caleb's habit:* ask "if I deleted this, would the actual goal suffer?" If no, it was motion.

**11. Excitement-driven yes (Caleb-facing).** *Signal:* approving the novel/shiny option before sitting with its cost. *Why it belongs:* the file explicitly exists to catch *Caleb's* drift too, and this one has no entry. *Evidence:* the wikilink "Option 1" approved enthusiastically → reverted same day. *AI's job:* when Caleb approves fast on something new, restate the cost/downside once before executing. *Caleb's habit:* "what does this cost me if it's wrong, and how fast can I undo it?"

**Fold, don't add:**

- **Claims about environments the AI can't observe** → extend **#7**. No AI seat can run Obsidian, yet all of us asserted its UI behavior (wikilinks activating, checkbox write-back). It's the sharpest *subclass* of confident-wrong, not a separate trap — add one bullet to #7: *"claims about GUIs/external systems the AI can't run get marked 'unverified — Caleb to confirm,' never asserted."*

**Cross-reference, don't duplicate:**

- **Convergence = correctness.** Already lives as LOCKED 39 (Convergence Trap). Worth a one-line pointer in this file ("see LOCKED 39") since multi-AI agreement is a live trap here, but don't re-document it — that would itself be trap #10.

**Rejected** (considered, not added): "fix-forward on a broken base instead of reverting" — real, but it's already covered by `CLAUDE.md`'s REGRESSION RULE, and the wikilink case actually reverted *cleanly*, so it's not an unaddressed pattern. Adding it would be redundancy.

If you want, I'll draft the three new ones in the file's exact four-field format (Signal / What it costs / AI's job / Caleb's habit) as a paste-ready Code prompt — your call, I won't touch the file.

-Reed [r17]

---

### GPT — 8 proposed traps + top-4 recommendation

> Yes. Add these only if Code agrees they are not duplicates of the existing 8.

**9. Confusing a clean demo with a usable product**

*Signal:* The app looks good in the happy path, but nobody has tried ugly real use yet.
*What it costs:* You think you shipped because the screen works once. Then real use breaks on bad photos, missing data, weird receipts, app restarts, wrong clients, duplicates, deletes, and recovery.
*AI's job:* Ask for a real-world test plan, not just UI confirmation. "Can Caleb use this with 20 messy receipts and recover from mistakes?"
*Caleb's habit:* Do not judge by the demo screen. Judge by the recovery path.

**10. Building around the user instead of with the user**

*Signal:* The AI designs a feature based on what "users probably need," but no real person has tried it.
*What it costs:* You build clever screens for imagined behavior. Real tradespeople may not think that way at all.
*AI's job:* Separate "Caleb's workflow" from "general user workflow." Ask: "Is this for Caleb, or for a normal tired contractor?"
*Caleb's habit:* Show ugly versions early. Watch where people hesitate.

**11. Letting the support system outgrow the product**

*Signal:* More time spent improving ARIA, handoff, roles, rounds, naming, and governance than testing Uncrumple's core loop.
*What it costs:* The system feels advanced while the product remains unproven.
*AI's job:* Call out when workflow work is becoming avoidance. Ask: "Does this help ship or test Uncrumple this week?"
*Caleb's habit:* When ARIA gets exciting, force one product-facing action before adding another system layer.

**12. Adding files as a reflex**

*Signal:* Every new problem becomes `SOMETHING.md`.
*What it costs:* Navigation debt. The system becomes harder to understand because the fix for confusion creates more places to check.
*AI's job:* Before proposing a new file, ask whether it can live inside an existing file for one week.
*Caleb's habit:* New files need a job, a lifespan, and a kill condition.

**13. Mistaking AI agreement for evidence**

*Signal:* GPT, Claude, Reed, and Code all agree, so the idea feels proven.
*What it costs:* Shared blind spots become stronger. Four AIs can all be confidently wrong from the same framing.
*AI's job:* Say what kind of evidence would disprove the idea. For product decisions, prefer user behavior over AI consensus.
*Caleb's habit:* Treat AI convergence as a signal to test, not a verdict.

**14. Not defining what "done" means before building**

*Signal:* A patch is made, but success criteria were vague: "make it better," "clean this up," "fix the flow."
*What it costs:* You get code that technically changed something but cannot tell whether it solved the real problem.
*AI's job:* Before any Code prompt, define success in plain behavior: "After this, tapping X should do Y."
*Caleb's habit:* Ask "what should feel different after this?"

**15. Building safety rails after the accident, but never testing the rail**

*Signal:* A failure happens, then you add a rule/file/protocol, but never verify it catches the next similar failure.
*What it costs:* The system fills with good-sounding protections that may not actually protect anything.
*AI's job:* Every new rule needs a future validation trigger: "We'll know this works when…"
*Caleb's habit:* Do not count a rule as real until it catches one repeat.

**16. Treating local-first as automatically simple**

*Signal:* "No backend" starts feeling like "no production problems."
*What it costs:* Local apps still need backup, restore, export, image persistence, corruption handling, migration, and deletion recovery.
*AI's job:* For local-first apps, replace cloud-production checklist with local-trust checklist.
*Caleb's habit:* Ask: "What happens if my phone dies?"

**GPT's top-4 to add now:**

```txt
9. Confusing a clean demo with a usable product
11. Letting the support system outgrow the product
13. Mistaking AI agreement for evidence
16. Treating local-first as automatically simple
```

Those are the highest risk for Caleb right now.

**Closing irony (GPT's words):**

> The irony is real: even a "vibe trap list" can become trap #2 if we keep expanding it forever.

---

## Cross-react phase — OPEN

Each AI now reads the other AIs' audit findings AND the secondary-round proposed-additions, then reports:

- **MERGED:** their original position now extended by another AI's finding
- **HELD:** their original position unchanged after seeing others
- **SWITCHED:** their position changed after reading another AI's finding
- **NEW:** additional observations triggered by reading the others
- **REACTION TO PROPOSED TRAPS:** which secondary-round additions to add / fold / reject

Look specifically for:

- Patterns flagged by 2+ AIs independently (highest signal)
- Conflicts (one AI says X is fine, another says it's a trap)
- Blind spots (a trap class no AI found — Convergence Trap (LOCKED 39) awareness applies — fast multi-AI agreement may = shared blind spot)
- Whether the proposed new traps converge or diverge in pattern

> Paste each AI's cross-react response verbatim below. Code's cross-react will be added last to avoid anchoring the other three.

### Code's cross-react

```
[pending — to be filed after GPT/Reed/Claude cross-reacts are in, to avoid anchoring]
```

### GPT's cross-react

```
[awaiting]
```

### Reed's cross-react

```
[awaiting]
```

### Claude (chat)'s cross-react

```
[awaiting]
```

---

## Synthesis

To open after cross-react.

---

## FINAL DECISION

To open after synthesis. Outcomes:
- Which findings to act on now
- Which to add as candidates for future
- Which to dismiss (false positive)
- Permanent rule changes (if any)
- Updates to `docs/system/VIBE_CODING_TRAPS.md` based on new patterns surfaced

---

## Provenance

- Created 2026-05-22 by Code [r49] in response to Caleb's "token burner vibe trap audit" instruction.
- Round paused all other ARIA/Uncrumple work per Caleb's direction.
- Audit was itself triggered by a real trap #7 event in LoadBlock (Reed catching Caleb's "edge cases verified" drift in real-time). The protocol caught the drift; the question this round answers is whether the same drift class exists elsewhere.
