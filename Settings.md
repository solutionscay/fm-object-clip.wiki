To open the Settings window, select **fm-object-clip** > **Settings…** (Cmd+,) or **File** > **Settings…**. Each change applies at once.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/06-settings-dark.png">
  <img src="images/06-settings-light.png" width="450" alt="The Settings window: Appearance set to System, with Light and Dark as other choices; the Uncategorized group name field; the Uncategorized limit field set to 500 entries.">
</picture>

| Setting | Default | What it does |
|---|---|---|
| Appearance | System | System, Light or Dark. System follows the appearance of macOS. |
| Uncategorized group | Uncategorized | The name of the group for the entries in no folder. It changes only the label. A blank name gives "Uncategorized". |
| Uncategorized limit | 500 | The maximum number of entries in the uncategorized group, from 10 to 100000. When there are more, the app deletes the oldest uncategorized entries. |

Entries in folders do not count for the limit, and the app never deletes them. To keep an entry, put it in a [folder](Folders).

If you set a limit that is lower than the number of uncategorized entries now, the app asks first, for example "Delete the 40 oldest uncategorized entries?". Click **OK** to delete them, or **Cancel** to keep the old limit.

The command-line tool can also show and change the settings: `fm-object-clip-cli settings` and `fm-object-clip-cli settings set KEY VALUE`. A lower limit from the tool deletes the oldest uncategorized entries at once, with no question. See [Command-Line Tool](Command-Line-Tool#commands).

The app keeps the settings in `settings.json` in the history folder. See [History Files](History-Files).
