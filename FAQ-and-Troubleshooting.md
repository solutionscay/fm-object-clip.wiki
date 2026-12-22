## macOS does not open the app

The app from the [latest release](https://github.com/solutionscay/fm-object-clip/releases/latest) has a Developer ID signature and Apple notarized it, so macOS opens it.

An app that you build from the source code has an ad hoc signature only, because Apple silicon runs only signed code. It has no Developer ID signature and is not notarized. So macOS can refuse to open it the first time. Right-click the app and select **Open**.

## Where are my entries?

The history is in `~/Library/Application Support/fm-object-clip/history/`. Each entry is a plain XML file, with an `index.json` file for the titles, names and folders. See [History Files](History-Files).

If you closed the window, the app still runs. Click the app in the Dock, or select **Window** > **History Window** (Cmd+0).

If you archived an entry or its folder, the main list does not show it. Select **View** > **Show Archived** (Shift-Command-A). See [Archive](Archive).

## Why did old entries go away?

The app keeps 500 entries in the **Uncategorized** group (the entries in no folder). When there are more, it deletes the oldest uncategorized entries. Entries in folders, archived entries and pinned entries do not count, and the app never deletes them. To keep an entry, put it in a [folder](Folders), [pin](Usage-Guide#pin-a-clip) it or [archive](Archive) it. To change the limit, see [Settings](Settings).

To get entries back that you deleted yourself, select **Edit** > **Undo** (Cmd+Z).

## Why did a copy not make a new entry?

If you copy the same object again, the app does not make a second entry. It gives the old entry the new time. In a group that shows the newest entry first, the entry moves to the top. The app also does not capture plain text or other FileMaker clipboard types, for example custom functions (`XMFN`), the older layout type `XMLO`, or value lists. See [Usage Guide](Usage-Guide#copy-objects-in-filemaker-pro).

## Why is a new copy at the bottom of a folder?

You changed the order of the folder with a drag, or a tool set a sort order with `FOPO` or `add --order`. Then a new entry goes after the entries that have a sort order. Drag it to the place that you want. See [The order in a folder](Folders#the-order-in-a-folder).

## Why did the number of an entry change?

The number on a row is the place of the entry in its folder now. It changes when entries come into the folder, go out of it, or move in it. A search or a type filter does not change it. To find the same entry later from a script, use its id. See [Clip numbers](Folders#clip-numbers).

## Why is there no Liquid Glass?

The window uses Liquid Glass on macOS 26 and later only.

## Cmd+C copies the entry, not the text I selected

When an entry is selected, Cmd+C copies the entry, also when you select text in the XML view. To copy only the selected text, use **Edit** > **Copy**.

## Can I change the XML in the app?

No. The XML view is for display only. **Copy Entry** and **Save As…** always use the XML as it was captured.

## Copy Entry asks before it copies a layout object

For layout objects with a portal, the app checks that each portal child is in the first portal row. If it is not, **Copy Entry** asks before it copies. **Cancel** leaves the clipboard as it was. **Copy Anyway** copies the entry. See how [`fmclip` checks portal objects](Command-Line-Tool#portal-check).

## Limits

- The app is for macOS only. FileMaker Pro for Windows uses different clipboard formats.
- The app captures only 5 types: whole scripts, script steps, tables, fields and layout objects.
- You cannot change the XML in the app.
- For layout objects with a portal, the app checks that each portal child is in the first portal row. If it is not, **Copy Entry** asks before it copies.
- The app does not paste into FileMaker Pro. You press Cmd+V.
