# Automatic checks

[Overview](../README.md) · [1 · Run](1-run.md) · [2 · Edit](2-edit.md) · [3 · YouTube pack](3-youtube-pack.md) · [Review pages](review-pages.md) · **Checks** · [Stack](stack.md) · [Working rules](principles.md)

The checks **flag**; a person still looks and listens. They run after a set of runs and before a result is called right. They wait for ComfyUI's queue to empty and can ask it to unload its models, so they never compete with a generation for the GPU.

## Same person? (InsightFace)
- Every output against the faces in its own input images, or one identity across many clips against a close-up **anchor portrait** per actor.
- Verdicts: same ≥ 0.75, look-alike 0.50–0.75, different < 0.50. Faces under 80 px are reported as too small to judge, which is why wide shots need an anchor close-up.

## Right words? (faster-whisper)
- The expected words come from the run's own prompt: the text-to-speech text, the song lyrics, or the spoken lines in a video prompt.
- It reports a match percentage, missing words, low-confidence words, and **cut off** when the audio ends before the text does (a song that never reached its last verse, for example).
- For speech runs it writes the **caption file** beside the output: the script's lines as cues, timed by the words the model hears in that run's own audio.

## Is the sound where it should be?
Each source is located in the finished cut by cross-correlation over all offsets (see [stage 2](2-edit.md)).

## Are the pages right?
About 140 automated checks on every review page (see [review pages](review-pages.md)).

## Does nothing leak?
A standalone check snapshots every place outside the project that a tool could touch (user caches, temp folders, application data, user settings), runs the tool, then watches a quiet period. Anything changed must be explained or fixed before a tool counts as done.

## Is the environment the same?
The exact environment (packages, model files by hash, outside tools) is recorded, and a check reports any drift, so the project can be rebuilt identically somewhere else.

## Next: visual faults
Garbled text and signs, extra hands, road markings that change from frame to frame. Candidates: OCR on every frame (text found but unreadable = a flag), optical flow (a surface that should stay put but changes = a flag), and a local vision-language model on the flagged crops only.

---
← [Review pages](review-pages.md) · next: [Stack](stack.md) →
