<p align="center"><img src="assets/icon-256.png" width="128" alt="Clipsight icon"></p>

<h1 align="center">Clipsight</h1>

<p align="center">Clipboard history for the Mac menu bar. Everything you copy, kept and found again in a second.</p>

<p align="center">
  <a href="https://github.com/doubando/clipsight/releases/latest"><b>Try Pro free for 10 days</b></a> ·
  <a href="https://doubando.gumroad.com/l/clipsight"><b>Buy Pro ($19, one time)</b></a>
</p>

![Search your clipboard history](assets/search.png)

Press **⌥⌘C**, type a word, press **Return** to paste. Clipsight saves text, images and files you copy in Finder, and finds them again by any word in them.

## Features

- **Search that keeps up.** Type several words and every item with any of them shows up, best matches first, with a count of each hit. Match case, whole word and regex when you need them.

  <img src="assets/feature-search.jpg" width="640" alt="Find anything you copied">

- **Files and their contents.** Files copied in Finder are kept with their location. Pro also searches inside Word, Excel, PowerPoint, PDF and text files.

  <img src="assets/feature-files.jpg" width="640" alt="Search inside your files">

- **Large preview** with find in item and text size controls.

  <img src="assets/feature-preview.jpg" width="640" alt="Read it, edit it, tag it">

- **Open** any item with ⌘O: files in their app, links in the browser. **Open With**, **Share** and **Print** are Pro.
- **Type filters.** Type `:pdf invoice` to search only PDFs. Also `:image`, `:word`, `:excel`, `:file`, `:link`, `:email` and `:text`. ⌘: clears the search.
- **Most copied first** with ⌥0 or `:most`, for clips and notes.
- **Sync between your Macs** (Pro) through your own private iCloud, with the Mac name on each item. From 1.7.5 it works in the background, without iCloud Drive. Every Mac needs 1.7.5 or later, because it doesn't sync with older versions. Type `:pc`, `:computer` or `:device` and choose a Mac to see only what you copied there. Bookmarks sync too, from 1.7.1.

  <img src="assets/feature-sync.jpg" width="640" alt="Sync between your Macs">

- **Password apps stay out.** What you copy in 1Password, Apple Passwords, Keychain Access and other password apps is not saved (from 1.7.6, Free and Pro). Add your own apps in Settings. It goes by the app you copy in, so copies from a browser extension, an iPhone or another Mac are not blocked.
- **Introduction** (1.7.6): press ⌥⌘C and Clipsight shows you around, one part at a time. Skip it whenever you like.
- **Undo** with ⌘Z: bring back a deleted item, or undo a pin, tag, rename, combine or edit. ⇧⌘Z redoes it.
- **Pins** for the snippets you paste every day.
- **Colour tags.** Name them, tag by hand or tag everything from one app automatically, then filter with ⌥1 to ⌥7.
- **Select and combine.** Tick a few items and paste them together, or merge them into one new item. With Pro, text and pictures go together into one clip or note.

  <img src="assets/feature-combine.jpg" width="640" alt="Select and combine">

- **Clean up text.** Remove formatting, hyperlinks or every URL before you paste.
- **Hidden tab** (Pro) behind a 4-digit PIN for tokens, keys and private notes.
- **Quick notes** (Pro): named notes for text you reuse, with headings, bullets, checkboxes, tables, code blocks, quotes, links, pictures and files (with a button to save them to Downloads, from 1.7.5). One-click copy buttons for user names and passwords, passwords hidden as dots, Organize Note to tidy a note in one click, ASCII art headings and @@ to insert another clip (also when you edit a clip, from 1.7.6). They keep their formatting in apps that support it and paste as Markdown in plain text apps. Variables like `{date}`, `{clipboard}` or your own `{signature}` (Settings > Variables) fill in when you paste.

  <img src="assets/feature-notes.jpg" width="640" alt="Quick notes">

- **Bookmarks** (Pro): a tab for links, in folders inside folders with 40 icons, shown as cards with the page's picture or as a list.

  <img src="docs/bookmarks-folders.gif" width="640" alt="Folders inside folders">

  - **Save the page you're on** with ⌥⌘B in your browser: folder, name, description and tags, without leaving the page. ⌘D saves a copied link.

    <img src="docs/bookmarks-save.gif" width="640" alt="Save the page you're on">

  - **Import** from Safari, Chrome, Edge, Brave, Vivaldi, Opera, Arc, Chromium and Firefox, or from a CSV file (Raindrop, Pocket, Pinboard).
  - **Search** finds bookmarks under your clips. From 1.7.6, the 3 best matches show above the clips. Type `:bookmarks` to see them all. Ask AI reads them too.
  - **Syncs between your Macs** through your own private iCloud: links, folders, descriptions and tags. Needs 1.7.5 on each Mac.
  - **Open Link In** opens a bookmark or a copied link in any browser on your Mac.

- **Text formatting** (Pro): bold, colour and fonts.

  <img src="assets/feature-text.jpg" width="640" alt="Format your text">

- **AI on your Mac** (Pro, Apple silicon): ask questions about your clips and notes (⌥A), including tables and the text in a note's pictures, or press ⌘I to summarize, explain, translate, fix grammar, rewrite, or make a checklist or a table. It also works on the text in pictures. It works without sending your clips anywhere.
- **Annotate images** (Pro): pen, highlighter, arrows, shapes, text, steps, pixelate and crop.

  <img src="assets/feature-annotate.jpg" width="640" alt="Annotate screenshots">

- **Search text in images** (Pro), read on your Mac.
- **Rename** any item. Images show their size.
- **Import** your zsh or bash history, or a document split into lines.

## Free and Pro

| | Free | Pro |
|---|---|---|
| History | 30 days | Unlimited |
| Search, filters, tags, pins, Most copied | ✓ | ✓ |
| Plain text editing, rename, combine, save to file | ✓ | ✓ |
| Open items, typed filters like `:pdf`, undo and redo | ✓ | ✓ |
| Updates | ✓ | ✓ |
| Leave out copies from password apps | ✓ | ✓ |
| Search text and annotate images | | ✓ |
| Search inside files | | ✓ |
| Open With, share and print | | ✓ |
| Text formatting | | ✓ |
| iCloud sync between your Macs, bookmarks included, filter by Mac | | ✓ |
| Backup, restore and automatic backups | | ✓ |
| Quick notes with formatting, checklists, files and variables (`{date}`, `{signature}`) | | ✓ |
| Hidden clips and notes | | ✓ |
| Bookmarks, saving the browser's page, browser and CSV import | | ✓ |
| AI on your Mac: ask your clips, translate, fix and rewrite text (Apple silicon) | | ✓ |
| Pro themes | | ✓ |
| Custom shortcuts | | ✓ |
| New features | Bug fixes | ✓ |

**10 days of Pro, free:** from 1.7.4, every Pro feature is on for the first 10 days on each Mac, with no key or card. Then Clipsight goes on as the free app until you enter a Pro key.

Free has no time limit. Older items are not deleted on Free: they stay saved for a year and come back when you enter a Pro key.

**Pro is $19 for 2 Macs or $29 for 4 Macs, one time, no subscription.** [Buy it on Gumroad](https://doubando.gumroad.com/l/clipsight).


## Install

1. Download **Clipsight-x.y.z.dmg** from [Releases](https://github.com/doubando/clipsight/releases/latest) and drag Clipsight into Applications.
2. Open Clipsight. The first time, macOS asks if you want to open an app downloaded from the internet. Click **Open**. Clipsight is signed and notarized by Apple (from 1.7.3).
3. To paste straight into other apps, allow Clipsight in **System Settings > Privacy & Security > System & App Protection Override** (called Device Control and Data Access in macOS 27.0 to 27.2, and Accessibility before macOS 27). Updating from 1.7.2 or older? Remove Clipsight from that list and add it again, once.
4. Press **⌥⌘C**.

To activate Pro, open **Clipsight > Settings > Pro**, paste the key from your Gumroad receipt and click **Activate**.

Clipsight checks this page for new versions (Settings > Updates).

## Requirements

macOS 13 Ventura or later, Apple silicon or Intel.

## Privacy

No account, no tracking, no server. Your history is saved on your Mac in `~/Library/Application Support/Clipsight`. Copies that password managers mark as concealed are never saved, and from 1.7.6 neither is what you copy in password apps (browser extensions, iPhone and other Macs are not covered). Clipsight goes online only to check your license key, for new versions, and to download the AI model. The AI itself runs on your Mac. iCloud sync (Pro), when on, keeps an encrypted copy in your own private iCloud.

## Documentation

The [Clipsight documentation](documentation/README.md) explains every feature, with pictures.

## Help

Found a bug or have an idea? [Open an issue](https://github.com/doubando/clipsight/issues). With Pro, use **Email Report…** in Settings > Support (from 1.7.2), or reply to your Gumroad receipt email. Settings > Support also saves a diagnostics report you can attach. It has no clips, notes, passwords or license keys, but anything you attach to an issue is public.

This repository holds releases and the website. The source code is not public.
