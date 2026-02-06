This page explains the configuration prompts and warnings you may see while using EnvTabs.

## Server Alias Prompt

When you connect to a server that doesn't have an alias yet, EnvTabs can prompt you to define one.

![Server Alias Prompt](./images/server-alias-prompt.png)

This is controlled by `enableServerAliasPrompt` in your configuration.

## New Rule Created Prompt

If `autoConfigure` is enabled and EnvTabs creates a new rule for you, it can prompt you to review and edit the configuration.

![Auto-Configuration Prompt](./images/config-prompt-colors.png)

This is controlled by `enableConfigurePrompt`.

## Color Already Assigned Warning

When assigning a color index that is already used by another group, EnvTabs can warn you so you can reuse the color or pick a new one.

![Color Already Assigned Warning](./images/already-assigned.png)

This is controlled by `enableColorWarning`.
