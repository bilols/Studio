# Studio

The hub for Bill's Grease Blocks family of projects. It holds how the projects fit together, what was decided and why,
which versions work together, and where each project stands. It holds no product code.

Every AI workspace (Claude projects, ChatGPT projects, Gemini) gets this folder, and each product repo's `CLAUDE.md` or
`AGENTS.md` points here. A chat that needs to know how the pieces fit reads this, not its own memory.

| File | What it is |
|---|---|
| `map.md` | The projects, their layers, what depends on what, and the repos |
| `decisions.md` | Decisions with dates and reasons, newest first |
| `compatibility.md` | Which versions of the shared packages each product needs |
| `cleanup_plan.md` | The 2026-11-16 reorganization: tasks per project and the order of work |
| `status/<project>.md` | One page per project: what it is, where it lives, where it stands, what's next |

## Rules for every project

- **Long text goes in files,** in the project's own repo (plans, reports, reviews). This hub gets the cross-project
  view: a decision, a status line, a version.
- **Keep status pages current:** update a project's page when a milestone lands or its next step changes.
- **No backups in the repos:** delete backup folders, old phase output and temporary leftovers more than two phases old.
  Git holds the history.
- **Writing:** plain US English, natural contractions, no em dashes.
