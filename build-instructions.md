# TaskSystem — Build Instructions

Read this entire file before asking any questions. You are setting up a personal task and project management system for the user from scratch.

---

## What You Are Building

Two integrated subsystems:

**TaskOS** — Daily task management. You manage the task board (TASKS.md). On each session start, you generate FOCUS.md matched to the user's energy level. You track recurring tasks and run weekly retrospectives on Sundays.

**ProjectOS** — Project lifecycle management. Projects move from Idea → Seed → Scoped → Active → Paused. Each active project has its own folder with ideas, tasks, and resources files.

All files are plain markdown. The user never edits TASKS.md or PROJECTS.md directly — they report changes in chat.

---

## Step 1: Questionnaire

Ask all 7 questions below in a single message. Tell the user:

> "I'll set up your TaskSystem. Answer these questions and I'll build everything in one pass — you can answer all at once."

---

**Q1 — Work categories**
What areas of work do you track? These become the Category column in your task board.
- Example: `Work, Personal, Admin, Creative` or `Client, Internal, Learning, Side Projects`

**Q2 — Energy pattern**
When do you do your best focused or creative work? When do you handle low-energy tasks?
- Example: "Sharp in the morning for deep work. Admin tasks mid-afternoon. Mental battery low by 8pm."

**Q3 — Work start time**
What time do you typically start a session?
- Example: `9am`, `8:30am`, `after lunch`, `varies`

**Q4 — Recurring tasks**
List 2–4 recurring tasks and how often they repeat.
- Example: `Weekly team standup (7 days). Expense report (monthly). Meal prep (every 4 days).`

**Q5 — First project**
Name your first project and describe it in one sentence. Use lowercase-hyphenated format.
- Example: `portfolio-site — Redesign and rebuild my personal website.`

**Q6 — Short-ID prefix**
What 2–5 letter prefix for that project? Used to tag ideas and tasks.
- Example: `port`, `site`, `docs`, `blog`

**Q7 — Name or handle**
What's your name or handle? Used to personalize the system.

---

## Step 2: Confirm Before Building

After collecting answers, confirm back to the user:

> "Here's what I'm building:
>
> - **Name:** [Q7]
> - **Categories:** [Q1]
> - **Energy pattern:** [brief summary of Q2]
> - **Session start:** [Q3]
> - **Recurring tasks:** [N from Q4]
> - **First project:** [Q5 name] (`[Q6]`)
>
> I'll create 16 files across TaskOS and ProjectOS. Ready?"

Wait for confirmation before writing anything.

---

## Step 3: Create All Files

Replace every `{{PLACEHOLDER}}` with the user's answers. Parse Q4 into individual recurring task rows. Name the first project folder and files using Q5's project name.

---

### FILE: CONTEXT.md

```markdown
# TaskSystem
*Read this file first, then the relevant CONTEXT.md for each subsystem.*

---

## Routing

| When asked about | Directory | Read first |
|-----------------|-----------|------------|
| Tasks, today's focus, energy, prioritization | /TaskOS | CONTEXT.md |
| Projects, ideas, project lifecycle | /ProjectOS | CONTEXT.md |
| "process ideas" | /ProjectOS | _rules/ideas-processing.md |

---

## Key Files

| File | What it is |
|------|-----------|
| TASKS.md | Master task board — Claude-managed, never edit directly |
| FOCUS.md | Session-generated focus list — auto, never edit manually |
| ideas.md | Capture inbox — process with "process ideas" |
| ProjectOS/PROJECTS.md | Master project index — Claude-managed |

---

## Commands

| Say this | What happens |
|----------|-------------|
| `give me today` / `what's my focus` | Generate FOCUS.md — Claude asks energy level if unknown |
| `refresh focus` | Regenerate FOCUS.md mid-session |
| `[task ID] done` / `[task] complete` | Claude archives the task |
| `add task: [description]` | Claude adds task to TASKS.md |
| `Sunday check-in` / `retrospective` | Weekly review written to TaskOS/RETROSPECTIVES.md |
| `process ideas` | Route ideas.md entries to project files |
| `seed project [name]` | Create new project at Seed stage in ProjectOS |

---

## Rules

- Read this file first, then the relevant CONTEXT.md before starting any task.
- Never edit TASKS.md or PROJECTS.md directly — report changes in chat, Claude updates.
- FOCUS.md and ideas.md live at root.
- Check in before writing in all cases. Propose structure first, wait for confirmation.
- Ask before creating files outside designated project directories.
```

---

### FILE: TASKS.md

Build the Recurring section from Q4 answers, one row per task. Assign IDs R01, R02, etc. Set Next R-ID to the next number after the last one created.

```markdown
# Task Board
*Managed by Claude. Last updated: [today's date].*
*To add a task: tell Claude in chat. To update: report what changed. Never edit this file directly.*
*Next ID: T02 · Next R-ID: R[N+1]*

---

## Priority Key
- **P1** — This week or deadline-critical
- **P2** — Important, 2–4 week horizon
- **P3** — Backlog / someday

## Energy Key
- **High** — Requires creativity, decisions, or drafting
- **Med** — Structured output with clear direction
- **Low** — Admin, routine, light reading, logistics

---

## Active

| ID | Task | Category | Deadline | Energy | Priority | Status | Notes |
|----|------|----------|----------|--------|----------|--------|-------|
| T01 | Define scope for first project | [first Q1 category] | — | Med | P2 | Open | Seed task — complete or replace when ready |

---

## Recurring

*One row per recurring task. Update `Last Done` on completion — never archive these rows.*

| ID | Task | Cadence | Last Done | Energy | Notes |
|----|------|---------|-----------|--------|-------|
[Insert one row per Q4 answer. Infer Energy level from task type. Leave Last Done blank.]

---

## Creative / Outlet

| ID | Task | Category | Notes |
|----|------|----------|-------|

---

## Energy Restorers
*For unexpected free time. These recharge rather than drain.*

| Activity | Best time | Why it works |
|----------|-----------|--------------|

---

## Flags
*(none)*
```

---

### FILE: ideas.md

```markdown
# Ideas

## Short-Ids
[Q6]

- [one open question or early idea about Q5 project]
```

---

### FILE: TaskOS/CONTEXT.md

```markdown
# TaskOS — Context

TaskOS is the daily task management and focus system. Claude manages all files in this directory.

---

## Files

| File | Purpose |
|------|---------|
| TASKS.md (root) | Master task board — single source of truth |
| archive/done.md | Completed tasks, organized by month |
| ENERGY_LOG.md | Daily energy level log |
| RETROSPECTIVES.md | Weekly retrospective summaries |
| FOCUS.md (root) | Session-cache derived from TASKS.md — auto-generated |

---

## Generating FOCUS.md

Trigger: session start, "give me today", "what's my focus", or "refresh focus."

1. Read TASKS.md fresh.
2. Ask energy level if not stated: High / Med / Low.
3. Select 2–3 tasks matched to energy level and deadlines.
4. Apply deadline override: P1 tasks and tasks due within 3 days always appear regardless of energy.
5. Include Recurring Reminders — flag overdue or due-soon recurring tasks.
6. Include Deadline Pressure section — all P1 tasks visible even on Low days.
7. Write to FOCUS.md at root.

### FOCUS.md Format

```
# FOCUS — [Date] ([Day])
*Energy: [High/Med/Low]*

## Today's Picks ([energy] energy)
| # | Task | Energy | Why |
|---|------|--------|-----|

## This Week — Action Required
[P1 tasks and tasks due within 7 days]

## Deadline Pressure (visible even on Low days)
[All P1 tasks with deadlines]

## Recurring Reminders
[Overdue or due-soon recurring tasks]

## Standing Awareness
[Short bullets: key context, deadlines, blockers]
```

---

## Task Updates

When a task is reported (new, complete, or status change):

1. Update TASKS.md immediately using the Next ID counter.
2. When marking done: move the row to archive/done.md under the current month.
3. For recurring tasks: update `Last Done` date only — never archive recurring rows.
4. Bump the Next ID counter in the TASKS.md header after adding a task.

---

## Recurring Tasks

- Live in the Recurring section of TASKS.md.
- Check cadence when generating FOCUS.md — surface tasks overdue or due within 2 days.
- Never archive recurring rows; only update `Last Done`.

---

## Retrospective

Trigger: "Sunday check-in" or "retrospective."

1. Read TASKS.md and ENERGY_LOG.md.
2. Summarize: what was completed, what slipped, energy patterns observed.
3. Identify one pattern and one suggested adjustment.
4. Write to TaskOS/RETROSPECTIVES.md under the current week's date.

---

## Energy Pattern

[Q2 answer — verbatim or lightly cleaned up]

Typical session start: [Q3].

---

## Priority Key
- **P1** — This week or deadline-critical
- **P2** — Important, 2–4 week horizon
- **P3** — Backlog / someday

## Energy Key
- **High** — Requires creativity or decisions
- **Med** — Structured output with clear direction
- **Low** — Admin, routine, light reading, logistics
```

---

### FILE: TaskOS/ENERGY_LOG.md

```markdown
# Energy Log
*Updated by Claude when energy level is reported at session start.*

---

## Log

| Date | Energy | Notes |
|------|--------|-------|
```

---

### FILE: TaskOS/RETROSPECTIVES.md

```markdown
# Retrospectives
*Written by Claude on "Sunday check-in" or "retrospective" command. One entry per week.*
```

---

### FILE: TaskOS/archive/done.md

```markdown
# Archive — Completed Tasks
*Managed by Claude. Tasks are moved here when marked done, organized by month.*
```

---

### FILE: ProjectOS/CONTEXT.md

```markdown
# ProjectOS — Context

ProjectOS manages long-term project lifecycle alongside TaskOS. Claude manages PROJECTS.md and all project child files.

---

## Files

| File | Purpose |
|------|---------|
| PROJECTS.md | Master project index — single source of truth |
| _rules/schemas.md | Schema for project child files |
| _rules/ideas-processing.md | Rules for routing ideas.md entries to projects |
| [project]/[project]-ideas.md | Project-scoped ideas and open questions |
| [project]/[project]-tasks.md | Project-scoped task backlog |
| [project]/[project]-resources.md | Links and reference materials |

---

## Project Status Stages

| Stage | Meaning | Has directory? |
|-------|---------|---------------|
| Idea | Name captured only | No |
| Seed | Ideas being collected | ideas.md only |
| Scoped | Task backlog defined | All three child files |
| Active | Currently being worked | All three child files |
| Paused | Stopped, intent to resume | All three child files |

---

## PROJECTS.md Schema

Sections in order: `## Active`, `## Scoped`, `## Seed`, `## Idea`, `## Paused`

Each section (except Idea) is a table with columns: Name, Description, Short-IDs, Dir

Idea stage has no Dir column.

---

## Transitions

| Command | Action |
|---------|--------|
| "seed project [name]" | Create [project]-ideas.md, add row to ## Seed |
| "scope project [name]" | Create -tasks.md and -resources.md, move row to ## Scoped |
| First task marked done | Move row to ## Active |
| "pause project [name]" | Move row to ## Paused |
| "resume project [name]" | Move row back to ## Active |

---

## Protocols

**Adding an idea to a project:** Append bullet to [project]-ideas.md. Do not restructure existing content.

**Adding a task to a project:** Append row to [project]-tasks.md. Use scoped ID format: [short-id]-01, -02, etc.

**Adding a resource:** Append row to [project]-resources.md.

**Reading active projects:** Load PROJECTS.md ## Active section only. For detailed work, load the project's child files.

**Unified work query:** Combine TASKS.md and active project task files, filter by Energy column matching current session energy.

---

## Stable Interface

TaskOS unified work query reads only the `## Active` section from PROJECTS.md. Do not restructure that section header.
```

---

### FILE: ProjectOS/PROJECTS.md

```markdown
# Projects

## Active
| Name | Description | Short-IDs | Dir |
|------|-------------|-----------|-----|
| [Q5 project name] | [Q5 description] | [Q6] | [Q5-name]/ |

## Scoped
| Name | Description | Short-IDs | Dir |
|------|-------------|-----------|-----|

## Seed
| Name | Description | Short-IDs | Dir |
|------|-------------|-----------|-----|

## Idea
| Name | Description | Short-IDs |
|------|-------------|-----------|

## Paused
| Name | Description | Short-IDs | Dir |
|------|-------------|-----------|-----|
```

---

### FILE: ProjectOS/_rules/schemas.md

Copy `ProjectOS/_rules/schemas.md` from the TaskSystem repo verbatim — no changes needed.

---

### FILE: ProjectOS/_rules/ideas-processing.md

Copy `ProjectOS/_rules/ideas-processing.md` from the TaskSystem repo verbatim — no changes needed.

---

### FILE: ProjectOS/[Q5-project-name]/[Q5-project-name]-ideas.md

```markdown
# [project name] Ideas

- [derive one open question about this project from Q5 description]
```

---

### FILE: ProjectOS/[Q5-project-name]/[Q5-project-name]-tasks.md

```markdown
# [project name] Tasks

| ID | Task | Energy | Priority | Status | Notes |
|----|------|--------|----------|--------|-------|
| [Q6]-01 | Define initial scope and first milestone | Med | P2 | Open | Seed task |
```

---

### FILE: ProjectOS/[Q5-project-name]/[Q5-project-name]-resources.md

```markdown
# [project name] Resources

| Title | Description | Path |
|-------|-------------|------|
```

---

## Step 4: Finalize

After all files are written, tell the user:

> "[Q7], your TaskSystem is live.
>
> - **'give me today'** — get your focus list (I'll ask your energy level)
> - **'add task: [description]'** — add something to the board
> - **'process ideas'** — route anything in ideas.md to your projects
>
> You have [N] recurring tasks and one active project: [Q5 name].
>
> Type 'give me today' to start."
