## Desther AI

**The Code Editor for AI Agents.** A local-first desktop app that runs CLI coding
agents in parallel, each isolated in its own git worktree — so ten tasks can be in
flight at once without ever stepping on each other.

- **Parallel agents** — 10+ workspaces at once; bring your own agent (Claude Code,
  Codex CLI, OpenCode, Cursor, Copilot, Droid, Amp, and more). If it runs in a
  terminal, it runs here.
- **Fan-out** — send one prompt as N competing attempts, compare the diffs,
  promote the winner, discard the rest.
- **Audit Dashboard** — ten headless AI audits (security → accessibility) return
  0–100 scorecards, triageable findings, and an executive debrief.
- **Codebase Atlas** — a deep run maps the whole repo into an interactive map with
  a guided tour and drill-down explainers.
- **AI history search** — ask git log questions in plain English.
- **Built-in diff viewer, review and approvals** — Build/Plan/Explore modes with
  Ask/Auto/YOLO permission levels.
- **Private by default** — everything in a local SQLite DB under `~/.destherai`.
  Offline-capable, sign-in optional, zero telemetry.

Linux ships as a self-contained AppImage. macOS and Windows builds are on the way.

**→ [Full tour & download](https://www.desther.cz/desther-ai)**
