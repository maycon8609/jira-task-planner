# jira-tasks-planner

An Agent Skill that generates, versions, and collaboratively refines technical implementation plans from **Jira tasks** (via Jira MCP), cross-referencing issue descriptions, comments, team Q&A, PR review feedback, and local UI screenshots against the repository codebase.

Designed to be **Git-first and merge-conflict-free** for teams using a dedicated plans repository.

Compatible with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and any agent supporting the [Agent Skills](https://agentskills.io) format (`skills/<name>/SKILL.md`).

---

## Agent-Assisted Setup (Copy & Paste)

Want your AI agent to configure everything for you automatically? Send it this prompt (replacing `<PLANS_REPO_URL>` and `<LOCAL_PATH>` with your team's plans repo):

> Read `https://github.com/maycon8609/jira-task-planner/blob/main/README.md` and follow the **Complete Setup Guide** to install `jira-tasks-planner` globally, clone `<PLANS_REPO_URL>` into `<LOCAL_PATH>`, configure `~/.config/jira-tasks-planner/config.yml`, verify `git config user.name`, and run the setup verification checklist.

---

## Complete Setup Guide (Step-by-Step)

### 1. Prerequisites
- **Git** installed and `git config user.name` set (used to derive your author slug — **never** your email, for LGPD privacy):
  ```bash
  git config --global user.name "Your Name"
  ```
- **Jira MCP Server** configured in your agent (e.g., the official Atlassian MCP server or `mcp-atlassian`):
  - Required for `plan` and `--refresh`.
  - **Not required** for `answer`, `pr-feedback`, `diff`, `handoff`, or `review` (teammates without Jira MCP can still answer questions and process PR reviews).
- **GitHub CLI (`gh`)** *(optional)*: authenticated via `gh auth login`, used by `pr-feedback` to fetch unresolved PR review threads automatically (falls back to pasted comments if unavailable).

### 2. Install the Skill

**Option A — Agent Skills CLI (recommended):**
```bash
npx skills add maycon8609/jira-task-planner
```

**Option B — Manual / Symlink Installation:**
Clone this repo and copy (or symlink) `skills/jira-tasks-planner/` into your agent's global skills folder:

| Agent / Scope | Target Directory |
|---|---|
| Antigravity / Universal (global) | `~/.agents/skills/jira-tasks-planner` |
| Gemini / Antigravity config (global) | `~/.gemini/config/skills/jira-tasks-planner` |
| Claude Code (global) | `~/.claude/skills/jira-tasks-planner` |
| Project-local (shared in a repo) | `.agents/skills/jira-tasks-planner` |

> After installing, start a **new conversation** so the agent loads the updated skill definition.

### 3. Configure the Dedicated Plans Repository (Team Mode)

Using a dedicated Git repository for plans keeps all application code repositories clean (zero plan noise in code PRs) and lets the whole team see and collaborate on plans in real time.

#### A. If your team already has a plans repository:
```bash
git clone <TEAM_PLANS_REPO_URL> ~/www/team-jira-plans
```

#### B. If you are creating the team's plans repository for the first time:
1. Create an empty Git repository (e.g., `team-jira-plans`) and clone it locally.
2. Create `<PLANS_REPO>/.gitignore` (so local caches and screenshots are never committed):
   ```gitignore
   .cache/
   **/.tmp-*
   ```
3. *(Optional)* Create `<PLANS_REPO>/config.yml` for shared team settings (updated manually via PR):
   ```yaml
   project_key: "IT"        # default Jira project key (optional)
   board_id: null           # optional numeric board ID
   default_jql: ""          # leave empty to always ask/require explicit scope
   batch_limit: 5           # ask confirmation above this number of tasks
   language: pt-BR          # prose language for generated markdown
   redaction_rules: []      # optional extra regex patterns to mask PII/secrets
   ```
4. Commit and push `.gitignore` and `config.yml` once.

### 4. Point Your Machine to the Plans Repository

Create `~/.config/jira-tasks-planner/config.yml` (each developer sets their own local clone path; `~` is expanded):

```bash
mkdir -p ~/.config/jira-tasks-planner
cat <<'EOF' > ~/.config/jira-tasks-planner/config.yml
plans_repo_path: "~/www/team-jira-plans"
EOF
```

*(If `plans_repo_path` is not set yet, the skill falls back to `<code-repo>/.jira-tasks-planner/` and automatically adds it to `.git/info/exclude`.)*

### 5. Verify Your Setup (Checklist)

Run these checks to confirm everything is wired up:

```bash
# 1. Skill installed (at least one global path exists)
ls -ld ~/.agents/skills/jira-tasks-planner ~/.claude/skills/jira-tasks-planner 2>/dev/null

# 2. Author name configured (must not be empty)
git config user.name

# 3. User config points to an existing git repo
cat ~/.config/jira-tasks-planner/config.yml

# 4. Plans repo has .gitignore ignoring .cache/
grep -q '^\.cache/' ~/www/team-jira-plans/.gitignore && echo "OK: .cache/ ignored"
```

### Configuration Precedence

Settings are resolved in this order (highest priority first):
1. **CLI flags** on the invocation (e.g., `--plans-dir <dir>`, `--path <dir>`)
2. **User-local config** (`~/.config/jira-tasks-planner/config.yml` — the **only** place where `plans_repo_path` is valid)
3. **Shared team config** (`<PLANS_ROOT>/config.yml`)
4. **Built-in defaults** (`language: pt-BR`, `batch_limit: 5`, `default_jql: ""`)

### Repository Naming (`repos/<repo-name>/`)
- Inside a Git code repo, `<repo-name>` is derived canonically from `git remote get-url origin` (last segment without `.git`, lowercase), so Git worktrees and custom clone folder names never fragment plans.
- Inside a non-Git multi-repo workspace folder (e.g., `~/www/iticket/` containing multiple service repos), `<repo-name>` falls back to the workspace folder name (`iticket`). You can override it with `repo_name` in config if needed.

### Migrating from Local Fallback to a Dedicated Repo
If you started testing locally inside `<code-repo>/.jira-tasks-planner/` before creating the team repo:
1. Copy `<code-repo>/.jira-tasks-planner/repos/` into `<team-jira-plans>/repos/`.
2. Set `plans_repo_path` in `~/.config/jira-tasks-planner/config.yml`.
3. Commit and push `<team-jira-plans>/` (`.cache/` is gitignored and rebuilt automatically).

---

## Core Team Workflows

> The skill **never** runs `git commit` or `git push` automatically. Before starting, run `git pull --rebase` in your plans repo; at the end, commit and push the generated files.

### 1. Plan a Task (`plan`)
Prompt your agent:
- *"Use jira-tasks-planner to plan task IT-123"*
- *"Plan all tasks in the 'Refinement' column of the current sprint"*

The skill fetches Jira details + comments, inspects the codebase, creates a new immutable folder `plans/<YYYY-MM-DDTHHMM>--<author>--<shortid>/` with 4 files (`plan.md`, `gap-analysis.md`, `impact-map.md`, `risks.md`), and if open questions remain, creates `questions/<TS>--<author>--<shortid>--q.md`.

### 2. Answer a Teammate's Questions (`answer <KEY>`)
When Dev A's plan leaves open questions:
1. Dev A commits and pushes the plans repo, then asks Dev B to answer `IT-123`.
2. Dev B runs `git pull --rebase` in the plans repo and prompts their agent:
   - *"Run jira-tasks-planner `answer IT-123`"*
3. Dev B's agent reads open questions (no Jira MCP needed), inspects the codebase to suggest evidence-backed answers (`file:line`), confirms with Dev B, and writes a **new** file `questions/<TS>--<author>--<shortid>--a.md` using qualified IDs (`<q-stem>#Q1`) and explicit status (`answered | deferred | unknown`).
4. Dev B commits and pushes. Dev A pulls and runs `plan IT-123` again to generate a refined plan incorporating the answers.

### 3. Plan PR Review Adjustments (`pr-feedback <KEY>`)
When a task is already implemented in an open PR and reviewers request changes:
- *"Run jira-tasks-planner `pr-feedback IT-123 --pr 482`"*

The skill fetches only unresolved, non-outdated review threads via GitHub GraphQL (or pasted comments), deduplicates by `comment_id`, and writes `pr-feedback/PR-482--<TS>--<author>--<shortid>.md` with `type: pr-delta` — explicitly marked as a **PR adjustment delta (not an unstarted task)**.

---

## Supported Commands & Flags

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
