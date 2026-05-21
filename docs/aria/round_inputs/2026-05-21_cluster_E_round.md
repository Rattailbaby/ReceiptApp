# ROUND 2026-05-21 — Cluster E reaction (Rejected approaches / GRAVEYARD)

Round status: **INDEPENDENT REACTIONS LANDED — pending cross-react OR SYNTHESIZE+**

Cluster E packet sent to GPT and Reed at HEAD `7540f0b`. Packet at: `docs/aria/round_inputs/2026-05-19_cluster_E_packet.md`. Three independent reactions filed below verbatim per the Caleb Signal Stays Verbatim discipline.

---

## GPT [r2] — independent reaction

> **CLUSTER E REACTION (packet-driven)**
> Items: 60–65 + Cluster E-adjacent + verbatim primary sources
> Read at HEAD: `7540f0b`
> Reactor: GPT
>
> **1. Core problem this cluster is naming**
>
> Cluster E is naming **re-litigation debt**.
>
> Plain version:
> > We remember what won, but not what lost.
>
> That means future AIs, future Caleb, or new tools can keep re-opening dead ideas because the repo has no clean sentence saying:
> > We tried / considered this. It looked good because X. We rejected it because Y. If it comes back, it usually sounds like Z.
>
> This is not just a memory problem. It is a loop-prevention problem.
>
> **2. Strongest repeated signal across items**
>
> The repeated signal is: **Closed decisions need a visible "why not."**
>
> SESSION_LOG.md tracks what shipped. LOCKED_ATTRIBUTES.md tracks what became permanent. CANDIDATE_ATTRIBUTES.md has rejected space, but not enough structure. ACTIVE_DESK.md tracks what is alive now. None of them cleanly track: **approaches that looked tempting but should not be re-argued casually.**
>
> **3. Best unique idea**
>
> The best unique idea is the field: **The signal it is coming back.**
>
> Not just: "Rejected: multiple executors" — but: "Signal it is coming back: Any proposal that says 'let Reed just commit its own lane' or 'we can reconcile multiple writers later.'" That catches disguised repeats early.
>
> **4. Conflict or risk inside the cluster**
>
> The risk is overbuilding a rejection bureaucracy.
>
> Bad version: Create GRAVEYARD.md and spend three days retroactively writing every rejected idea ever. That would stall the build wave.
>
> Good version: Create the file now. Seed only live validation examples. Add future entries incrementally when a rejected approach resurfaces.
>
> The second risk is making decisions too rigid. The `CHALLENGED.md` idea is the right safety valve, but I would not create a separate `CHALLENGED.md` yet. Put a `Status:` field in the rejection file first: `rejected / rejected-for-now / superseded / challenge-open`. That handles legitimate reconsideration without another file.
>
> **5. Caleb signal**
>
> The anchoring Caleb line is:
> > "if we are missing this great point what else are we missing.? or are we missing it? id so what else"
>
> That reads to me as: Caleb is not blindly accepting the graveyard idea as final. He is asking whether this is part of a broader missing layer. My answer: yes, the broader missing layer is **negative memory**.
>
> ARIA already preserves: what emerged · what connected · what mattered · what is active. Now it needs to preserve: **what should not keep coming back unless there is new evidence.**
>
> **6. BUILD NOW — smallest concrete next move**
>
> Build now: `docs/system/REJECTED_APPROACHES.md`
>
> Not root `GRAVEYARD.md`. Why: clearer name, less morbid, easier for future AIs, fits `docs/system`. Still can have "Approach Graveyard" as an informal subtitle if Caleb likes it.
>
> Seed it with only the three live validation events from this packet: (1) Gemini as cold critic after Caleb veto, (2) Reed / non-executor write-lane temptation, (3) In-file wikilinks creating broken stub pages. Do not backfill the whole project.
>
> **7. SAVE ONLY**
>
> Standalone CHALLENGED.md · mandatory "why alternative was rejected" across every decision file · session-start rule requiring every AI to read rejection file before every proposal · full retroactive archaeology of all rejected approaches. Those may become right later, but not as first move.
>
> **8. DEFER / REJECT**
>
> Defer CHALLENGED.md. Reason: a separate challenge file is useful later, but the first version can use a Status field so we do not multiply files before the rejection workflow proves itself.
>
> Reject root-level GRAVEYARD.md as official filename. Reason: the name is memorable but morbid and less self-explaining than REJECTED_APPROACHES.md.
>
> **9. Smallest next action**
>
> Create `docs/system/REJECTED_APPROACHES.md`. Add a short purpose, fixed template, and three starter entries from live validation events. Also add one line to the appropriate starter/routing file later, but not in the first patch unless Code knows the right file.
>
> **10. Code prompt**
>
> ```
> Fix only docs/system/REJECTED_APPROACHES.md.
>
> If the file does not exist, create it.
>
> Goal: Create a lightweight reference file for approaches ARIA / Uncrumple should not casually re-litigate.
>
> This is not a normal decision log. This tracks what looked tempting, why it was rejected, and how it tends to come back disguised.
>
> Use this title:
> # Rejected Approaches
>
> Subtitle: Approach graveyard: closed doors, wrong turns, and tempting ideas that should not be re-argued without new evidence.
>
> Purpose: Future AIs and future Caleb should be able to quickly see why an approach was rejected before proposing it again.
>
> Rules:
> - Add entries incrementally when a rejected approach resurfaces or is explicitly closed.
> - Do not retroactively backfill every past rejection.
> - Do not use this to block legitimate reconsideration.
> - If new evidence appears, set Status to challenge-open instead of re-litigating inline.
> - Keep entries specific and short.
>
> Entry format:
> ## [Short name]
> **Rejected:** YYYY-MM-DD
> **The idea:** One sentence.
> **Why it seemed right:** One sentence.
> **Why it is wrong for this project right now:** One to two specific sentences.
> **Signal it is coming back:** What it sounds like when someone or an AI is about to propose it again.
> **Status:** rejected / rejected-for-now / superseded / challenge-open
>
> [Three seed entries: Gemini as standing cold critic, Non-executor AI committing or writing to main, In-file wikilinks that create broken Obsidian stub pages — each with full fields]
>
> Do not touch app code.
> Do not modify LOCKED_ATTRIBUTES.md.
> Do not modify CANDIDATE_ATTRIBUTES.md.
> Do not create CHALLENGED.md yet.
> Do not add a starter-file pointer yet unless Caleb separately approves.
> Commit and push.
> Report changed files, new HEAD, and dirty status.
> ```
>
> My answer to "is this the single highest-leverage fix?":
>
> > It is one of the highest-leverage fixes, but not above Active Desk.
>
> Active Desk prevents getting lost **now**. Rejected Approaches prevents going in circles **later**. So build it, but keep it small.
>
> -GPT [r2]

---

## Claude [r3] — independent reaction

> **CLUSTER E REACTION (packet-driven)**
> Items: 60–65 + Cluster E-adjacent + verbatim primary sources
> Read at HEAD: `b02f702` (round-close stamped earlier this session)
> Reactor: Claude
>
> **1. Core problem this cluster is naming.**
>
> The real problem isn't losing decisions — it's paying full re-exploration cost on closed questions. Every session that relitigates a settled rejection pays the original decision price again, plus the cost of getting back to "no" without the institutional memory of why. GRAVEYARD names this precisely: it's not a log of what you rejected, it's a counter to the compounding tax of re-litigation. The verbatim is exact about the mechanism — "every time you re-open a settled question you pay full price again." The three live validation events (Gemini, autonomous execution, wikilink collision) aren't illustrative; they're proof the tax is already real on this project.
>
> **2. Strongest repeated signal.**
>
> The "why the alternative was rejected" field — not the reason for, but the reason against. This appears independently in items 61, 63, 64, and the adjacent #176. The signal is unanimous: knowing what lost matters more than knowing what won, because what won doesn't come back as a temptation. What lost does.
>
> **3. Best unique idea.**
>
> "The signal it's coming back" field — the last field in the GRAVEYARD format that nobody thinks to add. This is the clincher. Bad ideas don't resurface in their original form; they resurface reframed with better arguments. If you've written what the re-emergence pattern looks like, you catch it in the opening paragraph of a proposal instead of the fifth conversation. That field turns GRAVEYARD from a log into an active detection tool. No other cluster item has this property.
>
> **4. Conflict or risk inside the cluster.**
>
> The retroactive cost. GRAVEYARD requires thinking back across every significant rejection this project has had. That's not trivial. If you treat it as a complete historical record it becomes a project before it becomes a tool, and it never gets built. The real risk is that Caleb starts filling it comprehensively, hits resistance, and abandons it. The mitigation is in BUILD NOW: make it forward-only from today with an explicit rule that historical entries are welcomed but never required.
>
> Secondary conflict: items 62 and 65 are in slight tension. 62 says paste "decided, here's why, move on" to shut down re-litigation. 65 says don't lock decisions so hard reconsideration becomes impossible. CHALLENGED.md resolves this cleanly — it's the valve that makes 62 not a wall. Both are correct and they need each other.
>
> **5. Caleb signal.**
>
> > "if we are missing this great point what else are we missing.? or are we missing it? id so what else"
>
> This isn't dismissal. It's Caleb recognizing that the GRAVEYARD proposal has real weight and immediately asking whether the same gap exists elsewhere. The question is structural: if we don't track rejections here, what other categories of useful signal are we losing? That's a prompt to look for the pattern, not just the instance. Build GRAVEYARD, then use that same question as a lens on the rest of the system.
>
> **6. BUILD NOW.**
>
> Two files, in order:
>
> First: `docs/system/GRAVEYARD.md` — create it today with the fixed format from the packet. Seed it with the three live validation events as the first three entries (Gemini proposal, autonomous execution, wikilink-without-per-concept-files). Forward-only from here. Historical entries optional, never required.
>
> Second: add one mandatory field to `docs/system/DECISIONS.md` — `why the alternative was rejected`. Not a retroactive rewrite — just make it required on every new entry going forward. The format already exists; this is a one-line addition to the template.
>
> Both changes compound on existing files. Neither requires a new workflow. DECISIONS.md gets smarter without changing shape. GRAVEYARD is genuinely new but it's one file.
>
> **7. SAVE ONLY.**
>
> Item 64 — the session rule that any AI proposing an approach must check DECISIONS.md and state why it's raising it again. Right idea, too much friction to mandate today. Add it to CANDIDATE_ATTRIBUTES.md. When GRAVEYARD has 10+ entries and DECISIONS.md has the new field, it becomes worth formalizing.
>
> **8. DEFER / REJECT.**
>
> Nothing to reject. Defer: CHALLENGED.md as a separate file — the concept is right but the existing CANDIDATE_ATTRIBUTES.md `## Rejected` section can handle legitimate reconsideration for now. Promote CHALLENGED.md to its own file when the need is real, not in anticipation.
>
> **9. Smallest next action.**
>
> Have Code create `docs/system/GRAVEYARD.md` with the fixed format and the three seed entries from the validation events listed in the packet.
>
> **10. Code prompt (paste-ready).**
>
> ```
> Create docs/system/GRAVEYARD.md with this exact content:
>
> # GRAVEYARD.md — Rejected Approaches
>
> A reference document, not a log. Tracks what was considered and rejected, why, and what the re-emergence looks like. Forward-only from 2026-05-21. Historical entries welcome but never required.
>
> Format (fixed — all fields required on new entries):
>
> ---
> ## [Short name for the rejected approach]
>
> **Rejected:** [date]
> **The idea:** one sentence
> **Why it seemed right:** one sentence
> **Why it's wrong for this project:** one or two sentences — specific, not vague
> **The signal it's coming back:** what does it look like when someone (or an AI) is about to propose this again
> ---
>
> Start every new AI session that touches architecture with:
> "Read GRAVEYARD.md before proposing solutions."
>
> [Three seed entries with full fields]
>
> Commit message: "feat: create GRAVEYARD.md with three seed entries"
> ```
>
> -Claude [r3]

---

## Reed [r7] — independent reaction

> Reading the Cluster E packet at HEAD `7540f0b`.
>
> **CLUSTER E REACTION (packet-driven)**
> Items: 60–65 + Cluster-E-adjacent + verbatim primary sources
> Read at HEAD: `7540f0b` (read the packet from the committed object via `git show`; my working tree is still at `9a00d01`)
> Reactor: **Reed**
>
> **1. Core problem this cluster is naming.**
> ARIA records what *won* and never what *lost*. Commits, SESSION_LOG, LOCKED_ATTRIBUTES all track the chosen path; nothing tracks the rejected one. The expensive failure isn't forgetting a decision — it's repaying the *full re-exploration cost* every time a reframed bad idea returns, especially from a newer model or fresh session "with no memory of the funeral." The verbatim names it exactly: "bad ideas don't come back wearing the same clothes — they come back reframed."
>
> **2. Strongest repeated signal across items.**
> The **"signal it's coming back" field.** Every item circles the same nucleus, but that one field is the actual gem. The value isn't recording *that* something was rejected — it's recording how to *recognize the rejection returning in new clothes*. That converts a passive archive into an active tripwire. It's the field nobody adds and, per the source, the only one that pays off.
>
> **3. Best unique idea.**
> Same field — the re-emergence tripwire. With it, a confident AI walking you back to a dead end gets caught in paragraph one instead of conversation five. Without it, you have a log nobody reads.
>
> **4. Conflict or risk inside the cluster.**
> Three risks. (a) **Over-building** — the cluster proposes *five* artifacts (GRAVEYARD, DECISIONS field, DECIDED+CLOSED tag, CHALLENGED.md, session-rule) for one problem. Shipping all five is governance bloat, itself an anti-pattern. (b) **Write-only risk** — a rejection file nobody reads at session start has near-zero leverage. The file and the read-hook are a *pair*; either alone fails. (c) **Convergence Trap flag (LOCKED 39)** — multiple AIs called this "highest-leverage," which is exactly the fast agreement that can hide a shared blind spot. Honest reframe: this file is mostly *infrastructure for AI continuity*. Caleb remembers his own vetoes; the AIs are the ones who forget and re-propose. That's fine — but it means the read-hook for AIs is the load-bearing half, not the file itself.
>
> **5. Caleb signal — his anchoring sentence.**
> > "if we are missing this great point what else are we missing.? or are we missing it? id so what else"
>
> He's in open-question mode, not endorsement mode. He's pointing past GRAVEYARD at the *class*: what negative space are we systematically failing to capture? The honest answer to his "what else" — vetoes, tried-and-failed, and roads-not-taken (#177) are all the same missing category. The rejection record is the *first instance* of a general principle: **ARIA captures wins, not losses.**
>
> **6. BUILD NOW — smallest concrete move that compounds.**
> **One file, not five.** A single rejection record in `docs/system/` using the fixed format *including* the "signal it's coming back" field, **seeded at birth** with the three live validation events (Gemini-after-veto, autonomous-execution, wikilink stub-files) so it's born populated and proves the format. **Plus one line in the session-start grounding ritual:** "read [this file] before proposing architecture or tooling." The file and the hook ship together or not at all. Fold CHALLENGED in as a *section* inside the file, not a separate file.
>
> **7. SAVE ONLY.**
> - CHALLENGED.md *as its own file* (item 63) — keep the concept, implement as a section. Don't proliferate files.
> - DECIDED + CLOSED tag (item 62) — lightweight convention; layer on once the file exists and a real relitigation happens.
>
> **8. DEFER / REJECT.**
> - **Reject the superlative on item 61.** The DECISIONS.md "why the alternative was rejected" field is good hygiene, but it only catches *decision-fork* rejections — and all three real session failures were standalone vetoes/failures it would have missed entirely. Keep the field; drop the "single highest-leverage fix" billing. The standalone rejection record + read-hook is the actual highest-leverage unit.
> - **Reject backfilling** every historical rejection. Capture-at-rejection going forward only — this is "Creation Carries Reason" applied to rejections.
>
> **9. Smallest next action.**
> One Code prompt: create the file (seeded with the 3 entries). The one-line grounding-ritual addition is proposed *separately* for Caleb's explicit approval, because it touches grounding/rule files — don't auto-edit those.
>
> **10. Code prompt (paste-ready — name-gated on Caleb's pick).**
>
> ```
> Create docs/system/[CHOSEN_NAME].md — a rejection-record reference (NOT a log).
> Single file. Do not modify any other file. Minimal.
>
> Header: one paragraph stating purpose — records approaches we rejected, why, and the signal each is returning. Incremental: add an entry when a rejection happens, never backfill.
>
> Fixed entry format:
> ## [Short name]
> **Rejected:** [date]
> **The idea:** one sentence
> **Why it seemed right:** one sentence
> **Why it's wrong here:** one or two specific sentences
> **The signal it's coming back:** what re-proposal looks like
>
> Then a "## Reconsidering a closed entry" section (the CHALLENGED valve, folded in): if there's genuine reason to reopen, note it here for a scheduled review rather than relitigating in-session.
>
> Seed with these three entries from this session:
> 1. Gemini as cold critic — rejected; Caleb vetoed Gemini 2026-05-19; signal: any proposal to add a new AI seat.
> 2. AI self-executing the next step — rejected; violates Only One Executor; signal: an AI saying "I'll build/commit X" without Caleb's go.
> 3. In-file [[wikilinks]] without per-concept files — rejected 2026-05-21; broke as stub-file links; signal: "convert Related: to wikilinks" when concepts are still sections in one file.
>
> Do not refactor. Do not touch other files. Minimal patch only.
> ```
>
> **On naming (the explicit ask):** GRAVEYARD isn't just morbid — it's *semantically backwards*. The entire concept rests on these ideas *resurrecting* (that's the whole point of the "signal it's coming back" field). A graveyard is where the dead stay buried; here they don't. So the name fights the idea. Two candidates grounded in Caleb's own words: **"Dead Ends"** (matches the verbatim "architectural dead end," tradesperson-natural) or **"Closed Doors"** — which I lean toward, because it plugs into ARIA's existing Door Log / Cognitive Mansion vocabulary, and doors *reopen*, so the CHALLENGED valve is already baked into the metaphor. But per the desk's naming rule (raw 1318), it's Caleb's call — pick the words he'd actually say out loud.
>
> **On incrementality (the explicit ask):** Don't backfill. The three seed entries are all from *this session* — zero archaeology required. Going forward, one entry the moment a rejection happens, while the reasoning is fresh. Backfill an old rejection only *opportunistically* — when one almost comes back, write its entry then. The file grows organically and never demands a history audit.
>
> Independent reaction only — haven't seen GPT's or Code's. Weigh against theirs.
>
> -Reed [r7]

---

## Convergence observed (factual, not synthesis)

All three AIs independently said:

- **Build ONE file, not five.** GPT: "do not multiply files." Claude: "GRAVEYARD as one file + the DECISIONS field." Reed: "one file, not five." Strong agreement against over-building.
- **The "signal it's coming back" field is the load-bearing gem.** All three named it the strongest unique idea.
- **Seed with the three live validation events from this session.** Forward-only. Don't backfill. Same three entries proposed independently (Gemini-after-veto, AI self-executing, in-file wikilinks).
- **Skip the standalone CHALLENGED.md.** GPT: "use a Status field." Claude: "use CANDIDATE_ATTRIBUTES.md ## Rejected." Reed: "fold CHALLENGED in as a section." Different mechanisms, same conclusion: don't proliferate files.
- **Naming matters — Caleb's call.** GPT explicit reject of "GRAVEYARD" filename. Reed: "semantically backwards; the concept is about resurrection." Claude: kept GRAVEYARD but didn't push back on naming. Real naming question: GPT proposed `REJECTED_APPROACHES.md`; Reed proposed "Dead Ends" or "Closed Doors" (leaning Closed Doors for the Door Log / Cognitive Mansion vocabulary link); Claude went with GRAVEYARD.

Real deltas worth synthesizing:

| Question | GPT | Claude | Reed |
|---|---|---|---|
| Filename | `REJECTED_APPROACHES.md` | `GRAVEYARD.md` | "Dead Ends" or "Closed Doors" (Caleb's pick) |
| CHALLENGED handling | Status field in same file (`challenge-open`) | Use existing CANDIDATE_ATTRIBUTES.md ## Rejected | Fold as a section within the file |
| DECISIONS.md field add | Save only | BUILD NOW (one-line template change) | Save only / reject the "highest-leverage" billing |
| Session-start read-hook | Save only ("not first move") | Implicit ("start every new AI session with 'read [this] before proposing'") | BUILD NOW ("file + hook ship together or not at all") |
| "Highest-leverage" claim about DECISIONS field | "Not above Active Desk" | Endorsed | REJECTED — Convergence Trap flag invoked; the standalone rejection record + read-hook is the actual highest-leverage unit |
| Naming framing | Less morbid, self-explaining | Kept GRAVEYARD as title | Semantically backwards; doors-not-graves; pick what Caleb says |

Reed's Convergence Trap flag on the "highest-leverage" claim is the most-important nuance to engage in synthesis.

---

## Pending — Cross-react phase (per new "Cross-React Always Required" candidate, 2026-05-21)

Per Caleb's call 2026-05-21: cross-react is always required, not optional. Saved as candidate rule (CANDIDATE_ATTRIBUTES.md).

## Caleb's name candidates (added 2026-05-21 — to be reacted to in cross-react phase)

Caleb proposed his own name list for the rejection file (instead of GPT's "REJECTED_APPROACHES" or Claude's "GRAVEYARD" or Reed's "Closed Doors / Dead Ends"):

- **Limbo** ← Code's pick from Caleb's list. Reasoning: matches the file's resurrection mechanic ("signal it's coming back"). Things in limbo are suspended, can return. Compare: graveyard/void/dungeon all imply finality, fighting the concept.
- Purgatory
- Lost and Found
- The Basement
- The Dungeon
- The Void (Caleb's tentative lean, but flagged as having the same fight-the-concept problem as GRAVEYARD)

Cross-react AIs should react to:
1. Each others' independent reactions above
2. Caleb's name list + Code's "Limbo" pick
3. Whether their position changes given everything they now see

File path proposed if Limbo wins: `docs/system/LIMBO.md`
