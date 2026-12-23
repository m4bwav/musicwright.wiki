[Commands](Commands) > loop

# loop

Makes a seamless loop: the audio after the loop's end is crossfaded into its head, so a reverb tail carries over instead of cutting off, and the result is checked with `seam`. With `--bars N --bpm B` the loop is exactly N bars (`N x --beats-per-bar x 60 / B` seconds). Without `--bars` or `--end` it runs to the last sample. Options: `--out` (required), `--start`, `--end`, `--bars`, `--bpm`, `--beats-per-bar` (default 4), `--xfade` (default 1.5), `--intro-from` ([an intro in the same file](#an-intro-in-the-same-file)), `--rate` (default 48000), `--ogg` (also write an OGG with `LOOPSTART` and `LOOPLENGTH` tags, in samples), `--bits`. A `.wav` loop is 16-bit with dither unless you ask for 24.

Twelve bars at 96 bpm (30 seconds) from 5 seconds into the 45-second stand-in take; the window read is 31.5 seconds, the loop plus the crossfade:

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

The seam ratio (0.85) is well under 2 and the level jump 1.29 dB, so the verdict is "clean", although the loop starts on the take's kick. 0.1.1 read 3.5 dB and "check by ear" for the same loop ([Errors](Errors-seam-on-a-downbeat)). The same loop from 5.3 seconds:

```sh
python mw.py loop take.wav --start 5.3 --bars 12 --bpm 96 --out out/take_loop_b.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_loop_b.wav",
 "loop_length_s": 30.0,
 "loop_samples": 1440000,
 "source_window_s": [
  5.3,
  36.8
 ],
 "xfade_s": 1.5,
 "seam": {
  "file": "out/take_loop_b.wav",
  "seam_jump": 273,
  "p99_step": 308,
  "ratio": 0.89,
  "level_jump_db": 0.3,
  "gap_ms": 0.0,
  "verdict": "clean",
  "why": [],
  "channel": 1,
  "samples": 1440000,
  "rate": 48000
 },
 "warnings": [],
 "bars": 12,
 "bpm": 96.0
}
[exit 0]
```

Without `--bars`, the loop is the window from `--start` to `--end` (default the file's end) minus the crossfade:

```sh
python mw.py loop take.wav --start 2.5 --end 40 --out out/take_window_loop.flac
```

```text
{
 "ok": true,
 "out": "<work>/out/take_window_loop.flac",
 "loop_length_s": 36.0,
 "loop_samples": 1728000,
 "source_window_s": [
  2.5,
  40.0
 ],
 "xfade_s": 1.5,
 "seam": {
  "file": "out/take_window_loop.flac",
  "seam_jump": 71,
  "p99_step": 296,
  "ratio": 0.24,
  "level_jump_db": 0.27,
  "gap_ms": 0.0,
  "verdict": "clean",
  "why": [],
  "channel": 1,
  "samples": 1728000,
  "rate": 48000
 },
 "warnings": []
}
[exit 0]
```

```sh
python mw.py loop take.wav --bars 32 --bpm 96 --out out/x.wav
python mw.py loop take.wav --bars 8 --out out/x.wav
python mw.py loop take.wav --start 10 --end 12 --out out/x.wav
```

```text
{
 "ok": false,
 "command": "loop",
 "error": "loop needs 81.50 s of source but the file is 45.0 s; lower --bars or --start"
}
[exit 1]
{
 "ok": false,
 "command": "loop",
 "error": "--bars needs --bpm"
}
[exit 1]
{
 "ok": false,
 "command": "loop",
 "error": "loop body must be longer than the crossfade"
}
[exit 1]
```

### An intro in the same file

New in 0.2.0. `--intro-from S` keeps the take from S seconds up to `--start` as an intro that plays once, and writes the loop points into the file:

```sh
python mw.py loop take.wav --intro-from 2.5 --start 7.5 --bars 12 --bpm 96 --ogg --out out/take_intro.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_intro.wav",
 "loop_length_s": 30.0,
 "loop_samples": 1440000,
 "source_window_s": [
  2.5,
  37.5
 ],
 "xfade_s": 1.5,
 "seam": {
  "file": "out/take_intro.wav",
  "seam_jump": 146,
  "p99_step": 308,
  "ratio": 0.47,
  "level_jump_db": -0.09,
  "gap_ms": 0.0,
  "verdict": "clean",
  "why": [],
  "channel": 1,
  "samples": 1440000,
  "rate": 48000,
  "loop_points": {
   "start": 240000,
   "length": 1440000,
   "start_s": 5.0,
   "end_s": 35.0
  }
 },
 "warnings": [],
 "loop_points": {
  "start": 240000,
  "length": 1440000,
  "start_s": 5.0,
  "end_s": 35.0
 },
 "intro_note": "the intro plays once where the engine reads the file's loop points: Unity (Loop on), Godot 4 and FMOD Studio from the WAV, RPG Maker from the OGG; WebAudio takes them as loopStart and loopEnd. Any other player repeats the intro too, so check once in the engine",
 "ogg": "<work>/out/take_intro.ogg",
 "ogg_note": "LOOPSTART/LOOPLENGTH (in samples) are read by RPG Maker and some players; Unity ignores them, so set Loop on the AudioSource and import the WAV, whose loop points it reads",
 "bars": 12,
 "bpm": 96.0
}
[exit 0]
```

The points are in the WAV's `smpl` chunk and in the OGG's tags. `master`, `edit` and `monobass` carry them along; plain ffmpeg drops them or leaves them wrong. `seam` scores such a file where its loop joins.

### 16-bit dither and `--bits`

New in 0.1.18. The 16-bit WAV is dithered (triangular). `--bits 24` writes 24-bit with no dither:

```sh
python mw.py loop a.wav --bits 24 --out l24.wav
```

```json
{
 "ok": true,
 "out": "<work>/l24.wav",
 "loop_length_s": 6.5,
 "loop_samples": 312000,
 "source_window_s": [
  0.0,
  8.0
 ],
 "xfade_s": 1.5,
 "seam": {
  "file": "l24.wav",
  "seam_jump": 253,
  "p99_step": 260,
  "ratio": 0.97,
  "level_jump_db": 0.5,
  "gap_ms": 0.0,
  "verdict": "clean",
  "why": [],
  "channel": 1,
  "samples": 312000,
  "rate": 48000
 },
 "warnings": []
}
```
