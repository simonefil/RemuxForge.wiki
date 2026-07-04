# Bulk Rename Guide

Bulk Rename is available from the WebUI Metadata mode. It changes file names only; it does not edit MKV container or track metadata.

Use it when the files are already scanned and you want a visual preview before renaming a batch.

## Workflow

1. Switch to `Metadata`.
2. Select an input file or folder.
3. Press `F5` to scan `.mkv` files.
4. Press `F11` to open Bulk Rename.
5. Add one or more rename methods.
6. Check the live preview.
7. Press `Rename` inside the floating rename window.

The main Metadata shortcuts do not apply the rename. Rename is confirmed inside the rename window because it is a separate file operation.

## Method Stack

Methods are evaluated from top to bottom. The preview always shows the result of the whole stack.

| Method | Purpose |
|--------|---------|
| Replace | Replace text or regex matches |
| Add | Insert text at a position |
| Remove | Remove characters by position or pattern |
| New Case | Change casing |
| New Name | Rebuild the full name from tags |
| Trim | Trim selected characters from start, end or both |

Methods can be reordered or removed before pressing `Rename`.

## Preview States

| State | Meaning |
|-------|---------|
| Unchanged | New name equals current name |
| Changed | File will be renamed |
| Conflict | Two files would produce the same target or target already exists |
| Error | Invalid name, invalid regex or empty result |

Rename is disabled while any conflict or error is present.

## Replace Examples

Remove a release group prefix:

| Setting | Value |
|---------|-------|
| Method | Replace |
| Search | `[Group] ` |
| Replace | empty |
| Case sensitive | enabled or disabled as needed |
| Regex | disabled |

Before and after:

```text
[Group] Bleach - 001.mkv -> Bleach - 001.mkv
```

Normalize separators:

| Setting | Value |
|---------|-------|
| Method | Replace |
| Search | `_` |
| Replace | ` ` |
| Regex | disabled |

```text
Bleach_001_ITA.mkv -> Bleach 001 ITA.mkv
```

Regex episode padding:

| Setting | Value |
|---------|-------|
| Method | Replace |
| Search | ` - (\d{1,2})\.` |
| Replace | ` - 0$1.` |
| Regex | enabled |

```text
Bleach - 1.mkv -> Bleach - 01.mkv
```

Use this only when the regex does not also match already padded numbers.

## Add Examples

Add a season prefix at the start:

| Setting | Value |
|---------|-------|
| Method | Add |
| Text | `S01E` |
| Position | `0` |
| From end | disabled |

```text
001.mkv -> S01E001.mkv
```

Add a suffix before extension:

| Setting | Value |
|---------|-------|
| Method | Add |
| Text | ` [BDRip]` |
| Position | `4` |
| From end | enabled |

```text
Bleach - 001.mkv -> Bleach - 001 [BDRip].mkv
```

## Remove Examples

Remove the first 10 characters:

| Setting | Value |
|---------|-------|
| Method | Remove |
| Mode | By position |
| Start | `0` |
| Count | `10` |
| From end | disabled |

```text
[1080p] Bleach - 001.mkv -> Bleach - 001.mkv
```

Remove a trailing tag by pattern:

| Setting | Value |
|---------|-------|
| Method | Remove |
| Mode | By pattern |
| Pattern | ` \[BDRip\]` |
| Regex | disabled |

```text
Bleach - 001 [BDRip].mkv -> Bleach - 001.mkv
```

Remove CRC blocks:

| Setting | Value |
|---------|-------|
| Method | Remove |
| Mode | By pattern |
| Pattern | ` \[[0-9A-Fa-f]{8}\]` |
| Regex | enabled |

```text
Bleach - 001 [A1B2C3D4].mkv -> Bleach - 001.mkv
```

## New Case Examples

Lowercase extension only:

| Setting | Value |
|---------|-------|
| Method | New Case |
| Mode | Lowercase |
| Scope | Extension only |

```text
Bleach - 001.MKV -> Bleach - 001.mkv
```

Title case file name:

| Setting | Value |
|---------|-------|
| Method | New Case |
| Mode | Title |
| Scope | Name only |

```text
bleach - the day i became a shinigami.mkv -> Bleach - The Day I Became A Shinigami.mkv
```

## New Name Examples

Available tags:

| Tag | Meaning |
|-----|---------|
| `<Name>` | Current file name without extension |
| `<Ext>` | Current extension without dot |
| `<Folder>` | Parent folder name |
| `<Inc:start:step:pad>` | Incrementing number |
| `<Date:format>` | Last modified date |
| `<Rand:min:max>` | Random number |

Sequential anime episodes:

```text
Bleach - <Inc:1:1:3>.<Ext>
```

```text
source-a.mkv -> Bleach - 001.mkv
source-b.mkv -> Bleach - 002.mkv
source-c.mkv -> Bleach - 003.mkv
```

Use parent folder in the name:

```text
<Folder> - <Inc:1:1:2>.<Ext>
```

```text
Season 01\episode.mkv -> Season 01 - 01.mkv
```

Add modified date:

```text
<Name> - <Date:yyyyMMdd>.<Ext>
```

```text
Bleach - 001.mkv -> Bleach - 001 - 20260703.mkv
```

## Trim Examples

Trim spaces from both sides of the name:

| Setting | Value |
|---------|-------|
| Method | Trim |
| Characters | space |
| Location | Both |
| Scope | Name only |

```text
  Bleach - 001  .mkv -> Bleach - 001.mkv
```

Trim dots from the extension:

| Setting | Value |
|---------|-------|
| Method | Trim |
| Characters | `.` |
| Location | Start |
| Scope | Extension only |

This is mostly useful after a previous method accidentally created a malformed extension.

## Stack Examples

Clean common release names:

1. Replace `_` with space.
2. Remove regex ` \[[0-9A-Fa-f]{8}\]`.
3. Remove `[Group] `.
4. Trim spaces from both sides, scope full name.

```text
[Group] Bleach_001 [A1B2C3D4].mkv -> Bleach 001.mkv
```

Create a clean numbered series:

1. New Name: `Bleach - <Inc:1:1:3>.<Ext>`.
2. New Case: lowercase extension only.

```text
whatever source name.MKV -> Bleach - 001.mkv
```

Rename by folder and keep source number:

1. Replace `_` with space.
2. Remove `[1080p]`.
3. New Name: `<Folder> - <Name>.<Ext>`.
4. Trim spaces from both sides.

```text
Season 01\[1080p] Episode_01.mkv -> Season 01 - Episode 01.mkv
```

## Safety Notes

- Rename uses a two-pass operation to avoid collisions when files swap names.
- The preview is the source of truth: do not press `Rename` until all rows are clean.
- After a successful rename, Metadata mode refreshes the scanned list.
- Bulk Rename only sees the files scanned in Metadata mode.
