# Metadata Edit Guide

Metadata mode batch-edits MKV container metadata, track metadata and a controlled set of Matroska tags.

The core idea is a reusable preset made of ordered rules:

```text
For each target scope
WHEN all root conditions match
THEN apply one or more operations
```

Rules are evaluated serially. Rule 2 sees the simulated result produced by rule 1, so presets can be used as real pipelines.

## What Metadata Mode Edits

| Area | Examples |
|------|----------|
| Container | title, date, segment filenames, muxing/writing application |
| Video tracks | title, language, flags, codec name, selected advanced video properties |
| Audio tracks | title, language, flags, codec name, selected advanced audio properties |
| Subtitle tracks | title, language, flags, codec name |
| Managed tags | `TITLE`, `DESCRIPTION`, `DATE_RELEASED`, `GENRE`, `ENCODER` and other allowed UI tags |

Dangerous structural fields are readable but not editable, for example segment UID, previous/next UID, track number, track UID and codec ID.

## WebUI Workflow

1. Switch to `Metadata`.
2. Select input file/folder in the files panel header.
3. Choose recursive scan when subfolders should be included.
4. Choose output policy: overwrite source files or write to an output folder.
5. Press `F5` to scan `.mkv` files.
6. Optional: press `F4` to manually edit editable metadata fields and managed tags on the selected file.
7. Press `F3` to open the preset editor.
8. Create or edit a preset.
9. Press `F6` to analyze. Analysis is a full simulation and does not write files.
10. Review the preview panel.
11. Press `F9` to apply selected file or `F10` to apply all analyzed files.

Output policy is not stored inside the preset. The same preset can be used for overwrite or output-folder runs.

## CLI Workflow

CLI metadata requires a JSON preset:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\anime-cleanup.json" --output-dir "D:\Output" --recursive
```

Dry run:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\anime-cleanup.json" --output-dir "D:\Output" -n
```

Overwrite:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\anime-cleanup.json" --overwrite
```

Single file:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series\Bleach - 001.mkv" --preset "D:\Presets\container-title.json" --overwrite
```

Metadata mode currently processes `.mkv` only.

## Preset Editor Layout

The preset editor is opened with `F3`.

| Area | Purpose |
|------|---------|
| Preset bar | Select existing preset, create a new one, save or delete |
| Rules list | Ordered rules in the pipeline |
| Rule editor | Description, target scope, WHEN conditions and THEN operations |
| Context panel | Contextual help, token browser and function browser with examples |

Every rule needs a description. The description is shown later in preview details, so write it as the reason for the change, for example `Audio ITA lossless title`.

The active preset for analysis is selected in the main Metadata toolbar. The preset editor edits JSON presets; it does not apply them directly to the current batch.

## Rule Target Scope

`Apply to` selects what the rule iterates over:

| Scope | Meaning |
|-------|---------|
| Container | Run once per file |
| Video | Run once per video track |
| Audio | Run once per audio track |
| Subtitles | Run once per subtitle track |

Examples:

```text
Apply to: Container
WHEN no conditions
THEN Set container title = {[file_name]:TrimEnd(4)}
```

```text
Apply to: Audio
WHEN Audio language equals it
THEN Set audio title = [audio_language] - [audio_format] [audio_channels_label]
```

## Conditions

Root conditions are always AND. If you need OR, add an Alternative block.

If a rule has no WHEN conditions, it matches every target in its scope.

### Field Condition

Use a field condition when comparing a MediaInfo-derived value or current metadata field with a typed value.

Examples:

| Scope | Condition |
|-------|-----------|
| Audio | `Audio language equals it` |
| Audio | `Audio quality equals lossless` |
| Audio | `Audio channels greater or equal 6` |
| Subtitle | `Subtitle format in list PGS, VobSub` |
| Subtitle | `Subtitle title contains Signs` |
| Container | `File size greater than 1 GB` |
| Video | `Video HDR format is not empty` |

Supported operators:

| Operator | Use it for |
|----------|------------|
| Equals, NotEquals | exact value |
| Contains, NotContains | substring checks |
| StartsWith, EndsWith | prefix/suffix checks |
| Regex, NotRegex | regular expressions |
| IsEmpty, IsNotEmpty | blank checks |
| InList, NotInList | one of many values |
| GreaterThan, GreaterOrEqual, LessThan, LessOrEqual | numeric, duration or size comparisons |
| Between, NotBetween | numeric, duration or size ranges |
| IsTrue, IsFalse | boolean flags |

### Alternative OR

Use an Alternative when at least one condition inside it should match.

Example:

```text
Apply to: Subtitles
WHEN all are true:
  Subtitle language equals it
  Alternative:
    Subtitle title contains Full
    Subtitle stream size greater than 5 MB
THEN Set subtitle title = it - Full
```

This matches Italian subtitles that are already titled `Full` or are large enough to be treated as full subtitles.

### Track Comparison

Use track comparison when the current track must be compared to other tracks in the same target scope.

Groups:

| Group | Meaning |
|-------|---------|
| SameLanguage | Other tracks with the same language |
| SameFormat | Other tracks with the same format |
| SameLanguageAndFormat | Other tracks with the same language and same format |
| AllInScope | All tracks in the current scope |

Relations:

| Relation | Meaning |
|----------|---------|
| Largest | Current track is the largest in the selected group |
| Smallest | Current track is the smallest in the selected group |
| Rank | Current track has the selected rank after sorting |
| GreaterThanAll | Current value is greater than every other value in the group |
| LessThanAll | Current value is less than every other value in the group |
| EqualsAny | Current value equals at least one other value |
| NotEqualsAll | Current value differs from every other value |

Example: Italian subtitle track larger than all other Italian subtitle tracks:

```text
Apply to: Subtitles
WHEN all are true:
  Subtitle language equals it
  Compare subtitle_stream_size: Largest among SameLanguage
THEN Set subtitle title = it - Full
```

Example: remove smaller lossy duplicate audio:

```text
Apply to: Audio
WHEN all are true:
  Audio language equals it
  Audio quality equals lossy
  Compare audio_stream_size: Smallest among SameLanguage
THEN Remove track
```

`Remove track` requires remux with `mkvmerge`; simple metadata changes use `mkvpropedit` when possible.

### Track Group Count

Use track count when a rule should run only if a group contains a certain number of tracks.

Example: only touch Italian subtitles when there are at least two Italian subtitle tracks:

```text
Apply to: Subtitles
WHEN all are true:
  Subtitle language equals it
  Track count SameLanguage greater or equal 2
  Compare subtitle_stream_size: Largest among SameLanguage
THEN Set subtitle title = it - Full
```

Example: mark the only English audio as default:

```text
Apply to: Audio
WHEN all are true:
  Audio language equals en
  Track count SameLanguage equals 1
THEN Set exclusive flag audio_default = true among AllInScope
```

## Operations

| Operation | Meaning |
|-----------|---------|
| Set field | Set an editable container or track field |
| Clear field | Clear an editable clearable field |
| Set exclusive flag | Set a boolean flag on the current track and clear it on the configured group |
| Remove track | Remove the current track; requires remux |
| Add/update statistics | Add or update track statistics tags |
| Delete statistics | Delete track statistics tags |
| Set tag | Set a managed Matroska tag |
| Clear tag | Clear one managed Matroska tag |
| Clear managed tags | Clear managed tags after explicit confirmation |

Set/Clear field use a dropdown of fields valid for the current rule scope. They are not separate fixed actions per field.

## Tokens

Tokens use square brackets:

```text
[audio_language] - [audio_format] [audio_channels_label]
```

Common file/container tokens:

| Token | Meaning |
|-------|---------|
| `[file_name]` | Full file name |
| `[file_stem]` | File name without extension |
| `[file_extension]` | Extension |
| `[file_path]` | Full path |
| `[file_folder]` | Parent folder |
| `[file_size]` | File size |
| `[container_title]` | Container title |
| `[general_duration]` | Container duration |

Common video tokens:

| Token | Meaning |
|-------|---------|
| `[video_format]` | Codec/format |
| `[video_width]` | Width |
| `[video_height]` | Height |
| `[video_fps]` | Frame rate |
| `[video_bitdepth]` | Bit depth |
| `[video_hdr_format]` | HDR format |

Common audio tokens:

| Token | Meaning |
|-------|---------|
| `[audio_language]` | Audio language |
| `[audio_title]` | Audio title |
| `[audio_format]` | Audio format |
| `[audio_format_commercial]` | Commercial format |
| `[audio_channels_label]` | Channel label, for example `2.0` or `5.1` |
| `[audio_sampling_rate_khz]` | Sample rate in kHz |
| `[audio_bitdepth]` | Bit depth |
| `[audio_quality]` | `lossless` or `lossy` when detected |
| `[audio_stream_size]` | Audio stream size |

Common subtitle tokens:

| Token | Meaning |
|-------|---------|
| `[subtitle_language]` | Subtitle language |
| `[subtitle_title]` | Subtitle title |
| `[subtitle_format]` | Subtitle format |
| `[subtitle_stream_size]` | Subtitle stream size |
| `[subtitle_element_count]` | Subtitle element count |
| `[subtitle_duration]` | Subtitle duration |

Use `original.` to read the value before previous rules changed it:

```text
[original.audio_title]
```

Use `current.` explicitly when desired:

```text
[current.audio_title]
```

## Functions

Functions are used inside braces and can be chained with `:` or dot syntax:

```text
{[file_name]:TrimEnd(4)}
{[audio_title].Trim().NormalizeSpaces()}
```

Available functions:

| Function | Example | Output |
|----------|---------|--------|
| `Trim()` | `{[audio_title]:Trim()}` with `  ITA Full  ` | `ITA Full` |
| `TrimEnd(4)` | `{[file_name]:TrimEnd(4)}` with `Bleach - 001.mkv` | `Bleach - 001` |
| `ToUpper()` | `{[audio_language]:ToUpper()}` with `ita` | `ITA` |
| `ToLower()` | `{[audio_language]:ToLower()}` with `ITA` | `ita` |
| `Replace(old,new)` | `{[audio_title]:Replace(FLAC,LPCM)}` with `FLAC 2.0` | `LPCM 2.0` |
| `RegexReplace(pattern,replacement)` | `{[audio_title]:RegexReplace(\d+,02)}` with `Audio 01` | `Audio 02` |
| `Substring(0,3)` | `{[audio_language]:Substring(0,3)}` with `Italiano` | `Ita` |
| `Left(3)` | `{[audio_language]:Left(3)}` with `Italiano` | `Ita` |
| `Right(3)` | `{[audio_language]:Right(3)}` with `Italiano` | `ano` |
| `NormalizeSpaces()` | `{[subtitle_title]:NormalizeSpaces()}` with `ITA   Full` | `ITA Full` |

## Managed Tags

Tag operations are limited to UI-managed tags. XML-free arbitrary tag editing is not exposed.

Tag availability depends on the target scope:

| Tag scope | Writable tags |
|-----------|---------------|
| File/container | `TITLE`, `SUBTITLE`, `DESCRIPTION`, `COMMENT`, `SUMMARY`, `SYNOPSIS`, `DATE_RELEASED`, `GENRE`, `PART_NUMBER`, `PART_TOTAL`, `DIRECTOR`, `PRODUCER`, `WRITTEN_BY`, `COMPOSER`, `ENCODER`, `SOURCE`, `LANGUAGE`, `ORIGINAL_MEDIA_TYPE` |
| Video, audio and subtitle tracks | `TITLE`, `SUBTITLE`, `DESCRIPTION`, `COMMENT`, `LANGUAGE` |

Container-only tags such as `SOURCE`, `ENCODER`, `COMPOSER`, `PRODUCER`, `SUMMARY` and `SYNOPSIS` cannot be written on individual tracks. Use `DESCRIPTION`, `COMMENT` or `SUBTITLE` for track-level notes.

Language tag values must be ISO 639-2 codes when written, for example `eng`, `ita`, `jpn` or `und`. MediaInfo may expose current track language tokens as shorter values such as `en`, `it` or `ja`, so convert them explicitly when writing `LANGUAGE`.

Examples:

```text
Apply to: Container
WHEN no conditions
THEN Set tag TITLE on File = [file_stem]
```

```text
Apply to: Audio
WHEN Audio language equals ja
THEN Set tag LANGUAGE on Current track = jpn
```

Convert common two-letter values with chained functions when needed:

```text
Apply to: Audio
WHEN Audio language is not empty
THEN Set tag LANGUAGE on Current track =
  {[audio_language]:ToLower():Replace("en","eng"):Replace("it","ita"):Replace("ja","jpn")}
```

## Preview and Diff

After analysis, the right panel is split into current data and simulated result.

The simulated detail uses colors:

| Color | Meaning |
|-------|---------|
| Green | New tag/field |
| Orange | Modified tag/field |
| Red | Removed tag/field or removed track |

Open the mapped MediaInfo detail to inspect container, video, audio and subtitle fields through the same selector layout. In simulated mode, hovering changed values shows which rule produced the change.

## Manual Edit

Manual edit is opened with `F4` after scanning and selecting a file. It is separate from presets and from the rule pipeline.

Use it for one-off corrections that should not become reusable rules:

| Area | Behavior |
|------|----------|
| Layout | Same mapped MediaInfo sheet layout used by field details |
| Selection | Choose container, video, audio or subtitle through the sheet selectors |
| Editing | One table shows current value and new value for editable fields |
| Tags | Only UI-managed Matroska tags can be edited |
| Output | Uses the current Metadata output policy: overwrite or output folder |
| Refresh | After overwrite, the file is scanned again and the row is refreshed |

Manual edit does not:

- remove tracks;
- run operations that require remux with `mkvmerge`;
- create or change presets;
- participate in analysis previews.

Fields marked as dangerous or structural remain read-only. Examples include segment UID, previous/next UID, track number, track UID and codec ID.

### Manual edit examples

Correct a container title:

```text
Open F4
Select: Container
Edit container_title
Current: Bleach - 001
New: Bleach - 001 - The Day I Became a Shinigami
Apply
```

Fix an audio track title:

```text
Open F4
Select: Audio track 2
Edit audio_title
Current: FLAC 2.0 16bit/48kHz
New: it - FLAC 2.0 16bit/48kHz
Apply
```

Correct a subtitle language or title:

```text
Open F4
Select: Subtitle track 1
Edit subtitle_language
Current: und
New: ita
Edit subtitle_title
Current:
New: it - Full
Apply
```

Add a managed tag:

```text
Open F4
Select: Container
Edit tag TITLE
Current:
New: Bleach
Apply
```

If the selected output policy is output folder, the manual edit writes a new file there. If it is overwrite, it modifies the selected source file in place.

## Examples

### 1. Container title from file name

Goal:

```text
Bleach - 001 - S01E01.mkv -> container title "Bleach - 001 - S01E01"
```

Rule:

```text
Description: Container title from filename
Apply to: Container
WHEN:
  no conditions
THEN:
  Set container_title = {[file_name]:TrimEnd(4)}
```

Use `[file_stem]` instead if the file name is already mapped without extension:

```text
Set container_title = [file_stem]
```

### 2. Lossless audio title

Goal:

```text
ja FLAC 2.0 16bit 48kHz -> ja - FLAC 2.0 16bit/48kHz
```

Rule:

```text
Description: Lossless audio title
Apply to: Audio
WHEN:
  Audio quality equals lossless
THEN:
  Set audio_title = [audio_language] - [audio_format] [audio_channels_label] [audio_bitdepth]bit/[audio_sampling_rate_khz]kHz
```

### 3. Italian PGS full subtitle by size

Goal: with two Italian PGS subtitles, name the larger one `it - Full`.

Rule:

```text
Description: Italian PGS full subtitle
Apply to: Subtitles
WHEN:
  Subtitle language equals it
  Subtitle format equals PGS
  Subtitle stream size greater than 1 MB
  Compare subtitle_stream_size: Largest among SameLanguageAndFormat
THEN:
  Set subtitle_title = it - Full
```

### 4. Italian PGS signs subtitle by smallest size

Goal: with two Italian PGS subtitles, name the smaller one `it - Signs`.

Rule:

```text
Description: Italian PGS signs subtitle
Apply to: Subtitles
WHEN:
  Subtitle language equals it
  Subtitle format equals PGS
  Compare subtitle_stream_size: Smallest among SameLanguageAndFormat
THEN:
  Set subtitle_title = it - Signs
```

### 5. Remove smaller lossy duplicate audio

Goal: if two Italian audio tracks exist and the lossy one is smaller, remove it.

Rule:

```text
Description: Remove smaller Italian lossy duplicate
Apply to: Audio
WHEN:
  Audio language equals it
  Audio quality equals lossy
  Compare audio_stream_size: Smallest among SameLanguage
THEN:
  Remove track
```

This rule switches execution mode to `MkvMerge` because removing a track cannot be done with `mkvpropedit`.

### 6. Set only one default audio per language

Goal: mark the largest Italian lossless audio track as default and clear default on the other Italian audio tracks.

Rule:

```text
Description: Default largest Italian lossless audio
Apply to: Audio
WHEN:
  Audio language equals it
  Audio quality equals lossless
  Compare audio_stream_size: Largest among SameLanguage
THEN:
  Set exclusive flag audio_default = true among SameLanguage
```

### 7. Set forced flag on signs subtitles

Goal: mark signs subtitles as forced.

Rule:

```text
Description: Forced signs subtitles
Apply to: Subtitles
WHEN:
  Subtitle title contains Signs
THEN:
  Set subtitle_forced = true
```

### 8. Normalize subtitle titles with an OR alternative

Goal: set title `it - Full` when either the current title says Full or the subtitle is large.

Rule:

```text
Description: Normalize Italian full subtitle title
Apply to: Subtitles
WHEN:
  Subtitle language equals it
  Alternative:
    Subtitle title contains Full
    Subtitle stream size greater than 5 MB
THEN:
  Set subtitle_title = it - Full
```

### 9. Clear existing audio title then set a normalized one

Because rules are serial, this can be split into two rules.

Rule 1:

```text
Description: Clear messy audio titles
Apply to: Audio
WHEN:
  Audio title is not empty
THEN:
  Clear audio_title
```

Rule 2:

```text
Description: Rebuild audio titles
Apply to: Audio
WHEN:
  Audio format is not empty
THEN:
  Set audio_title = {[audio_language]:ToUpper()} - {[audio_format]:NormalizeSpaces()} [audio_channels_label]
```

### 10. Add encoder tag to every file

Rule:

```text
Description: Tag encoder
Apply to: Container
WHEN:
  no conditions
THEN:
  Set tag ENCODER on File = RemuxForge
```

### 11. Clean managed tags on subtitle tracks

Rule:

```text
Description: Clear managed subtitle tags
Apply to: Subtitles
WHEN:
  Subtitle language equals it
THEN:
  Clear managed tags on Current track
```

This requires explicit confirmation in the preset editor.

### 12. Use previous value after another rule

Goal: prefix a title while preserving the original title even if a previous rule changed the current one.

```text
Description: Prefix original audio title
Apply to: Audio
WHEN:
  Audio language equals it
THEN:
  Set audio_title = ITA - [original.audio_title]
```

## JSON Preset Example

The WebUI writes presets for you, but CLI users can inspect the JSON shape.

```json
{
  "SchemaVersion": 4,
  "Name": "Anime audio and subtitles",
  "Description": "Normalize titles and remove duplicate lossy audio",
  "Rules": [
    {
      "Description": "Container title from filename",
      "Enabled": true,
      "TargetScope": "Container",
      "When": {
        "All": []
      },
      "Operations": [
        {
          "Type": "SetField",
          "FieldKey": "container_title",
          "Value": "[file_stem]"
        }
      ]
    },
    {
      "Description": "Lossless audio title",
      "Enabled": true,
      "TargetScope": "Audio",
      "When": {
        "All": [
          {
            "NodeType": "Field",
            "Field": {
              "FieldKey": "audio_quality",
              "Operator": "Equals",
              "Value": "lossless"
            }
          }
        ]
      },
      "Operations": [
        {
          "Type": "SetField",
          "FieldKey": "audio_title",
          "Value": "[audio_language] - [audio_format] [audio_channels_label] [audio_bitdepth]bit/[audio_sampling_rate_khz]kHz"
        }
      ]
    },
    {
      "Description": "Italian PGS full subtitle",
      "Enabled": true,
      "TargetScope": "Subtitle",
      "When": {
        "All": [
          {
            "NodeType": "Field",
            "Field": {
              "FieldKey": "subtitle_language",
              "Operator": "Equals",
              "Value": "it"
            }
          },
          {
            "NodeType": "Field",
            "Field": {
              "FieldKey": "subtitle_format",
              "Operator": "Equals",
              "Value": "PGS"
            }
          },
          {
            "NodeType": "TrackComparison",
            "TrackComparison": {
              "FieldKey": "subtitle_stream_size",
              "Relation": "Largest",
              "Group": "SameLanguageAndFormat",
              "Rank": 1
            }
          }
        ]
      },
      "Operations": [
        {
          "Type": "SetField",
          "FieldKey": "subtitle_title",
          "Value": "it - Full"
        }
      ]
    }
  ]
}
```

Prefer creating presets through the WebUI because it validates fields, scopes, operators and tag names.

## Practical Preset Design

- Put broad cleanup rules first and specific rules later.
- Use descriptions that explain the intent, because preview details show rule descriptions.
- Use analysis before apply; analysis is the safe review step.
- Keep output policy outside the preset.
- Use `Remove track` only when a real track deletion is intended.
- Prefer field tokens over raw MediaInfo names.
