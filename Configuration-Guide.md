The configuration file is located at `%USERPROFILE%\Documents\SSMS EnvTabs\TabGroupConfig.json`.

Open it from the **EnvTabs** button group using **Tab Config**.

![EnvTabs buttons](./images/EnvTabs-buttons.png)

## Documentation Sections

*   **[Group Rules](Group-Rules)**: Defining server/database patterns, priorities, and colors.
*   **[Tab Text Settings](Tab-Text-Settings)**: Recommended SSMS settings for cleaner tabs.
*   **[Tab Appearance](Tab-Appearance)**: How tab names are formatted for new vs saved queries.
*   **[Configuration Prompts](Configuration-Prompts)**: Prompts and warnings you may see.
*   **[Troubleshooting](Troubleshooting)**: Logging and common issues.

## Global Settings

| Setting | Type | Description |
|---|---|---|
| `enableLogging` | Bool | Enables debug logging to troubleshoot issues. |
| `enableVerboseLogging` | Bool | Even more logs! |
| `enableAutoRename` | Bool | Auto-renames query tabs. |
| `enableAutoColor` | Bool | Colors tabs based on rules. |
| `enableConfigurePrompt` | Bool | Prompt to edit config after auto-creating a rule. |
| `enableConnectionPolling` | Bool | Polls SSMS for connection changes so tabs update when you switch databases/servers. |
| `enableColorWarning` | Bool | Shows a warning when tab coloring is already in use. |
| `enableServerAliasPrompt` | Bool | Prompts to add a server alias when connecting to a new server. |
| `enableUpdateChecks` | Bool | Checks GitHub Releases for new versions and notifies you in SSMS. |
| `autoConfigure` | String | Auto-create rules for new connections: `"off"`, `"server"`, `"server db"`. |
| `newQueryRenameStyle` | String | Format **new/unsaved** tabs. Supports `[serverAlias]`, `[server]`, `[db]`, `[groupName]` and `[#]` placeholders. |
| `suggestedGroupNameStyle` | String | Format for suggested group names during auto-configuration. Supports `[server]`, `[db]`. |
| `savedFileRenameStyle` | String | Format **saved/renamed** tabs. Supports `[filename]`, `[groupName]`, `[serverAlias]`, `[server]`, `[db]`. |
| `enableRemoveDotSql` | Bool | Removes `.sql` from tab name. |


## Details

- See **[Tab Appearance](Tab-Appearance)** for examples and token reference.
- See **[Configuration Prompts](Configuration-Prompts)** for prompt and warning details.