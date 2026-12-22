# Project

## Contents

- [What a Project is](#what-a-project-is)
- [Project list and new project](#project-list-and-new-project)
- [1 · General](#1--general)
- [2 · Sources](#2--sources)
  - [Conflicts: when the match is not certain](#conflicts-when-the-match-is-not-certain)
- [3 · Tracks](#3--tracks)
- [4 · Synchronization](#4--synchronization)
- [5 · Translation](#5--translation)
- [6 · Finishing](#6--finishing)
- [7 · Run](#7--run)
  - [AI translation](#ai-translation)
- [Common problems](#common-problems)

## What a Project is

A **Project** takes a series (or a movie) from the starting files to the final file in one path: it matches the episodes, synchronizes the audio and subtitles of another edition, translates subtitles with AI, writes the catalog metadata and gives the files their final name.

Two words used throughout this page:

- **Source**: the starting video files, the ones that give the video to the final file.
- **Lang**: another edition of the same episodes (for example the Italian one) or a folder of loose tracks (audio, subtitles). The tracks to add are taken from a Lang.

Use a Project when you have a whole season to handle with the same rules. The Project remembers every choice: you can close it and open it again whenever you want.

Fill in the sections from top to bottom. A grey section unlocks when the ones above it are complete.

## Project list and new project

**1.** On the home screen click the **Project** card.

![Project card on the home screen](images/project-c0-01-home.png)

**2.** The project list opens. The first time it is empty: click **New Project**.

![Empty project list](images/project-c0-02-vuoto.png)

**3.** The new project opens on **General**. On the left are the project sections: move between them by clicking them or with **Next** at the bottom right.

![New project on General](images/project-c1-01-generale.png)

**4.** To go back to the list use **Project list** at the top right. The list shows every project with its Langs and its status (1). Select a row and use the buttons at the top (2): **New Project**, **Open** (or double-click the row) and **Delete**.

![Project list](images/project-c7-13-elenco.png)

**5.** **Delete** asks for confirmation (1). The project configuration and its work folder are deleted; your video files stay where they are. To go back click **Cancel** (2).

![Delete confirmation](images/project-c1-90-elimina.png)

## 1 · General

**1.** In **Name** type the project name, for example the title and the season.

![Name](images/project-c1-02-nome.png)

**2.** In **Type** choose **TV series / anime** or **Movie**.

![Type](images/project-c1-03-tipo.png)

**3.** In **Destination folder** type the folder where the final files will go, or pick the folder with the button to the right of the field.

![Destination folder](images/project-c1-04-destinazione.png)

**4.** Click **Next** to move on to **Sources**.

![Next](images/project-c1-05-avanti.png)

## 2 · Sources

Here you tell the project where the files are. Each table column is an input: first the Source, then one column for each Lang. Each row is an episode.

**1.** The first table row holds the paths. The highlighted field is the Source one.

![Sources table](images/project-c2-01-sorgenti.png)

**2.** Type the Source folder (or file), or pick it with the folder button. Then press `Tab` or click outside the field.

![Source path](images/project-c2-02-source-path.png)

**3.** The project reads the files: at the top right you see the summary (1), in the table one episode per row (2). The episode is recognized from the file name, for example S01E05.

![Source read](images/project-c2-03-source-letto.png)

**4.** **Matching pattern** (1): Recognizes the episode in the file name and pairs Source and Lang files with the same episode. The default recognizes names like S01E05. Change it only if your files are named differently. **Include subfolders** (2): Also looks for files in subfolders, handy for series organized by season.

![Matching pattern and Include subfolders](images/project-c2-04-pattern.png)

**5.** To add another edition click **Add Lang**. A new column appears, Lang 1.

![Add Lang](images/project-c2-05-aggiungi-lang.png)

**6.** Type the Lang folder (here the Italian edition with video files) or pick it with the folder button, then press `Tab`.

![Lang 1 path](images/project-c2-06-lang1-path.png)

**7.** For each episode the Lang file found appears (1) with its state in **Match** (2). Lang files may be named differently from the Source: only the episode number counts.

![Lang 1 matched](images/project-c2-07-lang1-abbinata.png)

**8.** A Lang can also be a folder of loose tracks, for example only .srt subtitles (1). If there is no file for an episode, the row shows **No file** and **Unmatched** (2).

![Lang 2 with loose tracks](images/project-c2-08-lang2-sfusa.png)

**9.** Open the menu of the empty cell. At the bottom you find **Browse…** (1), to pick the file by hand, and **Exclude from Lang 2 · ita** (2), to say that episode does not need that Lang.

![Cell menu](images/project-c2-09-e10-menu.png)

**10.** With the checkbox on the left you decide which episodes to work on: untick the ones to skip (1). The summary also counts the ones not included (2).

![Included episodes](images/project-c2-10-includi.png)

**11.** If you add, remove or rename files in the folders, click **Refresh**: the project reads files and tracks again.

![Refresh](images/project-c2-11-aggiorna.png)

**12.** To remove a Lang from the project click **Remove** next to its path.

![Remove a Lang](images/project-c2-12-togli.png)

### Conflicts: when the match is not certain

**13.** A **Conflict** means the project does not know which file to use. (1) Same episode as …: two Source files have the same episode. (2) Several files in …: the Lang has several files for that episode. (3) **Unmatched**: the file is missing in the Lang.

![Conflicts](images/project-cx-01-conflitti.png)

**14.** To solve it, pick the file yourself: open the cell menu (1) and click the right file (2).

![Pick the file](images/project-cx-02-scegli-file.png)

**15.** Untick the duplicate Source file (1) and pick the file in each Lang of the row (2). The state becomes **Manually matched** (3).

![Manually matched](images/project-cx-03-abbinato-a-mano.png)

**16.** With Several files in … the cell menu (1) lists the files found (2): choose one. If you need both the audio and the subtitles, put them in two folders and add two Langs.

![Several files](images/project-cx-04-piu-file.png)

## 3 · Tracks

Here you choose which tracks the final file will have, in which order and how they are processed.

**1.** The top table, **File tracks** (1), is the final file. The one below, **Tracks not included** (2), holds the tracks left out. Lang audio starts excluded.

![Tracks](images/project-c3-01-tracce.png)

**2.** To keep a track click **Include** on its row.

![Include](images/project-c3-02-includi.png)

**3.** The track moves into the final-file table.

![Track included](images/project-c3-03-incluso.png)

**4.** In **Default** tick the track the player should use first. Only one audio track can have it: ticking another one clears the first.

![Default](images/project-c3-04-predefinita.png)

**5.** In **Name** you can give the track the name the player will show.

![Track name](images/project-c3-05-nome.png)

**6.** To change the order drag the row by the handle on the left (1) and drop it on the position you want (2).

![Drag a track](images/project-c3-06-ordine.png)

**7.** The track is now in its new position.

![New order](images/project-c3-07-ordine-dopo.png)

**8.** In **Convert** choose the format to convert the audio to, or leave **None** to keep it as it is.

![Convert](images/project-c3-08-converti.png)

**9.** With a conversion chosen, **Options** appears (1). A row opens (2) with **Reduce from 24 to 16 bit** (Brings the processed audio to 16 bit with high-quality resampling, for lighter files.) and **Gain**. If the Lang uses **Automatic sync**, the row also has **Process audio** (see [4 · Synchronization](#4--synchronization)).

![Audio options](images/project-c3-09-opzioni.png)

**10.** To remove the conversion click the X in the field.

![Remove the conversion](images/project-c3-09b-togli-conversione.png)

**11.** The video is copied as it is. To re-encode it choose a profile in **Re-encode** (1); if you have none, create one with [**Create encoding profile**](Settings#encoding-profiles) (2).

![Re-encode](images/project-c3-10-ricodifica.png)

**12.** Loose tracks have extra fields: the language (1) and **Delay (ms)** (2), that is how far to shift them in milliseconds. Text subtitles also have **Options** (3).

![Loose track](images/project-c3-11-sfusa.png)

**13.** **Options** (1) opens the row with **Encoding** (2). Change it only if the file is not UTF-8, for example an old SRT saved in windows-1252: choose the encoding it was written in. UTF-8 files and files with a BOM are read on their own. If you leave UTF-8 on a file that is not, the translation rejects it; if accented letters look wrong in the final file, try another encoding.

![Subtitle encoding](images/project-c3-11b-codifica.png)

**14.** To translate a subtitle open **Translate to** on its row, type the language to filter the list and click it.

![Translate to](images/project-c3-12-traduci-in.png)

**15.** A new row appears with the translated subtitle. The link in **Processing** leads to its section under **Translation**.

![Translated row](images/project-c3-13-riga-tradotta.png)

**16.** In **Chapters** choose which input the chapters come from.

![Chapters](images/project-c3-14-capitoli.png)

**17.** **Forced** (1) marks subtitles to always show (for example only dialogue in another language). **Exclude** (2) moves the track to the excluded ones.

![Forced and Exclude](images/project-c3-15-forzata-escludi.png)

## 4 · Synchronization

Each Lang with video files has its own entry under **Synchronization**. Here you say how to put the Lang audio and subtitles in time with the Source video.

**1.** In **Synchronization type** (1) choose one of the two cards; the fields below (2) change.

![Synchronization type](images/project-c4-01-sync.png)

**2.** [**Simple mux**](Remux-Synchronization): merges the tracks with the delays you type. Shifts the imported audio: a positive value delays it, a negative one advances it, in milliseconds.

![Simple mux](images/project-c4-02-delay.png)

**3.** [**Automatic sync**](Remux-Synchronization) (1): each episode aligns by itself, with a constant delay or, if the two editions have cut or added scenes, scene by scene. **Check for a constant delay first** (2) is on by default: For each episode it first tries a constant delay between the two versions, comparing frames at several points. When it finds one it applies it and the edit analysis is not needed; when the versions have a different edit it moves on to the scene-by-scene analysis. With this choice the Lang audio must be converted: until you choose a format in **Convert**, **Tracks** is marked in error (3).

![Automatic sync](images/project-c4-04-automatica.png)

**4.** Under **Tracks**, once the format is chosen, **Options** (1) on the Lang audio row also has **Process audio** (2). **Only where needed**, the default, converts the audio only in the episodes where it must be rewritten (cuts, speed correction, gap filling); in the others, for example those solved with a constant delay, the audio stays original. **All episodes** converts it in every episode.

![Process audio](images/project-c4-08-elabora-audio.png)

**5.** **Speed correction**, only with **Automatic sync**: Use it when one version is PAL and the other NTSC, for example 25 versus 23.976 frames per second. Choose the conversion: RemuxForge verifies it, adapts the audio length and finds the delay.

![Speed correction](images/project-c4-05-velocita.png)

**6.** **Source crop** (1) and **Lang crop** (2): Pixels to ignore at the edges of the Source video while comparing frames, for example black bars or logos. With every value at 0 RemuxForge detects the edges on its own.

![Source crop and Lang crop](images/project-c4-06-ritaglio.png)

**7.** **Fill gaps with Source audio**: When the imported audio is missing a part, it completes it with the audio of the same scene taken from the Source, so the result has no silences. This choice also requires **Convert** on the Lang audio.

![Fill gaps with Source audio](images/project-c4-07-riempimento.png)

## 5 · Translation

Translation uses the AI service set up in [**Settings ▸ AI**](Settings#ai). Without a connected account or an API key the translation stops (see [Common problems](#common-problems)). Here you set up the task; the actual translation happens during the run (see [AI translation](#ai-translation)).

**1.** From the **Settings ▸ AI** menu connect your ChatGPT account or enter an API key. The status (1) tells you whether AI is ready.

![AI settings](images/project-ct-01-ai.png)

**2.** In **Translation**, **AI context** describes the series in a few lines: genre, setting, characters. It applies to every translation in the project.

![AI context](images/project-c5-01-contesto.png)

**3.** Each **Translate to** row has its own entry (for example ita → eng · Lang 2). Here you choose **Task name** (1), **AI review** (2), you can import a [glossary](Subtitle-Translation-Glossary#importing-and-exporting-the-glossary) (3) and with **Models** (4) you choose the AI models.

![Translation task](images/project-c5-02-lavoro.png)

**4.** [**Models**](Subtitle-Translation#models) opens the choice for each phase (analysis, translation, review): the model (1) and the reasoning level (2). Click **Save** to keep the changes.

![Models](images/project-ct-02-modelli.png)

## 6 · Finishing

**Catalog** and **Rename** need the series title: choose **Title** first.

**1.** Open **Title**.

![Title](images/project-c6-01-titolo.png)

**2.** Choose the [catalog](Metadata-TVDB-TMDB) (1), type the title (2) and click **Search** (3). If you have the address of the series page, you can paste it in the URL field.

![Search](images/project-c6-02-ricerca.png)

**3.** Click the right series in the list. Check the year so you don't mix it up with identical titles.

![Search results](images/project-c6-03-risultati.png)

**4.** At the top right you see the chosen title and how many episodes were matched.

![Chosen title](images/project-c6-04-titolo-scelto.png)

**5.** Further down, the table shows which catalog episode each file matches. If a match is wrong, move the episode with the ⠿ handle or with the arrows on the right of the row.

![Episode matching](images/project-c6-04b-episodi.png)

**6.** In **Catalog** turn on **Run** (1) to write the catalog metadata (titles, plot, cast…) into the file. In (2) choose a file to preview the values.

![Catalog](images/project-c6-05-catalogo.png)

**7.** In **Metadata preset** you can apply a [metadata rules preset](Metadata-Presets): turn on **Run** (1) and choose the preset (2, 3). If you don't need it, leave it off.

![Metadata preset](images/project-c6-06-preset.png)

**8.** In **Rename** turn on **Run** (1), choose the [method](Bulk-Rename) (2) and click **Add** (3).

![Rename](images/project-c6-07-rinomina.png)

**9.** The method is added to the list (1) and **Preview** (2) shows the final name of each file.

![Rename preview](images/project-c6-08-rinomina-anteprima.png)

## 7 · Run

Cell states: **Pending**, **Running**, **Analyzed** (analysis done, waiting for you to check it), **Done**, **Done with warnings**, **Action required**, **In error**, **Excluded**, **Superseded** (you changed a setting: the step will be done again).

**1.** In **Continuation** (1): with **AUTO remux** off the project stops after synchronization, so you can check it; with **AUTO translation** off it stops for the glossary and for the translation review. The table (2) has one episode per row and one step per column. Click **Start** (3) at the top left (or press `F10`).

![Run](images/project-c7-01-esecuzione.png)

**2.** While working the active cell is **Running** (1). **Stop** (2) stops the work. At the bottom (3) the bars show the progress.

![Running](images/project-c7-02-in-corso.png)

**3.** When a choice of yours is needed the state becomes **Action required** (1). In this example the automatic sync of Lang 1 finished on both episodes: with **AUTO remux** off the cells stay **Analyzed** (2), waiting for your check. Under the stopped episode there is the reason (3): S01E10 has no file in Lang 2. With a translation the project also stops here for the glossary (see [AI translation](#ai-translation)). **Proceed** (4) starts the project again; it stays disabled until the glossary is approved and, when the translation is paused, the same button is called **Resume**.

![Action required](images/project-c7-03-intervento-richiesto.png)

**4.** **Actions** on each row opens the episode commands: **Change EditMap** to check or change the automatic sync (with **Simple mux** the item is **Delay**), **Repeat**, exclude it from a Lang or **Exclude episode**. With a translation there is also **Open in Translation**.

![Actions](images/project-c7-04-azioni.png)

**5.** For the episode without subtitles in Lang 2: **Actions ▸ Exclude from Lang 2 · ita**. The episode will go on without that Lang.

![Exclude from Lang 2](images/project-c7-09-escludi-lang2.png)

**6.** After the exclusion only the synchronization check is left: with **AUTO remux** off it stops at **Analyzed** (1).

![Analyzed](images/project-c7-06-analizzato.png)

**7.** Open **Actions** and click **Change EditMap**. The editor opens with full editing also on the episodes the automatic sync solved with a constant delay.

![Change EditMap](images/project-c7-07-verifica.png)

**8.** The [editor](Remux-EditMap-Editor) opens: on the right the operations found (1), that is the cuts and additions between the two editions; at the bottom the audio of both versions (2). If everything is fine click **Apply EditMap** (3).

![EditMap editor](images/project-c7-08-editmap.png)

**9.** Now at the top there is **Proceed** (1): the checked synchronization (2) moves on to writing the pieces and the file. Click it. The AI translation starts in this step too and stops for the review (see [AI translation](#ai-translation)); the episode without translation goes all the way to the final file.

![Proceed](images/project-c7-11-prosegui.png)

**10.** When the work is over the state is **Finished** (1) and the cells of the completed steps are **Done** (2); «—» marks the steps that do not apply to the episode, such as the Lang it was excluded from. The final files are in the **Destination folder** chosen under **General**, with the name shown under **Rename** (for example «Summerland - S01E01 - Tutti in California.mkv»).

![Finished](images/project-c7-12-finito.png)

### AI translation

The example translates the Italian subtitles of one episode into English, with **AUTO translation** off: the project stops twice, for the glossary and for the review. With **AUTO translation** on it does not stop: it approves the glossary by itself and closes the review by itself, unless untranslated cues are left.

**11.** After **Start** the project prepares the subtitle and the AI reads it to propose a glossary: names, recurring terms, characters. Then it stops: the translation cell is **Action required** (1) and under the episode there is the reason «glossary to approve» (2). Until the glossary is approved **Proceed** stays disabled. Click **Glossary** in the translation cell (3), or **Actions ▸ Open in Translation**.

![Glossary to approve](images/project-ct-04-glossario-attesa.png)

**12.** [**AI subtitle translation**](Subtitle-Translation) opens on the [**Glossary**](Subtitle-Translation-Glossary) step. The tabs (1) split terms, characters and register. In **Rendering** (2) you fix how a term is rendered; the bin (3) removes a wrong term and **Add term** (4) adds one. These changes do not use AI. When the glossary is right click **Approve** (5).

![Glossary](images/project-ct-05-glossario.png)

**13.** In the characters tab check above all **Gender**: the AI uses it to choose pronouns and agreement.

![Characters](images/project-ct-06-personaggi.png)

**14.** Go back to the project: click RemuxForge at the top left and, on the home screen, the **Project** card: the project you were working on opens again. The translation cell is **Pending** (2) and **Proceed** (1) is enabled again. The AI translates the subtitle when the project writes the episode pieces and, if **AI review** is on, checks it. In this example the Lang 1 synchronization is checked first (chapter 7), then the translation starts with the **Proceed** that writes the pieces.

![Proceed after the glossary](images/project-ct-07-prosegui.png)

**15.** When the translation is done the project stops for your review: the reason under the episode is «review to approve» (1). Click **Review** (2).

![Review to approve](images/project-ct-08-revisione-attesa.png)

**16.** The [**Review**](Subtitle-Translation-Review#your-review) step shows every cue with the original and the translation (2). With **Show** (1) you can see only the cues to check, flagged by the AI review, or the ones you edited. The pencil (3) opens a cue. When you are done click **Approve** (4): the project starts again by itself.

![Review](images/project-ct-09-revisione.png)

**17.** Fix the text in the field (1) and confirm with ✓, or cancel with ✕ (2).

![Edit a cue](images/project-ct-10-battuta.png)

**18.** The project writes the translated subtitle and assembles the episode: the state is **Finished** (1), translation (2) and assembly (3) are **Done**. The final file has the English subtitle track next to the Italian one. If the AI review left cues to check, the translation cell is **Done with warnings**.

![Translation finished](images/project-ct-11-finito.png)

## Common problems

Messages the app can show (in a notification, under an episode or next to a section) and what to do.

| Message | What to do |
|---|---|
| Choose the Source | Choose the Source under **Sources**. |
| Choose the destination folder | Choose **Destination folder** under **General**. |
| No included episode | Under **Sources** tick at least one episode. |
| Tracks not read: press «Refresh» | Under **Sources** click **Refresh**. |
| With Catalog or Rename choose the title | Choose the series under **Title**. |
| With Catalog or Rename every episode must be matched: … is not | Under **Title** match the episode shown, or exclude it. |
| «Convert» is required for … | Under **Tracks** choose a format in **Convert** on the marked row. |
| The Source file or folder does not exist | Check the Source path. |
| The file or folder of … does not exist | Check the Lang path. |
| With a Source file, … is a file too | If the Source is a single file, each Lang must be a file too. |
| … contains both video and loose tracks | Put the videos and the loose tracks in two folders and add them as two Langs. |
| The match pattern is not a valid regular expression | Fix **Matching pattern** or put back the default value `S(\d+)E(\d+)`. |
| Same episode as … | See [Conflicts](#conflicts-when-the-match-is-not-certain). |
| Several files in … | See [Conflicts](#conflicts-when-the-match-is-not-certain). |
| FrameSync failed | The frame comparison that looks for the constant delay stopped with an error: the reason is in the log. Check the episode files, then **Actions ▸ Repeat**. If the error happens again, under **Synchronization** turn off **Check for a constant delay first**: the episode goes straight to the scene-by-scene analysis. |
| AI is not configured: connect a ChatGPT account or enter an API key in the AI settings | Connect the account in **Settings ▸ AI** (see [5 · Translation](#5--translation)) and click **Proceed** (or **Resume**, if the translation is paused). To go on without translation, click **Exclude** on the translated row under **Tracks**. |
| glossary to approve | Approve the glossary: see [AI translation](#ai-translation). |
| review to approve | Approve the review: see [AI translation](#ai-translation). |
| the loose tracks file is missing | Pick the file in the Lang cell under **Sources**, or **Actions ▸ Exclude from Lang N**. |
| the Lang file is missing | As above: pick the file or exclude the episode from that Lang. |
| the final name already exists | The folder already has a file with that name: move it or change the **Rename** method. |
| another episode has the same final name | Two episodes would get the same name: check **Title** and the **Rename** method. |
| the result file would replace … | Choose a **Destination folder** different from the starting files' folders. |
| the encoding profile «…» no longer exists | Choose another profile in **Re-encode** (**Tracks**). |
| the Metadata preset «…» no longer exists | Choose another preset under **Metadata preset**. |
| Unexpected error: details are in the server log | Click **Proceed**; if it happens again, save the server log and report it. |

Choose the Source:

![Choose the Source](images/project-px-avvia-vuoto.png)

«Convert» is required for …:

![«Convert» is required](images/project-px-converti-obbligatorio.png)

## Next

- [Remux synchronization](Remux-Synchronization): Simple mux and Automatic sync in detail
- [EditMap editor](Remux-EditMap-Editor): checking and changing the alignment of an episode
- [AI subtitle translation](Subtitle-Translation): glossary, translation and review
- [Match with TVDB / TMDB](Metadata-TVDB-TMDB): catalog search and episode matching
