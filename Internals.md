# Internals

This page describes how RemuxForge's analysis and file operations work, and why they behave the way they do. It is background reading: the other pages cover everything needed to use the program.

The numbers are the built-in defaults. Where a value can be changed, the page names the setting.

## Split

### Analysis of the source

Every Split operation starts from one analysis of the source file. The analysis is cached in memory, keyed by full path, modification time and size, and kept up to a 256 MB budget with least-recently-used eviction. The same analysis serves three things: the plan preview, the cut editor and the execution.

A source that is not MKV (MP4, AVI, M2TS) is first remuxed with `mkvmerge` into a temporary MKV, with `--engage native_mpeg4` when the video is MPEG-4 Part 2, so that Video for Windows tracks become native ones. The analysis reads the temporary file, keeps only the results and deletes it. The cut editor holds its own temporary MKV for the whole session; the execution remuxes the source again, shares the editor's temporary file when one is open, and before writing checks that packet count and timestamps match the analysis. At most one temporary MKV exists per running job.

The analysis reads:

1. **Chapters**, with `mkvextract`, from the default edition. Only top-level chapters are read; other editions and nested chapters produce a warning. A file with ordered chapters is refused, because those chapters point into other segments and cannot be moved in time.
2. **Packet count**, by counting the `ffprobe` video packets.
3. **Presentation timestamps**, with `mkvextract timestamps_v2`. When that file contains one more line than there are packets, the extra line is the exact end of the video. Otherwise the end comes from the last packet's PTS plus its duration. As a last resort it comes from the container duration, with a warning.
4. **Keyframe flags**, from `ffprobe`, re-sorted into presentation order. For H.263 and MS-MPEG4 the container flags are not reliable (an AVI index can mark every packet as a keyframe), so the real intra frames are read with `ffprobe -skip_frame nokey`. For MPEG-2, the GOP header of each keyframe with leading B-frames says whether those frames decode on their own (`closed_gop`).
5. **Video parameters**: codec, pixel format, color space, primaries, transfer and range.
6. **Frame-rate mode**, CFR or VFR, and **scan type**, as reported by MediaInfo for the main video track. `Interlaced`, `MBAFF`, `PAFF` and `Mixed` are interlaced; `Progressive`, soft pulldown included, and a missing value are progressive. A scan type MediaInfo cannot read is an error.
7. **Tracks and subtitle events**, used by the plan and by the subtitle cut.

The plan is valid only when the packet count equals the number of timestamps. If they differ, frame indexes and byte offsets would no longer describe the same frames.

### Planning

Rule-based configurations (pattern, ranges, trim, split-at, one file per chapter, N chapters per episode) are turned into segments on the frame grid. A time is converted to the first frame at or after it. **Snap** (`before`, `after`, `nearest`) then moves segment starts to keyframes. When two segments share a boundary, it moves once for both. A move that would erase a segment is refused and reported. After snapping, chapters are re-selected from the final boundaries, and only then are output names rendered, so `{start}` is the real start.

The plan also records:

- whether each segment starts on a keyframe, and how many frames would need re-encoding (up to the next keyframe, searched within 500 frames);
- whether the segments cover the whole file (a partition) or only parts of it (an extraction);
- output name collisions, existing outputs, and any output that would overwrite the input.

### Cut-editor documents and montage

The cut editor and the Split wizard both work on a **document**: one source, identified by path, size and modification time, plus a list of outputs. Each output is an ordered list of **clips**, and each clip is a frame range `[start, end)` of that source. Every edit is a command applied to a copy of the document, for example:

- split, trim or move a clip;
- insert or append a range of the source;
- copy clips between outputs;
- merge outputs;
- remove a range of the result.

If a command is rejected, the document stays as it was. The result is checked for structural validity before it replaces the original.

Because clips are ranges of one source, an output can reorder sections, repeat a section, or assemble a montage from distant parts of the same file. A **projection** computes, for every clip, its position in the source and in the result, both in frames and in seconds, together with the result's chapters, file name and path. The editor's preview and the execution use that same projection.

### Fast path and re-encode path

The WebUI and the CLI run the same execution: rule-based configurations become a document (see above), and every clip chooses its path on its own. A clip uses the **fast path** when it starts on a keyframe and ends on a keyframe or at the end of the file. Otherwise it uses a **re-encode path**, which exists only for the codecs of the table below and never for interlaced video; elsewhere a clip off a keyframe makes the plan invalid. With Snap active, a frame-rate mode that MediaInfo does not report also makes the plan invalid.

| Codec | Re-encode path | Encoder and settings |
|---|---|---|
| H.264, H.265 | Bytes | x264 or x265, CRF and preset from the wizard (default CRF 14, `medium`), `keyint=1:bframes=0` |
| MPEG-2 | Bytes | mpeg2video, `-q:v` from the wizard (default 2), `-g 1 -bf 0` |
| Xvid/DivX (MPEG-4 ASP) | Packets | mpeg4, `-q:v` (default 2), `-bf 2` |
| DivX 3, MS-MPEG4v2, H.263 | Packets | msmpeg4, msmpeg4v2, h263 (h263p for non-standard sizes), `-q:v` (default 2), `-g 1`, source fourcc |
| AV1 | Packets | SVT-AV1, CRF (default 16) and preset (default 6), `-g 1` |
| VP9 | Packets | libvpx-vp9, CRF (default 15) with `-b:v 0` and cpu-used (default 2), `-g 1` |

Pixel format and color parameters are copied from the source in every case.

**Fast path.** `mkvmerge --split parts:<start>-<end>` cuts the segment and keeps the native timestamps. When the source contains FLAC audio, the video is split alone with `mkvmerge`, `ffmpeg` copies audio and subtitles for the same range, and the two are muxed together. This is needed because `mkvmerge` splits FLAC only on its own frame boundaries. On interlaced video a cut can fall on an open-GOP keyframe: the leading B-frames are kept in front of the keyframe when they decode on their own, or removed with a warning when they depend on the previous GOP.

**Bytes re-encode path.** This path works on the raw H.264, HEVC or MPEG-2 bitstream, extracted once per plan into the temp folder:

1. The raw video track is extracted. `ffprobe` builds a map with the byte position, size and keyframe flag of every frame.
2. A presentation-to-decode index map is built, so B-frame reordering is handled frame by frame.
3. If the clip **starts on a keyframe**, its frames are copied byte for byte.
4. If it **starts mid-GOP**, the frames up to the next keyframe (the *head*) are re-encoded as all-intra, with the settings of the table above. They are decoded from the original container, so the decoder has the correct extradata and references. Everything from that keyframe on is copied byte for byte.
5. If the last frames of a clip depend on a reference beyond the cut, as in a B-pyramid, those frames (the *tail*) are re-encoded the same way.
6. The **original parameter sets** (H.264 SPS/PPS with an access unit delimiter, HEVC VPS/SPS/PPS, or the MPEG-2 sequence header) are written in front of the copied frames. The copied frames then decode with their own parameters, even after a re-encoded head.
7. The pieces are concatenated and muxed with `mkvmerge --timestamps 0:timecodes.txt`.

**Packets re-encode path.** For MPEG-4 ASP, MS-MPEG4, H.263, AV1 and VP9, the head and, when needed, the tail are re-encoded with the same codec, and the body is copied packet by packet from the MKV source or its temporary MKV, selecting the packets by PTS. MPEG-4 ASP gets its VOL header repeated on every keyframe of the body (`dump_extra`); the Video for Windows codecs are written in AVI with the source fourcc and their body is rebased to zero. The pieces are appended with `mkvmerge` and muxed with the same timecode file.

The frame count is checked repeatedly: on the raw frame map, on the re-encoded head and tail, after muxing each clip, and on the finished output.

### VFR timing

On the re-encode path, each clip gets a `timecode format v2` file. It holds the clip's own source timestamps, rebased so the first frame is time 0. Variable frame rate therefore survives the cut exactly.

For document outputs, the finished file is checked once more. Its timestamps are extracted again, and every frame must sit at its projected position (`result start + source PTS - clip source start`) within one millisecond. The total duration must match the projection.

### Audio, subtitles and attachments

Each clip is cut with its audio. When an output has several clips, the clips are appended with `mkvmerge`. If FLAC is present, the FLAC tracks are joined separately with the ffmpeg concat demuxer, using the projected clip durations, and then put back in their original track order. The final mux restores each track's language, name and default/forced flags, and carries over the source's attachments and global tags.

Subtitles are cut by RemuxForge itself. SRT, ASS/SSA, PGS and VobSub tracks are extracted, their events are clipped and re-timed for each clip, and the results are written as standalone tracks:

- PGS events become self-contained display sets.
- VobSub entries get new SPU dates, PES timestamps and IDX entries. SPUs with several control sequences, color changes (`CHG_COLCON`) or no explicit stop are rewritten for each clip: the sequences before the cut merge into one, the later ones are re-timed, and every occurrence ends with an explicit stop. An output without events keeps the track with one empty SPU.
- Subtitle codecs that RemuxForge cannot clip are cut by `mkvmerge` on their packets in the outputs that are cut, and copied as they are in the outputs that are not.
- When an output is the unchanged full source, its subtitle tracks are copied as they are.

Secondary video tracks, such as an MJPEG cover, follow the clips like the audio.

Each output is assembled in a hidden `.remuxforge-split-…` folder next to its destination and moved into place with a rename only when it is complete. Before and after every output, the source is checked to confirm it has not changed. The status of each output is reported individually: done, skipped because it exists, failed, or cancelled. A failed output does not stop the others; the log lists the failed ones at the end.

### Chapters

Chapters are handled as nanosecond start times with their names and languages:

- **Cut**: a segment keeps the chapters that start inside it. They are rebased to zero, and each end time is truncated at the cut.
- **Montage**: each clip contributes the chapters of its own range, placed at the clip's position in the result. A repeated clip repeats its chapters.

The result is written as Matroska chapter XML with a single edition.

### Joining parts

**Join parts** concatenates complete files in order with `mkvmerge` append, without re-encoding. Parts that are not MKV are remuxed into temporary MKV files first. All parts must have the same track layout: the same number of tracks and, per track, the same type and codec, video dimensions, audio channels and sample rate, plus the bit depth for lossless audio. MPEG-4 ASP video is rewritten with `dump_extra` so that each part's VOL header precedes every keyframe; a different quantization between parts, or an unreadable VOL, is reported as a warning. Chapters are concatenated by shifting each part by the duration of the parts before it. When a part ends exactly where the next one has an opening chapter, the next part's chapter is used. The output is built in a temporary folder and moved into place after its track count and duration have been checked. Any `mkvmerge` warning fails the join. The proposed output name is the first part's name with suffixes such as `part1`, `cd1` or `disc1` removed.

## Shared geometry bootstrap

FrameSync and Deep Analysis first establish how the two pictures relate in space, and only then measure time. A different scan, crop, pixel aspect ratio or small shift is therefore measured as geometry, and the timing analysis starts from aligned pictures.

1. **Coded geometry.** `ffmpeg` reports coded size, SAR and DAR for both files.
2. **Active picture.** An explicit **Source crop** / **Lang crop** (`L:R:T:B`) is used when one is set. Otherwise 24 native-resolution frames spread across each file are analyzed:
   - frames that carry little picture information are discarded;
   - per-row and per-column luminance profiles locate stable black borders;
   - the median across frames defines the active rectangle.
3. **Secure matches.** Within the first three minutes, informative and non-repeating frames are sampled every 1.5 seconds and normalized to 512×512. SIFT features with homography RANSAC, on CPU/OpenCV or on Vulkan, are matched across every source and language sample.
4. **Transform.** Each accepted homography is reduced to an axis-aligned X/Y scale and translation, within plausible limits. Candidates are clustered, and at least five *independent* pairs must agree: no anchor frame is reused, and no pair is a near-duplicate. The median of the cluster is then refined by coordinate descent, maximizing a mix of luminance and gradient correlation over a tile grid.
5. **Common viewport.** The intersection of the two active pictures becomes the comparison area used by the temporal analysis. Its crop, scale and translation are stored with the result, and the subtitle canvas rewrite uses them later.

SIFT answers only the spatial question: which pixels show the same picture. Timing is measured afterwards with compact dHashes, at a much coarser spatial resolution.

## FrameSync

FrameSync measures **one constant offset**. It runs inside Automatic sync as the constant delay check (`--constant-delay-first` in the CLI), before Deep Analysis, and decides how each episode continues:

| Outcome | Episode |
|---|---|
| Accepted: enough agreeing checkpoints and enough confidence (below) | The offset becomes the delay. Deep Analysis does not run, and the record is marked as resolved with a constant delay |
| Not conclusive: checkpoints missing or in disagreement, unsupported initial candidate, video information unreadable, episode shorter than `FrameSync.MinDurationMs` (10 s), geometry rejected | Deep Analysis runs as usual; the FrameSync result stays in the record for the report |
| Operational error: an exception, such as an FFmpeg failure, or an invalid stretch factor | The episode ends in error and Deep Analysis does not run |

A cancellation between the two stages stops the episode before Deep Analysis starts.

After the bootstrap, it compares horizontal and vertical 64-bit dHashes, computed on the common viewport at each frame's real presentation timestamp.

### Initial candidate

When the source's first audio track has a defined language and the language file has an audio track in the same language, the audio supplies the first candidate. Normalized energy envelopes (16 kHz mono, 10 ms steps) are correlated:

- in three 20-second windows at 20%, 50% and 80% of the file;
- with a coarse search over ±120 seconds and then a fine search;
- with at least two windows agreeing within 60 ms.

The audio candidate goes straight to video verification. If it fails there, FrameSync runs the visual search below and verifies that result instead.

Without a shared audio track, the visual search is the starting point. Three 20-second source windows at 20%, 50% and 80% are compared against a ±60-second language corridor. Every pair of similar frames votes for its timestamp difference, and the densest 100 ms cluster wins. At least two windows must be measurable, and they must agree within 200 ms.

### Checkpoints and final offset

The candidate is verified at `VideoSync.NumCheckPoints` positions spread evenly through the file (9 by default). At each checkpoint, a 6-second source window is decoded at full frame rate against a language corridor of ±1 second around the candidate. A coarse scan and then a fine scan measure the best offset and the fraction of source frames it explains.

- A checkpoint that explains too few frames is left out, because it is unmeasurable.
- A well-supported checkpoint that finds a different offset rejects the result, because the two files do not share one constant relationship.
- At least `FrameSync.MinValidPoints` checkpoints (5) must be accepted, and they must agree within 100 ms of their median. That median is the final delay.
- **Confidence** is the mean explained fraction of the accepted checkpoints, and it must reach 0.35.

FrameSync computes these short checkpoint windows on the CPU, where they are fastest. The selected vision backend runs the SIFT bootstrap.

## Deep Analysis and the EditMap

Deep Analysis describes how the language release differs from the source as an **EditMap**: an ordered list of `CUT_SEGMENT` and `INSERT_SILENCE` operations, each scoped as head, body or tail, plus a stretch factor and a residual audio offset. Video is the primary measurement.

### Preparation

1. The selected hash backend is opened. The job stops if it is unavailable.
2. A **dHash viewport** is calibrated on two independent windows (around 400 s and 1200 s). The calibration searches zoom and vertical-shift variants of a central square and keeps the pair of viewports with the highest match rate.
3. The geometry bootstrap runs. Its affine projection replaces the language viewport only when the calibrated viewport explains at most half of the bootstrap's confirmed pairs **and** the projection explains strictly more of them.
4. Each file is decoded once, in presentation order and in parallel. Every frame yields two 64-bit dHashes, mean luminance, contrast, a 12×12 thumbnail and its real timestamp. A manual stretch factor is applied to the language timestamps.
5. Audio energy envelopes are extracted when audio tracks are available. They are optional evidence.

### Global offset scale

Every 160 ms of source, the source dHash is searched within a ±120-second language corridor (`DeepAnalysis.OffsetSearchRadiusMs`). An **anchor** is kept only when two conditions hold: its best match is close, and no temporally distinct candidate matches equally well. Repeated frames, scrolling credits and other ambiguous pictures therefore do not vote. Each anchor's offset is quantized to the language frame grid.

A single dynamic-programming pass then assigns every anchor to an offset state. It rewards agreement and charges a penalty for every change of state. Neighboring states within two frames are merged, and short excursions between compatible neighbours are absorbed. A final change at the end of the file is kept only when at least two anchors support it and the jump is at least 800 ms. The transitions between the resulting regimes become candidate cuts and inserts.

### Boundaries and durations

The composer refines the candidates in this order:

1. **Re-anchor.** The constant offset that best explains the whole file is located with a three-stage scan, and all offsets are shifted to it.
2. **Durations.** On each stable region between operations (at least 4 seconds), the offset is measured independently with coarse and fine scans. The difference between neighboring regions, quantized to whole language frames, is the operation's duration. Transitions of at most one frame are discarded and the scale is re-chained.
3. **Change point.** Within a window around each transition, the boundary is placed where the fewest frames are left unexplained. For small jumps, thumbnail distances break ties. The window widens while the best point touches its edge.
4. **Boundary rules.**
   - A nearby black run sets the boundary at its start. When several black runs compete, the one whose length best matches the jump wins, then the one that is silent in both audio tracks.
   - Inside a dark stretch, the boundary can move to the point where one audio track falls silent and the other does not.
   - For small jumps, a scene change can set the boundary.
   - Frames that exist only in the source push the boundary to the first frame that belongs to the new regime.
5. **Final measurement.** Offsets are re-measured on the decided boundaries, the map is re-anchored, and its coverage is measured.

When the two files share an audio language, the audio then measures a **residual constant offset** of the language audio relative to its video. It uses short, strongly correlated windows across every stable region, and they must agree within 20 ms. The result is stored in the EditMap and applied when the audio is rendered.

### Coverage

The finished map is accepted only when its operations keep enough of the file aligned. Every fifth source frame is compared with its mapped language frame (best of ±2 frames) using the cosine of their thumbnail gradients. The fraction of aligned samples must reach `DeepAnalysis.MinimumCoverage` (90% by default, adjustable as **Minimum Deep Analysis coverage** in **Advanced settings**). Inserted gaps and frames before the language file starts are left out of the count. This check validates the whole file.

### Output

`InitialDelayMs` is always 0. A leading offset of 40 ms or more becomes a head operation, and an end mismatch of 40 ms or more becomes a tail operation. The map, whether automatic or edited by hand in the EditMap editor, then drives the audio render, the subtitle timeline edit and the chapter mapping.

## Speed correction

Speed correction applies a **known** playback ratio, and only with Automatic sync (`-da` in the CLI). The user selects it from the Speed correction list in the wizard, which offers the twelve directional conversions between 23.976, 24, 25 and 29.97 fps. The CLI accepts any positive decimal or `a/b` fraction through `--stretch-factor`. The ratio always comes from that choice; RemuxForge never derives it from frame-rate metadata, because VFR, bobbed video and soft telecine can report different rates for material that plays at the same speed.

The ratio scales the language timestamps in both stages of Automatic sync:

- the constant delay check measures its audio candidate and its checkpoint windows with the ratio applied, so an accepted offset is constant in the source time domain, and the ratio is stored as the episode's stretch;
- Deep Analysis applies it to the language timestamps and stores it as the EditMap stretch factor.

The ratio is rendered onto the imported language audio as an FFmpeg `atempo` chain. One `atempo` stage covers 0.5 to 2.0, so larger changes are expressed as several stages whose product is the required tempo. A ratio within 0.0001 of 1.0 is the identity and produces no filter. Subtitles receive the same ratio through `mkvmerge --sync`. The video stream is copied unchanged.

## Audio processing

### The plan

Before anything is encoded, a plan is built for every audio track. The preview, the dry run and the real render all use the same planner. A track is rendered when any of these apply, in this order:

1. **Source fill has work** on it.
2. It is an imported language track and the EditMap has operations.
3. It is an imported language track and needs a stretch, a residual audio offset, or the mandatory conversion that Automatic sync requires with **Lang only** or **All**.
4. The generic conversion selected with **Process audio** (Lang only or All) and the target format calls for it.

With **Only where needed** (`--audio-scope needed`), the imported language tracks are left out of the generic conversion and of the mandatory one. Each one is still planned for every episode, and rule 1, 2 or 3 renders it when the episode has source-fill work, EditMap operations, a stretch or a residual audio offset. Otherwise it is copied unchanged and the log reports that it does not need rewriting in that episode.

The detail panel's `AUDIO PROCESSING` section shows the outcome for each track, for example `codec conversion`, `deep edit-map`, `mandatory Speed/Deep conversion`, `audio stretch materialized: factor F, ratio R, FFmpeg tempo T`, `already compatible with configured audio processing` or `source-fill configured, no fill above threshold`.

### Track origin

The plan records where each audio track starts relative to the video of its own file. A track copied directly keeps that origin through `mkvmerge`. A rendered track would otherwise start at zero, so RemuxForge writes the origin into the audio itself:

- On a plain render, a positive origin becomes leading silence (`adelay`) and a negative origin becomes a trim. Both are scaled by the stretch.
- On EditMap and source-fill renders, the gap before the first sample is a silence segment. Cuts are applied in the same native time domain, so a cut at the head removes that gap first and then decoded samples.

The effective delay (sync offset + batch delay + per-episode delay) is applied by `mkvmerge --sync` at mux time. A start fill or a stretched source-fill render applies it inside the render instead.

### Filters and order

Every render ends with a common post-filter:

- `aformat=sample_fmts=flt` sets a float working format;
- for AC-3, sample rate and channel layout are pinned to values the encoder accepts;
- **Fixed gain** adds `volume=<gain>dB`;
- **24-bit to 16-bit** adds `aresample=resampler=soxr:precision=28:dither_method=shibata:osf=s16`.

With **Peak normalization**, the render takes two passes:

1. The edit, fill and stretch work is rendered to a temporary 32-bit float WAV, without dither.
2. `ffmpeg -af astats=metadata=0:reset=0` measures `Overall.Peak_level`. The gain is `target - peak`, and it is logged.
3. The final encode applies `volume=<gain>dB` and then, when 24-bit to 16-bit is on, the soxr dither as the very last step.

The peak is therefore measured on the finished timeline, including cuts, inserts and fills, and the dither shapes the signal at its final level. The level control is a sample-peak target.

### Source fill

**Fill gaps with Source audio** builds the language track as one concatenation, taking the Source file as input 0 and the language file as input 1:

1. **Start**: when the effective audio delay exceeds the threshold, the first part comes from the Source.
2. **Language segments** follow between the EditMap operations.
3. **Inserted silences**: each `INSERT_SILENCE` longer than the threshold takes the matching Source interval, at that operation's gain. Head and tail inserts follow the **Start** and **End** switches; body inserts follow **Inserted silences**.
4. **End**: when the Source video runs longer than the rendered language timeline by more than the threshold, the last part comes from the Source.

The **Fill volume** (-12 to +12 dB) applies to the start and end fill, and is written into each filled insert when the EditMap is created, where the EditMap editor can change it per operation. The Source track is the audio track in the selected language with the highest bitrate. With peak normalization, the whole concatenation is measured once and one gain is applied, so the result reaches the target as a single track.

## Subtitle canvas rewrite

**Adapt subtitle canvas** rewrites imported subtitle coordinates so they fit the Source picture. The transform is built from the geometry that FrameSync or Deep Analysis measured: the canvas sizes, the crop (manual, then detected black borders), and the bootstrap's scale and translation. The option is available with **Automatic sync**, which measures that geometry. When the two canvases already line up, the track is left as it is.

Each imported PGS, ASS/SSA or VobSub track is processed on its own:

1. Its input is the output of the Deep Analysis subtitle timeline edit when there is one, otherwise the track extracted from the language file. Timeline edits therefore always come first.
2. The format-specific rewriter writes a new standalone file.
3. The file is validated and only then replaces the track in the merge.

If any step fails, the merge keeps the previous version of the track and the log records a warning.

| Format | Rewritten |
|---|---|
| **PGS / SUP** | PCS canvas, object positions and crop fields, WDS windows; when scaling is needed, the ODS bitmaps |
| **ASS / SSA** | `PlayResX`/`PlayResY` (set to the Source display size), existing layout resolution, style font size, scale, spacing, margins, outline and shadow, and the tags `\pos`, `\org`, `\move`, `\clip`/`\iclip`, drawings and size-related overrides |
| **VobSub (IDX/SUB)** | IDX `size`, `org`, `scale`, `align` and file positions; SPU `SET_DAREA`; when scaling is needed, the 2-bit RLE bitmaps |

Bitmaps are scaled in palette-index space: nearest neighbor when enlarging, a majority vote when reducing. The original palette and colors are kept exactly. A PGS display set that would overflow the output canvas is shifted by the smallest amount that fits. Missing ASS `PlayRes` falls back to the language display size. `ScaledBorderAndShadow` is honored, and treated as on when absent. A track that the transform cannot represent exactly is kept in its original form as a whole. Examples are ASS rotation or shear under non-uniform scaling, a PGS object larger than the canvas, and unusual VobSub SPU commands.

## Subtitle timeline edits

When Deep Analysis applies an EditMap with operations, imported SRT, ASS/SSA, PGS and VobSub subtitles are re-timed to match:

- A cut removes the cues inside it and moves later cues back. A cue that crosses a cut is trimmed to the junction.
- An insert moves later cues forward and extends a cue that spans it.
- PGS display sets and VobSub entries are moved as whole units.

Each result is validated with an ffmpeg demux. A track left without cues is dropped from the merge. Stretch and subtitle delay are then applied by `mkvmerge --sync`.

## Copy chapters from Lang

**Copy chapters from Lang** replaces the Source chapters with the language file's chapters, moved onto the output timeline with the same timing as the imported subtitles:

1. Chapters are read from the default edition. Ordered chapters stop the file with an error.
2. If Deep Analysis applied an EditMap, cuts move later chapters back, and a chapter inside a cut moves to the cut point. Inserts move later chapters forward.
3. The time is then `round(t × stretch) + subtitle delay`, which is the same model `mkvmerge --sync` uses.
4. Chapters past the end of the Source are dropped, and end times are clamped. Chapters mapped before zero collapse onto zero; the one in progress at the start is kept. A chapter moved onto a cut point is kept when no other chapter starts there.

The result is muxed as chapter XML and the Source chapters are left out. The log reports how many chapters were copied, moved to a junction, or dropped.

## Remux presets

A remux preset stores the reusable part of a configuration:

- the mux type (**Simple mux** or **Automatic sync**);
- the matching rules;
- the track rules (languages to import, codecs, Source tracks to keep, subtitle-only and audio-only);
- the synchronization settings: **Check for a constant delay first**, speed factor, delays and analysis crops;
- subtitle canvas and chapter options;
- audio processing and source fill;
- the encoding profile name.

Folders, the overwrite choice, and per-file track selections stay with the current job. Presets are saved in `appsettings.json` in the configuration folder. Names are unique, ignoring case. Saves and deletions are written to disk atomically, and the previous list is restored if writing fails.

Loading a preset asks for confirmation and keeps the current job's folders and output policy. It then re-applies the mux type, which resets the settings that do not fit that type: manual delays for Automatic sync, and crop, canvas, speed, the constant delay check and **Only where needed** for Simple mux. A preset saved without the constant delay check field loads with the check on. A preset saved with the earlier FrameSync mux type loads as **Automatic sync** with the check on; when it processed no audio, it takes **Only where needed** with its audio format, or FLAC when it had none. Track selection returns to **By rules**. **Advanced batch selection** groups tracks across every pair by side, type, language, codec, channels, flags and title, and turns the chosen groups into explicit per-pair track IDs. Those IDs belong to the files at hand, so presets are saved from the rule-based mode.

## Metadata pipeline

### Snapshot and evaluation

Each scanned file has two models. The **original** is built from MediaInfo, plus tags, attachments and chapters read with MKVToolNix. The **current** model is the one the rules change. Every analysis starts by copying the original over the current, so re-running analysis after editing a rule gives the same result as running it on a freshly scanned file.

Rules run in order, and each rule sees what the earlier ones left. A token without a prefix reads the current value; `[original.*]` reads the snapshot; `mi.*` reads raw MediaInfo fields. Disabled rules are skipped before their conditions are evaluated. When a rule fails on a file, that file is marked as an error and the other files carry on.

### Change records

Every effective change records its before value, its after value, the rule that made it, and whether it needs a remux. Changes that leave a value as it was are skipped. The change list is the preview. Removed tracks are kept in a separate list, so later rules, group comparisons and tag targets skip them.

### Execution modes

After the rules have run, the execution mode follows from the changes:

| Changes | Mode |
|---|---|
| None | `NoOp` |
| Any change that needs a remux: track removal or a track position | `MkvMerge`: remux first, then `mkvpropedit` on the result |
| Header-only changes, output to a separate folder | `CopyPropEdit`: copy the file, then `mkvpropedit` the copy |
| Header-only changes, overwrite in place | `PropEdit` |

When a remux overwrites the original, it writes a temporary file and replaces the original only after every step has succeeded. Track selectors and UIDs are remapped onto the remuxed file before `mkvpropedit` runs. Field edits, tags, attachments and chapters are all header edits.

### Track positions

A position request is keyed by the track's original selector (such as `track:a1`), so it always refers to the same track however others have moved. After every request, the order of that track type is rebuilt from the original order:

1. requested positions first;
2. positions beyond the track count at the end, in request order;
3. every other track in the remaining slots, in its original order.

Because the order is rebuilt from the original every time, the result is the same in whatever order the rules place tracks. Two requests for the same slot are reported as an error. A changed order is passed to `mkvmerge --track-order`.

### Chapter edits

Chapters are edited in the manual editor. At execution, RemuxForge re-reads the chapter XML from the file being written and applies the edit to that XML, matching each chapter by its `ChapterUID`:

- Only the start time and the first display name of a changed chapter are rewritten.
- Deleted atoms are removed together with their children.
- New atoms are added at the top level of their edition.
- Siblings are re-sorted by start time, except in ordered editions.

Everything the editor does not show is kept: other displays, flags, end times, edition flags, and the nanosecond precision of untouched starts. The result is written with `mkvpropedit --chapters`, or with `--chapters ""` when no chapter is left.

### Stale results

Any change to the preset or to the runtime options (source, output folder, output policy and so on) marks every analyzed record as `Stale`, so a preview always matches the current settings.

## AI preset generation

The Metadata AI wizard asks an OpenAI model to write a metadata preset for the loaded files. It uses the OpenAI Responses API, either with a ChatGPT account (sign-in with PKCE through a loopback redirect) or with an API key. The list of models comes from the account. Credential storage and the consent dialog are described in [Settings](Settings#ai).

### What the model receives

- **Instructions**, generated from the code's own registries: the preset schema, every operation and operator, the template functions, the field catalog with its editable, clearable and remux flags and allowed values, the tag catalog, and examples.
- **The request** together with an overview of the files: the file count, track counts per type, and the most frequent values (up to 15) of each primary field, plus tag names. The overview is built from each file's original snapshot.
- **Answers to its own queries.** Through the `query_files` tool, the model reads rows or distinct values of any visible field (paths included) and tags, filtered with the same conditions a preset uses. Each query returns up to 200 rows.

Only metadata leaves the machine. Requests are sent with `store: false`.

### The loop

Each round sends the full conversation, including the model's earlier reasoning items, and runs every tool call it returns:

1. `query_files` answers with data.
2. `submit_preset` loads the JSON through the same loader and validation used for presets on disk. A valid preset ends the loop. An invalid one returns its errors, and the model corrects them in the next round.
3. A reply with no tool call is answered with a reminder to submit a preset.

The loop runs for up to 20 rounds by default (configurable from 1 to 50). The wizard then previews the preset by analyzing fresh copies of every record, and the user saves it, applies it, or both.

## Vision backend

**Settings ▸ Advanced settings ▸ Vision backend** selects **CPU** or **Vulkan** for visual compute:

| Work | Backend |
|---|---|
| SIFT feature matching and RANSAC in the geometry bootstrap | Selected backend (OpenCV on CPU, or the RemuxForge Vulkan pipelines) |
| Deep Analysis dHash extraction, duration scans and coverage anchoring | Selected backend |
| FrameSync checkpoint and search windows, Deep viewport calibration | CPU |

Selecting Vulkan runs a probe that creates a device and the SIFT pipeline, and the dialog shows the device name. A job uses exactly the backend that is configured: an unavailable backend stops the analysis with an error. The Vulkan shaders are compiled at build time, and each one is checked against its manifest hash when it is loaded (see [Development](Development)).

## Hardware acceleration

**Hardware acceleration** in Advanced settings applies to FFmpeg **decoding** during analysis. Turning it on probes `ffmpeg -hwaccels` and test-initializes each method, and offers the working ones as **Hardware backend**. The selected method is passed as `-hwaccel <method>`.

Single-frame and segment extraction retry in software when a hardware decode fails, and log the fallback once. The full-length signal decodes used by Deep Analysis and FrameSync run with the configured method throughout. Encoding settings are separate: they come from the encoding profile.

## Next

- [Home](Home)
- [Troubleshooting](Troubleshooting)
- [Development](Development)
- [CLI](CLI)
