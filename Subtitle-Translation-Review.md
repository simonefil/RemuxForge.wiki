# Translation and review

Once the glossary is approved, the project goes through four phases: the model translates, you decide on the new terms, the model reviews, and you check the lines and export the files. The first three run one after the other by themselves and stop only when your decision is needed.

This page is part of [AI subtitle translation](Subtitle-Translation).

## Translation

![Translation](images/subtitle-translation-progress.png)

Before starting, the **Translation** step shows the **Estimate**: files, lines, blocks, input tokens (with the part that cannot come from the cache) and output tokens, plus an estimate for the AI review when it is **Full**. With **Targeted** the review depends on the issues found.

**Start translation** (`F10`) freezes the approved glossary, the models and the review mode for this translation, then starts. Files are translated **Parallel files** at a time (see [Models](Subtitle-Translation#models)); each file is cut into blocks of about 60 lines, on the longest pauses and never inside a sentence that spans several lines.

| Column | Shows |
|---|---|
| **File** | The file, with the reason in red when it is blocked. |
| **Status** | **Waiting**, **In progress**, **Completed** or **Blocked**. |
| **Blocks** | Blocks done out of the total, with a small bar. |
| **Cues** | Lines accepted out of the total. |
| **Retried** | Lines that needed a second attempt. |
| **To review** | Lines left without a valid translation. |
| **New terms** | Terms outside the glossary that the model reported. |
| **Tokens** | Input, cached and output tokens used so far. |

The **Global** bar follows all the blocks of the batch; the **Episode** bar shows *Block 3 of 12* and the current file.

Every reply is checked line by line, see [Checks on every line](#checks-on-every-line). Rejected lines go back to the model with the reasons, up to two times; a line still rejected stays untranslated and is marked **To review**. When a reply is cut short, the block is split in two and the next blocks of that file get smaller.

### Stop and resume

**Stop** (`F12`) cancels the current call at once. The blocks already saved stay; the block in progress is redone on resume. The same button, now **Resume** (`F10`), continues from where the translation stopped, also after RemuxForge has been closed.

| Notification | Meaning | Button |
|---|---|---|
| **Translation stopped** | You pressed **Stop**. | **Resume** |
| **Translation paused** | The access stopped the requests, for example a usage limit. Every file stops after its current block. | **Resume** |
| **Translation failed** | An access or service error, for example a key that is no longer valid. | **Retry** |

Temporary network errors and service overloads are retried by themselves. When the service asks to slow down, all the files in parallel wait together.

### Blocked files

A file whose source subtitle was moved or changed on disk after the analysis is **Blocked**, with **The file is gone** or **The file changed after the analysis**. Put the original file back and resume, or use the buttons on its row:

- **Restart file**, for a changed file: translates it again from scratch, after a confirmation. The lines already translated for that file are lost.
- **Remove file**: leaves the file out of the translation.

When the other files are done, the notification **Translation with blocked files** asks you to restart or remove the blocked ones.

## New terms

![New terms](images/subtitle-translation-new-terms.png)

During the translation the model reports the names and recurring terms it had to render that are not in the glossary. When the translation ends, the **New terms** step lists them, grouped and without the ones already in the glossary. When there are none, the project goes straight to the AI review.

| Column | Content |
|---|---|
| **Original** | The term in the source language. |
| **Renderings used** | Each rendering the model used, with how many times, for example *Capitano ×4*. |
| **Episodes** | How many files contain it. |
| **Chosen rendering** | The rendering to keep, proposed as the most frequent one. You can type another. |
| **Type** | Name, Place, Organization, Title, Term or Catchphrase. |
| **Invariable** | A proper name that keeps its form. |
| **Add** / **Ignore** | Add the term to the glossary, or leave it out. **Add** is preset. |

**Confirm and continue** (`F10`) adds the chosen terms to the glossary of the project and rewrites the lines that contain them, with the **New terms** model; invariable names are replaced directly. A table shows, per file, the lines **Involved** and **Rewritten**; a line that cannot be rewritten keeps its previous text. Then the AI review starts.

## AI review

The model rereads the translation block by block: first it lists the issues of meaning, then it corrects them. The mode is set in the **Project** step:

- **Targeted** rereads only the blocks with at least one line that needs attention: lines to review, retried, missing a glossary rendering, holding a new term or rewritten for it.
- **Full** rereads every block.

The **Review** step shows *AI review…* with the block and the file. At the end the notification **AI review completed** gives the lines corrected, or **Nothing to review** when no block needed it. Stop and resume work as for the translation.

## Your review

![Review](images/subtitle-translation-review.png)

When the AI review ends, the **Review** step shows the lines of one file at a time:

- **File** chooses the file.
- **Show** filters the lines: **All**, **To check** (to review, glossary, retried, corrected by AI or edited by hand) or **Edited**.

| Column | Content |
|---|---|
| **#** | The line number. |
| **Times** | Start and end. |
| **Original** | The source text. |
| **Translation** | The translated text, with the pencil button **Edit**. |
| **Warnings** | Badges, see below. |

| Badge | Meaning |
|---|---|
| **Group** | Part of a sentence that spans several lines. |
| **To review** | No valid translation yet. |
| **Glossary** | The original contains a glossary term and the translation lacks its rendering. |
| **Retried** | The line needed a second attempt. |
| **Corrected by AI** | The AI review changed it; point at it to read the text before and the reason. |
| **Edited by hand** | You changed it. |

Formatting in the middle of a line, such as an italic word, appears as numbered marks: `⟦1 word⟧`. Keep each mark, with its number, around the matching words of the translation.

**Edit** opens the line; the check mark saves it, the **X** cancels. A saved line passes the same checks as a reply of the model: when it fails, **Cue not saved** lists the reasons and the line stays open. A valid line loses **To review** and gains **Edited by hand**.

**Next** opens the **Export** step. You can come back to the review at any time.

## Export

![Export](images/subtitle-translation-export.png)

**Output** chooses where the translated subtitles go:

| Option | Where the files go |
|---|---|
| **Next to the original** | In the folder of each source subtitle. |
| **In a folder** | In the folder you type in **Folder** or choose with **Choose the folder**. |

The file name takes the target language: when the name ends with a language code, the code is replaced, otherwise it is added. `Show.S01E01.eng.srt` and `Show.S01E01.srt` both become `Show.S01E01.ita.srt`. A name already in use gets a suffix (`.2`, `.3`…): an existing file is never overwritten.

The table shows each **File** with its **Output** name, the **Translated** lines and the lines **To review** that have no translation. **Export subtitles** (`F10`) writes the files; when some lines have no translation it asks first, because those lines are written with the original text. A second table lists the **Written file** of each subtitle, or the error.

Only the text of the lines changes. Timing, numbering, styles, line endings and the lines left untranslated stay exactly as in the original. A file read with a chosen encoding is written as UTF-8; a file with a byte order mark keeps it.

The export can be repeated after more changes in the review.

## Checks on every line

The same checks apply to the replies of the model and to your edits:

- **The translation is empty**;
- the formatting marks `⟦n …⟧` of the original must all be there, once each, in the same order, and not empty;
- characters that are markup in the subtitle format are refused unless the original has them: `{`, `}` and `\` in every format, `<` and `>` in SRT.

Lines with only formatting, drawings, karaoke or timed effects are not sent to the model and stay as they are: the **Excluded** column of the **Project** step counts them.

## The Calls panel

The **Calls** panel, closed by default, lists every request sent to the model: on the **Glossary** step the calls of the analysis, on the **Translation**, **New terms** and **Review** steps the calls of the translation.

| Column | Content |
|---|---|
| **Time** | The time of the call. |
| **Type** | The kind of call. |
| **File** | The file, or **All files**. |
| **Cues** | How many lines, with the first and the last. |
| **Model** | Model and reasoning level. |
| **Outcome** | **Delivered**, **Rejected**, **Reduced**, **Interrupted**, **Error**, **Discarded**, or the issues found and the lines corrected by the review. |
| **Tokens in / cache / out** | The tokens of the call. |
| **Duration** | Seconds. |

A row with rejected lines or an error expands to show the details.

## Next

- [AI subtitle translation](Subtitle-Translation): projects, models, archives
- [Translation glossary](Subtitle-Translation-Glossary): analysis and glossary
- [Add tracks](Add-Tracks): add the translated subtitles to the videos
