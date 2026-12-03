# Stage 1 · run: ComfyUI from scripts, with a record

[Overview](../README.md) · **1 · Run** · [2 · Edit](2-edit.md) · [3 · YouTube pack](3-youtube-pack.md) · [Review pages](review-pages.md) · [Checks](checks.md) · [Stack](stack.md) · [Working rules](principles.md)

All local generation happens in **ComfyUI**. The workflows are built and tuned by hand in ComfyUI's editor; from then on they are only ever **run by scripts**, through ComfyUI's HTTP API.

## Workflows and maps
- Each workflow is exported in ComfyUI's API format and treated as **read-only** by the pipeline.
- Nodes the pipeline needs to touch carry **standard titles** in the editor: `User Prompt`, `Load Image 1–3`, `Load Video`, `Save Image`, `Save Video`, `Save Audio`…
- A **map** is generated from those titles for every workflow: role → node id, node type, input name. Maps are never hand-edited; after a workflow is re-exported they are regenerated, and a check compares every mapped node with the running ComfyUI.
- So a job never says "node 64"; it says "prompt", "image1", "seed", and the map knows where that goes in this workflow.

## Job files
A job file lists one or more jobs: the workflow, the prompt, the seed, settings such as aspect ratio or duration, and input files. Jobs can chain: the output of one job becomes the input of a later one.

Before anything is submitted, **every job in the file is checked** against the running ComfyUI:
1. the map still matches the workflow (node ids, types, inputs);
2. every value lands on the right node; short values such as `9:16` resolve to ComfyUI's full option names;
3. every input file exists and is hashed;
4. every node type is installed, every link is valid, and every dropdown value, including **model files**, is one ComfyUI offers.

If any job fails, nothing is submitted. A missing model is caught in seconds, not ten minutes into a video job.

## Running
- **One GPU job at a time.** The runner submits a job, follows it to completion, downloads the outputs, then submits the next.
- Inputs are uploaded under a **content-hash name**, so two different files can never overwrite each other.
- The graph is submitted **without** the editor's UI graph, so ComfyUI embeds the exact API graph in the output: the file reopens in ComfyUI as what was actually run.
- Timeouts interrupt a stuck job, wait for an empty queue and ask ComfyUI to free its VRAM before the next one.

## What every run leaves behind
In its run folder:
- the output (image, video or audio), named `<date>_<shot>_<workflow>_s<seed>`;
- the **exact graph that was submitted**;
- **one appended row** in the folder's run log: start, end, seconds, cold or warm (were the models already loaded?), status, prompt id, workflow and its hash, seed, steps, size, duration, models, the inputs that differ from the workflow's defaults, every input file with its hash, the prompt **as asked for** and **as sent**, notes.

Rows are never rewritten. Speech runs also get a caption file beside the output (see [checks](checks.md)).

## Prompts
Prompt enhancers inside the workflows stay off. Prompts are written against each model's own prompting guide (for example MiniMax H3's structure: picture references, a scene description, a soundscape, spoken lines in dialogue tags), and both the request and the final prompt are recorded.

## Things made elsewhere
Clips made on a website (Kling AI) or in an earlier project are **backfilled** as runs: copied in byte for byte, with their prompt, seed and graph when known, so the edit and pack stages treat them like any other run.

## A finding worth sharing: same seed, different take
Pika's H3 Flex workflows render a first pass and then a 2 MP second pass. A first pass at 0.98 MP instead of 0.5 MP gave sharper results with calmer camera motion, but **the same seed at a different first-pass size is a different take**, not a sharper copy of the same one. Comparing 33 first-pass/final pairs also showed the final was better every time, so the draft pass is no longer saved.

---
← [Overview](../README.md) · next: [2 · Edit](2-edit.md) →
