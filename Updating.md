SSMS EnvTabs checks for updates when SSMS launches. If an update is available, a dialog appears with options to install, view release notes, or defer.

![Update dialog](images/install.png)

### What the dialog buttons do

- **Full release notes here**: Opens the GitHub Releases page for SSMS EnvTabs.
- **Install**: Starts the installer. This requires administrator approval.
- **Open Config**: Opens the JSON config file to allow turning off `enableUpdateChecks`.
- **Later**: Closes the dialog. You will be prompted again the next time SSMS is launched.

### Check for updates anytime

You can manually check for updates at any time from the **EnvTabs** button group using **Check for Updates**.

![Tools menu button](images/tools-buttons.png)

### Update progress

When the update starts, SSMS will close and a command prompt window opens to show progress.

![Update progress window](images/updating.png)
