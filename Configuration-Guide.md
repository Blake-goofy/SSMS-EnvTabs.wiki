Open the settings UI from the **EnvTabs** button group using **Tab Config**.

![Tab config button](./images/tab-config-button.png)

The settings window is the recommended way to change common EnvTabs behavior. It edits `%USERPROFILE%\Documents\SSMS EnvTabs\TabGroupConfig.json` for you, and **Open JSON** is still available for advanced fields.

![Settings tab](./images/settings.png)

## Settings

The **Settings** tab controls the behavior that applies across all connection groups.

| Area | What to know |
|---|---|
| **Auto configure mode** | Controls how EnvTabs creates rules for new connections. **Server + Database** creates separate groups per database. **Server** creates one group per server. **Off** disables automatic rule creation. |
| **Logging** | Enables runtime logging and exposes **Copy log path**. Turn this on when diagnosing matching, renaming, coloring, or update-check behavior. |
| **Check for updates** | Checks GitHub Releases when SSMS launches. The **Update EnvTabs** button can still run a manual check. |
| **Auto rename query tabs** | Applies the configured style templates to tabs that match a connection group. Turn this off if you only want colors. |
| **Auto color tab groups** | Writes SSMS regex tab-color configuration based on your EnvTabs groups. Turn this off if you only want names. |
| **Remove .sql from saved files** | Controls the value produced by `[filename]`. When enabled, `MyScript.sql` becomes `MyScript`. |
| **Show configure prompts** | Shows the new-connection rule prompt when no matching group exists. See [Configuration Prompts](Configuration-Prompts). |
| **Prompt for server aliases** | Offers to save a friendly server alias. Aliases are used by `[serverAlias]` in style templates. |
| **Default: Color line indicator** | The default checked state for new groups. Each group can override it later. |
| **Default: Color status bar** | The default checked state for new groups. Each group can override it later. |

Use **Reset to default** carefully: it resets the currently selected tab in the settings window, not only the visible row.

## Style Templates

![Style Templates tab](./images/style-templates.png)

The **Style Templates** tab controls generated text. Click **Edit**, use the token buttons, then **Save**.

| Template | Used for | Supported tokens |
|---|---|---|
| **Suggested Group Name Style** | The group name suggested when EnvTabs creates a new connection group. | `[server]`, `[serverAlias]`, `[db]` |
| **New Query Rename Style** | New or unsaved query tabs. | `[filename]`, `[groupName]`, `[server]`, `[serverAlias]`, `[db]`, `[#]` |
| **Saved File Rename Style** | Saved files and manually renamed tabs. | `[filename]`, `[groupName]`, `[server]`, `[serverAlias]`, `[db]`, `[#]` |

Token details:

- `[filename]` is the query name. For saved files it comes from the file name; for new queries it comes from the SSMS caption EnvTabs captured for that tab.
- `[groupName]` is the matched connection group name.
- `[serverAlias]` uses the alias from **Connection Groups > Server Aliases**. If no alias exists, it falls back to `[server]`.
- `[#]` is the per-group query index assigned while tabs are open.

See [Tab Appearance](Tab-Appearance) for examples of common naming formats.

## Connection Groups

![Connection Groups tab](./images/connections-groups.png)

The **Connection Groups** tab is where matching rules live.

**Server Aliases** map the server name SSMS reports to a friendlier label. This is especially useful for localdb, long named instances, or environments where the machine name is noisy.

**Connection Groups** map server/database patterns to a group name and color:

| Field | Notes |
|---|---|
| **Group name** | Used by `[groupName]` and shown in the group card. If auto rename is off, EnvTabs may hide this in the UI because names are not being applied. |
| **Server** | Exact server name or a `%` wildcard pattern. Leave blank only if the database pattern is enough. |
| **Database** | Exact database name or a `%` wildcard pattern. In **Server** auto-configure mode, database is hidden because matching is server-only. |
| **Priority** | Lower numbers match first. Put specific rules before broad catch-all rules. |
| **Color** | Choose one of the EnvTabs colors or **None**. Used colors are marked in the dropdown. See [Color Reference](Color-Reference). |
| **Color line indicator** | Applies the group color to the query editor line indicator for this group. |
| **Color status bar** | Applies the group color to the SSMS status bar for this group. |

Tips:

- Use the UI for normal edits, then use **Open JSON** when you need advanced fields such as `manualRegexLines`, `enableConnectionPolling`, or `enableColorWarning`.
- EnvTabs saves changes from toggles and group edits immediately.
- For file-name based rules, use [Manual Regex](Manual-Regex) instead of connection groups.
