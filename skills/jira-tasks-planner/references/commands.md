# Commands & Extended Workflows — `jira-tasks-planner`

Read this reference when running `status`, `diff`, `handoff`, `review`, or optional extras (Gherkin test cases, local Jira attachment import, opt-in Jira write-back).

---

## 1. `status [--all-repos] [--all]` (Read-Only Team Overview + Local Index)
Scans `<PLANS_ROOT>/repos/<REPO_NAME>/tasks/` (or all repos under `repos/` with `--all-repos`) without creating any versioned files:
1. For each `<TASK-KEY>`:
   - Compute the **head plan(s)** in `plans/` (folders not cited in any other plan's `based_on.plans`). If >1 head exists, flag *"divergentes"*.
   - Count open vs answered questions across `questions/*--q.md` and `questions/*--a.md` using qualified IDs (`<q-file-stem>#Q<n>`, where only `status: answered` closes a question).
   - Inspect `pr-feedback/` sorted by parsed UTC timestamp (not filename, so `PR-9` vs `PR-482` orders accurately). If `gh` is available, check `gh pr view <num> --json state` so merged/closed PRs do not stay stuck as `"Em PR"`.
   - Optionally check Jira staleness if Jira MCP is available and requested (compare head plan's `based_on.jira_last_updated_at < jira_last_updated_at`). Filter out `Done` tasks unless `--all` is passed.
2. Cross-reference the head `impact-map.md` of active tasks to detect overlapping modified files (cross-task conflict warning).
3. Regenerate local `.cache/INDEX.md` and print a concise table in chat showing:
   - Task, State (`Planejada`, `Em PR (#N · ajustes)`, or `Concluída`), Head Plan (and divergent warning if any), Open Questions, Jira Staleness, and Cross-Task File Conflicts.

---

## 2. `diff <TASK-KEY> <V1> <V2>` (Semantic Plan Diff)
Summarizes meaningful changes between two plan versions:
1. List `plans/` sorted chronologically by UTC timestamp. Resolve `<V1>` and `<V2>` by:
   - Folder prefix / substring (e.g., `2026-12-21T1430` or `a1b2`),
   - 1-based ordinal position (e.g., `diff IT-123 1 2`), or
   - Keywords `prev` and `latest` (e.g., `diff IT-123 prev latest`).
2. Compare `plan.md`, `gap-analysis.md`, `impact-map.md`, and `risks.md`.
3. Output a structured semantic summary:
   - Scope / requirement changes and newly incorporated Q&A answers
   - Newly discovered or resolved gaps
   - Added / removed affected files
   - New or mitigated risks and trade-offs

---

## 3. `handoff <TASK-KEY> [--pr <number>]` (Implementing Agent Brief)
Generates local `.cache/<REPO_NAME>/<TASK-KEY>/handoff.md` using [references/templates.md](./references/templates.md):
- **Explicitly detects the current phase** (precedence):
  1. Explicit `--pr <number>` flag → **PR #N Adjustment / Delta**.
  2. Active/open PR delta in `pr-feedback/` (check `gh pr view <num> --json state` when available; pick latest by UTC timestamp if multiple open PRs exist) → **PR #N Adjustment / Delta**, explicitly stating this is **not** a new task and referencing both the PR delta and `base_plan`.
  3. Otherwise → **Task Implementation** referencing the active head plan's 4 files (warn if divergent plan heads exist).
- Include all resolved Q&A (`status: answered`), per-author `notes/*.md` decisions, and warn if open questions remain.
- Include detected repo conventions (test commands, lint, folder structure), suggested branch name (`feat/<TASK-KEY>-<short-kebab>`), and commit style from recent `git log`.

---

## 4. `review <TASK-KEY> [--base <branch>]` (Implementation Drift Check)
Compares the current branch implementation against the head plan (plus any active PR delta):
1. Locate the head plan in `plans/` (warn if divergent heads exist) and any active `pr-feedback/` file.
2. Resolve the base commit/branch in order: explicit `--base <branch>` → `git merge-base HEAD origin/HEAD` (confirming with the user if ambiguous) → ask the user.
3. Run `git diff --name-only <base>...HEAD` and `git status --porcelain` (properly parsing modified, untracked `??`, deleted `D`, and renamed `R old -> new` paths).
4. Build the expected file set from the union of:
   - Head `impact-map.md` (stripping `:line` suffixes, repo-root-relative), and
   - Affected files cited in the active `pr-feedback/` delta (if any).
5. Report:
   - **Unplanned file changes:** modified/created files not in the expected set.
   - **Planned files untouched:** expected files with no changes yet.
   - **Checklist & traceability gaps:** plan steps, PR delta items, or acceptance criteria without implementation/tests.

---

## 5. Optional Extras

### A. Git History Learning (During `gap-analysis.md`)
Optionally run targeted read-only git lookups:
- `git log --grep="<module-or-keyword>" -n 10 --oneline`
- `git log --grep="<TASK-KEY>" -n 5 --oneline`
Cite matching past commit SHAs in `gap-analysis.md` or `impact-map.md`.

### B. Gherkin Test Cases from Acceptance Criteria
When requested by the user:
1. Convert acceptance criteria into `Dado / Quando / Então` (Given / When / Then) scenarios.
2. Map each scenario to the repo's detected test framework and suggest target test paths.
3. Never write test code files during read-only planning mode.

### C. Local Import of Jira Image Attachments
If the active Jira MCP server supports downloading attachments:
1. Download image attachments (`.png`, `.jpg`, `.jpeg`, `.webp`) into local `.cache/<REPO_NAME>/<TASK-KEY>/screenshots/` (never into versioned folders).
2. Warn if images may contain PII and never transcribe personal data.

### D. Write-Back to Jira (Strictly Opt-In + Confirmation)
**Never run automatically.** Only execute when explicitly requested:
1. Show the exact PII-redacted text to be posted (e.g., Open Questions from `questions/*--q.md` for PO, or plan summary) in chat first.
2. Wait for explicit user confirmation.
3. Call the Jira MCP write tool (e.g., `addOrEditJiraIssueComment` or `createJiraIssue`) only after approval.
