# PORTABLE_PRIMITIVES.md — ARIA-tested patterns for any new project

For AIs joining a new project Caleb's running (LoadBlock, future apps, etc.). These are primitives that emerged in ARIA work and have already prevented real failures. Each one is given as a *simple idea* — not a copy-paste prescription. Use the idea if it fits your project. Adapt it. Or come up with something better. Caleb explicitly invited remix.

Read this file at session start before proposing architecture or tooling. Surface the primitives by name when relevant ("this could use the Junk Drawer pattern" / "we're about to hit the Convergence Trap").

---

## Tier 1 — port from day 1 (low-effort, universal value)

### Rules must live in the repo, not the chat
**Simple idea:** Rules that exist only in chat evaporate at the next session boundary. If a coordination convention matters, write it into a file the AI reads at session-start. Chat memory is not infrastructure.
**When to use:** Any time you say "from now on, do X" or establish a coordination convention with an AI (or trio).
**How to apply:** Write into CLAUDE.md, a role file, or a referenced doc that's in the session-start grounding list. If the rule isn't in a file an AI will read on first message of a new session, it doesn't exist.
**Why it works:** ARIA used this implicitly for ~40 LOCKED rules over months but never named the principle. LoadBlock's Reed and Dex independently surfaced it on day 2 of their trio adoption — both AIs catching that four coordination updates we'd just agreed to in chat would evaporate at next session boundary unless committed. The naming makes the discipline teachable to new projects from day 1. This is the meta-foundation the other primitives stand on — they all assume rules persist somewhere; this is what makes that true.

### Pitch file with "what it's NOT" line
**Simple idea:** One page. What the project is / who it's for / what problem it solves / **what it's deliberately NOT**. The "NOT" line is the scope-creep guard.
**When to use:** Day 1 of any new project, before any code.
**How to apply:** Write before writing code. Re-read whenever an AI suggests a feature — does it match what the project IS, or has it drifted into what the project NOT.
**Why it works:** AIs (and humans) drift toward "let's also add X" creep. The explicit NOT line gives Caleb a clean push-back tool.

### One AI Committer (Only One Executor)
**Simple idea:** Only ONE AI commits to the repo. Everyone else read-only or advisory.
**When to use:** Always. Even on solo-AI projects, as preparation for if/when more AIs join.
**How to apply:** Designate the committer explicitly (typically the local Claude Code in PowerShell). Other AIs draft, propose, review — never `git commit`.
**Why it works:** Multiple committers = race conditions, merge conflicts, "who broke what" debugging hell. One committer = one history, one truth.

### Caleb-natural naming
**Simple idea:** Use words Caleb would naturally say out loud. AI-coined jargon = the failure mode.
**When to use:** Whenever naming anything — files, functions, concepts, commands.
**How to apply:** When proposing a name, ask "would Caleb naturally say this?" If unsure, propose 2-3 alternatives and let Caleb pick. If Caleb pushes back ("doesn't sound right to me"), don't argue — pick a different word.
**Why it works:** Names Caleb doesn't naturally say get forgotten, misused, or abandoned. The biggest single ARIA win this week was renaming "GRAVEYARD" (AI-coined) to "Junk Drawer" (Caleb-natural).

### Signature rule
**Simple idea:** Every AI response signs with `-<Name> [r<N>]` at the end. No exceptions.
**When to use:** Always. Every response. Every phase.
**How to apply:** End every response with the signature. Reset response numbers at `/clear`. For casual chat outside a structured round, use `[c<N>]` instead of `[r<N>]`.
**Why it works:** Caleb cross-pastes responses between AIs. Without signatures, attribution is lost. Reed forgetting the signature 2-3 times this session is what made the rule mandatory.

---

## Tier 2 — port when friction shows up (don't preempt)

### Active Desk pattern
**Simple idea:** A single small file that tracks within-session state: what's active, paused, parked, queued, recently done.
**When to use:** When you notice "wait, what are we doing?" happening more than once.
**How to apply:** Create one file (Caleb-natural name like `ACTIVE_DESK.md` or whatever lands). Sections: ACTIVE / OPEN BRANCHES / PARKED / QUEUE / DONE / DO NOT LOSE. Code updates it; Caleb reads at session start.
**Why it works:** Working memory has limits (~4 chunks). Externalizing state frees Caleb's brain for actual thinking. Active Desk is the within-session anchor.

### Junk Drawer pattern (rejected approaches with "signal it's coming back" field)
**Simple idea:** A reference file for things you tried/considered and rejected. Each entry includes WHY it was rejected AND what re-emergence looks like (so when the same bad idea returns in new clothes, you catch it in paragraph 1).
**When to use:** First time you reject an approach explicitly. Don't preempt; let real rejections seed the file.
**How to apply:** Caleb-natural filename. Five fields per entry: name / rejected date / the idea / why it seemed right / why it's wrong / **signal it's coming back** / status. Forward-only — never required to backfill.
**Why it works:** AIs (especially fresh ones, new sessions, new models) re-propose rejected approaches confidently with better arguments. Without a rejection record, Caleb re-explores from scratch every time. The "signal it's coming back" field is the load-bearing detection tool.

### Read-at-HEAD discipline
**Simple idea:** Every AI stamps the commit hash it read at when claiming anything about repo state. If the hash is older than current HEAD, the AI's reading might be stale.
**When to use:** Anytime multiple AIs (or one AI across sessions) read repo files.
**How to apply:** AIs stamp `Read at HEAD <hash>` at the top of any analysis that depends on repo files. Code reminds them in prompts.
**Why it works:** This week GPT instructed Caleb to ship a patch that already shipped 5 min earlier, because GPT didn't stamp HEAD and didn't know the repo had moved. Stamps make staleness visible.

### Branch Cards + shorthand triggers
**Simple idea:** Caleb's existing vocabulary (sidequest, park, back, soc, pt) becomes the trigger system. Each trigger does a specific structured thing.
**When to use:** When session has multiple parallel threads and you're losing track.
**How to apply:**
- `park: [thing]` — pause current ACTIVE as a Branch Card, switch to [thing]
- `back to [name]` — restore a paused Branch Card as ACTIVE
- `sidequest` — like park but tagged as a detour
- `soc` — capture stream-of-consciousness idea WITHOUT changing ACTIVE
- `pt` / `pressure test` — Code switches to skeptical/critical mode
- `desk` — print current Active Desk state
- `later` / `q` / `queue` — concrete future task captured without changing ACTIVE
**Why it works:** Caleb already says these words. The triggers operationalize his natural language instead of forcing him to learn AI-coined commands.

### Done detection + checkbox ack
**Simple idea:** When something completes, Code auto-writes a plain-language summary to a DONE section with a `- [ ]` checkbox. Caleb reads, checks the box (Obsidian writes back to disk), Code detects `[x]` and archives.
**When to use:** When threads pile up and "is this done?" gets ambiguous.
**How to apply:** Code watches for completion cues ("we just finished," "moving on"), writes summary auto. Caleb's verification = the checkbox tick. Full record goes to SESSION_LOG; the desk entry rotates out.
**Why it works:** Closes the loop visibly. Caleb sees the done summary; AI gets the green light to archive. No verbal "is this done?" friction.

### Session-close discipline
**Simple idea:** Before stopping, commit + push + write one-line summary somewhere.
**When to use:** Every session. No exceptions.
**How to apply:** Code asks "wrap session?" Caleb confirms. Code commits whatever's done, pushes, writes one line to SESSION_LOG or commit message. Future-Caleb (or next session) picks up cleanly.
**Why it works:** The 5-minute close pays back 30+ minutes of "where were we" next session.

---

## Tier 3 — only if multi-AI (don't port to single-AI projects)

### Independent First, VS Second
**Simple idea:** When asking multiple AIs the same question, get independent blind answers FIRST. Never let any AI write a comparison/VS before others have actually responded.
**When to use:** Multi-AI rounds (when more than one AI is on the same project).
**How to apply:** First prompt = "answer independently, no comparison." Second prompt (after all answers in) = "now react to the others, MERGED/HELD/SWITCHED."
**Why it works:** AIs see "+" and want to write a comparison immediately. Caleb caught GPT doing this 2026-05-21. The rule prevents fake-comparison-with-imagined-other-AIs.

### Cross-React Always Required
**Simple idea:** Multi-AI rounds always go: (1) independent answers (2) cross-read + react (3) closing review if anything needs it (4) synthesize. Never collapse to one pass.
**When to use:** Every multi-AI round.
**How to apply:** Code defaults to all three phases. Don't ask "synthesize now or cross-react?" Assume cross-react. Only skip if Caleb explicitly says "skip cross-react."
**Why it works:** AIs build on each other's ideas in the second pass. Reed picked up Claude's Canvas insight in cross-read; Claude pulled back from its own Canvas idea. None of that happens without phase 2.

### Don't anchor cross-react AIs with the executor's picks
**Simple idea:** When AIs are about to cross-react (read each other's answers), the executor (Code) MUST NOT include its own "pick" or "lean" in files the AIs will see.
**When to use:** Multi-AI cross-react rounds.
**How to apply:** Code's analysis stays in chat to Caleb. Round files document AI reactions + Caleb's input only. Code's pick gets surfaced ONLY after cross-react closes.
**Why it works:** Anchoring biases reactions. The round's value comes from independent reasoning compounding through cross-read; Code's pick in the file shortcuts that.

### Verbatim quote authorization gate
**Simple idea:** Before any state-changing tool call (write a file, run a command, push), the AI must be able to quote the literal Caleb sentence that authorized this specific action. If it can't quote, it's not authorized.
**When to use:** Always for non-executor AIs (Reed-style read-only roles).
**How to apply:** AI checks: "did Caleb say in his last message to do this specific thing?" If not — stop. Caleb's recommendations and suggestions are not authorizations. The gap between "I suggest X" and "do X" is where role boundaries live.
**Why it works:** Reed's role violation 2026-05-20 was exactly the failure of this gate. The hardened REED_ROLE.md now includes it explicitly.

---

## Tier 4 — discipline awareness (mental, not file-based)

### Convergence Trap (LOCKED 39)
**Simple idea:** Fast unanimous agreement across AIs might be a real consensus OR a shared blind spot. Treat fast agreement as a signal to look harder, not a signal of certainty.
**When to use:** Whenever multiple AIs converge quickly on the same answer.
**How to apply:** When you notice convergence happening fast, ask: "what if this is a shared blind spot? what would prove it wrong?" Reed invoked this on the "single highest-leverage fix" claim during Cluster E — and was partly right.

### Caleb Signal Stays Verbatim (CANDIDATE rule — not LOCKED yet)
**Simple idea:** Don't compress Caleb's actual words into summaries before AIs react to them. The compression loses signal (emphasis, uncertainty, friction, exact phrasing).
**When to use:** Whenever Caleb's input is being relayed to other AIs.
**How to apply:** Quote Caleb verbatim. Preserve stars (`***`), exclamation, all-caps, repeated emphasis. Compressed `Caleb: [one line]` summaries are scan-aids only — never the primary signal.
**Why it works:** Caleb's reactions ARE the product signal. "This is too rigid" tells AIs more than "Caleb had concerns about rigidity" ever would.
**Status:** This is a CANDIDATE rule pending promotion in `docs/system/CANDIDATE_ATTRIBUTES.md` — extends the principle of LOCKED 27 (WORDING PRESERVATION RULE) to user-authored input. Not the same as LOCKED 27.

### Vibe coding traps (see docs/system/VIBE_CODING_TRAPS.md)
**Simple idea:** A list of 8 patterns AIs (or Caleb) fall into when building too fast: accepting code you don't understand, over-building, not running the code, premature abstractions, getting lost, "best practice" without justification, confident-wrong outputs, error masking.
**When to use:** Always — surface the trap by name when you notice it.
**How to apply:** Read `docs/system/VIBE_CODING_TRAPS.md` at session start. When you notice yourself or Caleb pattern-matching one, say so: "this is the over-building trap — should we slow down?"
**Why it works:** Naming the trap catches most of them. Caleb explicitly asked AIs to help catch his own drift, not just their own.

---

## How to use this file

**For LoadBlock's Claude (or any new-project AI):**
- Read this file at session start (after your project's pitch file).
- Use the Tier 1 primitives from day 1 — they're cheap and universal.
- Don't port Tier 2 preemptively. Port when the specific friction shows up.
- Tier 3 is only relevant if your project becomes multi-AI. Skip until then.
- Tier 4 is mental discipline — adopt as habit, no files needed.

**For Caleb:**
- Use this as your portable cheat sheet when starting any new project.
- Tell new AIs to read this file (and adapt where needed). They might come up with better versions of these primitives for their project's specific shape.
- Update this file when something new proves portable.

---

## Provenance

- 2026-05-22 — Created in response to Caleb's question *"could you give a list of all the things that i should go ahead and carry over and try to use with them even if the just simple idea around it so they know and who knows they might come up with something better."*
- All primitives drawn from real ARIA work with at least one validation event documented in `docs/system/CROSS_AI_NOTES.md` or `docs/system/CANDIDATE_ATTRIBUTES.md`.
- Caleb's invitation: AIs should remix, not just copy. If a project finds a better version of one of these primitives, surface it back so ARIA can learn.
