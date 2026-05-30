# Video Encoding

Video encoding is an optional post-merge step. It re-encodes the video in the result file and copies audio/subtitles.

## Enable from CLI

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -ep "x265_CRF24" -d "D:\Out" -fs
```

The profile name must exist in `appsettings.json`.

## Manage Profiles in WebUI

Open:

```text
Settings > Encoding profiles
```

Profiles can be added, edited and deleted from the WebUI. They are saved in `appsettings.json`.

## Supported Encoders

| Codec | Preset | Rate control |
|-------|--------|--------------|
| `libx264` | `ultrafast` to `placebo` | `crf`, `bitrate` |
| `libx265` | `ultrafast` to `placebo` | `crf`, `bitrate` |
| `libsvtav1` | `0` to `13` | `crf`, `qp`, `bitrate` |

2-pass is supported only for x264/x265 bitrate mode.

## Example Profile

```json
{
  "Name": "x265_CRF24",
  "Codec": "libx265",
  "Preset": "medium",
  "Tune": "default",
  "Profile": "main10",
  "BitDepth": "10-bit: yuv420p10le",
  "RateMode": "crf",
  "CrfQp": 24,
  "Bitrate": 0,
  "Passes": 1,
  "FilmGrain": 0,
  "FilmGrainDenoise": false,
  "ExtraParams": ""
}
```

## GPU Note

Hardware acceleration in RemuxForge applies to ffmpeg video decoding during analysis only:

- speed correction;
- frame-sync;
- Deep Analysis.

Video encoding uses software encoders. NVENC, VAAPI encode and VideoToolbox encode are not supported.

