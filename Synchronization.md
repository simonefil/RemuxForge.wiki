# Synchronization

Synchronization is not one feature in RemuxForge. It is a set of separate paths for different problems.

## Pick the Correct Method

| Situation | Use | CLI |
|-----------|-----|-----|
| Same release, different language tracks already aligned | Direct merge | no sync option |
| Same edit, only initial offset differs | Frame-sync | `-fs` |
| Different global speed, for example PAL/NTSC | Speed correction | `--speed-correction auto` or `manual --stretch-factor ...` |
| Missing, added or differently edited scenes | Deep Analysis | `-da` |

Frame-sync and Deep Analysis are mutually exclusive. Speed correction is independent and can be combined with either path.

## Direct Merge

Use no sync option when the imported tracks already match the source timeline.

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -d "D:\Out"
```

## Frame-Sync

Frame-sync calculates one constant delay through visual frame comparison. Use it when the two videos have the same edit.

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -d "D:\Out" -fs
```

It does not cut, insert or rewrite the imported timeline. If the delay changes during the episode, use Deep Analysis.

Diagnostics:

```bash
--framesync-diagnostics
```

Diagnostics are written under `.remux-forge/framesync-diagnostics`.

## Speed Correction

Speed correction compensates for a global speed difference.

Modes:

| Mode | Behavior |
|------|----------|
| `off` | Default |
| `auto` | Uses reliable CFR metadata only |
| `manual` | Uses the explicit `--stretch-factor` |

Auto mode does not apply stretch on VFR sources. Use manual mode when metadata is ambiguous:

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -d "D:\Out" --speed-correction manual --stretch-factor 25025/24000 -fs
```

Stretch is applied through mkvmerge to imported tracks without re-encoding.

## Deep Analysis

Deep Analysis builds a timeline edit map for releases with local differences:

- scenes removed;
- scenes added;
- different openings/endings;
- recap or preview differences;
- episode cuts that shift the delay mid-file.

```bash
RemuxForge.Cli --mode remux -s "D:\EN" -l "D:\IT" -t ita -d "D:\Out" -da
```

If Deep Analysis finds only a constant delay, RemuxForge applies that delay through mkvmerge.

If it produces cut/insert operations on imported audio, an output audio format is required:

```bash
--audio-format flac --audio-scope lang
```

Any supported output format can be used, including AC-3:

```bash
--audio-format ac3 --audio-scope lang
```

Diagnostics:

```bash
--deep-analysis-diagnostics
```

Diagnostics are written under `.remux-forge/deepanalysis-diagnostics`.

## Manual Delay

Manual delay is added to automatic sync results:

```bash
-ad 960
-sd 960
```

Use `-ad` for audio and `-sd` for subtitles.

## Manual Analysis Crop

Manual crop affects only visual analysis. It does not modify the output video.

```bash
--analysis-crop-source-px L:R:T:B
--analysis-crop-lang-px L:R:T:B
```

Use it when source and language releases have different visible geometry. Empty or `0:0:0:0` disables the crop.

## Subtitle Canvas Rewrite

Use subtitle canvas rewrite when importing subtitles from a language release whose video geometry differs from the source/output video.

This includes both:

- different canvas or display resolutions, for example 4K language subtitles imported into a 1080p source, or 720p language subtitles imported into a 1080p source;
- different visible active areas, crop or aspect ratio, for example 16:9 pillarboxed language video imported into a 4:3 source.

```bash
--subtitle-canvas-rewrite
```

The option is explicit and disabled by default. It is intentionally tied to visual analysis: RemuxForge uses geometry already produced by Frame-sync or Deep Analysis and does not run a separate ffmpeg geometry fallback. If no usable analysis geometry exists, the option is ignored with a warning.

It does not crop, scale or re-encode the final video. It only rewrites imported subtitle tracks when the subtitle format can be transformed safely.

Supported formats:

| Format | What is rewritten |
|--------|-------------------|
| PGS/SUP | PCS canvas size, object coordinates, object crop fields, WDS windows and, when required, ODS bitmap objects |
| ASS/SSA | `PlayResX`, `PlayResY`, optional layout resolution, style margins, style scale fields, `\pos`, `\org`, `\move`, rectangular/vector clips, drawing paths and selected size-related override tags |
| VobSub IDX/SUB | IDX `size`, `org`, `scale`, `align`, timestamp/filepos entries, SPU `SET_DAREA`, `SET_DSPXA` and 2-bit RLE bitmap data when scaling is required |

PGS behavior:

- when source/language active areas have different sizes, RemuxForge decodes, scales and re-encodes PGS object bitmaps while preserving palette indices;
- it does not use RGBA antialiasing or palette quantization;
- if a single display-set would overflow the output canvas but its bounding box fits, RemuxForge clamps only that display-set inside the canvas;
- if a display-set bounding box is larger than the output canvas, the track is left unchanged.

ASS/SSA behavior:

- coordinate rewrite happens in script space, not raw video pixel space;
- missing `PlayResX`/`PlayResY` falls back to the analyzed display/canvas size and is reported;
- `ScaledBorderAndShadow` is respected, with modern ASS/libass behavior used as the default when the field is absent;
- non-uniform scaling with rotation or shear override tags is treated as unsafe, because a simple coordinate rewrite cannot preserve the intended affine transform.

VobSub behavior:

- the `.idx` file is the primary extracted file and the `.sub` sidecar is kept in sync;
- RemuxForge rewrites each SUB block according to IDX file positions and then updates filepos entries;
- when scaling is required, DVD SPU top/bottom fields are decoded, scaled as 2-bit indexed bitmap data and re-encoded;
- unsupported SPU commands or invalid PES size updates leave the track unchanged.

Important processing order:

1. Frame-sync or Deep Analysis produces geometry.
2. Deep Analysis may cut/import subtitle timelines first.
3. Subtitle canvas rewrite runs after that subtitle timeline rewrite.
4. The rewritten subtitle file is validated before replacing the imported track path.

The rewrite is non-strict by default. Unsupported or unsafe cases fall back to the current subtitle track instead of failing the whole remux, and a warning is logged.

Typical command:

```bash
RemuxForge.Cli --mode remux -s "D:\Source" -l "D:\Lang" -t ita -d "D:\Out" -fs --subtitle-canvas-rewrite
```

## Audio Source Fill

Audio source fill replaces missing imported audio portions with an audio segment already present in the source file.

Required:

```bash
--audio-format flac
--audio-scope lang
--audio-source-fill-threshold-ms 100
--audio-source-fill-language ita
--audio-source-fill-modes start,end,insert-silence
```

| Mode | Applies when |
|------|--------------|
| `start` | Imported audio starts late |
| `end` | Imported audio ends early |
| `insert-silence` | Deep Analysis would insert silence |
