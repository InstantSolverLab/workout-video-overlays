# Workout Video Overlays

A Claude skill that adds follow-along overlays to a workout or fitness video. You give Claude the video; it plans the overlays with you, then renders a new copy of the video with them burned in.

- **Rep counter** — counts reps from the athlete's actual movement and ticks up on screen as each rep finishes.
- **Follow-along timer** — a ring clock counts down every work and rest interval, with a WORK/REST pill, a "Next up" card (with a thumbnail of the coming move) during rests, a progress bar across the top, and optional beeps.
- **Exercise labels** — the exercise name, duration, round and rep target slide in when each new movement starts.

Nothing is cut and the timing of the video never changes. The original file is never modified.

---

## How it works

Claude follows five phases, written out in [`SKILL.md`](SKILL.md):

1. **Gather** — reads the whole transcript (or your captions file), looks at contact sheets of every part of the video, and measures how much the picture moves to find work and rest stretches. It picks up exercise names, rest and "go" cues, interval hints ("forty on, twenty off"), and spoken counting — counting up or counting down.
2. **Count reps** — counts each exercise from the motion in the picture, then checks every count against a rep sheet (a picture of every rep at its far point and back at the start) and against the coach's spoken count.
3. **Report and stop** — shows you the block list (times, names, rep counts and how each was checked) and the style choices, and waits for your answer.
4. **Plan, check, preview** — writes the plan, checks it for overlapping overlays and for overlays covering graphics already in the footage, and renders preview stills.
5. **Render, verify, deliver** — renders the video, then verifies frame by frame that the output equals the source plus the planned overlays, and that every beep is present.

### Rep counting

No pose model and no downloads. The counter:

1. finds the area where the person moves the most (or uses a box you give it),
2. isolates the main repeating motion in that area and measures its rhythm,
3. filters the motion to that rhythm, so a move with two bumps per rep (like a jumping jack) still reads as one cycle,
4. counts a rep only when the body completes the cycle: start → far point → back to start.

A rep cut off by an edit isn't counted, pauses add nothing, and a window that crosses a camera cut is flagged and marked low confidence. When a count can't be confirmed, the skill leaves the counter off that exercise rather than showing a wrong number.

---

## Install

### Claude (claude.ai / desktop app)

Download this repository, zip the `workout-video-overlays` folder containing `SKILL.md`, and upload it as a skill in Claude's settings (skills must be enabled for your account or organization).

### Claude Code

```bash
git clone https://github.com/instantsolverlab/workout-video-overlays.git ~/.claude/skills/workout-video-overlays
```

### Requirements

- `ffmpeg` and `ffprobe`
- Python 3 with `numpy`, `opencv-python` and `Pillow`
- Optional: `faster-whisper` for transcription. If it isn't available, give Claude a captions file (`.srt` / `.vtt`) instead, or let it plan from the picture alone.

---

## Using it

Attach a workout video and ask, for example:

> Add a rep counter, interval timer and exercise labels to this workout.

> Put a follow-along timer with "next up" previews on this HIIT video, no beeps.

> Label each exercise in this video and count the reps on the squats and push-ups.

Claude will review the video and come back with a plan like this before rendering anything:

```
| Block | Time      | Kind      | Name (source)        | Reps (check)                     |
| W1    | 0:45-1:25 | work 40 s | Squats (said 0:41)   | 18 (sheet OK, coach counted 18)  |
| R1    | 1:25-1:45 | rest 20 s | next up: Push-ups    | -                                |
| W2    | 1:45-2:25 | work 40 s | Push-ups (said 1:30) | 14 (sheet OK)                    |
| W3    | 2:45-3:25 | work 40 s | Plank (said 2:30)    | no counter: static hold          |
```

You choose which overlays to show, light or dark cards, accent colour, positions and beeps, and whether to show a rep target ("/ 12").

---

## Running the tool by hand

The tool, `fit.py`, is embedded at the end of `SKILL.md`. Extract it with:

```bash
python3 - SKILL.md fit.py <<'EOF'
import re, sys
fence = '`' * 3
md = open(sys.argv[1], encoding='utf-8').read()
m = re.search(r'<!-- fit\.py:begin -->\s*' + fence + r'python\n(.*?)\n' + fence + r'\s*<!-- fit\.py:end -->', md, re.S)
open(sys.argv[2], 'w', encoding='utf-8').write(m.group(1) + '\n')
EOF
```

Commands:

```bash
python3 fit.py probe   IN
python3 fit.py transcribe IN WORK [--captions F.srt]
python3 fit.py scan    IN WORK                      # contact sheets, motion curve, work/rest, cuts
python3 fit.py extract WORK                         # names, cues, spoken counts -> cues.json
python3 fit.py reps    IN WORK --id W1 --start 6 --end 26 [--roi x,y,w,h] [--count-at top|bottom]
python3 fit.py frames  IN OUTDIR --start A --end B [--fps N] [--grid]
python3 fit.py check   PLAN.json                    # overlaps, gaps, uneven reps, overlay collisions
python3 fit.py preview PLAN.json WORK
python3 fit.py render  PLAN.json
python3 fit.py verify  PLAN.json WORK
python3 fit.py describe PLAN.json OUTDIR            # workout list + YouTube chapters
```

A minimal plan:

```json
{
  "input": "hiit.mp4",
  "output": "hiit_overlays.mp4",
  "theme": {"style": "light", "accent": "#F0543C", "rest": "#2E9E72"},
  "options": {"timer_position": "top-right", "reps_position": "top-left", "beeps": "none"},
  "avoid": [{"what": "instructor name tag", "start": 49.5, "end": 50.5, "box": [200, 480, 920, 170]}],
  "blocks": [
    {"id": "W1", "kind": "work", "name": "Squats", "start": 45.0, "end": 85.0, "reps": [47.1, 49.2], "rep_target": 18},
    {"id": "R1", "kind": "rest", "start": 85.0, "end": 105.0}
  ]
}
```

`reps` comes from the `times` list that `reps` writes. `avoid` lists graphics already in the footage (measure them with `frames --grid`) so `check` can warn when an overlay would cover them.

---

## Limits

- Rep counting works best with one athlete, a fixed camera and a clear, repeating movement. Camera moves, cuts mid-set, several people in frame, tiny movements and irregular tempo make it unreliable.
- Reps are counted as movement, not judged for form. Partial reps count as reps.
- Holds and stretches (plank, wall sit) look like rest to the motion detector; the transcript and a look at the footage decide.
- Overlays are burned in. Changing one means rendering again from the source.
- 10-bit or HDR sources come out as 8-bit SDR.
