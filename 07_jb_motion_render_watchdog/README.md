# Case study: an AI quality gate on long renders

2026-09-25. Reunion album loop (`docs/shots/reunion-album-loop.md`).

A long render has no idea what a correct frame looks like. Until today a person did that job: the
user watched frames land in the output folder and interrupted the run when something looked wrong.
This morning that caught three defects in the v03 loop, one of which was in every frame. This case
study records those catches and the automated replacement: `scripts/render_watch.py`, an AI judge
that checks frames while `scripts/build_loop.sh` renders and stops the run when one is wrong. It is
a guardrail placed before a long, expensive generation finishes, not a review after it.

Evidence files are in `evidence/` next to this file. It is gitignored because the
frames show attendees' photos.

## Context

- `build_loop.sh` builds the binder scene from `scripts/blender/album.py` and the manifest,
  renders ~1,000–1,200 frames headless in EEVEE, then encodes. At 50% scale a run took ~15–30 min;
  full resolution takes longer. Frames land one at a time in `<out>-frames/`.
- The render is deterministic: re-rendering with unchanged code gives the same broken frame again.
  So every catch means a code fix, then a restart or a partial re-render.
- Nothing in the pipeline checks the pictures. `build_loop.sh` checks the loop seam (PSNR of the
  last frame against the first) and writes a 1 fps contact sheet, but only after the run ends.

## What happened (session `d41c4a87`, times local, UTC−7)

| Time | What the user saw | Outcome |
| --- | --- | --- |
| 10:59 | "black section on orange page after first flip" and "Last page should show no orange blank half" (two screenshots) | The inside-front pocket showed through turned pages; a lone print sat at the top of the last page. Both fixed in `album.py`. |
| 11:05 | — | Full v03 render started, 50% scale. |
| 11:07 | "scan 0001 - 0039.png. do u see a black arc/streak on top of first page? will that render in video?" | Claude confirmed a dark arc across the sleeve on frame 1, stopped the render, and ruled out causes by hiding them one at a time (sleeve roughness, depth of field, rings, ray tracing, sleeve shadow). Only hiding the sleeve cleared it: its one large smooth-shaded polygon bent the normals. Fixed at 11:09 with flat shading, render restarted. The arc was in every frame. |
| 11:29–11:30 | "its almost done but i see a few errors" then "between 0973 and 0974, 2 pictures from other pages appear (1 on top and 1 below) the last page's last photo. these should never appear." | Both sheets flipped back at the same angle, so the lower sheet's prints poked through for a few frames. Fixed with a staggered flip-back and a partial re-render. |

Evidence:

- `1059-pocket-through-turned-page.png`, `1059-blank-half-last-spread.png`: the user's screenshots.
- `1107-dark-arc-frame1-crop.png`: frame 1 of the stopped run, cropped. The arc is the dark curve
  across the sleeve over the top print.
- `1107-frames-1-39-sheet.png`: the frames the user was scanning.
- `1108-arc-elimination-nosleeve-nodof-norings.png`: three test renders with the sleeve, depth of
  field, or rings hidden. Only the one without the sleeve is clean.
- `1109-arc-fixed-flat-shading.png`: after the fix.

The 973–974 defect has no image. Those frames were overwritten by the fix.

All three catches depended on a person watching intermediate frames at the right moment. The arc
was caught 39 frames in. If it had been missed it would have run to the end, and the 1 fps contact
sheet is too small to show a thin arc.

## What was built

- **`scripts/render_watch.py`.** Started by `build_loop.sh` alongside Blender (on by default,
  `WATCH=0` turns it off, `WATCH_MODEL` picks the judge; default `opus`).
  - Checks the first rendered frame at once, since a bug present in every frame shows up there.
    After that it checks every 24 newly rendered frames.
  - Skips held frames that `build_loop.sh` copied instead of rendering. They are byte-identical to
    a frame already checked.
  - Each check sends a contact sheet of every frame in the batch (for defects that last a frame or
    two) and two frames whole plus in four full-resolution quarters (for subtle ones).
  - The judge is Claude run headless (`claude -p`) with only the Read tool, a JSON verdict schema,
    its own short system prompt, no hooks, and no project CLAUDE.md. It is billed to the
    subscription, with no API key.
  - On a fail it stops `build_loop.sh` and Blender, so nothing is encoded. It appends the catch to
    the pitfalls doc and prints the command that resumes from the failing frame.
  - If the judge itself errors, the render carries on and the error is logged. A broken gate should
    not cost a render.
- **`docs/shots/reunion-album-loop-pitfalls.md`.** Has two parts:
  - The judge's brief: what a correct frame looks like, the known failures (seeded from this
    morning and the shot log), and what is intended and must not be flagged.
  - A log of catches below it. Each catch starts unreviewed. A person promotes a real one into the
    known failures, or adds a false alarm's reason under "Intended". This is how the gate learns
    from each run.
- **`<out>-watch.jsonl`** next to each render. One line per check, pass or fail: frames, verdict,
  confidence, issues, notes, images sent, cost, and time. It ends with a summary line.
- **Canary: `ALBUM_FAULT=sleeve-arc`.** Makes `album.py` bring back the v03 arc bug, to prove the
  gate catches it.

## Results

All tests used full-resolution frames of the current v04 choreography, with the judge on `opus`.
Raw results are in `test-judge-results.jsonl`, `test-e2e-canary-watch.jsonl`, and
`test-e2e-clean-watch.jsonl`.

**The defect depends on the view.** With the bug switched on, close-ups of a print (frames 60 and
130) look identical to clean frames. The arc only shows when the sleeve catches the light at an
angle: frame 300 mid-turn and frame 990 mid flip-back (see `test-clean-vs-arc-*.png`). So a check
on a close-up can pass a render that is broken. The watchdog has to see the wide shots.

**Single-frame tests.** "Fail" means the judge stopped the frame; the arc frames should fail and
the rest should pass.

| Round | Setup | Arc frames 300, 990 | Clean frames 60, 300, 990 + arc frames where it can't be seen (60, 1040) |
| --- | --- | --- | --- |
| 1 | Whole frame, with pitfalls list | Caught 300; missed 990 | 5/5 correct |
| 1 | Whole frame, blind (no failure list) | Missed 300; failed 990 for the wrong reason (said a print was missing) | 5/5 correct |
| 2 | Whole frame + 4 quarters, run twice each | 4/4 caught | 3/4 correct: clean 990 flagged once as a "blank half" |
| 3 | Round 2 + one "Intended" line: a turning page hides the page beneath it | 4/4 caught | 4/4 correct, including clean 990 three times |

**End to end.**

- Canary run of frames 280–400 at full resolution with the bug on: the first check failed frame
  280 at confidence 0.9, about 25 s after the start. The build stopped with 8 of 121 frames
  rendered, no Blender left running, and nothing encoded. The catch was written to the pitfalls
  doc with the resume command. Image: `test-canary-caught-f280.png`.
- Clean run of the same range: 4 checks covered all 63 rendered frames (58 more were copied
  holds). All passed and the build was never stopped. Checks ran alongside rendering; the last one
  added ~26 s after Blender finished.

**The canary can break too.** When page curl rebuilt the sleeve, the canary started swapping in the
old sleeve without its material, so it rendered as an opaque grey sheet. The watchdog still stopped
the run, correctly naming a wrong material, not the arc. A stop is not enough: read why it stopped.
After fixing the canary, the next run stopped on the arc (0.88).

**Cost.** $0.03–0.16 per check at API rates as reported by the CLI; on the subscription it counts
against usage limits instead. A full loop is about 20 checks.

## What this does not show

- **It is a regression gate more than a detector of new defects.** Blind, it did not find the arc.
  Told what to look for, it found it every time once it had the quarters. New kinds of defect still
  need a person the first time; after that they go in the pitfalls list.
- **Coverage is sampled.** Only two frames per batch get the close look. The rest are about 260 px
  wide on the contact sheet. A subtle defect that lasts a few frames between samples can slip
  through. The 973–974 poke-through is that kind of defect, and there is no canary for it yet.
- **Verdicts vary from run to run.** Clean frame 990 was flagged once in two tries before the
  "Intended" fix. The confidence the model reports is loose: real catches came back at 0.60–0.90,
  so the cutoff for acting on a fail is 0.5. A wrong stop only costs a resume.
- **Stills, not motion.** Pops or flicker between frames are only visible on the contact sheet.
- **Small samples.** These are a handful of frames and runs, not a measured accuracy.

## The absence-of-evidence problem

If the gate works, the defects it prevents never appear, and a clean run looks the same as a run
where nothing was checked. Three things counter that:

1. **Every check is logged, not only failures.** A clean run's `<out>-watch.jsonl` shows which
   frames were examined, what the judge saw ("the sleeve gloss is clean with no dark arc"), and
   that it finished. "Nothing was caught" becomes "these 63 frames were checked and passed".
2. **Canaries prove it still works.** `ALBUM_FAULT=sleeve-arc` reintroduces a known defect on
   purpose. Run it after changing the judge's prompt, model, or sampling. If the gate stops passing
   the canary, it has stopped working.
3. **Catches feed the brief.** Each stop is recorded and reviewed. Real defects join the known
   failures and false alarms join "Intended", so each run's judge knows what earlier runs learned.

## Using it

```
scripts/build_loop.sh assets/reunion/loop-manifest.json assets/reunion/renders/loop-v04 100   # watched by default
WATCH=0 scripts/build_loop.sh ...                                                              # unwatched
ALBUM_FAULT=sleeve-arc scripts/build_loop.sh assets/reunion/loop-manifest.json <scratch-out> 100 280 400   # canary: must stop
```

A stopped run prints the resume command. After a fix, rerun from that frame with the same
arguments plus `<start> [end]`.

## Next

- Add canaries for the other known failures, starting with prints poking through during the
  flip-back (the 973–974 defect).
- Add a motion check: flag unexpected pixel jumps between consecutive rendered frames, with no
  model call needed.
- When the choreography hasn't changed, compare each frame against the last accepted render's
  frame, since the pipeline is deterministic.
