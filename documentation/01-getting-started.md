# Install and first steps

Clipsight needs macOS 13 or later and runs on Apple silicon and Intel Macs. AI needs Apple silicon and macOS 13.3 or later.

## Install

1. Download the `.dmg` file from [Releases](https://github.com/doubando/clipsight/releases/latest).
2. Open it and drag Clipsight to **Applications**.
3. Open Clipsight and click **Open** when macOS asks. The app is signed and notarized by Apple.
4. Copy something, then press **⌥⌘C** to see it in your history.

## The introduction

The first time you open Clipsight, a card asks you to press **⌥⌘C**. Press the keys to open your history, or click **Open Clipsight**.

![The welcome card](images/clipsight-copy-0001.png)
*Image 0001: The welcome card*

The introduction then highlights one part of the panel at a time: search, the list, pasting, the tabs, actions, the paste permission if it is still off, and this documentation. At the tabs, press **⇥** to move through them yourself.

- Press ↩ or click **Done** to go on.
- Press **esc**, **✕** or **Skip Introduction** to end it.
- If your history is empty, the list shows example clips. They are never saved.

![The introduction explains the tabs](images/clipsight-copy-0051.png)
*Image 0051: The introduction explains the tabs*

To see it again, go to **Settings > General > Show Introduction Again**.

## Let Clipsight paste for you

Clipsight needs one macOS permission to paste into other apps. Turn Clipsight on in **System Settings > Privacy & Security**. The name of the list depends on your macOS version:

| macOS | List |
|---|---|
| 27.3 or later | System & App Protection Override. Turn on "Control Your Entire Mac and All Apps". |
| 27.0 to 27.2 | Device Control and Data Access |
| Before 27 | Accessibility |

![The paste permission in System Settings](images/clipsight-copy-0002.png)
*Image 0002: The paste permission in System Settings*

Without this permission, choosing an item only copies it. Then press ⌘V yourself.

If pasting stops after an update, remove Clipsight from that list with the minus button and add it again.

## The menu bar

Clipsight lives in the menu bar and has no Dock icon. Its menu has:

![The Clipsight menu in the menu bar](images/clipsight-copy-0003.png)
*Image 0003: The Clipsight menu in the menu bar*

| Menu item | What it does |
|---|---|
| Show History | Opens the history, like ⌥⌘C |
| Import Shell History | Adds commands from `~/.bash_history`, `~/.zsh_history` or a file you choose |
| Import Document… | Adds the text of a document to your history |
| Import Bookmarks from Browsers… | See [Bookmarks](06-bookmarks.md#import-from-browsers) |
| Import Bookmarks from CSV… | See [Bookmarks](06-bookmarks.md#import-from-a-csv-file) |
| Settings… | Opens [Settings](11-settings.md) |
| Documentation | Opens this guide in your browser |
| Report a Problem… | Opens the Support tab |
| Check for Updates… | Looks for a new version now |
| Upgrade to Pro… | Shows the Pro tab. During the trial it shows the days left. Hidden once you have a license. |
| Quit Clipsight | Stops the app. Nothing is saved while it is not running. |

A line above Quit shows how many items you have.

Next: [The history panel](02-history-panel.md)
