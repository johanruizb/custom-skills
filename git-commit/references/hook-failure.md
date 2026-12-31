# Hook failure recovery

When `git commit` aborts in a hook:

1. Report the hook output and verify no commit was created (`git rev-parse HEAD` unchanged).
2. Act by failure kind — never pass `--no-verify` (`-n`):
   - **Mutating auto-fixer** (`trailing-whitespace`, `end-of-file-fixer`, `mixed-line-ending`, `prettier`,
     `eslint --fix`, `ruff`, `rustfmt`): the hook already rewrote staged files and left
     `MM`/`AM` in `git status`. Inspect the diff on those paths. If a file had unstaged
     human edits outside the task before committing, do **not** blind-stage the worktree
     (`git add` would sweep them in) — stage the task blob (`git hash-object -w` +
     `git update-index --cacheinfo`) or ask. Otherwise stage only the hook-reformatted
     task paths (`git add -- <paths>`) and retry `git commit`.
   - **Branch protection** (`no-commit-to-branch`): report the blocked branch and ask
     whether to switch to or create a feature branch.
   - **Check failure** (`tsc`, `clippy`, `cargo test`, `gitleaks`, syntax checks): fix
     only the specific issue reported within task scope, stage the fix, and retry.

**Completion criterion:** Either the specific hook issue or auto-fixer mutation is
resolved and committed cleanly, or the human has been given the exact block/branch
choice.
