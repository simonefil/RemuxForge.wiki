# Video→MKV

The **Video→MKV** card turns MP4, M4V, AVI, M2TS, MTS and TS files into MKV. Every track of the original goes into the MKV as it is, without re-encoding. It uses mkvmerge from **Settings ▸ Tool paths**.

![Video→MKV](images/video-to-mkv.png)

## Workflow

1. Open **Video→MKV** from the home screen.
2. Press **Add files** (`F5`) and pick the videos. The picker selects several files at once: see [Choosing several files](Interface-Overview#choosing-several-files). Add files from other folders with further presses.
3. Choose **Output**, see below.
4. Press **Convert** (`F10`).

The files are converted one after the other. The **Global** bar follows the batch and the **File** bar the current file.

## Output

| Option | Where the MKV goes |
|---|---|
| **Next to the original** | In the folder of each original, with the same name and the `.mkv` extension. |
| **In a folder** | In the folder you type in **Folder** or choose with **Choose the folder**. |

The line under the options repeats where the files go. A name already in use gets a suffix: `Show.S01E01.mkv`, then `Show.S01E01.2.mkv`, `Show.S01E01.3.mkv`. The originals stay as they are.

With **In a folder**, **Convert** waits for a valid folder and the line under the options says what is missing: **Choose the output folder**, **A full folder path is needed, for example /Volumes/Video or D:\Video**, **The path points to a file, not a folder**, **The folder does not exist: create it or choose another one**.

## The file list

| Column | Shows |
|---|---|
| **File** | The name of the original; point at it for the full path. |
| **Container** | The extension of the original, for example `MP4`. |
| **Size** | The size of the original. |
| **Status** | See below. |
| **Result** | The name of the MKV written, or the reason of an error. Point at it for the full path, the mkvmerge warnings or the complete error. |
| Bin | **Remove from the list**. |

| Status | Meaning |
|---|---|
| **Pending** | Waiting for **Convert**. |
| **Running** | Being converted now. |
| **Converted** | The MKV is written. |
| **Converted with warnings** | The MKV is written and mkvmerge reported warnings, listed in the log and in the **Result** tooltip. |
| **Skipped** | Nothing to do: **It is already an MKV**, or the container is not supported. |
| **Error** | No MKV written. **Result** gives the reason. |
| **Stopped** | **Stop** reached this file: no file written. |

Every MKV is checked before it takes its final name: when it does not have the same tracks as the original, the row shows **Error** with **The MKV produced does not have the same tracks as the original**, and nothing is left in the destination.

**Convert** works on the files still to do: **Pending**, **Error** and **Stopped**. Converted and skipped files stay in the list and are left alone, so after fixing a problem you can press **Convert** again.

## Commands

| Command | Key | What it does |
|---|---|---|
| **Add files** | `F5` | Opens the picker and adds the chosen files. A file already in the list is not added twice. |
| **Convert** | `F10` | Converts the files still to do. |
| **Clear list** | `Ctrl+L` | Empties the list. Files on disk stay untouched. |
| **Stop** | `F12` | Stops the batch. The current file is not written; the files already converted stay. |

At the end a notification sums up the batch, for example *3 converted, 1 error*, and the log lists each file with its outcome.

## Next

- [Track extraction](Track-Extraction): save audio and subtitles of a video as separate files
- [Add tracks](Add-Tracks): add a subtitle or audio file to each video
