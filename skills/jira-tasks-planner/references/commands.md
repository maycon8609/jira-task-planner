# Extra Commands & Extended Workflows — `jira-tasks-planner`

Read this reference only when the user invokes one of the extra commands or optional workflows below.

---

## 1. `status` (Lightweight Read-Only Check)
Lists all local tasks in `.jira-tasks-planner/` (excluding `_archive/`) without generating any new plan versions:
1. Read each `<TASK-KEY>/meta.json` and `summary.md`.
2. Optionally query Jira MCP (if requested or online) to compare `meta.json.jira_last_updated_at < jira_last_updated_at` (from Jira).
3. Compare `meta.json.git_sha` against current `HEAD`.
4. Print a concise table: Task, Current Version, Jira Staleness, Repo Drift, Pending Screenshots, Open Questions.

---

## 2. `diff <TASK-KEY> <V1> <V2>` (Semantic Plan Diff)
Summarizes meaningful changes between two versions of a task plan (e.g., `diff IT-123 001 002`):
1. Resolve version folders matching `<V1>` and `<V2>` inside `.jira-tasks-planner/<TASK-KEY>/plans/`.
2. Compare `plan.md`, `gap-analysis.md`, `impact-map.md`, and `risks.md`.
3. Output a structured semantic summary:
   - Scope / requirement changes
   - Newly discovered or resolved gaps
   - Added / removed affected files
   - New or mitigated risks and trade-offs

---

## 3. `review <TASK-KEY>` (Implementation Drift Check)
Compares the current branch implementation against the active plan:
1. Read `<TASK-KEY>/CURRENT.md` to locate the active `plan.md` and `impact-map.md`.
2. Resolve the base branch in order: explicit `--base <branch>` argument → `meta.json.branch` → ask the user.
3. Run `git diff --name-only <base>...HEAD` and `git status --porcelain` (to include uncommitted and untracked newly created files).
4. Normalize paths from `impact-map.md` by stripping any `:line` suffix (e.g., `src/example/service.ts:15` → `src/example/service.ts`) before comparing.
5. Report:
   - **Unplanned file changes:** tracked or untracked modified/created files not listed in `impact-map.md`.
   - **Planned files untouched:** files listed in `impact-map.md` with no changes yet.
   - **Checklist & traceability gaps:** plan steps or acceptance criteria without corresponding implementation or tests.

---

## 4. `handoff <TASK-KEY>` (Implementing Agent Handoff)
Generates `<TASK-KEY>/handoff.md` containing a self-contained execution brief for another agent or developer:
- Link and summary of the active `plan.md`, `gap-analysis.md`, `impact-map.md`, and `risks.md`.
- Highest-priority `notes.md` decisions.
- Repository conventions detected (test commands, lint, folder structure).
- Suggested branch name: `feat/<TASK-KEY>-<short-kebab-description>` (or `fix/...`).
- Suggested commit style matching the repo's recent `git log`.

---

## 5. `archive` (Lifecycle Cleanup)
Keeps `.jira-tasks-planner/` clean and prevents stale tasks from polluting agent searches:
1. Check Jira status for local tasks (or accept explicit `<TASK-KEY>` arguments).
2. For tasks whose status category is `Done`, ask confirmation (unless `--yes`) and move `.jira-tasks-planner/<TASK-KEY>/` to `.jira-tasks-planner/_archive/<TASK-KEY>/`.
3. Update `.jira-tasks-planner/INDEX.md`.

---

## 6. Git History Learning (During `gap-analysis.md`)
When analyzing a codebase for a task, optionally run targeted read-only git lookups:
- `git log --grep="<module-or-keyword>" -n 10 --oneline`
- `git log --grep="<TASK-KEY>" -n 5 --oneline`
Use matching past commits to discover established patterns and commonly co-changed files, citing the commit SHA in `gap-analysis.md` or `impact-map.md`.

---

## 7. Gherkin Test Cases from Acceptance Criteria
When the user asks for test cases (or as an optional section in `plan.md`):
1. Convert each acceptance criterion into `Dado / Quando / Então` (Given / When / Then) scenarios.
2. Map each scenario to the test framework detected in the repository (Jest, Vitest, Go `testing`, Cargo, JUnit, etc.) and suggest target test file paths.
3. Only generate actual test files if the user explicitly switches out of read-only planning mode and asks to implement them.

---

## 8. Import Jira Attachments to `screenshots/`
If the active Jira MCP server supports fetching/downloading issue attachments:
1. Detect image attachments (`.png`, `.jpg`, `.jpeg`, `.webp`) on the issue.
2. Download them into `<TASK-KEY>/screenshots/` (preserving or prefixing order like `01-<name>.png`).
3. Apply LGPD rules: warn if images appear to contain real customer data and never transcribe PII into `screenshots/_analysis.md`.
4. If the MCP server does not expose attachment downloads, fall back to marking screenshots as pending for manual upload.

---

## 9. Write-Back to Jira (Strictly Opt-In + Confirmation)
**Never run automatically.** Only execute when explicitly requested by the user:
1. Show the exact text to be posted (e.g., Open Questions for PO, Plan Summary, or suggested subtasks) in chat first.
2. Wait for explicit user confirmation.
3. Use the Jira MCP write tool (e.g., `addOrEditJiraIssueComment` or `createJiraIssue` for subtasks) after approval.
4. Apply LGPD redaction before posting anything to Jira.
