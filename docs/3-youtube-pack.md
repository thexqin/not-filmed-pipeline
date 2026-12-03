# Stage 3 · YouTube pack: ready to upload, never uploaded

[Overview](../README.md) · [1 · Run](1-run.md) · [2 · Edit](2-edit.md) · **3 · YouTube pack** · [Review pages](review-pages.md) · [Checks](checks.md) · [Stack](stack.md) · [Working rules](principles.md)

The last stage turns an approved cut into an **upload pack**: everything needed to publish it by hand. The pipeline **never uploads** anything itself.

## In
- the cut, found through the edit log and **verified by its hash**;
- a short pack spec: title, alternative titles, description paragraphs, extra hashtags;
- the channel settings: name, disclaimer, default hashtags, upload settings, limits, words that must never appear, and a map from workflow to credit.

## Credits are traced, not typed
Every shot of the cut is followed back through the run logs to the run that made it, and through that run's inputs to the runs that made them (a still that became the first frame of a video, a portrait used as a reference). Each workflow found on the way is turned into a credit, and "ComfyUI" is credited only when at least one traced run really was a ComfyUI graph. A material of unconfirmed origin is not credited until its origin and licence are confirmed.

## Checks
Shorts shape and length, loudness, title and description length, hashtag count and order, the disclaimer is present, no personal names or links, every model named in the text is really in the cut, every workflow has a credit, no personal metadata in the file, and:

**Same picture and sound as the cut.** The upload file is the cut **remuxed without metadata** (no re-encoding). That changes the container, so the file's own hash differs from the cut's. The pack therefore hashes every stream's packets in both files and requires them to be identical. The upload file is named `<episode>_<first 8 characters of the cut's SHA-256>.mp4`, so the name says which cut it is, and the check proves it.

## Out
- the upload file;
- a page with the title, alternatives, the full description, the settings to choose (including **altered or synthetic content: yes**), a checklist, the check results and the credit trace;
- the same as JSON, and one appended row in the pack log.

A pack is never overwritten; a new pack gets a new name.

## Thumbnail: the script scores, the assistant proposes, a person decides
1. **Score.** The cut is sampled four times a second, leaving out the end card, dissolves and the first and last moments of every shot (about 100 frames for a 30-second cut). Each frame gets six measures: sharpness, face (size and confidence; faces too small to judge don't count), stillness, exposure, contrast and colour. Each measure becomes a rank within the cut (worst frame 0, best 1), and the score is their weighted mean, with sharpness and face weighted most. The best frame of each shot goes on a numbered contact sheet, up to eight per cut. The score measures picture quality only; it can't tell what a frame means.
2. **Propose.** The assistant reads the sheet with a written rubric. AI faults (hands, garbled text, warped faces) veto a frame. After that it favours the frame that shows what the ad sells, reads at phone-feed size, and looks different from the channel's other thumbnails; the score only breaks ties. The proposal is an input file with a reason per video. The chosen moment is rendered **from the shot's source clip**, not from the cut: the same framing as the edit, but no captions, no on-screen label and no second encode. The assistant then inspects every result at full size and records what it found.
3. **Decide.** A person approves each thumbnail or names another frame. Every proposal, check and approval is appended to a log with the thumbnail's hash, so the record shows who chose what and why.

## After upload: the live check
![The channel as the live check reads it: signed out, public data only](img/youtube-channel.png)

Uploading is done by hand. Afterwards a script reads the channel's **public** pages, signed out, and matches each video to its pack by title. It checks that each video is public, that the title and description are exactly the pack's, that the length matches the upload file, that the category and tags match the channel defaults, that YouTube shows the AI label, and that the thumbnail viewers see is the approved one. The same run checks the channel's front page (name, handle, an About text free of personal names and links, the avatar and banner against the approved art) and logs the public numbers (subscribers, views, likes) over time. Every check is appended to a log, and a failure is flagged.

---
← [2 · Edit](2-edit.md) · next: [Review pages](review-pages.md) →
