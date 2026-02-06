The configuration file is located at `%USERPROFILE%\Documents\SSMS EnvTabs\TabGroupConfig.json`.

Open it from the **EnvTabs** button group using **Tab Config**.

![EnvTabs: Configure Rules...](./images/tools-buttons.png)

## Documentation Sections

*   **[Group Rules](Group-Rules)**: Defining server/database patterns, priorities, and colors.
*   **[Tab Text Settings](Tab-Text-Settings)**: Recommended SSMS settings for cleaner tabs.
*   **[Tab Appearance](Tab-Appearance)**: How tab names are formatted for new vs saved queries.
*   **[Configuration Prompts](Configuration-Prompts)**: Prompts and warnings you may see.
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
| `enableLogging` | Bool | Enables debug logging to troubleshoot issues. |
| `newQueryRenameStyle` | String | Format for renaming **new/unsaved** query tabs. Supports `[groupName]` and `[#]` placeholders. |
| `savedFileRenameStyle` | String | Format for renaming **saved** query tabs. Supports `[filename]`, `[groupName]`, `[server]`, `[db]`. |
| `suggestedGroupNameStyle` | String | Format for suggested group names during auto-configuration. Supports `[server]`, `[db]`. |

## Details

- See **[Tab Appearance](Tab-Appearance)** for examples and token reference.
- See **[Configuration Prompts](Configuration-Prompts)** for prompt and warning details.