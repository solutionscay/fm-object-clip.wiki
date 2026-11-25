This page is for people who write tools that put FileMaker objects on the clipboard, or that read the clipboard like the app does.

## Clipboard capture

The app checks the clipboard (`NSPasteboard.changeCount`) every 0.4 seconds, because macOS does not send an event when the clipboard changes. After a change, the app waits until two checks in a row read the same contents, or until 1.2 seconds have gone by. Then it captures the contents one time. So a copy is in the history 0.4 to 0.8 seconds after Cmd+C, when its contents do not change. If the clipboard changes again before the capture, the app drops the first contents and waits for the new ones. Contents with no FileMaker class (for example plain text) do not wait: at the first check, the app forgets the entry that **Copy Entry** or `restore` put on the clipboard. So the next FileMaker copy of that entry moves it to the top. Any program that puts one of the classes below on the clipboard is captured the same way as FileMaker Pro.

| Class | Objects | Label in the app |
|---|---|---|
| `XMSS` | Script steps | Scripts |
| `XMTB` | Tables | Tables |
| `XMFD` | Fields | Fields |
| `XML2` | Layout objects | Layout |

The pasteboard type of a class is `CorePasteboardFlavorType 0x` followed by the hex of the 4 ASCII letters. For example, the type of `XMSS` is `CorePasteboardFlavorType 0x584D5353`.

## Name and folder from the clipboard

A tool that puts FileMaker objects on the clipboard can add two more classes. They give the entry a name and put it in a folder. FileMaker Pro does not know these classes, so it pastes the FileMaker class only.

| Class | Pasteboard type | Value |
|---|---|---|
| `FOPN` | `CorePasteboardFlavorType 0x464F504E` | The name of the entry |
| `FOPF` | `CorePasteboardFlavorType 0x464F5046` | The folder of the entry |

Each class is optional. The app capture, `fm-object-clip-cli watch` and `fm-object-clip-cli info` read them.

### Write all the classes in one clipboard write

The change count of the clipboard changes when a program clears it or declares its types. It does not change when the program sets the data of one more type. So the app cannot see when a write is complete. It waits until the clipboard is stable (up to about 1 second, see [Clipboard capture](#clipboard-capture)), and then it captures one time. A value that arrives after the capture is ignored.

Do this:

1. Declare all the types at once: the FileMaker class, `FOPN` and `FOPF`.
2. Set the data of each type at once, with no wait between the calls.

```swift
let fm = NSPasteboard.PasteboardType("CorePasteboardFlavorType 0x584D5353")    // XMSS
let name = NSPasteboard.PasteboardType("CorePasteboardFlavorType 0x464F504E")  // FOPN
let folder = NSPasteboard.PasteboardType("CorePasteboardFlavorType 0x464F5046") // FOPF
let pb = NSPasteboard.general
pb.declareTypes([fm, name, folder], owner: nil)
pb.setData(xmlData, forType: fm)
pb.setData(Data("Invoice - Create PDF".utf8), forType: name)
pb.setData(Data("Invoicing".utf8), forType: folder)
```

Do not use `clearContents` and then one `setData` call for each type: then the types arrive one by one. Do not use `NSPasteboardItem` with these type names. It refuses them (`setData` returns false and logs "is not a valid UTI string").

If a tool sets the data slowly, with a pause between the calls, the capture can come before the name or the folder. Then the entry has no name, or it goes to the **Uncategorized** group. The app does not change the entry later. So write all the classes together.

### How the app reads the values

- The data must be UTF-8 text. Data that is not valid UTF-8 is the same as no value.
- Line breaks and tabs become spaces. The app removes the other control characters (for example NUL).
- The app removes the spaces at the start and the end, and keeps the first 200 characters.
- An empty value is the same as no value.
- If one clipboard write has more than one FileMaker class, each object gets the same name and the same folder. FileMaker Pro itself puts one of these classes on the clipboard at a time.

### What the app does with them

- If the folder does not exist, the app makes it. The match with an existing folder ignores case: `project a` goes into `Project A`.
- An entry with a folder is not in the **Uncategorized** group, so it does not count for the Uncategorized limit, and the app never deletes it for the limit. An entry with no `FOPF` goes to the **Uncategorized** group and counts. It can make the app delete the oldest uncategorized entry.
- A folder value that is the name of the Uncategorized group is the same as no folder. The app compares it with the name in Settings and with the default name "Uncategorized", and ignores case. So no folder named "Uncategorized" is made. The exception: if you made a folder with that name yourself, the entry goes into that folder.
- If the class and the XML are the same as an entry, the app does not make a new entry. It moves that entry to the top, and a new name or a new folder replaces the old one. With a folder, the entry leaves the **Uncategorized** group. With no `FOPF` (or the Uncategorized name), the entry stays in its folder.
- **Copy Entry** and `fm-object-clip-cli restore` put the FileMaker class only, not the name or the folder.
- The rule for the Uncategorized name is for the clipboard only. `fm-object-clip-cli add --folder Uncategorized` makes a folder with that name, as before.

## Portal check for layout objects

For layout objects (`XML2`), the app and the command-line tool check that each portal child is in the first portal row. If a portal child is not in the first row, a capture keeps the entry and shows a warning, and `add` and `restore` stop unless you give `--force`. See [the portal check](Command-Line-Tool#portal-check) for the rules.
