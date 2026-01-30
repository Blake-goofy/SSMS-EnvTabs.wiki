# Manual Regex Rules

Manual regex rules let you add your own ColorByRegex patterns on top of the auto-generated rules. Use these when you want explicit regex control (for example, matching a specific filename or path shape that isn’t tied to a connection group).

Add entries under `manualRegexLines` in `TabGroupConfig.json`.

## Fields

| Field | Description |
|---|---|
| `groupName` | Optional label for your reference. |
| `pattern` | **Required.** The raw regex line to insert into `ColorByRegexConfig.txt`. |
| `priority` | Write order in `ColorByRegexConfig.txt`. **Lower numbers are written earlier.** This affects SSMS regex evaluation order, not whether EnvTabs writes the line. Default is `50`. |
| `colorIndex` | Optional color ID (0-15). When set, EnvTabs adjusts the regex so the tab uses that color. See [Color Reference](Color-Reference). |

## Example

```json
{
  "manualRegexLines": [
    {
      "groupName": "Special Files",
      "pattern": "(?:^|[\\/])README\\.sql$",
      "priority": 5,
      "colorIndex": 2
    },
    {
      "groupName": "Adhoc Scratch",
      "pattern": "(?:^|[\\/])Scratch_.*\\.sql$",
      "priority": 25
    }
  ]
}
```

## Notes

- All manual rules are always written to `ColorByRegexConfig.txt` regardless of `priority`.
- `priority` only changes where the line appears in the generated block (earlier lines are evaluated first by SSMS).
- If you set `colorIndex`, EnvTabs adds a salt comment so the rule hashes to the specified color.
