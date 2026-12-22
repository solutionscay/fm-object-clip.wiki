fm-object-clip is a clipboard history for FileMaker Pro objects on macOS.

When you copy scripts, script steps, tables, fields or layout objects in FileMaker Pro, the app keeps a copy. You can give the copies names, sort them into folders, and drag them into the order that you want. Later, you select a copy in the app, the app puts it on the clipboard again, and you paste it in FileMaker Pro with Cmd+V.

Use it to keep the script steps, fields and layout objects that you use again in many solutions, or to move objects from one file to another without losing them when you copy something else.

![The fm-object-clip window. On the left, the Pinned section shows three pinned clips. Below it, the open folders Invoicing and Customers list the captured objects, each with a colored type icon, a number and a date. A small mark shows which clips have a note. On the right, the selected script steps, Invoice - Find Overdue, show in the detail pane. The bar at the top shows the type, FileMaker file, folder and captured time. The note of the clip shows below the bar, above the steps.](https://github.com/solutionscay/fm-object-clip/wiki/images/01-main-window-light.png)

fm-object-clip keeps only FileMaker objects. It never keeps plain text, and no setting changes this.

## Start here

- [Install](https://github.com/solutionscay/fm-object-clip/wiki/Install): download or build the app, open it the first time, and update it.
- [Usage Guide](https://github.com/solutionscay/fm-object-clip/wiki/Usage-Guide): copy, paste again, rename and delete entries.
- [Folders](https://github.com/solutionscay/fm-object-clip/wiki/Folders): keep the entries of a project together, change their order, and use the clip numbers.
- [Archive](https://github.com/solutionscay/fm-object-clip/wiki/Archive): take finished folders and entries out of the list, and keep them.

## More

- [Find and Show XML](https://github.com/solutionscay/fm-object-clip/wiki/Find-and-Show-XML)
- [Settings](https://github.com/solutionscay/fm-object-clip/wiki/Settings) and [Backup and Restore](https://github.com/solutionscay/fm-object-clip/wiki/Backup-and-Restore)
- [Menus and Shortcuts](https://github.com/solutionscay/fm-object-clip/wiki/Menus-and-Shortcuts)
- [FAQ and Troubleshooting](https://github.com/solutionscay/fm-object-clip/wiki/FAQ-and-Troubleshooting), with the limits of the app

## For scripts, agents and tool authors

- [fmclip command-line tool](https://github.com/solutionscay/fm-object-clip/wiki/Command-Line-Tool): read and change the history from a terminal, a script or an agent.
- [History Files](https://github.com/solutionscay/fm-object-clip/wiki/History-Files): the file format of the history and of a backup.
- [Clipboard Format](https://github.com/solutionscay/fm-object-clip/wiki/Clipboard-Format): how a tool puts FileMaker objects on the clipboard, with a name, a folder and a sort order.

To build or change the code, see [DEVELOPMENT.md](https://github.com/solutionscay/fm-object-clip/blob/main/docs/DEVELOPMENT.md) in the repository.
