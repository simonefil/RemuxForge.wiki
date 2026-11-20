# Advanced rename

**Advanced rename** (`F11`, toolbar **Rename**) renames the scanned files on disk with a stack of rename methods, previewing every new name before anything is renamed. It works on the file list of the [Metadata workspace](Metadata-Workspace): set **Input:**, run **Scan input** (`F5`), then press `F11`. With an empty list, `F11` opens the input picker.

![Advanced rename](images/bulk-rename.png)

## Workflow

1. Choose a method in **Method:** and fill in its parameters. The preview already shows the method applied after the ones in the stack.
2. Press **Add** to append it to the stack under **Methods ({0}):**. **Add** is available once the method has something to do, for example a **Search:** text for Replace; after it, the parameters return to their defaults.
3. Repeat for further methods. Each method works on the name produced by the previous one.
4. Read the preview: **Original name** and **New name** for every file, and the status line.
5. Press **Rename**.

When the rename completes, the dialog closes and the workspace scans the input again, so the list shows the new names. **Cancel** closes the dialog without renaming.

## Method stack

Each entry of the stack shows a summary of the method, such as `Replace: . ->  ` or `Add: "Bleach - " at 0`, and the buttons **Move up**, **Move down**, **Duplicate** and **Remove**. The order matters: each method transforms the result of the one above it.

**Rename** applies the methods in the stack and is enabled when the stack has at least one method, at least one name changes, and the preview has no conflicts or errors.

## Methods

### Replace

Replaces text in the full file name, extension included.

| Parameter | Use |
|---|---|
| **Search:** | Text or regular expression to find. |
| **Replace:** | Replacement text. Empty deletes the match. With **Use regular expression**, `$1`, `$2` insert the captured groups. |
| **Match case** | Matches upper and lower case exactly. Off by default. |
| **Use regular expression** | Reads **Search:** as a regular expression. An invalid one shows "Invalid regular expression: {0}" above the parameters. |

### Add

Inserts text into the name, with the extension kept as it is.

| Parameter | Use |
|---|---|
| **Text:** | Text to insert. |
| **Position:** | Character index, from 0. A position past the end appends. |
| **Count from end** | Counts the position from the end of the name. |

### Remove

Deletes part of the name, with the extension kept as it is. **Mode:** chooses **By position** or **By text**.

| Parameter | Use |
|---|---|
| **Position:** | By position: first character to delete, from 0. |
| **Count:** | By position: number of characters to delete. |
| **Count from end** | By position: counts **Position:** from the end of the name. |
| **Text:** | By text: text or regular expression to delete everywhere in the name. |
| **Match case** | By text: matches case exactly. |
| **Use regular expression** | By text: reads **Text:** as a regular expression. |

### Change case

Changes capitalization.

| Parameter | Options |
|---|---|
| **Mode:** | **lowercase**, **UPPERCASE**, **Title Case** |
| **Apply to:** | **Name only**, **Extension only**, **Name and extension** |

**Title Case** lowercases the text and then capitalizes the first letter of each word. Letters after a digit stay lowercase, so `BLEACH.S12E08` becomes `Bleach.S12e08`.

### New name

Builds the name from **Template:**. The default template `<Name>.<Ext>` reproduces the current name.

| Tag | Value |
|---|---|
| `<Name>` | Current name without extension. |
| `<Ext>` | Extension without the dot. |
| `<Folder>` | Name of the folder containing the file. |
| `<Inc:start:step:pad>` | Counter: starts at `start`, adds `step` per file, pads with zeros to `pad` digits. Defaults: 1, 1, 1. |
| `<Date:format>` | Last modified date of the file, in a .NET date format such as `yyyy-MM-dd`. |
| `<Rand:min:max>` | Random number between `min` and `max`, inclusive. Defaults: 0 and 100. |

| Template | Gives |
|---|---|
| `<Inc:1:1:2>` | `01`, `02`, `03` ... |
| `<Inc:214:1:3>` | `214`, `215`, `216` ... |
| `<Inc:1:2:2>` | `01`, `03`, `05` ... |

The counter follows the order of the scanned file list, as shown in the preview.

### Trim characters

Removes characters from the ends.

| Parameter | Use |
|---|---|
| **Characters:** | Set of characters to remove, a single space by default. ` -_.` removes any mix of spaces, hyphens, underscores and dots. |
| **Location:** | **Start**, **End** or **Start and end**. |
| **Apply to:** | **Name only**, **Extension only** or **Name and extension**. |

### TVDB / TMDB

Names the files after the episodes of a series or after a movie, from TheTVDB or TMDB. The API keys go in [Settings](Settings#tvdb-and-tmdb).

![TVDB / TMDB method](images/bulk-rename-tvdb.png)

| Parameter | Use |
|---|---|
| **Template:** | The new name, with the placeholders of the match and the tags of New name. |
| **Title:** | The matched series or movie, or **Not matched**. |
| **Match…** | Opens the [Match with TVDB / TMDB](Metadata-TVDB-TMDB) dialog on the files of the rename. |

**Match…** goes through the steps **Files**, **Search** and, for a series, **Episodes** and **Matching**, described in [Match with TVDB / TMDB](Metadata-TVDB-TMDB); it has no preview and ends with **Use the match**. For a movie, clicking the result ends the match. Only the matched files are renamed; the others keep their name.

The template starts as `<Series> - S<Season:2>E<Episode:2> - <Title>.<Ext>`, or `<Title> (<Year>).<Ext>` after matching a movie. A template you have edited stays as it is when you match again.

| Tag | Value |
|---|---|
| `<Series>`, `<Season>`, `<Episode>`, `<Absolute>`, `<Title>`, `<Year>` | Data of the match, as in the [placeholder table](Metadata-TVDB-TMDB#placeholders). `<Season:2>`, `<Episode:2>`, `<Absolute:3>` pad the number with zeros. |
| `<Name>`, `<Ext>`, `<Folder>`, `<Inc:...>`, `<Date:...>`, `<Rand:...>` | As in [New name](#new-name). |

The values of the match are cleaned for a file name: `/` and `\` become `-`, `:` becomes ` -`, the characters `? * " < > |` and those the file system does not accept are removed, and repeated spaces become one. A file of two episodes, for example, becomes `Frieren - Beyond Journey's End - S01E04-05 - The Land Where Souls Rest - Phantoms of the Dead.mkv`.

## Preview and status line

Every scanned file appears with its **Original name** and **New name**. Changed rows are highlighted, and rows with a conflict or an error are marked; hovering a new name shows it in full and, below, its error.

The status line reads `{0} files, {1} changed`, followed by the number of conflicts and errors when there are any:

| Part | Meaning |
|---|---|
| files | Files in the list. |
| changed | Files whose name changes. |
| conflicts | Two or more files of the same folder would get the same name. |
| errors | The new name is empty, contains characters the file system does not accept, or matches a file already on disk. |

A conflict usually means the stack removed what told the files apart, such as the episode number. Add `<Inc:...>` or `<Name>` to the template, or narrow the method.

## How renaming runs

Renaming runs in two passes: every file is first moved to a temporary name, then to its final name. Files can therefore swap names within the same batch, for example renumbering `E01` to `E02` while `E02` becomes `E03`. When a file cannot be moved to its temporary name, the files already moved go back to their original names. Only the file names change; the content of the files stays as it is.

## Examples

### Remove release tags

`[SubGroup] Bleach - 366 [1080p][x265].mkv` becomes `Bleach - 366.mkv`.

| # | Method | Settings |
|---|---|---|
| 1 | Remove | Mode **By text**, Text `\[[^\]]*\]`, **Use regular expression** on |
| 2 | Trim characters | Characters ` -_`, Location **Start and end**, Apply to **Name only** |

The first method deletes every bracketed group; the second removes the separators left at the ends.

### Dots to spaces

`Bleach.S12E08.1080p.BluRay.mkv` becomes `Bleach S12E08 1080p BluRay.mkv`.

| # | Method | Settings |
|---|---|---|
| 1 | Replace | Search `\.(?=.*\.)`, Replace ` ` (a space), **Use regular expression** on |

Replace works on the full name, so the pattern matches only dots followed by another dot, and the dot before the extension stays.

### Continue a season's numbering

Four files that should become episodes 214 to 217.

| # | Method | Settings |
|---|---|---|
| 1 | New name | Template `Bleach.S12E<Inc:214:1:3>.<Ext>` |

Check in the preview that the list order matches the episode order.

### Uniform capitalization

`BLEACH.S12E08.MKV` becomes `Bleach.S12e08.mkv`.

| # | Method | Settings |
|---|---|---|
| 1 | Change case | Mode **Title Case**, Apply to **Name only** |
| 2 | Change case | Mode **lowercase**, Apply to **Extension only** |

### Series prefix

`366.mkv` becomes `Bleach - 366.mkv`.

| # | Method | Settings |
|---|---|---|
| 1 | Add | Text `Bleach - `, Position `0` |

### Trailing text

`Bleach - 366 - WEBRip.mkv` becomes `Bleach - 366.mkv`.

| # | Method | Settings |
|---|---|---|
| 1 | Remove | Mode **By text**, Text ` - WEBRip` |

To delete a fixed number of characters at the end, use **By position** with **Count from end** on.

### Zero-padding for Remux matching

Remux mode pairs files by the episode numbers in their names, compared as text, so `S12E8` and `S12E08` are different episodes. Pad the single-digit episodes on one side:

| # | Method | Settings |
|---|---|---|
| 1 | Replace | Search `E(\d)(?!\d)`, Replace `E0$1`, **Use regular expression** on |

An `E` followed by a single digit becomes `E0` plus that digit. See [Remux wizard](Remux-Wizard#how-matching-works).

## Next

- [Metadata workspace](Metadata-Workspace): scanning the files to rename
- [Match with TVDB / TMDB](Metadata-TVDB-TMDB): the match behind the TVDB / TMDB method
- [Metadata presets](Metadata-Presets): editing titles, languages and tags inside the files
- [Remux wizard](Remux-Wizard#how-matching-works): how Remux pairs files by name
