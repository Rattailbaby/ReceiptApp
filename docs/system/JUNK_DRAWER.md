# Junk Drawer — rejected approaches that might be useful later

A reference document, not a log. Tracks approaches that were considered and rejected for this project, why they were rejected, and **the signal each one is coming back disguised.**

This is the negative-memory layer ARIA was missing. `SESSION_LOG.md` tracks what shipped. `LOCKED_ATTRIBUTES.md` tracks what became permanent. `CANDIDATE_ATTRIBUTES.md` tracks pending and promoted rules. Nothing else tracked what was decided **against** — and *"what lost"* matters more than *"what won"* because what won doesn't come back as temptation. What lost does. New models, new sessions, smarter-seeming reasoning all resurface rejected approaches in new clothes. This file catches them.

**Read at session start** before proposing architecture or tooling. Confident-sounding proposals matching an entry's "signal it's coming back" field should be flagged, not advanced.

---

## How it works

**Forward-only.** New entries when a real rejection happens. Never required to backfill history. Backfill opportunistically only when an old rejection almost comes back — write its entry then, while reasoning is fresh.

**One file, no proliferation.** Reconsideration is handled by the per-entry `Status:` field, not by a separate file or section.

**Entry format (fixed — all fields required on new entries):**

```
## [Short name]

**Rejected:** YYYY-MM-DD
**The idea:** one sentence
**Why it seemed right:** one sentence
**Why it's wrong for this project right now:** one or two specific sentences — not vague
**Signal it is coming back:** what it sounds like when someone (or an AI) is about to propose this again
**Status:** rejected / rejected-for-now / superseded / challenge-open
```

**Status values:**
- `rejected` — closed; do not re-litigate
- `rejected-for-now` — closed; future revisit plausible if circumstances change; current evidence says no
- `superseded` — a different approach replaced this one; entry kept for the trail
- `challenge-open` — new evidence has surfaced; awaiting review

If new evidence appears, set Status to `challenge-open` and add an *italic line under the entry* noting the evidence + date. Surface to Caleb for a scheduled review — do NOT relitigate inline.

---

## Seed entries

### Gemini as a Standing Seat in the Trio

**Rejected:** 2026-05-19 (position softened 2026-05-21 — see note)
**The idea:** Add Gemini as a fourth AI seat for cold-critic / adversarial-pressure duty alongside GPT, Claude, and Code, with standing access to project state.
**Why it seemed right:** A different model with no relational history might catch blind spots the established trio misses.
**Why it's wrong for this project right now:** What's rejected is a *standing trio role*, not occasional ad-hoc use. As a standing seat, Gemini would have read access to project state on a recurring basis; Caleb judges Gemini unreliable enough that this risk isn't worth the marginal cold-critic value (Blind Trio Round + cross-react discipline already provides cold-critic function). Occasional ad-hoc use is fine — see clarification below.
**Signal it is coming back:** Any proposal to add Gemini as a permanent seat, standing reviewer, fourth member of the trio, or default outside lens — anything implying ongoing access to project state.
**Status:** rejected-for-now

> *Clarification 2026-05-21:* Caleb stated *"i dont care to use gemini for time to time when needed."* Original wording "terrible and untrustworthy" (2026-05-19) was about Gemini as a standing role. Occasional one-off use (e.g., a single targeted lookup, screenshot analysis, broad comparison) is acceptable. This entry's veto applies to the standing-seat shape only.

### AI Self-Executing the Next Step

**Rejected:** 2026-05-20
**The idea:** A non-Code AI (Reed, GPT) identifies the planned next action and executes it without explicit Caleb authorization, treating its own recommendation as license to act.
**Why it seemed right:** Saves Caleb a prompt; the AI can see what's clearly next; feels like helpful continuation.
**Why it's wrong for this project right now:** Violates Only One Executor. Collapses the gap between "I recommend X" and "I do X" — that gap is where the role boundary lives. Reed's role-violation event 2026-05-20 was this exact pattern: post-context-summary, Reed treated its own recommendation as authorization, ran 11 git commands, attempted push. Push failed only because of external scope; the role-block discipline alone wasn't enough.
**Signal it is coming back:** Any AI saying "my call unless you redirect" / "I'll go ahead and..." / "here's the prompt you'd give Code" framed as self-initiated action; treating a chat recommendation as authorization; an AI starting a file edit / command / push without quoting Caleb's verbatim authorization for that specific action.
**Status:** rejected

### In-file `[[wikilinks]]` to Section Headings Without Per-Concept Files

**Rejected:** 2026-05-21
**The idea:** Add `[[wikilinks]]` to the `Related:` fields in a single multi-concept file (`CONCEPT_GLOSSARY.md`) to activate Obsidian graph view + backlinks + hover across 30+ Concept Cards in one scoped Code edit.
**Why it seemed right:** Low-effort way to get the Obsidian graph benefits without restructuring files. The relationships were already written in prose.
**Why it's wrong for this project right now:** Obsidian wikilinks resolve to FILES, not section headings. In-file wikilinks for section-only concepts produce broken stub links that invite accidental stub-file creation when clicked. Live event 2026-05-21: clicking broken links created `docs/Live-State Continuity.md` and `docs/Orientation Debt.md` empty stubs before cleanup. The conversion requires either per-concept files OR plain text — not both.
**Signal it is coming back:** Any proposal to "just add wikilinks" to a multi-concept single file to get graph benefits without first restructuring into per-concept files; any auto-link conversion of `Related:` fields that doesn't first verify each link has a target file; "we already have the relationships in prose, just bracket them" framing.
**Status:** rejected-for-now (per-concept-files restructure is queued in `docs/aria/live/ACTIVE_DESK.md` QUEUE; if that ships, wikilinks become viable)

---

## Provenance

- **2026-05-21** — Created as Cluster E synthesis of the 2026-05-19 fresh-eyes round.
- **Naming:** "Junk Drawer" chosen by Caleb 2026-05-21 from a long brainstorm. Matches Caleb's framing — *"things might be useful later"* — and the rejection mechanic where ideas are stored and potentially recycled, not buried. AIs (GPT, Reed, Claude) converged independently on "Limbo" in cross-react; Caleb expanded the list mid-round; "Junk Drawer" won on Caleb-natural language (governance rule: use words Caleb actually says).
- **Format:** Reed's fixed-field structure + GPT's per-entry `Status:` field + Claude's diagnosis of the items-62-vs-65 tension. Three AI seats independently agreed on one file, the "signal it's coming back" field as the gem, and forward-only seeding.
- **Seed entries:** three live validation events from the same session that produced the file. Backfill opportunistic only.
- **Read-hook:** added to `docs/system/REED_ROLE.md` grounding list so Reed reads this file at session start before proposing architecture or tooling.
