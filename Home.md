# ![icon](images/icon-48.png) RemuxForge wiki

RemuxForge prepares MKV files for your library. The home screen shows one card per tool:

- **Remux** adds the dub or the subtitles of another release to the release you keep, and lines them up even when the two versions have different speeds or different cuts.
- **Split** cuts a file into episodes or parts, trims it, or joins parts into one file. Audio, subtitles and chapters follow every cut, and variable frame rate timing is preserved.
- **Metadata** sets titles, languages, flags and tags across a whole library with reusable presets, fills titles, synopsis, IDs and covers from TheTVDB or TMDB, edits single files by hand, chapters included. You see every change before it is written.
- **Video→MKV** turns MP4, AVI and TS files into MKV with the same tracks, without re-encoding.
- **Track extraction** saves audio and subtitle tracks of MKV, MP4, AVI and TS files as separate files.
- **Add tracks** adds an external audio or subtitle file to each video of a list, without re-encoding.
- **Rename** renames video files in bulk with a stack of methods, names from TheTVDB or TMDB and technical data such as resolution and codecs, and can sort them into folders. You see every new name before anything is renamed.
- **AI subtitle translation** translates SRT, ASS and SSA subtitles of a series with a shared glossary, then lets you review every line.
- **Project** takes a series (or a movie) from the starting files to the final file in one path: it matches the episodes, synchronizes the audio and subtitles of another edition, translates subtitles with AI, writes the catalog metadata and gives the files their final name.

RemuxForge runs as a desktop app on Windows and macOS, as a WebUI in your browser, in Docker, and from the command line. Desktop and WebUI share the same interface, which this wiki describes.

![RemuxForge home](images/home-cards.png)

## Start here

1. [Deploy](Deploy): download, install the helper tools, first start.
2. [Quick start](Quick-Start): one short job in each of the main tools.
3. [Interface overview](Interface-Overview): home, cards, menus, shortcuts.

## Find a task

| I want to | Page |
|---|---|
| Install RemuxForge | [Deploy](Deploy) |
| Run it on a server or NAS | [Docker](Docker) |
| Add a dub or subtitles from another release | [Remux wizard](Remux-Wizard) |
| Analyze, check and write a Remux batch | [Remux workspace](Remux-Workspace) |
| Choose between Simple mux and Automatic sync | [Remux synchronization](Remux-Synchronization) |
| Fix the alignment of one episode by hand | [EditMap editor](Remux-EditMap-Editor) |
| Cut a disc into episodes, or trim an intro | [Split wizard](Split-Wizard) |
| Review the cut plans and create the files | [Plan review and workspace](Split-Workspace) |
| Build the parts of a file by hand | [Cut editor](Split-Cut-Editor) |
| Split a file at a point, remove an intro, move a cut, step by step | [Cut editor: step by step](Split-Cut-Editor-How-To) |
| Join a film split across two discs | [Join parts](Split-Join-Parts) |
| Fix titles, languages and flags across a library | [Metadata workspace](Metadata-Workspace) |
| Write the rules of a metadata batch | [Preset editor](Metadata-Presets) |
| Have a preset written from a description | [Create preset with AI](Metadata-AI-Preset) |
| Edit one file by hand, chapters included | [Manual edit](Metadata-Manual-Edit) |
| Write episode titles, synopsis and cover from TheTVDB or TMDB | [Match with TVDB / TMDB](Metadata-TVDB-TMDB) |
| Rename a folder of files, also after the episodes of a series | [Rename](Bulk-Rename) |
| Turn MP4, AVI or TS files into MKV | [Video→MKV](Video-to-MKV) |
| Save the audio or subtitles of a video as separate files | [Track extraction](Track-Extraction) |
| Add a subtitle or audio file to each episode | [Add tracks](Add-Tracks) |
| Translate the subtitles of a series with AI | [AI subtitle translation](Subtitle-Translation) |
| Build and approve the glossary of a translation | [Translation glossary](Subtitle-Translation-Glossary) |
| Translate, review and export the subtitles | [Translation and review](Subtitle-Translation-Review) |
| Take a whole season from the starting files to the final files in one path | [Project](Project) |
| Change tools, audio quality, encoding profiles, AI, TheTVDB and TMDB keys, notifications | [Settings](Settings) |
| Script RemuxForge | [CLI](CLI) |
| Look up a language code, a codec name, a field | [Codec and language reference](Codec-and-Language-Reference) · [Metadata reference](Metadata-Reference) |
| Solve a problem | [Troubleshooting](Troubleshooting) |
| Learn how the analysis works, or build from source | [Internals](Internals) · [Development](Development) |

## How Remux, Split and Metadata work

```
Configure (F2)  →  Scan (F5)  →  Analyze  →  Process
```

The wizard collects your choices, the scan lists the files, and the analysis shows what will happen to each one. Files are written only when you start processing, so every result can be checked first.

Video→MKV, Track extraction and Add tracks are shorter: add the files with **Add files** (`F5`), choose where the results go, and start with `F10`. AI subtitle translation follows its own steps, from the project to the export: see [AI subtitle translation](Subtitle-Translation).
