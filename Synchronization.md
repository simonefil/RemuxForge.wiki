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

Use subtitle canvas rewrite when importing bitmap subtitles from a language release whose video geometry differs from the source/output video, for example 16:9 pillarboxed language video imported into a 4:3 source.

```bash
--subtitle-canvas-rewrite
```

The option is explicit and disabled by default. In the current implementation it applies only to imported PGS subtitles.

Important behavior:

- it uses geometry already produced by Frame-sync or Deep Analysis;
- it does not run a separate ffmpeg geometry fallback;
- it does not scale or decode subtitle bitmaps;
- it rewrites PGS canvas size, object coordinates and window definitions when the active area fits the output canvas;
- if a single display-set would overflow the output canvas but its bounding box fits, RemuxForge clamps only that display-set inside the canvas;
- if the transformation is unsafe, the subtitle track is left unchanged and a warning is logged.

Typical command:

```bash
RemuxForge.Cli --mode remux -s "D:\Source" -l "D:\Lang" -t ita -d "D:\Out" -fs --subtitle-canvas-rewrite
```

If Deep Analysis has already cut PGS subtitles according to an edit map, canvas rewrite runs after that subtitle timeline rewrite.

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
