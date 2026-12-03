# The stack, and why

[Overview](../README.md) · [1 · Run](1-run.md) · [2 · Edit](2-edit.md) · [3 · YouTube pack](3-youtube-pack.md) · [Review pages](review-pages.md) · [Checks](checks.md) · **Stack** · [Working rules](principles.md)

The pipeline was built infrastructure first: a reliable way to submit, record and check work before any episode was made. Some early choices did not survive contact with real use; they are noted below, because the reasons for a choice matter as much as the choice.

The test for every component: **is it essential, is it reproducible, and does it stay inside the project folder?**

## Core
| Component | Role | Why this one |
|---|---|---|
| **Python, standard library first** | every tool | Readable, available everywhere, and the standard library covers HTTP, JSON, CSV, hashing and subprocesses. The client that submits jobs to the generator has **no third-party dependencies at all**, so the most important code path cannot break on a package update. |
| **A project-local virtual environment** | isolation | Every package lives inside the project folder; nothing is installed globally and no system setting is changed. The environment is never copied or moved, only recreated from pinned requirement files, and a snapshot of it is regenerated after every install so drift is visible. |
| **CSV and JSON** | records and specs | Append-only, diffable, readable by a person in any editor and by any tool later. No database to run, migrate or back up separately. |
| **SHA-256** | identity of every file | Inputs, outputs, cuts and packs are referenced by path *and* hash. A file that changed underneath a record is refused rather than silently reused. |

## Generation
| Component | Role | Why this one |
|---|---|---|
| **ComfyUI, through its HTTP API** | all local generation | One host for many open and partner models (image, video, voice, music) with a stable API. Workflows are designed in its editor by a person and exported; scripts only change mapped inputs by node id and validate each one before submitting. The pipeline never installs into or modifies ComfyUI. |
| **Workflow maps** | the contract between a workflow and the scripts | Generated from the exported graphs, so a re-exported workflow is re-mapped by a command, not by hand. A changed node is caught before a job runs, not after a 10-minute render. |
| **Outside platforms** (Kling AI web) | early shots | Recorded into the pipeline afterwards as if they had been runs (prompt, seed, file hash), so every picture a cut uses has the same kind of record. |

## Finishing
| Component | Role | Why this one |
|---|---|---|
| **ffmpeg** | every cut: trims, scaling, dissolves, captions, voice and music mix, loudness | The industry-standard, scriptable, frame-exact tool. One spec in, one cut out, and the same spec rebuilds the same bytes. Its version is recorded with every cut. |
| **HTML and CSS, rendered frame by frame** | end cards and titles | Typography and layout are easier to get right in CSS than in a video filter graph, and a design can be reused with new text per episode. Frames are rendered with a **virtual clock**, so each frame is exact and the render is byte-reproducible. |
| **Playwright with its own Chromium** | rendering, page tests, documentation screenshots | A headless browser kept inside the project folder. *Trial and error:* the system browser was tried first and dropped, because launching it touched the operating system's sign-in state; the browser's built-in clock was tried and replaced, because its timing drifted by milliseconds between runs. |

## Checks
| Component | Role | Why this one |
|---|---|---|
| **InsightFace** (on the GPU) | is it the same person across shots? | A mature face-recognition model with clear similarity scores. Scores fall in three bands (same, look-alike to check by eye, different), and faces too small to judge are reported as such rather than scored. |
| **faster-whisper** (on the GPU) | are the right words spoken? | Accurate speech recognition with word times, fast enough to run after every batch. Used to check words, not to time captions: on a mixed track its times were up to 0.3 s off, so caption times come from each clip's own audio. |
| **ONNX Runtime, GPU build** | runs the check models | *Trial and error:* the face and speech packages ask for the CPU build by name, which silently replaces the GPU build. They are now installed without dependencies, and a start-up check refuses to run unless both models are on the GPU. |
| **OpenCV, NumPy, Pillow** | frame measures, contact sheets, likeness | Standard, well-understood image tools for the thumbnail score and the visual comparisons. |
| **A standalone check** | proof that nothing leaks | Snapshots every place outside the project a tool could write to (user caches, temp folders, settings), runs the tool, then watches an idle period for comparison. Run on every new tool and after every install. |

## What was left out
- **No web server, no database, no message queue.** Static pages and files are enough for one production; anything more is something else to run and maintain.
- **No saved drafts.** Keeping a workflow's quick first pass beside its final was compared on 33 pairs; the final was better in every one, so only the final is saved.
- **No automatic upload.** Publishing stays a human decision. The pipeline prepares the pack and checks the result afterwards.

---
← [Checks](checks.md) · next: [Working rules](principles.md) →
