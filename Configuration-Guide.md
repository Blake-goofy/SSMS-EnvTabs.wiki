The configuration file is located at `%USERPROFILE%\Documents\SSMS EnvTabs\TabGroupConfig.json`.
Open it via **Tools** > **EnvTabs: Configure Rules...**.

![EnvTabs: Configure Rules...](./images/tools-buttons.png)

## Documentation Sections

*   **[Group Rules](Group-Rules)**: Defining server/database patterns, priorities, and colors.
*   **[Tab Text Settings](Tab-Text-Settings)**: Recommended SSMS settings for cleaner tabs.
*   **[Troubleshooting](Troubleshooting)**: Logging and common issues.

## Global Settings

| Setting | Type | Description |
|---|---|---|
| `enableAutoRename` | Bool | Auto-renames **new/unsaved** query tabs (temporary `SQLQueryX.sql`) using `newQueryRenameStyle`. |
| `enableAutoColor` | Bool | Colors tabs based on rules (requires SSMS 22.0+). |
| `autoConfigure` | String | Auto-create rules for new connections: `"off"`, `"server"`, `"server db"`. |
| `enableConfigurePrompt` | Bool | Prompt to edit config after auto-creating a rule. |
| `enableConnectionPolling` | Bool | Polls SSMS for connection changes so tabs update when you switch databases/servers. |
| `enableColorWarning` | Bool | Shows a warning when tab coloring is disabled or unsupported. |
| `enableServerAliasPrompt` | Bool | Prompts to add a server alias when connecting to a new server. |
| `enableUpdateChecks` | Bool | Checks GitHub Releases for new versions and notifies you in SSMS. |
| `enableLogging` | Bool | Enables debug logging to helps troubleshooting issues. |
| `newQueryRenameStyle` | String | Format for renaming **new/unsaved** query tabs. Supports `[groupName]` and `[#]` (or plain `#`) placeholders. |

## New Query Rename Style

Use `newQueryRenameStyle` to control how new/unsaved tabs are named. The following tokens are supported:

- `[groupName]`: The matched group name.
- `[#]` (or `#`): The per-group sequence number.

### Examples
- `groupName1`
```json
{
	"newQueryRenameStyle": "[groupName][#]"
}
```
- `1. groupName`
```json
{
	"newQueryRenameStyle": "[#]. [groupName]"
}
```

## Prompts

### Server Alias
When connecting to a new server, you may see this prompt:

![Server Alias Prompt](./images/server-alias-prompt.png)

### New Rule Created
Next, you will be prompted to edit when a new rule is automatically created.

![Auto-Configuration Prompt](./images/config-prompt-colors.png)

### Color Already Assigned Warning
If you try to assign a color index that is already used by another connection group, EnvTabs will warn you so you can decide whether to reuse the color or adjust your rules.

![Color Already Assigned Warning](./images/already-assigned.png)