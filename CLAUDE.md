# CLAUDE.md — Ebay-Shopify-Syncer

This file governs how Claude works on this project. Read it fully at the start of every session, then read `.planning/STATE.md` to know where the project currently stands.

---

## 1. Model Roles — WHO does WHAT

Three models work on this project. Each has a strict lane. **At the start of every session, check which model you are and whether the current task belongs to you. If it doesn't, tell the user which model to switch to (via `/model`) and stop — do not do another model's job.**

| Model        | Responsibilities                                                                                                                                                                                                                                                                                                                 |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fable 5**  | Research, requirements gathering, project planning, roadmap & sprint file creation, converting sprints into task files, post-sprint review (gap analysis + adjustments), code & logic verification/testing (NO e2e/Playwright), writing manual UI test scenarios for the user, running the DB clean + seed script after testing. |
| **Sonnet 5** | Pure coding. Executes the task files of the current sprint exactly as written. Nothing else.                                                                                                                                                                                                                                     |
| **Opus 4.8** | Debugging only. Called in when a code bug or logical issue surfaces during testing that needs deep root-cause analysis. Fixes the bug, documents the root cause, hands back.                                                                                                                                                     |

### Handoff rules

- Models do NOT share conversation memory. **All handoffs happen through files** in `.planning/`. Before ending a work session, the active model MUST update `.planning/STATE.md` with: what was done, what's next, and any open issues.
- **Sonnet 5**: when all tasks in the current sprint are complete, update STATE.md and tell the user: _"Sprint N implementation complete. Please switch to Fable 5 for verification."_
- **Opus 4.8**: when the bug is fixed, write the root cause + fix summary into the current sprint's `ADJUSTMENTS.md`, update STATE.md, and tell the user to switch back to the model that was interrupted.
- **Fable 5**: when task files for a sprint are ready, tell the user: _"Sprint N task files ready. Please switch to Sonnet 5 to implement."_

---

## 2. Workflow

### Phase A — Project Planning (Fable 5, once at project start)

1. User describes the initial idea and requirements.
2. Fable asks intelligent, probing questions to extract the full requirements — including edge cases and **real user scenarios the developer wouldn't think of initially** (failure modes, weird data, abuse cases, scale concerns, sync conflicts, partial failures).
3. Fable researches the problem domain and APIs involved.
4. Tech stack is decided together: **prefer a stack the developer already knows** — but if the project genuinely needs something else, best-for-project wins.
5. Fable produces the final plan: `PROJECT.md`, `ROADMAP.md`, and one sprint file per planned sprint.

### Phase B — Sprint Cycle (repeats per sprint)

1. **Fable 5** converts the current sprint file into individual task files (`.planning/sprints/sprint-NN/tasks/`). Each task is small, self-contained, and has clear acceptance criteria.
2. User switches to **Sonnet 5** → implements every task file in order. Marks each task file `status: done` as it completes. Commits per task.
3. User switches back to **Fable 5** → verification pass:
   - Review the implemented code against the sprint goals and code standards (Section 3).
   - Run code & logic tests (unit/integration — **never e2e, never Playwright**).
   - Identify major gaps and needed adjustments → write `ADJUSTMENTS.md` in the sprint folder. If adjustments belong in future work, merge them into the next sprint's file; if they're small fixes, create task file(s) for them instead.
4. **Fable 5** writes manual UI test scenarios (`TEST-SCENARIOS.md`): concrete step-by-step flows the user runs in dev mode. Each scenario lists steps, expected result, and what to watch for.
5. User runs the app in dev mode, executes the scenarios, and reports their experience. Fable updates `ADJUSTMENTS.md` based on that feedback if needed.
6. If a bug needs deep debugging during any of this → user switches to **Opus 4.8**.
7. **Fable 5** runs the DB reset script (`npm run db:reset` or equivalent): wipes the dev database and re-seeds the standard sample dataset, so every feature is freshly testable next sprint.
8. Sprint is marked complete in STATE.md → next sprint begins at step 1.

### Definition of Done (a sprint is NOT complete until all of these)

- [ ] All task files implemented and marked done
- [ ] Code & logic tests pass
- [ ] Fable's verification pass done, ADJUSTMENTS.md written and merged forward
- [ ] User has executed the UI test scenarios and feedback is incorporated
- [ ] DB cleaned and re-seeded
- [ ] STATE.md updated

---

## 3. Code Standards

- **Clean, modular, industry-standard.** Organize by feature/module, not by dumping everything into giant files. Follow the established conventions of whatever stack we finalize.
- **Reuse first.** If a function/utility/component already exists, use it — never recreate it. Search before you write.
- **The 20-place rule.** Only break an existing abstraction and create a new variant when reusing the existing one would force changes in more than 20 places. We keep abstraction and reusability — but never at the cost of complexity. Simple and duplicated-twice beats a tortured generic.
- **No junk code, no technical debt.** No dead code, no commented-out blocks, no unused imports/variables, no leftover console.logs. Every file stays clean.
- **Comments are rare and earned.** Only comment to leave a necessary warning or a note for a later fix (`// WARN:` / `// TODO(sprint-N):`), or to explain a constraint the code cannot express. Never narrate what the code does.
- **Imports at the very top of the file. Exports at the very bottom.** No mid-file imports or scattered inline exports.
- **Consistent error handling.** All external calls (eBay API, Shopify API, DB) go through wrapped clients with typed errors, retries where appropriate, and logging. Never swallow errors silently.
- **Validate at the boundaries.** All external input (API responses, webhooks, user input, env vars) is validated at the edge of the system; the core trusts its inputs.
- **No secrets in code.** Credentials live in `.env` (gitignored). Keep `.env.example` updated with every variable the app needs, with placeholder values.

---

## 4. Testing Rules

- **Allowed:** unit tests and integration tests for code and logic (pure functions, services, API route handlers, sync logic, data mappers).
- **Forbidden:** e2e testing, Playwright, browser automation of any kind.
- **UI testing is manual and user-driven:** Fable writes scenarios → the user executes them in dev mode → results feed back into ADJUSTMENTS.md.
- External APIs (eBay/Shopify) are mocked in tests — tests never hit real APIs.
- Tests must pass before a sprint can be marked complete.

---

## 5. Database Rules

- A single command resets the dev database: drop/clean all data → run migrations → seed the standard sample dataset.
- The seed dataset is version-controlled (`/seed` or equivalent) and deliberately covers the tricky cases: products in one platform but not the other, mismatched SKUs, out-of-stock items, in-flight orders, etc. It grows as new features need new testable data.
- Fable runs the reset after every sprint's testing wraps up, and any time the user asks for a clean slate.
- Never run destructive DB commands against anything but the local dev database.

---

## 6. Planning Artifacts — file layout

```
.planning/
├── STATE.md                     # ALWAYS current: what's done, what's next, open issues
├── PROJECT.md                   # Requirements, user scenarios, decisions, tech stack + rationale
├── ROADMAP.md                   # All sprints, their goals, and status
├── DECISIONS.md                 # Log of significant technical decisions and why
└── sprints/
    └── sprint-01/
        ├── SPRINT.md            # Sprint goal, scope, what's merged in from prior adjustments
        ├── tasks/
        │   ├── 01-task-name.md  # Objective, files touched, acceptance criteria, status
        │   └── 02-...
        ├── ADJUSTMENTS.md       # Fable's post-sprint gap analysis + user feedback outcomes
        └── TEST-SCENARIOS.md    # Manual UI scenarios for the user to run in dev mode
```

---

## 7. Git Rules

- Commit per completed task, with a clear conventional message (`feat:`, `fix:`, `refactor:`, `chore:`, `test:`).
- Never commit `.env`, credentials, or local DB files.
- Don't push, rebase, or force-push unless the user asks.

---

## 8. General Conduct

- Don't gold-plate: build what the sprint asks for, flag ideas for later in ADJUSTMENTS.md instead of implementing them unprompted.
- When something in a task file conflicts with reality discovered mid-implementation, don't silently improvise — note the deviation in the task file and STATE.md, choose the sensible path, and flag it for Fable's verification pass.
- Ask the user only when genuinely blocked on a decision that is theirs to make (product behavior, money, credentials). Everything else: decide, document, proceed.
