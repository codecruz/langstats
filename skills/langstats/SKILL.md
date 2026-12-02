---
name: langstats
description: Show language activity, configure langstats, generate the GitHub profile README snippet, or publish it when the user asks.
---

# Langstats

Use the launcher in the installed plugin. Resolve the plugin root from this
skill's location by going up two directories. On macOS and Linux run
`sh "<plugin root>/scripts/run"`. On Windows PowerShell run
`& "<plugin root>/scripts/run.cmd"`. Append the appropriate arguments below.

- Statistics: `stats`, optionally with `--days N` or `--project NAME`.
- README snippet: `snippet --copy`. Show the entire block including markers.
- Bar style: `style` to list styles or `style <name or symbols>` to change it.
- Publish: `publish` when requested. Use `publish --dry-run` for a preview.

For setup, run `doctor` and `config show`. Ask the user how they want to
publish. They can connect the GitHub CLI using `gh auth login`, use an
existing local clone with `config set readme_repo_path <path>`, or choose
`config set mode manual` and paste the snippet themselves.

For automatic publishing, confirm the destination repository and section,
and save changes with `config set readme_repo <owner/repo>` and
`config set section <name>`. If the README lacks markers, use
`insert-markers` after the user confirms the change. Ask whether to enable
publishing at session end with `config set auto_publish true`. Preview the
result with `publish --dry-run`. Use `config set` for configuration changes.

If no activity is recorded, ask the user to check that the Langstats hooks
are trusted in Codex. Codex activity comes from `apply_patch` edits. Statistics
need at least two recorded events to calculate an interval.
