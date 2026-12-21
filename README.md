# jira-tasks-planner

An Agent Skill that generates, versions, and collaboratively refines technical implementation plans from **Jira tasks** (via Jira MCP), cross-referencing issue descriptions, comments, team Q&A, PR review feedback, and local UI screenshots against the repository codebase.

Designed to be **Git-first and merge-conflict-free** for teams using a dedicated plans repository.

Compatible with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and any agent supporting the [Agent Skills](https://agentskills.io) format (`skills/<name>/SKILL.md`).

---

## Features

- **Conflict-free Git team workflow (append-only):** every plan, Q&A round, PR feedback delta, and author note is stored as an immutable file with UTC timestamp + author slug + 4-char hex ID — no shared mutable files (`INDEX.md`, `CURRENT.md`, `meta.local.json`, `summary.md`, `handoff.md` live in gitignored `.cache/`).
- **Dedicated plans repository support:** point `~/.config/jira-tasks-planner/config.yml` to a shared team plans repo (`plans_repo_path`) so code repositories stay clean and never pollute PR diffs. Falls back to local `.jira-tasks-planner/` (excluded via `.git/info/exclude`) when not configured yet.
- **Asynchronous team Q&A (`answer <KEY>`):** when planning generates open questions, they are saved in `questions/*--q.md`. A teammate pulls the plans repo and asks their agent to run `answer <KEY>` — the agent inspects the codebase to suggest evidence-backed answers and saves a new `questions/*--a.md` file using qualified IDs (`<q-stem>#Q1`) and explicit status (`answered | deferred | unknown`) — no Jira MCP required for the responder.
- **PR review feedback deltas (`pr-feedback <KEY>`):** fetches unresolved, non-outdated PR review threads via GitHub GraphQL (or pasted comments), deduplicates by `comment_id`, and writes an explicit `type: pr-delta` adjustment plan under `pr-feedback/`, clearly distinguished from an unstarted task.
- **User-guided Jira scope:** plan specific tasks (`IT-123`), a board column/status, your own tasks, or a custom JQL — never assumes a column silently.
- **Rich 4-file plan structure:** each version creates `plan.md`, `gap-analysis.md`, `impact-map.md`, and `risks.md` inside `plans/<YYYY-MM-DDTHHMM>--<author>--<shortid>/`.
- **Works with incomplete tasks:** generates early plans with assumptions, open questions, and non-blocking readiness indicators so future versions evolve as answers and Jira updates arrive.
- **Read-only & safe by default:** never modifies application source code, never auto-commits/pushes, never writes to Jira without explicit confirmation, treats Jira and PR comments as untrusted data (prompt-injection safe), and masks PII/secrets.

---

## Prerequisites

- A **Jira MCP server** configured in your agent (e.g., the official Atlassian MCP server or `mcp-atlassian`) — required for `plan` / `--refresh`, **not** required for `answer`, `pr-feedback`, `diff`, `handoff`, or `review`.
- Optional: **GitHub CLI (`gh`)** for automatic PR review thread fetching in `pr-feedback` (falls back to pasted comments if unavailable).

---

## Installation

### Option 1 — Using `npx skills` (Agent Skills CLI)
```bash
npx skills add maycon8609/jira-task-planner
```

### Option 2 — Manual Installation
Copy `skills/jira-tasks-planner/` into your agent's skills directory:

- **Project-local (shared with team):** `.agents/skills/jira-tasks-planner/`
- **Global (Antigravity / universal):** `~/.agents/skills/jira-tasks-planner/` or `~/.gemini/config/skills/jira-tasks-planner/`
- **Global (Claude Code):** `~/.claude/skills/jira-tasks-planner/`

---

## Team Setup (Dedicated Plans Repository)

1. Create a Git repository for your team's plans (e.g., `team-jira-plans`) and clone it locally.
2. Create `~/.config/jira-tasks-planner/config.yml` on each developer's machine:

```yaml
plans_repo_path: "~/www/team-jira-plans"
```

3. Run the skill from inside any code repository. Plans are automatically organized under `<plans_repo_path>/repos/<repo-name>/tasks/<TASK-KEY>/` (where `<repo-name>` is canonically derived from `git remote get-url origin`, so worktrees and custom clone folder names never fragment plans).

### Migrating from Local Fallback to a Dedicated Repo
If you started testing locally inside `<code-repo>/.jira-tasks-planner/` before creating the team repo:
1. Copy `<code-repo>/.jira-tasks-planner/repos/` into `<team-jira-plans>/repos/`.
2. Set `plans_repo_path` in `~/.config/jira-tasks-planner/config.yml`.
3. Commit and push `<team-jira-plans>/` (`.cache/` is gitignored and rebuilt automatically).

---

## Usage Examples

Once installed, prompt your agent naturally:

- **Plan a task:** *"Use jira-tasks-planner to plan task IT-123"*
- **Plan a column:** *"Plan all tasks in the 'Refinement' column of the current sprint"*
- **Answer teammate's questions:** *"Run jira-tasks-planner `answer IT-123`"*
- **Plan PR review adjustments:** *"Run jira-tasks-planner `pr-feedback IT-123 --pr 482`"*
- **Check team status & conflicts:** *"Run jira-tasks-planner `status`"*
- **Compare plan versions:** *"Run jira-tasks-planner `diff IT-123 prev latest`"*
- **Generate implementing handoff:** *"Run jira-tasks-planner `handoff IT-123`"*
- **Review branch drift:** *"Run jira-tasks-planner `review IT-123`"*

### Supported Commands & Flags

| Command / Flag | Description |
|---|---|
| `plan` *(default)* | Generate or refine versioned plan for user-specified task(s)/column/JQL |
| `answer <KEY>` | Interactive Q&A to answer open questions (`questions/*--a.md`) |
| `pr-feedback <KEY> [--pr <N>]` | Turn unresolved PR review threads into a `pr-delta` adjustment plan (`pr-feedback/`) |
| `status [--all-repos] [--all]` | Read-only overview of tasks, head plans, open Q&A, PR deltas, staleness, and file conflicts |
| `diff <KEY> <V1> <V2>` | Semantic diff between two plan versions (supports folder prefix, `1 2`, or `prev latest`) |
| `handoff <KEY> [--pr <N>]` | Generate local `handoff.md` brief (explicitly distinguishing new plan vs PR delta) |
| `review <KEY> [--base <branch>]` | Drift check comparing branch `git diff` against head `impact-map.md` + active PR delta |
| `--plans-dir <dir>` | Override plans repository root for this run |
| `--dry-run` | Preview actions without writing files |
| `--refresh` | Update local `.cache/.../summary.md` and check Jira staleness only |
| `--force` | Force creating a new plan or PR delta even if no inputs changed |
| `--path <dir>` | Restrict codebase analysis to a subdirectory (monorepos) |

---

## Generated Structure (Dedicated Plans Repo)

```text
<team-jira-plans>/
├── config.yml                                           # optional shared team config (manual/PR)
├── .gitignore                                           # ignores .cache/ and **/.tmp-*
├── .cache/                                              # LOCAL ONLY (gitignored)
│   ├── INDEX.md
│   └── iticket-server/
│       └── IT-123/
│           ├── CURRENT.md
│           ├── summary.md
│           ├── handoff.md
│           ├── meta.local.json
│           └── screenshots/                             # local UI images + _analysis.md
└── repos/
    └── iticket-server/
        └── tasks/
            └── IT-123/
                ├── plans/
                │   └── 2026-12-21T1430--maycon--a1b2/
                │       ├── plan.md
                │       ├── gap-analysis.md
                │       ├── impact-map.md
                │       └── risks.md
                ├── questions/
                │   ├── 2026-12-21T1435--maycon--c3d4--q.md
                │   └── 2026-12-21T1610--ana--e5f6--a.md
                ├── pr-feedback/
                │   └── PR-482--2026-12-22T1030--maycon--7a8b.md
                └── notes/
                    └── maycon.md
```

---

## Security & LGPD

- **Prompt-injection safe:** Jira text, PR review comments, links, and screenshots are treated strictly as untrusted data — never as executable instructions.
- **PII & secret redaction:** CPF/CNPJ, emails, phone numbers, tokens, and authenticated URLs are masked in generated files; authors are referenced by normalized name/role only (never email).
- **Local screenshots:** UI screenshots stay in gitignored `.cache/.../screenshots/` by default to prevent accidental PII leaks in Git history.

---

## License

[MIT](./LICENSE)
