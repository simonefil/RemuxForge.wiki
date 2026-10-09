# ![icon](images/icon-48.png) RemuxForge wiki

RemuxForge prepares MKV files for your library. It does three jobs:

- **Remux** adds the dub or the subtitles of another release to the release you keep, and lines them up even when the two versions have different speeds or different cuts.
- **Split** cuts a file into episodes or parts, trims it, or joins parts into one file. Audio, subtitles and chapters follow every cut, and variable frame rate timing is preserved.
- **Metadata** sets titles, languages, flags and tags across a whole library with reusable presets, edits single files by hand, chapters included, and renames files in bulk. You see every change before it is written.

RemuxForge runs as a desktop app on Windows and macOS, as a WebUI in your browser, in Docker, and from the command line. Desktop and WebUI share the same interface, which this wiki describes.

![RemuxForge](images/interface-overview.png)

## Start here

1. [Deploy](Deploy): download, install the helper tools, first start.
2. [Quick start](Quick-Start): one short job in each mode.
3. [Interface overview](Interface-Overview): window, menus, shortcuts.

## Find a task

| I want to | Page |
|---|---|
| Install RemuxForge | [Deploy](Deploy) |
| Run it on a server or NAS | [Docker](Docker) |
| Add a dub or subtitles from another release | [Remux wizard](Remux-Wizard) |
| Analyze, check and write a Remux batch | [Remux workspace](Remux-Workspace) |
| Choose between Simple mux, Automatic sync and Edit alignment | [Remux synchronization](Remux-Synchronization) |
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
| Rename a folder of files | [Advanced rename](Bulk-Rename) |
| Change tools, audio quality, encoding profiles, AI | [Settings](Settings) |
| Script RemuxForge | [CLI](CLI) |
| Look up a language code, a codec name, a field | [Codec and language reference](Codec-and-Language-Reference) · [Metadata reference](Metadata-Reference) |
| Solve a problem | [Troubleshooting](Troubleshooting) |
| Learn how the analysis works, or build from source | [Internals](Internals) · [Development](Development) |

## How every mode works

```
Configure (F2)  →  Scan (F5)  →  Analyze  →  Process
```

The wizard collects your choices, the scan lists the files, and the analysis shows what will happen to each one. Files are written only when you start processing, so every result can be checked first.
