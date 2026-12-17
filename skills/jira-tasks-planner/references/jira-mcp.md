# Jira MCP Integration Guide — `jira-tasks-planner`

This skill works with any Jira MCP server (such as the official Atlassian MCP server or community `mcp-atlassian` servers). Adapt tool names to the MCP server connected in the current session.

---

## 1. Official Atlassian MCP Server (Recommended Pattern)

1. **Resolve site context:** if `cloudId` is not known, call `getAccessibleAtlassianResources` once and reuse the returned `cloudId`.
2. **Search tasks via JQL:** use `searchJiraIssuesUsingJql` with the user-instructed filter (or task keys).
   - Example (when user asks for a column/status in the current sprint):
     ```jql
     project = IT AND sprint in openSprints() AND status = "<Column Name>" ORDER BY rank
     ```
   - When the user refers to a status category (e.g., To Do / In Progress across localized boards):
     ```jql
     project = IT AND sprint in openSprints() AND statusCategory = "To Do" ORDER BY rank
     ```
   - When the user filters by themselves: add `AND assignee = currentUser()` (or use `atlassianUserInfo` if needed).
3. **Fetch full issue details:** call `getJiraIssue` for each task, requesting description, status, sprint, assignee, parent/epic, subtasks, issuelinks, `updated`, and `id` (numeric `jira_issue_id`).
   - Note: default compact views may omit custom fields (like Story Points or Acceptance Criteria custom fields). Pass `view: "full"` or `responseFields` when needed.
4. **Fetch all comments (paginated):** call `listJiraIssueComments` and paginate until all comments are retrieved.
   - Compute `jira_last_updated_at` as the maximum timestamp across:
     - `issue.fields.updated`
     - every comment's `updated` (falling back to `created` if `updated` is absent)
5. **Optional write-back (opt-in + confirmation only):** `addOrEditJiraIssueComment`, `createJiraIssue`.
6. **Unsupported operations:** if a needed operation (such as downloading attachments) is not in the primary tools, check `discover` (on Atlassian MCP) or gracefully fall back and inform the user.

---

## 2. Generic / Community Jira MCP Servers

If using another Jira MCP server:
- Map the same 4 core read operations: **search by JQL**, **get issue by key**, **list comments (paginated)**, and **get linked/child issues**.
- Always normalize timestamps to ISO 8601 with timezone offset before comparing `updated_at < jira_last_updated_at`.
- If `openSprints()` is unsupported on a Kanban board (no sprints), omit the sprint clause and inform the user.
