A backup is one file with your full history: all the entries, all the folders in their order, the archive, the pins, the notes, the FileMaker file names, the order of the entries in each folder, and the settings.

## Make a backup

Select **File** > **Back Up History…**, or click **Back Up History…** in **Settings** > **Backup**. Then select where to save the file. The default name is `fm-object-clip-backup-YYYY-MM-DD.json`.

## Restore a backup

Select **File** > **Restore from Backup…**, or click **Restore from Backup…** in **Settings** > **Backup**. Select the backup file. Then select one of these:

- **Merge** (the default): the app adds the entries of the backup that are not in your history, and the folders that are missing. A new entry keeps its folder, its name, its note, its FileMaker file name, its pin, its order and its archive state. A folder that the merge adds keeps its pin and its archive state. If an entry of the backup is already in your history, the merge does one thing only: when your entry has no note, it gets the note from the backup. The merge never overwrites a note. Your current entries do not change in any other way. Your current folders and your settings do not change.
- **Replace**: the app replaces your full history and your settings with the backup. Before it does this, it saves your current history to the safety backups folder, `~/Library/Application Support/fm-object-clip/backups/`. To go back, restore that file with **Replace**.

If the file is not a correct backup, the app shows an error and changes nothing.

After a **Replace**, **Edit** > **Undo** cannot undo the changes that you made before the **Replace**.

To see the safety backups, click **Show in Finder** in **Settings** > **Backup**.

## From the command line

Use `fmclip backup FILE` to save a backup. Use `fmclip import-backup FILE [--replace]` to restore it. See [Command-Line Tool](Command-Line-Tool#commands).

## The file format

A backup is UTF-8 JSON. For its fields, see [History Files](History-Files#backup-file-format).
