# CLI Guide

Use the CLI for reproducible jobs, scripts and headless processing.

The command always starts with:

```bash
RemuxForge.Cli --mode remux|split|metadata
```

Use [CLI Reference](CLI-Reference) for the full option list.

## Common Rules

- `--mode` is required.
- `-n` or `--dry-run` prints planned actions without writing output.
- `--recursive` and `--no-recursive` control folder scanning.
- `--extensions` controls which file extensions are scanned for remux/split. Metadata mode is `.mkv` only.
- `--lang en|it` selects CLI language for the current run.
- Paths with spaces should be quoted.
- Metadata mode accepts `.mkv` files only and requires a JSON preset.

## Remux Command Shape

```bash
RemuxForge.Cli --mode remux -s "SOURCE_DIR" -l "LANG_DIR" -t ita -d "OUTPUT_DIR" [sync] [filters]
```

Required:

| Option | Meaning |
|--------|---------|
| `-s`, `--source` | Source folder |
| `-t`, `--target-language` | Language code(s) to import |

Output:

| Option | Meaning |
|--------|---------|
| `-d`, `--destination` | Write output files to a folder |
| `-o`, `--overwrite` | Overwrite source files |

Choose exactly one output mode for actual processing.

## Common Remux Examples

Frame-sync:

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -d "D:\Out" -fs
```

Deep Analysis:

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -d "D:\Out" -da
```

Subtitles only:

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\Subtitles" -t ita -so -d "D:\Out" -fs
```

Keep only English and Japanese source audio:

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -ksa eng,jpn -d "D:\Out" -fs
```

Process imported audio to FLAC:

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita --audio-format flac --audio-scope lang -d "D:\Out" -fs
```

Process all eligible audio to AC-3:

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita --audio-format ac3 --audio-scope all -d "D:\Out" -fs
```

Rewrite imported subtitle geometry:

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -d "D:\Out" -fs --subtitle-canvas-rewrite
```

## Split Command Shape

```bash
RemuxForge.Cli --mode split --source "INPUT.mkv" [cut mode] [options]
```

Exactly one cut mode is required:

| Cut mode | Use it for |
|----------|------------|
| `--pattern` | Chapter groups |
| `--ranges` | Explicit start/end ranges |
| `--split-at` | Split points |
| `--trim-start`, `--trim-end` | Trimming |
| `--chapters-each` | One output per chapter |

## Common Split Examples

Chapter pattern:

```bash
RemuxForge.Cli --mode split --source "disc1.mkv" --pattern "5,5,5,6" --output-dir "D:\Out"
```

Trim:

```bash
RemuxForge.Cli --mode split --source "input.mkv" --trim-start 00:01:00 --trim-end 00:24:00
```

Split at points:

```bash
RemuxForge.Cli --mode split --source "concert.mkv" --split-at "20:00,40:00"
```

## Metadata Command Shape

```bash
RemuxForge.Cli --mode metadata --source "INPUT" --preset "PRESET.json" [output]
```

Required:

| Option | Meaning |
|--------|---------|
| `-s`, `--source` | MKV file or folder |
| `--preset` | JSON preset created by the Metadata preset editor |

Output:

| Option | Meaning |
|--------|---------|
| `-d`, `--destination`, `--output-dir` | Write modified files to a folder |
| `-o`, `--overwrite` | Modify source files in place |

Choose exactly one output mode for actual processing.

## Common Metadata Examples

Analyze without writing:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\audio-titles.json" --output-dir "D:\Out" -n
```

Write to an output folder and preserve subfolders:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\anime-cleanup.json" --output-dir "D:\Out" --recursive --preserve-folder-structure
```

Flatten output folder:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\anime-cleanup.json" --output-dir "D:\Out" --no-preserve-folder-structure
```

Overwrite source files:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\audio-titles.json" --overwrite
```

Single file:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series\Bleach - 001.mkv" --preset "D:\Presets\container-title.json" --overwrite
```

## When to Use Dry Run

Use `-n` when checking:

- episode matching;
- selected language tracks;
- source tracks retained or removed;
- split segment boundaries;
- output file names;
- metadata rule matches and planned metadata changes.

Example:

```bash
RemuxForge.Cli --mode split --source "disc1.mkv" --pattern "5,5,5,6" --output-dir "D:\Out" -n
```

Metadata dry run:

```bash
RemuxForge.Cli --mode metadata --source "D:\Series" --preset "D:\Presets\anime-cleanup.json" --output-dir "D:\Out" -n
```
