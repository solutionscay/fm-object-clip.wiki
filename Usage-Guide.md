This page tells how to copy objects into the app, paste them again, and rename and delete entries. For folders, the order of the entries and the clip numbers, see [Folders](Folders). To take finished work out of the list, see [Archive](Archive). To find an entry and see its XML, see [Find and Show XML](Find-and-Show-XML).

## Copy objects in FileMaker Pro

Keep the app open. In FileMaker Pro, copy objects as usual with Cmd+C. For example, copy scripts or script steps in the Script Workspace, tables or fields in **Manage Database**, or objects on a layout in Layout mode. The app adds each copy to its history.

The app captures these types:

| Type in the app | What you copied in FileMaker Pro |
|---|---|
| Scripts | Whole scripts and script folders |
| Script Steps | Script steps |
| Tables | Tables |
| Fields | Fields |
| Layout | Layout objects |

The app does not capture plain text or other FileMaker clipboard types, for example custom functions (`XMFN`), the older layout type `XMLO`, or value lists.

A copy is in the history 0.4 to 0.8 seconds after Cmd+C.

If you copy the same object again, the app does not make a second entry. It gives the old entry the new time. In a group that shows the newest entry first, the entry moves to the top. If the entry was archived, it goes back to the main list.

A new copy from FileMaker Pro goes to the **Uncategorized** group. Each entry row shows its type, its [clip number](Folders#clip-numbers), its name and its time.

If a [type filter or a search](Find-and-Show-XML#find-an-entry) is active and the new copy does not match it, the list does not show the copy. The app keeps it, and shows the note "New clip hidden by filter" at the bottom of the list for 6 seconds. Click **Show** in the note to clear the filter and the search, open the group of the entry and select it. If you do not click **Show**, clear the filter and the search yourself to see the entry.

A tool that puts FileMaker objects on the clipboard can also give the entry a name, a folder and a sort order. See [Clipboard Format](Clipboard-Format#name-folder-and-order-from-the-clipboard).

For layout objects with a portal, the app checks that each portal child is in the first portal row. If it is not, the app keeps the entry as FileMaker Pro wrote it and shows a warning. See how [`fmclip` checks portal objects](Command-Line-Tool#portal-check).

When you close the window, the app continues to keep your copies. To open the window again, click the app in the Dock, or select **Window** > **History Window** (Cmd+0). To stop the app, press Cmd+Q.

## Paste an object again

1. In the app, double-click the entry. Or select it and press Return, select **File** > **Copy Entry** (Cmd+C), or right-click it and select **Copy Script**, **Copy Script Steps**, **Copy Tables**, **Copy Fields** or **Copy Layout Objects**.
2. The row shows a green check mark and "Copied" for about 1 second.
3. In FileMaker Pro, go to the place for the object (for example, the Script Workspace) and press Cmd+V.

The app does not paste into FileMaker Pro for you. A copy from the app does not change the entry or its place in the list.

For layout objects that fail the portal check, **Copy Entry** asks first. **Cancel** leaves the clipboard as it was. **Copy Anyway** copies the entry.

## Rename an entry

Without a name, the app makes a title from the XML. For whole scripts, the title is the name of the first script, and the number of other scripts if there are more. For script steps, the title is the first comment that has text, and the number of steps. If no comment has text, the app uses a step in place of the comment.

To give an entry a name, select **File** > **Edit Info…** (Cmd+R), or double-click the title on the right side. To go back to the automatic title, delete the name. The name does not change the XML.

To copy the title as text, click the copy icon to the left of the title on the right side, or right-click the entry and select **Copy Name**. The app does not keep plain text, so this does not make an entry. Without a name, the app copies the automatic title.

## Set the FileMaker file

You can record the FileMaker file that a clip came from. The app does not find it for you: a clip shows *Unknown* until you set the file.

- For one clip, select **File** > **Edit Info…** (Cmd+R) and type the name in **FileMaker file**. To clear it, delete the name.
- For one or more clips, select them, right-click one of them and select **FileMaker File**. Then select a file name that you used before, **Other…** or **None**.

The app removes `.fmp12` from the end of the name. From a script, use [`fmclip set-file`](Command-Line-Tool#commands).

FMObjectClip 1.2.8 and older drop FileMaker file names the first time they save the history.

## Pin a clip

To pin the selected clips, select **File** > **Pin** (Shift-Cmd-P), right-click a clip and select **Pin**, or click the pin next to the title on the right side.

- The **Pinned** section at the top of the list shows the pinned clips. Each clip also stays in its folder, with its number.
- The filters and the search also apply to the **Pinned** section. The archive view does not show the section.
- A pinned clip in the **Uncategorized** group does not count for the limit. When you unpin it, it counts again, and the app can delete the oldest uncategorized entries at once.
- To take the pin off, select **Unpin**. To undo a pin or an unpin, select **Edit** > **Undo** (Cmd+Z).

To pin a folder, see [Pinned folders](Folders#pinned-folders). From a script, use [`fmclip pin`](Command-Line-Tool#commands).

FMObjectClip 1.2.9 and older drop clip pins the first time they save the history. Folder pins stay.

## Add a note to a clip

In version 1.2.11 and later, a clip can have a note, for example how to paste it or what it needs.

1. Select the clip.
2. Select **Edit Info…** and type in **Note**. Return makes a new line.
3. Press Cmd+Return to save.

The note shows above the code. A long note shows 3 lines. Click **Show more** to read all of it. In version 1.2.12 and later, a click on a web or mail link in the note opens it. To change the note, double-click it, or click the pencil that shows when the pointer is on it. To remove the note, delete the text.

A clip with a note has a note icon in the list. The search in the app also finds text in notes.

To set notes from a script, use [`fmclip note`](https://github.com/solutionscay/fm-object-clip/wiki/Command-Line-Tool#commands). FMObjectClip 1.2.10 and older drop clip notes the first time they save the history. Update every Mac that shares a history.

## Select and delete entries

- Cmd+click to add an entry to the selection. Shift+click to select a range. Cmd+A selects all the entries that the list shows.
- To delete the selected entries, press Delete, or select **File** > **Delete…** (Cmd+Delete). The app asks first. Press Return, or click **Delete**, to delete the entries.
- To get deleted entries back, select **Edit** > **Undo** (Cmd+Z).
- To stop the question, select **Don't ask again** in the question (macOS 14 and later), or turn off **Settings** > **General** > **Ask before delete**.

When you select more than one entry, **Move to Folder…**, **Archive** and **Delete…** act on all of them. When you right-click an entry in the selection, **Move to Folder**, **Archive** and **Delete…** in the menu act on all the selected entries.

## Old entries in no folder

The entries in no folder are in the **Uncategorized** group. The app keeps 500 of them. When there are more, the app deletes the oldest uncategorized entries. Entries in folders, archived entries and pinned entries do not count, and the app never deletes them. To keep an entry, put it in a [folder](Folders), [pin](#pin-a-clip) it or [archive](Archive) it. To change the limit, see [Settings](Settings).
