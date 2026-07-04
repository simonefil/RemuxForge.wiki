# WebUI Guide

The WebUI is designed for interactive batch work. It can run locally on a desktop or on a headless server through a browser.

## Launch

```bash
RemuxForge.Web
```

Open:

```text
http://localhost:5000
```

Use the `Remux | Split | Metadata` switch at the top to select the workflow. The selected mode is remembered.

## Remux Workflow

1. Press `F2` to open configuration.
2. Set source, language and destination folders.
3. Set the target language code.
4. Configure source track retention and import filters.
5. Choose synchronization if needed.
6. Press `F5` to scan and match episodes.
7. Analyze selected episodes or all pending episodes when using frame-sync or Deep Analysis.
8. Process selected episodes or the full batch.

## Remux Shortcuts

| Key | Action |
|-----|--------|
| `F2` | Open configuration |
| `F5` | Scan folders and match episodes |
| `F6` | Analyze selected episode |
| `F7` | Analyze all pending episodes |
| `F8` | Skip/Unskip selected episode |
| `F9` | Merge selected episode |
| `F10` | Merge all analyzed episodes |
| `F12` | Request stop for current operation |
| `Enter` | Episode context menu |
| `Ctrl+Q` | Exit |

## Episode Context Menu

Right-click an episode or press `Enter`:

| Item | Purpose |
|------|---------|
| Delay | Edit manual delay for the selected episode |
| MediaInfo source | Show source file MediaInfo |
| MediaInfo language | Show language file MediaInfo |
| MediaInfo result | Show result file MediaInfo after merge |

## Remux Configuration Areas

| Area | Contents |
|------|----------|
| Folders | Source, language, destination, overwrite source, recursive search |
| Language and Tracks | Target language, audio codec, source audio/subtitle retention, audio-only/sub-only |
| Synchronization | Speed correction, frame-sync, Deep Analysis, subtitle canvas rewrite, manual delay, analysis crop |
| Matching | Regex pattern and file extensions |
| Audio post-processing | Format, scope, source fill, 24-bit to 16-bit, normalization |
| Video post-processing | Encoding profile |

`Subtitle canvas rewrite` is an explicit remux option for imported subtitles. It uses the geometry produced by Frame-sync or Deep Analysis to rewrite PGS, ASS/SSA and VobSub subtitle geometry when canvas/display resolution, crop or active area differs and the transformation is safe.

## Split Workflow

1. Switch to `Split`.
2. Press `F2` to configure source file/folder and cut mode.
3. Press `F5` to scan input.
4. Review calculated segments.
5. Press `F10` to split all prepared files.

## Split Shortcuts

| Key | Action |
|-----|--------|
| `F2` | Open Split configuration |
| `F5` | Scan input |
| `F10` | Split all prepared files |
| `F12` | Request stop for current operation |

## Metadata Workflow

1. Switch to `Metadata`.
2. Set the input file/folder, preset and output policy in the files panel header.
3. Enable recursive scan when subfolders should be included.
4. Press `F5` to scan `.mkv` files with MediaInfo.
5. Press `F4` on a selected scanned file when you need a one-off manual metadata edit outside the preset pipeline.
6. Press `F3` to create or edit a metadata preset.
7. Press `F6` to analyze the batch. Analysis evaluates the full rule pipeline and shows the simulated result without writing files.
8. Review the preview panel and open mapped MediaInfo details when needed.
9. Press `F9` to apply the selected file or `F10` to apply all analyzed files.
10. Press `Ctrl+L` to clear and return to path selection.

Bulk Rename is opened from Metadata mode with `F11`. It uses a floating window and its own Rename button because filename rename is separate from metadata analysis/apply.

## Metadata Shortcuts

| Key | Action |
|-----|--------|
| `F2` | Focus/open metadata path selection |
| `F3` | Open metadata preset editor |
| `F4` | Open manual metadata edit for the selected file |
| `F5` | Scan `.mkv` input |
| `F6` | Analyze metadata preset against scanned files |
| `F9` | Apply selected analyzed file |
| `F10` | Apply all analyzed files |
| `F11` | Open Bulk Rename window |
| `F12` | Request stop for current operation |
| `Ctrl+L` | Clear metadata state |

## Settings

| Menu | Purpose |
|------|---------|
| Tool paths | Configure MKVToolNix, ffmpeg, ffprobe, MediaInfo and temp folder |
| Audio | FLAC compression and AAC/Opus/AC-3 bitrate defaults |
| Encoding profiles | Add, edit or delete video encoding profiles |
| Advanced | Sync tuning, Deep Analysis tuning, timeouts and hardware acceleration |
| Theme | Select the WebUI theme |

Use [Troubleshooting](Troubleshooting) when scans, tool detection or analysis fail.
