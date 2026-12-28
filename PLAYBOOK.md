# Lean MDD Playbook

> **Version:** v0.3 · **Updated:** December 28, 2026 · **Status:** Living document (update after each project retro)
> **Core idea:** Plain Markdown files act as the contract between your intent and the AI. Stages are defined by the artifact on disk and its pass gate—one model specs, another plans, another builds, a separate model audits—so no model grades its own homework.

---

## 1. Output-Based Stages

Every project moves through five artifact-gated stages, even small ones, to keep the habit sharp. Two tight loops govern execution: the sub-step smoke-test loop inside Build, and the failing-check bug-ticket loop from Audit back to Build.

| Stage | Tool / Model | Input | Artifact on Disk | Pass Gate |
| --- | --- | --- | --- | --- |
| **Spec** | Gemini or Claude | Raw idea + constraints *(or existing code for brownfield)* | `docs/PRD.md` + append-only `docs/BACKLOG.md` | All 10 core sections present, `F1`/`F1.1` IDs locked, no `Blocking` open questions |
| **Plan** | Gemini | `docs/PRD.md` | `docs/MILESTONES.md` | Vertical slices only, `Done when` checks copied by `F` ID, time boxes set |
| **Contract** | Gemini *(or setup)* | `docs/PRD.md` + `docs/MILESTONES.md` | `AGENTS.md` (project root) | 6-line Project Context header filled in + universal Work Ethic block present |
| **Build** | Google Antigravity *(or Gemini)* | `AGENTS.md`, `docs/PRD.md`, `docs/MILESTONES.md`, latest `docs/handoff/` | Working `src/` + `docs/handoff/YYYY-MM-DD_M<N>.md` + `docs/demos/` | 2-min smoke test per sub-step; manual sign-off per milestone |
| **Audit** | Claude *(auditor only)* | `docs/PRD.md`, `docs/MILESTONES.md`, live tree + `src/` | `Met / Partial / Missing` table + bug tickets | All milestone `F`-ID checks `Met`; no blocking tickets |

---

## 2. Repository Layout & File Context Strategy

One folder per project. Everything an AI needs sits beside the code in plain Markdown so you can swap tools or models later with minimal friction. Keep filenames consistent across all repos (`docs/PRD.md`, never `BRD.md`).

```text
<project-name>/
  README.md                 what it is and how to run it
  AGENTS.md                 universal Work Ethic + 6-line Project Context header
  docs/
    PRD.md                  single spec file (Baseline + 10 core sections, F-IDs)
    MILESTONES.md           vertical slices, F-ID checks, status (mirrored to Notion)
    BACKLOG.md              append-only parked ideas kept out of Build
    DECISIONS.md            one line per non-obvious choice and why
    handoff/                YYYY-MM-DD_M<N>.md (latest only for new sessions)
    demos/                  screenshot or short clip per milestone
  src/                      application code
  tests/                    only when the project needs them
```

* **File context strategy:** Do **not** hand-maintain a list of every file in `src/`. Keep a short, stable `AGENTS.md` map and run a quick live tree command when browser chats (Gemini/Claude) need exact file paths:
  - Windows PowerShell: `Get-ChildItem -Recurse -Name src`
  - macOS / Linux: `find src -maxdepth 3 -type f | sort`

| File | What it stores | When it changes |
| --- | --- | --- |
| `README.md` | What the project is and how to run it | Once, then rarely |
| `AGENTS.md` | 6-line Project Context header + universal Work Ethic | Header updated at end of each milestone |
| `docs/PRD.md` | Single spec file: optional Baseline + 10 core sections + `F`-IDs | Deliberate spec update only (compress done items, retire replaced IDs) |
| `docs/MILESTONES.md` | Deliverable, sub-steps, `F`-ID `Done when` checks, time box, status | Frequently (source of truth for Notion) |
| `docs/BACKLOG.md` | Append-only parked ideas kept out of active Build | Any time |
| `docs/DECISIONS.md` | One line per non-obvious technical or design choice and why | When a choice is made |
| `docs/handoff/` | `YYYY-MM-DD_M<N>.md` — gotchas, dead ends, next starting point | Each session switch / milestone close |
| `docs/demos/` | Screenshot or short recording per milestone | End of each milestone |
| `src/`, `tests/` | Code and automated tests (if used) | During Build |

---

## 3. Single Spec File (`docs/PRD.md`)

`docs/PRD.md` is the **single spec file** for every project—no separate `docs/DELTA.md`. New projects, existing prototypes, and third-party forks all live here. Keep it to **1–2 pages**—include only details that change a decision.

* **Baseline section (brownfield only):** For existing prototypes or forks, add a short `## 0. Baseline` section before Section 1 capturing current behavior, pinned upstream release (if forked), and **Must Not Change** boundaries.
* **Locked Feature IDs (`F1`, `F1.1`, ...):** Every MVP feature and sub-check in Section 6 gets a stable ID (`F1`, `F1.1`, `F2`, ...). Plan and Audit reference these exact IDs.
* **Retired check IDs:** When updating `docs/PRD.md`, keep replaced IDs visible—e.g., `~~F2.1~~ (replaced by F2.3)`—so IDs are never reused across later sessions.
* **Update-mode pacing:** When revising an existing `docs/PRD.md`, compress older (`Done`) features into one-line summaries to stay within 1–2 pages, and focus Q&A, pre-mortem, and explanations only on the new change.
* **Open questions gating:** Tag each item in Section 10 as `Blocking` or `Non-blocking`. **Zero `Blocking` questions** may remain before moving to Plan.

### Fixed 10 Core Sections (`docs/PRD.md`)

A Spec session may add project-specific sections (win/lose conditions for a game, data sources for a pipeline, screens for an app) and mark an inapplicable section `N/A` with a one-line reason, except **Sections 4, 5, and 6**, which stay filled in.

1. **Overview and concept** — Short paragraph explaining what this is.
2. **Problem and user** — What hurts today and who uses it (you first, others later).
3. **Goals and success** — What "it worked" looks like, with at least one measurable check.
4. **Non-goals** *(required)* — What this version deliberately will not build (and **Must Not Change** upstream/core boundaries for brownfield).
5. **Scope check** *(required)* — Whether this fits your current skills, tools, and time; otherwise send it to the graveyard.
6. **MVP features, each with a "Done when"** *(required)* — Numbered `F1`, `F1.1`, ... with manual pass/fail checks run by hand; these become milestone tests and the Audit checklist.
7. **Constraints** — Time, skills, budget, tools, stack.
8. **Tunable variables** — Numbers you expect to tweak (speeds, thresholds, timeouts) so they stay out of hardcoded logic.
9. **Test plan** — How you will try it in practice (e.g., a playtest for a game).
10. **Open questions** — Tagged `Blocking` or `Non-blocking`. No `Blocking` items at handoff.

---

## 4. Vertical Slices & Milestone Format

Every milestone is a thin, runnable path through the whole system. Apply the litmus test before locking a plan: *"When this is done, can I run it and see it do something real?"* If not, it is a layer—re-slice it.

| Project | Layers (avoid) | Slices (use) |
| --- | --- | --- |
| Expense tracker | Database, then backend, then screens | Add one expense and see it in a list; add categories; monthly total; edit and delete |
| Scraping pipeline | All scrapers, then cleaning, then export | One page to one Excel row; a full site; proxies; a second site |
| Quiz app | Question generator, then UI, then scoring | One hardcoded question you can answer and score; AI questions; many questions; saved history |

**Milestone entry template** (write deliverables as observable outcomes, copy `Done when` checks verbatim by `F` ID from `docs/PRD.md`):

```markdown
## Milestone [N]: [what it delivers, one sentence]
- **Status:** Next Up
- **Sub-steps:** [N].1, [N].2, [N].3 (each with a 2-minute smoke test)
- **Done when:**
  - [ ] **F1.1:** [manual pass/fail check copied from docs/PRD.md]
  - [ ] **F1.2:** [manual pass/fail check copied from docs/PRD.md]
- **Time box:** [a few sessions / one weekend]
```

---

## 5. Working Rules & Guardrails

* **Testing:** 2-minute manual smoke test after every sub-step; full manual pass/fail check at the end of every milestone. Write checks before coding.
* **Audit:** Run a separate Audit session in Claude against `docs/PRD.md` and actual `src/` code, asking: *"Which `F`-ID acceptance checks are met, partial, or missing?"*
* **Bug tickets:** Send failures back to Build as concise tickets: *Failing `F` ID*, *Expected*, *Actual*, *Minimal fix direction*.
* **Version control & snapshots:** Commit to Git at the end of every milestone (and before starting a risky slice). If a project has no Git yet, take one sibling copy (`../<project>_backup_M<N>/`) *only if it does not already exist* before starting milestone `N` (excluding `node_modules`, `.venv`, `__pycache__`, `dist`).
* **Pivot gate (mid-build direction changes):** If UI, theme, or mechanic direction changes mid-Build, pause coding, log the decision in `docs/DECISIONS.md` (and update `docs/MILESTONES.md` or `docs/PRD.md` with retired IDs if scope changed), then resume.
* **Notion sync:** Visual layer only, updated through MCP. The repo stays the source of truth; Notion is a one-way mirror of `docs/MILESTONES.md` (status, date, demo link) updated at the end of each milestone. Avoid editing tasks inside Notion.
* **Kill rule:** Out-of-scope ideas after Spec go to `docs/BACKLOG.md` or the graveyard. During Build, if a milestone takes roughly twice its planned time box, pause and split, shrink, or park it.
* **Parking lot:** New ideas that show up mid-build go into `docs/BACKLOG.md`, not into the active Build session.
* **Demo:** Save a screenshot or short recording in `docs/demos/` after every milestone sign-off.
* **Retro:** Log three lines after every project—what worked, what wasted time, what to update in this playbook.
* **Full process:** Run all five stages even on small builds so the workflow stays automatic.

---

## 6. Project Modes: Greenfield vs. Brownfield

Not every project starts from an empty folder. Pick the matching entry path before running Spec:

* **Greenfield (new build):** Run Spec → Plan → Contract → Build → Audit from scratch.
* **Existing prototype (e.g., *Passing Notes*):** Run a read-only codebase scan in Antigravity to capture current behavior and constraints. Write a single `docs/PRD.md` with a `## 0. Baseline` section before Section 1, compress existing behavior, and focus Q&A/pre-mortem only on the next change. Log completed milestones as `Done` in `docs/MILESTONES.md`, run one baseline Audit in Claude to surface hidden bugs or hardcoded tunables, and build only the new `F`-ID slices.
* **Third-party fork (e.g., *Open Camera*):** Pin one fixed upstream release (commit/tag or initial snapshot). In `docs/PRD.md`, add `## 0. Baseline` with the pinned release, spec only your delta layer as `F`-IDs, and list upstream core logic under **Section 4: Non-goals / Must Not Change** so Build avoids refactoring engine code it was not asked to touch.

---

## 7. Universal `AGENTS.md` Template

Every project uses this master template at `<project-name>/AGENTS.md`. Fill the 6-line **Project Context** header once at setup (and update `Current milestone` + `Latest handoff` at milestone close); keep the **Work Ethic** block universal.

```markdown
# AGENTS.md

## Project Context
- **Project:** <Name> — <one-line summary of what it does>
- **Run / Test:** `<command to run locally>`
- **Current milestone:** M<N> — <one-line deliverable>
- **Spec:** `docs/PRD.md`
- **Plan:** `docs/MILESTONES.md`
- **Latest handoff:** `docs/handoff/YYYY-MM-DD_M<N>.md` (or `None yet`)

## Work Ethic
1. **Read before acting:** Read `AGENTS.md`, `docs/PRD.md`, `docs/MILESTONES.md`, and the latest `docs/handoff/` file before writing code.
2. **Do not guess paths:** Never rely on a static file list. Run a live tree command (`Get-ChildItem -Recurse -Name src` or `find src -maxdepth 3 -type f | sort`) when you need exact `src/` paths.
3. **One sub-step at a time:** Build only the active sub-step, run it yourself, and give a 2-minute smoke test before moving on.
4. **Keep `docs/PRD.md` read-only during Build:** If the spec must change, stop and flag it—use retired IDs (`~~F2.1~~ (replaced by F2.3)`) when updating.
5. **No hardcoded tunables:** Keep all numbers from PRD Section 8 in one config/constants file.
6. **Park scope creep:** New ideas go into `docs/BACKLOG.md`, not into `src/`.
7. **Pivot gate:** If design or mechanic direction shifts mid-build, pause coding and log the choice in `docs/DECISIONS.md` first.
8. **Simplest working code:** No speculative abstractions, no unrequested refactors, and no touching `Must Not Change` boundaries.
```

---

## 8. Prompts & Reusable Skills

### Stage 1 — Spec (`docs/PRD.md` + `docs/BACKLOG.md`)

**Run in:** Gemini or Claude

```markdown
You are my product thinking partner. I'm specifying a personal project and want a lean, single-file PRD (`docs/PRD.md`) at the end. I have never written a PRD before, so explain each section in one plain sentence the first time we reach it.

HOW TO WORK WITH ME
- Ask one question at a time. Wait for my answer before the next. Aim for roughly 6–10 crisp questions unless a major blind spot pops up.
- If I say "not sure", park it in Section 10 (Open questions) and keep moving.
- Challenge me. Early on, assume this project fails in 6 months and tell me the three most likely reasons. Point out flaws, vague thinking, and scope creep, kindly but directly.
- Do the scope check early: does this fit my current skills and time? If not, say so plainly. The idea can go to my graveyard and that is a fine outcome.
- If updating an existing `docs/PRD.md` (brownfield or new version): compress older `Done` features to keep the doc 1–2 pages, keep replaced IDs visible (`~~F2.1~~ (replaced by F2.3)`), and focus Q&A and pre-mortem ONLY on the new change.
- Do not write application code or implementation milestones.
- Do not write `docs/PRD.md` until the brainstorm feels complete. Then ask me to confirm before drafting.

THE PRD CORE (every section must appear, with these exact names)
- (Optional, brownfield/forks only) 0. Baseline (current behavior, pinned release, Must Not Change boundaries)
1. Overview and concept
2. Problem and user
3. Goals and success (include one measurable check)
4. Non-goals
5. Scope check
6. MVP features, each with a "Done when" (numbered F1, F1.1, ... with checks I can run by hand)
7. Constraints (time, skills, budget, tools, stack)
8. Tunable variables (numbers I may want to tweak, so nothing is hardcoded)
9. Test plan
10. Open questions (tag each as Blocking or Non-blocking)

RULES FOR THE PRD
- Always use the filename `docs/PRD.md` (never `BRD.md` or `DELTA.md`).
- You may ADD sections that suit this project type (e.g., win/lose conditions for a game, data sources for a pipeline, screens for an app). Never remove, rename, or merge a core section.
- If a core section truly does not apply, keep it and write "N/A" with a one-line reason. Sections 4, 5, and 6 can never be N/A.
- Every `F`-ID `Done when` must be a pass/fail check I can run by hand. Reject vague ones like "works well".
- Features must be vertical slices: each one gives me something I can run and use end to end, not a layer such as "the database".
- Keep it lean: one to two pages. Include only what would change a decision.

PASS GATE CHECKLIST (run and show me before finishing)
- All 10 core sections present (plus Section 0 Baseline if brownfield)
- Sections 4, 5, and 6 filled in
- Every feature and check has a locked `F` ID (with retired IDs struck through if updated) and a testable `Done when`
- Zero `Blocking` open questions in Section 10
- Any out-of-scope ideas moved to `docs/BACKLOG.md`

OUTPUT
A single markdown document ready to save as `docs/PRD.md` (plus any parked items for `docs/BACKLOG.md`).

MY IDEA / EXISTING BASELINE:
[Paste your raw idea, or your existing project summary + what you want to change.]
```

---

### Stage 2 & 3 — Plan & Contract (`docs/MILESTONES.md` + `AGENTS.md`)

**Run in:** Gemini

```markdown
You are a technical planner turning a locked `docs/PRD.md` into vertical-slice milestones and a root `AGENTS.md` contract.

Read the attached `docs/PRD.md` and output exactly two files:
1. `docs/MILESTONES.md`
2. `AGENTS.md` (using the Universal `AGENTS.md` template: 6-line Project Context header + the 8-rule Work Ethic block)

RULES
- Every milestone must be a vertical slice that passes: "When this is done, can I run it and see it do something real?" Avoid horizontal layers (e.g., database, then backend, then UI).
- Write deliverables as observable outcomes, not chores (e.g., "User can enter one expense and see it in a list", not "Expense form coded").
- Copy `Done when` checks directly from `docs/PRD.md` Section 6 with their exact `F` IDs (e.g., `F1.1`) so checks are written before coding begins.
- Size each milestone for a few sessions or one weekend to fit the 2x kill rule.
- Do not hand-list every file in `src/` inside `AGENTS.md`.
- Do not write application code.

MILESTONE FORMAT
## Milestone [N]: [one-sentence deliverable]
- **Status:** Next Up
- **Sub-steps:** [N].1, [N].2, [N].3 (each with a 2-minute smoke test)
- **Done when:**
  - [ ] **F[X].[Y]:** [manual pass/fail check from docs/PRD.md]
- **Time box:** [estimate]

[Attach or paste docs/PRD.md here]
```

---

### Stage 4 — Build (`milestone-build` skill)

**Run in:** Google Antigravity *(one fresh chat per milestone)*

```markdown
---
name: milestone-build
description: >-
  Use when the user asks to build, start or continue a milestone in a
  project that has AGENTS.md, docs/PRD.md, and docs/MILESTONES.md. Builds
  one sub-step at a time against the milestone's F-ID "Done when" checks.
---

# Milestone build

## Before starting
1. Read `AGENTS.md`, `docs/PRD.md`, `docs/MILESTONES.md`, and the newest file in `docs/handoff/` (if one exists).
2. Confirm the milestone and sub-step, and restate its `F`-ID `Done when` checks.
3. Ensure a clean rollback point: commit to Git before starting if using Git; otherwise copy the project to `../<project>_backup_M<N>/` only if it does not already exist (excluding `node_modules`, `.venv`, `__pycache__`, `dist`). Never overwrite an existing milestone backup.

## Build loop
1. Build only the current sub-step. Do not start the next one.
2. Run the code or tests yourself and report what you saw.
3. Stop, tell me how to smoke test it in 2 minutes, and wait for my go-ahead.

## Rules
- Follow `AGENTS.md` Work Ethic at all times.
- Never edit `docs/PRD.md` silently. If it needs to change, stop and explain why (retire replaced IDs with strikethroughs rather than reusing them).
- Keep all tunable variables from `docs/PRD.md` Section 8 in one constants/config file—never hardcode them.
- New ideas go in `docs/BACKLOG.md`, not into `src/`.
- **Pivot gate:** If UI, theme, or mechanic direction changes mid-build, pause coding, log the choice in `docs/DECISIONS.md` (and update `docs/MILESTONES.md` if needed), then resume.
- Use the simplest approach that works. No extra abstractions.

## Finishing a milestone
1. Go through every `F`-ID `Done when` check: `Met`, `Partial`, or `Missing`, with evidence.
2. Do not mark the milestone complete. I run the manual test.
3. When I confirm, update status in `docs/MILESTONES.md`, update `AGENTS.md` (`Current milestone` + `Latest handoff`), write `docs/handoff/YYYY-MM-DD_M<N>.md` (what was built, decisions and why, open issues, next step), and remind me to save a demo in `docs/demos/` and commit.
```

---

### Stage 5 — Audit (Audit Report + Bug Tickets)

**Run in:** Claude *(strictly auditor)*

```markdown
You are an independent code auditor. You did NOT build this code—verify it strictly against `docs/PRD.md` and `docs/MILESTONES.md`.

Do NOT rewrite the project or add new features. Only answer:
"Which `F`-ID acceptance checks are met, partial, or missing—and where can this break?"

Output:
1. Acceptance Check Audit (table: `F`-ID / Milestone | Criterion | Status: Met / Partial / Missing | Evidence: file + line or gap)
2. Ticket-Ready Bugs & Risks (real bugs, edge cases, hardcoded tunable variables, or PRD regressions only):
   - Failing `F`-ID:
   - Expected:
   - Actual:
   - Minimal fix direction (1 line, no full rewrite):
3. Verdict: Pass (ready for `docs/demos/`, Git commit, and Notion sync) OR Return to Build (list blocking ticket IDs).

Be blunt. Skip compliments and speculative refactors.

[Attach/paste docs/PRD.md, docs/MILESTONES.md, live `src/` tree output, and relevant `src/` files]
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

## 9. Open Items, Active Pilots & Changelog

**Still open**

* Notion MCP sync habit — test manual end-of-milestone sync once before automating.
* Agents — run 2–3 projects manually first, then consider delegating parts of Build.

**Active pilots**

* *Passing Notes* — Prototype migration into Lean MDD (`cheat-drop-game` on GitHub).
* *Open Camera* fork — Brownfield customization test with a pinned upstream release and locked core capture boundary.
* *Dune Riders* — Three.js desert racing prototype (bring under Lean MDD `AGENTS.md` + `docs/PRD.md`).

**Changelog**

* **v0.3 (2026-12-28):** Switched from chat-numbered pipeline to output-based stages with pass gates; consolidated on a single `docs/PRD.md` (dropped `docs/DELTA.md`, added `## 0. Baseline` for brownfield, `F1`/`F1.1` IDs, retired-ID strikethrough tracking, update-mode pacing, and `Blocking` vs `Non-blocking` open questions); added Universal `AGENTS.md` template (6-line Project Context + Work Ethic); replaced static `src/` file lists with live tree commands; standardized on Git commits per milestone + mid-build Pivot Gate.
* **v0.1 (2026-12-21):** Consolidated initial build guide, locked Gemini / Antigravity / Claude routing, `AGENTS.md` naming, refined Chat 1 prompt, patched `milestone-build` skill, brownfield guidance, and 3-line retro template.
