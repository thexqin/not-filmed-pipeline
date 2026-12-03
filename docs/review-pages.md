# Review pages

[Overview](../README.md) · [1 · Run](1-run.md) · [2 · Edit](2-edit.md) · [3 · YouTube pack](3-youtube-pack.md) · **Review pages** · [Checks](checks.md) · [Stack](stack.md) · [Working rules](principles.md)

Reviews happen on static HTML pages that open from disk with a double-click: no server, no internet, no install. Each page is a **standard template** (identical for every folder) plus a generated data file, so a page can always be rebuilt from the records and never needs hand-editing.

## Runs page (one per run folder)
![Runs page: the table with marks and notes](img/runs-review.png)

- **Table** (sortable) and **cards** (the full picture, video or sound, settings, the prompt as asked and as sent, the input files, and which earlier run made each input).
![A card: the output, its settings, its inputs and the run that made each](img/runs-card.png)

- **Keep / Redo / Drop / Note** per run. The review is copied into the chat or saved as a file; a script files it and **drafts the redo jobs**, changing only what the notes ask for.
- **A/B compare** for two takes that look almost the same:
  - side by side, a **wipe** (drag a line across), or **flip** (one at a time, one key);
  - **one clock**: B follows A frame by frame; paused, both sit in the middle of the same frame so both decoders show the same picture;
  - shared zoom and pan, frame stepping, a frame offset, sound from A or B;
  - "Use A" / "Use B" writes the choice into the review.

![A/B compare as a wipe: two seeds of the same prompt](img/runs-compare-wipe.png)

## Cut page (one per cut)
![Cut page: the lanes, a shot selected, a trim note](img/cut-review.png)

- The cut with its **lanes**: picture, clip sound, voice, captions, music, and loudness with the jump at every cut.
- Clicking a shot jumps to **its first frame** (not the last frame of the shot before it) and shows its source run and the part used, with the source playable beside it.
- **Keep / Trim / Replace / Move / Note** per shot, voice line, card or music. A script files the review and drafts the next version's spec.

## Index pages
One for all run folders (a thumbnail per folder: its newest image, or a frame of its newest video), one for all cuts.

## The pages are tested and versioned
- An automated test opens every page **from disk** in the pipeline's own headless browser: no script errors, every link stays inside the project, the table matches the run log, every thumbnail shows a picture, the A/B clock stays in step while playing, a clicked shot shows that shot, a trim reaches the review text, and more (about 140 checks).
- Every change to a page or its tools is frozen as a numbered version with a development note.

---
← [3 · YouTube pack](3-youtube-pack.md) · next: [Checks](checks.md) →
