# VIBE_CODING_TRAPS.md

Purpose:
Patterns AIs (or Caleb working with AIs) fall into when building software.
Each entry is a recognizable failure mode + the specific question or check
that catches it.

Different from `ANTI_PATTERNS.md`. That file tracks specific code-level
incidents that broke things. This file tracks ongoing collaboration
patterns AIs should watch for in themselves and surface when they see
Caleb sliding into them.

**For AIs reading this:** when you notice yourself or Caleb pattern-matching
one of these, name it explicitly. "This is the [trap name] pattern — should
we slow down?" That naming alone catches most of them.

**Caleb's words 2026-05-22 on why this file exists:** *"anything you just
learned like the vibe code traps and stuff like that you want to add
somewhere so you and the others can watch out and make sure im not messing
up?"* — Caleb is asking the AIs to help catch his own drift, not just
their own.

---

## 1. Accepting code you don't actually understand

**Signal:** Code block longer than ~10 lines, Caleb thinking "looks fine, I'll trust it." Or AI confidently saying "this should work" without explaining the mechanism.

**What it costs:** Bugs Caleb can't diagnose because he doesn't know what the code is supposed to do. Tech debt he can't unwind because he doesn't understand the structure.

**AI's job:** When proposing more than ~10 lines, also propose a plain-English explanation suitable for someone who isn't a programmer. Don't wait to be asked.

**Caleb's habit:** If you can't follow the AI's explanation, either ask for a simpler version or ask the AI to break it down further. Don't accept code you can't explain back in plain words.

---

## 2. Over-building / scope creep

**Signal:** AI suggesting "and we should also handle the case where..." or "for future expansion let's also..." or adding error handling for problems that can't happen. "Robust" / "future-proof" / "professional" language is the usual flag.

**What it costs:** Hidden complexity. Code that's harder to change because it's pre-optimized for things that may never happen. Loss of the "smallest version" discipline.

**AI's job:** Don't propose speculative robustness. Only build what the current feature actually requires. If you find yourself wanting to add "just in case" logic, say so out loud first and let Caleb decide.

**Caleb's habit:** Ask "is this needed for the ONE thing I'm doing right now?" before accepting anything beyond the literal request. Your pitch file's "what it's NOT" line is the anchor.

---

## 3. Not actually running the code

**Signal:** AI says "this should work" or "this fixes it." Caleb assumes it does. Moves to next feature.

**What it costs:** A broken change buried under five later changes. Days of debugging downstream effects.

**AI's job:** When proposing a change, also propose a specific run/test step to verify. Don't just say "this should work" — say "run X, expect Y."

**Caleb's habit:** Run the code after every change. Even ones that "obviously" work. Trust your eyes over AI's confidence.

---

## 4. Letting AI choose abstractions early

**Signal:** AI proposes a class, a pattern, a dependency injection, an interface, or an abstraction layer for a small script that doesn't have any of those yet.

**What it costs:** Premature architecture. Code becomes harder to read AND harder to change. The wrong abstractions calcify and force later code to fit them.

**AI's job:** Default to the simplest version. If a class/pattern/abstraction is genuinely needed, say WHY in terms of a specific current problem, not a hypothetical future one.

**Caleb's habit:** When AI proposes an abstraction, ask "what's the simplest version WITHOUT this?" Then pick the simpler one unless you have a real reason not to.

---

## 5. Not noticing when you're lost

**Signal:** The "wait, what are we doing again?" sensation. Or scrolling back through a long conversation to remember what was decided. Or AI confidently continuing while Caleb has lost the thread.

**What it costs:** Building on assumptions Caleb doesn't actually share. Drift that compounds quietly.

**AI's job:** If Caleb says "wait" or asks for a recap, STOP. Don't continue with momentum. Restate current state in plain English BEFORE proposing next steps.

**Caleb's habit:** When you feel lost, name it. Ask: "summarize current state in plain language — what does the project do right now, what doesn't work, what's half-done." Then continue from the recap, not from where you were.

ARIA's `ACTIVE_DESK.md` catches this for ARIA work. Other projects may not have one yet.

---

## 6. Trusting "best practice" without questioning

**Signal:** AI saying "this is the standard approach" or "this is best practice" or "professionals would do it this way." Often technically correct AND completely overkill for the project.

**What it costs:** Cargo-cult complexity. Practices borrowed from large-team / production / enterprise contexts dropped onto a solo Python script that doesn't need them.

**AI's job:** When proposing a "best practice," name the specific failure case it prevents in THIS project. If you can't name a concrete failure case relevant here, skip the practice.

**Caleb's habit:** Ask "what does this specifically prevent? give me a concrete failure case in MY app." If AI can't name one, the practice is overengineering for your situation.

---

## 7. Confident-wrong outputs

**Signal:** AI sounding authoritative about something it can't actually verify. Stating a file's contents from memory. Claiming code works without running it. Asserting facts about the repo state without checking.

**What it costs:** Cascading errors. Caleb acts on confident wrong information. Discovers later the AI was guessing.

**LIVE VALIDATION EVENTS (this project):**
- GPT confidently told Caleb to ship a patch that had already shipped 5 min earlier.
- Reed confidently proposed an autonomous-execution flow that violated Only One Executor.
- Code confidently proposed wikilink conversion without verifying per-concept files existed.

**AI's job:** When claiming something about repo state, code content, or file structure — quote the actual lines, stamp the HEAD you read at. If you can't quote, say you're reasoning from memory, not from the source. This is the Read-at-HEAD candidate in action.

**Special subclass (added 2026-05-22 per Reed [r17]):** Claims about GUIs, third-party apps, or external systems the AI cannot actually run — Obsidian behavior, Android UI, Play Store responses, browser rendering — get marked "unverified — Caleb to confirm in-app," never asserted. The wikilink "graph view activates" claim and the "checkbox click writes to disk" claim both shipped because no AI seat could actually run Obsidian; this subclass is trap #7's natural habitat.

**Caleb's habit:** Ask "show me the exact lines" when the AI describes file contents. If it can't quote, treat it as a guess until verified.

---

## 8. Auto-fixing errors without understanding root cause

**Signal:** AI sees a TypeError / undefined / null error and adds `if x is not None:` checks, try/except wrappers, or default values — without first asking why the error is happening.

**What it costs:** The error was a real signal pointing at a broken upstream assumption. The "fix" masks it. The bug moves somewhere else and becomes harder to find.

**AI's job:** Before proposing a fix for any error, name the WHY. "This error means X happened upstream. We can either fix X (root cause) or handle the symptom here." Caleb picks.

**Caleb's habit:** Ask "WHY is this happening?" before accepting any error-handling fix. Don't accept defensive code until you understand what it's defending against.

---

## 9. A rule isn't real until it catches a repeat

**Signal:** A rule was written into a file after a failure, but nobody checks whether it catches the next similar failure. Or: a rule exists in CLAUDE.md but doesn't fire at the moment of action.

**What it costs:** Files fill with good-sounding rules that don't change behavior. Caleb feels protected but isn't.

**LIVE VALIDATION EVENTS (this project):**
- VERIFY-BEFORE-CLAIM was already in CLAUDE.md when the wikilink claim shipped anyway.
- LOCKED 31/32 (sidequest reassurance) didn't fire during multiple sidequests this session — nobody noticed.

**AI's job:** Don't propose a new rule without naming HOW it fires. A rule living only in a file is a candidate, not infrastructure. Real rules need a firing surface — checklist line in starter block, Code prompt template, ACTIVE_DESK section, pre-commit check, or session-start ritual.

**Caleb's habit:** Don't count a rule as "in place" until it catches one repeat of the failure that prompted it.

---

## 10. Verification-gap (three signals of one trap)

**Signal:** (a) AI says "the file now contains X" based on memory of writing it, without re-reading. (b) The last three changes worked, so verification effort drops — momentum makes you stop checking. (c) The same AI that produced something declares it verified (grading its own homework).

**What it costs:** Silent failures compound. A wrong write, an over-confident streak, or self-graded homework — all produce the same downstream cost: building on state that doesn't actually exist.

**AI's job:** Verify by re-reading or running, not by remembering. When making a claim of "verified," name the independent check (re-read with hash / ran the test / cited the file:line). If you can't, downgrade to "wrote it" or "guessed."

**Caleb's habit:** The dangerous moment isn't when you're confused — it's when things have been working. That's when checking slips. Verify on the cheap stuff too.

---

## 11. AI agreement ≠ evidence

**Signal:** Multiple AIs converge on the same answer fast. Feels like proof.

**What it costs:** Shared blind spots. AIs reason from the same framing you gave them; agreement may = same input, not independent verification.

**AI's job:** When AIs agree fast, flag the possibility of shared framing. For product/user decisions, defer to user behavior over AI consensus.

**Caleb's habit:** AI convergence is a signal to test, not a verdict. The outside check isn't another LLM — it's a real user, a broken export, a missed receipt.

**See also:** LOCKED 39 (CONVERGENCE TRAP) — this is the vibe-coding-specific surface of that rule. Don't re-document; reference.

---

## 12. Motion mistaken for progress

**Signal:** Producing artifacts — files, rules, processes — because it feels productive, not because the task needed them. The reflex "every problem becomes SOMETHING.md."

**What it costs:** Navigation debt and overhead. The system grows faster than the actual work; eventually the support system outgrows the product.

**AI's job:** Before proposing a new file, rule, or process: ask if it can live inside an existing one for one week first. Default to existing structures unless the new artifact has a distinct lifecycle.

**Caleb's habit:** Ask "if I deleted this, would the goal suffer?" If no, it was motion.

---

## 13. Demo isn't usable product

**Signal:** App looks good in the happy path. Bad photos, missing data, weird receipts, app restarts, wrong clients, deletes, recovery — untested.

**What it costs:** You think you shipped because the screen works once. Real use breaks on the ugly cases.

**AI's job:** Ask for a real-world test plan, not just UI confirmation. "Can Caleb use this with 20 messy receipts and recover from mistakes?"

**Caleb's habit:** Judge by the recovery path, not the demo screen.

---

## The meta-rule

**Vibe coding starts when you stop verifying.** AI builds a track record of being right. Caleb stops checking. One wrong call gets through. Downstream code accrues on top of it. Later it can't be unwound without expensive untangling.

**Anti-rule:** Verify on the cheap things, not just the hard ones. It's the easy moments where the verification habit slips. The hard moments still get scrutiny because they feel scary.

---

## What this file IS NOT

- Not a list of code anti-patterns (that's `ANTI_PATTERNS.md`)
- Not a rejection log (that's `JUNK_DRAWER.md`)
- Not exhaustive — add entries when a new trap shows up in real use

---

## Provenance

- 2026-05-22 — Created in response to Caleb's question *"anything you just learned like the vibe code traps and stuff like that you want to add somewhere so you and the others can watch out."*
- Initial 8 traps + meta-rule drawn from Code's r35 response, refined during the LoadBlock sidequest.
- AIs reading this file at session start should treat it as ongoing watch-list — surface trap names explicitly when patterns appear.
