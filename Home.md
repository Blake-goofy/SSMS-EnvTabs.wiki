# Installation

1. Download the `.vsix` file from the most recent published [release](https://github.com/Blake-goofy/SSMS-EnvTabs/releases/latest).
2. Run `SSMS.EnvTabs.vsix` (double click the file wherever you downloaded)
3. Follow the installer prompts.

No administrative permissions are required.

> [!WARNING]  
> ### Setup required for tab renaimg
> Please see [Tab Text Settings](./Tab-Text-Settings) guide if you plan on using tab renaming feature.

After installation, the extension is located in:

```
C:\Users\<user>\AppData\Local\Microsoft\SSMS\22.0_<id>\Extensions
```

### Downloads folder
![Downloads](./images/downloads.png)
> **Tip:** you can delete this file after install
### Installation Screenshots

![Install](./images/install.png)
![Install Complete](./images/installComplete.png)

## Verification

1. Verify the **EnvTabs** button group exists.

![EnvTabs buttons](images/EnvTabs-buttons.png)

2. If you don't see the new button group, follow the steps on [Tools Menu Buttons](Tools-Menu-Buttons) to enable.

# Removal

To uninstall the extension:

1. Open PowerShell.
2. Run the following command:

``` powershell
& "C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\VSIXInstaller.exe" /u:SSMS_EnvTabs
```
If you have a version below v2.1 installed then use:
``` powershell
& "C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\VSIXInstaller.exe" /u:SSMS_EnvTabs.20d4f774-2a12-403b-a25d-1ce263e878d7
```

### Removal Screenshot
![Uninstall](./images/uninstall.png)

