# RemuxForge Wiki

RemuxForge is a cross-platform tool for advanced MKV remuxing and splitting.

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

Run the WebUI:

```bash
RemuxForge.Web
```

Then open `http://localhost:5000`.
