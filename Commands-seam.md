[Commands](Commands) > seam

# seam

Scores how audible a file's loop point is, on the channel where it is worst (`channel`). `seam_jump` is the difference between the last and the first sample (16-bit), `p99_step` the file's own 99th-percentile sample-to-sample step, `ratio` the first over the second, `level_jump_db` the level at the start against the level at the end, and `gap_ms` a silence at the seam that the music has nowhere else. Each end's level is read from a robust line (Theil-Sen) through the 50 ms window levels over half a second, taken at the seam, so one drum hit on the first beat, or a swell running through the seam, does not count as a jump. Verdicts: "clean" (ratio 2 or less, level jump under 3 dB), "check by ear" (ratio 5 or less, under 6 dB), otherwise "audible seam likely"; `why` names the fault. A file with loop points is scored where its loop joins, not at its ends. Files that are not 16-bit WAV are converted first. Before 0.2.0 only the left channel was read, and silence at the seam went unnoticed.

A tone cut mid-cycle, the loop above, and its OGG:

```sh
python mw.py seam hardcut.wav out/take_loop.wav out/take_loop.ogg
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "hardcut.wav",
   "seam_jump": 4084,
   "p99_step": 236,
   "ratio": 17.31,
   "level_jump_db": 0.0,
   "gap_ms": 0.0,
   "verdict": "audible seam likely",
   "why": [
    "the waveform jumps at the seam by 17.31 times the file's usual step"
   ],
   "channel": 1,
   "samples": 96027,
   "rate": 48000
  },
  {
   "file": "out/take_loop.wav",
   "seam_jump": 262,
   "p99_step": 308,
   "ratio": 0.85,
   "level_jump_db": 1.29,
   "gap_ms": 0.0,
   "verdict": "clean",
   "why": [],
   "channel": 1,
   "samples": 1440000,
   "rate": 48000
  },
  {
   "file": "out/take_loop.ogg",
   "seam_jump": 315,
   "p99_step": 311,
   "ratio": 1.01,
   "level_jump_db": 1.27,
   "gap_ms": 0.0,
   "verdict": "clean",
   "why": [],
   "channel": 1,
   "samples": 1440000,
   "rate": 48000
  }
 ]
}
[exit 0]
```

A real level step still reads as a seam: a tone at full level for five seconds and half level for five more, so the loop point jumps back up 6 dB:

```sh
ffmpeg -v error -f lavfi -i "aevalsrc='0.4*sin(2*PI*440*t)*if(lt(t,5),1,0.5)':s=48000:d=10" step.wav
python mw.py seam step.wav
```

```text
[exit 0]
{
 "ok": true,
 "files": [
  {
   "file": "step.wav",
   "seam_jump": 377,
   "p99_step": 754,
   "ratio": 0.5,
   "level_jump_db": 6.02,
   "gap_ms": 0.0,
   "verdict": "audible seam likely",
   "why": [
    "the level changes by +6.0 dB across the seam"
   ],
   "channel": 1,
   "samples": 480000,
   "rate": 48000
  }
 ]
}
[exit 0]
```

The samples meet smoothly (ratio 0.5), but the level jump of 6.02 dB makes it "audible seam likely".

### `--chords`

New in 0.1.18. Compares the notes in the file's last and first second. It is reported only: nothing is calibrated, so there is no flag or threshold.

```sh
python mw.py seam a.wav --chords
```

```json
{
 "ok": true,
 "files": [
  {
   "file": "a.wav",
   "seam_jump": 215,
   "p99_step": 205,
   "ratio": 1.05,
   "level_jump_db": -0.0,
   "verdict": "clean",
   "chords": {
    "similarity": 1.0,
    "tail_pitches": [
     "A",
     "E",
     "G#"
    ],
    "head_pitches": [
     "A",
     "E",
     "G#"
    ],
    "window_s": 1.0,
    "note": "uncalibrated: a low value means the ends use different notes, which can still be a good chord change; judge by ear"
   }
  }
 ]
}
```
