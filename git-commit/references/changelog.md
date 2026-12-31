# Changelog maintenance

Extend only the configured unreleased changelog. Never create a changelog file, and
never edit a `"release-owned"` changelog (maintained by release wizards, `.cz.toml`,
`release-please`, or `git-cliff`).

- **Eligible change:** an entry is earned when someone using the project can observe a
  difference or must adapt to one — new capability, changed behavior, bug fix,
  performance, security, removal, deprecation, or any breaking change (always). Judge
  the user effect, not the type alone: `feat`, `fix`, `perf`, `revert`, and removals
  default to eligible; `chore`, `docs`, `test`, `ci`, `build`, `style`, and internal
  `refactor` default to none unless the diff changes user-observable behavior;
  `.commit/conventions.md` overrides either way.
- **One bullet per user-visible change:** fold follow-up commits for an unreleased
  change into its existing bullet; split unrelated changes in one commit into separate
  bullets; delete the bullet when a revert cancels an unreleased change (a revert of
  released behavior earns its own entry).
- **User-impact wording:** state what changed for the user and name the affected
  feature, command, screen, API, or setting. One line, no conventional prefix, no
  commit hash unless the file links them. Skip implementation detail and internal
  process: no counts of findings/tests/issues, no module or file names or
  "refactor"/"cleanup" unless that name is part of the public surface, no "various
  improvements" or "misc fixes".
- **Category:** match the file's categories and order over the baseline. Keep a
  Changelog 1.1.0 baseline: `Added` (new capability), `Changed` (behavior change in
  existing capability), `Deprecated` (still works, slated for removal), `Removed`
  (capability removed), `Fixed` (bug fix), `Security` (vulnerability fix). Put a
  breaking change under its category and mark it the way the file marks breaking
  changes; with no precedent, prefix `**Breaking:**`.
- **Format:** read the top of the file first and copy its heading depth, bullet marker,
  `changelogLang`, diacritics, tense/voice, issue/PR link style, and `changelogOrder`
  (`prepend` or `append`) within the category. Write only under the unreleased section;
  leave released sections untouched.
- **Anti-duplicate:** check the unreleased section before writing. If a bullet already
  covers the change (including uncommitted human edits), add nothing; ask before
  editing or staging human edits.

**Completion criterion:** Every eligible change has exactly one accurate bullet under
the right category matching the file's language and format, staged in the commit;
internal-only changes leave the changelog untouched.
