---
name: check-workspace-access
description: >
  Check who has access to a Microsoft Fabric workspace and how many people have access.
  Lists all role assignments (Admin, Member, Contributor, Viewer) for a named workspace.
  Use when the user wants to: (1) see who has access to a workspace, (2) count users/groups
  with workspace access, (3) audit workspace permissions, (4) check if a specific user
  has access to a workspace. Triggers: "who has access", "how many people have access",
  "check workspace access", "list workspace members", "audit permissions", "workspace permissions".
---

> **Update Check — ONCE PER SESSION (mandatory)**
> The first time this skill is used in a session, run the **check-updates** skill before proceeding.
> - **GitHub Copilot CLI / VS Code**: invoke the `check-updates` skill.
> - **Claude Code / Cowork / Cursor / Windsurf / Codex**: compare local vs remote package.json version.
> - Skip if the check was already performed earlier in this session.

> **CRITICAL NOTES**
> 1. To find the workspace details (including its ID) from workspace name: list all workspaces and, then, use JMESPath filtering
> 2. Role assignments are listed via `GET /v1/workspaces/{workspaceId}/roleAssignments`
> 3. Handle pagination — large tenants may have many workspaces across multiple pages

# Check Workspace Access — CLI Skill

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| RULES — Read these first, follow them always | [SKILL.md § RULES](#rules--read-these-first-follow-them-always) | **MUST read** |
| Finding Workspaces | [COMMON-CLI.md § Finding Workspaces and Items in Fabric](../../common/COMMON-CLI.md#finding-workspaces-and-items-in-fabric) | **Mandatory** — read link first |
| Authentication & Token Acquisition | [COMMON-CORE.md § Authentication & Token Acquisition](../../common/COMMON-CORE.md#authentication--token-acquisition) | Wrong audience = 401 |
| Pagination | [COMMON-CORE.md § Pagination](../../common/COMMON-CORE.md#pagination) | Required for large tenants |
| Pagination Pattern (CLI) | [COMMON-CLI.md § Pagination Pattern](../../common/COMMON-CLI.md#pagination-pattern) | |
| Gotchas & Troubleshooting | [COMMON-CORE.md § Gotchas & Troubleshooting](../../common/COMMON-CORE.md#gotchas--troubleshooting) | |
| Tool Selection Rationale | [COMMON-CLI.md § Tool Selection Rationale](../../common/COMMON-CLI.md#tool-selection-rationale) | |

---

## RULES — Read these first, follow them always

1. **Always resolve workspace ID by name first** — never guess or construct a workspace ID.
2. **Always pass `--resource https://api.fabric.microsoft.com`** to `az rest` — without it the token audience is wrong and you get 401.
3. **Show a clear summary** — count total principals, break down by role (Admin/Member/Contributor/Viewer) and by principal type (User/Group/ServicePrincipal).

---

## Workflow

### Step 1 — Authenticate

```bash
az login
```

If already logged in, verify the correct account:

```bash
az account show --query "{user:user.name, subscription:name}" --output table
```

### Step 2 — Find the Workspace ID by Name

```bash
WS_NAME="intapp time development"

WS_ID=$(az rest --method get \
  --resource "https://api.fabric.microsoft.com" \
  --url "https://api.fabric.microsoft.com/v1/workspaces" \
  --query "value[?to_lower(displayName)==to_lower('$WS_NAME')] | [0].id" \
  --output tsv)

echo "Workspace ID: $WS_ID"
```

> **Note**: This searches only the first page. If the tenant has many workspaces, iterate through pages using `continuationToken` (see Pagination Pattern in COMMON-CLI.md).

If `WS_ID` is empty, the workspace was not found — check the name spelling or confirm you have access to it.

### Step 3 — List Role Assignments

```bash
az rest --method get \
  --resource "https://api.fabric.microsoft.com" \
  --url "https://api.fabric.microsoft.com/v1/workspaces/$WS_ID/roleAssignments" \
  --output json
```

Response schema:

```json
{
  "value": [
    {
      "role": "Admin|Member|Contributor|Viewer",
      "principal": {
        "id": "<principalId>",
        "displayName": "<name>",
        "type": "User|Group|ServicePrincipal"
      }
    }
  ]
}
```

### Step 4 — Count and Summarize

Count total principals:

```bash
az rest --method get \
  --resource "https://api.fabric.microsoft.com" \
  --url "https://api.fabric.microsoft.com/v1/workspaces/$WS_ID/roleAssignments" \
  --query "length(value)" \
  --output tsv
```

Break down by role:

```bash
az rest --method get \
  --resource "https://api.fabric.microsoft.com" \
  --url "https://api.fabric.microsoft.com/v1/workspaces/$WS_ID/roleAssignments" \
  --query "{
    Admin: length(value[?role=='Admin']),
    Member: length(value[?role=='Member']),
    Contributor: length(value[?role=='Contributor']),
    Viewer: length(value[?role=='Viewer'])
  }" \
  --output json
```

List all principals with their roles:

```bash
az rest --method get \
  --resource "https://api.fabric.microsoft.com" \
  --url "https://api.fabric.microsoft.com/v1/workspaces/$WS_ID/roleAssignments" \
  --query "value[].{Role:role, Name:principal.displayName, Type:principal.type, Id:principal.id}" \
  --output table
```

---

## Output Format

Present findings as:

```
Workspace: <displayName>
Workspace ID: <id>

Total principals with access: <N>

By role:
  Admin:       <n>
  Member:      <n>
  Contributor: <n>
  Viewer:      <n>

By principal type:
  Users:             <n>
  Groups:            <n>
  Service Principals: <n>

Full list:
| Role        | Name               | Type             |
|-------------|-------------------|------------------|
| Admin       | Jane Smith         | User             |
| Member      | DataTeam           | Group            |
| Contributor | pipeline-sp        | ServicePrincipal |
| Viewer      | John Doe           | User             |
```

---

## Must

- Resolve workspace by name (case-insensitive match)
- Show total count and breakdown by role
- Show breakdown by principal type (User/Group/ServicePrincipal) — a Group may represent many actual users
- Always clarify that Groups represent multiple users — the count reflects principals (entries), not necessarily individual users
- Handle workspace-not-found gracefully with a clear error message

## Prefer

- Case-insensitive name matching to avoid failures from capitalisation differences
- Showing the full principal list (name, role, type) alongside the summary counts
- Noting that the count is of principals (not individuals) when Groups are present

## Avoid

- Guessing workspace IDs
- Omitting the `--resource` flag on `az rest`
- Treating the principal count as the exact headcount when Groups are present

---

## Error Reference

| Error | Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Missing or wrong `--resource` | Always use `--resource "https://api.fabric.microsoft.com"` |
| `403 Forbidden` | No access to the workspace | Must be a workspace Admin or Fabric tenant admin to list role assignments |
| Workspace ID is empty | Workspace not found by name | Check spelling; verify you have at least Viewer access; use pagination for large tenants |
| `404 Not Found` | Workspace ID does not exist | Re-resolve workspace ID; it may have been deleted |
