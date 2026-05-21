# ARIA CONCEPT GLOSSARY

ARIA terms should not become private jargon. If a term might make the
cut, it needs a plain explanation while it is still warm.

**Plain words first. Fancy name second.**

Each entry is a Concept Card:
- **Plain meaning** — what it is, in simple words (read this first).
- **Born from** — the moment or problem that produced it.
- **Related** — nearby concepts.
- **Status** — how settled it is (locked rule / shipped / candidate /
  designed / idea / named concept / thesis).

Honesty note: where an origin is not clearly recorded, this file says so
rather than inventing a date.

---

## 1. Continuity and re-entry

### Orientation Debt
- **Plain meaning:** The slowly-building feeling of being lost in your own work after many heavy sessions. Nothing got deleted — you just don't feel on top of it anymore.
- **Born from:** The 2026-05-14 forced Windows restart — every file came back fine, but Caleb still felt lost.
- **Related:** Live-State Continuity, Repo Continuity vs Human Continuity, Relationship Debt.
- **Status:** Named concept (ARIA web node).

### Repo Continuity vs Human Continuity
- **Plain meaning:** Your files surviving a crash is one thing. You actually feeling like you know where you were is a separate, harder thing — and the second one is the unsolved part.
- **Born from:** The forced Windows restart — files recovered, the person did not.
- **Related:** Orientation Debt, Live-State Continuity.
- **Status:** Principle (ARIA web node `repo_vs_human`).

### Live-State Continuity
- **Plain meaning:** A three-tool stack that protects not just your files but your sense of where you are — closing loops, checking you still feel oriented, and rebuilding that feeling when it is lost.
- **Born from:** A 2026-05-14 merge of Round Closer + Comprehension Gate + Warm Reconstruction.
- **Related:** Orientation Debt, Round Closer, Warm Reconstruction, Comprehension Gate.
- **Status:** Designed (ARIA web node).

### Warm Reconstruction
- **Plain meaning:** Rebuilding the *feeling* of being inside the work after a break — not just reloading the files, but getting your footing back.
- **Born from:** One of the three layers of Live-State Continuity.
- **Related:** Live-State Continuity, Break Test.
- **Status:** Designed (component of Live-State Continuity).

### Comprehension Gate
- **Plain meaning:** A checkpoint that asks whether you actually understand something before moving on.
- **Born from:** One of the three layers of Live-State Continuity.
- **Related:** Live-State Continuity, Break Test.
- **Status:** Designed (component of Live-State Continuity).

### Break Test
- **Plain meaning:** A check, after a break, of whether you can still explain where you were and why — it tests your memory, not just whether the files survived.
- **Born from:** Live-State Continuity work (exact origin not pinned down).
- **Related:** Live-State Continuity, Warm Reconstruction, Orientation Debt.
- **Status:** Designed concept.

### Morning Reorientation
- **Plain meaning:** A way to rebuild your sense of where you are at the start of a fresh session.
- **Born from:** Saved as a candidate attribute around 2026-05-14 (details not fully pinned down).
- **Related:** Live-State Continuity, Break Test.
- **Status:** Candidate attribute.

### Returnability
- **Plain meaning:** Designing things so you can always get cleanly back into them after stepping away.
- **Born from:** Phone / mobile-continuity discussion (loosely defined — a principle more than a fixed feature).
- **Related:** Orientation Debt, Live-State Continuity.
- **Status:** Principle / idea.

---

## 2. Closing loops and preventing drift

### Round Closer
- **Plain meaning:** When you have been copy-pasting answers between the AIs for a while, this notices the question is already answered and tells you to stop — after saving the best bits from each AI.
- **Born from:** The 2026-05-12 session, which was itself stuck in that copy-paste loop.
- **Related:** Convergence Trap, Idea Abundance Problem, Live-State Continuity.
- **Status:** Designed (ARIA web node).

### Convergence Trap
- **Plain meaning:** When all three AIs agree instantly, treat that as a warning sign, not proof — fast agreement can just mean they share the same blind spot.
- **Born from:** A 2026-05-12 session where all three AIs agreed "build it tonight" and were wrong; Caleb's pushback was right.
- **Related:** Blind Trio Round, Recursive Self-Consistency Warning.
- **Status:** Designed (ARIA web node).

### Blind Trio Round
- **Plain meaning:** Ask each AI the same question separately, before any of them see the others' answers — so you get three genuinely independent takes instead of three that copied each other.
- **Born from:** Designed and validated across the 2026-05-11/12 sessions.
- **Related:** Convergence Trap, Self-Defense First.
- **Status:** Designed (ARIA web node).

### Recursive Self-Consistency Warning
- **Plain meaning:** A set of ideas can all fit together neatly and still be wrong — before trusting how well it connects, deliberately try to poke holes in it.
- **Born from:** The ARIA ideas started fitting together so neatly it became tempting to trust them just for being consistent.
- **Related:** Convergence Trap, Skeptic Pass.
- **Status:** Designed (ARIA web node `recursive_warning`).

### Skeptic Pass (The Skeptic)
- **Plain meaning:** A fourth AI role whose job is to argue against an idea by default — a devil's advocate — until the idea proves itself solid.
- **Born from:** Caleb's idea — "the skeptic!! 4th llm."
- **Related:** Recursive Self-Consistency Warning, Blind Trio Round.
- **Status:** Idea (saved in ARIA_IDEAS.md).

---

## 3. Capture and preservation

### Preserve Emergence
- **Plain meaning:** Write down how an idea actually came about before you shorten it — shortening too early throws away the story of how you got there. (Full name: "Preserve emergence before compression.")
- **Born from:** AI summaries kept flattening the session's ideas and losing the details that made them worth having.
- **Related:** Creation Carries Reason, Gem Flag, No Idea Wasted.
- **Status:** Principle (ARIA web node).

### No Idea Wasted
- **Plain meaning:** Save every idea the moment it shows up. Never decide an idea is not worth keeping while you are still capturing it — sort strong from weak later.
- **Born from:** Ideas were getting filtered out as they were spoken, and sometimes the discarded one was the key to the best idea.
- **Related:** Park This, Gem Flag, Idea Abundance Problem.
- **Status:** Locked rule (shipped).

### Gem Flag
- **Plain meaning:** Mark a sentence with ** and it is promised to survive the next round of summarizing — or be dropped only with a stated reason.
- **Born from:** Good specific phrasings kept vanishing when one AI's answer got summarized by the next.
- **Related:** Preserve Emergence, No Idea Wasted.
- **Status:** Shipped (ARIA web node).

### Park This
- **Plain meaning:** A quick way to set an idea aside without stopping to fully write it up — it is saved, and you keep moving.
- **Born from:** Capturing an idea mid-flow always meant breaking focus.
- **Related:** No Idea Wasted, Door Log.
- **Status:** Designed (ARIA web node).

### Creation Carries Reason
- **Plain meaning:** When you create something — a node, an edge, a rule, a feature — capture WHY it exists at the moment you make it, instead of having to reconstruct the reason later.
- **Born from:** The 2026-05-18 edge archaeology pass, which found 46 of 47 ARIA-web edges had no recorded reason.
- **Related:** Relationship Debt, New Concept Card Rule, Preserve Emergence.
- **Status:** Candidate attribute.

### New Concept Card Rule
- **Plain meaning:** Every coined ARIA term, when first saved, gets a tiny card — plain meaning and where it came from — so the term stays understandable later.
- **Born from:** 2026-05-18 — Caleb saved the term "Relationship Debt" and then could not reconnect to what it meant. This glossary is the rule's first use.
- **Related:** Creation Carries Reason, Relationship Debt.
- **Status:** Candidate / in use here.

### First Mention Capture
- **Plain meaning:** (Loosely defined) Capturing the first time a pain or idea is mentioned, before it gets developed.
- **Born from:** Named in passing during the 2026-05-18 capture discussion — may simply be another angle on Creation Carries Reason. Needs confirmation.
- **Related:** Creation Carries Reason, Preserve Emergence.
- **Status:** Loosely defined — needs confirmation.

---

## 4. Relationships and graph meaning

### Relationship Debt
- **Plain meaning:** The piled-up cost of drawing connections between ideas without ever writing down WHY they connect — so later nobody knows what a line actually means.
- **Born from:** The 2026-05-18 edge archaeology pass — 46 of 47 ARIA-web edges had no "why" recorded.
- **Related:** Orientation Debt (same shape, one layer deeper), Edge Receipt, Creation Carries Reason.
- **Status:** Named concept.

### Relationship Capture Rule
- **Plain meaning:** If we draw a line between two ideas, we write the sentence saying why — at the time we draw it.
- **Born from:** The same 2026-05-18 edge-archaeology realization.
- **Related:** Creation Carries Reason (this rule is folded into that candidate).
- **Status:** Folded into Creation Carries Reason.

### Edge Receipt
- **Plain meaning:** Every important connection should eventually carry four things — its type, its why, the evidence behind it, and how confident we are.
- **Born from:** 2026-05-18 edge archaeology discussion (GPT).
- **Related:** Relationship Debt, Connection Gate.
- **Status:** Idea.

### Line Without a Why Warning
- **Plain meaning:** Edges with no "why" written could show up faint or marked incomplete — the graph visibly showing its own Relationship Debt, and getting crisper as you fill the reasons in.
- **Born from:** 2026-05-18.
- **Related:** Relationship Debt, Edge Archaeology Mode.
- **Status:** Idea.

### Edge Archaeology Mode
- **Plain meaning:** A future cleanup view that surfaces the connections that are unexplained, low-confidence, or only guessed at.
- **Born from:** 2026-05-18 — the manual version was the edge archaeology pass Code ran by hand.
- **Related:** Relationship Debt, Line Without a Why Warning.
- **Status:** Idea.

### Connection Gate
- **Plain meaning:** Before adding a new edge, ARIA asks three questions — what kind of relationship is this, why does it exist, how sure are we?
- **Born from:** 2026-05-18.
- **Related:** Edge Receipt, Creation Carries Reason.
- **Status:** Idea.

---

## 5. ARIA web and cognitive navigation

### Making Cognition Traversable Without Flattening It
- **Plain meaning:** ARIA's core purpose — let a person walk back through their own thinking later without it getting squashed into a short summary that loses the parts that mattered.
- **Born from:** Claude's one-line synthesis of the whole project, 2026-05-14.
- **Related:** Preserve Emergence, Cognitive Mansion.
- **Status:** The thesis (ARIA web node `thesis`).

### Cognitive Mansion
- **Plain meaning:** Picture your ideas as rooms in a house you can walk through — rooms are clusters of ideas, doorways are the questions that opened them, and how warm a room feels shows how active that thinking still is.
- **Born from:** Caleb's metaphor, 2026-05-14.
- **Related:** Door Log, Meaning Trails, Ghost Rooms.
- **Status:** Concept (ARIA web node).

### Door Log
- **Plain meaning:** A running list of the exact question that started each major piece of work — questions are easier to remember and re-ask than summaries.
- **Born from:** Three-way convergence (Code/GPT/Claude), 2026-05-14; named the first buildable ARIA primitive.
- **Related:** Cognitive Mansion, Living Doors, Meaning Trails.
- **Status:** Designed (ARIA web node).

### Meaning Trails
- **Plain meaning:** Not just "this idea links to that idea" — the actual chain of WHY one idea led to the next. The route, not just the dots.
- **Born from:** Cognitive Mansion synthesis, 2026-05-14.
- **Related:** Door Log, Relationship Debt.
- **Status:** Idea (ARIA web node).

### Ghost Rooms
- **Plain meaning:** The ideas you started once and then forgot — surfaced instead of lost, because abandoned threads often hold the most important unfinished thinking.
- **Born from:** GPT, 2026-05-14.
- **Related:** Cognitive Mansion, Thread Temperature.
- **Status:** Vision (ARIA web node).

### Living Doors
- **Plain meaning:** A question you asked once keeps gathering more ideas over time, until that single question becomes a whole area of its own.
- **Born from:** GPT, 2026-05-14.
- **Related:** Door Log, Cognitive Mansion.
- **Status:** Vision (ARIA web node).

### Thread Temperature
- **Plain meaning:** How "warm" an idea is — recently worked-on ideas glow, ideas left untouched for a long time visibly cool down — so you can see at a glance what is still active.
- **Born from:** Claude, while building the first ARIA web prototype, 2026-05-15.
- **Related:** Ghost Rooms, Visual Channels Carry Meaning.
- **Status:** Vision (ARIA web node).

### Start Here Path
- **Plain meaning:** A guided walk through the ARIA web — a short ordered sequence of nodes (the full story, or the core spine) so a newcomer or a returning Caleb has a clear way in.
- **Born from:** ARIA web build, 2026-05-15.
- **Related:** Door Log, Cognitive Mansion.
- **Status:** Shipped (in the ARIA web).

### Thought Sandbox (Playable Cognition)
- **Plain meaning:** A future idea — letting you organize, untangle, follow, replay, and reshape your own thinking by directly interacting with it, like physically playing with thought (not a game for points).
- **Born from:** 2026-05-16 — the untangle feature made the graph feel playable.
- **Related:** Visual Channels Carry Meaning, Layout Cleanup Modes.
- **Status:** Save-only future idea.

### Visual Channels Carry Meaning
- **Plain meaning:** A node's color, size, shape, border, and opacity each carry information — so customizing the map should add meaning, not just decoration.
- **Born from:** 2026-05-18 customization discussion (Code's framing).
- **Related:** Thought Sandbox, Thread Temperature.
- **Status:** Idea / design framing.

---

## 6. Big ARIA reframes

### Idea Abundance Problem
- **Plain meaning:** Before LLMs, the hard part was capturing ideas. Now ideas are cheap to generate — the hard part is choosing which ones matter and navigating all of them without drowning.
- **Born from:** 2026-05-16.
- **Related:** Capture Solved Selection Is the New Bottleneck, Round Closer.
- **Status:** Named concept.

### Capture Solved, Selection Is the New Bottleneck
- **Plain meaning:** LLMs solved the old problem ("don't lose the idea"). The new problem is selecting and traversing thousands of ideas. Same realization as the Idea Abundance Problem, stated as a direction.
- **Born from:** 2026-05-16.
- **Related:** Idea Abundance Problem.
- **Status:** Named insight.

### Ouroboros (ARIA needs ARIA)
- **Plain meaning:** To build ARIA properly you would already need ARIA to keep the project organized — a snake eating its own tail. This is not a bug; doing it by hand right now is itself the proof the idea works.
- **Born from:** Caleb's friend Mandy's phrasing ("it's like a snake eating itself"), via Caleb, 2026-05-14.
- **Related:** Making Cognition Traversable Without Flattening It.
- **Status:** Idea (ARIA web node).

### Response numbering convention (r / p / p.X / c — flimsy, fleshing out incrementally)
- **Plain meaning:** Conversation turns get tagged so Caleb can reference past exchanges by name. Each Code response gets a sequential number (`r1`, `r2`...). Prompts inside a response get sub-tags (`[p1]`, `[p2]`...). Sub-prompts that EXTEND a prior prompt get `[p1.1]`, `[p1.2]`. Caleb-direct casual chat with a single AI (outside a structured round) gets `[c<N>]` with optional one-word descriptor.
- **Why:** Long sessions produce many responses with multiple prompts each. Cross-react prompts extend prior prompts. Casual chat doesn't fit the prompt/response shape. Without numbering, references collapse to "you said earlier" — useless across long sessions.
- **The letters:**
  - **`r<N>`** — response (Code's responses to Caleb's messages, or any AI's response to a formal prompt). Reset at `/clear`.
  - **`p<N>`** — prompt (formal prompt inside a round, written by Code for Caleb to relay).
  - **`p<N>.<M>`** — sub-prompt extending a prior prompt (cross-react, follow-on edits within the same process). NOT a new prompt — same lineage.
  - **`c<N>`** — Caleb-direct casual chat with a single AI outside a structured round. Optional descriptor: `c3-obsidian`, `c7-naming`.
- **How Caleb uses it:** "use the prompt in r3" / "your [p2] from r47" / "in r12 you said..." / "the [p1.1] follow-up from [r24]" / "your [c3-obsidian] thing"
- **How Code uses it:** End each response with the signature `-Code [r<N>]`. Tag prompts inside with `[p1]`, `[p2]`, etc. Cross-react and follow-on prompts use `[p1.1]`, `[p1.2]`. Reset response numbers at every `/clear`.
- **When AIs reply:** they should stamp `for [pX.X] in [rY]` at the top of their reply so the prompt they're answering is anchored. Code reminds them in the prompt itself.
- **SIGNATURE RULE — REQUIRED on every response, no exceptions** (strengthened 2026-05-21): Every AI signs `-<Name> [r<N>]` (or `[c<N>]` for casual chat) at the end of every response, every phase, every time. Independent answers, cross-react, closing review, ack, casual chat — all of it. AIs were forgetting this, making cross-paste attribution painful. Code reminds them in every prompt. For GPT and Claude, the rule belongs in their platform-side project rules; for Reed, REED_ROLE.md already states it.
- **Born from:** Caleb noticing 2026-05-20 that consecutive messages got hard to track. Sub-prompt convention added 2026-05-21 after a cross-react prompt was tagged `[p1]` when it should have been `[p1.1]`. `c<N>` added 2026-05-21 for casual side-chat that isn't a structured prompt/response. Caleb's words on the system: *"the system is kind of flimysy we can flesh it out LATER just make it c for now."*
- **Status:** Convention active, marked flimsy/iterating. Will refine when real pain surfaces.

### Don't anchor cross-react AIs with Code's recommendations
- **Plain meaning:** When AIs are about to do a cross-react pass (reading each other's answers + reacting), Code MUST NOT include its own "pick" or "lean" or "recommendation" in the file or prompt the AIs see. Anchoring biases their reaction. Code's picks/leans go in Code-to-Caleb chat ONLY, never in files AIs will read.
- **Why:** A round's value comes from independent reasoning compounding through cross-read. If Code's pick is visible to them, they either anchor on it or work to push back against it — either way, their reasoning is compromised.
- **Born from:** 2026-05-21 Cluster E cross-react. Code added "Code's pick from Caleb's list - Limbo" into the round file before the cross-react. All three AIs converged on Limbo. They might have reached it independently anyway, but Code's pick made it easier than it should have been. Caleb caught it: "dont give your recommendations and stuff like that in the cross react, they should come to disisions naturally."
- **How to apply:** Round files document AI reactions + Caleb's input only. Code's analysis/picks/leans live in chat to Caleb, not in committed files until AFTER synthesis closes the round.
- **Status:** Convention active. Pending formal save as candidate rule.

### later / q / queue (trigger)
- **Plain meaning:** A shorthand trigger Caleb uses when he wants to defer a CONCRETE future task to surface later when current work closes. Distinct from `soc` (fuzzy idea, no concrete task) and `park` (focus shift). Adds an entry to ACTIVE_DESK.md's QUEUE section.
- **Born from:** The tutorial-deferral situation 2026-05-20 — Caleb wanted a tutorial on Active Desk later but didn't want to interrupt the build. `soc` was the wrong tool (locked to fuzzy ideas); `park` was wrong (no focus shift); a new trigger was needed.
- **Distinct from `soc`:** `soc` is locked to stream-of-consciousness fuzzy ideas captured mid-flow. Never repurpose `soc` for concrete deferred tasks.
- **Status:** Active. Documented in `docs/aria/live/ACTIVE_DESK.md` PROTOCOL section.

### DONE (recent) section in Active Desk
- **Plain meaning:** A section of ACTIVE_DESK.md holding recently completed threads as `- [ ]` checkbox entries with short summaries. Caleb reads in MPE preview and checks the box to acknowledge.
- **Why:** Before this, completed threads were orphaned in OPEN BRANCHES with no clean "done" state. The DONE section gives completion a visible place + checkbox-driven acknowledgment.
- **Mechanic:** No explicit `done` trigger — Code auto-detects completion from context. Writes summary + checkbox to DONE. Caleb reads + checks (in MPE) or tells Code "I read it." Acknowledged entries rotate out next session. Full record stays in `SESSION_LOG.md`.
- **Born from:** Caleb 2026-05-20: *"isn't done obvious right now? maybe after its done it just give s a short descriptor of what happened and key things as a short summary showing what i should know and everything importatnt and i can use the mrkdown preview thing or something to check mark it after i read it and that would signal done?"*
- **Status:** First test case is Cluster C, added to DONE 2026-05-20.

### backburner (trigger)
- **Plain meaning:** Caleb-initiated trigger to move a current ACTIVE or OPEN BRANCH to PARKED with a long-term-hold note. Distinct from `park` (short-term pause, returnable via `back`). Backburnered items don't auto-return; require explicit pickup.
- **Born from:** Distinction Caleb intuited 2026-05-20 between "pause this, I'm coming back soon" (park) and "set this aside long-term, may not come back" (backburner).
- **Status:** Active. Documented in `docs/aria/live/ACTIVE_DESK.md` PROTOCOL section.
