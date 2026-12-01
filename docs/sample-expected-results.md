# Sample clips — expected 9:16 result

Reference for manually checking each bundled sample (`public/samples/`) against what the
reframing algorithm is actually designed to do (`src/core/layoutEngine.ts`,
`resolveLayoutFaces` in `src/core/VertixEngine.ts`), not a guess at "looks nice". Use this to
tell a real regression apart from the algorithm doing exactly what it's supposed to.

Three facts that shape every row below:
- **Shot type first**: all samples are treated as close shots, so they are cropped. Wide shots and shots without faces are shown whole.
- **Several panes need panel evidence**: a stacked split or a grid appears only after the faces
  have held still for about 1 s. Until then (the first second of a clip with two or more people,
  and after a cut) the whole frame is shown. People who keep moving while they talk stay in the whole frame.
- **1 or 2 faces**: 1 face fills the whole frame, 2 stack top/bottom once they are still. No
  active-speaker guessing at this count; a size-dominance version of that was
  tried and reverted (it locked onto a reporter's mic-holding arm instead of the actual speaker
  in real footage — see README's Known Limitations).
- **3 or more foreground faces**: the engine first tries to resolve a single active speaker (by face
  size dominance, then by mouth motion if sizes are close) before falling back to the ordinary grid
  if it can't tell. Faces under 35% of the largest face's area are background and never change the
  layout. (With `MANY_FACES_RULES = "tracker"` the main-subject, group and panel rules apply instead.)

| Clip | Faces | Expected framing |
|---|---|---|
| `1-speaker.mp4` — One speaker | 1 | Full 9:16 frame, chest-up crop, face anchored ~1/3 from the top (rule of thirds). Crop pans/zooms smoothly to follow him if he leans or shifts. |
| `2-speakers-a.mp4` — 2 speakers, example 1 (2 women walking outdoors) | 2 | Whole frame for about the first second, then a vertical top/bottom stack, one woman per pane. Since they're walking and turning, the crop should glide (not snap) as their positions drift, and not lose either face when they turn away from camera. Has real audio — confirm nothing changes with audio on. |
| `2-speakers-b.mp4` — 2 speakers, no audio, example 2 (office corridor, facing each other) | 2 | Shown **whole** (16:9 on a blurred copy): the two move a lot while talking, so there is no panel evidence. Intended, not a bug. |
| `2-speakers-c.mp4` — 2 speakers, no audio, example 3 (bar/counter) | 2 | Whole frame for about a second, then the vertical stack, tighter indoor framing. Crop shouldn't drift onto the countertop between the two faces. |
| `2-speakers-d.mp4` — 2 speakers, no audio, example 4 (couch conversation) | 2 | Whole frame for about a second, then the vertical stack. Closer, more static shot — good baseline for confirming panes stay stable when neither person moves much. |
| `3-speakers.mp4` — 3 speakers (meeting/interview, 3 at a table) | 3 | Whole frame for about a second, then the **3-pane grid** (2 top, 1 bottom), then a **single full-frame pane** on the woman in the middle once she talks (mouth motion; its audio track is silent, so the stricter no-audio margin applies). |

## What to flag as a real bug (not expected behavior)

- Any pane showing a frozen/stale frame while others update.
- A stacked split or grid flashing for less than half a second, outside of a cut.
- A pane's crop jumping (instantly or through a cross-dissolve) while the same person only moves
  within the shot — that should glide — or drifting onto empty background.
- Not a bug: the crop snapping to the new framing right after a hard cut in the source video
  (none of these samples has one; `node scripts/make-cut-clips.mjs` builds clips that do), or
  cross-dissolving to a new framing when the active speaker (3+ faces) switches to someone at
  least 0.15 of the frame away (`SPEAKER_SWITCH_DISTANCE` in `tracking/mainActiveSpeaker.ts`).
- For `3-speakers.mp4`: rapid flickering between single-speaker and grid layouts within a
  couple of seconds — the lock-in logic (`ACTIVE_SPEAKER_LOCK_SEC` in `tracking/mainActiveSpeaker.ts`) is meant to prevent this.
- For `3-speakers.mp4`: the crop locking onto someone who isn't actually the speaker (a bystander,
  a mic-holder) and staying there — the exact failure that got the 2-face version of this reverted;
  watch for it here too since the same size-dominance check still runs at 3+.
- Console showing `[Vertix] Detection worker unavailable` under normal conditions.
- Analytics Dashboard's Face Confidence / Motion Activity staying at zero throughout playback.
