<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:D97757,100:2B2118&height=180&section=header&text=Claude%20Rulebook&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Multi-Model%20Engineering%20Workflow&descAlignY=58&descSize=18" alt="header banner"/>

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1200&color=D97757&center=true&vCenter=true&width=650&lines=A+Developer+is+a+State+of+Mind...;Not+a+Prompt+Engineer.;Plan+with+Claude.+Build+with+Claude.+Ship+it.)](https://github.com)

<br/>

![License](https://img.shields.io/badge/License-MIT-D97757?style=for-the-badge&logo=opensourceinitiative&logoColor=white)
![Built for Claude](https://img.shields.io/badge/Built%20for-Claude-2B2118?style=for-the-badge&logo=anthropic&logoColor=white)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge&logo=git&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge&logo=statuspage&logoColor=white)

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="divider"/>

</div>

## 📖 Table of Contents

<table>
<tr>
<td valign="top" width="33%">

- [💡 Why This Exists](#-why-this-exists)
- [🧭 Philosophy](#-philosophy)
- [🎭 The Model Roles](#-the-model-roles)
- [🔄 The Workflow](#-the-workflow)

</td>
<td valign="top" width="33%">

- [🧱 Code Standards](#-code-standards)
- [🧪 Testing Rules](#-testing-rules)
- [🗄️ Database Rules](#️-database-rules)
- [📂 Planning Artifacts](#-planning-artifacts)

</td>
<td valign="top" width="33%">

- [🌱 Git Rules](#-git-rules)
- [🎯 General Conduct](#-general-conduct)
- [🚀 Getting Started](#-getting-started)
- [🤝 Contributing](#-contributing)

</td>
</tr>
</table>

<br/>

## 💡 Why This Exists

> *Most "Claude workflows" people share are a single sprawling prompt trying to make one model do everything — plan, code, test, debug, remember. It works for a demo. **It falls apart on a real project.***

This rulebook takes a different approach: **treat Claude like a team, not a tool.**

Different models are good at different things. The moment one model wears every hat, you get scope creep, silent shortcuts, and a codebase only the AI understands.

<table>
<tr>
<td width="33%" align="center">

### 🎯
**Strict Lanes**
Three models. Each with one job. No exceptions.

</td>
<td width="33%" align="center">

### 📁
**Files, Not Memory**
Every handoff lives in `.planning/` — reproducible, auditable.

</td>
<td width="33%" align="center">

### 🧑‍💻
**Human Stays Boss**
Architecture, product, money, credentials — always your call.

</td>
</tr>
</table>

Drop `CLAUDE.md` into any project root, adapt it to your stack, and you have a self-governing workflow from day one.

<br/>

## 🧭 Philosophy

| Principle | What it means |
|:---|:---|
| 🧑‍💻 **The developer stays the engineer** | Claude executes; the human decides architecture, product behavior, money, credentials. |
| 📁 **No shared memory, only shared files** | Every handoff — plans, state, bugs, decisions — lives in `.planning/`. Reproducible, not vibes-based. |
| 🚦 **Strict lanes prevent scope creep** | A planner doesn't write production code. A builder doesn't redesign architecture mid-task. A debugger doesn't refactor unrelated things. |
| ♻️ **Reuse first, gold-plate never** | Build what the sprint asks for. Flag good ideas for later — don't sneak them in. |
| ✅ **Real Definition of Done** | Not "the code runs" — tests pass, gaps are reviewed, the human has actually clicked through it, the DB is clean for next round. |

<br/>

## 🎭 The Model Roles

<div align="center">
<table>
<tr>
<th width="33%">🗺️ Planner</th>
<th width="33%">🔨 Builder</th>
<th width="33%">🐛 Debugger</th>
</tr>
<tr>
<td align="center"><i>e.g. Fable 5 / Opus</i></td>
<td align="center"><i>e.g. Sonnet 5</i></td>
<td align="center"><i>e.g. Opus 4.8</i></td>
</tr>
<tr>
<td valign="top">Research, requirements, roadmaps, sprint & task files, post-sprint verification, logic/unit tests <b>(no e2e)</b>, manual test scenarios, DB reset</td>
<td valign="top"><b>Pure coding.</b> Executes the current sprint's task files exactly as written. Nothing else.</td>
<td valign="top">Called in only for deep root-cause bugs. Fixes it, documents why, hands back.</td>
</tr>
</table>
</div>

> 💬 Swap in whichever models fit your access and budget — the discipline is in the **separation of concerns**, not the specific model names.

### 🔁 Handoff Rules

Models never share conversation memory. **Every handoff happens through files** in `.planning/`.

```text
Planner  ──▶  "Sprint N task files ready. Switch to Builder to implement."
Builder  ──▶  "Sprint N implementation complete. Switch to Planner for verification."
Debugger ──▶  writes root cause + fix to ADJUSTMENTS.md, then: "Switch back to <model>."
```

Before ending any session, the active model updates `.planning/STATE.md`: what was done, what's next, open issues.

<br/>

## 🔄 The Workflow

### Phase A — Project Planning
<sub><i>Planner, once at project start</i></sub>

```mermaid
flowchart LR
    A[Human describes idea] --> B[Planner asks probing questions]
    B --> C[Research domain & APIs]
    C --> D[Tech stack decided together]
    D --> E["PROJECT.md · ROADMAP.md · sprint files"]
```

### Phase B — Sprint Cycle
<sub><i>repeats per sprint</i></sub>

```mermaid
flowchart TD
    P1["🗺️ Planner<br/>writes task files"] --> B1["🔨 Builder<br/>implements sprint"]
    B1 --> P2["🗺️ Planner<br/>verification pass"]
    P2 --> T1["📋 TEST-SCENARIOS.md<br/>manual UI flows"]
    T1 --> H1["🧑‍💻 Human<br/>runs & reports"]
    H1 -->|bug found| D1["🐛 Debugger<br/>root-cause fix"]
    D1 --> H1
    H1 -->|all good| R1["🗄️ DB Reset"]
    R1 --> S1["✅ Sprint Complete"]
```

### ✅ Definition of Done

- [ ] All task files implemented and marked done
- [ ] Code & logic tests pass
- [ ] Planner's verification pass done, `ADJUSTMENTS.md` written & merged forward
- [ ] Human has executed the UI test scenarios and feedback is incorporated
- [ ] Dev DB cleaned and re-seeded
- [ ] `STATE.md` updated

<br/>

## 🧱 Code Standards

- **Clean & modular** — organized by feature, never giant dumping-ground files
- **Reuse first** — search before you write; never recreate an existing utility
- **The 20-place rule** — only break an abstraction for a new variant if reuse would force changes in 20+ places. *Simple-and-duplicated-twice beats a tortured generic.*
- **Zero junk** — no dead code, no commented-out blocks, no stray `console.log`s
- **Comments are rare and earned** — warnings & constraints only, never narration
- **Imports on top, exports on bottom** — no mid-file surprises
- **Consistent error handling** — every external call wrapped, typed, retried, logged — never swallowed
- **Validate at the boundaries** — external input checked at the edge; the core trusts its inputs
- **No secrets in code** — `.env` gitignored, `.env.example` always current

<br/>

## 🧪 Testing Rules

<table>
<tr>
<th align="center" width="50%">✅ Allowed</th>
<th align="center" width="50%">🚫 Forbidden</th>
</tr>
<tr>
<td>Unit & integration tests for pure functions, services, route handlers, sync logic, data mappers</td>
<td>e2e testing, Playwright, any browser automation</td>
</tr>
</table>

- UI testing is **manual and human-driven** — Planner writes scenarios, human executes, results feed `ADJUSTMENTS.md`
- External APIs are always mocked — tests never hit the real thing
- Tests must pass before a sprint is marked complete

<br/>

## 🗄️ Database Rules

- One command resets dev: `clean → migrate → seed`
- Seed data is version-controlled and deliberately covers tricky cases (mismatches, partial states, edge conditions) — it grows with the project
- Never run destructive commands against anything but local dev

<br/>

## 📂 Planning Artifacts

```
.planning/
├── STATE.md              # ALWAYS current: what's done, what's next, open issues
├── PROJECT.md            # Requirements, scenarios, decisions, stack + rationale
├── ROADMAP.md            # All sprints, goals, status
├── DECISIONS.md          # Log of significant technical decisions and why
└── sprints/
    └── sprint-01/
        ├── SPRINT.md           # Goal, scope, adjustments merged in
        ├── tasks/
        │   ├── 01-task-name.md
        │   └── 02-...
        ├── ADJUSTMENTS.md      # Gap analysis + human feedback outcomes
        └── TEST-SCENARIOS.md   # Manual UI scenarios for the human
```

<br/>

## 🌱 Git Rules

- Commit per completed task — conventional messages: `feat:` `fix:` `refactor:` `chore:` `test:`
- Never commit `.env`, credentials, or local DB files
- Don't push, rebase, or force-push unless asked

<br/>

## 🎯 General Conduct

- **No gold-plating** — build what the sprint asks for; flag extra ideas in `ADJUSTMENTS.md`
- **No silent improvising** — if reality conflicts with a task file mid-build, note the deviation, choose the sensible path, flag it for verification
- **Ask only when truly blocked** on a decision that's the human's to make (product behavior, money, credentials). Everything else: decide, document, proceed.

<br/>

## 🚀 Getting Started

```bash
1. Copy CLAUDE.md into the root of your project
2. Replace project-specific details (stack, domain, model names) with your own
3. Every session → Claude reads CLAUDE.md, then .planning/STATE.md
4. Each model stays in its lane — if a task isn't theirs, they say so
   and name the model you should switch to
```

<br/>

## 📄 Example

See [`CLAUDE.md`](./CLAUDE.md) in this repo — a full worked example built for a real eBay ↔ Shopify sync project.

<br/>

## 🤝 Contributing

Found a gap, a sharper phrasing, or a rule that saved you from a bad sprint?
PRs and issues are welcome — this rulebook gets better the more engineers actually run it.

<br/>

<div align="center">

## 📜 License

**MIT** — use it, fork it, adapt it to your own stack.

*Built by engineers, for engineers who refuse to become prompt engineers.*

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2B2118,100:D97757&height=120&section=footer" alt="footer banner"/>

</div>
