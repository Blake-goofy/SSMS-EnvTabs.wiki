# How it Works

SSMS EnvTabs reuses the built-in **Color Tabs by Regex** feature in SSMS, but gives it deterministic, rule-based control using a computed "salt".

## The Generated Regex

EnvTabs writes rules into the `ColorByRegexConfig.txt` file which SSMS reads. It groups open files by your configuration logic and generates a regex block that looks like this:

```regex
// SSMS EnvTabs: BEGIN generated
(?:^|[\\/])(?:equ2vgkv\.)\.sql$(?#salt:9)
(?:^|[\\/])(?:jm00lmbb\.)\.sql$(?#salt:8)
(?:^|[\\/])(?:1oq0gxzg\.|bjv3nddm\.|ixijtqpl\.)\.sql$(?#salt:27)
// SSMS EnvTabs: END generated
```

## How It Works

1.  **File Matching**: The regex matches the filenames of the tabs currently open in your group (e.g., `equ2vgkv..sql`). This ensures the rule survives even if you move the file or change paths.
2.  **Color Hashing**: SSMS determines the tab color by hashing the **entire regex line**.
3.  **The Salt**: EnvTabs appends a comment `(?#salt:N)` to the regex.
    *   Comments are ignored by the regex engine (matching behavior doesn't change).
    *   **But** the comment is part of the string that SSMS hashes.
    *   EnvTabs calculates the correct salt number (`N`) that forces SSMS's hash function to output the exact color index you requested (0-15).

This allows EnvTabs to "force" a specific color for a group of tabs without modifying SSMS's internal code.
