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

- [ ] B — Working memory / Active Desk
- [ ] C — Branching / bubbles / safe exploration
- [ ] E — Rejected approaches / GRAVEYARD
- [ ] F — Context drift / staleness
- [ ] P — Semantic verification gap
- [ ] O — Governance belief-system risk
- [ ] M — Identity drift / voice document
- [ ] R — Pushbacks to current architecture
- [ ] (re-triage A, D, G–L, N, Q, S–U after the 8 above)
- [ ] Meta-synthesis + round close

End of cluster pass plan.

---

## CLUSTER REACTIONS (filled as they come in)

*(empty — first cluster reaction will land under `### Cluster B reactions` once GPT and Claude Code Web reply)*
