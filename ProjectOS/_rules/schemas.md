# ProjectOS — Schemas

Read this file before creating or writing to any project child file (`[project]-ideas.md`, `[project]-tasks.md`, `[project]-resources.md`).

---

## [project]-ideas.md

```
# [project] Ideas

- single idea

category
- grouped idea 1
- grouped idea 2
```

Idea groups use a plain-text label on its own line (no `#`, no markdown heading) followed by a bullet list.

---

## [project]-tasks.md

```
# [project] Tasks

| ID | Task | Energy | Priority | Status | Notes |
|----|------|--------|----------|--------|-------|
| proj-01 | task description | Low | P2 | Open | — |
```

Energy: High / Med / Low. Priority: P1 / P2 / P3. Status: Open / Done.
Task IDs use scoped prefix: `[short-id]-01`, `[short-id]-02`, etc., incrementing.

---

## [project]-resources.md

```
# [project] Resources

| Title | Description | Path |
|-------|-------------|------|
| Label | What it is | url or file path |
```
