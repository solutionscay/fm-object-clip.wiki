Use folders to keep the entries of one project or one topic together. Folders are flat: a folder cannot contain a folder. An entry is in one folder or in no folder. The entries in no folder are in the **Uncategorized** group, after the folders.

## Work with folders

- **Make a folder:** select **File** > **New Folder…** (Cmd+Shift+N), or right-click a folder row.
- **Move entries to a folder:** drag the entries onto the folder row. When you drag a selected entry, the drag moves all the selected entries. An outline around the folder row shows that the entries go into the folder. Or select **File** > **Move to Folder…** (Control-Command-M), or right-click an entry and select **Move to Folder**.
- **Take an entry out of its folder:** drag it onto the **Uncategorized** row, or select **Move to Folder…** and then the **Uncategorized** group.
- **Change the order of the entries:** see [The order in a folder](#the-order-in-a-folder).
- **Pin a folder:** right-click the folder row and select **Pin Folder**, or select it and select **File** > **Pin Folder** (Shift-Cmd-P). See [Pinned folders](#pinned-folders).
- **Change the order of the folders:** drag a folder row up or down. A line shows where the folder goes. You can also select a folder and select **File** > **Move Folder Up** or **Move Folder Down**, or use the same items on the right-click menu of the folder. The **Uncategorized** group always stays last.
- **Rename or delete a folder:** right-click the folder row, or select it and use **File** > **Rename Folder…** or **Delete Folder…**. The app asks before it deletes the folder (see [Settings](Settings) to stop the question). When you delete a folder, its entries go to the **Uncategorized** group. The app does not delete them. The entries of an archived folder stay in the archive.
- **Archive a folder:** right-click the folder row and select **Archive Folder**, or select it and select **File** > **Archive Folder**. See [Archive](Archive).
- **Open or close a folder:** click the folder row. While a type filter or a search is active, the folders stay open. The app keeps the open folders between launches.

To undo a folder move or a folder delete, select **Edit** > **Undo** (Cmd+Z). The Undo puts a deleted folder back at its place, with its entries.

## Pinned folders

Pinned folders come first in the list, before the other folders. You can change the order of the pinned folders, and the order of the other folders, but a move does not take a folder from one group to the other. To take the pin off, select **Unpin Folder**. The folder goes back to its place in the order of all the folders.

To pin a clip, see [Pin a clip](Usage-Guide#pin-a-clip).

## Move to Folder

**File** > **Move to Folder…** (Control-Command-M) opens a sheet for the selected entries:

1. Type a part of the folder name in the search field. The list shows the folders that contain the text.
2. Use Up Arrow and Down Arrow to select a folder. Your recent folders are at the top.
3. Press Return, or double-click the folder.

To make a folder for the entries, click **New Folder…** in the sheet. To close the sheet and move nothing, press Escape.

When you right-click an entry, **Move to Folder** shows the last 5 folders that you moved entries to. Select **Other…** to open the sheet. If you did not move entries to a folder before, **Move to Folder…** opens the sheet at once.

## The order in a folder

To change the order of the entries, drag one or more entries above or below an entry row. A line shows where the entries go. The entries stay together in the order of the list. If you drop the entries on a row in another folder, they move to that folder, at the place of the line. The app keeps the order after a restart and in a backup.

When you drop entries above or below a row, the app gives each entry of that folder a sort order. Then:

- A new copy in FileMaker Pro goes after the entries that have a sort order.
- An entry that you move to the folder by its folder row, or with **Move to Folder**, goes after the entries that have a sort order. A move to another folder removes the sort order of the entry.

In a folder where no entry has a sort order:

- If all the entries have names, the entries are in the order of their names ("2" comes before "10").
- Else the newest entry is at the top.

The **Uncategorized** group uses the same rules, but it does not sort by name: with no sort order, the newest entry is at the top.

A tool or a script can also set the sort order of a new entry, with the clipboard class `FOPO` or with `fmclip add --order N`. The sort order does not change the name. See [What the order does](Clipboard-Format#what-the-order-does).

## Clip numbers

Each entry row shows a number: the place of the entry in its folder now. The first entry of a folder is 1. The **Uncategorized** group has its own numbers.

- The app numbers all the active entries of the folder. A search or a type filter does not change the numbers. When a search hides clip 1, the next entry still shows 2.
- The number changes when entries come into the folder, go out of it, or move in it.
- In the archive view, each folder has its own numbers for its archived entries.
- The number is not part of the name. It does not change the name or the XML.

`fmclip` uses the same numbers, for example `fmclip restore --folder Invoicing 2`. See [Command-Line Tool](Command-Line-Tool#select-an-entry).

## The Uncategorized group

The app keeps 500 uncategorized entries. When there are more, the app deletes the oldest uncategorized entries. Entries in folders, archived entries and pinned entries do not count for the limit, and the app never deletes them. To keep an entry, put it in a folder, pin it or archive it.

You can change the name of the group and the limit in [Settings](Settings).
