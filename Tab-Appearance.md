EnvTabs lets you control how query tabs are named for **new** (unsaved) and **saved** files, and how suggested group names appear when auto-creating rules.

## Overview

- **New/unsaved query tabs** use `newQueryRenameStyle`.
- **Saved/renamed query tabs** use `savedFileRenameStyle`.
- **Suggested group names** (during auto-configure) use `suggestedGroupNameStyle`.

## New vs Saved Queries

EnvTabs treats tabs differently based on whether the query is a **new/unsaved** temp file (e.g., `SQLQueryX.sql`) or a **saved/renamed** tab:

- **New/unsaved** → renamed using `newQueryRenameStyle`.
- **Saved/renamed** → renamed using `savedFileRenameStyle`.

This keeps your work-in-progress tabs concise while preserving meaningful file names for saved scripts.

## Rename Tokens

### `newQueryRenameStyle`

Supported tokens:

- `[filename]` — query name captured from SSMS
- `[groupName]` — matched group name
- `[serverAlias]` — configured alias for server
- `[server]` — connected server name
- `[db]` — connected database name
- `[#]` — per-group sequence number

Examples:

![Example: [#]. [groupName]](images/numGroupName.png)
```json
{
  "newQueryRenameStyle": "[#]. [groupName]"
}
```

![Example: [groupName][#]](images/groupNameNum.png)
```json
{
  "newQueryRenameStyle": "[groupName][#]"
}
```

### `savedFileRenameStyle`

Supported tokens:

- `[filename]` — file name without extension
- `[groupName]` — matched group name
- `[serverAlias]` — configured alias for server
- `[server]` — connected server name
- `[db]` — connected database name
- `[#]` — per-group sequence number

Examples:

![Example: [filename].sql](images/filename.sql.png)
```json
{
  "savedFileRenameStyle": "[filename].sql"
}
```

![Example: [filename] - [groupName]](images/filename%20-%20groupName.png)
```json
{
  "savedFileRenameStyle": "[filename] - [groupName]"
}
```

![Example: [groupName] ([server]/[db])](images/groupName%20(serverdb).png)
```json
{
  "savedFileRenameStyle": "[groupName] ([serverAlias]/[db])"
}
```

## Suggested Group Name Style

When `autoConfigure` is enabled, EnvTabs proposes a default group name for the rule it creates. You can control that format with `suggestedGroupNameStyle`.

Supported tokens:

- `[serverAlias]` — server alias if configured (otherwise, server)
- `[server]` — connected server name
- `[db]` — connected database name

Example:

![Example: [server] [db]](images/suggestName.png)
```json
{
  "suggestedGroupNameStyle": "[serverAlias] [db]"
}
```

## Notes

- If a manual regex rule matches a tab, EnvTabs uses the rule's `groupName` directly.
- If a token value is missing (e.g., no database), it is replaced with an empty string.
