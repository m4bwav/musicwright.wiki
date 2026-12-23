[Errors and Edge Cases](Errors-and-Edge-Cases) > seam on a downbeat

# seam on a downbeat

0.1.1 changed `seam`'s `level_jump_db` from the first and last 50 ms to the median of 50 ms windows over the first and last half second, so that a loop starting on a drum hit would read clean (its CHANGELOG says it "no longer calls a loop that starts on a drum hit a level jump"). On the stand-in take it helped but did not get there: 3.5 dB, "check by ear". 0.1.2 reads each end's level from a robust line (Theil-Sen) through those window levels, taken at the seam, so a first-beat hit is one outlier and a swell running through the seam is music, not a jump. The 12-bar loop from 5.0 s, which starts on the kick, now reads clean:

```sh
python mw.py loop take.wav --start 5 --bars 12 --bpm 96 --xfade 1.5 --out out/take_loop.wav --ogg
```

```text
{
 "ok": true,
 "out": "<work>/out/take_loop.wav",
 "loop_length_s": 30.0,
 "loop_samples": 1440000,
 "source_window_s": [
  5.0,
  36.5
 ],
 "xfade_s": 1.5,
 "seam": {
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
 "warnings": [],
 "ogg": "<work>/out/take_loop.ogg",
 "ogg_note": "LOOPSTART/LOOPLENGTH (in samples) are read by RPG Maker and some players; Unity ignores them, so set Loop on the AudioSource and import the WAV or this OGG",
 "bars": 12,
 "bpm": 96.0
}
[exit 0]
```

| Loop | 0.1.0 level jump | 0.1.1 level jump | 0.1.1 verdict | 0.1.2 level jump | 0.1.2 verdict |
|---|---|---|---|---|---|
| 12 bars from 5.0 s (on the kick) | 4.51 dB | 3.5 dB | check by ear | 1.29 dB | clean |
| 12 bars from 5.3 s | 0.47 dB | 2.58 dB | clean | 0.3 dB | clean |
| window 2.5 to 40 s | 0.4 dB | -0.08 dB | clean | 0.27 dB | clean |
| a tone that drops to half level ([Commands](Commands-seam)) | not run | not run | | 6.02 dB | audible seam likely |

The kick here is a strong decaying hit every 0.625 s, so the first half second holds a whole attack and the last half second mostly decay; 0.1.1's median still saw that as a step. A level that really steps at the loop point still reads as a seam in 0.1.2. Read the ratio first (0.85 here); when only the level jump is high and the loop starts on a beat, listen at the seam rather than moving the start.
