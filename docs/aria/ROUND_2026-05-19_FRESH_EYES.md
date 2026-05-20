# ROUND 2026-05-19 — FRESH-EYES SUBSTRATE ROUND

Round status: **READY FOR CLUSTER-PASS REACTION** (was: READY FOR REACTION; updated 2026-05-19 after GPT flagged that flat 1–179 reaction creates fake completeness; cluster passes give real decisions)

Source types collected:
- **Session-loaded Code** (Code's Pass-3 reflection during this session)
- **Session-loaded Claude** (Claude chat, this session)
- **Session-loaded GPT** (GPT this session — pre and post reset)
- **Fresh Claude** (a different Claude chat, not in this project)
- **Fresh incognito Claude** (fully outside, new account / incognito)
- **Fresh AI / "5 problems" responder** (an outside AI; identity not specified by Caleb)
- **Caleb annotations** (attached to the exact item, marked `Caleb:`)

NOTE: **Gemini was vetoed** by Caleb 2026-05-19 (see CANDIDATE_ATTRIBUTES.md
→ Gemini Excluded). Three items in the raw input recommend Gemini as
"cold critic / outside lens." Those are preserved here flagged as
**CONFLICT** (with Caleb's veto) and excluded from the reaction prompt.

Rule:
- No synthesis until Caleb says **SYNTHESIZE+**.
- Tags: REPEATED / UNIQUE / CONFLICT / EXPAND / BUILD NOW / SAVE ONLY / QUESTION.
- Repeated ideas across sources = signal amplification, NOT duplication.

---

## RAW INPUT (verbatim, nothing dropped)

Stored as an immutable raw record:
**`docs/aria/round_inputs/2026-05-19_fresh_eyes_raw.txt`** (2725 lines,
8 distinct fresh-eyes responses, Caleb's interleaved annotations
preserved.) AIs reacting to this round should read both that file and
this numbered breakdown.

---

## NUMBERED ITEMS (grouped by cluster for readability — every distinct idea numbered)

Format per item: `N. [TAGS] Source — idea  · Caleb: [annotation if present]`

### Cluster A — Relay friction / paste tax (the deepest throughline)

1. [REPEATED] Code — "Cross-paste loop is the real tax. The biggest time cost wasn't building — it was you hand-carrying messages." Repo half-solves it; push it: GPT/Claude read commits, not your relay.
2. [REPEATED] Claude — "You re-explain context every session. Claude Code Web setup fixes this permanently — repo-native grounding means I know the state before you say anything." · Caleb: this is one of the biggest problems right now; need clever ideas to let LLMs talk when necessary without losing himself in copy-paste.
3. [REPEATED] GPT — "Biggest practical improvement available immediately: reduce relay friction. Thought transfer low-friction is probably the deepest throughline of the whole project." · Caleb: agrees strongly; asks about gpt-pilot, chat-dev, autogen.
4. [REPEATED] Claude — The repo IS the conversation. After Code commits, instead of summarizing to GPT, just say "read HEAD and react." · Caleb: "yeah but… idk"
5. [REPEATED] Claude — ROUNDTABLE.md / shared answer file (already implemented). · Caleb: "roundtable is very good".
6. [REPEATED] Code — The repo IS the channel — Code commits, GPT/Claude read commit + branch file. You shrink from "carry the message" to "GPT, look at branch X." · Caleb: eli5 please.
7. [REPEATED] Fresh AI — "Stop pasting content, start pasting artifacts. AIs write the handoffs; you just route them. You stop being the compressor."
8. [BUILD NOW] Fresh AI — Commit handoff artifacts to `HANDOFFS/` directory. Claude Code reads them directly. The repo becomes the shared working memory, not your clipboard.
9. [BUILD NOW] Fresh AI — `HANDOFF_TEMPLATE.md`: 5 fields. Decision · Assumptions · Open questions · What this AI does next · What it should NOT touch. Nothing else.
10. [UNIQUE/EXPAND] Fresh AI — "Don't automate the *interpretation* relay yet. Automate the repo *reading*. The manual synthesis step catches errors before they propagate." · Caleb: **THIS IS WHAT I'VE BEEN TRYING TO ARTICULATE.**
11. [CONFLICT/EXPAND] Fresh AI — RISKIEST TEMPTING IDEA = automating handoffs (loses human synthesis quality gate). Direct tension with #7–9. Resolve in synthesis.

### Cluster B — Working memory / Active Desk / TODAY.md / live layer

12. [REPEATED/BUILD NOW] GPT — Working memory layer ≠ long-term graph. ARIA Live Desk: ACTIVE / OPEN BRANCHES / PARKED / WAITING ON / RETURN TO. Start with `docs/aria/live/ACTIVE_DESK.md`. · Caleb: "THIS IS SO IMPORTANT HOW DID I MISS IT. this is exactly right." Wants real-time interactive version.
13. [REPEATED] Claude — TODAY.md (ACTIVE / OPEN BRANCHES / DON'T LOSE TODAY / RETURN TO / TENSIONS). Overwritten each session. Code updates it. The live layer ARIA's long-term graph doesn't have.
14. [REPEATED] Claude — Working memory / bubble idea is **the most important thing in this whole document**. ARIA web = long-term semantic memory; the live layer is what's missing.
15. [REPEATED] Code — NOW.md sticky notes on the desk — tiny, volatile, overwrite freely. NOT the graph (long-term) — the desk.
16. [REPEATED/EXPAND] Fresh AI — `ARIA_STATUS.md` or `context/now.md`: single committed file every AI reads as starting point. Updated as part of committing. Code writes it. Highest-leverage single thing not done yet.
17. [BUILD NOW] Fresh AI — Three-tier context: `CORE.md` (300 words, constitution, paste every session) + `NOW.md` (working memory, end-of-session update) + `DECISIONS.md` (append-only). 2-min cold start instead of 30.
18. [UNIQUE] Fresh AI — Write NOW.md *TO A FUTURE AI*, not to yourself. Forces you to include what AI actually needs, not what you happen to remember.
19. [REPEATED] Claude — ARIA = **external prefrontal cortex** — handles working memory + context switching + executive function. The brain isn't designed for multitasking; ARIA carries the load. · Caleb: "well done!"
20. [REPEATED/EXPAND] Code — ARIA's scientific definition: external working-memory + cognitive-offloading system. Working memory layer = **ARIA's spine**, not a feature. THE THESIS.
21. [BUILD NOW] Claude — Session Thread Map: tiny widget claude builds in chat showing today's threads as bubbles. Click → one-line summary. · Caleb: make it updateable and openable in a separate browser tab.

### Cluster C — Branching / bubbles / safe exploration

22. [REPEATED/EXPAND] GPT — "Branch without losing home" = the actual problem statement. Branching = orientation death right now. Needs safe branching: preserves origin, summarizes itself, auto-collapses cold, can merge back, remembers why.
23. [BUILD NOW] GPT — Active Thread Bar — always visible: ACTIVE / PARKED. · Caleb: "dont we kind of already do that?"
24. [SAVE ONLY] GPT — Temp Bubbles: `[BUBBLE: working-memory-ui]` — all discussion below belongs to that branch; can close and return.
25. [BUILD NOW] GPT — Auto Return Receipts: RETURNING TO / WHEN YOU LEFT / STILL OPEN. Massively reduces "where were we?" · Caleb: but phrases like "working-memory realization" trip me up — names need to be fluid until they fit the user.
26. [BUILD NOW] GPT — Thread Mini-Maps per branch: Purpose / Current state / Open questions / Spawned from / Related concepts. · Caleb: **"simple brilliance. an idea so simple that it could be overlooked but it's the foundation."**
27. [SAVE ONLY] GPT — Context Lens — dynamic filtering by current focus (handoff lens hides UI noise; graph-rebuild lens shows lineage). · Caleb: terminology trips me up but probably essential.
28. [QUESTION] GPT — Live Cognitive Stack — like browser tabs but for thoughts. · Caleb: "idk, i can see this getting out of hand" — relates to tab sprawl problem.
29. [BUILD NOW] GPT — AI Presence Indicators: each AI shows active branches / confidence / unresolved objections / recommendations waiting. · Caleb: "is typing" cues, very implementable.
30. [SAVE ONLY] GPT — Friction Detection — system notices loops/branch explosion/repeated reopens and offers to stabilize. · Caleb: **"if ARIA could do this consistently and accurately and proactively!"**
31. [QUESTION] GPT — Thinking Mode vs Build Mode separation. · Caleb: "wouldnt be that simple would it?"
32. [SAVE ONLY] GPT — DON'T overcommit to webs as the final form. Multiple representations of same cognition. · Caleb: very strong agreement.
33. [REPEATED/EXPAND] GPT — Deepest throughline: "make branching psychologically safe — you can explore without getting lost." · Caleb: **"great thesis."**
34. [BUILD NOW] GPT — Branch bubbles: each interruption = bubble (why opened / current state / return path / last useful sentence). · Caleb: "very smart!"
35. [QUESTION] GPT — Return rail (vertical strip showing came-from chain). · Caleb: "why a vertical strip?"
36. [SAVE ONLY] GPT — Branch timer (hot/warm/cold by activity, override-able). · Caleb: "pretty smart actually."
37. [BUILD NOW] GPT — One-click "park this" prompt before branching (saves what you were doing / why paused / what to do when back). · Caleb: **"absolutely necessary."**
38. [BUILD NOW] GPT — Branch recap popup (started because / decision / terms / next / return link). · Caleb: each bubble could have different info based on what it is.
39. [BUILD NOW] GPT — "Don't lose this" temporary pin (not permanent node).
40. [REPEATED] Code — Branch Ledger (one file, each thread = block: name / forked-from / recap / status / next). · Caleb: "that's just a bunch of text I have to go through" — dry, deterring.
41. [BUILD NOW] Code — Branch tags on messages [branch: skeptic]. Tag travels with paste; any AI knows which thread. · Caleb: smart.
42. [QUESTION] Code — One file per BRANCH (handoff.md, skeptic.md, etc), not per AI. · Caleb: confused — what does this do, why want vs not.
43. [BUILD NOW] Code — Every-turn breadcrumb: "you are here: branch X · open: Y, Z · next: ___". Live working memory free, every turn.
44. [BUILD NOW/EXPAND] Code — "→ next:" line at end of every AI response. · Caleb: must NOT be over-simplified — needs full summary/legend too.
45. [SAVE ONLY] Code — Save-point model: branch = snapshot of where you were; returning = load save point. Like a video game. · Caleb: "dont we already do this in a way?"
46. [SAVE ONLY] Code — Your existing shorthands ARE the fork triggers (sidequest / soc / + / back-to-base). Branch system runs off vocabulary you already use.
47. [REPEATED] Fresh AI — BRANCH: one-line note in chat for side ideas → pulled to `HELD.md` at session-end. Captures without derailing.
48. [BUILD NOW] Fresh AI — `return_by` field in HELD.md — honest estimate of when worth opening. If date passes and you haven't returned, probably wasn't worth branching.
49. [CONFLICT] Fresh AI — "DON'T try to solve branching with a chat UI tool or different AI interface. Problem is discipline and protocol, not tooling." Direct tension with Caleb's bubble-UI desire (Cluster C items 22, 26, 34, 38).
50. [SAVE ONLY] GPT — Mode switches as buttons (build / soc / pt / + / back / desk). · Caleb: "little buttons could open a new branch or make a small fruit/node on a branch."

### Cluster D — Idea state / triage / pile management

51. [BUILD NOW] Fresh AI — Ideas as state machine: ALIVE / PARKED / ABSORBED (→ link) / DEAD (reason). One sentence each. Triage at session-close.
52. [BUILD NOW] Fresh AI — `tension` field on ALIVE ideas — what problem does it solve, is that problem still real? Quarterly tension audit.
53. [BUILD NOW/EXPAND] Fresh AI — PARKED ideas expire after 60 days unless explicitly renewed. Forces real call or letting go.
54. [SAVE ONLY] Fresh AI — Most of your ideas are probably ABSORBED already — you don't know it. You built something that quietly incorporated three ideas from six months ago.
55. [SAVE ONLY] Fresh AI — Failure mode: pile becomes "TRIAGE" placeholder + PARKED grows; same problem in new file. Triage must happen at close, not add.
56. [SAVE ONLY] Fresh AI — DON'T let AI triage your ideas unsupervised — AIs favor legible, incremental ideas and bury weird ones.
57. [UNIQUE/BUILD NOW] Fresh AI ★ — **Synthesis rounds select against your best ideas.** COLLECT+/SYNTHESIZE+ converges on most legible candidates. Weird, half-formed, structurally non-obvious ideas get compressed out.
58. [BUILD NOW] Fresh AI — `HELD.md` for ideas dropped during synthesis specifically because illegible (not bad). 5-minute pre-synthesis pass: "make the strongest case for this." Recovers signal you were about to lose.
59. [SAVE ONLY] Code — Capture is solved; selection isn't. ARIA's "Idea Abundance Problem" happening to the session itself. The fix is one active thread, visibly held, not another capture tool.

### Cluster E — Decisions / rejection log / GRAVEYARD / closing the loop

60. [BUILD NOW/UNIQUE] Fresh AI ★ — **`GRAVEYARD.md`** — rejection record. Format: short name · rejected date · the idea · why it seemed right · why wrong · **the signal it's coming back** (last field nobody adds; the one that pays off). Counter to AI behavior drift surfacing rediscovered-bad-ideas.
61. [BUILD NOW] Fresh AI — DECISIONS.md mandatory field: **"why the alternative was rejected."** Reason against matters more than reason for. THE SINGLE HIGHEST-LEVERAGE FIX in this whole round per multiple AIs.
62. [BUILD NOW] Fresh AI — DECIDED + CLOSED tag. When AI relitigates, paste the line: "decided, here's why, move on."
63. [BUILD NOW/UNIQUE] Fresh AI — `CHALLENGED.md` — pressure-release valve for legitimate reconsideration. Separates real challenge from circular drift.
64. [BUILD NOW] Fresh AI — Session rule: any AI proposing an approach must check DECISIONS.md and say why raising it again. Makes re-litigation explicit, not accidental.
65. [SAVE ONLY] Fresh AI — DON'T lock decisions so hard reconsideration becomes impossible. CHALLENGED.md is the release valve — use it.

### Cluster F — Context drift / staleness / file citation

66. [REPEATED] Code — STATE OF PLAY command (`sop`): CURRENT / DONE / DOING / BLOCKED / READY / DEFERRED / RISKS / NEXT BEST MOVE. Tiny, stable. · Caleb: needs intuitive name — "I wouldn't naturally say SOP."
67. [BUILD NOW] Fresh AI — Drift detection at session start: paste literal prompt — "Read DECISIONS.md and STATE.md. Tell me if anything you're about to do conflicts with an existing decision. If yes, flag it before touching anything." Turns 20 min of you explaining into 2 min of AI reading + flagging.
68. [REPEATED/EXPAND] Fresh AI — Biggest risk = **context drift disguised as agreement**. Each AI reasoning from slightly different reality, none of them know it. Outputs look coherent locally, diverge globally.
69. [REPEATED] Fresh AI — Context contamination masquerading as efficiency — AIs sound grounded but mix committed state with priors and conversational history. Confidently wrong.
70. [BUILD NOW] Fresh AI — Every AI that reads the repo cites specific file and line when claiming current state. Make it a rule, not a preference.
71. [BUILD NOW] Fresh AI — Context stamp at session start: "As of [date], you have seen: CORE.md, NOW.md, DECISIONS.md. You have not seen: [anything else]." Doesn't stop drift, makes it visible.
72. [BUILD NOW] Fresh AI — `CONTEXT_VERSION` field at top of NOW.md (integer, increments per meaningful update). AI referencing outdated version gets flagged, not trusted. (Related to existing Read-at-HEAD candidate.)
73. [UNIQUE/BUILD NOW] Fresh AI — Context files are written for your memory, not for cold reconstruction. Monthly cold-test: paste files into fresh session, ask "what's ambiguous, what's assumed but not stated."
74. [SAVE ONLY] Fresh AI — DON'T assume because all AIs read same file they reached same understanding. Same input, different priors, different outputs.

### Cluster G — Drift detection / argue-against / session calibration

75. [BUILD NOW] Fresh AI — Drift check prompt (use when feels off): "What's wrong with what we just decided? Argue against it." Evasive = session over. New session with CORE.md + NOW.md.
76. [BUILD NOW] Fresh AI — `DRIFT_LOG.md`: one line per session noting when drift started + what you were doing. Pattern reveals which work triggers drift fastest, which session lengths hold, what prompting style stays sharp.
77. [SAVE ONLY] Fresh AI — Claude Code drifts differently than chat Claude — it gets compliant about scope. Different check: "Is what I asked you to do actually the right thing to build here?"
78. [SAVE ONLY] Fresh AI — Two consecutive evasive responses = session over. Pre-commit the rule or you'll negotiate every time.
79. [SAVE ONLY] Fresh AI — Failure mode: you use drift check as quality signal but never start a new session when it fails. "Mostly fine" rationalization kills the gate.

### Cluster H — Substrate role refinements (Claude Code Web, GPT-repo, etc.)

80. [REPEATED] Fresh AI — Claude Code = operates not thinks. Holds live shell state. Filesystem authority. Runs your actual code. That gap between reasoning-about-execution and actually-executing is the most important distinction in your setup.
81. [UNIQUE/BUILD NOW] Fresh AI — You're probably **underusing Claude Code's READING** capability. It's a ground-truth verifier, not just an executor. Copy-pasting repo context into normal Claude pays a translation tax you may not need.
82. [REPEATED] Fresh AI — Normal Claude better for "should we build this at all" questions, ambiguity, design before files exist, emotional/UX reasoning.
83. [REPEATED] Fresh AI — Claude Code Web = repo-aware reviewer (read-only middle position between planning and execution). Currently unmanned slot in your setup.
84. [REPEATED] Fresh AI — GPT with repo access = reconciliation + audit + status reconstruction, NOT planner-on-top. "Cold-open" status reader, not navigator.
85. [UNIQUE/EXPAND] Fresh AI — GPT's instinct is agreeable, smooths over problems that deserve friction. Watch when you need real critique.
86. [CONFLICT] Fresh AI — Gemini = cold critic, no relational history, structured adversarial review. **CONFLICTS with Caleb's 2026-05-19 veto** — Gemini Excluded candidate. Three AIs mentioned Gemini this round; this exclusion needs to hold during synthesis.
87. [REPEATED/BUILD NOW] Fresh AI — Test first: Claude Code Web on a real review task with no instruction other than "read this and tell me what's inconsistent or missing." Don't prompt heavily; see what surfaces unprompted.
88. [SAVE ONLY] Fresh AI — DON'T disrupt GPT's institutional knowledge yet. Repo-as-shared-truth layer needs to be working reliably before restructuring what works.
89. [REPEATED] Fresh AI — Capability is not authority. (Already a candidate.)

### Cluster I — Cognitive science backing

90. [REPEATED] Claude — Context switching is most expensive thing brain can do. Working memory takes hit each time.
91. [REPEATED] Claude — Default mode network (creativity / flow) breaks every time you stop to copy-paste. Relay re-engages executive mode.
92. [REPEATED] Claude — Flow requires "release of control" — letting specialized networks work with little conscious supervision. You've mastered the craft; the relay is what's keeping you out of flow.
93. [REPEATED] Claude — Sequential switching beats concurrent processing for comprehension/recall. (Justifies batch testing + one thread.)
94. [REPEATED] Claude — Working memory holds ~4-7 slots, currently full with relay overhead. Offloading frees the slots for real thinking.
95. [REPEATED] Claude — Cognitive flexibility (divergent) vs cognitive persistence (convergent) — two creative routes. The trio is supposed to handle both; relay pulls you into both simultaneously.
96. [SAVE ONLY/EXPAND] Claude — AIs handle mode switching, you stay in one mode. · Caleb: "what would we lose by doing it this way?"
97. [REPEATED] Claude — You're the director, not the messenger. Hand-carrying = courier-not-director. · Caleb: **Steve-Jobs / Elon-Musk framing — be the idea generator, have role to step back from messaging.**
98. [REPEATED] Code — Working memory ~4 chunks (Cowan correction to Miller). 6 open threads = literal biological overflow. The "what did we just do" moment is hard biological limit, not discipline failure.
99. [REPEATED] Code — Cognitive offloading is real and robust. ARIA isn't metaphor — it's an external working-memory system.
100. [REPEATED/EXPAND] Code — Zeigarnik effect: unfinished tasks tax mind. **Writing the open loop down releases working memory.** · Caleb: **core insight to how ARIA works**.
101. [REPEATED/EXPAND] Code — Attention residue (Leroy): every interruption leaves part of your attention stuck. Pile-up of unclosed branches drains because residue accumulates.
102. [REPEATED] Code — Recognition beats recall. Re-entry surface should be glanceable, not require remembering. · Caleb: **with recall optional just in case.**
103. [SAVE ONLY] Code — Context-dependent memory: re-access better when context restored. "Warm reconstruction" works. · Caleb: "interesting! could we use this?"
104. [REPEATED] Code — Flow = clear goal + immediate feedback + no ambiguity about next step. ARIA's "you are here / next move" protects flow, doesn't constrain it.
105. [REPEATED] Code — Focus = removing competing things, not forcing concentration. Show 4 things, not 20. · Caleb: simplest is best — also need a way to see big picture.
106. [SAVE ONLY] Code — ARIA reverse-engineered cognitive science from lived friction. (Validation event of the design.)

### Cluster J — VS rule / synthesis format

107. [BUILD NOW/EXPAND] Claude — Cleaner VS format: ◈ VS / ↑ Theirs / ↓ Mine / → MERGED|HELD|SWITCHED — one-sentence why. Three lines. Direction arrows at a glance. · Caleb: merged should be two arrows pointing at each other / a merge symbol.
108. [BUILD NOW] Claude — VS rule needs to be in every AI's instructions before session end, automatic from message one.
109. [REPEATED] GPT — Merge board after AIs answer: AGREE / DISAGREE / UNIQUE / DECISION. You pick or approve. (Caleb wants this prettier and faster to read — see #107.)
110. [SAVE ONLY] Claude — Your replies shouldn't be shortened, neither responses to others' answers — but a short follow-up cheat sheet/table for "if in a hurry" use.

### Cluster K — Session opening / closing rituals

111. [SAVE ONLY] Claude — Session-open checklist: three questions at start (what's in DOING, what's the active thread, anything urgent). 30 sec, prevents "what were we doing."
112. [BUILD NOW] Claude — "This session built" auto-summary by Code, saved to SESSION_LOG. · Caleb: **ELI5 style** so I can understand quickly + names that explain themselves.
113. [BUILD NOW] Claude — When Caleb says "break time" or "im back" → Code automatically checks BUILD_QUEUE + CURRENT_HANDOFF status without being asked. Standing behavior.
114. [BUILD NOW] Fresh AI — Session closing protocol (5 min): update NOW.md / append decisions / triage ideas / one-sentence LOG.md / git commit. End every session — even the unproductive ones.
115. [REPEATED] Fresh AI — Treat AI sessions like git commits, not conversations. Conversations disappear. Commits persist and are readable by any AI.
116. [UNIQUE] Fresh AI — Minimum viable session close = single `git commit -m "close"`. Floor is the commit; richness is bonus.
117. [SAVE ONLY] Fresh AI — Failure mode: 5-min ritual becomes 20-min, then collapses entirely on tired night. First skip = kill shot. Minimum-viable floor protects against this.

### Cluster L — Mode switches / temperature / pressure test

118. [EXPAND/QUESTION] GPT — Temperature routing: HOT (capture immediately, don't structure) / WARM (likely real, queue) / COLD (architecture/permanent). · Caleb: not sure when to apply — biggest catch-22 — flow vs capture.
119. [SAVE ONLY/EXPAND] GPT — `pressure test:` as a mode-flip — no enthusiasm, no expansion, attack assumptions, simplify, ask what breaks. · Caleb: when to use, and how does it help?
120. [SAVE ONLY] Fresh AI — Challenge prompt at session start ("your job is not just to help — tell me if something here looks wrong, underspecified, likely to cause a problem"). Primes AI to challenge, reduces drift to agreement.

### Cluster M — Identity drift / voice document / how the system changes YOU ★ (GEMS — Pass 3)

121. [UNIQUE/BUILD NOW/EXPAND] ★ Fresh AI (Pass 3) — **Voice / Reasoning Document.** A file recording HOW you think — what arguments convince you, what you're instinctively suspicious of, what trade-offs you always make the same way, what you've been wrong about and how you found out. NOT for AI to mimic you — for you to **audit whether the AI is slowly replacing your reasoning with its own**. Most important file you don't have.
122. [UNIQUE/BUILD NOW] ★ Fresh AI (Pass 3) — **Session energy logging.** One line at close: date, energy 1-5, decision quality 1-5, what kind of work. After 3 months you'll know which AI-assisted work drains you fastest. Input quality monitor for a system where you are the most variable component.
123. [UNIQUE/EXPAND] ★ Fresh AI (Pass 3) — **Synthetic patience atrophies first.** AI rewards fast externalization. Internal incubation period shrinks. You'll only notice in a meeting / shower / long drive when thinking feels slower and you feel pulled to open a tab. Identity-texture change you didn't consciously choose. Decide deliberately how much internal slowness to protect.
124. [UNIQUE/EXPAND] ★ Fresh AI — "Bridge" framing is wrong — bridge is passive infrastructure. You're the **author** with continuity, judgment, stakes. Drift risk: prioritize logging the coordination over the authorship. Subtle identity drift that changes what you treat as worth capturing.

### Cluster N — Friction-is-upstream-of-architecture (mantra)

125. [REPEATED/BUILD NOW] ★ GPT — Friction is upstream of architecture. Your best ideas appear DURING friction (tangled lines → optimizer; lost meaning → edge why; too many ideas → selection era; lost terms → concept glossary; shallow agreement → VS receipts). · Caleb: **"brilliant — friction is the catalyst for my mind"** — needs to be a teachable principle for other ARIA users.
126. [BUILD NOW] GPT — Friction harvesting prompts: what friction just appeared / what did it interrupt / what would make it disappear / is this one-time or reusable. · Caleb: **"yes please!"**
127. [SAVE ONLY] GPT — Tiny commits, giant meaning. Best progress = tiny patches with massive cognitive payoff (edge tooltip, glossary panel, VS section, drag shield, click edge card). · Caleb: brilliant — small things untangle the mind for flow.

### Cluster O — Governance / belief-system risk ★ (GEM)

128. [UNIQUE/BUILD NOW] ★ Fresh AI — **Governance docs are becoming a belief system.** Rules promoted through ceremony feel authoritative. Project shape changes, rules don't. Drift = rules right in letter, wrong in spirit, invisibly.
129. [BUILD NOW] Fresh AI — `GOVERNANCE_REVIEW.md`: each rule gets date-last-challenged + rationale. Monthly paste into fresh session: "which was written against a problem I no longer have? Which is now blocking good work?" Promotion ceremony needs **matching retirement ceremony**.

### Cluster P — Semantic verification gap ★ (GEM)

130. [UNIQUE/BUILD NOW] ★ Fresh AI — **No verification layer between intent and execution.** Single-executor pattern solves commit conflicts, not semantic drift. Claude Code executes against what was specified, not what was meant. Across months, small mismatches compound into a codebase that technically does what you asked and subtly isn't what you meant.
131. [BUILD NOW] Fresh AI — Post-execution **semantic** review (separate from code review). Paste diff summary + intent statement into normal Claude: "Does built match planned? What's the gap?" Keep separate from Claude Code — you want a reader who didn't do the building. Log in `DRIFT_SEMANTIC.md`.

### Cluster Q — Three systems coupling ★ (GEM)

132. [UNIQUE/BUILD NOW] ★ Fresh AI — **ARIA and Uncrumple silently coupling at the vocabulary layer.** ARIA's categories are being shaped by Uncrumple's architecture; Uncrumple's decisions made to fit ARIA. Looks like coherence; isn't independence. If you ever need to change Uncrumple's data model, ARIA has grown assumptions. If you ever need ARIA for a different project, it's silently specialized for tradesperson receipts.
133. [BUILD NOW] Fresh AI — `SEPARATION.md` — one page. "What does ARIA assume about Uncrumple?" + "What does Uncrumple assume about ARIA that isn't documented?" Goal isn't decoupling — it's making coupling **visible and intentional**.
134. [QUESTION] GPT — You're building three systems simultaneously (Uncrumple + ARIA + multi-AI workflow), recursively shaping each other. The WORKFLOW itself is becoming a product. · Caleb: "is that good or bad?"

### Cluster R — Pushbacks to current architecture (worth real reaction)

135. [CONFLICT/EXPAND] Fresh AI — "Make the repo itself the brain, not a file in it. Every architectural choice = named directory, named interface, named constraint in code. If a decision can't be expressed as structure, it's not a real decision yet." Tension with current document-based system.
136. [CONFLICT/EXPAND] Fresh AI — "Three specialists with no shared ontology. Each AI is building a slightly different mental model of what the app IS. The non-obvious question: **what would it take to have one AI instead of three?** If it's 'GPT better at X, Claude better at Y' — that's a workflow smell."
137. [CONFLICT/EXPAND] Fresh AI — "You are the shared memory. Don't route around it — it's information. Every translation cost is a seam where the architecture isn't clean enough to be self-describing. Use coordination friction as a signal to simplify until friction disappears."
138. [CONFLICT/EXPAND] Fresh AI — "Don't solve branching with a chat UI tool or different AI interface. The problem is discipline and protocol, not tooling. Adding a new tool will cost more than it saves." Tension with Cluster C bubble-UI cluster.
139. [CONFLICT/EXPAND] Fresh AI — Hard role boundaries with one-file ownership: GPT owns DECISIONS.md, Claude chat owns CONTRACTS.md, Claude Code owns STATE.md. GPT never executes; Claude chat never writes code; Claude Code never makes architecture calls without checking DECISIONS.md first. (Tension with current fluid/overlapping roles.)

### Cluster S — Names / language / user-friendliness

140. [UNIQUE/EXPAND] Caleb annotation — Names should be ones the user would naturally say. Most current tool names came from AIs, not Caleb — he doesn't recognize them. Names need to be **fluid until the right one is found**. (Echoes #66 about "SOP" not feeling natural.)
141. [SAVE ONLY] Claude — "This session built" summaries in ELI5 style + names that explain themselves — so Caleb knows what things are before moving on.

### Cluster T — Tools / external integrations (20 + 5 clever)

142–161. [SAVE ONLY] Fresh AI — Tools inventory (20 items): Whisper local STT · Obsidian (Canvas/Dataview/Daily Notes) · Drafts · Apple Shortcuts / Power Automate · Readwise Reader · Make · n8n · GitHub Actions · Raycast / Flow Launcher · AutoHotkey shortcuts · NotebookLM · Perplexity Pro · LM Studio · Claude Projects · Delta / Difftastic · Loom · Dendron · Excalidraw · Posthog · Linear. (Stored as compact group, full descriptions in raw input file lines 2656–2706.)
162. [BUILD NOW] ★ Fresh AI (clever #1) — GitHub Action that fires on every push, checks if NOW.md was modified in same commit; if not, opens GitHub issue "Session closed without context update." Turns private discipline into lightweight visible accountability loop.
163. [BUILD NOW] ★ Fresh AI (clever #2) — Pre-session 2-min voice memo: "what am I trying to accomplish today, what do I know about the problem?" Don't transcribe. The speaking IS the synthesis.
164. [BUILD NOW] Fresh AI (clever #3) — Challenge prompt at session start (reframes AI as challenger from message 1, measurably reduces drift to agreement). (Related to #120.)
165. [BUILD NOW] ★ Fresh AI (clever #4) — `BUILDER_LOG.md` — captain's log, 1-2 sentences per day, written like meaning not commit. "Spent three hours on receipt parser. Realized real problem is data entry friction, not parsing. Pivoting." Map of how project evolved + best cold-start document after a break.
166. [UNIQUE/BUILD NOW] Fresh AI (clever #5) — Treat AI role assignments as **hypothesis, not fact**. Once a month, deliberately route one task to "wrong" AI. Give Claude a planning task; give GPT a UX question. Roles can fossilize into dogma; cheap experiments keep them honest.

### Cluster U — Meta / process observations

167. [SAVE ONLY] Code — "Not every decision needs all three AIs. Reversible, low-stakes calls relayed three ways = loop bloat. Let Code decide on small stuff (you override if wrong); reserve full blind-round for contested/irreversible." · Caleb: maybe okay if cross-paste is fixed.
168. [BUILD NOW/EXPAND] Code — Batch the testing (ship 2-3 low-risk renderer patches → one test pass). The queue already enables it; make batch-then-test the default. · Caleb: "for sure i dont know why we dont do this?"
169. [BUILD NOW/EXPAND] Code — Handoff earlier, lighter. 2-line state snapshot every ~10 commits catches overwhelm before it compounds. · Caleb: "so whats the idea?"
170. [BUILD NOW] Claude — Lose track of approved-vs-idea. **Every project needs a queue file.** BUILD_QUEUE.md fixes ARIA web; Uncrumple doesn't have one yet.
171. [BUILD NOW/EXPAND] Claude — Handoff ceremony too long (9 steps). Need SHORT handoff (3 steps, end of normal session) + FULL handoff (9 steps, before AI reset). Right now everything is full ceremony. · Caleb: "i thought there was? stage 1-3 or something?"
172. [BUILD NOW] Claude — + signal needs to be in every AI's instructions now, not just a candidate. And: other shortcut keys (*, +, others) for "easily pressable signals" for situational shifts. · Caleb: yes.
173. [SAVE ONLY] Claude — Graph rebuild needs dedicated session, scheduled like a meeting — "next session is graph rebuild, nothing else." · Caleb: what is graph rebuild? (Noted: already DEFERRED in BUILD_QUEUE.)
174. [BUILD NOW] Fresh AI — Connect Claude's GitHub MCP connector. Closes the last paste-relay gap (Claude can read repo directly like GPT now can). Single highest-leverage immediate action.
175. [SAVE ONLY] Fresh AI — GPT becomes a structured handoff file that every AI **writes to**, not reads from. End-of-session structured 10-line summary per AI to HANDOFF.md. Rule: no AI session ends without HANDOFF.md update committed.
176. [SAVE ONLY] Fresh AI — Event sourcing principle: append-only decision log + reasoning; replay last 10 instead of rebuilding context. Re-litigation closes because "we decided X because Y on [date]" is a closed question.
177. [SAVE ONLY] Fresh AI — Roads not taken are invisible. Distinct from decision log — a "didn't-do / why" map. (Related to #60 GRAVEYARD.)
178. [UNIQUE/BUILD NOW/EXPAND] Fresh AI — **Model updates will silently invalidate your governance.** Rules calibrated to today's Claude/GPT. No baseline → can't detect when behavior shifts. Need periodic probe runs (same inputs, dated outputs). Compounds badly: governance tuned for a model that no longer exists.
179. [UNIQUE/BUILD NOW] Fresh AI — Translation layer between AIs lives only in your head. You've developed implicit knowledge of what each AI needs / where each fails silently. Not in repo. Write the asymmetries map once so you can audit it and notice when it's getting more complex (= sign something architectural is wrong).

---

## REPORT

**Total numbered items:** 179 distinct ideas across 21 clusters.

**Source distribution:**
- Session-loaded Code: ~30 items
- Session-loaded Claude: ~20 items
- Session-loaded GPT: ~30 items
- Fresh AIs (multiple distinct chats): ~95 items
- Caleb annotations attached to: ~50 items (preserved with their ideas)

**Strongest convergence (REPEATED across 3+ independent sources — these are signal amplification):**
- **Relay friction = the deepest throughline** (#1, #2, #3, #4, #6, #7) — every AI named it.
- **Working memory / Active Desk / TODAY.md as ARIA's spine** (#12, #13, #14, #15, #16, #17, #19, #20) — both fresh and loaded AIs converged.
- **Branch-without-losing-home** (#22, #33, #34, #47, #50) — same problem statement from 4+ sources.
- **Friction is upstream of architecture** (#125, #126) — Caleb's annotation called it the future ARIA mantra.
- **Cognitive science backing for ARIA** (#90–106) — ~17 items providing scientific spine.
- **Capability is not authority** (#89) — already saved as candidate; multiple sources reinforced.
- **Why-the-alternative-was-rejected as decision-log field** (#60, #61) — multiple sources call this single highest-leverage fix.

**The Pass-3 GEMS (★ — what AIs held back until pushed):**
- #121 **Voice / Reasoning Document** — audit whether AI is replacing your reasoning with its own. "Most important file you don't have."
- #122 **Session energy logging** — input quality monitor for the most variable component (you).
- #123 **Synthetic patience atrophies** — identity-texture drift you'll only notice in a meeting / shower.
- #128 **Governance becoming a belief system** — promotion ceremony needs matching retirement ceremony.
- #130 **No semantic verification layer** — single-executor solves commit conflicts, not intent drift.
- #132 **ARIA/Uncrumple silently coupling at vocabulary layer.**
- #60 **GRAVEYARD.md with "signal it's coming back" field** — counter to AI rediscovering bad ideas.

**Strongest CONFLICTs (worth real reaction in SYNTHESIZE+):**
- **#11 vs #7–9** — automate handoffs vs DON'T automate the interpretation relay (loses quality gate).
- **#49 vs Cluster C** — "Don't solve branching with new UI; protocol > tooling" vs Caleb's bubble-UI desire.
- **#135–139** — Fresh AIs propose "make repo the brain itself" / "what would it take to have one AI instead of three" / "use coordination friction as signal to simplify." Tension with current architecture.
- **#86** — Three sources independently recommend Gemini as cold critic. **Caleb veto holds** — Gemini Excluded candidate stays.
- **#96** — "AIs handle mode switching, you stay in one mode" — Caleb asked "what would we lose?"

**Items flagged BUILD NOW** (~70 items) — too many to land in one session. Synthesis must pick.

**Items needing full AI reaction** (the load-bearing decisions):
- The 7 Pass-3 GEMS (#121, #122, #123, #128, #130, #132, plus #60)
- All 5 CONFLICTs above
- The "branch-without-losing-home" cluster — pick a buildable subset
- The Active Desk decision (already in ARIA_IDEAS — promote to BUILD or hold?)
- The "what about Cluster C bubble UI?" question — Caleb genuinely wants this; one fresh AI strongly pushed back
- The hard-role-boundaries proposal (#139) — direct alternative to current overlapping-role pattern

**Open question Caleb explicitly flagged:**
- "Names should be ones the user would naturally say" (#140) — current vocabulary is AI-generated, not Caleb-generated. Multiple items suffer from this.

---

End of COLLECT+ phase.

---

## CLUSTER PASS PLAN (added 2026-05-19, GPT-proposed)

A flat 1–179 reaction produces 179 tiny opinions. A cluster pass produces
real decisions. Each cluster gets its own focused reaction — one cluster
at a time — and a structured 10-field synthesis. Then the next cluster.

### Triage table — all 21 clusters

| # | Cluster | Items | Status | Order | Notes |
|---|---|---|---|---|---|
| A | Relay friction / paste tax | 1–11 | CONFLICT + BUILD NOW | 9 | #11 vs #7–9 automate-vs-don't tension; deepest throughline |
| B | Working memory / Active Desk | 12–21 | BUILD NOW | **1** | THE thesis cluster — Active Desk is ARIA's spine; build the desk before sorting the warehouse |
| C | Branching / bubbles / safe exploration | 22–50 | DECISION NEEDED | **2** | Caleb strongly wants bubble UI; fresh AI #49 pushes back hard ("protocol > tooling") — real fork |
| D | Idea state / triage / pile management | 51–59 | BUILD NOW | 10 | State machine is well-defined; #57 "synthesis selects against best ideas" is the gem |
| E | Rejected approaches / GRAVEYARD | 60–65 | BUILD NOW | **3** | #61 "why alternative was rejected" is single highest-leverage fix per multiple sources; #60 GRAVEYARD is a Pass-3 gem |
| F | Context drift / staleness / file citation | 66–74 | BUILD NOW | **4** | Read-at-HEAD candidate is already saved; this cluster proposes 7 more concrete mechanisms |
| G | Drift detection / argue-against | 75–79 | BUILD NOW | 11 | Light-lift session ritual; "argue against it" prompt is a one-line install |
| H | Substrate role refinements | 80–89 | DECISION NEEDED | 12 | Currently being live-tested via Claude Code Web on THIS round; results pending |
| I | Cognitive science backing | 90–106 | SAVE ONLY | 13 | Validation of design, not buildable — but useful as the ARIA pitch ("built on how the brain actually works") |
| J | VS rule / synthesis format | 107–110 | BUILD NOW | 14 | Caleb explicitly asked for prettier/faster VS format with merge symbol |
| K | Session opening / closing rituals | 111–117 | BUILD NOW | 15 | Multiple fresh-eyes converge on session close protocol |
| L | Mode switches / temperature / pressure test | 118–120 | DEFER | 18 | Caleb confused on application ("when would I use hot/warm/cold?"); needs design work first |
| M | Identity drift / voice document | 121–124 | DECISION NEEDED | **7** | The Pass-3 gems (★) — most important non-obvious ideas in the whole round |
| N | Friction-upstream-of-architecture (mantra) | 125–127 | SAVE ONLY | 16 | Already culture; save as ARIA principle / teaching mantra |
| O | Governance belief-system risk | 128–129 | DECISION NEEDED | **6** | GOVERNANCE_REVIEW.md proposal — promotion ceremony needs matching retirement ceremony (★ gem) |
| P | Semantic verification gap | 130–131 | DECISION NEEDED | **5** | DRIFT_SEMANTIC.md proposal — single-executor solves commit conflicts, not intent drift (★ gem) |
| Q | Three systems coupling (Uncrumple/ARIA/workflow) | 132–134 | DECISION NEEDED | 17 | SEPARATION.md proposal (★ gem); also Caleb's "good or bad?" question |
| R | Pushbacks to current architecture | 135–139 | CONFLICT | **8** | 5 real challenges to current design; must engage honestly, not deflect |
| S | Names / language / user-friendliness | 140–141 | SAVE ONLY | 19 | Process note — vocabulary should be Caleb's, not AI-generated |
| T | Tools / external integrations | 142–166 | SAVE ONLY | 20 | Reference inventory; pick from this if/when a specific tool fits a need |
| U | Meta / process observations | 167–179 | mixed | 21 | Last — heterogeneous, some BUILD NOW, some SAVE ONLY, triaged per-item |

### Recommended cluster order (do these first, in this order)

1. **B — Working memory / Active Desk** (build the desk before sorting the warehouse)
2. **C — Branching / bubbles / safe exploration** (real Caleb-vs-fresh-AI fork; decide direction)
3. **E — Rejected approaches / GRAVEYARD** (single highest-leverage fix lives here)
4. **F — Context drift / staleness** (extends Read-at-HEAD candidate concretely)
5. **P — Semantic verification gap** (gem; solves intent-vs-execution drift)
6. **O — Governance belief-system risk** (gem; rule-retirement ceremony)
7. **M — Identity drift / voice document** (Pass-3 gems; most non-obvious, highest long-term leverage)
8. **R — Pushbacks to current architecture** (5 real challenges; engage, don't deflect)

Everything else (A, D, G–L, N, Q, S–U) waits. Re-triage after the 8 above are decided.

### Cluster reaction format (per cluster — what GPT/Claude/Code each produce)

```
CLUSTER REACTION — [letter] [name]
Items: [range]
Read at HEAD: [hash]
Reactor: [GPT / Claude / Claude Code Web / Code]

1. Core problem this cluster is naming
2. Strongest repeated signal across items
3. Best unique idea
4. Conflict or risk inside the cluster
5. Caleb signal — what he marked strongly (★ / multiple stars / strong annotation)
6. BUILD NOW — smallest concrete next move
7. SAVE ONLY — keep for later
8. DEFER / REJECT — with one-sentence reason
9. Smallest next action (file/command/protocol — not abstract)
10. Code prompt if needed (exact paste-ready text for PowerShell Code)
```

### Process

1. Caleb sends GPT and Claude Code Web the prompt to react to Cluster B only.
2. Both produce their cluster reaction in the 10-field format.
3. Caleb relays them to PowerShell Code (me).
4. Code files them into this round file under `## CLUSTER B REACTIONS`, runs a VS round if they conflict, surfaces the cluster decision.
5. If a Code prompt was produced (field 10), Caleb approves before execution.
6. Move to next cluster.
7. After 8 clusters: meta-synthesis across decisions, then close the round.

### Status tracker (Code updates as we go)

- [x] B — Working memory / Active Desk — *Claude Code Web reacted 2026-05-20*
- [x] C — Branching / bubbles / safe exploration — *Claude Code Web reacted*
- [x] E — Rejected approaches / GRAVEYARD — *Claude Code Web reacted*
- [x] F — Context drift / staleness — *Claude Code Web reacted*
- [x] P — Semantic verification gap — *Claude Code Web reacted*
- [x] O — Governance belief-system risk — *Claude Code Web reacted*
- [x] M — Identity drift / voice document — *Claude Code Web reacted*
- [x] R — Pushbacks to current architecture — *Claude Code Web reacted (held positions on 3, mind-change on 1)*
- [x] A, D, G, H, I, J, K, L, N, Q, S, T, U — *Claude Code Web reacted (full 179-item pass, all clusters covered)*
- [ ] GPT reaction (pending — may come cluster-by-cluster)
- [ ] Cluster-by-cluster VS rounds between Claude Code Web and GPT (after GPT lands)
- [ ] Meta-synthesis + round close (after SYNTHESIZE+ from Caleb)

End of cluster pass plan.

---

## CLUSTER REACTIONS (filled as they come in)

### Claude Code Web reaction (2026-05-20, all 21 clusters)

**Reactor:** Claude (Claude Code Web seat, acting as Claude role)
**Read at HEAD:** 196aa89 (NOTE: read before the cluster-pass plan was
committed at f330e29 — so reacted to all 179 items in one pass instead
of cluster-by-cluster. Result was thorough enough that the cluster-
pass discipline can be reserved for GPT or future rounds.)
**Status:** Substrate test PASSED — stayed read-only, stamped HEAD,
held role discipline throughout. Queue 11 test outcome positive.

#### Cluster A — Relay friction (1–11)

1. **AGREE** — Relay tax is the most expensive friction in the trio; repo-as-channel is the right structural fix.
2. **AGREE** — Re-explaining context every chat is pure waste; repo-native grounding is the load-bearing change.
3. **AGREE** — Strongest signal of the round. Side note: gpt-pilot / chat-dev / autogen optimize the wrong axis (autonomous agent swarms), not what Caleb needs (reading-aware AIs sharing a substrate).
4. **AGREE-with-caveat** — "Read HEAD and react" is structurally right, but Caleb's "yeah but… idk" is honest — the framing message still needs to exist, just shorter.
5. **AGREE** — ROUNDTABLE.md is proven; keep.
6. **EXPAND** — ELI5: instead of Caleb writing the same paragraph three times, Code commits a file once and Caleb says "GPT, check the latest commit." Same content, ~90% less typing.
7. **AGREE** — "Stop being the compressor" is the strongest reframing of the round; it names the actual injury.
8. **BUILD-NOW** — `HANDOFFS/` directory is concrete and low-risk; partially built already via CURRENT_HANDOFF + CROSS_AI_NOTES — formalize the pattern.
9. **BUILD-NOW** — 5-field template is tight; the "what it should NOT touch" field is the gem most templates omit.
10. **AGREE-strongly** — Caleb's "this is what I've been trying to articulate" is load-bearing. Automate the **reading**, not the **interpretation**; preserve the human synthesis gate.
11. **CONFLICT — resolved by #10** — #10 is the resolution. Synthesis line: read-automation YES, interpretation-automation NO.

#### Cluster B — Working memory (12–21)

12. **BUILD-NOW** — Caleb's "how did I miss this" is the strongest authorship signal in the round. Build the .md first; UI later.
13. **MERGE with #12** — Same artifact, different name. Pick one (lean ACTIVE_DESK.md — TODAY.md collides with daily-note convention and implies overwrite-by-date when it's overwrite-by-state).
14. **AGREE** — Live layer is what the system is missing. ARIA web = long-term semantic memory; the desk is the volatile attention surface.
15. **MERGE with #12** — NOW.md = same thing. Stop naming, build it.
16. **MERGE with #12** — Four sources converged on the same shape; that's the round confirming.
17. **EXPAND** — Three-tier (CORE / NOW / DECISIONS) is the cleanest architecture; maps cleanly onto LOCKED / CURRENT_HANDOFF / SESSION_LOG. Worth a rename pass if existing names feel off to Caleb.
18. **AGREE** — "Write NOW.md to a future AI" is a forcing function; exposes assumptions Caleb's own shorthand hides.
19. **AGREE** — "External prefrontal cortex" is the cleanest one-line definition of ARIA; use it.
20. **AGREE** — Working memory is the **spine, not a feature**. Reframes ARIA from "AI dev system" to "cognitive offloading infrastructure."
21. **SAVE-ONLY** — Session Thread Map widget good but premature; substrate first, dashboard second.

#### Cluster C — Branching / bubbles (22–50)

22. **AGREE** — "Branch without losing home" is the cleanest problem statement of the round.
23. **EXPAND** — Caleb's "dont we already do that?" is partly right (BUILD_QUEUE has ACTIVE/READY/DEFERRED) but it's spread across files; a single always-visible bar would consolidate.
24. **SAVE-ONLY** — Temp Bubbles is good but belongs in ARIA web eventually, not chat.
25. **BUILD-NOW** — Auto Return Receipts maps onto the existing sidequest/back-to-base shorthand; formalize the receipt format.
26. **BUILD-NOW** — Caleb's "foundation" annotation is the load-bearing endorsement; this IS the bubble's content.
27. **DEFER** — Context Lens is sophisticated and Caleb's terminology friction is the honest signal — wait until the concept earns its own name.
28. **DEFER-with-caution** — Caleb's "i can see this getting out of hand" is correct; the tab metaphor reproduces the problem it tries to solve.
29. **BUILD-NOW** — AI Presence Indicators is small and immediately useful; one line at top of each response.
30. **SAVE-ONLY** — Friction Detection is aspirational; needs a year of data before it can fire accurately.
31. **DEFER** — Thinking vs Build mode separation is genuinely hard because modes interleave; Caleb's instinct is right.
32. **AGREE** — Multiple representations of same cognition is the right north star; don't lock to web.
33. **AGREE** — "Make branching psychologically safe" is the deepest thesis; frame everything else against it.
34. **BUILD-NOW** — Branch bubbles with 4 fields is implementable today as a markdown convention.
35. **EXPAND** — Caleb's "why vertical?" is fair — shape doesn't matter, came-from chain does; let the renderer pick.
36. **SAVE-ONLY** — Branch timer is clever but needs substrate first.
37. **BUILD-NOW** — Lowest-cost highest-impact item in the cluster; Caleb explicitly called it necessary.
38. **BUILD-NOW** — Pair with #37 (park = open, recap = return); build both together.
39. **BUILD-NOW** — Lightweight version of #34; the right place to start.
40. **DISAGREE-with-form** — Data structure is right; read-experience is wrong. Caleb's "just text I have to go through" is the honest signal — needs visual surface eventually.
41. **BUILD-NOW** — Branch tags on messages [branch: skeptic] is small and immediately operational.
42. **EXPAND** — One file per branch (not per AI) is clearer; rename to "one file per thread" — that lands better than per-branch.
43. **BUILD-NOW** — Cheapest possible "you are here" implementation; just a line.
44. **BUILD-NOW with Caleb's caveat** — "→ next:" appended to summary, not substituted.
45. **SAVE-ONLY** — Caleb's "dont we already?" is right; JSON handoff is the save-point — don't add a second mechanism with the same job.
46. **AGREE-strongly** — One of the highest-quality insights of the round: **the vocabulary Caleb already uses IS the protocol.** Names should be discovered, not designed.
47. **BUILD-NOW** — Simplest possible HELD.md implementation; aligned with #59.
48. **BUILD-NOW** — `return_by` field is the honesty mechanism; if you didn't return, it wasn't worth branching.
49. **CONFLICT — keep flagged** — Real disagreement with Caleb's UI desire. Resolution lean: protocol first, UI second (see #138 below for full reaction).
50. **SAVE-ONLY** — Mode-switch buttons are UI sugar; underlying state first.

#### Cluster D — Idea state (51–59)

51. **BUILD-NOW** — ALIVE/PARKED/ABSORBED/DEAD is tight and the missing structure.
52. **BUILD-NOW** — `tension` field is highest-leverage; without it, ideas accumulate without justification.
53. **AGREE** — 60-day expiry is the forcing function; without expiry, PARKED becomes a graveyard with no priest.
54. **EXPAND** — "Most ideas are ABSORBED already" is a beautiful reframing; worth a one-time retroactive audit pass.
55. **AGREE** — Triage at close, not at add — adding is cheap, closing is the gate.
56. **AGREE-strongly** — "AIs favor legible, incremental ideas and bury weird ones" is the most honest critique of AI-curation I've seen. Caleb does final triage.
57. **★ GEM — AGREE-strongly. Synthesis selects against best ideas.** This explains why every COLLECT+/SYNTHESIZE+ feels slightly lossy; the legibility-bias is real and structural. HELD.md (#58) is the countermeasure.
58. **BUILD-NOW** — 5-min pre-synthesis salvage pass for ideas about to be dropped. Pair tightly with #57.
59. **AGREE** — "One active thread, visibly held, not another capture tool" is right; capture is over-served, selection under-served.

#### Cluster E — Decisions / GRAVEYARD (60–65)

60. **★ GEM — BUILD-NOW.** **GRAVEYARD.md is the highest-leverage single addition in the round.** The "signal it's coming back" field is what makes it work — AIs rediscover bad ideas constantly, and without this you re-litigate. Year-saver.
61. **BUILD-NOW** — "Why the alternative was rejected" is the single missing DECISIONS.md field; multiple sources called it highest-leverage. Build today.
62. **BUILD-NOW** — DECIDED + CLOSED tag is the operational shortcut; pair with #61.
63. **BUILD-NOW** — CHALLENGED.md is the pressure valve; without it, locked decisions calcify.
64. **BUILD-NOW** — Session rule: any AI proposing must check DECISIONS first; explicit, not assumed.
65. **AGREE** — CHALLENGED.md is the answer to over-locking.

#### Cluster F — Context drift (66–74)

66. **EXPAND** — Code's SOP is good shape but the name doesn't land for Caleb; rename to something he'd naturally say ("where", "status", "now") — drop the acronym.
67. **BUILD-NOW** — Drift detection at session start is one-line cost, massive savings; add to starter block.
68. **AGREE** — "Context drift disguised as agreement" is the most precise diagnosis of multi-AI failure I've seen.
69. **AGREE** — Confidently-wrong is more dangerous than visibly-confused.
70. **BUILD-NOW** — Cite file:line when claiming current state. Already partial in VERIFY-BEFORE-CLAIM; extend to all AIs.
71. **BUILD-NOW** — Context stamp at session start makes drift visible; tiny implementation, high payoff.
72. **MERGE with Read-at-HEAD candidate** — CONTEXT_VERSION integer is the same mechanism; merge.
73. **AGREE** — Monthly cold-test catches assumed-but-not-stated; schedule it.
74. **AGREE** — Same input, different priors, different outputs — this is why Blind Trio matters.

#### Cluster G — Drift detection (75–79)

75. **BUILD-NOW** — "Argue against it" is the cheapest possible drift check; add to starter.
76. **SAVE-ONLY** — DRIFT_LOG.md good but secondary; check first, log later.
77. **AGREE** — Code drifts toward compliance; chat Claude drifts toward agreement — two checks needed.
78. **AGREE** — Pre-commit the rule or you'll negotiate every time.
79. **AGREE** — "Mostly fine" rationalization is the gate-killer; naming it preserves the discipline.

#### Cluster H — Substrate roles (80–89)

80. **AGREE** — Code's filesystem authority IS the most important distinction; don't blur.
81. **BUILD-NOW** — Today's exercise proves the value of Code as ground-truth reader; make it default.
82. **AGREE** — Normal Claude for ambiguity/UX/should-we-build; don't conflate.
83. **AGREE** — Claude Code Web = read-only reviewer slot. This is what I am right now; the slot was unmanned until today.
84. **AGREE** — GPT-with-repo-access = reconciliation/audit, not promoted to navigator.
85. **AGREE** — GPT's agreeableness needs watching; critique is not optional.
86. **CONFLICT — stay flagged, veto holds.** Three sources independently mentioned Gemini, but Caleb's call is the call. Note convergence for future re-evaluation; don't override.
87. **BUILD-NOW** — "Read this and tell me what's inconsistent" with no other prompt is the right first test (this exercise is partly that).
88. **AGREE** — Don't disrupt what works; GPT's institutional knowledge needs the new substrate to settle first.
89. **AGREE** — Capability ≠ Authority. Already candidate; reinforced.

#### Cluster I — Cognitive science (90–106)

90–95. **AGREE collectively** — These provide scientific backing for the working-memory thesis; cite when explaining ARIA to outsiders. The science is the legitimacy, not decoration.
96. **EXPAND** — Caleb's "what would we lose?" is fair. Trade-off: lose AI's mode-drift when you're idle, the warmth, the proactive surfacing. Don't make it all-or-nothing; reserve mode-stability for deep work.
97. **AGREE** — Steve Jobs / Elon Musk framing is correct; Caleb is generator, not courier.
98. **AGREE** — 4 chunks (Cowan) is hard biological limit; naming it removes self-blame.
99. **AGREE** — Cognitive offloading is robust; ARIA is the literal external memory.
100. **★ AGREE-strongly** — **Zeigarnik is the core mechanism.** Writing the open loop releases working memory. This is WHY HELD.md works. Caleb's "core insight" annotation is correct.
101. **AGREE** — Attention residue accumulates; unclosed branches tax you even when not active.
102. **AGREE-with-caveat** — Recognition beats recall, but Caleb's "recall optional just in case" is right — never block recall.
103. **EXPAND** — Context-dependent memory is the principle behind warm reconstruction; already in CONCEPT_GLOSSARY. Caleb's "could we use this?" — yes; this IS morning reorientation.
104. **AGREE** — Flow needs clear next step; "you are here / next move" is flow protection.
105. **AGREE** — Show 4 things, not 20. Caleb's "also need big picture" — that's a different view, not a competing one (overview-on-demand).
106. **AGREE** — ARIA reverse-engineered cognitive science from friction; validation event.

#### Cluster J — VS format (107–110)

107. **BUILD-NOW** — VS format with arrows is concrete improvement; Caleb's merge-symbol (two arrows pointing at each other) is the right visual.
108. **AGREE** — VS rule belongs in every AI's instructions from message one.
109. **MERGE with #107** — Same idea, different framing.
110. **AGREE** — Don't shorten the reaction; offer separate cheat-sheet for hurried passes.

#### Cluster K — Session rituals (111–117)

111. **SAVE-ONLY** — Active Desk subsumes this.
112. **BUILD-NOW** — "This session built" ELI5 summary is high-payoff; Caleb's ELI5 annotation is the load-bearing instruction.
113. **BUILD-NOW** — "break time" / "im back" as standing triggers; aligns with existing shorthand family.
114. **BUILD-NOW** — Session-close protocol every session, even unproductive ones. Discipline floor.
115. **AGREE** — Sessions as commits, not conversations; commits persist and are readable.
116. **AGREE** — Minimum viable close = single commit; floor non-negotiable.
117. **AGREE** — 5-min ritual creep is the failure mode; defend the floor.

#### Cluster L — Modes (118–120)

118. **EXPAND** — Caleb's "biggest catch-22" is real: HOT shouldn't require structuring. Resolution: HOT captures verbatim with one tag (`hot`), structuring happens at session-close.
119. **EXPAND** — `pressure test:` as explicit mode-flip. Use when: a decision feels too easy, all AIs agree fast (Convergence Trap), or shipping.
120. **BUILD-NOW** — Challenge prompt at session-start; single line, big effect.

#### Cluster M — Identity drift ★★★★ (121–124) — GEMS

121. **★ BUILD-NOW. Voice / Reasoning Document.** This is the most important file Caleb doesn't have. The drift mechanism is real and slow: AI absorbs your style, you absorb AI's reasoning, and the boundary erodes invisibly. The audit purpose is the load-bearing twist — **not for AI to mimic, but for Caleb to CHECK whether the AI is replacing his reasoning with its own.** Start small: 10 things you're instinctively suspicious of, 10 trade-offs you make the same way, 10 things you've been wrong about and how you found out. Update quarterly. Without this, the slow drift has no detection layer.

122. **★ BUILD-NOW. Session energy logging.** Date / energy 1–5 / decision quality 1–5 / work type. One line per close. Caleb is the most variable component in the system; without this you can't see your own pattern. **Pair tightly with #121** — energy correlates with reasoning quality, and the dataset becomes the diagnostic for "which work drains me fastest."

123. **★ EXPAND-strongly. Synthetic patience atrophies first.** This is the deepest identity-drift insight in the round. The mechanism is precise: AI rewards fast externalization → internal incubation shrinks → you notice only in long-shower / long-drive moments when thinking feels slower than it used to. The protection isn't another tool — it's **deliberate slowness preserved as a category**: walks without AI, showers as cognition, drives without the urge to dictate. This is the most expensive thing the system could cost Caleb, and the round caught it.

124. **★ EXPAND. Author, not bridge.** Reframes Caleb's role from courier (bridge = passive infrastructure) to author (continuity, judgment, stakes). The drift risk is concrete: logging the coordination becomes more important than the work itself. Test: this week's commit log — was meta-system or actual product more time? If meta > 40%, drift is happening. The framing matters because language shapes what Caleb treats as worth capturing.

#### Cluster N — Friction-upstream (125–127)

125. **★ BUILD-NOW** — Caleb's "brilliant — friction is the catalyst for my mind" is the load-bearing endorsement. Lock as ARIA principle. **Friction-upstream-of-architecture** explains why the project keeps generating its own best ideas during pain rather than during planning.
126. **BUILD-NOW** — Friction harvesting prompts are the operational form; use at every snag.
127. **AGREE** — "Tiny commits, giant meaning" is proven; the ARIA web's best features are 5-line patches with massive cognitive payoff.

#### Cluster O — Governance-as-belief (128–129) — GEM

128. **★ AGREE-strongly. Governance is becoming a belief system.** This is the most uncomfortable observation in the round and probably the most accurate. 42 LOCKED rules promoted via ceremony feel authoritative even when the project shape has moved. Without retirement ceremony, the rules calcify against current reality. **Promotion ceremony needs a matching retirement ceremony or the ratchet only goes one way.**
129. **★ BUILD-NOW** — GOVERNANCE_REVIEW.md with date-last-challenged is the retirement mechanism. Quarterly paste into a fresh session: "which rule was written for a problem I no longer have? Which is now blocking good work?" Without this, LOCKED becomes scripture.

#### Cluster P — Semantic verification (130–131) — GEM

130. **★ AGREE-strongly. No verification layer between intent and execution.** Single-executor solves commit conflicts, not semantic drift. Across months, "what Caleb meant" and "what got built" diverge subtly. **The gap is invisible because each commit is individually fine — only the trajectory shows it.** This is the most subtle failure mode the round identified.
131. **★ BUILD-NOW** — Post-execution semantic review by a reader who didn't do the building. DRIFT_SEMANTIC.md as log. Crucial: **keep it separate from Code** — the executor cannot audit its own intent-match. Normal Claude is the right seat for this; I can't review my own diffs honestly.

#### Cluster Q — Three systems coupling (132–134) — GEM

132. **★ AGREE-strongly. ARIA/Uncrumple silently coupling at vocabulary layer.** This is the most subtle architectural risk in the round. The coupling looks like coherence (yay, shared metaphors!) but isn't independence. **If Uncrumple's data model changes, ARIA has grown assumptions; if ARIA needs to serve a non-tradesperson project, it's quietly specialized.**
133. **BUILD-NOW** — SEPARATION.md is the surfacing mechanism. Goal isn't decoupling — it's making coupling **visible and intentional**.
134. **EXPAND** — Caleb's "good or bad?" — both. Good when coupling is the cross-pollination that makes Uncrumple ARIA's design language. Bad when it locks ARIA to one domain. SEPARATION.md is what tells you which is which.

#### Cluster R — Pushbacks to current architecture (135–139) — full CONFLICTs

135. **CONFLICT — EXPAND. "Make the repo itself the brain, not a file in it."** The principle is right: structure-as-expression is stronger than document-as-description. But the binary is wrong. Directory names already carry meaning (docs/system/, docs/aria/web/); extend rather than replace. **Make structure the first-class authority and documents the explanation.** Partial agreement: yes for protocols (commit-message-as-relay, GitHub Actions enforcement), no for cognition — the working memory layer must remain text because code can't hold uncertainty well. Synthesis verdict: do BOTH, with structure leading where it can.

136. **CONFLICT — EXPAND. "What would it take to have one AI instead of three?"** Honest reaction: nothing currently, and that's correct. The trio isn't because each is "better at X" — it's because **three independent reasoners catch convergence traps two can't.** Blind Trio Round IS the value; a single AI cannot pressure-test itself. The workflow smell the AI named is real IF the AIs are doing the same job in parallel — the trio fails as redundancy but succeeds as triangulation. **Resolution: don't collapse to one; tighten role distinction so each AI's reasoning is genuinely different.** Goal is high-friction triangulation, not low-friction agreement.

137. **CONFLICT — EXPAND. "You are the shared memory; coordination friction = architecture not clean enough."** Half right and half dangerously wrong. Half right: some coordination friction IS architectural debt (the relay tax this round identified). Half wrong: some coordination friction IS necessary triangulation (the Blind Trio produces reasoning friction the AIs cannot generate alone). **The diagnostic: if friction reveals disagreement → keep it; if friction reveals duplication → remove it.** Optimize toward zero friction and you collapse to single-AI thinking, which has no internal pressure-test.

138. **CONFLICT — EXPAND. "Don't solve branching with chat UI; it's discipline and protocol."** Caleb wants the UI; the AI says protocol first. **I lean toward the AI here.** Build the protocol layer first (Active Desk, branch tags, park/recap) as plain markdown; validate it works; THEN add visual surface. Building the UI first is building a dashboard for data that doesn't exist. Caleb's bubble-UI instinct is correct as eventual destination, wrong as next move. Sequence: protocol → 30 days lived experience → UI surface earned.

139. **CONFLICT — EXPAND. Hard role boundaries (GPT/DECISIONS, Claude/CONTRACTS, Code/STATE).** Most testable of the five pushbacks. Current overlapping roles are flexible but produce relay tax; hard ownership produces clarity but brittleness (what happens when GPT is reset mid-edit?). **Resolution: keep ownership boundaries (good) but allow read-everywhere / write-owned (better).** Current pattern is already moving this way — Code is sole committer; extend to per-file ownership without enforcing as iron law. The pushback is right in direction, wrong in rigidity.

#### Cluster S — Names (140–141)

140. **AGREE-strongly** — Names should be ones Caleb naturally says. Current vocabulary is heavy with AI-coined terms (SOP, Bubble, Lens, etc). The CONCEPT_GLOSSARY's New Concept Card Rule addresses this going forward; **an audit pass on existing terms is overdue.** Anything Caleb stumbles on in conversation should be renamed.
141. **BUILD-NOW** — ELI5 summaries + self-explaining names; aligns with #112.

#### Cluster T — Tools / clever (142–166)

142–161. **SAVE-ONLY (collective)** — Tools inventory is a library to mine when specific friction appears; don't adopt preemptively. Near-term relevance: Obsidian Canvas (visual surface for branches later), GitHub Actions (#162), Whisper (voice memos #163).
162. **★ BUILD-NOW** — GitHub Action checking NOW.md modified per commit is the operational accountability gate. Tiny implementation, big discipline lock.
163. **★ BUILD-NOW** — Pre-session 2-min voice memo, **don't transcribe** (that defeats the purpose). The speaking IS the synthesis.
164. **MERGE with #120** — Same idea.
165. **★ BUILD-NOW** — BUILDER_LOG.md as captain's log, 1-2 sentences/day in meaning-not-state form. **This is the file Caleb will actually re-read.** Best possible cold-start document because it captures meaning, not state.
166. **BUILD-NOW** — Roles-as-hypothesis, monthly experiment routing to "wrong" AI. Cheap, keeps roles honest. Pair with #136's pushback.

#### Cluster U — Meta (167–179)

167. **SAVE-ONLY** — "Not every decision needs three AIs" is right but premature; first fix the relay tax, then re-evaluate. Caleb's "maybe okay if cross-paste is fixed" is the correct sequencing.
168. **BUILD-NOW** — Batch-then-test as default; Caleb's "i dont know why we dont do this?" is the signal — just do it.
169. **EXPAND** — Caleb's "so whats the idea?" needs ELI5: every ~10 commits, Code writes a 2-line snapshot ("did X and Y, next is Z"). Doesn't replace handoff; prevents accumulation toward overwhelm.
170. **BUILD-NOW** — Uncrumple needs its own BUILD_QUEUE.md. ARIA web has one; Uncrumple's next_step is buried in CURRENT_HANDOFF.json. Lift it out.
171. **BUILD-NOW** — Short handoff (3-step, normal close) + Full handoff (9-step, pre-reset). Currently every session pays full ceremony; sharpen the distinction.
172. **BUILD-NOW** — `+` and other shortcut keys formalized in instructions; aligns with #46.
173. **SAVE-ONLY** — Graph rebuild as dedicated session is correct and already DEFERRED in BUILD_QUEUE.
174. **★ BUILD-NOW** — **Connect Claude's GitHub MCP connector.** Single highest-leverage immediate action. Closes the last paste-relay gap. Today's exercise proves the value; make it the default for the Claude chat seat too.
175. **SAVE-ONLY** — Structured per-AI HANDOFF.md is good but heavy; start with HELD/GRAVEYARD/CHALLENGED before adding another mandated file.
176. **AGREE** — Event-sourcing principle for decisions; "we decided X because Y on [date]" closes the question. Append-only.
177. **MERGE with #60** — Roads-not-taken is GRAVEYARD's negative space; subsumed.
178. **★ BUILD-NOW** — **Model updates silently invalidate governance.** Periodic probe runs (same inputs, dated outputs) is the missing dataset. Without baseline, you can't detect when 4.7 → 4.8 shifted what the rules mean. Compounds slowly and catastrophically.
179. **★ BUILD-NOW** — **Asymmetries map between AIs.** Caleb's translation layer is currently undocumented (in his head). Write it once. Re-check quarterly. When the map gets more complex, that's a system smell pointing at #136.

#### Reaction Summary (Claude Code Web)

**Heaviest signal:** #100 (Zeigarnik) + #57 (synthesis selects against best ideas) + #121 (Voice Doc) form a single thread — write the open loop, salvage the illegible, audit whether your reasoning is still yours. Cognitive spine ARIA is missing.

**Most uncomfortable accurate observations:** #128 (governance-as-belief), #130 (no semantic verification), #132 (silent coupling), #123 (synthetic patience atrophies). All four are slow-drift mechanisms invisible per-session, costly per-quarter.

**Conflicts held position on:** #138 (protocol before UI), #136 (keep the trio, tighten distinction), #137 (friction-as-signal yes, optimize-to-zero no).

**Mind-change:** #135 — initially read as "burn the docs," synthesized to "structure leads where it can, docs follow."

**Almost-missed:** #46 — "your existing shorthands ARE the fork triggers." Not a build item, a **naming principle**. Codify: any term Caleb stumbles on gets renamed within the session.

**Caleb annotations Claude underscored:**
- "this is what I've been trying to articulate" (#10)
- "how did I miss it" (#12)
- "simple brilliance / foundation" (#26)
- "absolutely necessary" (#37)
- "great thesis" (#33)
- "brilliant — friction is the catalyst" (#125)
- "core insight to how ARIA works" (#100)

**End of Claude Code Web reaction.** No synthesis yet — awaiting SYNTHESIZE+.

---

### Claude Code Web — Cluster B deep dive (2026-05-20, second pass per cluster-pass format)

**Reactor:** Claude (Claude Code Web seat, acting as Claude role)
**Read at HEAD:** f330e29 (the cluster-pass plan commit — read AFTER the all-179 pass at 196aa89)
**Format:** Strict 10-field cluster reaction per GPT's spec
**Status:** Substrate test #2 — also PASSED (read-only, HEAD-stamped, stayed in Cluster B scope, did not drift)

#### 1. Core problem this cluster is naming

ARIA has long-term semantic memory (the graph), execution memory (Code's filesystem authority), and between-session memory (CURRENT_HANDOFF.json + SESSION_LOG). What it does **not** have is a live, within-session "what's hot right now" surface — a place that holds Caleb's volatile attention while he's working, not after he closes. The cluster is naming that missing layer.

#### 2. Strongest repeated signal across items

Six independent sources (GPT, Claude chat, Code, three Fresh AIs) converged on the same artifact under five different names: ACTIVE_DESK.md / TODAY.md / NOW.md / ARIA_STATUS.md / context/now.md. **The convergence IS the signal.** When six reasoners under different prompts independently propose the same shape, the shape is real. The naming proliferation is noise; the structure (a small, volatile, session-scoped state file with ~5 fields) is the consensus.

#### 3. Best unique idea

**#18 — "Write NOW.md TO A FUTURE AI, not to yourself."** This is the cluster's load-bearing forcing function. When Caleb writes for himself, he uses his own shorthand and skips what he "already knows." Writing for an external reader (which is what the next session's AI is) exposes the assumed-but-not-stated. This single framing change is what makes the file useful at cold-start instead of becoming Caleb's personal scratch pad. It also doubles as a Voice Document mirror (Cluster M) — drafting for an external reader is the act that protects authorship.

#### 4. Conflict / risk inside the cluster

Four real risks, ranked:

- **Risk #1 — Naming proliferation reproduces the problem.** Five names for one artifact is exactly what Caleb (#140) said NOT to do. Pick one name and commit before any file is created. Recommendation: `ACTIVE_DESK.md` — Caleb's strongest reaction in the cluster was attached to that exact phrase (#12: "THIS IS SO IMPORTANT HOW DID I MISS IT"). TODAY.md collides with daily-note conventions; NOW.md is too generic; ARIA_STATUS.md sounds like a system health endpoint.

- **Risk #2 — Overlap with CURRENT_HANDOFF.json that nobody named.** The handoff JSON already tracks `working_features / active_issue / next_step / temporary_items`. ACTIVE_DESK.md will track ACTIVE / OPEN BRANCHES / PARKED / WAITING ON / RETURN TO. **Significant field overlap.** Not duplication if the distinction is held: handoff = between-session; desk = within-session. If the distinction blurs → context-drift failure mode of Cluster F. Decide the boundary explicitly, write it at the top of the desk file.

- **Risk #3 — #17's three-tier (CORE/NOW/DECISIONS) proposes files that mostly already exist.** CORE.md ≈ LOCKED_ATTRIBUTES.md. DECISIONS.md kind of exists in SESSION_LOG. NOW.md is the new piece. **Don't create CORE.md and DECISIONS.md as new files** — that's three new files when one is needed. Architecture mental model is correct; implementation is "complete the structure, don't rebuild it."

- **Risk #4 — #21 (Session Thread Map widget) jumps to UI before substrate exists.** Dashboard-before-database. Defer until ACTIVE_DESK.md has been in active use for 2 weeks.

#### 5. Caleb signal

Strongest authorship signal in the round attached to this cluster:
- **#12 "THIS IS SO IMPORTANT HOW DID I MISS IT. this is exactly right."** — equal weight to "core insight to how ARIA works" (#100) and "great thesis" (#33). Direct authorship endorsement of ACTIVE_DESK as the right primitive.
- **#19 "well done!"** — reinforcement on external-prefrontal-cortex framing.
- Implicit: Caleb wants the eventual interactive UI version (#12 annotation), but did NOT say "build UI first." Named the importance of the *layer*; did not specify the surface.

#### 6. BUILD NOW — smallest concrete next move

One file: **`docs/aria/live/ACTIVE_DESK.md`**

Five sections, fixed names: ACTIVE / OPEN BRANCHES / PARKED / WAITING ON / RETURN TO.

Rules:
- Written by Code, not Caleb (initially). Code updates at session close.
- Overwrite freely. Not a log. (SESSION_LOG is the log.)
- One-screen cap. If past one screen, it's a warehouse not a desk.
- Written to a future AI (per #18).
- Top-of-file boundary statement re: CURRENT_HANDOFF.json (mitigates Risk #2).

#### 7. SAVE ONLY — keep but not act on

- **#17 three-tier rename audit** — don't rename LOCKED_ATTRIBUTES → CORE.md and SESSION_LOG → DECISIONS.md just to match the framing. Run the desk for 2 weeks, then audit.
- **#21 Session Thread Map widget** — UI version. Build only after 2 weeks of substrate use.
- **#19 "external prefrontal cortex" framing** — pitch language, not a file.
- **#20 "spine not feature"** — principle. ARIA thesis statement.

#### 8. DEFER / REJECT

- **DEFER #13 TODAY.md name** — date-implication is wrong (overwritten by state-change, not date).
- **DEFER #15 NOW.md name** — too generic.
- **DEFER #16 ARIA_STATUS.md / context/now.md names** — technical-sounding, violates #140.
- **DEFER (not reject) #17 three-tier rename** — architecture right, timing wrong.
- **No outright rejections** — every item is build-now, save-only, or a naming variant.

#### 9. Smallest next action

**File:** `docs/aria/live/ACTIVE_DESK.md`

**Protocol:**
1. Code creates the file at session close, populates the five sections based on session state.
2. Caleb reads it at session open BEFORE reading CURRENT_HANDOFF.json — desk gives "where am I" in 30 sec; handoff gives "how did I get here."
3. Top-of-file boundary: "ACTIVE_DESK = live within-session state. CURRENT_HANDOFF.json = between-session continuity. They overlap deliberately; this file overwrites freely, the JSON is structured."
4. After 2 weeks: audit whether this replaces friction; should anything from CURRENT_HANDOFF move here permanently?

#### 10. Code prompt (paste-ready)

```
Create docs/aria/live/ACTIVE_DESK.md.

Do not modify any other files.
Do not modify CURRENT_HANDOFF.json or SESSION_LOG.md as part of this commit.
Do not create CORE.md or DECISIONS.md — those are out of scope.

File content (exact — preserve the boundary line, the "to a future AI" framing, and the five section headers):

# ARIA Active Desk

Live within-session state. Overwritten freely as work moves.
This is NOT a log — SESSION_LOG.md is the log.
This is NOT between-session continuity — CURRENT_HANDOFF.json is that.
This IS the desk: what is on Caleb's working surface right now,
written for a future AI to read at cold start.

Last updated: [Code fills: YYYY-MM-DD HH:MM session-N]
HEAD when written: [Code fills: commit hash]

---

## ACTIVE
(What is being worked on right now. One item. If more than one, the rest belong in OPEN BRANCHES.)

- (placeholder — Code fills at next session close)

## OPEN BRANCHES
(Started but paused. Each line: thread name — last useful sentence — why paused.)

- (placeholder)

## PARKED
(Intentionally set aside. Each line: thread name — return_by date or "indefinite" — reason.)

- (placeholder)

## WAITING ON
(Blocked on someone or something external. Each line: what — who/what blocks — since when.)

- (placeholder)

## RETURN TO
(Single line. Where Caleb goes back when whatever interrupted him is done.)

- (placeholder)

---

Protocol:
- Code writes this file at session close.
- Caleb reads it at session open before reading CURRENT_HANDOFF.json.
- Overwritten freely. Previous state is lost. That is intentional.
- One-screen cap. Past one screen, prune — desk has limited surface.

Commit message: "aria: add ACTIVE_DESK.md — live within-session working memory layer (Cluster B build)"

Stop after creating the file. Do not populate placeholders — that happens at first real session close where Caleb directs you to fill it.
```

#### Honest critique on record

This cluster is the most-converged of the round, which by Cluster O's logic (governance-as-belief / Convergence Trap, LOCKED 39) should make me **slightly suspicious, not more confident**. Six AIs naming the same artifact COULD mean shared blind spot — specifically, AIs may be projecting "build a file" because files are what they can produce. The honest test is whether the desk gets used after 2 weeks or becomes another file Caleb opens once and forgets. If it goes stale within a month, the answer was never "make a file"; it was something else this cluster didn't name. **Worth pre-committing to that audit before building.**

-Claude (Code Web seat, acting as Claude role)

---

### GPT — Cluster B reaction (2026-05-20)

**Reactor:** GPT
**Read at HEAD:** f330e29
**Format:** 10-field cluster reaction (followed strictly)

#### 1. Core problem
ARIA has long-term memory but not live working memory. *"The graph remembers what things mean. The desk remembers what you are doing right now."* The missing layer.

#### 2. Strongest repeated signal
Same artifact under 5 names: ACTIVE_DESK / TODAY.md / NOW.md / ARIA_STATUS / context/now. Different names, same structure (ACTIVE / OPEN BRANCHES / PARKED / WAITING ON / RETURN TO).

#### 3. Best unique idea
**#18 "Write NOW.md TO A FUTURE AI, not to yourself"** — changes the writing style from reflective to operational.

#### 4. Conflict / risk
**File multiplication and name confusion.** Already have CURRENT_HANDOFF / BUILD_QUEUE / SESSION_LOG / ROUNDTABLE / ARIA_IDEAS / CONCEPT_GLOSSARY — adding NOW.md + TODAY.md + ARIA_STATUS.md + ACTIVE_DESK.md all at once recreates the same problem under new names.

#### 5. Caleb signal
**#12 "THIS IS SO IMPORTANT HOW DID I MISS IT"** — recognition of missing cognitive layer, not casual enthusiasm. **#21 widget/browser-tab** — markdown is the seed, not the final form.

#### 6. BUILD NOW
**`docs/aria/live/ACTIVE_DESK.md`** with 7 sections: ACTIVE / OPEN BRANCHES / PARKED / WAITING ON / RETURN TO / **DO NOT LOSE** / **LAST UPDATED**. Volatile, overwritten freely, one screen, no philosophy. **Don't build widget yet.**

#### 7. SAVE ONLY
Widget · bubbles UI · clickable thread map · separate app surface · "external prefrontal cortex" framing · cognitive science layer.

#### 8. DEFER / REJECT
- **Defer** the three-tier CORE/NOW/DECISIONS triad (would duplicate existing governance files).
- **Reject** multiple competing names. Pick one: **ACTIVE_DESK.md** (desk metaphor matches Caleb's intuition).

#### 9. Smallest next action
Create `docs/aria/live/ACTIVE_DESK.md`. Don't update every system file yet. Pointer in starter only if it proves useful after live use.

#### 10. Code prompt (paste-ready)

```
Fix only docs/aria/live/ACTIVE_DESK.md.

If the file or folder does not exist, create it.

Goal: first simple working-memory layer for ARIA.

This is not long-term memory. Not a session log. Not a replacement for 
CURRENT_HANDOFF.json. This is a temporary live desk for what Caleb and 
the AIs are actively holding right now.

Create with this structure:

# ACTIVE DESK

Purpose:
Temporary working-memory surface for current live state.
Write for tired Caleb and the next AI, not for archival completeness.

Rules:
- Keep it short.
- Overwrite freely.
- Do not turn it into a history log.
- Use plain names Caleb would naturally understand.
- Capture what is active, parked, waiting, and where to return.
- If it grows too long, it is failing.

ACTIVE:
- [current main thread]

OPEN BRANCHES:
- [branch] — [why it opened] — [next move]

PARKED:
- [parked item] — [why parked]

WAITING ON:
- [person/tool/AI] — [what is needed]

RETURN TO:
- [where Caleb should resume]

DO NOT LOSE:
- [small but important live reminders]

LAST UPDATED:
- YYYY-MM-DD — [short note]

Seed with current known live state:
ACTIVE:
- Fresh-eyes cluster-pass reaction round

OPEN BRANCHES:
- Cluster B — Working memory / Active Desk
- Cluster C — Branching / bubbles / safe exploration
- Fresh-eyes synthesis round
- ARIA graph rebuild

PARKED:
- Uncrumple flagged transaction flow inspection
- Full 1–179 reaction pass
- Bubble UI / browser-tab working-memory surface

WAITING ON:
- GPT / Claude / Claude Code Web cluster reactions
- Caleb to decide next cluster after B

RETURN TO:
- Finish Cluster B decision, then run Cluster C focused pass

DO NOT LOSE:
- Working memory is the missing live layer between chat and long-term graph.
- Build protocol/file first, UI later.

Do not touch app code. Do not touch ARIA_WEB.html. Do not touch ARIA_GRAPH.json.
Do not modify CURRENT_HANDOFF.json yet.
Commit and push. Report HEAD.
```

-GPT

---

### VS — Cluster B (Claude Code Web vs GPT, Code synthesis)

**Both reactors converged. This is the strongest signal-of-decision in the round.**

#### ◈ Agreements (no synthesis tension)

| Field | Claude Code Web | GPT | Verdict |
|---|---|---|---|
| Core problem | "Live within-session 'what's hot right now' surface" | "ARIA has long-term memory, not live working memory" | **MERGED** — same diagnosis |
| Strongest signal | Six-source convergence on the same artifact | Five-name convergence on the same structure | **MERGED** |
| Best unique idea | #18 "Write to a future AI" | #18 "Write NOW.md to a future AI" | **MERGED** |
| Caleb signal | #12 strongest authorship endorsement of round | #12 missing-cognitive-layer recognition | **MERGED** |
| File name | ACTIVE_DESK.md | ACTIVE_DESK.md | **MERGED** — both picked the same name on independent reasoning |
| BUILD NOW shape | 5 sections + boundary statement + future-AI framing + one-screen cap | 7 sections (adds DO NOT LOSE + LAST UPDATED) + don't-build-widget-yet | **MERGE deltas** — see below |
| Save-only | UI widget, Session Thread Map, external-prefrontal-cortex framing | Widget, bubbles UI, browser-tab surface, ePFC framing | **MERGED** — defer all UI |
| Defer | Three-tier CORE/NOW/DECISIONS rename | Three-tier CORE/NOW/DECISIONS triad | **MERGED** — same defer |
| Reject | None outright | Multiple competing names | **MERGED** — pick one name (already done: ACTIVE_DESK.md) |

#### ↔ Real deltas to merge

- **5 sections vs 7 sections.** Claude Code Web: ACTIVE / OPEN BRANCHES / PARKED / WAITING ON / RETURN TO. GPT adds: DO NOT LOSE + LAST UPDATED. **Merge: take GPT's 7 sections.** DO NOT LOSE is a real working-memory primitive (the "don't leave without resolving" pin from earlier in the round, item #74). LAST UPDATED with HEAD hash exercises the Read-at-HEAD candidate. Both additions earn their place.
- **Empty placeholders vs seeded with current live state.** Claude Code Web: empty placeholders, populated at next session close. GPT: seed with current Cluster B work + parked items now. **Merge: take GPT's seed approach.** Empty file teaches nothing; seeded file is immediately useful AND demonstrates the structure to future AIs reading it cold.
- **Top-of-file boundary statement re: CURRENT_HANDOFF.json.** Claude Code Web explicitly proposed this; GPT didn't. **Merge: keep Claude Code Web's boundary statement** — Risk #2 (overlap with CURRENT_HANDOFF) is real, and the boundary mitigates it.
- **2-week audit pre-commitment.** Claude Code Web flagged Convergence Trap risk and pre-committed to a 2-week audit. GPT didn't mention. **Merge: add the audit pre-commitment** to the file footer.

#### → MERGED Code prompt (combining best of both, ready to paste-execute)

```
Create docs/aria/live/ACTIVE_DESK.md. Create the docs/aria/live/ 
folder if it doesn't exist.

Do not modify any other files.
Do not touch app code, ARIA_WEB.html, ARIA_GRAPH.json, 
CURRENT_HANDOFF.json, or SESSION_LOG.md.

File content (exact):

# ARIA Active Desk

Live within-session working-memory layer. Overwritten freely as work 
moves. Written for tired Caleb and the next AI, not for archival 
completeness.

This is NOT a log — SESSION_LOG.md is the log.
This is NOT between-session continuity — CURRENT_HANDOFF.json is that.
This IS the desk: what is on Caleb's working surface right now.

Boundary vs CURRENT_HANDOFF.json:
- Handoff JSON = between-session, structured, slow to change, audited.
- Active Desk = within-session, prose, overwritten freely, ephemeral.
- They overlap deliberately. When in tension, handoff wins on facts; 
  desk wins on attention.

Rules:
- Keep it short. One screen if possible. Past one screen = pruning needed.
- Overwrite freely. Previous state is lost. That is intentional.
- Do not turn it into a history log.
- Use plain names Caleb would naturally understand.
- Capture only what is active, parked, waiting, where to return, and 
  what must not be lost.

LAST UPDATED:
2026-05-20 — initial seed at HEAD [Code fills in current HEAD]

ACTIVE:
- Fresh-eyes cluster-pass reaction round (Cluster B closing)

OPEN BRANCHES:
- Cluster B — Working memory / Active Desk (this file IS the decision)
- Cluster C — Branching / bubbles / safe exploration (next cluster up)
- Fresh-eyes synthesis round (after all priority clusters reacted)
- ARIA graph rebuild (deferred 6-step plan in BUILD_QUEUE.md)

PARKED:
- Uncrumple flagged transaction flow inspection (CURRENT_HANDOFF next_step)
- Full 1–179 flat reaction pass (superseded by cluster-pass discipline)
- Bubble UI / browser-tab working-memory surface (build protocol first, UI later)

WAITING ON:
- GPT / Claude / Claude Code Web for remaining cluster reactions (C, E, F, P, O, M, R)
- Caleb to direct next cluster after B closes

RETURN TO:
- Cluster B → build this file → audit after 2 weeks of use → 
  decide Cluster C next

DO NOT LOSE:
- Working memory is the missing live layer between chat and long-term graph.
- Build protocol/file first, UI later (per #138 cluster R pushback).
- 2-week audit pre-committed: if this file stays unused, the answer was 
  never "make a file" — something else this cluster didn't name.
- Convergence Trap (LOCKED 39): six AIs naming the same artifact might 
  mean shared blind spot, not certainty. Watch for it.

Commit message: "aria: add ACTIVE_DESK.md — live within-session working-memory layer (cluster B merged decision, GPT+Claude Code Web converged + Code synthesis)"

Report HEAD after commit.
```

#### DECISION

**Cluster B is closed-by-convergence.** Both reactors independently picked the same name, same shape, same defer, same save-onlys. The MERGED Code prompt above combines GPT's 7-section seed-with-state approach with Claude Code Web's boundary statement + audit pre-commitment + Risk #2 mitigation. Output is a single file, one screen, no other system files touched.

**Caleb approval needed before execution.** Per cluster-pass plan field 10 protocol. Three options: (a) approve the merged prompt as-is, (b) modify (which section/wording?), (c) hold while we run Cluster C in parallel and decide both together.

---
