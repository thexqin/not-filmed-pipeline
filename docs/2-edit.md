# Stage 2 · edit: a cut from a spec

[Overview](../README.md) · [1 · Run](1-run.md) · **2 · Edit** · [3 · YouTube pack](3-youtube-pack.md) · [Review pages](review-pages.md) · [Checks](checks.md) · [Stack](stack.md) · [Working rules](principles.md)

Words used here: **edit** is the stage and its spec (the work); a **cut** is the video it makes.

The edit stage never calls ComfyUI and never opens a timeline editor. A **spec** (a small JSON file) describes the cut; **ffmpeg** builds it. The same spec gives a **byte-identical cut**, so a cut can always be rebuilt and its record trusted.

## The spec
- **Shots:** which run, from where (`in`), for how long (`dur`), optional dissolve, horizontal framing, reversed playback, with or without the clip's own sound.
- **Voice-over:** which run, and when it starts in the cut.
- **Music:** which run, where in the music file to start, when it starts in the cut, fades, level, and whether it ducks under the voice.
- **Captions:** from the caption files of the voice and dialogue runs.
- **End card:** a master HTML template plus this episode's text and colours.
- **Sound fixes:** turn one band or the whole of the clips' sound (or the music) up or down between two times, for example lighter footsteps.

A new version of a cut gets a new name (v2, v3…); nothing is overwritten. When one is approved it becomes the episode's v1 and the others are retired.

## How the sound is built
- Each clip's own sound is **measured and leveled** to one target, then **crossfaded** under every picture cut (handles taken from beyond the cut points).
- Voice-over can run over several shots (an **L-cut**): the same run is placed as a voice line at the shot's start, so it stays lip-synced while the picture moves on.
- One music bed, cut to the exact length, evened out and **ducked under the voice**; it can start late, for example after an opening shot with music of its own.
- The whole mix is normalized to −14 LUFS in two passes, and the **loudness jump at every cut** is measured and recorded.

## Frame-exact shots
Every shot's in point, length and dissolve are rounded to **whole frames** of the cut, and each clip is converted to the cut's frame rate first and then trimmed to an exact frame count. Before this rule, each shot's frame count was rounded on its own; the rounding added up, and from the fifth shot on the picture could lag its own sound by over a frame. Now every shot starts exactly on its frame, together with its sound.

## Captions
Captions come from the scripts, not from speech recognition: each spoken line is one cue, placed by the times the speech model hears that line in the run's own audio. Style: white, a thin dark outline, the whole line at once, hard on and off.

## End cards
The end card is an HTML/CSS animation rendered **frame by frame** with a virtual clock in a headless Chromium, so the same page always gives the same frames. The render keeps a receipt: the page's hash, the settings, the browser version and every frame's SHA-256.

## What every cut leaves behind
The cut, the spec as used, a contact sheet (one frame per shot), the filled end-card page and its render receipt, the review page (see [review pages](review-pages.md)), and **one appended row** in the edit log: every source with its hash and the run that made it, the timeline, levels before and after, loudness, cut jumps, the ffmpeg version and the full command.

## Checking the sound
After any change to how sound is built, every source is **located in the finished file**: a window of each source is cross-correlated against the cut's audio over all offsets, and the measured placement is compared with the spec (opening clip vs its picture, music start, every voice line). Reading the ffmpeg command is not proof; this once caught a filter combination that silently dropped a delay.

---
← [1 · Run](1-run.md) · next: [3 · YouTube pack](3-youtube-pack.md) →
