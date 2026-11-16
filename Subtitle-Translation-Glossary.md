# Translation glossary

The glossary is the reference every translation call follows: how to render names, places and recurring terms, who the characters are, and how they address each other. The model proposes it from the episodes; you correct it and approve it before the translation starts.

This page is part of [AI subtitle translation](Subtitle-Translation).

## Analysis

**Analyse** (`F10`, Project step) starts the analysis. It needs both languages, at least one file and no rejected file, and a model for **Analysis** in [Models](Subtitle-Translation#models).

The model reads the episodes and looks the series up on the web when the access offers **Web search**. Small projects go in one call; larger ones in one call per file. When episodes disagree, for example on a name rendered in two ways, one more call resolves the conflicts. The page moves to the **Glossary** step and shows what the model is doing: *Preparing the files…*, *Looking for recurring names and terms · 2 of 6*, *Resolving conflicts between episodes…*.

At the end the notification **Glossary proposed** gives the number of terms and characters.

| Notification | Meaning |
|---|---|
| **Analysis stopped** | You pressed **Stop**. **Resume** continues from the missing calls. |
| **Analysis paused** | The access stopped the requests, for example a usage limit. **Resume** continues later. |
| **Analysis failed** | An access or service error. **Retry** starts again from the missing calls. |
| **Web search not available** | The access does not accept web search: the analysis continues without it. |

The **Calls** panel under the glossary lists every call of the analysis, see [The Calls panel](Subtitle-Translation-Review#the-calls-panel).

## Glossary

![Glossary](images/subtitle-translation-glossary.png)

The proposed glossary has three tabs. Every row has **Edit** and **Delete**; one row is edited at a time and saved with the check mark. Duplicates are refused, ignoring case and, for terms, a leading article.

### Terms

| Column | Content |
|---|---|
| **Original** | The term in the source language. Entries from a loaded glossary carry the **loaded** badge. |
| **Rendering** | How to translate it. |
| **Type** | **Name**, **Place**, **Organization**, **Title**, **Term** or **Catchphrase**. |
| **Invariable** | A proper name that keeps its form in the translation. |
| **Episodes** | How many files contain the term. RemuxForge counts it again after every change. |
| **Note** | Usage hints, for example on inflection or on the alternatives considered. |

**Add term** adds a row.

### Characters

**Name**, **Gender** (**Male**, **Female**, **Other**, **Unknown**), **Role** and **Relationships**: who the characters are, so the translation gets genders and relationships right. **Add character** adds a row.

### Register and tone

- **Series**: a short description of the series.
- **Tone**: the tone of the dialogue.
- **Register rules**: general rules on formality.

For an Italian, French, German or Spanish target, a table sets how each character addresses another: **Speaker**, **Addressee**, **Form** and **Note**. **Form** offers the forms of the target language: tu, lei, voi in Italian; tu, vous in French; du, Sie, ihr in German; tú, usted, vosotros, ustedes in Spanish. **Add pair** adds a row.

### Approve

**Approve** fixes the glossary and opens the **Translation** step. It needs every term to have an original and a rendering. Each approval raises the glossary revision, shown in the notification.

A change after the approval returns the glossary to draft: approve it again before translating. Once the translation starts, the glossary of the project is read-only; the new terms of the translation are added in the [New terms](Subtitle-Translation-Review#new-terms) step.

## Importing and exporting the glossary

A glossary can be saved as an Excel file and loaded into another project of the same languages, for example the next season of a series.

**Export glossary** (Project, Glossary and Export steps) writes `<project name>.glossary.xlsx` to a folder you choose. A name already in use gets a suffix.

**Import glossary** (Project step) loads a `.xlsx` glossary. It is available while both languages are set and the glossary is not yet approved. The row **Loaded glossary** shows the file with its terms and characters; the **X** next to it removes it.

The entries of the loaded file count as decided:

- before the analysis, the file becomes the glossary and the analysis adds only what is missing;
- after the analysis, the file is merged into the proposal without new calls: the loaded entries win, and the rows you added by hand stay.

Loading another file replaces the previous one. Removing it restores the proposal of the analysis.

A file that cannot be loaded shows **Glossary not loaded** with the reason, for example a glossary for other languages, an empty or repeated entry, or a value that is not allowed, with the cell that holds it.

### File format

The workbook has four sheets. Sheet and column names are always in Italian, whatever the interface language, and must stay as they are:

| Sheet | Columns |
|---|---|
| `Termini` | `Originale`, `Resa`, `Tipo`, `Invariabile`, `Nota` |
| `Personaggi` | `Nome`, `Genere`, `Ruolo`, `Rapporti` |
| `Registro` | `Chi parla`, `A chi`, `Forma`, `Nota` |
| `Serie` | `Campo`, `Valore` |

- `Tipo` holds `Name`, `Place`, `Organization`, `Title`, `Term` or `Catchphrase`; `Genere` holds `Male`, `Female`, `Other` or `Unknown`.
- `Invariabile` holds `sì` or `no`.
- `Serie` holds the rows `Formato` (`remuxforge.glossary`), `Versione` (`1`), `Lingua d'origine`, `Lingua d'arrivo`, `Serie`, `Tono` and `Regole di registro`.
- `Registro` is read only for an Italian, French, German or Spanish target.

The simplest way to start a file by hand is to export a glossary and edit it.

## Next

- [Translation and review](Subtitle-Translation-Review): translation, new terms, review, export
- [AI subtitle translation](Subtitle-Translation): projects and models
