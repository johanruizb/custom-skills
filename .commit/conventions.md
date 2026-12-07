# Commit conventions

## Why

- `changelogMode` is `"none"`: no `CHANGELOG*`, `CHANGES*`, or `HISTORY*` exists at the repository root.
- Scopes match the affected skill directory (or `skills` for repo-wide changes), per `AGENTS.md`.

## Gotchas

- Skill edits that alter purpose or structure require a `README.md` catalog update in the same commit.
- Adding or removing a skill also updates the skill count and `Key Directories` table in `AGENTS.md` (and `README.md` entry) inside the same commit; directory name, frontmatter `name`, and README heading stay identical.
