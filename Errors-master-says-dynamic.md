[Errors and Edge Cases](Errors-and-Edge-Cases) > master says "dynamic"

# master says "dynamic"

`"normalization": "dynamic"` means that ffmpeg's `loudnorm` re-levelled the piece: quiet and loud parts moved closer together. Since 0.2.0 that happens in two cases only:

- The target needs more gain than the peaks allow. The warning gives both numbers and says by how much to lower the target to keep the dynamics.
- You asked for it with `--lra`, which squeezes the loudness range to that many LU.

In every other case `master` applies one gain to the whole file and says `linear`.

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

Here -12.7 LUFS is the loudest target that keeps the take as it is: `--lufs -12.7`.

A steady tone or a drone, which used to come back dynamic whichever way the gain went, gets one gain now:

```sh
python mw.py master tone.wav --lufs -12 --tp -1 --out out/tone_up.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/tone_up.wav",
 "preset": "custom",
 "target": {
  "lufs": -12.0,
  "true_peak": -1.0
 },
 "preset_note": null,
 "lra_hint": null,
 "normalization": "linear",
 "gain_db": 1.3,
 "before": {
  "lufs_i": -13.3,
  "true_peak_dbtp": -5.2,
  "lra": 0.0
 },
 "after": {
  "lufs_i": -12.3,
  "true_peak_dbtp": -3.9,
  "lra": 0.0,
  "duration_s": 12.0,
  "sample_rate": 48000
 },
 "warnings": []
}
[exit 0]
```

## Before 0.2.0

`master` handed every file to `loudnorm` with a loudness range of 11 LU as its target. A source with a wider range than that, or with almost none, came back dynamic even when one gain would have done. A file mastered with an older version and reported as `dynamic` is worth mastering again.

Fades: fade before `master` when it reports `linear`, after it when it reports `dynamic`.
