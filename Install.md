## Requirements

- macOS 13 or later. On macOS 26 and later, the window uses Liquid Glass.
- FileMaker Pro for macOS, to copy and paste the objects.
- To build the app from the source code: Xcode 15 or later, or the Xcode Command Line Tools.

## Download the app

1. Go to the [latest release](https://github.com/solutionscay/fm-object-clip/releases/latest) and download `FMObjectClip-<version>.zip`. The app has a Developer ID signature, and Apple notarized it.
2. Unzip the file.
3. Drag `FMObjectClip.app` to your `Applications` folder.
4. Open the app.

## Build the app from the source code

1. Install Xcode or the Xcode Command Line Tools (`xcode-select --install`).
2. Get the source code and build the app:

   ```bash
   git clone https://github.com/solutionscay/fm-object-clip.git
   cd fm-object-clip
   scripts/make-app.sh
   ```

3. Copy `build/FMObjectClip.app` to your `Applications` folder.
4. Open the app. This app has no Developer ID signature, so macOS can refuse to open it the first time. If this occurs, right-click the app and select **Open**. See [FAQ and Troubleshooting](FAQ-and-Troubleshooting#macos-does-not-open-the-app).

The script puts the app in `build/FMObjectClip.app`. Git ignores `build/`.

## The command-line tool

The command-line tool is inside the app at `FMObjectClip.app/Contents/MacOS/fm-object-clip-cli`. The build script also puts it in `build/bin/fm-object-clip-cli`. See [Command-Line Tool](Command-Line-Tool).

## Update

The app checks for a new version at launch and one time each day. When a new version is ready:

1. Click **Install Update**. If the window of the update is not open, click the **Update** button in the toolbar first.
2. Click **Install and Relaunch**. The app installs the new version and opens again.

To check at once, select **fm-object-clip** > **Check for Updates…**, or click **Check for Updates…** in **Settings** > **General**. To stop the automatic check, see [Settings](Settings#general).

Versions before v1.1.2 cannot update themselves. To go from such a version to a newer one, download the app again (see [Download the app](#download-the-app)) and replace the old copy.

If you build the app from the source code, you can also get the new source code and run the script again. Then copy `build/FMObjectClip.app` to your `Applications` folder again.

```bash
cd fm-object-clip
git pull
scripts/make-app.sh
```

Your history is not in the app, so an update does not change it. See [History Files](History-Files).
