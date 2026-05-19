# Fresh Eyes Protocol

How to run a fresh-eyes round on the trio + ARIA system to surface
blind spots from an outside view. Read this before running a round so
the discipline doesn't have to be re-invented.

## When to run this
- You feel inside the work and can't see what's missing.
- After a major substrate or architecture change.
- Before a wrap/handoff to validate against outside view.
- Periodically — "what would a fresh AI say about our current setup?"

## Freshness discipline (CRITICAL)
A fresh-eyes test is only valid if the AI doesn't already have your
context. Common contamination:
- Logged into Claude.ai with memory enabled → account memory leaks
  our specific terms (ARIA, ROUNDTABLE, LOCKED_ATTRIBUTES, etc.)
- Same Claude/GPT account that's been used for ARIA discussions → same
  problem
- Project context loaded → not fresh at all

For real fresh-eyes use one of:
1. **Incognito / private browser window** + logged out
2. **Settings → Profile → Memory → Disable for this chat** (Claude.ai)
3. A different account entirely
4. A different AI you've never used for ARIA work
   (Not Gemini — vetoed 2026-05-19)

If account memory leaks (you'll see it surface our specific files or
terms unprompted), the result is "AI with reduced context," not
"outside lens." Still useful as validation, but not the brilliant
outside idea you were hunting for.

---

## Two prompt shapes

Pick one. Or run both in separate sessions for breadth + depth.

### Shape 1 — "ONE THING, six months out" (depth)
Use when you want ONE strong signal, deep.

```
I'm a solo builder using Claude (chat), GPT, and Claude Code (CLI) 
in parallel to build software — a mobile app, plus a meta-system 
that emerged from building it. Windows. Three AI substrates, one 
human bridging them.

I've already built the obvious infrastructure — markdown files in 
the repo for shared context, typed-prefix commits as a changelog, 
role separation between AIs, governance rules I review and promote, 
a single-executor pattern. Those work. I don't need "make a 
CONTEXT.md" or "use GitHub as source of truth" — I have those.

What I want from you: the non-obvious thing. The thing a solo 
builder running a multi-AI setup probably isn't doing — and probably 
won't think of from inside the work, because it requires an outside 
view.

What would I regret not having set up six months from now? Not 
something that saves a session — something that compounds over 
months. Could be about memory, decision tracking, project identity, 
brain-state offloading, AI behavior drift, archaeology, something 
else I haven't named.

One thing. Not five. Your strongest signal, with one concrete 
example of how it would actually look in practice.
```

Pair with Pass 2 + Pass 3 (Multi-Pass Squeeze below).

### Shape 2 — "FIVE PROBLEMS + FIXES" (breadth)
Use when you want a broad scan for blind spots.

```
I'm a solo builder using Claude (chat), GPT, and Claude Code (CLI) 
in parallel to build software — a mobile app, plus a meta-system 
that emerged from building it. Windows, Max plan. Three AI 
substrates, one human bridging them.

I've already built a lot of the obvious infrastructure — markdown 
files in the repo for shared context, typed-prefix commits as a 
changelog, role separation between AIs, governance rules I review 
and promote, single-executor pattern, dated cross-AI awareness 
notes, candidate-staging-to-promotion ceremony, multi-pass clone 
harvesting, COLLECT+/SYNTHESIZE+ rounds for multi-AI ideation. 
Those work. I don't need "make a CONTEXT.md" or "use GitHub" or 
"set up MCP" — I have those.

What I want from you: find FIVE problems in this setup that I 
probably haven't named yet, and for each one, give me a concrete 
fix.

Constraints:
- One paragraph per problem, one paragraph per fix.
- Problems should be things I'd probably miss from inside the work — 
  second-order failures, cognitive-load issues, drift patterns, 
  dependencies forming silently, things that compound badly over 
  months.
- Don't list one real problem and four trivial ones. All five should 
  be load-bearing.
- The fix should be specific — file, command, habit, protocol — not 
  abstract advice.
- If you can only think of three real ones, say three. Don't pad.

Be honest. I'd rather hear five hard truths than five soft 
observations.
```

---

## Multi-Pass Squeeze (use with either shape)
Single-pass synthesis collapses to the loudest signal. Multi-pass
extracts what would otherwise be held back. Pass 3 is the gem-producer.

### Pass 2 — Concreteness (send after Pass 1 reply)
```
Good. Now do three things to that idea:

1. Concrete week-1 version: smallest version I could set up in one 
   sitting this week — file, command, habit, protocol, not concept.
2. Six-month compound version: what does this look like after six 
   months of consistent use? What new property emerges I couldn't 
   see at the start?
3. Failure mode: how does this fail or get abandoned by most people 
   who try it?

Specific. Don't generalize. Don't repeat the original framing.
```

### Pass 3 — The Squeeze (send after Pass 2 reply)
```
Last pass. Now zoom out.

You gave me one strong idea and filled it in. There's a second one 
you didn't say — probably because it's weirder, harder to defend, 
or feels too far from the obvious answer.

What's the idea you ALMOST suggested but held back? The one that 
felt too strange, too soft, too "not really about software" — but 
that you suspect might actually be more important than the first 
idea over the long run.

Then: is there something about how this whole setup will CHANGE me — 
the human running it — that I should be watching for? Identity 
drift, taste drift, atrophied skills, new dependencies, something 
I'll only notice when it's already happened.

One paragraph each. Be honest. This is the last question I'll ask 
in this thread.
```

---

## Ingestion when responses come back (COLLECT+)

1. Create new dated round file:
   `docs/aria/ROUND_YYYY-MM-DD_FRESH_EYES.md`
2. Header: status (COLLECTING), source types, no-synthesis rule.
3. Paste full raw text under `## RAW INPUT (verbatim)`.
4. Split into numbered items under `## NUMBERED ITEMS` — distinct
   ideas, keep Caleb annotations attached to the exact item.
5. Tag each item: REPEATED / UNIQUE / CONFLICT / EXPAND / BUILD NOW /
   SAVE ONLY / QUESTION.
6. Short receipt after each paste only.
7. Repeated ideas across AIs = signal amplification, NOT duplication.
8. Synthesis only after Caleb says **SYNTHESIZE+**.

## Synthesis (SYNTHESIZE+)

1. Surviving ideas ranked by signal strength (independently
   rediscovered · emotionally charged · reopened repeatedly · spawned
   branches · resolved real friction · produced architecture).
2. Mind-change receipts logged.
3. New candidates saved to `CANDIDATE_ATTRIBUTES.md`.
4. Validation events for existing candidates noted in their entries.
5. Build / save / defer decision per item.
6. Commit + push the round file.
7. Report HEAD + open decisions.

---

## Anti-patterns (don't do these)
- Single-pass synthesis — loses gems; always use 3-pass squeeze.
- Sending GPT's (or anyone's) stance before asking other AIs blind —
  Convergence Trap.
- Bringing all responses to one AI's session for synthesis — mix the
  lanes; route through Code as scribe.
- Numbering ideas after receiving them all — number as each paste
  arrives.
- Compressing repeats into "Claude and GPT both said X" — that erases
  signal strength; preserve each instance.
- Gemini in any role — vetoed per Caleb 2026-05-19.

---

## History
- 2026-05-19: First substrate VS round used Shape 1 + multi-pass
  squeeze. Outcome in `CROSS_AI_NOTES.md`. Led to 5+ candidates and
  the Read-at-HEAD live validation event.
- 2026-05-19: First Shape 2 round (five problems). Protocol
  formalized.

End of Fresh Eyes Protocol.
