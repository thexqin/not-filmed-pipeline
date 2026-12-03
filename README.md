# Not Filmed: a production pipeline for AI video

**Nothing on the channel was filmed.** Every face, voice, place and product is generated. This repository documents the pipeline behind it: how a short-form ad goes from a brief to an upload-ready video, with a record of every step and a check on every claim.

It is **documentation only**. The pipeline itself (scripts, workflows, prompt guides) stays private.

**The results:** [youtube.com/@NotFilmed](https://www.youtube.com/@NotFilmed)

**Overview** · [1 · Run](docs/1-run.md) · [2 · Edit](docs/2-edit.md) · [3 · YouTube pack](docs/3-youtube-pack.md) · [Review pages](docs/review-pages.md) · [Checks](docs/checks.md) · [Stack](docs/stack.md) · [Working rules](docs/principles.md)

![The cut review page: every shot traced to the run that made it, lane by lane](docs/img/cut-review.png)
*The cut review page: picture, clip sound, voice, captions, music and loudness per shot. Each shot links back to the run that made it; notes become the next version's spec.*

![The Not Filmed channel, five spec ads live](docs/img/youtube-channel.png)
*The result: five spec ads live on the channel, each checked against its upload pack after it went up.*

---

## The problem it solves
Generative video models are good at single shots and bad at keeping track of anything. A 30-second ad takes dozens of generations across several models, retakes that look almost identical, a voice-over that has to say the right words, and a face that has to stay the same person from shot to shot. Done by hand in a UI, nobody can say afterwards which seed made which shot, or rebuild the cut.

This pipeline puts the production discipline around the models:

- every shot is made by a **script** from a job file, never by hand;
- every result is **recorded**: the exact graph sent, the seed, the prompt as asked and as sent, the input files by hash, the time it took;
- every cut is **rebuilt from a spec**: the same spec gives a byte-identical video;
- every check that can be automated **is**: the same face across shots, the right words in the audio, every sound where it belongs in the mix, the review pages themselves, the live video against its upload pack.

## Less is more
The whole project follows one rule: **keep what is essential and useful, leave out the rest.**

You can see it in the pictures. Captions are white with a dark outline and switch hard on and off: no box, no glow, no fade. The end cards and review pages are flat: no drop shadows, no rounded cards, no 3D, no gradients. Type, spacing and one accent colour do the work.

The same rule runs through the engineering:

- **Few dependencies.** The core client that talks to the generator uses only Python's standard library. Every extra package had to earn its place (see [the stack](docs/stack.md)).
- **No servers.** Review pages are static HTML that open from disk with a double-click.
- **No hidden state.** Records are plain CSV and JSON, append-only, readable in any editor.
- **One way to do each thing.** One tool talks to the generator, one assembles cuts, one removes files. Fewer paths, fewer surprises.

## Scripts do the work, the AI assistant runs them
The pipeline is driven in conversation with an AI assistant (Claude), the way you would brief a production assistant. The division of labour is deliberate:

| | Does | Never does |
|---|---|---|
| **Scripts** (~30 tools) | everything repeatable: submitting jobs, recording runs, assembling cuts, rendering end cards, scoring thumbnails, every check | judge taste |
| **The assistant** | writes the *inputs*: job files, prompts, edit specs, upload copy; reads reports; proposes | write outputs or records by hand; approve its own work |
| **The person** | briefs, reviews, decides, uploads | repeat a manual step twice |

The rule that keeps it this way: **anything done more than once becomes a script.** When the assistant notices it is repeating a step, it proposes the tool that removes it.

Why this matters:
- **Fewer errors.** A script does a step the same way every time. An assistant asked to add up shot durations by hand will eventually get one wrong; a tool that maps a reviewer's timecode to the right shot will not.
- **Consistency.** The output of a step depends on its inputs, not on how the conversation went that day.
- **Lower cost.** The assistant spends its effort (and tokens) on what needs judgement: prompts, picks, reading a report. It does not re-derive a 40-step ffmpeg command or re-read a log it could have had a script summarise.
- **An audit trail.** Because the assistant writes only inputs, every result can be traced to a file someone can read, and every decision to the person who made it.

## Three stages
```mermaid
flowchart LR
  B[brief + shot list] --> J[job files]
  J --> R["1 · run<br/>ComfyUI via its API"]
  R --> RV[review page<br/>keep / redo / drop, A/B compare]
  RV -->|redo jobs| J
  RV --> E["2 · edit<br/>ffmpeg only"]
  E --> CV[cut review page<br/>timeline, trim / replace / move]
  CV -->|next version| E
  CV --> Y["3 · YouTube pack<br/>title, description, credits, thumbnail"]
  Y --> U[uploaded by hand]
  U --> L[live check<br/>public page vs pack]
```

| Stage | In | Out |
|---|---|---|
| [1 · run](docs/1-run.md) | job files (workflow, prompt, seed, inputs) | images, clips, voice, music + one record per run |
| [2 · edit](docs/2-edit.md) | an edit spec (shots, in/out points, voice-over, music, captions, end card) | the cut + its timeline record |
| [3 · YouTube pack](docs/3-youtube-pack.md) | the cut + a short pack spec | title, description, credits, thumbnail, an upload file; after upload, a live check |

## Review happens in the browser
Every run folder and every cut gets a review page. The reviewer marks each take **Keep / Redo / Drop** with a note; a script files the review and drafts the redo jobs, changing only what the notes ask for.

![Runs page: every take with its marks and notes](docs/img/runs-review.png)

Two takes that look almost the same are compared on one clock, side by side, as a wipe, or flipped with one key:

![A/B wipe between two seeds of the same prompt](docs/img/runs-compare-wipe.png)

The cut page (shown at the top) takes **Keep / Trim / Replace / Move** notes per shot, voice line, card or music.

More in [review pages](docs/review-pages.md).

## Checks, not trust
| Question | How it is answered |
|---|---|
| Same person in every shot? | face identity scores across clips against a close-up anchor (InsightFace) |
| Right words? | speech recognition against the script; missing, doubtful and cut-off words flagged (faster-whisper) |
| Is every sound where it belongs? | each source located in the final mix by correlation, not assumed from the edit command |
| Are the review pages right? | ~140 automated checks in a headless browser, opened from disk |
| Does the pipeline touch anything outside its folder? | a before/after snapshot of every outside place a tool could write to |
| Is the video on YouTube the one that was packed? | title, description, length, tags, AI label and thumbnail read from the public page |

The checks flag; a person still looks and listens. Details in [checks](docs/checks.md).

## Episodes
| # | Title | Brand (fictional) | Credited |
|---|---|---|---|
| 001 | An outdoor furniture ad for a brand that doesn't exist | Verdant Lumber | Kling AI |
| 002 | A transit-tech brand film, 100% AI | TransitFlow | ComfyUI · MiniMax H3 · Krea 2 · Kling AI |
| 003 | Storm-proof furniture, AI spec ad | Verdant Lumber | Kling AI |
| 004 | "Moving hearts, minds, and cities" | TransitFlow | ComfyUI · MiniMax H3 · Kling AI · Krea 2 |
| 005 | A sunglasses ad for a brand that doesn't exist | ODELLE | ComfyUI · MiniMax H3 · Krea 2 · MOSS-Image · Kokoro TTS · MiniMax Music 3 |

The credits are not typed by hand: the pack stage traces every shot of the cut back to the runs that made it and credits their models. Every video says it was not filmed and carries YouTube's altered-or-synthetic label.

## Read further
| Page | What it covers |
|---|---|
| [1 · Run](docs/1-run.md) | ComfyUI from scripts, with a record of every run |
| [2 · Edit](docs/2-edit.md) | a cut from a spec, built by ffmpeg |
| [3 · YouTube pack](docs/3-youtube-pack.md) | the upload pack, the thumbnail, the live check |
| [Review pages](docs/review-pages.md) | the browser tools for review and approval |
| [Checks](docs/checks.md) | what is verified automatically |
| [Stack](docs/stack.md) | which software, and why |
| [Working rules](docs/principles.md) | the rules every tool follows |

Every page has the same bar at the top, so you can move between them directly.

## License
This documentation is under the [MIT License](LICENSE). It describes a private pipeline: no code, workflows or prompt guides are included. The videos belong to the channel.
