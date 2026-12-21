# Quick start

Three short walkthroughs, one for each of the main tools: Remux, Split and Metadata. Each one takes you from an empty screen to finished files with the default settings. The other pages of this wiki explain every option in detail.

Before you start, RemuxForge is running and **Settings ▸ Tool paths** shows `[OK]` for every tool: see [Deploy](Deploy).

RemuxForge opens on the home screen, with one card per tool. Click a card to open it; click **RemuxForge** in the top left corner to return to the home screen.

![RemuxForge home](images/home-cards.png)

## Remux: add a dub or subtitles from another release

You have the release you want to keep (**Source**) and a second release of the same episodes with the audio or subtitles you want (**Lang**). RemuxForge copies the chosen tracks from Lang into Source.

1. Open the **Remux** card, then press **Configure remux**. A guided window opens with six steps on the left.
2. **Preset and mux type**: pick **Simple mux** when both releases are already in sync. Pick **Automatic sync** when the dub may start a little early or late, or has scenes cut or added; RemuxForge finds the offset by itself.
3. Press **Next**. In **Files and matching**, choose **Source file or folder** and **Lang file or folder** with **Browse**. A folder works for a whole season.
4. Press **Next**: RemuxForge reads the files and lists the pairs it found, Source next to Lang. Check that each episode has its partner.
5. In **Tracks**, choose **Languages to import**, for example Italian. Leave the other fields empty to keep every Source track.
6. Press **Next** through **Synchronization** and **Processing**: the defaults are fine. With **Automatic sync**, **Processing** also asks for an **Audio format**, for example FLAC.
7. In **Output and summary**, choose a **Destination folder**, check the summary and press **Confirm and scan**.
8. The episode list fills in. Press **Analyze all** (`F7`), then click an episode and read **FINAL RESULT** in the **Detail** panel on the right: it lists the tracks of the finished file.
9. Press **Process all** (`F10`). The new files appear in the destination folder.

More: [Remux wizard](Remux-Wizard) · [Remux workspace](Remux-Workspace) · [Remux synchronization](Remux-Synchronization)

## Split: cut a disc into episodes

You have one long video file, for example a disc with four episodes, and want one file per episode. The source can be MKV, MP4, AVI or M2TS; the episodes are always written as MKV.

1. Open the **Split** card, then press **Configure split**.
2. **Source**: choose the file with **Browse**.
3. **Cut**: pick how to split. **Episodes of N chapters** suits most discs: enter how many chapters make one episode. **Cut at set points** lets you type the times where each new episode begins.
4. **File names**: type a naming scheme such as `Show.S01E{episode:02}` and set **Start numbering at** to the first episode number. **Name preview** shows the result.
5. **Destination**: choose a folder, or leave it empty to save next to the source.
6. **Summary**: press **Prepare and review**. RemuxForge prepares a cut plan for each file.
7. When a plan needs your attention, the review opens: click each file to see its parts, then press **Continue to the file list**.
8. Press **Split all** (`F10`).

More: [Split wizard](Split-Wizard) · [Plan review and workspace](Split-Workspace) · [Cut editor](Split-Cut-Editor)

## Metadata: fix titles, languages and flags across a library

1. Open the **Metadata** card. Choose the **Input** folder with its folder button, tick **Subfolders** for a library organized in folders, and choose **Output**: **Overwrite** edits the files where they are.
2. Press **Scan input** (`F5`). Every MKV appears with its tracks.
3. Choose what to change:
   - pick a saved preset in the preset list, or press **Load preset...** (`F3`) to create one;
   - or press **Create preset with AI** and describe the change in your own words (it needs **Settings ▸ AI**).
4. Press **Analyze** (`F6`). The **Changes** column shows how many edits each file receives; open a file's **Simulation detail** to see every value before and after.
5. Press **Apply selected** (`F9`) on one file and check it. Then press **Apply all** (`F10`).

To rename the files themselves, use the [Rename](Bulk-Rename) card.

More: [Metadata workspace](Metadata-Workspace) · [Preset editor](Metadata-Presets) · [Create preset with AI](Metadata-AI-Preset)

## Other tools

- [Video→MKV](Video-to-MKV): turn MP4, AVI and TS files into MKV
- [Track extraction](Track-Extraction): save audio and subtitles as separate files
- [Add tracks](Add-Tracks): add a subtitle or audio file to each episode
- [Rename](Bulk-Rename): rename files in bulk, also after the episodes of a series and into one folder per season
- [AI subtitle translation](Subtitle-Translation): translate the subtitles of a series
- [Project](Project): take a series from the starting files to the final files in one path

## Next

- [Interface overview](Interface-Overview): home, menus, shortcuts and shared controls
- [Settings](Settings): tools, audio defaults, encoding profiles, AI
