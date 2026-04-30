# TaskSystem

A markdown-based personal task and project management system designed to run with Claude.

## What This Is

Two integrated subsystems:

- **TaskOS** — Daily task tracking with energy-level matching, deadline surfacing, and weekly retrospectives. Claude manages the task board; you report changes in chat.
- **ProjectOS** — Long-term project lifecycle management. Projects move from Idea → Seed → Scoped → Active → Paused. Each project gets its own folder with ideas, tasks, and resources.

A session starts with "give me today" — Claude reads your tasks, asks your energy level, and returns a focused pick list.

## Structure

```
TaskSystem/
├── build-instructions.md   # Give this single file to Claude to set up on any machine
├── CONTEXT.md              # Entry point — Claude reads this first every session
├── TASKS.md                # Master task board (Claude-managed, never edit directly)
├── FOCUS.md                # Generated each session (auto, lives at root)
├── ideas.md                # Capture inbox — process with "process ideas"
├── TaskOS/
│   ├── CONTEXT.md          # TaskOS behavior spec
│   ├── ENERGY_LOG.md       # Daily energy tracking
│   ├── RETROSPECTIVES.md   # Weekly reviews
│   └── archive/done.md     # Completed tasks by month
└── ProjectOS/
    ├── CONTEXT.md          # ProjectOS behavior spec
    ├── PROJECTS.md         # Master project index (Claude-managed)
    ├── _rules/             # Routing and schema rules
    │   ├── schemas.md
    │   └── ideas-processing.md
    └── [project-name]/     # One folder per project
        ├── [project]-ideas.md
        ├── [project]-tasks.md
        └── [project]-resources.md
```

## Getting Started

**New setup:** Give `build-instructions.md` to Claude and type `setup`. Answer 7 questions. Claude personalizes and rebuilds everything in one pass.

**Already configured:** Open Claude, point it at this folder, say "give me today."

## Key Commands

| Say this | What happens |
|----------|-------------|
| `give me today` | Generates FOCUS.md matched to your energy level |
| `refresh focus` | Regenerates FOCUS.md mid-session |
| `[task] done` | Claude archives the task |
| `add task: [description]` | Claude adds it to TASKS.md |
| `process ideas` | Routes ideas.md entries to project files |
| `seed project [name]` | Creates a new project at Seed stage |
| `Sunday check-in` | Weekly retrospective written to TaskOS/RETROSPECTIVES.md |
