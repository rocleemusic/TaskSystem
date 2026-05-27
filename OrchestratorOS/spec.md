# OrchestratorOS — Build Spec

---

## The Problem

You have a task system. It works at the task level. But when energy is low, you open it and the high-level work — the tracks that matter over months, not days — has no way to surface itself. You close the app and handle whatever is loudest. The strategic layer drops.

OrchestratorOS is a layer you add when that starts happening. It sits above TaskOS and ProjectOS and gives you a single dashboard that works even when you have nothing left.

---

## Architecture

Three tiers:

| Layer | Handles | Entry point |
|---|---|---|
| **TaskOS** | Daily tasks, energy matching, recurring work | `give me today` |
| **ProjectOS** | Project lifecycle, scoped backlogs | `seed project [name]` |
| **OrchestratorOS** | Multi-month tracks, energy windows, strategic direction | `start orchestrator` |

OrchestratorOS reads down — tracks reference TaskOS for specific tasks. TaskOS does not need to know OrchestratorOS exists.

---

## What You Build

```
OrchestratorOS/
├── CONTEXT.md          # Entry point — Claude reads this on "start orchestrator"
├── spec.md             # This file — build reference
├── timeline.md         # Calendar, energy windows, key dates
├── tracks.md           # Dashboard — one row per track
├── work-log.md         # Daily capture
├── coach.md            # Coaching rules for behavioral tracks
└── tracks/             # Per-track detail files
    └── [track-name].md
```

---

## Build Sequence

### Step 1 — Define Your Tracks

A track is any area of your life or work that has a multi-month horizon and needs consistent attention. Not a project (those live in ProjectOS). Not a task (those live in TaskOS). A track is a direction.

Start with 6–10. If you have more than 12, combine or cut.

For each track, answer:
- What is this trying to achieve?
- What's the timeframe?
- What's the energy cost? (High / Med / Low)
- What's the next action right now?

### Step 2 — Build the Files (in order)

1. `CONTEXT.md` — copy from template; fill in your session start protocol
2. `timeline.md` — map your calendar: phases, energy windows, key gates
3. `tracks.md` — dashboard table, one row per track
4. `tracks/[name].md` — detail file for each track that needs depth (not all tracks need one at first)
5. `work-log.md` — seed with today's entry
6. `coach.md` — copy from template; scope which tracks get coached

---

## File Specs

### `tracks.md` — Dashboard

A simple table. One row per track. The whole point is that it's scannable in under 60 seconds even on a low-energy day.

```markdown
# Tracks
*Dashboard. For detail, follow the link. Updated when you report changes — not speculatively.*

| Track | Status | Next Action |
|---|---|---|
| [Sleep](tracks/sleep.md) | [one-line status] | [single next action] |
| [Personal Brand](tracks/personal-brand.md) | [one-line status] | [single next action] |
```

Rules:
- Status is one sentence. Not a paragraph.
- Next Action is one thing. If you have three, pick the one that unblocks the others.
- Link to the detail file only if one exists. Plain text if not.

---

### `tracks/[name].md` — Detail File

Not every track needs a detail file at first. Create one when a track has enough depth that the dashboard row isn't enough.

```markdown
# [Track Name]

**Goal:** [What this track is trying to achieve]
**Horizon:** [Timeframe]
**Energy cost:** High / Med / Low
**Current status:** [One sentence]
**Next action:** [The single most important action right now]

---

## [Section — only if the track needs depth]

Add phases, window-specific plans, or notes here. Leave this blank until you need it.
```

See `tracks/example-track.md` for a fuller example with phases.

---

### `work-log.md` — Daily Capture

Three bullets maximum. Write it the same night — next-day entries lose the texture you actually need.

```markdown
## YYYY-MM-DD
- [thing I touched or built]
- [thing that surprised me or broke]
- [question or idea that surfaced]
```

Purpose: the weekly review pulls from this. You are not journaling — you are leaving material for your future self to route.

---

### `timeline.md` — Calendar and Energy Windows

Map your next 3–6 months. At minimum:

```markdown
| Month | Phase | Energy | Key Events |
|---|---|---|---|
| [Month] | [Phase name] | High / Med / Low | [What matters this month] |
```

Include:
- Phases (when are you free? when are you in crunch?)
- Energy windows (when can you push hard? when do you need to conserve?)
- Key gates (contract starts/ends, deadlines, events)

---

### `coach.md` — Coaching Rules

Scope this to your behavioral tracks — tracks where progress depends on consistency or mindset, not just execution. See `coach.md` in this folder for the template.

---

## Quality Gates

Before considering the build complete:

- [ ] `tracks.md` is scannable in under 60 seconds
- [ ] Every track has a next action that is specific (not "work on it")
- [ ] `work-log.md` has a seed entry
- [ ] `CONTEXT.md` session start protocol works from a cold read
- [ ] At least one coached track has a threshold defined in `coach.md`
- [ ] `timeline.md` covers the next 3 months at minimum

---

## Build History

### V1 — May 2026

Initial build. Flat `tracks.md` — one section per track, full detail inline. Sessions started with a complete read of the file. Worked for orientation but became heavy when energy was low. The full detail was always present whether or not it was needed.

### V2 — May 2026

Refactored to a two-tier system after noticing that low-energy sessions needed a lighter entry point.

Changes:
- `tracks.md` became a dashboard table with links to per-track detail files
- Detail moved to `tracks/[name].md` — only loaded when bandwidth allows
- Sleep added as a first-class track with a phased intervention plan
- `coach.md` added to govern coaching behavior for behavioral tracks
- Session start gained a check-in step before reading tracks

The insight: the dashboard needs to work at zero capacity. The detail files are for when you have room to think.
