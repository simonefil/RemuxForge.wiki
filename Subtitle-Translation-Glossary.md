# Translation glossary

The glossary is the reference every translation call follows: how to render names, places and recurring terms, who the characters are, and how they address each other. The model proposes it from the episodes; you correct it and approve it, and the approval starts the translation.

This page is part of [AI subtitle translation](Subtitle-Translation).

## Analysis

**Analyse** (`F10`, Project step) starts the analysis. It needs both languages, at least one file and no rejected file, and a model for **Analysis** in [Models](Subtitle-Translation#models).

The analysis first recognizes the kinds of the lines, see [What gets translated](Subtitle-Translation#what-gets-translated). Then the model reads the episodes and looks the series up on the web when the access offers it. Small projects go in one call; larger ones in one call per file. When episodes disagree, for example on a name rendered in two ways, one more call resolves the conflicts. The page moves to the **Glossary** step and shows what the model is doing: *Preparing the files…*, *Looking for recurring names and terms · 2 of 6*, *Resolving conflicts between episodes…*.

At the end the notification **Glossary proposed** gives the number of terms and characters.

| Notification | Meaning |
|---|---|
| **Analysis stopped** | You pressed **Stop**. **Resume** continues from the missing calls. |
| **Analysis paused** | The access stopped the requests, for example a usage limit. **Resume** continues later. |
| **Analysis failed** | An access or service error. **Retry** starts again from the missing calls. |
| **Web search not available** | The access does not accept web search: the analysis continues without it. |

Every call of the analysis goes in the [call log](Subtitle-Translation-Review#the-call-log) at the bottom of the page.

## Glossary

![Glossary](images/subtitle-translation-glossary.png)

Until the translation starts, **Estimate** above the tabs gives what the translation will use: files, lines, blocks, input tokens (with the part that cannot come from the cache) and output tokens, plus the input and output tokens of the AI review when it is **Full**.

The proposed glossary has three tabs. Cells are edited in place and saved when you leave them. The rows proposed by the analysis or loaded from a file keep their original: in those rows you change the rendering of a term, the gender of a character and the form of a register pair. A row you add has every cell editable. Duplicates are refused, ignoring case and, for terms, a leading article.

### Terms

| Column | Content |
|---|---|
| **Original** | The term in the source language. Entries from a loaded glossary carry the **loaded** badge. |
| **Rendering** | How to translate it. |
| **Type** | **Name**, **Place**, **Organization**, **Title**, **Term** or **Catchphrase**. |
| **Fixed form** | The rendering keeps exactly its form in the translation, as for a proper name. |
| **Episodes** | How many files contain the term. RemuxForge counts it again after every change. |
| **Note** | Usage hints, for example on inflection or on the alternatives considered. |

**Add term** adds a row.

### How terms are checked

A line whose original holds a term and whose translation lacks its rendering gets the **Glossary** badge, and the AI review receives it as a point to check.

- **Fixed form** on: the rendering must appear exactly as written, for example *Himmel* in "Himmel l'eroe".
- **Fixed form** off: each word of the rendering must keep at least its first half, ignoring capitals and accents: *mago* matches *maga* and *maghi*, *apprendisti maghi* matches *apprendista maga*.

Some terms count in the original only with their capitals: *Fern* is the name in "Let's go, Fern.", and "a fern" is the plant. RemuxForge decides it for each term from the episodes:

- a **Title** counts only with its capital, used as a title or to address someone: "Himmel the Hero"; in "With the hero who defeated it" it is the common word;
- a term the episodes write with its capitals in the middle of a sentence counts only with them, as a proper name;
- any other term counts with or without capitals.

When you change a term, RemuxForge decides again from the episodes. The choice is stored in the `Maiuscole esatte` column of the [glossary file](#file-format), where you can set it by hand.

### Characters

**Name**, **Gender** (**Male**, **Female**, **Other**, **Unknown**), **Role** and **Relationships**: who the characters are, so the translation gets genders and relationships right. **Add character** adds a row.

### Register and tone

- **Series**: a short description of the series.
- **Tone**: the tone of the dialogue.
- **Register rules**: general rules on formality.

For an Italian, French, German or Spanish target, a table sets how each character addresses another: **Speaker**, **Addressee**, **Form** and **Note**. **Form** offers the forms of the target language: tu, lei, voi in Italian; tu, vous in French; du, Sie, ihr in German; tú, usted, vosotros, ustedes in Spanish. **Add pair** adds a row.

### Approve

**Approve** fixes the glossary and starts the translation, which goes on to the AI review by itself: see [Translation and review](Subtitle-Translation-Review). It needs every term to have an original and a rendering, a model for **Translation** in [Models](Subtitle-Translation#models) and the AI access configured in [Settings](Settings#ai); without the model it shows **Model missing**, without the access **Translation failed** with the reason. Each approval raises the glossary revision, shown in the notification **Glossary approved**.

A change before the translation starts returns the glossary to draft: approve it again to start.

While the translation runs, the glossary is read-only. When the translation is stopped or paused, the glossary can change again: approving it again translates once more the lines whose original contains a term added, removed, or with a different rendering or note, and resumes the translation. Once the translation is complete, the glossary stays as it is.

## Importing and exporting the glossary

A glossary can be saved as an Excel file and loaded into another project of the same languages, for example the next season of a series.

**Export glossary** (Project, Glossary and Export steps) writes `<project name>.glossary.xlsx` to a folder you choose. A name already in use gets a suffix.

**Import glossary** (Project step) loads a `.xlsx` glossary. It is available while both languages are set and the glossary is not approved, before the translation starts. The row **Loaded glossary** shows the file with its terms and characters; the **X** next to it removes it.

The entries of the loaded file count as decided:

- before the analysis, the file becomes the glossary and the analysis adds only what is missing;
- after the analysis, the file is merged into the proposal without new calls: the loaded entries win, and the rows you added by hand stay.

Loading another file replaces the previous one. Removing it restores the proposal of the analysis.

A file that cannot be loaded shows **Glossary not loaded** with the reason, for example a glossary for other languages, an empty or repeated entry, or a value that is not allowed, with the cell that holds it.

### File format

The workbook has four sheets. Sheet and column names are always in Italian, whatever the interface language, and must stay as they are:

| Sheet | Columns |
|---|---|
| `Termini` | `Originale`, `Resa`, `Tipo`, `Forma fissa`, `Maiuscole esatte`, `Nota` |
| `Personaggi` | `Nome`, `Genere`, `Ruolo`, `Rapporti` |
| `Registro` | `Chi parla`, `A chi`, `Forma`, `Nota` |
| `Serie` | `Campo`, `Valore` |

- `Tipo` holds `Name`, `Place`, `Organization`, `Title`, `Term` or `Catchphrase`; `Genere` holds `Male`, `Female`, `Other` or `Unknown`.
- `Forma fissa` and `Maiuscole esatte` hold `sì` or `no`.
- `Serie` holds the rows `Formato` (`remuxforge.glossary`), `Versione` (`2`), `Lingua d'origine`, `Lingua d'arrivo`, `Serie`, `Tono` and `Regole di registro`.
- A file of version `1` has `Invariabile` in place of `Forma fissa` and no `Maiuscole esatte`; RemuxForge reads it and decides the capitals from the episodes.
- `Registro` is read only for an Italian, French, German or Spanish target.

The simplest way to start a file by hand is to export a glossary and edit it.

## Next

- [Translation and review](Subtitle-Translation-Review): translation, review, export
- [AI subtitle translation](Subtitle-Translation): projects and models
