## Tabs Not Renaming

1.  **Check `enableAutoRename`**: Ensure it is `true` in config.
2.  **Unsaved Files Only**: Only `SQLQueryX.sql` tabs are renamed to prevent overwriting filenames.
3.  **Check Rules**: Ensure your server/database matches a rule. Try a catch-all (`%`) rule with priority 100.
4.  **Priorities**: Lower numbers match first.
5.  **JSON Syntax**: Validate your JSON file for errors.

## Colors Not Showing

1.  **Check `enableAutoColor`**: Ensure it is `true`.
2.  **Check `Color tabs by`** setting in SSMS: Ensure it is `Regular expression`.
3.  **SSMS Version**: Requires SSMS 22.0+.
4.  **Restart**: Restart SSMS after enabling coloring.
5.  **Valid Index**: Ensure `colorIndex` is 0-15.

## Installation Errors

### "Already Installed" Error

If you are trying to install a new version and get an error saying the extension is already installed:

![Already Installed Error](./images/already-installed.png)

This generally means you are trying to install the same (or older) version than what is currently installed.

1.  **Check Version**: Ensure you are running the installer for the **latest version** (not an old download).
2.  **Uninstall via PowerShell**: Open PowerShell and run the following to force remove the old version (adjust path as needed):

    ```powershell
    & "C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\VSIXInstaller.exe" /uninstall:SSMS_EnvTabs.20d4f774-2a12-403b-a25d-1ce263e878d7
    ```

3.  Run the installer again then **Restart SSMS**.

## General Issues (Post-Installation)

If you have successfully installed the extension but are experiencing issues, please check the runtime log.

**Important**: Logging is disabled by default to improve performance. You must enable it in your configuration file.

1.  Open your configuration from the **EnvTabs** button group using **Configure Rules**.
2.  In the JSON file, ensure `"enableLogging": true`.
3.  Reproduce the issue.
4.  Inspect the log file at `%LocalAppData%\SSMS EnvTabs\runtime.log`.
