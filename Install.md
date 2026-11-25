## Requirements

- macOS 13 or later. On macOS 26 and later, the window uses Liquid Glass.
- FileMaker Pro for macOS, to copy and paste the objects.
- To build the app: Xcode 15 or later, or the Xcode Command Line Tools.

## Build and install the app

There is no download yet. You build the app from the source code.

1. Install Xcode or the Xcode Command Line Tools (`xcode-select --install`).
2. Get the source code and build the app:

   ```bash
   git clone https://github.com/solutionscay/fm-object-clip.git
   cd fm-object-clip
   scripts/make-app.sh
   ```

3. Copy `build/FMObjectClip.app` to your `Applications` folder.
4. Open the app. The app has no Developer ID signature, so macOS can refuse to open it the first time. If this occurs, right-click the app and select **Open**. See [FAQ and Troubleshooting](FAQ-and-Troubleshooting#macos-does-not-open-the-app).

The script puts the app in `build/FMObjectClip.app`. Git ignores `build/`.

## The command-line tool

The script also makes the command-line tool. It is in `build/bin/fm-object-clip-cli`, and also inside the app at `FMObjectClip.app/Contents/MacOS/fm-object-clip-cli`. See [Command-Line Tool](Command-Line-Tool).

## Update

To get a newer version, get the new source code and run the script again. Then copy `build/FMObjectClip.app` to your `Applications` folder again.

```bash
cd fm-object-clip
git pull
scripts/make-app.sh
```

Your history is not in the app, so an update does not change it. See [History Files](History-Files).
