# RemuxForge Wiki

RemuxForge is a cross-platform tool for advanced MKV remuxing, splitting, bulk rename and metadata editing.

Use this wiki when you need operational details that do not belong in the repository README: installation variants, WebUI workflow, CLI usage, synchronization choices, split modes, configuration and troubleshooting.

## Start Here

- New installation: [Getting Started](Getting-Started)
- Desktop or server setup: [Installation](Installation)
- Container setup: [Docker](Docker)
- Browser workflow: [WebUI Guide](WebUI-Guide)
- Scripted workflow: [CLI Guide](CLI-Guide)

## Main Workflows

| Task | Page |
|------|------|
| Import audio or subtitles from another release | [Remux Guide](Remux-Guide) |
| Choose between direct merge, speed correction, frame-sync and Deep Analysis | [Synchronization](Synchronization) |
| Convert or normalize audio tracks during remux | [Audio Processing](Audio-Processing) |
| Re-encode the merged video with a configured profile | [Video Encoding](Video-Encoding) |
| Cut MKV files by chapter pattern, explicit ranges, split points or trim | [Split Guide](Split-Guide) |
| Preview and apply bulk filename changes | [Bulk Rename Guide](Bulk-Rename-Guide) |
| Edit MKV container, track metadata and managed Matroska tags in bulk | [Metadata Edit Guide](Metadata-Edit-Guide) |

## Reference

- [CLI Reference](CLI-Reference)
- [Configuration](Configuration)
- [Reference](Reference)
- [Troubleshooting](Troubleshooting)
- [Development](Development)

## Minimal Examples

Remux with frame-sync:

```bash
RemuxForge.Cli --mode remux -s "D:\Series.ENG" -l "D:\Series.ITA" -t ita -d "D:\Output" -fs
```

Split by chapter groups:

```bash
RemuxForge.Cli --mode split --source "disc1.mkv" --pattern "5,5,5,6" --output-dir "D:\Output"
```

Metadata edit with a preset:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\anime-audio-titles.json" --output-dir "D:\Output" --recursive
```

Run the WebUI:

```bash
RemuxForge.Web
```

Then open `http://localhost:5000`.
