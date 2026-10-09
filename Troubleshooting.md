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

Details are on the [Docker](Docker) page.

## Settings

### Vulkan unavailable

**Vision backend** Vulkan needs a Vulkan 1.2 driver: the current graphics driver on Windows, `libvulkan1` and the card driver on Linux, MoltenVK on macOS. CPU stays selected until the test passes.

### Hardware backend unavailable

The saved method no longer works with the current ffmpeg or driver: choose another one in **Hardware backend**.

## Remux

### No matched pairs

The **Matching pattern** must find the same episode ID in Source and Lang names. `S01E05` and `S01E5` give different IDs: align the names with [Advanced rename](Bulk-Rename) or adjust the pattern ([examples](Codec-and-Language-Reference#episode-matching-patterns)). Check **Extensions** and **Include subfolders** too.

### Episodes skipped with `No matching tracks`, or a language missing in the result

The Lang file has no track that fits the **Tracks** step. Open **Language MediaInfo** from the row menu and compare language and codec with **Languages to import** and **Audio codec** (`DTS` is the core, `DTS-HD MA` the lossless track). **FINAL RESULT** in the **Detail** panel shows what will be kept.

### Automatic sync fails

A single delay fits only releases with the same cuts.

- Different cuts: use **Edit alignment**.
- Different black bars, logos or burned-in captions: set **Source crop** and **Lang crop**.
- Very dark or static episodes: set the delay by hand in the **Delay** window.

### Edit alignment coverage below the minimum

Set the crops when the pictures differ at the edges, raise **Offset search radius** in [Settings](Settings#advanced-settings) when scenes moved far apart, or complete the map in the [EditMap editor](Remux-EditMap-Editor).

### Audio out of sync after processing

- Off by the same amount throughout: correct the **Delay** of the episode.
- In sync at the start, drifting later: choose the right **Speed correction**, in the order *Source - Lang*.
- In sync in some scenes only: use **Edit alignment** and check the map in the [EditMap editor](Remux-EditMap-Editor).

### Silence at the start, at the end or in the inserts

Turn on **Fill gaps with Source audio**. See [Remux synchronization](Remux-Synchronization#fill-gaps-with-source-audio).

## Split

### The cut is a little before or after the requested point

The keyframe alignment moved it to the nearest keyframe so the video is copied. **Frame exact (re-encodes)** cuts on the exact frame, for HEVC, H.264 and MPEG-2.

### `Pattern sums to {N} but file has {M} chapters.`

The rows of **Custom chapter groups** must add up to the chapters of the file.

### Two parts with the same name, or a part that would overwrite its source

Add `{n}` or `{episode}` to the **Naming scheme**, or change the destination folder.

### Files marked **Exists, will be skipped**

Turn on **Overwrite existing files** in the **Destination** step to replace them.

### Join parts refuses a part

Every part needs the same tracks as the first, with the same codecs and formats: join parts of the same release.

## Performance

- **Slow analysis:** turn on **Hardware acceleration** and the **Vulkan** vision backend in [Settings](Settings#advanced-settings); use **Automatic sync** for releases with the same cuts.
- **Slow processing:** **Keep original video** copies the video, and **Process audio** set to **Lang only** converts the imported tracks alone.

## Reporting a problem

Open an issue on the [GitHub repository](https://github.com/simonefil/RemuxForge/issues) with:

- the log, saved to a file with `REMUXFORGE_LOG_FILE=/path/to/remuxforge.log`;
- for a Remux episode, its report from **Copy** in the **Detail** panel;
- the MediaInfo of the files, from the row menu;
- the version, from **Help ▸ Info**.
