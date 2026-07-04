# CLI Reference

This page is a lookup reference. For guided usage, see [CLI Guide](CLI-Guide).

## Common Options

| Short | Long | Description |
|-------|------|-------------|
| | `--mode remux\|split\|metadata` | Required operating mode |
| `-r` | `--recursive` | Search in subfolders |
| `-nr` | `--no-recursive` | Disable recursive search |
| `-ext` | `--extensions <list>` | Extensions to scan for remux/split. Default: `mkv`. Metadata mode is `.mkv` only |
| `-n` | `--dry-run` | Show planned actions without writing files |
| `-h` | `--help` | Show built-in help |
| | `--lang en\|it` | UI/CLI language for this run |
| `-mkv` | `--mkvmerge-path <path>` | Custom `mkvmerge` path |

## Remux Required Parameters

| Short | Long | Description |
|-------|------|-------------|
| `-s` | `--source <path>` | Folder with source files |
| `-t` | `--target-language <code>` | ISO 639-2 language code(s), for example `ita` or `eng,ita` |

## Remux Language Source

| Short | Long | Description |
|-------|------|-------------|
| `-l` | `--language <path>` | Folder with files to import tracks from. If omitted, source is reused |

## Remux Output

| Short | Long | Description |
|-------|------|-------------|
| `-d` | `--destination <path>` | Output folder |
| `-o` | `--overwrite` | Overwrite source files |

## Remux Synchronization

| Short | Long | Description |
|-------|------|-------------|
| `-fs` | `--framesync` | Visual frame comparison for constant delay |
| | `--framesync-diagnostics` | Write frame-sync JSON diagnostics |
| `-da` | `--deep-analysis` | Full analysis for edited releases |
| | `--deep-analysis-diagnostics` | Write Deep Analysis JSON diagnostics |
| | `--speed-correction <mode>` | `off`, `auto`, `manual` |
| | `--stretch-factor <factor>` | Manual stretch factor, for example `25025/24000` |
| | `--no-speed-correction` | Alias for `--speed-correction off` |
| | `--analysis-crop-source-px <L:R:T:B>` | Manual source crop for analysis |
| | `--analysis-crop-lang-px <L:R:T:B>` | Manual language crop for analysis |
| | `--subtitle-canvas-rewrite` | Rewrite imported PGS, ASS/SSA and VobSub geometry for resolution/crop differences when analysis allows it |
| `-ad` | `--audio-delay <ms>` | Manual audio delay |
| `-sd` | `--subtitle-delay <ms>` | Manual subtitle delay |
| | `--audio-source-fill-threshold-ms <ms>` | Threshold for source fill |
| | `--audio-source-fill-language <code>` | Source language for fill segments |
| | `--audio-source-fill-modes <list>` | `start`, `end`, `insert-silence` |

## Remux Track Filters

| Short | Long | Description |
|-------|------|-------------|
| `-ac` | `--audio-codec <codec>` | Import only matching codec(s) |
| `-so` | `--sub-only` | Import subtitles only |
| `-ao` | `--audio-only` | Import audio only |
| `-ksa` | `--keep-source-audio <list>` | Source audio languages to keep |
| `-ksac` | `--keep-source-audio-codec <list>` | Source audio codecs to keep |
| `-kss` | `--keep-source-subs <list>` | Source subtitle languages to keep |

## Remux Matching

| Short | Long | Description | Default |
|-------|------|-------------|---------|
| `-m` | `--match-pattern <regex>` | Episode matching regex | `S(\d+)E(\d+)` |

## Remux Audio Processing

| Short | Long | Description |
|-------|------|-------------|
| | `--audio-format <fmt>` | `flac`, `lpcm`, `aac`, `opus`, `ac3` |
| | `--audio-scope <scope>` | `disabled`, `lang`, `all` |
| | `--audio-24-to-16` | Convert 24-bit to 16-bit for FLAC/LPCM |
| | `--audio-peak-normalize` | Peak normalization |
| | `--audio-peak-target-db <db>` | Peak target in dB |

## Remux Video Encoding

| Short | Long | Description |
|-------|------|-------------|
| `-ep` | `--encoding-profile <name>` | Video encoding profile from `appsettings.json` |

## Split Required Parameters

| Short | Long | Description |
|-------|------|-------------|
| `-s` | `--source <path>` | Source MKV file or folder |

## Split Cut Modes

Choose exactly one:

| Long | Description |
|------|-------------|
| `--pattern "5,5,5"` | Group chapters into segments |
| `--ranges "T1-T2,..."` | Explicit ranges |
| `--split-at "T1,T2"` | Split at the given points |
| `--trim-start T` | Drop content before `T` |
| `--trim-end T` | Drop content after `T` |
| `--chapters-each` | One segment per chapter |

## Split Input and Output

| Long | Description |
|------|-------------|
| `--source-raw <file>` | Alternate PTS source, single-file only |
| `--output-dir <path>` | Output folder |
| `--output-template <tpl>` | Custom output naming template |
| `--snap off\|before\|after\|nearest` | Snap start to keyframe |
| `--force` | Overwrite existing output |
| `--log <file>` | Duplicate stdout to log file |

## Metadata Required Parameters

| Short | Long | Description |
|-------|------|-------------|
| `-s` | `--source <path>` | Source MKV file or folder |
| | `--preset <json>` | Metadata JSON preset |

## Metadata Output

| Short | Long | Description |
|-------|------|-------------|
| `-d` | `--destination <path>` | Output folder |
| | `--output-dir <path>` | Alias for destination |
| `-o` | `--overwrite` | Modify source files in place |
| | `--preserve-folder-structure` | Preserve relative source folders under output dir |
| | `--no-preserve-folder-structure` | Write all output files directly under output dir |

Metadata mode accepts `.mkv` input only. The preset contains only the rule pipeline; output policy is selected by CLI options or by the WebUI runtime controls.
