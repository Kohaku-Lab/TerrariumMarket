# kt-research

Keeps the sources of a research project in plain files, and checks by program that every
quote stands in its original. It also keeps a timeline of what the project decided, so that a
creature does not go back to an idea that you gave up.

## Install

```bash
kt install @kt-research
```

Needs KohakuTerrarium 3.0 or newer.

## Use it

Start a session with `librarian` and give it a file or an address:

```bash
kt run @kt-research/creatures/librarian
```

## What it gives a creature

- `source_add` asks the registry of the DOI or arXiv number, refuses one that does not exist or
  is another paper, and starts a Markdown page for the source.
- `source_check` compares every quote with the original and its page number, and finds
  citations of sources that do not exist or were not read.
- `source_page` writes the library as one page for the canvas, with a search and a list of
  what is wrong.
- `talk_add` keeps a talk word for word, `plan_change` adds what it decided, paused or ended,
  and `plan_now` tells what holds today or held on another day.
- The skills `research-library` and `project-timeline` hold the rules for both.

Everything lies in the folder `research/` of the project, so each project has its own
library and Git shows what changed.

## Limits

- It proves that a paper exists and that the words are in the original, not that they support
  the claim. The page shows both side by side.
- Scans need OCR first. Sentences with formulas may be refused although they are right.
- The page of the library and the headings are in Traditional Chinese.

Full documentation: the [repository README](https://github.com/arexychen/kt-research).
