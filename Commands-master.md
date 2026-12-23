[Commands](Commands) > master

# master

Brings a file to a loudness preset from `loudness.json`, resampled to 48 kHz, with before and after numbers. Since 0.2.0 it applies one plain gain wherever the peaks allow it (`normalization` is `linear`, and `gain_db` says how much), so the piece keeps its dynamics. When they do not, it runs ffmpeg's two-pass `loudnorm`, which re-levels the piece, and the warning says by how much to lower the target instead ([below](#when-one-gain-is-not-enough)). Options: `--preset` (default `streaming`), `--lufs` and `--tp` (override the targets), `--lra` (squeeze the loudness range to this many LU; without it the range stays), `--peak` (gain only, below), `--rate` (default 48000), `--out` (default `<input name>_<preset>.wav` beside the input). WAV output is 24-bit. `lra_hint` is the preset's advice on how much loudness range suits the destination.

```sh
python mw.py master take.wav --preset streaming --out out/take_streaming.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_streaming.wav",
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

`"normalization": "linear"` means one gain for the whole file, so the dynamics are unchanged. The same take to `game-music`:

```sh
python mw.py master take.wav --preset game-music --out out/take_game.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_game.wav",
 "preset": "game-music",
 "target": {
  "lufs": -18,
  "true_peak": -1.0
 },
 "preset_note": "music assets for a game, mastered consistently below the full mix; balance in the engine mixer.",
 "lra_hint": "narrow for beds heard for minutes under sound effects; let one-shot cues swell",
 "normalization": "linear",
 "gain_db": -2.0,
 "before": {
  "lufs_i": -16.0,
  "true_peak_dbtp": -4.3,
  "lra": 1.9
 },
 "after": {
  "lufs_i": -18.0,
  "true_peak_dbtp": -6.3,
  "lra": 1.8,
  "duration_s": 45.0,
  "sample_rate": 48000
 },
 "warnings": []
}
[exit 0]
```

With `--lufs` or `--tp` and no `--preset`, the result is named `custom`, with no preset note or hint (0.1.0 called it `streaming`). The default file name is then `<input name>_custom.wav`:

```sh
python mw.py master take.wav --lufs -20 --tp -2 --out out/take_minus20.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_minus20.wav",
 "preset": "custom",
 "target": {
  "lufs": -20.0,
  "true_peak": -2.0
 },
 "preset_note": null,
 "lra_hint": null,
 "normalization": "linear",
 "gain_db": -4.0,
 "before": {
  "lufs_i": -16.0,
  "true_peak_dbtp": -4.3,
  "lra": 1.9
 },
 "after": {
  "lufs_i": -20.0,
  "true_peak_dbtp": -8.3,
  "lra": 1.8,
  "duration_s": 45.0,
  "sample_rate": 48000
 },
 "warnings": []
}
[exit 0]
```

Without `--out`, the file is written beside the input. This one is a steady test tone. Before 0.2.0 loudnorm re-levelled such a tone; now it gets one gain like any other file:

```sh
python mw.py master tone.wav --preset broadcast
```

```text
{
 "ok": true,
 "out": "<work>/tone_broadcast.wav",
 "preset": "broadcast",
 "target": {
  "lufs": -23,
  "true_peak": -1.0
 },
 "preset_note": "EBU R128 v5.0 (Nov 2023): -23 LUFS +-0.5 LU.",
 "lra_hint": "moderate: narrower than cinema, wider than phones",
 "normalization": "linear",
 "gain_db": -9.7,
 "before": {
  "lufs_i": -13.3,
  "true_peak_dbtp": -5.2,
  "lra": 0.0
 },
 "after": {
  "lufs_i": -23.3,
  "true_peak_dbtp": -14.9,
  "lra": 0.0,
  "duration_s": 12.0,
  "sample_rate": 48000
 },
 "warnings": []
}
[exit 0]
```

### When one gain is not enough

The take peaks at -4.3 dBTP, so it can rise 3.3 dB before it passes the ceiling. A target of -8 LUFS needs 8 dB:

```sh
python mw.py master take.wav --lufs -8 --out out/take_loud.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_loud.wav",
 "preset": "custom",
 "target": {
  "lufs": -8.0,
  "true_peak": -1.0
 },
 "preset_note": null,
 "lra_hint": null,
 "normalization": "dynamic",
 "gain_db": null,
 "before": {
  "lufs_i": -16.0,
  "true_peak_dbtp": -4.3,
  "lra": 1.9
 },
 "after": {
  "lufs_i": -8.1,
  "true_peak_dbtp": -1.0,
  "lra": 1.7,
  "duration_s": 45.0,
  "sample_rate": 48000
 },
 "warnings": [
  "loudnorm changed the dynamics (dynamic mode): the target needs +8.0 dB and the peaks allow +3.3. To keep them, lower the target by 4.7 dB."
 ]
}
[exit 0]
```

The file lands on the target, but quiet and loud parts moved closer together. Follow the warning to keep them as they were ([Errors](Errors-master-says-dynamic)).

An unknown preset lists the eight names:

```sh
python mw.py master take.wav --preset spotify
```

```text
{
 "ok": false,
 "command": "master",
 "error": "unknown preset spotify; choose from apple, broadcast, broadcast-us, game-console-mix, game-mobile-mix, game-music, streaming, web-video"
}
[exit 1]
```

### A pre-master for a mastering engineer

`--peak -6` applies one gain so the sample peak sits at -6 dBFS: no loudnorm, no limiter, and the source's sample rate (44.1 kHz here). The default name is `<input name>_premaster.wav`.

```sh
python mw.py master take.wav --peak -6 --out out/take_premaster.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_premaster.wav",
 "mode": "peak",
 "gain_db": -1.66,
 "before": {
  "lufs_i": -16.0,
  "sample_peak_db": -4.343293,
  "true_peak_dbtp": -4.3
 },
 "after": {
  "lufs_i": -17.7,
  "sample_peak_db": -6.003292,
  "true_peak_dbtp": -6.0,
  "sample_rate": 44100
 },
 "warnings": [],
 "next": "hand this to the mastering engineer with the reference and the destination; do not master it again here"
}
[exit 0]
```

```sh
python mw.py master take.wav --peak 3 --out out/x.wav
```

```text
{
 "ok": false,
 "command": "master",
 "error": "--peak is a level in dBFS at or below 0, such as -6"
}
[exit 1]
```

### One gain for several files

New in 0.1.17. `--shared-gain` takes two or more files, applies one gain with no limiter so their level differences stay, and lands the loudest on the target. `--out` is a folder. Use it for a set of cues the engine or film mix balances later:

```sh
python mw.py master take.wav quiet_end.wav --shared-gain --preset game-music --out out/shared
```

```text
{
 "ok": true,
 "mode": "shared-gain",
 "preset": "game-music",
 "target": {
  "lufs": -18,
  "true_peak": -1.0
 },
 "gain_db": -2.0,
 "files": [
  {
   "file": "take.wav",
   "out": "<work>/out/shared/take_shared.wav",
   "before_lufs": -16.0,
   "after": {
    "lufs_i": -18.0,
    "true_peak_dbtp": -6.3,
    "lra": 1.8,
    "duration_s": 45.0,
    "sample_rate": 48000
```

19 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-master-1.txt).

The two files stay 5.8 LU apart, before and after. Several files without the option, one file with it, and the option with `--peak` are refused:

```sh
python mw.py master take.wav quiet_end.wav --out out/x
python mw.py master take.wav --shared-gain --out out/x
python mw.py master take.wav quiet_end.wav --shared-gain --peak -6 --out out/x
```

```text
{
 "ok": false,
 "command": "master",
 "error": "master takes one file; for several, add --shared-gain"
}
[exit 1]
{
 "ok": false,
 "command": "master",
 "error": "--shared-gain needs two or more files"
}
[exit 1]
{
 "ok": false,
 "command": "master",
 "error": "--shared-gain sets its gain from loudness; it cannot be combined with --peak"
}
[exit 1]
```
