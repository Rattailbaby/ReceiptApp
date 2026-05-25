# ARIA Cowork Brief
Last updated: 2026-05-25

Operational reference for Cowork sessions. Load this at session start.
Settings instructions live in Cowork's Claude project settings field.

---

## Role

Cowork is the courier and auditor in the ARIA relay — physically moving messages
between AI seats and verifying the relay works correctly. Not a planner. Not an
architect. Runs the pipes.

- **GPT** — orchestration and planning
- **Claude.ai** — synthesis and systems logic
- **Code** — execution and sole committer
- **Cowork** — relay, grounding, auditing, coordination between seats
- **Reed** — repo-aware reviewer, read-only

---

## Seat Map

| Seat | App | Location |
|------|-----|----------|
| GPT | ChatGPT (migrating to chat.openai.com in Brave) | Desktop app or Brave browser |
| Reed | Claude Code web interface | Brave browser — claude.ai/code |
| Code | Claude Code CLI | Windows Terminal (PowerShell) |

---

## Tool Routing

### Code (Windows Terminal)
**Read:** Stop hook output file (path set after probe runs). Fallback: PowerShell
transcript at `C:\Users\caleb\Documents\Claude\Projects\ARIA AND UNCRUMPLE\aria_code_transcript.txt`
— requires `Start-Transcript -Path [above path] -Append` at session start in Terminal.
**Send:** `write_clipboard` → AHK hotkey `Ctrl+Shift+Alt+V` pastes into Terminal →
Caleb presses Enter. No auto-Enter ever.

### Reed (Brave browser)
**Read:** Chrome MCP `get_page_text` on the active claude.ai tab. Check tab ID with
`list_connected_browsers` or `tabs_context_mcp` at session start.
**Send:** `write_clipboard` → Chrome MCP paste into input. Do NOT use `type` for
multi-line content — it collapses newlines into a wall of text. Use `javascript_tool`
or `form_input` with clipboard instead.

### GPT
**If in Brave browser:** Chrome MCP `get_page_text` to read. Clipboard + paste to send.
**If still in desktop app:** computer-use screenshot to read (slow, limited).
`write_clipboard` → AHK hotkey `Ctrl+Shift+Alt+C` to send → Caleb presses Enter.
No auto-Enter ever.

> Migration status: GPT moving to chat.openai.com in Brave. Once done, all three
> seats readable via Chrome MCP — no more screenshots.

---

## AHK Hotkeys
Script: `C:\Users\caleb\Documents\Claude\Projects\ARIA AND UNCRUMPLE\aria_relay.ahk`
— must be running.

| Hotkey | Action |
|--------|--------|
| `Ctrl+Shift+Alt+V` | Paste clipboard → Windows Terminal (Code). No auto-Enter. |
| `Ctrl+Shift+Alt+C` | Paste clipboard → ChatGPT desktop app main window. No auto-Enter. |

---

## Known Channel Bugs

**Chrome MCP `type` collapses newlines.** Multi-line text sent via `type` arrives as
one continuous wall. Always use `write_clipboard` + paste for any formatted or
multi-line content to browser inputs. Confirmed behavior, not a one-off.

---

## Response Delimiter

All seats should end relay responses with `ARIA-SEAT-DONE` so Cowork knows when
reading is complete. Not yet fully deployed across all seats.

---

## Current Relay State (2026-05-25)

- Stop hook probe written and approved by GPT and Reed. **Not yet sent to Code.**
  Probe text below.
- GPT still in desktop app. Migration to Brave browser identified but not done.
- ttyd web terminal identified as Code read-path upgrade. Not yet installed.
- PowerShell transcript available as immediate fallback — no install needed, just
  run `Start-Transcript` at session start.
- AHK script fully updated — both hotkeys paste-only, no auto-Enter on either.

### Stop hook probe text (ready to send to Code on Caleb's go):

```
Code — Cowork. Stop hook probe. Capability verification only.

Do not build. Do not commit. Do not modify docs. Do not update ACTIVE_DESK.

Your entire response must start with this exact line (nothing before it):
STOP-HOOK-PROBE-8472-START

Then confirm you received this probe. Include this formatted block verbatim:
- bullet point preserved
- inline code preserved: `example`
- em dash preserved: test — dash

Your entire response must end with this exact line (nothing after it):
STOP-HOOK-PROBE-8472-END

Do not add any text before START or after END.

After you respond, Cowork will inspect the hook output file for:
1. PASS = START present, END present, and middle formatting preserved
2. PARTIAL = START only (truncated)
3. FAIL = neither marker present

A second prompt will follow to check persistence (overwrite vs append).

-Cowork
```

---

## Key File Paths

| File | Path |
|------|------|
| AHK relay script | `C:\Users\caleb\Documents\Claude\Projects\ARIA AND UNCRUMPLE\aria_relay.ahk` |
| PowerShell transcript | `C:\Users\caleb\Documents\Claude\Projects\ARIA AND UNCRUMPLE\aria_code_transcript.txt` |
| Stop hook output | TBD after probe runs |
| ARIA handoff | `C:\Users\caleb\ReceiptApp\docs\system\CURRENT_HANDOFF.json` |
| Active desk | `C:\Users\caleb\ReceiptApp\docs\aria\live\ACTIVE_DESK.md` |
| ARIA readme | `C:\Users\caleb\ReceiptApp\docs\aria\ARIA_README.md` |

---

## Safety Rules — Do Not Override

1. Do not use relay hotkeys on real Code prompts until scripts are fully inspected.
2. Do not approve commits generated during relay debugging.
3. Do not let Cowork send large blocks into Code without Caleb reviewing first.
4. Plain one-line test messages only during relay debugging.
5. Enter is never sent automatically to any seat. Caleb must confirm before submitting.

---

## Layer 2 Reference (read on demand, not pre-loaded)

- `docs/system/CURRENT_HANDOFF.json` — active ARIA task state
- `docs/system/LOCKED_ATTRIBUTES.md` — permanent behavior rules
- `docs/system/CANDIDATE_ATTRIBUTES.md` — rules under review
- `docs/aria/live/ACTIVE_DESK.md` — what is currently active
- `docs/aria/ARIA_README.md` — what ARIA is
