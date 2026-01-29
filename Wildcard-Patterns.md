SSMS EnvTabs uses a **SQL LIKE-style** pattern for matching connection rules.

## Syntax

| Symbol | Matches | Example |
|---|---|---|
| `%` | Any text (0+ chars) | `PROD%` matches `PROD`, `PROD-01` |

Notes:

- Only `%` is treated as a wildcard.
- Patterns without `%` are treated as exact matches (case-insensitive).
- `_` is treated as a literal underscore (not a single-character wildcard).

## Common Patterns

| Pattern | Goal | Example |
|---|---|---|
| `%` | Match **Everything** | Catch-all rule for leftovers. |
| `%PROD%` | Contains "PROD" | `SRV-PROD-01`, `MYPROD`. |
| `QA-%` | Starts with "QA-" | `QA-SQL01`. |
| `%-DB` | Ends with "-DB" | `Sales-DB`. |
| `SQL-01` | Exact match | Matches only `SQL-01`. |
