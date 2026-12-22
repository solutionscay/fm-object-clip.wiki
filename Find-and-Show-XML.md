## Find an entry

- **Filter by type:** click All, Scripts, Tables, Fields or Layout at the top of the window, or use **View** > **All Types** (Cmd+1) to **Layout** (Cmd+5).
- **Search:** type in the search field. The search looks in the name that each row shows (the name you gave the entry, or its automatic title if it has no name) and in the [note](Usage-Guide#add-a-note-to-a-clip) of the entry. The search is not case-sensitive and finds a part of the text. If the note matches, the note icon of the row has a color, and the note shows the match in yellow. It works together with the type filter.

The search in the app does not find text in the XML of an entry. To find an entry by a word in its XML, use the [command-line tool](Command-Line-Tool): `fmclip find-text TEXT` looks in the name, the automatic title, the note and the XML. `fmclip find-name TEXT` looks only in the shown name. The XML view in the app has no Find command.

While a filter or a search is active, the list shows only the folders that have a match, and these folders are open. The entries keep their [clip numbers](Folders#clip-numbers).

In the archive view, the filter and the search find archived entries only. See [Archive](Archive).

## See the contents

When you select an entry, the right side shows its type, its name, the time of the capture and a short summary of it. For a script, you see one line for each step. For tables, you see each table and its fields. For fields, you see the name, the type and the options of each field. For layout objects, you see the number of objects of each type and the field names.

## Show XML

To see the full XML, turn on the **Show XML** switch at the top right, or select **View** > **Show XML** (Cmd+Option+X). The XML has indents and colors.

![The same script with Show XML turned on, in an earlier version of the app. The right side shows the fmxmlsnippet XML of the script steps, indented, with the tags, attribute names and values in different colors.](images/02-xml-script-light.png)

The XML view is for display only. You cannot change the XML in the app. **Copy Entry** and **Save As…** always use the XML as it was captured.

When an entry is selected, Cmd+C copies the entry, also when you select text in the XML view. To copy only the selected text, use **Edit** > **Copy**.

## Save the XML to a file

To save the XML of an entry to a file, select **File** > **Save As…** (Cmd+Shift+S).
