# TaskSystem
*Read this file first, then the relevant CONTEXT.md for each subsystem.*

---

## Routing

| When asked about | Directory | Read first |
|-----------------|-----------|------------|
| Tasks, today's focus, energy, prioritization | /TaskOS | CONTEXT.md |
| Projects, ideas, project lifecycle | /ProjectOS | CONTEXT.md |
| "process ideas" | /ProjectOS | _rules/ideas-processing.md |
| 6-month planning, strategic direction, what matters this month | /OrchestratorOS | CONTEXT.md |

---

## Key Files

| File | What it is |
|------|-----------|
| TaskOS/TASKS.md | Master task board — Claude-managed, never edit directly |
| FOCUS.md | Session-generated focus list — auto, never edit manually |
| ideas.md | Capture inbox — process with "process ideas" |
| ProjectOS/PROJECTS.md | Master project index — Claude-managed |

---

## Commands

| Say this | What happens |
|----------|-------------|
| `give me today` / `what's my focus` | Generate FOCUS.md — Claude asks energy level if unknown |
| `start orchestrator` | Load OrchestratorOS — reads tracks, work-log, and surfaces focus for the week |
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
