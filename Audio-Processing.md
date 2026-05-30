# Audio Processing

Audio processing runs during remux. It can target only imported language tracks or all audio tracks in the output.

## Enable Processing

```bash
--audio-format flac|lpcm|aac|opus
--audio-scope disabled|lang|all
```

If `--audio-format` is set without `--audio-scope`, the CLI uses `all`.

| Scope | Meaning |
|-------|---------|
| `disabled` | Do not run generic audio conversion |
| `lang` | Process imported language tracks |
| `all` | Process all eligible output tracks |

## Formats

| Format | Type |
|--------|------|
| `flac` | lossless |
| `lpcm` | lossless |
| `aac` | lossy |
| `opus` | lossy |

Atmos/DTS:X tracks can be copied but are not processed.

## Common Commands

Convert imported tracks to FLAC:

```bash
--audio-format flac --audio-scope lang
```

Convert all eligible tracks to Opus:

```bash
--audio-format opus --audio-scope all
```

Downconvert 24-bit to 16-bit for FLAC/LPCM:

```bash
--audio-24-to-16
```

Enable peak normalization:

```bash
--audio-peak-normalize --audio-peak-target-db -1.0
```

## Default Bitrates

| Format | Layout | Default |
|--------|--------|---------|
| AAC | mono | 128 kbps |
| AAC | stereo | 256 kbps |
| AAC | 5.1 | 768 kbps |
| AAC | 7.1 | 1024 kbps |
| Opus | mono | 128 kbps |
| Opus | stereo | 256 kbps |
| Opus | 5.1 | 510 kbps |
| Opus | 7.1 | 768 kbps |

FLAC compression default is `8`.

These values are configurable from the WebUI under **Settings > Audio** or in `appsettings.json`.

## Track Renaming

```bash
--audio-rename-scope disabled|lang|all
```

Generated names include codec, layout, sample rate and bitrate or bit depth when available.

Examples:

| Track | Example name |
|-------|--------------|
| Original DTS | `DTS 5.1 24bit/48kHz` |
| Processed FLAC | `FLAC 5.1 24bit/48kHz` |
| Processed AAC | `AAC 5.1 48kHz 768kbps` |
| Processed Opus | `Opus 5.1 48kHz 510kbps` |

## Deep Analysis Requirement

Deep Analysis can sometimes generate cut/insert operations on imported audio. In that case, RemuxForge needs an output audio format to render the edited track.

Use:

```bash
--audio-format flac --audio-scope lang
```

or another supported format.

