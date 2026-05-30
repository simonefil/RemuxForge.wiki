# Getting Started

This page is the shortest path from a fresh download to a working remux or split job.

## Choose an Interface

Use the **WebUI** when you want to configure jobs interactively, inspect matched episodes and run batches from a browser.

Use the **CLI** when you want repeatable commands, scripts or headless automation.

Both interfaces expose the same two modes:

| Mode | Use it for |
|------|------------|
| `remux` | Import audio/subtitles from another MKV release |
| `split` | Cut HEVC/AVC MKV files into frame-perfect segments |

## Install External Tools

RemuxForge depends on:

- MKVToolNix: `mkvmerge`, `mkvextract`, `mkvpropedit`
- ffmpeg: `ffmpeg`, `ffprobe`
- MediaInfo CLI: `mediainfo`

See [Installation](Installation) for desktop setup and [Docker](Docker) for container setup.

## Run the WebUI

```bash
RemuxForge.Web
```

Open:

```text
http://localhost:5000
```

The WebUI remembers the last selected mode with the `Remux | Split` switch.

## Run the CLI

The CLI always requires a mode:

```bash
RemuxForge.Cli --mode remux|split [options]
```

Show built-in help:

```bash
RemuxForge.Cli --help
```

## First Remux

Use this when two releases have the same edit but a different initial delay:

```bash
RemuxForge.Cli --mode remux -s "D:\Series.ENG" -l "D:\Series.ITA" -t ita -d "D:\Output" -fs
```

Meaning:

| Option | Meaning |
|--------|---------|
| `-s` | Source release to keep as base |
| `-l` | Release to import target language tracks from |
| `-t ita` | Import Italian tracks |
| `-d` | Output folder |
| `-fs` | Calculate a constant visual delay |

Use [Remux Guide](Remux-Guide) for workflow details and [Synchronization](Synchronization) when the releases have speed differences or different edits.

## First Split

Split one MKV by chapter groups:

```bash
RemuxForge.Cli --mode split --source "disc1.mkv" --pattern "5,5,5,6" --output-dir "D:\Output"
```

Use [Split Guide](Split-Guide) for ranges, split points, trim, chapter-per-file mode and output naming.

## Dry Run

Before touching files, add:

```bash
-n
```

For example:

```bash
RemuxForge.Cli --mode remux -s "D:\Series.ENG" -l "D:\Series.ITA" -t ita -d "D:\Output" -fs -n
```

Dry run is useful for checking matching, filters and planned output without writing files.

