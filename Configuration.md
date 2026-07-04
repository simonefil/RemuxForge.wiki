# Configuration

Persistent settings are stored in:

```text
.remux-forge/appsettings.json
```

The folder is created next to the executable unless `REMUXFORGE_DATA_DIR` is set.

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `REMUXFORGE_PORT` | WebUI HTTP port | `5000` |
| `REMUXFORGE_DATA_DIR` | Configuration/data directory | executable directory |
| `REMUXFORGE_LOG_FILE` | Optional log file path | disabled |
| `REMUXFORGE_LANG` | UI/CLI language override, `en` or `it` | config value |

## Main Sections

| Section | Purpose |
|---------|---------|
| `Tools` | External tool paths and temp folder |
| `Flac` | FLAC compression level |
| `Opus.Bitrate` | Opus bitrate per channel layout |
| `Aac.Bitrate` | AAC bitrate per channel layout |
| `Ac3.Bitrate` | AC-3 bitrate per supported channel group |
| `Ui` | Theme and last selected mode |
| `EncodingProfiles` | Video encoding profiles |
| `Advanced` | Sync, Deep Analysis, timeout and ffmpeg tuning |

New fields are merged automatically on startup without overwriting existing user values.

## Tool Paths

These can be configured from the WebUI:

- `mkvmerge`
- `mkvextract`
- `mkvpropedit`
- `ffmpeg`
- `ffprobe`
- `mediainfo`
- temporary folder

Empty values mean auto-detect from `PATH`.

## UI

Valid themes:

```text
dark
nord
dos-blue
matrix
cyberpunk
solarized-dark
solarized-light
cybergum
everforest
```

`Ui.LastMode` stores either:

```text
remux
split
metadata
```

`Ui.Language` stores the default UI/CLI language:

```text
en
it
```

## Minimal Example

```json
{
  "Tools": {
    "MkvMergePath": "",
    "MkvExtractPath": "",
    "MkvPropEditPath": "",
    "FfmpegPath": "",
    "FfprobePath": "",
    "MediaInfoPath": "",
    "TempFolder": ""
  },
  "Flac": {
    "CompressionLevel": 8
  },
  "Opus": {
    "Bitrate": {
      "Mono": 128,
      "Stereo": 256,
      "Surround51": 510,
      "Surround71": 768
    }
  },
  "Aac": {
    "Bitrate": {
      "Mono": 128,
      "Stereo": 256,
      "Surround51": 768,
      "Surround71": 1024
    }
  },
  "Ac3": {
    "Bitrate": {
      "Mono": 192,
      "Stereo": 384,
      "Surround51": 640
    }
  },
  "Ui": {
    "Theme": "nord",
    "LastMode": "remux",
    "Language": "en"
  },
  "EncodingProfiles": [],
  "Advanced": {
    "Ffmpeg": {
      "HardwareAcceleration": false
    }
  }
}
```

## Advanced Settings

The WebUI exposes operational tuning for:

- speed correction;
- frame-sync;
- Deep Analysis;
- subtitle edit timeouts;
- ffmpeg hardware acceleration.

Internal algorithm parameters remain editable in `appsettings.json`.
