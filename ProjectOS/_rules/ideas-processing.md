# Ideas Processing Rules

Run these rules when the user says "process ideas."

Source file: `ideas.md` at the root of your TaskSystem directory.

---

## Entry Types

| Entry format | Action |
|-------------|--------|
| Loose bullet with no `#short-id` tag | Skip — leave in place |
| Single bullet tagged `#short-id` | Append to `[project]-ideas.md` |
| `#short-id` block (multiple bullets) | Append each bullet to that project's ideas file |
| Category + `#short-id` block | Append as grouped entry with category label preserved |
| `[short-id]-[category]` compound tag | Create new row in PROJECTS.md ## Seed and add to ## Short-Ids |
| `## Project-name` header with bullets | Seed new project at Seed stage, create `[project]-ideas.md` |
| `## Project-name` header, no bullets | Create Idea stage row in PROJECTS.md only (no directory) |
| `## Project-name` already exists | Abort with message: "project already exists — use tagged bullets instead" |

---

## Short-Ids Section

- Maintained by Claude at the top of `ideas.md`.
- Auto-updated when projects are created or removed.
- Read-only for the user — Claude manages this list.

---

## Naming

- Project names are lowercase-hyphenated: `my-project`
- Format in PROJECTS.md: `my-project — brief description`

---

## After Processing

Report what was routed where. Leave untagged loose bullets in place — they are not ready to be assigned yet.
