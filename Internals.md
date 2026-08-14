# Internals

How the analysis and file operations actually work. This page is for understanding *why* RemuxForge behaves the way it does; nothing here is needed to use it.

Everything below is described from the implementation. Where a value is configurable it is named as it appears in [Settings Reference](Settings-Reference#advanced-settings).

## Split: how a cut is made

Frame-perfect cutting of an inter-frame codec is the least obvious operation in RemuxForge, because a segment that starts mid-GOP cannot simply be copied: the frames between the requested start and the next keyframe are predicted from frames outside the segment.

### Preparation, common to both paths

1. **Chapters** are read with `mkvextract`.
2. **Presentation timestamps** are extracted with `mkvextract <file> timestamps_v2 0:<temp>`, producing the per-frame PTS list. This comes from **Source raw** when set, otherwise from the input.
3. **Frame count** is counted with `ffprobe` and compared against the length of the PTS list. A mismatch aborts the job, because the two would no longer index the same frames.
4. **Duration** is read with `ffprobe -show_entries format=duration`.
5. Segments are built from the cut mode, then named from the template.
6. **Video parameters** are read with `ffprobe`: codec, pixel format, colour space, primaries, transfer, range. These are reused verbatim when a re-encode is needed.
7. If any segment's output path resolves to the input file, the job aborts before writing anything.

### Fast path

Selected when **Snap is not `off`** and Source raw is either unset or equal to the input. Boundaries have already been moved to keyframes, so nothing needs re-encoding.

The frame-rate mode (CFR or VFR) is detected first; if it cannot be determined the job stops rather than guessing. The cut is then `mkvmerge --split parts:<start>-<end>`.

There is one exception. **mkvmerge will not split FLAC audio together with the video**, so when a FLAC track is present the segment is built in two pieces: `mkvmerge` splits the video alone (`--no-audio --no-subtitles --no-chapters`), `ffmpeg` copies audio and subtitles for the same time range (`-map 0:a? -map 0:s? -c:a copy -c:s copy -vn -avoid_negative_ts make_zero`), and the two are muxed together.

### Slow path

Selected when **Snap is `off`** (frame-perfect), or when Source raw points at a different file. The raw video bitstream is extracted, and `ffprobe` produces a frame map of byte offset, size and keyframe flag for every frame.

**Timecodes.** A `timecode format v2` file is written for the segment, rebased so its first frame is time 0, with millisecond values taken from the source PTS list. This is what preserves VFR timing across the cut.

**If the segment starts on a keyframe**, the video bitstream is a plain byte-range copy from that frame's offset to the end of the last frame's data. No decoding at all.

**If it does not**, the segment is built in three pieces:

| Piece | How it is produced |
|---|---|
| **head** | frames from the requested start up to (not including) the next keyframe, re-encoded all-intra |
| **parameter sets** | the original SPS/PPS/VPS, extracted from the raw bitstream |
| **rest** | byte-range copy from that keyframe to the end of the segment |

Three details make this work:

- The head is **re-encoded from the original container**, not from an isolated raw fragment, so the decoder receives correct extradata and reference frames. The search for the previous keyframe determines how many frames are decoded and discarded before the range of interest.
- The search for the next keyframe is bounded (`KEYFRAME_LOOKAHEAD`, 500 frames). If none is found within the segment, the job fails rather than producing something wrong.
- The **original parameter sets are re-injected between head and rest**. After the re-encoded head the decoder holds the *new* encoder's parameter sets, which do not describe the untouched original frames that follow.

The re-encoded head is then probed: if it does not contain exactly the expected number of frames, the job fails.

**Assembly.** head + parameter sets + rest are concatenated into one bitstream, remuxed with `mkvmerge -o video.mkv --timestamps 0:timecodes.txt video.bs`, and the resulting frame count is checked against the expectation a second time. Audio and subtitles are copied for the time range with `ffmpeg` into a separate container, chapters are written to a `Simple`-format file rebased to the segment start (generic `Chapter N` names are renumbered), and a final `mkvmerge` combines video, AV and chapters.

If audio/subtitle extraction fails, the segment is muxed video-only with a warning rather than failing.

The slow path therefore decodes and re-encodes only the frames between the requested start and the next keyframe, and verifies the frame count twice along the way. It also extracts the full raw bitstream and builds a frame map for the whole file first, which the fast path does not do.

## Frame-sync: how the offset is found

Frame-sync produces a single constant offset by comparing the two videos visually. It runs in two phases.

### Phase 1: initial delay

Frames are sampled from the first **120 s of the source** and **180 s of the language** file (`FrameSync.SourceDurationSec`, `FrameSync.LangDurationSec`) and downscaled to `VideoSync.FrameWidth` × `FrameHeight` (320×240 by default). Scene cuts are detected, and the candidate offset that best aligns the cut signatures is selected by voting.

Frames are compared on **six descriptors**:

| Descriptor | Weight in the score | Threshold for a vote |
|---|---|---|
| SSIM | 0.23 | `VideoSync.SsimThreshold` … `SsimMaxThreshold` |
| Edge correlation | 0.22 | `FrameSync.MinEdgeCorrelation` |
| Block correlation | 0.17 | `FrameSync.MinBlockCorrelation` |
| Blur correlation | 0.16 | `FrameSync.MinBlurredCorrelation` |
| Motion correlation | 0.14 | `FrameSync.MinMotionCorrelation` |
| Perceptual hash | 0.08 | `FrameSync.MinHashSimilarity` |

Two of these are composites: the block score is 65% block correlation plus 35% edge-block correlation, and the hash score is 45% average hash plus 55% difference hash.

Each candidate carries both a **weighted score** and a **vote count**, the number of descriptors that individually passed their threshold (`MinDescriptorVotes`). A candidate can score well on average while failing most descriptors, and the vote count is what catches that.

SSIM has an upper bound as well as a lower one. A near-perfect SSIM between two frames sampled from different releases usually means both are black frames or a static card, which match equally well at any offset, so the descriptor is not counted as a vote.

### Phase 2: checkpoint verification

The initial delay is then tested at **`VideoSync.NumCheckPoints` points distributed through the file** (9 by default, evaluated on 4 threads). Each point independently produces an offset, or fails.

Valid offsets are grouped with a tolerance of `GroupingToleranceFrames` frame intervals, and the **largest coherent group** wins. The result is accepted only if at least `MinValidPoints` checkpoints agree.

This is the step that distinguishes a genuine constant offset from a match that happened to work at the start of the file. Checkpoints that drift from the initial value are penalised, and beyond `InitialCheckpointDriftRejectFrames` they are rejected outright.

**Confidence**, as reported in the detail panel, is derived from the agreement across this group.

### Audio cross-check

Independently of the visual path, a global audio fingerprint correlation can be run over the whole file (`FrameSync.AudioGlobalEnabled`, on by default) and compared with the visual answer. It exists to catch confident-but-wrong visual matches, and requires usable audio in both files.

### FPS normalisation

When the two files have different frame rates, sampling is normalised to a common target rate. When normalisation is disabled the real PTS values are used instead, which is reported in the log.

## Deep analysis: how the edit map is built

Deep analysis produces a **list of cut and insert operations** describing how the language release differs from the source, region by region. The pipeline uses SIFT and black-frame evidence; it does not mix in SSIM or MSE fallbacks. It treats a missing or ambiguous visual match as uncertainty, never as an edit by itself.

### Phase 1: adaptive PTS discovery

The source and language timelines are sampled on their real PTS. Black runs are indexed separately for later boundary refinement. A leading bootstrap compares a bounded opening region densely enough to establish the initial relationship without applying an all-pairs comparison to the whole episode.

Each requested pair is accepted only through SIFT feature correspondence and homography RANSAC. The backend is either OpenCV on CPU or `RemuxForge.Vulkan`; both feed the same temporal evidence model.

### Phase 2: global temporal evidence

The explicit source-to-language scale is applied before tracking. A banded global pass divides the source timeline into overlapping scheduling slices. For each slice it preserves every supported temporal mode, rather than collapsing the evidence to one winner. A slice can also be an explicit gap, and it records temporally ambiguous many-to-many support separately from strong support.

The global pass does not decide edit operations. It opens and merges **candidate regions** when support changes regime, becomes multimodal or ambiguous, contains a gap, loses monotone coverage, or black-run duration evidence disagrees. Slice size is a performance detail, not a minimum edit duration or a semantic boundary.

### Phase 3: local multi-regime resolution

Each merged candidate region is extracted once at full rate. Small regions use a dense pair matrix; larger ones use tiled, streaming bands derived from the global evidence, so neither the full episode nor its feature set has to remain resident.

Accepted SIFT pairs become strong only when they are reciprocal and temporally unique. Ambiguous pairs remain diagnostic evidence but cannot alone establish a new regime. The resolver then chooses one deterministic monotone path through the strong pairs and segments it into zero, one or more observable offset regimes.

A gap or a run of featureless frames is a dropout when the same regime is supported on both sides. A cut or insert requires distinct observable regimes before and after it. There is no fixed minimum duration: a short, persistent and observable edit is retained, while an unobservable intermediate regime is not invented. The same rules apply at EOF; an unresolved divergent tail is not converted into a speculative terminal edit.

### Phase 4: frame-level boundaries and EditMap validation

Every resolved local transition supplies an offset delta, which classifies the operation as a cut or insert and determines its duration. The initial boundary lies between the last strong frame of the preceding regime and the first strong frame of the following one. Compatible black runs may refine that boundary only after SIFT has established the regimes; otherwise the SIFT frame boundary is retained.

One local region may yield multiple operations. The completed map is replayed against the canonical temporal path: operation order, coordinates, positive durations and cumulative offset changes must reconstruct all strong evidence. Any contradiction rejects the map rather than applying a partial result or falling back to another alignment algorithm.

### Backend execution

CPU is the default SIFT backend. Vulkan keeps image normalization, Gaussian and Difference-of-Gaussians pyramids, keypoint detection and refinement, orientation assignment, descriptor generation, reciprocal matching and homography RANSAC on the compute device. Extraction and matching are batched and tiled so the same temporal pair plan is evaluated without requiring the whole episode to fit in VRAM.

Both backends produce the same kind of accepted frame pairs and use the same global-evidence, local-resolution, boundary and EditMap stages. Selecting Vulkan changes where SIFT/RANSAC runs; it does not enable a separate alignment algorithm.

### Why an audio format is required

When Language audio is imported, Deep analysis requires an audio format and a scope of `Lang` or `All` regardless of what the phases produce. The requirement is decided from the configuration before the batch starts, so it holds even for episodes whose analysis finds only a constant delay and no operations: every Language track in the batch is rendered.

Speed correction carries the same requirement, for the same reason. Both are timeline corrections that reach the audio samples. See [Remux Synchronization](Remux-Synchronization#audio-format-requirement).

## Speed correction: known ratio and visual offset

Speed correction never infers a playback ratio from CFR/VFR metadata, nominal frame rates, `default_duration`, audio or container duration. The ratio is selected explicitly by the user.

The UI offers the six directional conversions between 23.976, 25 and 29.97 fps. The CLI remains more general and accepts any positive decimal or fractional `--stretch-factor`.

Once the ratio is known, the CPU or Vulkan SIFT matcher compares time-sampled frames using their real PTS. The service validates that the requested scale has sufficient visual support and resolves the constant offset; it does not compare alternative ratios.

### How the factor is applied

The resolved ratio is converted into an FFmpeg `atempo` chain and rendered onto the imported Language audio tracks. A single `atempo` stage accepts a multiplier between **0.5 and 2.0**, so ratios outside that range are expressed as a chain of stages whose product is the required value. A ratio within `0.0001` of 1.0 is treated as identity and produces no filter. The video is not re-encoded.

This is why speed correction requires an audio format and a scope of `Lang` or `All` when Language audio is imported: the correction is a render, not a container-level flag.

### Why the ratio is explicit

Nominal frame rates do not establish playback speed reliably: VFR, bobbed video and soft telecine can expose different rates without requiring temporal stretching. Requiring an explicit direction avoids turning metadata differences into destructive audio changes.

## Audio processing: the order of operations

The order matters because peak normalization measures a signal that later steps would otherwise change.

### Per-track planning

Before any encoding, a plan is built for every audio track. The plan decides whether a track needs a render at all, and the reason appears verbatim in the detail panel's `AUDIO PROCESSING` section: a track already in the target format reports `already compatible with configured audio processing`, one excluded by the scope reports `outside generic audio scope`, and one with nothing to do reports `no render`.

The mandatory cases override the scope: a Deep analysis edit map or an active source fill forces a render regardless of whether a generic conversion was requested.

### The post-filter

Every render starts from a common filter chain:

- `aformat=sample_fmts=flt` normalises the internal working format to float.
- For AC-3, sample rate and channel layout are pinned to values the encoder accepts, resolved from the track's channel count.
- When **24bit to 16bit** is on, `aresample=resampler=soxr:precision=28:dither_method=shibata:osf=s16` performs the reduction.

### Where the downsample happens, and why

Without peak normalization, the dither is part of the single render pass that produces the output.

With peak normalization, the chain becomes two passes, and **the downsample is moved into the first pass**:

1. Render to a temporary PCM file, with the dither applied.
2. Measure the peak on that temporary file.
3. Encode from the temporary file to the final format, applying the gain.

The dither shapes the noise floor and alters the peak. Measuring before it would target a level that the finished file does not have, so the measurement is taken on a signal that already includes it.

### Measuring the peak

The temporary file is analysed with `ffmpeg -af astats=metadata=0:reset=0 -f null -`, and `Overall.Peak_level` is read from the output. The applied gain is `target_dB - measured_peak_dB`, and both values appear in the log.

Peak level is a sample maximum across the whole track. There is no dynamics processing and no LUFS target.

### Deep analysis edit maps

When an edit map is present, the same two-pass structure applies, with the edit map rendered into the temporary file first. The peak is therefore measured on the assembled timeline, after cuts and inserts, rather than on the original track.

### Source fill

Source fill concatenates a segment of the source track onto the imported track, and the two arrive with independent levels.

With peak normalization off, the concatenation is a single operation.

With it on, both tracks are **normalised before they are joined**:

1. Render the source track and the language track to separate temporary files.
2. Measure each peak independently and compute a gain for each.
3. Apply the two gains, then concatenate.

This is what removes the level step across the splice. A single gain computed on the joined file would take its peak from whichever half is louder, and leave the difference between the two halves in place.

For the plain case where the concatenation happens first, the peak is still measured after it, so the target applies to the finished track rather than to one of its parts.

### When nothing happens

A source fill that is configured but never triggers, because no gap exceeded the threshold, reports `source-fill configured, no fill above threshold`. The track is then handled as an ordinary conversion, or skipped entirely if no conversion was requested.

## Subtitle canvas rewrite

Imported subtitles carry their own coordinate space. When the donor's geometry differs from the output's, the coordinates have to be rewritten rather than the video rescaled.

### Where the geometry comes from

The transform is built from the geometry **Frame-sync or Deep analysis already produced**, including any manual analysis crop. No separate ffmpeg geometry probe is run. With neither analysis enabled there is no transform to build, so the option is ignored with a warning.

The transform is validated before use: if either active area has a non-positive dimension the rewrite is skipped.

### Per-track processing

Each supported track is processed independently:

1. If an earlier step already produced a temporary file for that track, most importantly the **Deep analysis subtitle timeline edit**, the rewrite starts from that file rather than from the original. Timeline edits therefore always precede canvas rewriting.
2. Otherwise the single track is extracted from the language file. The original container is never modified.
3. The format-specific rewriter produces a standalone, muxable file.
4. The output is **validated before it replaces the track**. Only then does the merge use it.

A failure at any step leaves the untransformed track in place and logs a warning. This is why the log matters here: a successful rewrite and a warned fallback produce the same output file list.

### What each format rewrites

| Format | Rewritten |
|---|---|
| **PGS / SUP** | PCS canvas size, object coordinates, object crop fields, WDS windows, and the ODS bitmap objects when scaling is required |
| **ASS / SSA** | `PlayResX`, `PlayResY`, optional layout resolution, style margins, style scale fields, `\pos`, `\org`, `\move`, rectangular and vector clips, drawing paths, and selected size-related override tags |
| **VobSub (IDX/SUB)** | IDX `size`, `org`, `scale`, `align`, timestamp/filepos entries, SPU `SET_DAREA`, `SET_DSPXA`, and the 2-bit RLE bitmap data when scaling is required |

**PGS.** When the active areas differ in size the object bitmaps are decoded, scaled and re-encoded with palette indices preserved; no RGBA antialiasing or palette quantization is used, because either would alter the colours the original palette defines. If a display-set would overflow the output canvas but its bounding box fits, that display-set alone is clamped. If a bounding box is genuinely larger than the canvas, the track is left unchanged.

**ASS/SSA.** The rewrite happens in script space rather than raw pixel space. Missing `PlayResX`/`PlayResY` falls back to the analysed display size and is reported. `ScaledBorderAndShadow` is honoured, defaulting to modern libass behaviour when absent. Non-uniform scaling combined with rotation or shear override tags is treated as unsafe and skipped: a coordinate rewrite cannot express the intended affine transform.

**VobSub.** The `.idx` is the primary file and the `.sub` sidecar is kept in step. Each SUB block is rewritten according to the IDX file positions, and filepos entries are updated afterwards. When scaling is required, DVD SPU top and bottom fields are decoded, scaled as 2-bit indexed bitmap data and re-encoded. Unsupported SPU commands or an invalid PES size update leave the track unchanged.

## Metadata: how the pipeline is evaluated

Metadata analysis is a simulation over an in-memory model, which is what makes the preview exact.

### The snapshot model

Every scanned file carries two models: the **original**, built from MediaInfo at scan time and never modified, and the **current**, which the rules operate on.

Each analysis run **starts by cloning the original over the current**. This is what makes repeated analysis deterministic: re-running `F6` after editing a rule produces the same result as running it on a freshly scanned file, with no accumulated state from the previous run.

Rules then execute in order, each seeing the state the previous ones left. This is the cumulative behaviour described in [Metadata Presets](Metadata-Presets#rule-order), and it is why:

- a token without a prefix reads the **current** value, as modified so far;
- `[original.*]` reads the untouched snapshot, regardless of what earlier rules did.

Disabled rules are skipped without evaluating their conditions.

### Change records

Each operation records a **change** with its before value, after value, the rule that produced it, and whether it requires a remux. The change list is the preview: the colour-coded diff and the hover-to-see-the-rule tooltip are both reading it.

Removed tracks are collected separately, so later rules do not operate on a track that an earlier rule has already dropped.

### Execution mode

After all rules have run, the execution mode is derived from the accumulated change list:

- If there are no changes: `NoOp`.
- If **any** change is marked as requiring a remux: `MkvMerge`. Track removal always is, and so are individual fields flagged in the field registry as not expressible through header edits.
- Otherwise: `CopyPropEdit` when the output policy writes to a separate folder, `PropEdit` when it overwrites in place.

A single remux-requiring change therefore promotes the whole file, which is why one `Remove track` rule changes the cost of a batch so sharply.

### Why the analysis goes stale

The execution mode depends on the output policy, and the change list depends on the preset and the input set. Changing any of them invalidates the computed result, so every analysed record is marked `Stale` rather than left showing a preview that no longer corresponds to the settings.

## Next

- [Split Mode](Split-Mode) · [Remux Synchronization](Remux-Synchronization) · [Metadata Presets](Metadata-Presets)
- [Settings Reference](Settings-Reference#advanced-settings): the parameters named above
- [Development](Development): project layout, for reading the source
