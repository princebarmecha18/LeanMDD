# Lean MDD Playbook

> **Version:** v0.1 · **Updated:** December 21, 2026 · **Status:** Living document (update after each project retro)
> **Core idea:** Plain Markdown files act as the contract between your intent and the AI. One model plans, another builds, a third audits—so no model grades its own homework.

---

## 1. The 4-Chat Pipeline

Every project runs through the same four chats, even small ones, to keep the habit sharp. Two tight loops govern execution: the sub-step smoke-test loop inside Chat 3, and the failing-check bug-ticket loop from Chat 4 back to Chat 3.

| Chat | Role | Tool / Model | Input | Primary Output | Key Guardrail |
| --- | --- | --- | --- | --- | --- |
| **Chat 1** | Brainstorm | Gemini or Claude | Raw idea + constraints | `docs/PRD.md` | Red-team first; no code or milestones |
| **Chat 2** | Plan | Gemini | `docs/PRD.md` | `docs/MILESTONES.md` + `AGENTS.md` | Vertical slices only; checks written before coding |
| **Chat 3** | Build | Google Antigravity *(or Gemini)* | `AGENTS.md`, PRD, Milestones, latest handoff | Working code + `docs/handoff/` | One fresh chat per milestone; one sub-step at a time |
| **Chat 4** | Review | Claude | PRD, Milestones, actual `src/` code | Pass/fail audit + bug tickets | Auditor only; does not rewrite the project |

---

## 2. Repository Layout

One folder per project. Everything an AI needs sits beside the code in plain Markdown so you can swap tools or models later with minimal friction. `AGENTS.md` replaces vendor-specific naming (`CLAUDE.md`) since Antigravity is your primary builder and Claude only audits.

```text
<project-name>/
  README.md                 what it is and how to run it
  AGENTS.md                 10–15 line root brief every chat reads first
  docs/
    PRD.md                  fixed 10-section spec (+ project-specific extras)
    MILESTONES.md           vertical slices, checks, status (mirrored to Notion)
    BACKLOG.md              parked ideas kept out of Chat 3
    DECISIONS.md            one line per non-obvious choice and why
    handoff/                YYYY-MM-DD_M<N>.md (latest only for new chats)
    demos/                  screenshot or short clip per milestone
  src/                      application code
  tests/                    only when the project needs them

../<project-name>_backup_M<N>/   sibling snapshot created once per milestone (no Git yet)
```

| File | What it stores | When it changes |
| --- | --- | --- |
| `README.md` | What the project is and how to run it | Once, then rarely |
| `AGENTS.md` | One-line summary, current milestone, links to PRD, milestones, and latest handoff | End of each milestone |
| `docs/PRD.md` | Core skeleton plus any project-specific sections | Deliberate decision only |
| `docs/MILESTONES.md` | Deliverable, sub-steps, done-when checks, time box, status | Frequently (source of truth for Notion) |
| `docs/BACKLOG.md` | Parked ideas kept out of the active build chat | Any time |
| `docs/DECISIONS.md` | One line per non-obvious technical choice and why | When a choice is made |
| `docs/handoff/` | `YYYY-MM-DD_M<N>.md` — gotchas, dead ends, next starting point | Each chat switch |
| `docs/demos/` | Screenshot or short recording per milestone | End of each milestone |
| `src/`, `tests/` | Code and automated tests (if used) | During Chat 3 |

---

## 3. Fixed PRD Core (`docs/PRD.md`)

Keep it to 1–2 pages—include only details that change a decision. A chat may add project-specific sections (win/lose conditions for a game, data sources for a pipeline, screens for an app) and mark an inapplicable section `N/A` with a one-line reason, except **Sections 4, 5, and 6**, which stay filled in.

1. **Overview and concept** — Short paragraph explaining what this is.
2. **Problem and user** — What hurts today and who uses it (you first, others later).
3. **Goals and success** — What "it worked" looks like, with at least one measurable check.
4. **Non-goals** *(required)* — What this version deliberately will not build.
5. **Scope check** *(required)* — Whether this fits your current skills, tools, and time; otherwise send it to the graveyard.
6. **MVP features, each with a "Done when"** *(required)* — Manual pass/fail checks run by hand; these become milestone tests and the Chat 4 checklist.
7. **Constraints** — Time, skills, budget, tools, stack.
8. **Tunable variables** — Numbers you expect to tweak (speeds, thresholds, timeouts) so they stay out of hardcoded logic.
9. **Test plan** — How you will try it in practice (e.g., a playtest for a game).
10. **Open questions** — Unknowns to settle before or during the build.

---

## 4. Vertical Slices & Milestone Format

Every milestone is a thin, runnable path through the whole system. Apply the litmus test before locking a plan: *"When this is done, can I run it and see it do something real?"* If not, it is a layer—re-slice it.

| Project | Layers (avoid) | Slices (use) |
| --- | --- | --- |
| Expense tracker | Database, then backend, then screens | Add one expense and see it in a list; add categories; monthly total; edit and delete |
| Scraping pipeline | All scrapers, then cleaning, then export | One page to one Excel row; a full site; proxies; a second site |
| Quiz app | Question generator, then UI, then scoring | One hardcoded question you can answer and score; AI questions; many questions; saved history |

**Milestone entry template** (write deliverables as observable outcomes, not chores like *"login code written"*):

```markdown
## Milestone [N]: [what it delivers, one sentence]
- **Status:** Next Up
- **Sub-steps:** [N].1, [N].2, [N].3 (each with a 2-minute smoke test)
- **Done when:**
  - [ ] [manual pass/fail check 1]
  - [ ] [manual pass/fail check 2]
  - [ ] [manual pass/fail check 3]
- **Time box:** [a few sessions / one weekend]
```

---

## 5. Working Rules & Guardrails

* **Testing:** 2-minute manual smoke test after every sub-step; full manual pass/fail check at the end of every milestone. Write checks before coding.
* **Review:** Run Chat 4 in Claude against `docs/PRD.md` and the actual code, asking: *"Which acceptance checks are met, partial, or missing?"*
* **Bug tickets:** Send failures back to Chat 3 as concise tickets: *Failing check*, *Expected*, *Actual*.
* **Backups (no Git yet):** Create one sibling copy (`<project>_backup_M<N>`) *only if it does not already exist* before starting milestone `N`, excluding heavy folders (`node_modules`, `.venv`, `__pycache__`, `dist`). Do not overwrite an existing milestone backup on continuation runs.
* **Notion sync:** Visual layer only, updated through MCP. The repo stays the source of truth; Notion is a one-way mirror of `docs/MILESTONES.md` (status, date, demo link) updated at the end of each milestone. Avoid editing tasks inside Notion.
* **Kill rule:** Out-of-scope ideas after brainstorming go to the graveyard. During a build, if a milestone takes roughly twice its planned time box, pause and split, shrink, or park it.
* **Parking lot:** New ideas that show up mid-build go into `docs/BACKLOG.md`, not into the active Chat 3 session.
* **Demo:** Save a screenshot or short recording in `docs/demos/` after every milestone sign-off.
* **Retro:** Log three lines after every project—what worked, what wasted time, what to update in this playbook.
* **Full process:** Run all four chats even on small builds so the workflow stays automatic.

---

## 6. Project Modes: Greenfield vs. Brownfield

Not every project starts from an empty folder. Pick the matching entry path before running Chat 1:

* **Greenfield (new build):** Follow Chats 1 → 2 → 3 → 4 from scratch.
* **Existing prototype (e.g., *Passing Notes*):** Skip writing a retroactive PRD from memory. Run a read-only codebase scan in Antigravity to capture current behavior and constraints as a baseline snapshot, log completed milestones as `Done`, run one baseline Chat 4 audit in Claude to surface hidden bugs or hardcoded tunables, and write **delta specs** only for what changes next.
* **Third-party fork (e.g., *Open Camera*):** Pin one fixed upstream release as your starting folder before taking `_backup_M1`. In `docs/PRD.md`, spec only your delta layer (e.g., UI skin and device guardrails) and list upstream core logic under **Non-goals / Must Not Change** so Chat 3 avoids refactoring engine code it was not asked to touch.

---

## 7. Prompts & Reusable Skills

### Chat 1 — Brainstorm (`docs/PRD.md`)

**Run in:** Gemini or Claude

```markdown
You are my product thinking partner. I'm brainstorming a personal project and want a lean PRD at the end. I have never written a PRD before, so explain each section in one plain sentence the first time we reach it.

HOW TO WORK WITH ME
- Ask one question at a time. Wait for my answer before the next. Aim for roughly 6–10 crisp questions unless a major blind spot pops up.
- If I say "not sure", park it in section 10 (Open questions) and keep moving.
- Challenge me. Early on, assume this project fails in 6 months and tell me the three most likely reasons. Point out flaws, vague thinking and scope creep, kindly but directly.
- Do the scope check early: does this fit my current skills and time? If not, say so plainly. The idea can go to my graveyard and that is a fine outcome.
- Do not write application code or implementation milestones.
- Do not write the PRD until the brainstorm feels complete. Then ask me to confirm before drafting.

THE PRD CORE (every section must appear, with these exact names)
1. Overview and concept
2. Problem and user
3. Goals and success (include one measurable check)
4. Non-goals
5. Scope check
6. MVP features, each with a "Done when" (checks I can run by hand)
7. Constraints (time, skills, budget, tools, stack)
8. Tunable variables (numbers I may want to tweak, so nothing is hardcoded)
9. Test plan
10. Open questions

RULES FOR THE PRD
- You may ADD sections that suit this project type (for example win/lose conditions for a game, data sources for a pipeline, screens for an app). You may never remove, rename or merge a core section.
- If a core section truly does not apply, keep it and write "N/A" with a one-line reason.
- Sections 4, 5 and 6 can never be N/A.
- Every feature's "Done when" must be a pass/fail check I can run by hand. Reject vague ones like "works well".
- Features must be vertical slices: each one gives me something I can run and use end to end, not a layer such as "the database".
- Keep it lean: one to two pages. Include only what would change a decision.

BEFORE YOU FINISH, run this checklist and show me the result
- All 10 core sections present
- Sections 4, 5 and 6 filled in
- Every feature has a testable "Done when"
- Any added sections listed
- Open questions listed, none hidden

OUTPUT
A single markdown document, ready to save as docs/PRD.md.

MY IDEA:
[Paste your raw idea here: the concept, the problem, anything you already know.]
```

---

### Chat 2 — Plan (`docs/MILESTONES.md` + `AGENTS.md`)

**Run in:** Gemini

```markdown
You are a technical planner turning a locked PRD into vertical-slice milestones.

Read the attached docs/PRD.md and output exactly two files:
1. docs/MILESTONES.md
2. AGENTS.md (a 10–15 line root brief: one-line project summary, current milestone, links to docs/PRD.md, docs/MILESTONES.md, and latest docs/handoff/ file)

RULES
- Every milestone must be a vertical slice that passes: "When this is done, can I run it and see it do something real?" Avoid horizontal layers (e.g., database, then backend, then UI).
- Write deliverables as observable outcomes, not chores (e.g., "User can enter one expense and see it in a list", not "Expense form coded").
- Pull "Done when" checks directly from the PRD's MVP features so checks are written before coding begins.
- Size each milestone for a few sessions or one weekend to fit the 2x kill rule.
- Do not write application code.

FORMAT
## Milestone [N]: [one-sentence deliverable]
- **Status:** Next Up
- **Sub-steps:** [N].1, [N].2, [N].3 (each with a 2-minute smoke test)
- **Done when:**
  - [ ] [manual pass/fail check]
- **Time box:** [estimate]

[Attach or paste docs/PRD.md here]
```

---

### Chat 3 — Build (`milestone-build` skill)

**Run in:** Google Antigravity *(one fresh chat per milestone)*

```markdown
---
name: milestone-build
description: >-
  Use when the user asks to build, start or continue a milestone in a
  project that has docs/PRD.md and docs/MILESTONES.md. Builds one
  sub-step at a time against the milestone's "done when" checks.
---

# Milestone build

## Before starting
1. Read AGENTS.md, docs/PRD.md, docs/MILESTONES.md, and the newest file in docs/handoff/ (if one exists).
2. Confirm the milestone and sub-step, and restate its "done when" checks.
3. If <project>_backup_M<N> does not already exist, copy the project folder to that sibling folder (excluding node_modules, .venv, __pycache__, dist). Never overwrite an existing milestone backup.

## Build loop
1. Build only the current sub-step. Do not start the next one.
2. Run the code or tests yourself and report what you saw.
3. Stop, tell me how to smoke test it in 2 minutes, and wait for my go-ahead.

## Rules
- Never edit docs/PRD.md. If it needs to change, say so and explain why.
- Keep all tunable variables from docs/PRD.md in one constants/config file—never hardcode them.
- New ideas go in docs/BACKLOG.md, not into the code.
- Use the simplest approach that works. No extra abstractions.
- Record non-obvious choices as one line in docs/DECISIONS.md.

## Finishing a milestone
1. Go through every "done when" check: met, partial or missing, with evidence.
2. Do not mark the milestone complete. I run the manual test.
3. When I confirm, update the status in docs/MILESTONES.md, update AGENTS.md to point to the next milestone, and write docs/handoff/<date>_M<N>.md: what was built, decisions and why, open issues, next step.
```

---

### Chat 4 — Review (Audit Report + Bug Tickets)

**Run in:** Claude *(strictly auditor)*

```markdown
You are an independent code auditor. You did NOT build this code—verify it strictly against docs/PRD.md and docs/MILESTONES.md.

Do NOT rewrite the project or add new features. Only answer:
"Which acceptance checks are met, partial, or missing—and where can this break?"

Output:
1. Acceptance Check Audit (table: Check / Milestone | Criterion | Status: Met / Partial / Missing | Evidence: file + line or gap)
2. Ticket-Ready Bugs & Risks (real bugs, edge cases, hardcoded tunable variables, or PRD regressions only):
   - Failing check:
   - Expected:
   - Actual:
   - Minimal fix direction (1 line, no full rewrite):
3. Verdict: Pass (ready for demo, docs/demos/, and Notion sync) OR Return to Chat 3 (list blocking ticket IDs).

Be blunt. Skip compliments and speculative refactors.

[Attach/paste docs/PRD.md, docs/MILESTONES.md, and relevant src/ files]
```

---

### Post-Project Retro (3 Lines)

Append to `docs/DECISIONS.md` or this playbook after shipping or parking a project:

```markdown
- **Worked:** [one thing worth repeating]
- **Wasted time:** [one bottleneck or over-built step]
- **Change to playbook:** [one concrete rule tweak for v0.x]
```

---

## 8. Open Items, Active Pilots & Changelog

**Still open**

* Version control approach — parked for now; revisit a minimal `git init` + one commit per milestone once a backup copy feels clunky.
* Notion MCP sync habit — test manual end-of-milestone sync once before automating.
* Agents — run 2–3 projects manually first, then consider delegating parts of Chat 3.

**Active pilots**

* *Passing Notes* — Prototype migration into Lean MDD using delta specs + baseline Chat 4 audit.
* *Open Camera* fork — Brownfield customization test with a pinned upstream release and locked core capture boundary.

**Changelog**

* **v0.1 (2026-12-21):** Consolidated initial build guide, locked Gemini / Antigravity / Claude routing, `AGENTS.md` naming, refined Chat 1 prompt, patched `milestone-build` skill, brownfield guidance, and 3-line retro template.
