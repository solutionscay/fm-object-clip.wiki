## Where the history is

The history is in `~/Library/Application Support/fm-object-clip/history/`. Each entry is a plain XML file, with an `index.json` file for the titles, names and folders. Other programs and scripts can read these files.

Your history can contain the names and the logic of your FileMaker solutions. Do not put it in a public repository.

A test history in another folder is possible: start the app with `-HistoryFolder PATH`, or use `fmclip --history DIR` before the command. See [DEVELOPMENT.md](https://github.com/solutionscay/fm-object-clip/blob/main/docs/DEVELOPMENT.md).

## The files

- Each entry is one file, `<id>.xml`. The file has the clipboard data as UTF-8 XML, with no changes.
- The file `index.json` has one item for each entry, with these fields:

| Field | Value |
|---|---|
| `id` | An id that is different for each entry. It is also the name of the `.xml` file. |
| `class` | `XMSC` (whole scripts), `XMSS` (script steps), `XMTB`, `XMFD` or `XML2` |
| `time` | The time of the capture, in ISO 8601 |
| `title` | A short name from the XML. For whole scripts (`XMSC`): the name of the first script, and `+ N more` if there are more scripts. For script steps (`XMSS`): the first comment that has text, and the count of steps. If no comment has text, the first step that does something (not `Set Error Capture`, `Allow User Abort`, `Freeze Window` or `Enter Browse Mode`), as a short preview. |
| `titleVersion` | The version of the title rules. When the rules change, the app or the CLI makes the title again one time for each entry. |
| `sha256` | The hash of the data |
| `source` | `clipboard`, or `cli` for an entry from `fmclip add` |
| `name` | Optional. The name from **Rename** or from `fmclip add --name`. The window shows it in place of `title`. |
| `note` | Optional string. The note of the entry, one or more lines. The field is absent if there is no note. Backups include it. A merge fills only a missing note. |
| `fmFile` | Optional string. The name of the FileMaker file, without `.fmp12`. The user or `fmclip` sets it. |
| `pinned` | Optional. `true` when you pinned the entry. |
| `folder` | Optional. The folder of the entry. |
| `position` | Optional. The sort order of the entry in its folder, or in the uncategorized group. It starts at 0. A drag in the app, `FOPO` or `fmclip add --order` sets it: `FOPO` 1 and `--order 1` give 0. A move to another folder removes it. It is not the clip number that the app shows. See [The order in a folder](Folders#the-order-in-a-folder). |
| `archived` | Optional. `true` when you archived the entry. An entry in an archived folder is also archived, with no value here. See [Archive](Archive). |
| `canonical` | The SHA-256 of the canonical XML, for the duplicate check. An entry from an earlier version can have no value. The app adds it when it needs it. |

- The file `folders.json` has the names of the folders, also the empty folders, in the order of the list.
- The file `archived-folders.json` has the names of the archived folders. Each name is also in `folders.json`.
- The file `pinned-folders.json` has the names of the pinned folders. There is no file if no folder has a pin. The order in `folders.json` does not change when you pin a folder.
- The file `settings.json` has the settings (see [Settings](Settings)).
- The file `.last-restore.json` has the class and the hashes of the last entry that **Copy Entry** or `fmclip restore` put on the clipboard. When the clipboard gets other contents, the app deletes the file.
- The file `.generation` changes at each **Replace** from a backup (app or CLI). When an open window sees a new value, it clears its Undo steps, so that an Undo cannot bring entries of the old history into the new one.
- The items of `index.json` are in the order of the capture time, newest first. The app shows them in the order of each folder (see [The order in a folder](Folders#the-order-in-a-folder)). The app calculates the clip numbers when it shows the list. The files do not keep them.
- The history keeps 500 uncategorized entries (entries in no folder that are not archived and not pinned). You can change the limit in **Settings**. When there are more uncategorized entries, the app or the CLI deletes the oldest uncategorized entries. Entries in folders, archived entries and pinned entries do not count, and the app never deletes them.
- If a new capture has the same class and the same content as an entry, the app does not add a new entry. It gives the old entry the new time and puts it first in `index.json`. The entry keeps the bytes of the first capture. If the entry was archived, it goes back to the main list. The same content is the same bytes, or the same canonical XML.
- A copy from the app (**Copy Entry**) or from `fmclip restore` does not change the entry. The entry keeps its time and its place. When you paste, FileMaker Pro can put the same object on the clipboard again. The app does not move the entry for this capture. The rule stops when the clipboard gets other contents. Then an identical copy in FileMaker Pro moves the entry to the top again.
- The canonical XML does not include these items:
  - the XML declaration
  - the whitespace between elements
  - the order of the attributes
  - extra spaces and line breaks in the value of an attribute
  - comments
  - the form of text (CDATA or plain text)
  - character references
  - the form of empty elements (`<a/>` or `<a></a>`)
- FileMaker Pro can put one script on the clipboard two times, a few seconds apart. First it puts compact XML. Then it puts pretty-printed XML with a declaration and a text flavor. The two captures give one entry.

The files are plain XML and JSON. Scripts and agents can read them without the app.

### Whole scripts and earlier versions

**WARNING: FMObjectClip 1.2.5 and older cannot open a history that contains whole-script clips. Update every Mac that shares a history.**

Those versions do not know the class `XMSC`. One `XMSC` entry in `index.json`, also an archived one, stops them from reading the full file:

- **The app is already open:** it keeps showing the entries that it read before, with no message about the change. It cannot keep new copies: it shows an error when you copy script steps, tables, fields or layout objects, and ignores whole scripts.
- **You open the app:** it shows the error "Cannot open the history" and an empty list. It does not watch the clipboard, so it does not capture copies.
- **`fmclip`** stops with exit code 1 if a command opens the history.

The old version does not change or delete the entries. Version 1.2.6 and later can open the history.

### Notes, pins, file names and earlier versions

**WARNING: Older versions drop data that they do not know, the first time they save the history. Update every Mac that shares a history.**

- 1.2.10 and older drop clip notes.
- 1.2.9 and older also drop clip pins. Folder pins stay.
- 1.2.8 and older also drop FileMaker file names.

## Backup file format

A backup is one file with the full history: all the entries with their XML, all the folders in their order, the archived folders, and the settings. The file is UTF-8 JSON, pretty-printed, with sorted keys:

| Field | Value |
|---|---|
| `format` | `fm-object-clip-backup` |
| `version` | `1`. The app refuses a higher version. |
| `created` | The time of the backup, ISO 8601 |
| `folders` | The folder names, in their order |
| `archivedFolders` | The names of the archived folders. A backup from an earlier version has no `archivedFolders`. Then no folder is archived. |
| `pinnedFolders` | The names of the pinned folders. A backup from an earlier version has no `pinnedFolders`. Then no folder has a pin. |
| `settings` | The object of `settings.json`, or `null` |
| `entries` | The entries, newest first. Each entry has the fields of `index.json`, also `position` and `archived`, and `data`: the XML bytes in base64. The bytes must agree with `sha256`. |

Use `fmclip backup FILE` to save a backup. Use `fmclip import-backup FILE [--replace]` to restore it. See [Command-Line Tool](Command-Line-Tool#commands) and [Backup and Restore](Backup-and-Restore).
