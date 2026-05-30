# Reference

## Language Codes

Language codes are ISO 639-2.

| Code | Language |
|------|----------|
| `ita` | Italian |
| `eng` | English |
| `jpn` | Japanese |
| `ger`, `deu` | German |
| `fra`, `fre` | French |
| `spa` | Spanish |
| `por` | Portuguese |
| `rus` | Russian |
| `chi`, `zho` | Chinese |
| `kor` | Korean |
| `und` | Undefined |
| `mul` | Multiple |
| `zxx` | No linguistic content |

## Audio Codec Filters

Codec matching for `-ac` and `-ksac` is exact, not partial.

Examples:

| Filter | Matches |
|--------|---------|
| `DTS` | DTS Core only |
| `DTS-HD` | DTS-HD MA and DTS-HD HR |
| `DTS-HDMA` | DTS-HD Master Audio only |
| `ATMOS` | TrueHD and E-AC-3 Atmos-capable tracks |

## Codec Names and Aliases

### Dolby

| Codec | Aliases |
|-------|---------|
| `AC-3` | `AC3`, `DD` |
| `E-AC-3` | `EAC3`, `DD+`, `DDP` |
| `TrueHD` | `TRUEHD` |
| `MLP` | |
| `ATMOS` | |

### DTS

| Codec | Aliases |
|-------|---------|
| `DTS` | |
| `DTS-HD` | |
| `DTS-HD MA` | `DTS-HDMA` |
| `DTS-HD HR` | `DTS-HDHR` |
| `DTS-ES` | |
| `DTS:X` | `DTSX` |

### Other

| Codec | Aliases |
|-------|---------|
| `FLAC` | |
| `PCM` | `LPCM`, `WAV` |
| `ALAC` | |
| `AAC` | `HE-AAC` |
| `MP3` | |
| `MP2` | |
| `Opus` | `OPUS` |
| `Vorbis` | `VORBIS` |

## Episode Matching Regex

Captured groups are concatenated with `_` to build the episode ID.

| Filename style | Pattern | Example ID |
|----------------|---------|------------|
| `Series.S01E05.mkv` | `S(\d+)E(\d+)` | `01_05` |
| `Series.S01.E05.mkv` | `S(\d+)\.E(\d+)` | `01_05` |
| `Series.1x05.mkv` | `(\d+)x(\d+)` | `1_05` |
| `Anime - 05.mkv` | `- (\d+)` | `05` |
| `Show.2024.01.15.mkv` | `(\d{4})\.(\d{2})\.(\d{2})` | `2024_01_15` |

## Output Template Tokens

Split output templates support:

```text
{source_name}
{n}
{n:02d}
{n+213}
{n+213:03d}
{n-1}
{start}
{end}
{chapter_name}
```

