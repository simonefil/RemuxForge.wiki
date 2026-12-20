# Remux synchronization

Two releases of the same episode often differ in timing: a distributor logo at the start, a PAL transfer that runs 4% fast, or a TV cut with a scene missing in the middle. Synchronization is the part of Remux that lines the imported audio and subtitles up with the Source video.

The fields themselves are listed in [Remux wizard](Remux-Wizard). To edit an analysis result by hand, use the [EditMap editor](Remux-EditMap-Editor).

## Choosing the mux type

The first step of the wizard, **Preset and mux type**, offers two cards.

| Card | Use it when | What happens |
|---|---|---|
| **Simple mux** | The releases already line up, or you know the exact offset | Tracks are combined as they are. In **Synchronization** you enter an **Audio delay** and a **Subtitle delay** in milliseconds. |
| **Automatic sync** | The releases differ by a constant offset, or have different edits: cut or added scenes, different openings, endings or previews | Each episode is aligned on its own. With **Check for a constant delay first**, FrameSync looks for a single delay; an episode with a different edit goes on to Deep Analysis, which compares the versions scene by scene and rebuilds the alignment of audio and subtitles. |

**Automatic sync** measures the delay itself, so its Synchronization step shows the analysis options in place of the manual delay fields. You can still fine-tune each episode afterwards with the **Delay** dialog.

Start with **Simple mux** when you expect the releases to match, check the result, and switch to **Automatic sync** when you see a real problem.

**Automatic sync** compares frames, so it works only on progressive video. A Source or Lang video that MediaInfo reports as interlaced (`Interlaced`, `MBAFF`, `PAFF` or `Mixed`) puts the episode in error with the reason; a DVD with soft pulldown, reported as `Progressive`, is progressive, and so is a video without a declared scan type. **Simple mux** copies any video as it is. Automatic sync needs MediaInfo: without it the batch does not start, and a file whose scan type cannot be read goes in error.

## Check for a constant delay first

**Check for a constant delay first** is on when you choose **Automatic sync**. For each episode, FrameSync measures the delay at nine points of the episode before any scene-by-scene analysis:

- **constant delay found**: the delay is applied to audio and subtitles, and the episode needs no EditMap;
- **no constant delay**: the points disagree, or the pictures cannot be compared reliably; the log records the reason and the episode goes on to Deep Analysis;
- **FrameSync error**, for example FFmpeg failing: the episode goes in error and Deep Analysis does not start.

Episodes with the same edit skip the slower scene-by-scene analysis, and one season can mix both kinds. The Deep column of the workspace shows *constant delay* for the episodes resolved this way. Turned off, every episode goes straight to Deep Analysis.

## Speed correction

Some releases play at a different speed. The classic case is a 25 fps PAL transfer against a 23.976 fps film or NTSC release: the error grows steadily through the episode, until the audio is seconds off by the end.

**Speed correction** is available with **Automatic sync**. The dropdown offers **None, same speed** and twelve conversions between 23.976, 24, 25 and 29.97 frames per second, written as Source rate and Lang rate:

| Source | Lang |
|---|---|
| 23.976 | 24, 25 or 29.97 |
| 24 | 23.976, 25 or 29.97 |
| 25 | 23.976, 24 or 29.97 |
| 29.97 | 23.976, 24 or 25 |

You choose the conversion; RemuxForge applies it to the Lang timeline while measuring. The constant delay check verifies the nine points with the stretch applied; Deep Analysis builds the scene-by-scene alignment at that speed.

The conversion is applied to the imported audio, which is re-encoded at the new length, and to the subtitle timing. The video is untouched.

A custom factor, such as a fraction for an unusual transfer, can be set on the command line; see [CLI](CLI).

## How the constant delay check works

FrameSync answers a single question: by how much is the Lang video shifted relative to the Source?

1. **It aligns the pictures first.** The two releases may differ in resolution, black bars or a small shift. RemuxForge detects the black borders, matches distinctive details between frames, and works out which area of each picture shows the same image. It compares only that common area, so a different framing never looks like a different timing.
2. **It finds a first estimate.** When both files have an audio track in the same language, the sound gives a quick first estimate. Otherwise matching frames from several points of the episode vote for the offset.
3. **It verifies the estimate on the video.** At nine points spread across the episode, it compares a few seconds of frames at full frame rate. Every point that can be measured must agree on the same offset, and at least five must be measurable. The median becomes the delay, and the average agreement becomes the confidence.

An estimate from the audio is accepted only after the frames confirm it. When the required delay changes part-way through the episode, the points disagree and the episode goes on to Deep Analysis.

## How Deep Analysis works

Deep Analysis builds an **EditMap**: a list of operations that turns the Lang timeline into the Source timeline.

| Operation | Meaning |
|---|---|
| **Cut** | Material that exists in the Lang release and not in the Source is removed from the imported tracks |
| **Insert** | Material that exists in the Source and not in the Lang release gets a gap in the imported tracks, filled with silence or with Source audio |

To build it, RemuxForge:

1. aligns the two pictures, in the same way as FrameSync;
2. decodes both videos completely, and computes a compact fingerprint of every frame;
3. finds the points where a Source frame matches exactly one Lang frame, and follows how the offset between the two changes along the episode;
4. turns every change of offset into a Cut or an Insert, then places each boundary on the exact frame, using black frames, scene changes and frames that exist in only one release;
5. measures how much of the episode the finished map explains, and accepts it only above the minimum coverage (90% by default).

When both files share an audio language, the audio helps choose the exact point inside a black transition and corrects any small constant offset of the imported audio.

Deep Analysis reads every frame of both videos, so it takes longer than the constant delay check.

Every analyzed episode can be reviewed and adjusted in the timeline: the detail panel button **Change EditMap** opens the [EditMap editor](Remux-EditMap-Editor), where you can add, move and resize Cuts and Inserts and apply the corrected map. An episode resolved with a constant delay opens with that delay and no operations.

## The audio format requirement

Automatic sync can change the length and the timeline of the imported audio, so it always needs an audio format. In the **Processing** step:

- **Process audio** must be **Only where needed**, **Lang only** or **All**;
- **Audio format** must be chosen: FLAC or LPCM keep the original quality, while AAC, Opus and AC3 take less space.

**Only where needed** exists only with Automatic sync, and the wizard proposes it when you choose that card. It converts the Lang audio only in the episodes where it has to be rewritten: an EditMap with operations, a residual audio offset, speed correction, or gaps filled with Source audio. In the other episodes, typically those resolved with a constant delay, the imported audio goes into the result unchanged. **Lang only** converts the imported audio of every episode.

**Fill gaps with Source audio** works on the audio too, so with **Simple mux** it needs **Lang only** or **All** and a format.

## Analysis crop

Automatic sync compares pictures, and finds the useful area of each picture on its own. **Source crop** and **Lang crop** let you tell it which edges to ignore while comparing frames: **Left**, **Right**, **Top** and **Bottom**, in pixels of the original frame.

Use them for edges that the automatic detection cannot judge reliably, such as a burnt-in logo, unstable overscan, or a border that is not black. With every value at 0, RemuxForge detects the edges itself.

The crop affects only the comparison: the output video keeps its full picture.

## Adapt subtitle canvas

Image and styled subtitles carry their own coordinates. Subtitles made for a 4K release, or for a version with different black bars, end up in the wrong place on a 1080p Source.

**Adapt subtitle canvas** moves and resizes the imported PGS, ASS/SSA and VobSub subtitles to fit the Source picture. It uses the geometry that Automatic sync measured, so it is available with that mux type. Each adapted track is checked before use. When a track cannot be adapted exactly, the original track is used and the log records why.

## Fill gaps with Source audio

The imported audio can cover less than the video: it starts late, ends early, or Deep Analysis inserts gaps where the Source has extra scenes. **Fill gaps with Source audio** fills those parts with the audio of the same scene taken from the Source, so the result has no silences. The fields are described in [Remux wizard](Remux-Wizard#5-processing).

A threshold of a few hundred milliseconds fills real holes and leaves tiny gaps alone. In the EditMap editor, each filled Insert shows its own gain, which can be changed per operation.

## Per-episode delay

Right-click an episode and choose **Delay** to adjust that episode alone. The dialog shows the **Auto sync offset** measured by the analysis and two additional values, **Audio delay** and **Sub delay**, in milliseconds. The line **Effective delay** shows the total that is applied.

Positive values delay the tracks; negative values move them earlier. Use this to nudge one episode that came out a few frames off, without changing the rest of the batch.

## Analysis settings

**Settings ▸ Advanced settings** has an **Analysis** section with options that apply to every analysis:

- **Hardware acceleration** and **Hardware backend** decode the video with the GPU during analysis;
- **Vision backend** runs the picture matching and frame fingerprints on the CPU or on a Vulkan GPU;
- **Offset search radius** sets how far Deep Analysis searches for matching frames;
- **Minimum Deep Analysis coverage** sets how much of the episode an EditMap must explain;
- **Per-episode Deep Analysis diagnostics** writes a detailed report for each analyzed episode.

See [Settings](Settings) for the details.

For deeper investigation, the command line can also write FrameSync and Deep Analysis diagnostics; see [CLI](CLI).

## Next

- [Remux wizard](Remux-Wizard)
- [Remux workspace](Remux-Workspace)
- [EditMap editor](Remux-EditMap-Editor)
- [Internals](Internals)
- [Troubleshooting](Troubleshooting)
