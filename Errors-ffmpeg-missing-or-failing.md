[Errors and Edge Cases](Errors-and-Edge-Cases) > ffmpeg missing or failing

# ffmpeg missing or failing

With no ffmpeg on `PATH` and no `MUSICWRIGHT_FFMPEG`, an audio command names the first tool it looked for (`measure` asks ffprobe first):

```sh
python mw.py measure take.wav
```

```text
{
 "ok": false,
 "command": "measure",
 "error": "ffprobe not found on PATH; install ffmpeg (winget install ffmpeg, brew install ffmpeg, apt install ffmpeg) or set MUSICWRIGHT_FFMPEG"
}
[exit 1]
```

When ffmpeg runs and fails, the error is `ffmpeg failed (<code>):` followed by the last six lines of ffmpeg's own error output. In 0.1.0's runs the code was 254 on Linux and 4294967294 on Windows for the same failure (printed unsigned there), and the program's name is `ffmpeg.EXE` on Windows.

### mixcheck and ffmpeg 7.0

On Linux with the static ffmpeg 7.0.2 build from johnvansickle.com, 0.1.1's `mixcheck` stopped on `take.wav` (44.1 kHz) and `take_s1.flac` (8 kHz), and so did `compare`, which runs it. ffmpeg aborted at the end of the file (code -6) with `Assertion best_input >= 0 failed at src/fftools/ffmpeg_filter.c:1923`, and `mixcheck` printed that as its `error` and exited 1. The abort comes when the 48 kHz stream `mixcheck` analyses does not end on a whole second (the 0.1.2 CHANGELOG). Since 0.1.2, when ffmpeg's error names `best_input`, `mw.py` pads a copy of the file with silence to the next whole second at 48 kHz and measures that. The same command on the same build now prints:

```sh
python mw.py mixcheck take.wav hot.wav
```

<details><summary>The output (Linux run, ffmpeg 7.0.2)</summary>

```text
{
 "ok": true,
 "files": [
  {
   "file": "take.wav",
   "duration_s": 45.0,
   "lufs_i": -16.0,
   "true_peak_dbtp": -4.3,
   "plr_db": 11.7,
   "psr_db": 10.9,
   "contour": {
    "short_term_p10": -17.1,
    "short_term_median": -16.0,
    "short_term_p90": -15.2,
    "spread_lu": 1.9,
    "loudest_10s_at_s": 24,
    "by_tenth_lufs": [
     -15.6,
     -16.0,
     -16.0,
```

76 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Errors-ffmpeg-missing-or-failing-1.txt).

</details>

Those numbers are the Windows run's (ffmpeg 9.0.1, where no padding is needed; [Commands](Commands-mixcheck)), and `compare` matched too. The padding is silence, and on a file that is not whole seconds long it lowered the loudness 0.1.2 read and rounded `duration_s` up. Since 0.1.3 the padded copy is still measured for the bands, stereo and contour, but integrated loudness and true peak come from the original file, and `duration_s` is the file's real length. A 3.5-second 44.1 kHz tone shows it:

```sh
ffmpeg -v error -f lavfi -i "sine=frequency=440:sample_rate=44100:duration=3.5" -ac 2 part35.wav
python mw.py mixcheck part35.wav
```

<details><summary>The output (Linux run, ffmpeg 7.0.2)</summary>

```text
[exit 0]
{
 "ok": true,
 "files": [
  {
   "file": "part35.wav",
   "duration_s": 3.5,
   "lufs_i": -21.8,
   "true_peak_dbtp": -21.1,
   "plr_db": 0.7,
   "psr_db": 0.7,
   "contour": {
    "short_term_p10": -21.8,
    "short_term_median": -21.8,
    "short_term_p90": -21.8,
    "spread_lu": 0.0,
    "loudest_10s_at_s": 0,
    "by_tenth_lufs": []
   },
   "bands_db": {
```

27 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Errors-ffmpeg-missing-or-failing-2.txt).

</details>

The Windows run printed the same `duration_s` (3.5), `lufs_i` (-21.8), `true_peak_dbtp` (-21.1) and flags. 0.1.2 on the 7.0.2 build, run once by hand for this page, read the same file as 4 seconds at -22.0 LUFS. Since 0.1.6 the short-term contour drops the seconds that reach into the padding, so both builds print -21.8 (0.1.3 printed -22.5 on 7.0.2). What still differs on the padded copy is the near-empty bands (`sub` -51.5 against -54.4 dB).

`mixcheck --lowest C4` on the 8 kHz mono `take_s1.flac` passes with the same flags and `below_lowest` on both builds, and its bands agree within 0.2 dB down to `mid`; the near-empty presence and sibilance bands (under -70 dB) differ by a few dB. Since 0.1.6 its true peak agrees too: -10.5 dBTP and a `plr_db` of 7.5 on both builds, as `measure` reads it ([Commands](Commands-measure)). 0.1.3 to 0.1.5 printed -13.5 on the normal pass, because the stereo layout spread back up the filter graph, and 0.1.2 printed -13.5 on both builds. The 48 kHz `wide.wav` and `monobass` passed on the 7.0.2 build in 0.1.1 already. A snapshot build from the same site (N-71064, 2024) aborted the same way in 0.1.1; it was not rerun for 0.1.2 or 0.1.3. With 0.1.1 and such a build, convert the file to 48 kHz first (`python mw.py edit take.wav --rate 48000 --out take48.wav`; not run for this wiki), or use another ffmpeg.

### Output folders

Since 0.1.1 the commands that write a file create a missing `--out` folder: `master`, `edit`, `join`, `loop`, `duck` and `sheet`, and the new commands that write files. In 0.1.0, `master`, `edit`, `join`, `loop` and `duck` failed with ffmpeg's "No such file or directory":

```sh
python mw.py master take.wav --preset streaming --out new/folder/take_streaming.wav
```

```text
{
 "ok": true,
 "out": "<work>/new/folder/take_streaming.wav",
 "preset": "streaming",
 "target": {
  "lufs": -14,
  "true_peak": -1.0
 },
 "preset_note": "Spotify normalises to -14 LUFS; keep TP below -1 dBTP (-2 if the master is louder than -14). YouTube turns loud tracks down to about -14.",
 "lra_hint": "wide is fine: normalisation turns loud masters down, so dynamics cost nothing here",
 "normalization": "linear",
 "gain_db": 2.0,
 "before": {
  "lufs_i": -16.0,
  "true_peak_dbtp": -4.3,
  "lra": 1.9
 },
 "after": {
  "lufs_i": -14.0,
  "true_peak_dbtp": -2.3,
  "lra": 1.8,
  "duration_s": 45.0,
  "sample_rate": 48000
 },
 "warnings": []
}
[exit 0]
```

`gen` creates `--out` only for a real run, after it has checked the recipe and the options; a dry run creates nothing. After the `gen` errors below, `takes/` did not exist, and `music/none/` did, made by the two runs against a closed port (Linux run):

```text
takes exists: False
music/none exists: True
```
