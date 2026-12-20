# Troubleshooting

Start from the **log** at the bottom of the window: it records every operation, with the reason of each error and warning. Messages in the lists, wizards and editors say what to fix next to the field or item they refer to.

## Setup

### A tool shows `[NOT FOUND]` in Settings ▸ Tool paths

Install it as described in [Deploy](Deploy#2-install-the-helper-tools), or pick its location with the folder button next to the field. As a service or in Docker, RemuxForge sees the `PATH` of that environment: a full path works everywhere. For MediaInfo, choose the **CLI** package (`[CLI NOT FOUND]` means the graphical app was selected).

### `[ERROR]` next to ffmpeg, or the libsoxr message

Press **[ Download ]** again on Windows and Linux, or install ffmpeg yourself (`brew install ffmpeg-full` on macOS). **Reduce from 24 to 16 bit** needs an ffmpeg built with libsoxr, as the downloaded one is.

### The WebUI does not open

1. Check that the program is running: at start-up it writes the address it listens on.
2. When port 5000 is taken, start it with `--port 5050` or `REMUXFORGE_PORT=5050`.
3. From another computer, open the port in the firewall, keeping it reachable from your local network only.

### macOS says the app is damaged or cannot be opened

Run `xattr -cr` on the app, or use **Open Anyway** in **Privacy & Security**, as described in [Deploy](Deploy#4-macos).

### `Error loading appsettings.json` or `Error saving appsettings.json`

RemuxForge needs write access to its data folder (see [Settings](Settings#data-and-environment)). In Docker, give the `/data` folder to the container user: `sudo chown -R 1000:1000 /path/to/config`.

### `RemuxForge could not start` (Desktop)

The reason appears below the message. Correct it and press **Retry**; a reinstall keeps your settings.

## Docker

- **The scan finds nothing:** paths are the ones inside the container. With `-v /mnt/tank/media:/media`, type `/media/Series`.
- **Permission denied when writing:** set `user:` to the UID and GID that own the media folders, and mount them writable.
- **No hardware acceleration or Vulkan:** pass the graphics card (`--gpus all` for NVIDIA, `--device /dev/dri:/dev/dri` for Intel and AMD).
- **The CLI image stops at once with a permission error on `/data/.remux-forge`:** with `--user`, mount a `/data` folder that this user can write.

Details are on the [Docker](Docker) page.

## Settings

### Vulkan unavailable

**Vision backend** Vulkan needs a Vulkan 1.2 driver: the current graphics driver on Windows, `libvulkan1` and the card driver on Linux, MoltenVK on macOS. CPU stays selected until the test passes.

### Hardware backend unavailable

The saved method no longer works with the current ffmpeg or driver: choose another one in **Hardware backend**.

## Remux

### No matched pairs

The **Matching pattern** must find the same episode ID in Source and Lang names. `S01E05` and `S01E5` give different IDs: align the names with [Advanced rename](Bulk-Rename) or adjust the pattern ([examples](Codec-and-Language-Reference#episode-matching-patterns)). Check **Include subfolders** too, and that the files are MKV, MP4, AVI or M2TS.

### `Several Source files for the same episode` or `Several files would write the same output`

The same episode exists twice on one side, for example `ep01.mp4` and `ep01.mkv`, or two files would produce the same `.mkv`. Move or rename one of them; the log lists the files in conflict.

### Episodes skipped with `No matching tracks`, or a language missing in the result

The Lang file has no track that fits the **Tracks** step. Open **Language MediaInfo** from the row menu and compare language and codec with **Languages to import** and **Audio codec** (`DTS` is the core, `DTS-HD MA` the lossless track). **FINAL RESULT** in the **Detail** panel shows what will be kept.

### `Interlaced video in …`: FrameSync and Deep Analysis only work on progressive video

Automatic sync compares frames and refuses interlaced video. Use **Simple mux** with the delay set by hand. The same message with `cannot be read with MediaInfo` means MediaInfo failed on that file: check it in **Settings ▸ Tool paths**.

### Automatic sync fails, or Deep Analysis coverage below the minimum

An episode that the constant delay check cannot resolve goes on to Deep Analysis, so the reason in the **Detail** panel is usually the Deep Analysis one.

- Different black bars, logos or burned-in captions: set **Source crop** and **Lang crop**.
- Scenes moved far apart: raise **Offset search radius** in [Settings](Settings#advanced-settings).
- Map almost complete: add the missing operations in the [EditMap editor](Remux-EditMap-Editor).
- Very dark or static episodes: use **Simple mux** and set the delay by hand.

### Audio out of sync after processing

- Off by the same amount throughout: correct the **Delay** of the episode.
- In sync at the start, drifting later: choose the right **Speed correction**, in the order *Source - Lang*.
- In sync in some scenes only: use **Automatic sync** and check the map in the [EditMap editor](Remux-EditMap-Editor).

### Silence at the start, at the end or in the inserts

Turn on **Fill gaps with Source audio**. See [Remux synchronization](Remux-Synchronization#fill-gaps-with-source-audio).

## Split

### The cut is a little before or after the requested point

The keyframe alignment moved it to the nearest keyframe so the video is copied. **Frame exact (re-encodes)** cuts on the exact frame, for the codecs listed in [Split wizard](Split-Wizard#cut-alignment). VC-1, other codecs and interlaced video can be cut only on keyframes.

### `Batch processing REQUIRES the same video codec and the same scan type in all files`

A source folder mixes codecs, or progressive and interlaced files. Split the files that differ from a separate folder, or one at a time.

### `The normalized source no longer matches the analysis`

A source that is not MKV gave different frames when it was remuxed again for the split. Run **Analyze selected** on the file and split it again.

### **Editor session temporary file missing**

The temporary MKV that the EditMap editor or the cut editor reads for a source that is not MKV was removed while the editor was open, for example by cleaning the temp folder. Close the editor and open it again.

### `Pattern sums to {N} but file has {M} chapters.`

The rows of **Custom chapter groups** must add up to the chapters of the file.

### Two parts with the same name, or a part that would overwrite its source

Add `{n}` or `{episode}` to the **Naming scheme**, or change the destination folder.

### Files marked **Exists, will be skipped**

Turn on **Overwrite existing files** in the **Destination** step to replace them.

### Join parts refuses a part

Every part needs the same tracks as the first, with the same codecs and formats: join parts of the same release. The container does not matter: MKV, MP4, AVI and M2TS parts can be mixed.

## Known limitations

These behaviors are known and accepted; the files are still written.

- **AAC audio in an M2TS that does not come from a Blu-ray** (for example written by ffmpeg) is read by MKVToolNix as E-AC-3, and the temporary MKV gets an audio track that cannot be decoded, without an error. Blu-ray M2TS files do not carry AAC, and a `.ts` file with the same audio is read correctly: remux such a file to MKV or TS with another tool first.
- **The interlaced flag of the video track** (`FlagInterlaced`) can be dropped by mkvmerge when it rewrites an MKV into an MKV. The picture is unchanged; set the flag again with **Metadata** if your player needs it.
- **Split of a TS or M2TS source**: the first part can lose the first AC-3 audio frame, which starts about 32 ms before the first video frame.
- **`mmco: unref short failure`** in the ffmpeg or player log, on parts cut from interlaced H.264: it comes from H.264 keyframes that are not IDR. The decoded frames are identical to the source, so the message can be ignored.
- **VobSub subtitles without an explicit end**: a subtitle that has no stop command stays on screen until the next subtitle starts, as in MKVToolNix and ffmpeg; the last one lasts the average gap between subtitles. When the source MKV limited its display time (for example MakeMKV caps it at 4.5 seconds), the cut parts can show it longer than the source did.

## Performance

- **Slow analysis:** turn on **Hardware acceleration** and the **Vulkan** vision backend in [Settings](Settings#advanced-settings); keep **Check for a constant delay first** on, so episodes with the same cuts skip the scene-by-scene analysis.
- **Slow processing:** **Keep original video** copies the video; **Process audio** set to **Lang only** converts the imported tracks alone, and **Only where needed** converts them only in the episodes that change them.

## Reporting a problem

Open an issue on the [GitHub repository](https://github.com/simonefil/RemuxForge/issues) with:

- the log, saved to a file with `REMUXFORGE_LOG_FILE=/path/to/remuxforge.log`;
- for a Remux episode, its report from **Copy** in the **Detail** panel;
- the MediaInfo of the files, from the row menu;
- the version, from **Help ▸ Info**.
