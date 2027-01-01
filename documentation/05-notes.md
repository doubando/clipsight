# Notes and variables (Pro)

Notes are for text you use again and again: replies, commands, checklists. They never expire, and Clear History keeps them unless you tick "Also delete notes".

![The Notes tab](images/clipsight-copy-0019.png)
*Image 0019: The Notes tab*

- **⌘N** makes a new note.
- **⌘U** turns the selected item into a note.
- **⌘E** edits a note and **⌘↩** saves it.
- ↩ pastes it. Apps with formatting get the formatted note. Plain text apps get Markdown.

## The editor

![The note editor](images/clipsight-copy-0020.png)
*Image 0020: The note editor*

Use the buttons, the keys, or type the signs at the start of a line.

| Add | Key | Or type |
|---|---|---|
| Heading 1, 2, 3 | ⌥⌘1, ⌥⌘2, ⌥⌘3 | `#`, `##`, `###` and a space |
| Normal text | ⌥⌘0 | |
| Bullet list | ⇧⌘8 | `-` and a space |
| Numbered list | ⇧⌘7 | `1.` and a space |
| Checkbox | ⇧⌘L | `[]` and a space |
| Quote | | `>` and a space |
| Code block with a copy button | | ` ``` ` and ↩ |
| Separator line, ten styles | | `---` and ↩ |
| Link | ⌘K | |
| Attach pictures or files | ⇧⌘A | Or paste or drop them |
| Copy button after a word | ⇧⌘C | |
| Hide words as dots | ⇧⌘H | |

More in the editor:

- **Lists:** ⇥ moves a line in.
- **Tables:** ⇥ goes to the next cell and adds a row after the last one. You can paste tables from Excel, Numbers or a web page.
- **Attachments:** up to 50 MB each, no folders. The download button saves one to Downloads.
- **Hidden words** show as dots, with buttons to show and copy them. This is only on screen. They are **not encrypted**. What you copy with that button stays out of your history.
- **Format painter** copies formatting from one place to another.
- **ASCII art** turns words into big letters.
- **Organize Note** adds headings, code blocks, copy buttons and labels to a rough note. Your words stay the same, and one ⌘Z undoes it all.

## Insert a clip with @@

Type **@@** in a note, then search for a clip or another note to put it there.

![Inserting a clip with @@](images/clipsight-copy-0023.png)
*Image 0023: Inserting a clip with @@*

The AI button in the editor asks a question and puts the answer in the note.

## Read a note

In the large preview you can tick checkboxes, copy code and download attachments without opening the editor.

![A note in the large preview](images/clipsight-copy-0021.png)
*Image 0021: A note in the large preview*

## Actions for notes

Press **⌘.** on a note for its actions. **Copy as Markdown** and **Copy Attachment** are only here. **Save to File** saves a `.md` file. **Remove from Notes** makes it a normal item again.

![The menu of a note](images/clipsight-copy-0024.png)
*Image 0024: The menu of a note*

## Variables

A variable is a word in `{ }` that Clipsight fills in when you paste or copy the note. Type **{** to see the list. The preview shows the filled-in values highlighted.

![A note with its variables filled in](images/clipsight-copy-0022.png)
*Image 0022: A note with its variables filled in*

| Variable | Becomes |
|---|---|
| `{date}` `{time}` `{datetime}` | Now |
| `{date offset=+1d}` | Tomorrow. Also `-1d`, `+2w`, `+1M`, `+1y`. |
| `{date format="yyyy-MM-dd"}` | The date in your own pattern |
| `{day}` `{week}` `{month}` `{year}` | Weekday, week number, month, year |
| `{clipboard}` | What you copied last |
| `{mac}` `{user}` | The name of your Mac, and your name |
| `{uuid}` | A new random ID |

`{{name}}` with two brackets works too.

Make your own, such as `{signature}`, in **Settings > Variables**. There you also choose how dates look: Short, Medium, Long or ISO.

![Settings, Variables](images/clipsight-copy-0025.png)
*Image 0025: Settings, Variables*

Next: [Bookmarks](06-bookmarks.md)
