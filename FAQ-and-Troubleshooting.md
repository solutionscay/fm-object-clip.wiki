## macOS does not open the app

The app has an ad hoc signature, because Apple silicon runs only signed code. It has no Developer ID signature and is not notarized. So macOS can refuse to open it the first time. Right-click the app and select **Open**.

## Where are my entries?

The history is in `~/Library/Application Support/fm-object-clip/history/`. Each entry is a plain XML file, with an `index.json` file for the titles, names and folders. See [History Files](History-Files).

If you closed the window, the app still runs. Click the app in the Dock, or select **Window** > **History Window** (Cmd+0).

## Why did old entries go away?

The app keeps 500 entries in the **Uncategorized** group (the entries in no folder). When there are more, it deletes the oldest uncategorized entries. Entries in folders do not count, and the app never deletes them. To keep an entry, put it in a [folder](Folders). To change the limit, see [Settings](Settings).

To get entries back that you deleted yourself, select **Edit** > **Undo** (Cmd+Z).

## Why did a copy not make a new entry?

If you copy the same object again, the app does not make a second entry. It moves the old entry to the top. The app also does not capture plain text or other FileMaker clipboard types, for example custom functions (`XMFN`), the older layout type `XMLO`, whole scripts or value lists. See [Usage Guide](Usage-Guide#copy-objects-in-filemaker-pro).

## Why is there no Liquid Glass?

The window uses Liquid Glass on macOS 26 and later only.

## Cmd+C copies the entry, not the text I selected

When an entry is selected, Cmd+C copies the entry, also when you select text in the XML view. To copy only the selected text, use **Edit** > **Copy**.

## Can I change the XML in the app?

No. The XML view is for display only. **Copy Entry** and **Save As…** always use the XML as it was captured.

## Copy Entry asks before it copies a layout object

For layout objects with a portal, the app checks that each portal child is in the first portal row. If it is not, **Copy Entry** asks before it copies. **Cancel** leaves the clipboard as it was. **Copy Anyway** copies the entry. See [the portal check](Command-Line-Tool#portal-check).

## Limits

- The app is for macOS only. FileMaker Pro for Windows uses different clipboard formats.
- The app captures only 4 types: script steps, tables, fields and layout objects.
- You cannot change the XML in the app.
- For layout objects with a portal, the app checks that each portal child is in the first portal row. If it is not, **Copy Entry** asks before it copies.
- The app does not paste into FileMaker Pro. You press Cmd+V.
