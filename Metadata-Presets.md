# Metadata presets

A metadata preset is an ordered list of IF/THEN rules. Each rule targets the container or one track type, tests conditions on the current state of the file, and runs operations when they hold. The preset editor builds rules from lists, shows a live preview on a real file, and saves the preset as a JSON file.

Open the editor with **Load preset...** (`F3`, toolbar **Preset**) in the [Metadata workspace](Metadata-Workspace). To have a preset written from a plain-language description, use [Create preset with AI](Metadata-AI-Preset).

![Preset editor](images/metadata-preset-editor.png)

## Where presets live

Presets are `.json` files in the `presets/metadata` folder of the RemuxForge configuration folder. Every file there appears in the **Preset:** list of both the editor and the workspace toolbar. **Import** and **Export** move presets between installations.

The editor opens on the active preset. The **Preset:** list in the workspace toolbar chooses the preset that **Analyze** uses.

## Top bar

| Control | What it does |
|---|---|
| **Preset:** | Opens a saved preset. Clearing the selection starts a new one. |
| Name | For a new preset, the file name it is saved under (placeholder `preset-file-name`). A saved preset shows its name and a **New** button. |
| **Save** | Validates and saves the preset as `<name>.json`. A new preset needs a name. |
| **Delete** | Deletes the saved preset. |
| **Import** | Loads a `.json` preset from disk as a new, unsaved preset. Give it a name and **Save** to keep it. |
| **Export** | Downloads the preset as JSON, or opens a save dialog in the desktop app. |
| **Preview on** | Scanned file used for the live preview. The first scanned file is chosen by default. |

## Rules list

The left pane, **Rules**, lists the rules in execution order. Each entry shows its number, scope and description. The buttons on each entry move it up or down, duplicate it (the copy gets the suffix ` copy`) or delete it. **Add rule** appends a rule called **New rule**.

### Rule order

Rules run from top to bottom, and each rule sees the file as the previous rules left it. Inside a rule, all conditions are evaluated first, then the operations run.

```text
Rule 1: IF audio_title Not empty    THEN Clear field audio_title
Rule 2: IF audio_format Not empty   THEN Set field audio_title = [audio_language] [audio_format]
```

Rule 2 tests `audio_format` because rule 1 has emptied every title. To read a value as it was on disk, before any rule ran, use the `original.` prefix, for example `[original.audio_title]`.

## Rule header

| Control | What it does |
|---|---|
| **Description*:** | Required. Names the rule in the simulation, so make it say what the rule does. Each rule should have its own description. |
| **Apply to:** | **Container**, **Video**, **Audio** or **Subtitles**. A track scope evaluates the rule once per track of that type; **Container** evaluates it once per file. The scope decides which fields and operations are offered. |
| **Enabled** | Off keeps the rule in the preset and skips it during analysis. Useful to see what a single rule contributes. |
| **Advanced fields** | Adds the less common fields and tags to every list. It applies to the whole preset and is saved with it. While an advanced field is in use, it stays on. |

## IF: conditions

All the conditions in the IF list must hold ("Every condition in this list must be true."). An empty list reads **Always true** and matches every file or track. Each condition has buttons to move it and delete it.

### Field condition

**Field condition** compares one field with a value: field, operator, value.

- The field list holds the fields readable in the rule scope. Track scopes also read file and container fields, such as `file_name` or `container_title`.
- The operators depend on the field type: text and language fields compare text and patterns, numbers and sizes compare values and ranges, flags offer **True** and **False**. The full table is in [Metadata reference](Metadata-Reference#condition-operators).
- Text comparisons and regular expressions ignore upper and lower case. Language comparisons match the two- and three-letter forms of a language, so `it` matches `ita`.
- **In list** and **Not in list** take several values: type a value and add it with **+**, remove it with **x**.
- **Between** and **Not between** take a minimum and a maximum, separated by **to**.
- Size and duration fields add a **Unit** list: `-` (bytes or milliseconds), `KB`, `MB`, `GB`, `KiB`, `MiB`, `GiB`, or `ms`, `s`, `min`, `h`. KB counts 1000 bytes and KiB 1024. A value typed with its own unit, such as `1.5GB`, keeps that unit.
- The value can contain tokens and expressions, for example `[original.audio_title]`.

### OR alternatives

**OR alternatives** adds a group whose inner conditions are alternatives: the group holds when at least one of them holds ("At least one inner condition must be true."). The group is one item of the IF list, so it combines with the other conditions as AND. Groups sit at the top level of the IF list and contain field conditions, track comparisons and track counts.

### Track comparison

Available in track scopes. **Track comparison** compares the current track with the other tracks of a group: **Compare** field, relation, group.

| Relation | Holds when the current track's value is |
|---|---|
| **Equals at least one** | Equal to the value of at least one other track |
| **Different from all** | Different from every other track |
| **Largest in group** / **Smallest in group** | The largest or smallest in the group |
| **Greater than all** / **Greater or equal to all** | Above (or equal to) every other track |
| **Less than all** / **Less or equal to all** | Below (or equal to) every other track |
| **Rank in group** | At the given position, where 1 is the largest |

Text and language fields offer the first two relations; numeric fields (numbers, sizes, durations) offer the others. Flags are tested with field conditions.

The group is formed by the tracks of the same type that are still in the file, current track included:

| Group | Tracks compared |
|---|---|
| **Same language** | Same language as the current track |
| **Same format** | Same format |
| **Same language and format** | Both |
| **All in scope** | Every track of the type |

A track alone in its group is both the largest and the smallest.

### Track count

Available in track scopes. **Track count** counts the tracks of a group and compares the number with an integer, for example "tracks with the same language: Greater than 1".

## THEN: operations

**Add operation** appends an operation; each operation has buttons to move it and delete it. Operations run in list order.

| Operation | Scopes | What it does |
|---|---|---|
| **Set field** | All | Writes a value into a field. A value equal to the current one leaves the field as it is. |
| **Clear field** | All | Empties a field. The list holds the fields that can be cleared, such as titles. |
| **Set exclusive flag** | Tracks | Sets a flag on the current track and clears it on the other tracks of the **Exclusive group**. |
| **Remove track** | Tracks | Removes the track from the file. The file is remuxed. |
| **Set tag** / **Clear tag** | All | Writes or removes a managed Matroska tag. |
| **Clear managed tags** | All | Removes every managed tag from the target. Needs **Confirm tag clearing**. |
| **Add/update statistics** | All | Recomputes the track statistics tags (bitrate, duration, frame count and others). |
| **Delete statistics** | All | Removes the track statistics tags. |
| **Set attachment** | Container | Adds an attachment, or replaces the attachment with the same name. |
| **Delete attachment** | Container | Removes the attachment with the given name. |

Chapters are edited one file at a time in [Manual edit](Metadata-Manual-Edit#chapters).

### Values

**Set field** and **Set tag** take a value, a template that mixes literal text, tokens and expressions:

```text
[audio_language] - [audio_format] [audio_channels_label]
{[file_name]:TrimEnd(4)}
```

- `[token]` inserts a field value. The token of every field is listed in the Field detail viewer of the [workspace](Metadata-Workspace#field-detail-and-simulation-detail) and in the token browser.
- `{...}` applies functions in sequence, for example `{[audio_title]:Trim():ToUpper()}`.
- Values are checked against the field type: flags take `1` or `0` (also `yes`, `true`, `on`); languages are normalized to their three-letter ISO 639-2 code; numeric and list fields take valid values only.

The full syntax and the function list are in [Metadata reference](Metadata-Reference#expression-syntax).

Value fields offer suggestions as you type, such as `1`/`0` for flags and language codes for languages. `Shift+F2` on a text value opens a larger editor (**IF text editor** or **THEN text editor**).

### Set exclusive flag

Matroska players expect a single track with the default flag. **Set exclusive flag** sets the chosen flag (for example `audio_default`) on the current track and clears it on every other track of the **Exclusive group**: **Same language**, **Same format**, **Same language and format** or **All in scope**. It works on flag fields.

### Track position

`video_index`, `audio_index` and `subtitle_index` are the position of a track among the tracks of its type, starting from 1. **Set field** on one of them moves the track; video, audio and subtitle tracks each keep their own sequence.

- Tracks without a requested position fill the free positions in their original order.
- A position beyond the number of tracks places the track at the end.
- A track already in the requested position stays where it is.
- Each position takes a single track: when two tracks ask for the same position, the file reports an error at analysis. Narrow the conditions, for example by format or channel count, so that each position picks one track.

Moving a track remuxes the file. Track selectors such as `a1` and `a2` keep naming the tracks in their order on disk.

### Tags

**Set tag** and **Clear tag** take a tag key from the managed list and a **Tag target**:

| Tag target | Writes to |
|---|---|
| **Current** | The target of the rule scope: the file in a **Container** rule, the current track in a track rule |
| **File** | The container tags |
| **Current track** | The tags of the current track |
| **All tracks** | The tags of every track left in the file |

In a **Container** rule writing to the file, a tag level list says what the tag describes: **Episode or movie (50)**, **Season (60)** or **Collection or series (70)**. Matroska stores a season number as `PART_NUMBER` at level 60 and an episode number as `PART_NUMBER` at level 50. Each tag starts at its usual level, for example 70 for `TVDB`.

The tags offered depend on the scope and on **Advanced fields**; the list is in [Metadata reference](Metadata-Reference#managed-tags). Tags already in the file outside the managed keys stay as they are.

**Clear managed tags** works on the target of the rule scope and requires **Confirm tag clearing**.

### Attachments

**Set attachment** takes the attachment name inside the file (placeholder `cover.jpg`), the file to attach (placeholder `/path/cover.jpg`) and the MIME type (placeholder `image/jpeg`).

- The source path can contain tokens, so each file can get its own cover. The source file is read when the preset is applied.
- An empty name takes the source file name; an empty MIME type is derived from the extension.
- An attachment with the same name is replaced.
- Players and media servers use `cover.jpg` or `cover.png` as the cover.

**Delete attachment** removes the attachment with the given name; files without it keep their attachments as they are. Later rules see the updated `attachment_count` and `attachment_names`.

## Right pane: help, tokens and functions

- The help box describes the control under the mouse or with focus.
- **Field/token browser** lists every token, with a search box (**Search token or field**). Clicking a token inserts it at the cursor of the last value field you used.
- **Functions** lists the functions, with a search box (**Search function**). Clicking a function wraps the selected text, or the text before the cursor, in an expression. **Ex.** opens a **Function example** with an input value, how to write it, the output and details.

## Preview on the reference file

The center pane ends with **Preview on the reference file**, evaluated live on the file chosen in **Preview on** as you edit:

- the number of rules that match the file and of the changes they produce, with the resulting execution mode;
- the changes of the selected rule, as a table with **Target** (track selector, or **General** for the container), **Field**, **Before** and **After**. A rule without effect on the file reads "This rule matches nothing on this file."

The preview uses the tags already loaded for the file. **Analyze** in the workspace gives the full result on every file.

## Design guidance

- Write one rule per intention. Several narrow rules with clear descriptions are easier to follow in the simulation than one rule doing many things.
- Order the rules: clear before you set, set languages before rules that test the language, and put **Remove track** last so the earlier rules work on the tracks that stay.
- Add a language or format condition to title rules, so each title reaches the tracks it describes.
- Check the **Execution** column. **Remux** means a track is removed or moved, and the job takes as long as copying the files.
- Test on copies: set **Output:** to **Output folder**, apply to a few files, check them, then switch to **Overwrite**.
- To see what a rule contributes, switch its **Enabled** off, analyze again and compare.

## Examples

Each example is written the way the editor presents it: scope, IF, THEN.

### Container title from the file name

```text
Apply to:  Container
IF:        Always true
THEN:      Set field container_title = [file_stem]
```

`Bleach - 001.mkv` gets the container title `Bleach - 001`. The execution is **In place** or **Copy and edit**.

### Descriptive titles on lossless audio

```text
Apply to:  Audio
IF:        audio_quality Equals lossless
THEN:      Set field audio_title =
           [audio_language] - [audio_format] [audio_channels_label] [audio_bitdepth]bit/[audio_sampling_rate_khz]kHz
```

`audio_quality` reads `lossless` or `lossy` from the format, so one condition covers every lossless codec.

### One default audio track per language

```text
Apply to:  Audio
IF:        audio_quality Equals lossless
           Track comparison: Compare audio_stream_size, Largest in group, Same language
THEN:      Set exclusive flag audio_default, Exclusive group Same language
```

For each language, the largest lossless track becomes the default and the other tracks of that language lose the flag.

### Italian audio first

```text
Apply to:  Audio
IF:        audio_language Equals ita
           Track comparison: Compare audio_stream_size, Largest in group, Same language
THEN:      Set field audio_index = 1
```

The size comparison picks one Italian track, so a file with two Italian tracks still has a single track asking for position 1. The file is remuxed.

### Full and signs subtitles by size

Two Italian PGS tracks without useful titles: the full track is the larger one.

```text
Rule 1
Apply to:  Subtitles
IF:        subtitle_language Equals ita
           subtitle_format Equals PGS
           subtitle_stream_size Greater than 1, Unit MB
           Track comparison: Compare subtitle_stream_size, Largest in group, Same language and format
THEN:      Set field subtitle_title = ita - Full

Rule 2
Apply to:  Subtitles
IF:        subtitle_language Equals ita
           subtitle_format Equals PGS
           Track count: Same language and format, Greater than 1
           Track comparison: Compare subtitle_stream_size, Smallest in group, Same language and format
THEN:      Set field subtitle_title = ita - Signs
```

The size floor in rule 1 and the track count in rule 2 give a lone track one label only.

### Forced flag on signs subtitles

```text
Apply to:  Subtitles
IF:        subtitle_title Contains Signs
THEN:      Set field subtitle_forced = 1
```

Place it after the rules that set the subtitle titles, so it sees the new titles.

### Remove a duplicate lossy audio track

```text
Apply to:  Audio
IF:        audio_language Equals ita
           audio_quality Equals lossy
           Track count: Same language, Greater than 1
           Track comparison: Compare audio_stream_size, Smallest in group, Same language
THEN:      Remove track
```

The execution becomes **Remux**. **Simulation detail** marks the removed track with the rule that removed it, so you can confirm it is the one you expect.

### Rebuild titles from scratch

```text
Rule 1
Apply to:  Audio
IF:        audio_title Not empty
THEN:      Clear field audio_title

Rule 2
Apply to:  Audio
IF:        audio_format Not empty
THEN:      Set field audio_title =
           {[audio_language]:ToUpper()} - {[audio_format]:NormalizeSpaces()} [audio_channels_label]
```

Every audio track ends up with a title in the same form, such as `ITA - DTS 5.1`.

### Keep the original title as a suffix

```text
Apply to:  Audio
IF:        audio_language Equals ita
THEN:      Set field audio_title = Italiano - [original.audio_title]
```

`[original.audio_title]` reads the title as it was on disk, before any rule changed it.

### Language for undefined tracks

```text
Apply to:  Audio
IF:        OR alternatives:
             audio_language Equals und
             audio_language Empty
THEN:      Set field audio_language = jpn
```

Use it on folders where the spoken language is known.

### LANGUAGE tag from the track language

```text
Apply to:  Audio
IF:        audio_language Not empty
THEN:      Set tag LANGUAGE, Tag target Current track = [audio_language]
```

`LANGUAGE` is an advanced tag: turn on **Advanced fields**. The value is normalized to ISO 639-2, so `it` is written as `ita`.

### Encoder tag on every file

```text
Apply to:  Container
IF:        Always true
THEN:      Set tag ENCODER, Tag target File = RemuxForge
```

`ENCODER` is an advanced, container-level tag.

### Season and episode tags from the file name

```text
Apply to:  Container
IF:        file_stem Regex S\d+E\d+
THEN:      Set tag PART_NUMBER, Tag target File, Season (60) =
           {[file_stem]:RegexReplace(.*S(\d+)E\d+.*,$1)}
           Set tag PART_NUMBER, Tag target File, Episode or movie (50) =
           {[file_stem]:RegexReplace(.*S\d+E(\d+).*,$1)}
```

`Show.S01E05.mkv` gets `PART_NUMBER` `01` at the season level and `05` at the episode level. `PART_NUMBER` is an advanced tag. The `RegexReplace` pattern is case sensitive, while the `Regex` condition ignores case.

### Cover from the file's folder

```text
Apply to:  Container
IF:        attachment_names Does not contain cover
THEN:      Set attachment cover.jpg, file to attach [file_folder]/cover.jpg
```

Each file receives the `cover.jpg` stored in its own folder.

### Clear managed tags on subtitle tracks

```text
Apply to:  Subtitles
IF:        subtitle_language Equals ita
THEN:      Clear managed tags, Confirm tag clearing on
```

### Refresh or delete track statistics

```text
Apply to:  Audio
IF:        Always true
THEN:      Add/update statistics
```

**Add/update statistics** recomputes the statistics tags from the file content, for example after the file was remuxed by another tool. **Delete statistics** removes them.

## Preset JSON

The editor writes a JSON file with `SchemaVersion` 4, a `Name`, the preset-wide `ShowAdvancedFields` and the `Rules`. The complete schema is in [Metadata reference](Metadata-Reference#preset-json-schema).

To apply a preset from scripts, see [CLI](CLI).

## Next

- [Create preset with AI](Metadata-AI-Preset): a preset generated from a description
- [Metadata workspace](Metadata-Workspace): analyzing and applying the preset
- [Metadata reference](Metadata-Reference): fields, operators, tags, functions and JSON schema
