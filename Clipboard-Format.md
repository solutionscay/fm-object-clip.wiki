This page is for people who write tools that put FileMaker objects on the clipboard, or that read the clipboard like the app does.

## Clipboard capture

The app checks the clipboard (`NSPasteboard.changeCount`) every 0.4 seconds, because macOS does not send an event when the clipboard changes. After a change, the app waits until two checks in a row read the same contents, or until 1.2 seconds have gone by. Then it captures the contents one time. So a copy is in the history 0.4 to 0.8 seconds after Cmd+C, when its contents do not change. If the clipboard changes again before the capture, the app drops the first contents and waits for the new ones. Contents with no FileMaker class (for example plain text) do not wait: at the first check, the app forgets the entry that **Copy Entry** or `restore` put on the clipboard. So the next FileMaker copy of that entry moves it to the top. Any program that puts one of the classes below on the clipboard is captured the same way as FileMaker Pro.

| Class | Objects | Label in the app |
|---|---|---|
| `XMSC` | Whole scripts and script folders | Scripts |
| `XMSS` | Script steps | Script Steps |
| `XMTB` | Tables | Tables |
| `XMFD` | Fields | Fields |
| `XML2` | Layout objects | Layout |

The pasteboard type of a class is `CorePasteboardFlavorType 0x` followed by the hex of the 4 ASCII letters. For example, the type of `XMSS` is `CorePasteboardFlavorType 0x584D5353`, and the type of `XMSC` is `CorePasteboardFlavorType 0x584D5343`.

### Whole scripts and script steps

`XMSC` and `XMSS` are different classes. Both have the root element `<fmxmlsnippet type="FMObjectList">`, but the elements in it are different:

- `XMSC` is for whole scripts, from the script list of the Script Workspace. The elements are `Script`, or `Group` for a script folder. The steps are in the `Script` elements. Paste it in the script list.
- `XMSS` is for steps, from the step editor. The elements are `Step`, with no `Script` around them. Paste it in the step editor.

In the list, each class has its own icon. When you select one entry, the bar on the right side shows the type name: **Script** (**Scripts** for more than one) for `XMSC`, and **Script Steps** for `XMSS`. The **Scripts** filter shows both. FMObjectClip 1.2.6 and later capture `XMSC`. See [History Files](History-Files#whole-scripts-and-earlier-versions) before you share a history with an earlier version.

## Name, folder and order from the clipboard

A tool that puts FileMaker objects on the clipboard can add three more classes. They give the entry a name, put it in a folder, and set its place in the folder. FileMaker Pro does not know these classes, so it pastes the FileMaker class only.

| Class | Pasteboard type | Value |
|---|---|---|
| `FOPN` | `CorePasteboardFlavorType 0x464F504E` | The name of the entry |
| `FOPF` | `CorePasteboardFlavorType 0x464F5046` | The folder of the entry |
| `FOPO` | `CorePasteboardFlavorType 0x464F504F` | The sort order of the entry in its folder: a positive integer |

Each class is optional. The app capture, `fmclip watch` and `fmclip info` read them. `fmclip add --order N` sets the same sort order as `FOPO`.

### Write all the classes in one clipboard write

The change count of the clipboard changes when a program clears it or declares its types. It does not change when the program sets the data of one more type. So the app cannot see when a write is complete. It waits until the clipboard is stable (up to 1.2 seconds, see [Clipboard capture](#clipboard-capture)), and then it captures one time. A value that arrives after the capture is ignored.

Do this:

1. Declare all the types at once: the FileMaker class, `FOPN`, `FOPF` and `FOPO`.
2. Set the data of each type at once, with no wait between the calls.

```swift
let fm = NSPasteboard.PasteboardType("CorePasteboardFlavorType 0x584D5353")    // XMSS
let name = NSPasteboard.PasteboardType("CorePasteboardFlavorType 0x464F504E")  // FOPN
let folder = NSPasteboard.PasteboardType("CorePasteboardFlavorType 0x464F5046") // FOPF
let order = NSPasteboard.PasteboardType("CorePasteboardFlavorType 0x464F504F")  // FOPO
let pb = NSPasteboard.general
pb.declareTypes([fm, name, folder, order], owner: nil)
pb.setData(xmlData, forType: fm)
pb.setData(Data("Invoice - Create PDF".utf8), forType: name)
pb.setData(Data("Invoicing".utf8), forType: folder)
pb.setData(Data("3".utf8), forType: order)
```

Do not use `clearContents` and then one `setData` call for each type: then the types arrive one by one. Do not use `NSPasteboardItem` with these type names. It refuses them (`setData` returns false and logs "is not a valid UTI string").

If a tool sets the data slowly, with a pause between the calls, the capture can come before the name, the folder or the order. Then the entry has no name, it goes to the **Uncategorized** group, or it has no sort order. The app does not change the entry later. So write all the classes together.

### How the app reads the name and the folder

- The data must be UTF-8 text. Data that is not valid UTF-8 is the same as no value.
- Line breaks and tabs become spaces. The app removes the other control characters (for example NUL).
- The app removes the spaces at the start and the end, and keeps the first 200 characters.
- An empty value is the same as no value.
- If one clipboard write has more than one FileMaker class, each object gets the same name, the same folder and the same order. FileMaker Pro itself puts one of these classes on the clipboard at a time.

### How the app reads the order

- The data must be UTF-8 text with only the digits 0 to 9, for example `3`. Zeros at the start (`003`) and spaces or line breaks at the start and the end are permitted.
- The value must be 1 or more. `0`, a negative number, a sign (`+3`), a decimal point, or a number that is too large is the same as no value. The capture ignores a bad value and keeps the entry. `add --order` refuses a bad value with exit code 2.

### What the app does with them

- If the folder does not exist, the app makes it. The match with an existing folder ignores case: `project a` goes into `Project A`.
- An entry with a folder is not in the **Uncategorized** group, so it does not count for the Uncategorized limit, and the app never deletes it for the limit. An entry with no `FOPF` goes to the **Uncategorized** group and counts, unless it is pinned. It can make the app delete the oldest uncategorized entry that is not pinned.
- A folder value that is the name of the Uncategorized group is the same as no folder. The app compares it with the name in Settings and with the default name "Uncategorized", and ignores case. So no folder named "Uncategorized" is made. The exception: if you made a folder with that name yourself, the entry goes into that folder.
- The rule for the Uncategorized name is for the clipboard only. `fmclip add --folder Uncategorized` makes a folder with that name.
- If the class and the XML are the same as an entry, the app does not make a new entry. It gives that entry the time of the new capture, and a new name, a new folder or a new order replaces the old one. With a folder, the entry leaves the **Uncategorized** group. With no `FOPF` (or the Uncategorized name), the entry stays in its folder. With no `FOPO`, the entry keeps its order in the same folder. A move to another folder clears the old order.
- **Copy Entry** and `fmclip restore` put the FileMaker class only, not the name, the folder or the order.

### What the order does

`FOPO` sets the sort order of the entry in its folder, or in the **Uncategorized** group. It does not set the clip number that the app shows, and it does not change the name. The app does not add the number to the name, and does not remove a number from the name.

- In a group where one or more entries have an order, the entries with an order come first, the lowest order first. Entries with the same order are newest first.
- The entries with no order come after them, newest first.
- The clip number is the place of the entry in its group: 1, 2, 3 and so on. So two entries with the orders `10` and `20`, and no other entries with an order, show as clip 1 and clip 2.
- A drag in the app gives each entry of the group a new order. See [The order in a folder](Folders#the-order-in-a-folder).

In the files, the order is the field `position`, which starts at 0. `FOPO` 1 is `position` 0. The JSON from `fmclip` shows the order as `order`, which starts at 1. See [History Files](History-Files#the-files).

## Portal check for layout objects

For layout objects (`XML2`), the app and `fmclip` check that each portal child is in the first portal row. If a portal child is not in the first row, a capture keeps the entry and shows a warning, and `add` and `restore` stop unless you give `--force`. See [the portal check](Command-Line-Tool#portal-check) for the rules.
