A backup is one file with your full history: all the entries, all the folders in their order, and the settings.

## Make a backup

Select **File** > **Back Up History…** and select where to save the file. The default name is `fm-object-clip-backup-YYYY-MM-DD.json`.

## Restore a backup

Select **File** > **Restore from Backup…** and select the backup file. Then select one of these:

- **Merge** (the default): the app adds the entries of the backup that are not in your history, and the folders that are missing. Your current entries and your settings do not change.
- **Replace**: the app replaces your full history and your settings with the backup. Before it does this, it saves your current history to `~/Library/Application Support/fm-object-clip/backups/`. To go back, restore that file with **Replace**.

If the file is not a correct backup, the app shows an error and changes nothing.

## From the command line

The command-line tool has the same operations: `backup FILE` and `import-backup FILE [--replace]`. See [Command-Line Tool](Command-Line-Tool#commands).

## The file format

A backup is UTF-8 JSON. For its fields, see [History Files](History-Files#backup-file-format).
