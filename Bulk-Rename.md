# Rename

The **Rename** card renames video files on disk with a stack of rename methods: it shows the new name of every file before anything is renamed, then reports the outcome file by file. Names can come from TheTVDB or TMDB, include technical data read with MediaInfo, and a `/` in the name sorts the files into folders, for example one per season.

![Rename](images/bulk-rename.png)

## Workflow

1. Open **Rename** from the home screen.
2. Press **Add files** (`F5`) and pick the videos: MKV, MP4, M4V, AVI, M2TS, MTS or TS. The picker selects several files at once: see [Choosing several files](Interface-Overview#choosing-several-files).
3. Choose a method in **Method:** and fill in its parameters. The preview already shows the method applied after the ones in the stack.
4. Press **Add** to append it to the stack under **Methods ({0}):**. **Add** is available once the method has something to do, for example a **Search:** text for Replace; after it, the parameters return to their defaults.
5. Repeat for further methods. Each method works on the name produced by the previous one.
6. Read the preview: **Original name** and **New name** for every file, and the status line under them.
7. Press **Rename** (`F10`).

**Rename** applies the methods in the stack only: a method still being set up shows in the preview, but is not applied until you press **Add**.

## Commands

| Command | Key | What it does |
|---|---|---|
| **Add files** | `F5` | Opens the picker and adds the chosen videos to the list. |
| **Rename** | `F10` | Renames the files with the methods in the stack. |
| **Clear list** | `Ctrl+L` | Empties the list. Files on disk stay untouched. |
| **Stop** | `F12` | Stops the reading of the technical data. A rename already started completes. |

**Rename** is enabled when the stack has at least one method, at least one name changes, the preview has no conflicts or errors, and the technical data the stack asks for has been read.

## Outcome

![Rename completed](images/bulk-rename-result.png)

The list stays on the renamed files: each row takes its new name, and the next methods start from it. A file that was not renamed keeps its name; once the stack no longer gives it a new name, **New name** shows the reason in its place. The log lists every file with its outcome, the reason included for the files not renamed, for example *Renamed Summerland.S01E01.WEB-DL.AAC2.0.x264-WH.mkv to /Volumes/Video/Summerland/Season 01/Summerland - S01E01 - Pilot (1) [504p AVC].mkv*, and a notification sums up the batch: *4 renamed*, or *3 renamed, 1 not renamed*.

When at least one file is renamed, the stack empties, ready for the next job.

Renaming runs in two passes: every file is first moved to a temporary name, then to its final name. Files can therefore swap names within the same batch, for example renumbering `E01` to `E02` while `E02` becomes `E03`. A file that cannot be moved stays where it was, and the others go on. Only the names change; the content of the files stays as it is.

## Method stack

Each entry of the stack shows a summary of the method, such as `Replace: . ->  ` or `Add: "Bleach - " at 0`, and the buttons **Move up**, **Move down**, **Duplicate** and **Remove**. The order matters: each method transforms the result of the one above it.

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
| `<Resolution>`, `<VideoCodec>`, `<HDR>`, `<AudioCodec>`, `<AudioChannels>`, `<AudioLangs>`, `<SubLangs>` | [Technical data](#technical-data) of the file. |

| Template | Gives |
|---|---|
| `<Inc:1:1:2>` | `01`, `02`, `03` ... |
| `<Inc:214:1:3>` | `214`, `215`, `216` ... |
| `<Inc:1:2:2>` | `01`, `03`, `05` ... |
| `<Name> [<Resolution> <VideoCodec> <AudioCodec> <AudioChannels>].<Ext>` | `Show S01E01 [1080p HEVC EAC3 5.1].mkv` |

The counter follows the order of the list, as shown in the preview. A `/` in the template creates folders: see [Folders](#folders).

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
| **Match…** | Opens the [Match with TVDB / TMDB](Metadata-TVDB-TMDB) dialog on the files of the card. |

**Match…** goes through the steps **Files**, **Search** and, for a series, **Episodes** and **Matching**, described in [Match with TVDB / TMDB](Metadata-TVDB-TMDB). In **Files**, tick the files to match. The dialog has no preview and ends with **Use the match**; for a movie, clicking the result ends the match. Only the matched files are renamed; the others keep their name.

The template starts as `<Series> - S<Season:2>E<Episode:2> - <Title>.<Ext>`, or `<Title> (<Year>).<Ext>` after matching a movie. A template you have edited stays as it is when you match again.

| Tag | Value |
|---|---|
| `<Series>`, `<Season>`, `<Episode>`, `<Absolute>`, `<Title>`, `<Year>` | Data of the match, as in the [placeholder table](Metadata-TVDB-TMDB#placeholders). `<Season:2>`, `<Episode:2>`, `<Absolute:3>` pad the number with zeros. |
| `<Name>`, `<Ext>`, `<Folder>`, `<Inc:...>`, `<Date:...>`, `<Rand:...>` | As in [New name](#new-name). |
| `<Resolution>`, `<VideoCodec>`, `<HDR>`, `<AudioCodec>`, `<AudioChannels>`, `<AudioLangs>`, `<SubLangs>` | [Technical data](#technical-data) of the file. |

The values of the match are cleaned for a file name: `/` and `\` become `-`, `:` becomes ` -`, the characters `? * " < > |` and those the file system does not accept are removed, and repeated spaces become one. A file of two episodes, for example, becomes `Frieren - Beyond Journey's End - S01E04-05 - The Land Where Souls Rest - Phantoms of the Dead.mkv`.

With the template `Season <Season:2>/<Series> - S<Season:2>E<Episode:2> - <Title> [<Resolution> <VideoCodec>].<Ext>`, the first episode of Summerland becomes `Season 01/Summerland - S01E01 - Pilot (1) [504p AVC].mkv`.

## Technical data

The tags below take their value from the file itself, read with MediaInfo (set its path in **Settings ▸ Tool paths**). They work in the templates of **New name** and **TVDB / TMDB**.

| Tag | Value | Example |
|---|---|---|
| `<Resolution>` | Height of the first video track, followed by `p`. | `1080p`, `2160p` |
| `<VideoCodec>` | Format of the first video track. | `AVC`, `HEVC`, `AV1` |
| `<HDR>` | HDR format of the first video track; empty for SDR. | `DV`, `HDR10+`, `HDR10`, `HLG` |
| `<AudioCodec>` | Format of the first audio track. | `TrueHD`, `DTS-HD MA`, `DTS`, `EAC3`, `AC3`, `AAC`, `FLAC` |
| `<AudioChannels>` | Channels of the first audio track. | `2.0`, `5.1`, `7.1` |
| `<AudioLangs>` | Languages of the audio tracks, in track order, joined by `-`. Tracks without a language are left out. | `ENG-ITA` |
| `<SubLangs>` | Languages of the subtitle tracks, as for audio. | `ENG-ITA-SPA` |

As soon as the stack, or the method being set up, uses one of these tags, RemuxForge reads the files: the progress bar shows **Reading technical data** and the log reports how many files were read. **Rename** waits until the reading ends.

A tag with no value is removed together with one space next to it, so `[1080p <HDR>]` becomes `[1080p]` on an SDR file. A file MediaInfo cannot read keeps its name, and **New name** shows the reason instead.

## Folders

A `/` in the new name creates folders inside the folder of the file. `Season <Season:2>/<Name>.<Ext>` moves each episode into `Season 01`, `Season 02` and so on, next to where it is now; `<Series>/Season <Season:2>/...` adds one level more. The folders are created during the rename; folders left empty by the move stay on disk.

A `/` coming from the value of a placeholder, such as an episode title, never creates a folder: it becomes `-`. A folder with an empty name, `.` or `..` is an error, so files never move above their own folder.

## Preview and status line

Every file appears with its **Original name** and **New name**. Changed rows are highlighted, and rows with a conflict or an error are marked; hovering a new name shows it in full and, below, its error.

The status line reads `{0} files, {1} changed`, followed by the number of conflicts and errors when there are any:

| Part | Meaning |
|---|---|
| files | Files in the list. |
| changed | Files whose name changes. |
| conflicts | Two or more files would end up at the same path, folders included. |
| errors | The new name is empty, contains characters the file system does not accept, has an invalid folder, or matches a file or folder already on disk. A file whose technical data cannot be read counts here too. |

A conflict usually means the stack removed what told the files apart, such as the episode number. Add `<Inc:...>` or `<Name>` to the template, or narrow the method.

## In a Project

The **Rename** step of a [Project](Project#6--finishing) uses the same methods, opened on **TVDB / TMDB**. There the title comes from the **Title** of the project, so the method has no **Match…** button, and the name goes to the final file of each episode.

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

### One folder per season, with the technical data

A season of `Show.S01E01.1080p.WEB-DL.mkv` files becomes `Season 01/Show - S01E01 - Pilot [1080p HEVC EAC3 5.1].mkv`.

| # | Method | Settings |
|---|---|---|
| 1 | TVDB / TMDB | **Match…** on the series, Template `Season <Season:2>/<Series> - S<Season:2>E<Episode:2> - <Title> [<Resolution> <VideoCodec> <AudioCodec> <AudioChannels>].<Ext>` |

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

- [Match with TVDB / TMDB](Metadata-TVDB-TMDB): the match behind the TVDB / TMDB method
- [Project](Project): renaming as the last step of a whole season
- [Metadata workspace](Metadata-Workspace): editing titles, languages and tags inside the files
- [Remux wizard](Remux-Wizard#how-matching-works): how Remux pairs files by name
