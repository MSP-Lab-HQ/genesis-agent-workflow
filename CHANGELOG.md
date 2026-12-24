# Changelog

## 0.1.0 (first public version)

- **`task-handoff`**: a manual-only skill for Claude Code and Codex that exports a task to one Markdown packet and imports it with checks on the checkout, the criteria and every proof.
- **Working rules** (optional): nine lines for `AGENTS.md`.
  - *Mission completion guard*: remaining work is sorted into five classes, and only a release blocker or an unmet mandatory criterion is worked on. An unmet criterion cannot be relabelled as a limitation.
  - *Resource-aware execution*: evidence is reused while it is valid, checks and heavy runs follow the risk and the machine, and extra agents, handoffs or parallel work need a reason.
- Install, update and uninstall commands for PowerShell and bash. Update checks the source and the installed folder before it replaces anything.

Known limits: see `README.md`, "Supported platforms" and "Limits".
