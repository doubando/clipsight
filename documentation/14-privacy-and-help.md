# Privacy, permissions and help

## What is saved

- **Text** up to 5 MB and **pictures** up to 50 MB.
- **Files and folders** copied in Finder: only where they are, not a copy. With sync on, files up to your chosen size are also copied to your iCloud.
- **Not saved:** copies that a password manager marks as secret, and [copies made in password apps](#password-apps).

Everything is in `~/Library/Application Support/Clipsight` on your Mac, and it is **not encrypted**. If you copy a password from an app that is not on your password list and doesn't mark it as secret, it is saved like other text. Delete it with ⌘⌫.

## Password apps

What you copy in 1Password, Apple Passwords, Keychain Access, Bitwarden, Dashlane, Enpass, KeePassXC, Keeper, LastPass, MacPass, NordPass, Proton Pass, RoboForm or Strongbox is not saved. This works in Free and Pro.

![Settings, Password apps](images/clipsight-copy-0052.png)
*Image 0052: Settings, Password apps*

In **Settings > General > Password apps** you can turn the option off, switch a single app off, remove it, or click **Add App…** to add any other app. Clips you already have are not removed.

Clipsight goes by the app you copy in. So these copies are **not** blocked:

- From a password manager's **browser extension**, which counts as the browser
- From your **iPhone** or **another Mac**

## When Clipsight uses the internet

- To check for updates and your license
- To get pictures for your bookmarks, if that is on
- To download an AI model, if you choose one
- To sync with your own iCloud, if you turn it on

## Permissions

| Permission | Why | Needed? |
|---|---|---|
| [Paste permission](01-getting-started.md#let-clipsight-paste-for-you) | To paste into other apps | Only for automatic pasting |
| Full Disk Access | To preview and search files without macOS asking each time, and to read Safari's bookmarks | Optional |
| Automation, for each browser | To read the address of the page with ⌥⌘B | Only for that shortcut |

## Fix common problems

| Problem | Try this |
|---|---|
| Items are copied but not pasted | Check the paste permission. After an update, remove Clipsight from the list with minus and add it again. |
| ⌥⌘C does nothing | Check that Clipsight is running. Another app may use the same keys: change them in Settings > Shortcuts (Pro). |
| A picture is not found by its text | Check Settings > Data > Read text in images (Pro). |
| AI is missing | It needs Apple silicon, macOS 13.3 and Pro. Check Settings > AI. |
| Other Macs show nothing new | Check that they have 1.7.5 or later and the same Apple Account, then click Sync Now. |
| Old items are locked | Free shows the last 30 days. See [Free and Pro](13-free-and-pro.md). |

## Report a problem

1. Open **Settings > Support** and write what went wrong.
2. Click **Collect Diagnostics** and read the report.
3. Save it. With Pro, click **Email Report…**. On Free, click **Open GitHub** and attach it to an [issue](https://github.com/doubando/clipsight/issues). Anyone can read it there.

![Settings, Support](images/clipsight-copy-0049.png)
*Image 0049: Settings, Support*

The report has the app and macOS version, Mac model, settings, permissions, counts, error codes and crash details. It never has your clips, notes, file names, passwords, license key or name. Clipsight never sends it by itself.

[Back to the start](README.md)
