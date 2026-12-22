Settings is a page in the main window. To open it, select **fm-object-clip** > **Settings…** (Cmd+,), or click the gear button in the toolbar. To go back to the list, click **History** in the toolbar, or press Escape. Each change applies at once.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/06-settings-dark.png">
  <img src="images/06-settings-light.png" width="450" alt="The Settings window of an earlier version: Appearance set to System, with Light and Dark as other choices; the Uncategorized group name field; the Uncategorized limit field set to 500 entries.">
</picture>

The page has 4 sections: **General**, **History**, **Archive** and **Backup**.

## General

| Setting | Default | What it does |
|---|---|---|
| Appearance | System | System, Light or Dark. System follows the appearance of macOS. |
| Ask before delete | On | The app asks before it deletes entries or a folder. **Don't ask again** in the question turns this off. |
| Check for updates automatically | On | The app checks for a new version at launch and one time each day. |

**Updates** also shows the version of the app and the button **Check for Updates…**. When a new version is ready, it shows the button **Install Update…**. The app installs an update only when you click **Install Update**. Then it opens again. See [Install](Install#update).

## History

| Setting | Default | What it does |
|---|---|---|
| Group name | Uncategorized | The name of the group for the entries in no folder. It changes only the label. A blank name gives "Uncategorized". |
| Limit | 500 | The maximum number of entries in the uncategorized group, from 10 to 100000. Pinned entries and archived entries do not count. When there are more, the app deletes the oldest uncategorized entries that are not pinned. |

Entries in folders, archived entries and pinned entries do not count for the limit, and the app never deletes them. To keep an entry, put it in a [folder](Folders), [pin](Usage-Guide#pin-a-clip) it or [archive](Archive) it. When you unpin an entry in no folder, it counts again, and the app can delete the oldest uncategorized entries at once.

If you set a limit that is lower than the number of uncategorized entries that count now, the app asks first, for example "Delete the 40 oldest uncategorized entries?". Click **OK** to delete them, or **Cancel** to keep the old limit.

The section also shows the number of entries and folders, and the history folder. Click **Show in Finder** to open the history folder.

## Archive

This section shows the number of archived folders and entries. Click **Show the Archive** to see them. See [Archive](Archive).

## Backup

This section has the buttons **Back Up History…** and **Restore from Backup…**, and the folder of the safety backups. See [Backup and Restore](Backup-and-Restore).

## Where the settings are

The app keeps the appearance, the group name and the limit in `settings.json` in the history folder. See [History Files](History-Files). **Ask before delete**, the automatic update check and the recent folders of **Move to Folder** are preferences of the app on this Mac. They are not in `settings.json` or in a backup.

Use `fmclip settings` to show the settings in `settings.json`. Use `fmclip settings set KEY VALUE` to change a setting. A lower limit from the tool immediately deletes the oldest uncategorized entries that are not pinned, with no question. See [Command-Line Tool](Command-Line-Tool#commands).
