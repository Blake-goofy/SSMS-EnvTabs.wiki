# Group Rules

Rules determine how tabs are grouped, named, and colored. You define these in your `TabGroupConfig.json` file.

## Rule Structure

Each rule in the `groups` array has the following properties:

| Field | Description |
|---|---|
| `groupName` | The prefix used for the tab name (e.g., "Prod"). Tabs will be renamed to `[GroupName]-#`. |
| `server` | The server name pattern to match. SQL LIKE syntax is supported (e.g., `%` wildcard). See [Wildcard Patterns](Wildcard-Patterns). |
| `database` | The database name pattern to match. |
| `priority` | Evaluation order. **Lower numbers match first.** |
| `colorIndex` | The color ID (0-15) to apply. See [Color Reference](Color-Reference). |

## Example Configuration

```json
{
  "groups": [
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

## Tips

-   **Priority**: Use lower numbers for specific rules (e.g., specific server names) and higher numbers for catch-all rules.
-   **Wildcards**: Use `%` to match any string. A rule with `server: "%"` and `priority: 100` can act as a default for unmatched connections.
