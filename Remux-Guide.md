# Remux Guide

Remux mode imports audio tracks and subtitles from one MKV release into another.

Typical use cases:

- add a dub from another release;
- import subtitles from a fansub release;
- keep only selected source tracks;
- compensate for delay, speed mismatch or local edits;
- convert imported audio during merge;
- optionally encode the final video.

## Basic Model

RemuxForge works with two sets of files:

| Folder | Meaning |
|--------|---------|
| Source | Base release whose video is kept |
| Language | Release used as track source |

Files are matched by episode ID. The default regex is:

```text
S(\d+)E(\d+)
```

`S01E05` becomes episode ID `01_05`.

## Minimal Command

```bash
RemuxForge.Cli --mode remux -s "D:\Series.ENG" -l "D:\Series.ITA" -t ita -d "D:\Output" -fs
```

Use `-l` only when the tracks are in a separate folder. If `-l` is omitted, the source folder is also used as the language folder.

## Output Choice

Write new files:

```bash
-d "D:\Output"
```

Overwrite source files:

```bash
-o
```

Use only one.

## Track Import

Import a target language:

```bash
-t ita
```

Import multiple languages:

```bash
-t eng,ita
```

Import only a codec:

```bash
-ac "E-AC-3"
```

Import only subtitles:

```bash
-so
```

Import only audio:

```bash
-ao
```

## Keep or Drop Source Tracks

Keep only source audio in selected languages:

```bash
-ksa eng,jpn
```

Keep only source audio with selected codecs:

```bash
-ksac "DTS-HDMA,TrueHD"
```

Keep only selected source subtitle languages:

```bash
-kss eng,jpn
```

The source language and codec filters combine. If both are set, a source audio track must satisfy both filters to be kept.

## Episode Matching

Use a custom regex with `-m` when filenames do not contain `S01E05` style tokens.

Anime episode number:

```bash
-m "- (\d+)"
```

Daily show date:

```bash
-m "(\d{4})\.(\d{2})\.(\d{2})"
```

Captured groups are joined with `_` to form the episode ID. Source and language files with the same ID are matched.

## Synchronization

Choose one:

| Situation | Option |
|-----------|--------|
| Tracks already aligned | no sync option |
| Constant delay | `-fs` |
| Edited releases with missing or added scenes | `-da` |
| Global speed mismatch | `--speed-correction auto` or `manual --stretch-factor ...` |

See [Synchronization](Synchronization) before using Deep Analysis or speed correction on complex sources.

## Subtitle Geometry Rewrite

If imported subtitles come from a release with different video geometry, enable subtitle canvas rewrite:

```bash
--subtitle-canvas-rewrite
```

This is useful when subtitle coordinates were authored against a different canvas or visible area: for example 4K or 720p language subtitles imported into a 1080p source, or subtitles authored on a 16:9 pillarboxed language video while the source/output video is 4:3. RemuxForge uses the geometry already detected by Frame-sync or Deep Analysis and can rewrite imported PGS, ASS/SSA and VobSub subtitle geometry when safe. Unsafe cases fall back to the current subtitle track with a warning.

See [Synchronization](Synchronization#subtitle-canvas-rewrite) for details.

## Audio Processing

Convert imported audio to FLAC:

```bash
--audio-format flac --audio-scope lang
```

Process all audio tracks:

```bash
--audio-format opus --audio-scope all
```

Convert all eligible audio tracks to AC-3:

```bash
--audio-format ac3 --audio-scope all
```

See [Audio Processing](Audio-Processing).

## Video Encoding

Apply a configured encoding profile after merge:

```bash
-ep "x265_CRF24"
```

See [Video Encoding](Video-Encoding).
