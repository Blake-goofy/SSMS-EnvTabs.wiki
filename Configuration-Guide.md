# Configuration Guide

The configuration file is located at `%USERPROFILE%\Documents\SSMS EnvTabs\TabGroupConfig.json`.
Open it via **Tools** > **EnvTabs: Configure Rules...**.

![EnvTabs: Configure Rules...](./images/configure-rules-btn.png)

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
| `enableLogging` | Bool | Enables debug logging to helps troubleshooting issues. |

## Prompts

### Server Alias
When connecting to a new server, you may see this prompt:

![Server Alias Prompt](./images/server-alias-prompt.png)

### New Rule Created
Next, you will be prompted to edit when a new rule is automatically created.

![Auto-Configuration Prompt](./images/config-prompt-colors.png)

