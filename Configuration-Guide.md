The configuration file is located at `%USERPROFILE%\Documents\SSMS EnvTabs\TabGroupConfig.json`.

> You can view the default TabGroupConfig.json [here](https://github.com/Blake-goofy/SSMS-EnvTabs/blob/main/SSMS%20EnvTabs/DefaultTabGroupConfig.json)

Once installed, open it via **Tools** > **EnvTabs: Configure Rules...**.

![EnvTabs: Configure Rules...](./images/configure-rules-btn.png)

## Settings

| Setting | Type | Description |
|---|---|---|
| `enableAutoRename` | Bool | Auto-renames **new/unsaved** query tabs (temporary `SQLQueryX.sql`) using `newQueryRenameStyle`. |
| `enableAutoColor` | Bool | Colors tabs based on rules (requires SSMS 22.0+). |
| `autoConfigure` | String | Auto-create rules for new connections: `"off"`, `"server"`, `"server db"`. |
| `enableConfigurePrompt` | Bool | Prompt to edit config after auto-creating a rule. |
| `enableLogging` | Bool | Enables debug logging to helps troubleshooting issues. |
| `newQueryRenameStyle` | String | Rename format for new/unsaved tabs. |
| `enableConnectionPolling` | Bool | Poll for connection changes when SSMS does not fire events (recommended). |

## Rename Style (`settings.newQueryRenameStyle`)

Controls how **new/unsaved** query tabs are renamed when `enableAutoRename` is enabled.

Supported placeholders:

- `[groupName]` - The matched rule's `groupName`.
- `[#]` - A per-group counter (1, 2, 3...) assigned as tabs open.
- `#` - Also supported as a shorthand for the counter.

Example:

- `"[#]. [groupName]"` -> `"1. Prod"`

## Server Aliases (`serverAlias`)

Optional mapping from the **exact server name** to a friendlier alias. This is mainly used by **Auto-Configure** to generate nicer default `groupName` values.

```json
"serverAlias": {
  "MY-LONG-SERVER-NAME": "Prod"
}
```

## Troubleshooting & Logging

If you encounter issues, you can inspect the runtime log.

- **Log File Location**: `%LocalAppData%\SSMS EnvTabs\runtime.log`
- **Enable Logging**: Ensure `"enableLogging": true` is set in your config `settings`.

### Auto-Configuration Prompt

When `enableConfigurePrompt` is true and a new rule is automatically created, you will see this prompt:

![Auto-Configuration Prompt](./images/config-prompt.png)

The rule is created immediately with default values before the prompt appears. The buttons allow you to modify or accept it:

- **Save**: Updates the rule with any changes you made to the Name or Color.
- **Cancel**: Closes the prompt. The rule remains active with its default values (Auto-generated Name and next available Color).
- **Open Config**: Saves your changes and immediately opens the `TabGroupConfig.json` file for advanced editing.

## Connection Group Rules (`connectionGroups`)

Rules determine how tabs are grouped (and optionally colored) based on the connection.

| Field | Description |
|---|---|
| `groupName` | The prefix for the tab name (e.g., "Prod"). |
| `server` | Server match pattern. Use `%` for wildcard; if you don’t include `%`, it’s treated as an exact (case-insensitive) match. |
| `database` | Database match pattern (same matching rules as `server`). |
| `priority` | Evaluation order (lowest matches first). |
| `colorIndex` | 0-15 (See [Color Reference](Color-Reference.md)). |

### Matching rules

- `%` acts like a wildcard (matches any text).
- Patterns without `%` are treated as **exact matches**.
- Matching is case-insensitive.

## Manual Regex Rules (`manualRegexLines`)

Manual regex rules let you target scripts by filename/path using a **.NET regular expression**, independent of connection info. They can rename and/or color matching tabs.

| Field | Description |
|---|---|
| `groupName` | Display name for the match. For renaming, the tab caption becomes exactly this value (no numbering). |
| `pattern` | .NET regex applied to the document moniker (often a full path). |
| `priority` | Evaluation order (lowest matches first). |
| `colorIndex` | Optional 0-15. If omitted, no color targeting is applied for this manual line. |

Tip: to match a filename regardless of folders, anchor to a path separator, e.g. `(?:^|[\\/])my_script\\.sql$`.

## Example

```json
{
  "settings": {
    "enableLogging": false,
    "enableAutoRename": true,
    "enableAutoColor": true,
    "autoConfigure": "server db",
    "enableConfigurePrompt": true,
    "newQueryRenameStyle": "[#]. [groupName]",
    "enableConnectionPolling": true
  },
  "manualRegexLines": [
    {
      "groupName": "Important Script",
      "pattern": "^important_script\\.sql$",
      "priority": 0,
      "colorIndex": 8
    }
  ],
  "serverAlias": {
    "MY-APP-SERVER": "AppServer"
  },
  "connectionGroups": [
    {
      "groupName": "Prod",
      "server": "%PROD%",
      "database": "%",
      "priority": 10,
      "colorIndex": 3
    },
    {
      "groupName": "QA",
      "server": "%QA%",
      "database": "%",
      "priority": 20,
      "colorIndex": 1
    }
  ]
}
```
