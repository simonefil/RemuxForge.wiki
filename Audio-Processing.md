# Audio Processing

Audio processing runs during remux. It can target only imported language tracks or all audio tracks in the output.

## Enable Processing

```bash
--audio-format flac|lpcm|aac|opus|ac3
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
| `ac3` | lossy |

Atmos/DTS:X tracks can be copied but are not processed.

AC-3 uses the native FFmpeg `ac3` encoder. It supports mono, stereo and surround layouts up to 5.1; sources above 5.1 are downmixed to 5.1 and encoded with the 5.1 bitrate preset. Supported sample rates are 32 kHz, 44.1 kHz and 48 kHz; unsupported source rates are resampled to 48 kHz.

## Common Commands

Convert imported tracks to FLAC:

```bash
--audio-format flac --audio-scope lang
```

Convert all eligible tracks to Opus:

```bash
--audio-format opus --audio-scope all
```

Convert all eligible tracks to AC-3:

```bash
--audio-format ac3 --audio-scope all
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
| AC-3 | mono | 192 kbps |
| AC-3 | stereo | 384 kbps |
| AC-3 | 5.1 / downmix | 640 kbps |

FLAC compression default is `8`.

These values are configurable from the WebUI under **Settings > Audio** or in `appsettings.json`. AC-3 bitrate values must be one of the valid A/52 rates: `32`, `40`, `48`, `56`, `64`, `80`, `96`, `112`, `128`, `160`, `192`, `224`, `256`, `320`, `384`, `448`, `512`, `576`, `640` kbps.

Track title edits are handled by [Metadata Edit Guide](Metadata-Edit-Guide), not by Remux audio processing.

## Deep Analysis Requirement

Deep Analysis can sometimes generate cut/insert operations on imported audio. In that case, RemuxForge needs an output audio format to render the edited track.

Use:

```bash
--audio-format flac --audio-scope lang
```

or another supported format.
