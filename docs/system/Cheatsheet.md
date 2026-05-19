# Claude Ecosystem Cheatsheet

## ⚠️ Caleb's setup — read first (verified 2026-05-19)

**Plan:** Claude Max ($100/mo) — gets ~5x Pro quota, all PRO/MAX-gated
features unlocked, priority access to previews.

**Platform:** Windows. The following features are **Mac-only as of
March 2026** and do NOT work for you yet (Anthropic has not announced a
Windows timeline):

- **Computer Use** — appears under Claude Chat (MAX), Claude Code (PRO),
  and Cowork (PRO). Mark all three as N/A on Windows.
- **Dispatch from phone** — appears under Claude Code and Cowork. Also
  macOS-restricted. Mark both as N/A on Windows.

Everything else in this cheatsheet IS available on Windows + Max.

**Verified real and Windows-compatible** (sample, not exhaustive):
Cowork (GA April 9, 2026, all paid plans), Claude Code `/bg`, `/loop`,
`/schedule`, `/teleport`, parallel agents (Agent View, May 11, 2026),
Claude.ai Publish Artifact button (all plans, real permanent URL).

**Quota warning:** parallel + background + scheduled sessions all consume
your subscription quota. Running 10 parallel = ~10x burn rate. Use
deliberately, not casually.

---

## Claude Chat

### Visuals & interactive

- [ ] **React apps**  
  Full working components with state and hooks — calculators, dashboards, games, trackers
- [ ] **HTML/CSS/JS artifacts**  
  Single-file interactive tools, canvas animations, custom UI
- [ ] **SVG diagrams**  
  Flowcharts, architecture maps, system diagrams rendered inline
- [ ] **Mermaid diagrams**  
  Sequence, ER, Gantt, state machine diagrams from a text description
- [ ] **Data charts**  
  recharts, D3, plotly, chart.js all available inside artifacts
- [ ] **Interactive explainers**  
  Sliders and live controls for complex concepts

### AI-powered artifacts

- [ ] **Claude inside Claude** *(NEW)*  
  Artifacts can call the Anthropic API — build a full chat app or AI-powered tool right inside this chat window
- [ ] **Persistent artifact storage**  
  Artifacts save and retrieve data across sessions — trackers and logs that actually remember

### Files & outputs

- [ ] **Word docs (.docx)**  
  Actual formatted downloadable files
- [ ] **Excel spreadsheets (.xlsx)**  
  Real spreadsheets with formulas and formatting
- [ ] **PowerPoint (.pptx)**  
  Slide decks with layouts and design
- [ ] **PDFs**  
  Create, fill, merge, split — not just read
- [ ] **File uploads**  
  Read and analyze PDFs, images, Word, Excel, CSV

### Live data

- [ ] **Deep research mode**  
  Multi-source synthesis producing structured reports — much deeper than basic search
- [ ] **Image search inline**  
  Images pulled and displayed inline mid-response
- [ ] **Weather**  
  Real current conditions for any location
- [ ] **Sports scores + stats**  
  Live scores, box scores, standings — NFL, NBA, MLB, NHL, MLS, EPL, tennis, golf, MMA
- [ ] **Maps + places search**  
  Interactive maps with pins, itineraries, routing — searches real businesses

### Communication tools

- [ ] **Message composer**  
  Drafts emails and texts with multiple strategic variants — has Open in Mail button
- [ ] **Recipe widget**  
  Interactive recipe with adjustable serving sizes scaling all ingredients

### Memory & context

- [ ] **Memory across conversations**  
  Remembers name, projects, preferences between sessions automatically
- [ ] **Search past chats**  
  Can search your conversation history for things discussed before
- [ ] **Projects**  
  Shared context and instructions that persist across chats
- [ ] **Style customization**  
  Feed it writing samples and it matches your voice — Settings
- [ ] **User preferences**  
  Standing instructions shaping every response — Settings → Profile

### Plan-gated features

- [ ] **Claude Design** *(PRO)*  
  Generates landing pages, wireframes, slide decks, marketing assets from text description — April 2026
- [ ] **Voice mode**  
  Real conversation mode on mobile, not just dictation
- [ ] **Extended thinking**  
  Deeper step-by-step reasoning for hard logic and architecture problems
- [ ] **Opus model** *(PRO)*  
  Most capable model — reserved for paid plans
- [ ] **Computer use** *(MAX)*  
  Claude clicks through your Mac or Windows desktop UI — research preview

## Claude Code

### Core powers

- [ ] **Full codebase context**  
  Reads entire project, plans changes across multiple files, runs tests, iterates on failures
- [ ] **Git operations**  
  Commits, PRs, branches — native
- [ ] **Runs real commands**  
  Actually executes bash, npm, pip and more — not suggestions
- [ ] **MCP servers**  
  Connect to GitHub, databases, APIs — reaches beyond local files

### Agent features

- [ ] **Parallel agents**  
  Multiple sessions simultaneously — literal parallel workers on different codebase areas
- [ ] **Background agents (/bg)**  
  Spin up a task, walk away, come back to it done
- [ ] **--teleport**  
  Start a task on phone or web, pull it into your terminal mid-flight
- [ ] **Computer use** *(PRO)*  
  Opens apps, clicks through UI, tests what it built on your actual machine

### Session control

- [ ] **Rewind**  
  Go back to any point and branch — like git for your AI conversation
- [ ] **"Summarize up to here"**  
  Compresses old context without losing recent work
- [ ] **/loop**  
  Repeats a prompt inside a session for polling or repeated checks
- [ ] **/effort**  
  Dial compute up or down — don't burn Opus tokens on a rename
- [ ] **Extended thinking toggle**  
  Alt+T in terminal — deeper reasoning for hard architectural decisions

### Automation

- [ ] **/schedule**  
  Recurring tasks on Anthropic infrastructure — not a cron job you manage
- [ ] **Dispatch from phone**  
  Queue a task from your iPhone, Claude picks it up on your desktop

### Surfaces

- [ ] **Terminal CLI**  
  Full power — PowerShell or bash wherever serious work happens
- [ ] **VS Code / Cursor extension**  
  Inline diffs, @-mentions, plan review, conversation history in editor
- [ ] **Desktop app Code tab**  
  Same capabilities as CLI but graphical
- [ ] **JetBrains extension**  
  IntelliJ, WebStorm, etc.

## Cowork

### Core concept

- [ ] **Outcome-based**  
  Give it a goal — it figures out the steps and executes them. You review the result.
- [ ] **Folder access**  
  Read, edit, create files in approved folders — actually completes tasks
- [ ] **Plan before acting**  
  Shows plan and waits for your approval before anything significant

### Automation

- [ ] **Scheduled recurring tasks**  
  Pull metrics every Friday, check email every morning — define once, runs forever
- [ ] **Dispatch from phone**  
  Assign from your iPhone anywhere — Claude picks it up at your desktop
- [ ] **Projects**  
  Persistent workspace tied to a folder — context survives between sessions

### Connectors

- [ ] **Chrome connector**  
  Claude uses the browser for web research when no direct API connector exists
- [ ] **Computer use** *(PRO)*  
  Full desktop control — clicks through any app including legacy software
- [ ] **MCP plugins**  
  Slack, Google Drive, Salesforce, DocuSign, GitHub — expanding plugin architecture
- [ ] **Auto-routing**  
  Picks fastest path — connector first, then browser, then desktop UI control

### File skills

- [ ] **Excel skill (.xlsx)**  
  Native read, write, analyze — actual spreadsheet operations
- [ ] **Word skill (.docx)**  
  Create and edit professionally formatted documents
- [ ] **PowerPoint skill (.pptx)**  
  Build slide decks from source material
- [ ] **PDF skill**  
  Beyond reading — merge, split, form-fill

## GPT (reference)

### Things GPT has that Claude doesn't

- [ ] **Canvas**  
  Live collaborative doc editor inside chat — co-edit same document in real time with tracked changes
- [ ] **Sora video generation** *(PRO)*  
  Text to video natively inside chat
- [ ] **DALL-E image generation**  
  More integrated native image generation
- [ ] **Operator** *(PRO)*  
  Browser agent for autonomous web task completion
- [ ] **Custom GPTs**  
  Shareable mini-versions of GPT with specific knowledge — distributable via link
- [ ] **Record mode**  
  Transcribes and analyzes live meetings or audio
- [ ] **Separate usage pools**  
  Chat and Codex limits are independent — Claude Pro shares one pool between chat and Code

### Plan locks

- [ ] **Free**  
  GPT-5 limited, 10 msgs per 5hrs, no advanced tools, ads being tested
- [ ] **Plus $20**  
  Canvas, Deep Research, Custom GPTs, Agent Mode, Codex, Sora preview, voice with video
- [ ] **Pro $100-200**  
  5x-20x limits, o1 Pro reasoning, Operator early access, maximum Codex

## My Notes

### Custom items


