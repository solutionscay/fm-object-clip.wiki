Archive a finished folder or an entry to take it out of the main list. An archived entry keeps its folder, its name, its order and its XML. The limit does not count archived entries, and the app never deletes them for the limit.

## Archive

- **An entry:** right-click the entry and select **Archive**, or select it and select **File** > **Archive** (Control-Command-A). When you select more than one entry, **Archive** acts on all of them.
- **A folder:** right-click the folder row and select **Archive Folder**, or select the folder row and select **File** > **Archive Folder**. The folder and all its entries go to the archive.

To undo an archive, select **Edit** > **Undo** (Cmd+Z).

## See the archive

Select **View** > **Show Archived** (Shift-Command-A), or click the archive button in the toolbar. The list then shows only the archived items, with the bar **Archive** at the top:

- the archived folders, with all their entries
- the other folders that have archived entries, with only those entries
- the archived entries in no folder

Search and the type filter also work in the archive. In the archive, each folder has its own [clip numbers](Folders#clip-numbers). To go back to the main list, click **Done** in the bar, or select **View** > **Show Archived** again.

## Unarchive

In the archive view, right-click the item and select **Unarchive** or **Unarchive Folder**. Or select it and use the same items in the **File** menu.

- An archived entry in an active folder, or in no folder, goes back to its place.
- An entry in an archived folder goes to the **Uncategorized** group. The folder stays archived. A short note at the bottom of the window tells you this.
- A new copy of an archived object in FileMaker Pro also puts the entry back in the main list. If its folder is archived, the folder goes back to the main list too.

When entries go back to the **Uncategorized** group, the limit can delete the oldest uncategorized entries that are not pinned.

## Archive in other places

- **Settings** > **Archive** shows the number of archived folders and entries, and the button **Show the Archive**.
- A backup has the archived entries and the archived folders. See [Backup and Restore](Backup-and-Restore).
- Use `fmclip` with `archive`, `unarchive`, `folder archive`, `folder unarchive` and `list --archived`. See [Command-Line Tool](Command-Line-Tool#commands).

NOTE: Versions before v1.1.1 do not know about the archive, and their limit can delete archived entries. After you use the archive, do not go back to an earlier version.
