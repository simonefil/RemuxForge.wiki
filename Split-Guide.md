# Split Guide

Split mode cuts HEVC and AVC MKV files into frame-perfect segments while preserving VFR timing. When the cut point is not on a keyframe, RemuxForge re-encodes only the initial GOP of the segment and copies the rest of the video byte-for-byte.

Audio, subtitles and chapters are remuxed without full re-encoding.

## Input

`--source` can be:

- a single MKV file;
- a folder of MKV files.

Folder input applies the same split configuration to every matched file. Recursive scan follows `--recursive` or `--no-recursive`.

## Command Shape

```bash
RemuxForge.Cli --mode split --source "INPUT.mkv" [cut mode] [options]
```

Choose exactly one cut mode.

## Cut by Chapter Pattern

Use when a disc contains multiple episodes grouped by chapter counts.

```bash
RemuxForge.Cli --mode split --source "disc1.mkv" --pattern "5,5,5,6" --output-dir "D:\Output"
```

The sum of the numbers must match the source chapter count.

Batch folder:

```bash
RemuxForge.Cli --mode split --source "D:\Discs" --pattern "5,5,5,6" --output-dir "D:\Episodes"
```

## Cut by Explicit Ranges

```bash
RemuxForge.Cli --mode split --source "input.mkv" --ranges "00:00:00-00:21:40,00:21:40-00:43:20,00:43:20-END"
```

Accepted time formats:

- `HH:MM:SS.mmm`
- `MM:SS.mmm`
- decimal seconds
- `f<number>` frame index
- `END`

Frame example:

```bash
RemuxForge.Cli --mode split --source "input.mkv" --ranges "f0-f29970,f29970-END"
```

## Cut at Points

```bash
RemuxForge.Cli --mode split --source "concert.mkv" --split-at "00:21:40,00:43:20"
```

This creates `N+1` segments.

## Trim

```bash
RemuxForge.Cli --mode split --source "input.mkv" --trim-start 00:01:30
RemuxForge.Cli --mode split --source "input.mkv" --trim-end 00:45:00
RemuxForge.Cli --mode split --source "input.mkv" --trim-start 00:01:30 --trim-end 00:45:00
```

Without an output directory or custom template, trim writes `{source_name}_trimmed.mkv` next to the input.

## One File per Chapter

```bash
RemuxForge.Cli --mode split --source "film.mkv" --chapters-each
```

Requires chapters in the source file.

## Output Naming

Default templates:

| Mode | Template |
|------|----------|
| `--pattern` | `{source_name}.part{n:02d}.mkv` |
| multiple ranges | `{source_name}.part{n:02d}.mkv` |
| `--split-at` | `{source_name}.part{n:02d}.mkv` |
| trim | `{source_name}_trimmed.mkv` |
| `--chapters-each` | `{source_name}.ch{n:02d}.mkv` |

Custom template:

```bash
--output-template "Bleach.S12E{n+213:03d}.mkv"
```

Available variables:

```text
{source_name}, {n}, {n:02d}, {n+213}, {n+213:03d}, {n-1}, {start}, {end}, {chapter_name}
```

## Snap Mode

Default split is frame-perfect:

```bash
--snap off
```

Snap mode moves the segment start to a nearby keyframe to avoid boundary GOP re-encoding:

```bash
--snap before|after|nearest
```

Use snap only when keyframe-aligned cuts are acceptable.

## Alternate PTS Source

Use `--source-raw` when the input is a re-encode but the original source has the PTS timeline you want to preserve.

```bash
RemuxForge.Cli --mode split --source "encoded.mkv" --source-raw "original.mkv" --ranges "00:00:00-00:24:00"
```

`--source-raw` is available only for single-file input.

## How the Split Pipeline Works

1. Extract source timestamps with `mkvextract timestamps_v2`.
2. Extract the raw video bitstream.
3. Map frame byte offsets with `ffprobe`.
4. Copy raw byte ranges when the segment starts on a keyframe.
5. Re-encode only the initial GOP when the segment starts between keyframes.
6. Remux video, audio, subtitles and chapters with `mkvmerge`.

This avoids full-file re-encoding and preserves VFR timing.

