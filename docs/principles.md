# Working rules

[Overview](../README.md) · [1 · Run](1-run.md) · [2 · Edit](2-edit.md) · [3 · YouTube pack](3-youtube-pack.md) · [Review pages](review-pages.md) · [Checks](checks.md) · [Stack](stack.md) · **Working rules**

1. **Scripts, not hands.** Anything done more than once becomes a script. The assistant that drives the pipeline writes *inputs* (job files, prompts, specs), never outputs or records.
2. **Workflows are read-only to the pipeline.** They are designed in ComfyUI's editor and exported; the pipeline only reads them.
3. **Records are append-only.** One row per run, per cut, per pack, per copied file, per removal. Rows are never rewritten.
4. **Everything by hash.** Inputs, outputs, cuts and packs are referenced by path **and** SHA-256; a file that changed is refused.
5. **Rebuildable.** The same job file and seed reproduce the same image; the same edit spec reproduces the same cut, byte for byte.
6. **Nothing is deleted.** Removals go to the system's recycle bin (restorable) through one tool that refuses protected places and logs what went and why.
7. **Self-contained.** Everything the pipeline needs lives in its own folder: its own runtime environment, its own browser, its own model files for the check tools. It installs nothing globally and changes nothing outside its folder, and a check proves it.
8. **Nothing is published by the pipeline.** Uploading is done by a person, from the pack.
9. **Generic tools.** No episode, brand or shot content lives in a tool or template; it lives in the inputs, and a filled copy lands beside the output.
10. **One GPU job at a time.**
11. **Fictional brands, honest labels.** Every brand is made up, every video says it was not filmed, and every pack tells the uploader to mark it as altered or synthetic content.

---
← [Stack](stack.md) · back to the [Overview](../README.md)
