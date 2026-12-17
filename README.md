# jira-tasks-planner

An Agent Skill that generates, versions, and iteratively refines technical implementation plans from **Jira tasks** (via Jira MCP), cross-referencing issue descriptions, comments, links, and UI screenshots against the current repository codebase.

Compatible with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and any agent supporting the [Agent Skills](https://agentskills.io) format (`skills/<name>/SKILL.md`).

---

## Features

- **User-guided Jira scope:** plan specific tasks (`IT-123`), a board column/status, your own tasks, or a custom JQL — never assumes a column silently.
- **Immutable plan versioning:** every run creates `plans/NNN--yyyy-mm-dd-hhmm/` with `plan.md`, `gap-analysis.md`, `impact-map.md`, and `risks.md`, using prior versions as input to refine and document changes.
- **Works with incomplete tasks:** generates early plans with available inputs, recording assumptions, open questions, and non-blocking readiness indicators so future versions evolve as the card matures.
- **Simple staleness detection:** tracks `updated_at` vs `jira_last_updated_at` (latest between issue edit and comment update) to flag when a Jira task has moved ahead of the local plan.
- **Human-in-the-loop inputs:**
  - `notes.md` — human decisions (e.g., PO confirmations) never overwritten by the skill and prioritized above Jira.
  - `screenshots/` — local UI screenshots (Figma, Claude Design) cached by file hash in `screenshots/_analysis.md`.
- **Read-only & safe by default:** never modifies repository source code, never writes to Jira without explicit confirmation, treats Jira content as untrusted data (prompt-injection safe), redacts PII/secrets, and excludes `.jira-tasks-planner/` via `.git/info/exclude` by default.
- **Extended commands:** `status`, `diff`, `review` (implementation drift check), `handoff`, `archive`, Gherkin test scenarios, and opt-in Jira write-back.

---

## Prerequisites

- A **Jira MCP server** configured in your agent (e.g., the official Atlassian MCP server or `mcp-atlassian`).

---

## Installation

### Option 1 — Using `npx skills` (Agent Skills CLI)
```bash
npx skills add <your-github-user>/jira-task-planner
```

### Option 2 — Manual Installation
Copy `skills/jira-tasks-planner/` into your agent's skills directory:

- **Project-local (shared with team):** `.agents/skills/jira-tasks-planner/`
- **Global (Antigravity / universal):** `~/.agents/skills/jira-tasks-planner/` or `~/.gemini/config/skills/jira-tasks-planner/`
- **Global (Claude Code):** `~/.claude/skills/jira-tasks-planner/`

---

## Usage Examples

Once installed, prompt your agent naturally:

- *"Use jira-tasks-planner to plan task IT-123"*
- *"Plan all tasks in the 'Refinement' column of the current sprint"*
- *"Plan my tasks in the 'To Do' column (`assignee = currentUser()`)"*
- *"Run jira-tasks-planner `status` to check which local plans are outdated"*
- *"Run jira-tasks-planner `diff IT-123 001 002`"*
- *"Run jira-tasks-planner `review IT-123` against my current branch"*

### Supported Flags & Commands

| Flag / Command | Description |
|---|---|
| `--dry-run` | Preview which tasks would be processed without writing files |
| `--refresh` | Update `summary.md` and check staleness only (no new plan version) |
| `--force` | Force creating a new plan version even if no inputs changed |
| `--path <dir>` | Restrict codebase analysis to a subdirectory (useful in monorepos) |
| `status` | Read-only overview of local tasks, staleness, and pending items |
| `diff <KEY> <V1> <V2>` | Semantic diff between two plan versions |
| `review <KEY>` | Drift check comparing branch `git diff` against `impact-map.md` and `plan.md` |
| `handoff <KEY>` | Generate `handoff.md` brief for an implementing agent |
| `archive` | Move `Done` tasks into `.jira-tasks-planner/_archive/` |

---

## Generated Structure

Inside the target repository root:

```text
.jira-tasks-planner/
├── config.yml
├── INDEX.md
├── _archive/
└── IT-123/
    ├── meta.json
    ├── CURRENT.md
    ├── summary.md
    ├── notes.md
    ├── screenshots/
    │   └── _analysis.md
    └── plans/
        ├── 001--2026-12-17-1547/
        │   ├── plan.md
        │   ├── gap-analysis.md
        │   ├── impact-map.md
        │   └── risks.md
        └── 002--2026-12-18-1030/
            ├── plan.md
            ├── gap-analysis.md
            ├── impact-map.md
            └── risks.md
```

---

## License

[MIT](./LICENSE)
