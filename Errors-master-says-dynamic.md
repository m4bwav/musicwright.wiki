[Errors and Edge Cases](Errors-and-Edge-Cases) > master says "dynamic"

# master says "dynamic"

`master` runs ffmpeg's `loudnorm` twice and asks for one linear gain (`linear=true`). When loudnorm declines, `normalization` is `"dynamic"`. There are two reasons, and since 0.1.1 the warning names the one that applies:

- The source has almost no loudness range (its first-pass LRA is under 1 LU), as a steady tone or drone has. loudnorm then used dynamic mode whichever way the gain went: turning the steady test tone down to `broadcast` ([Commands](Commands-master)) and turning it up 1.3 LU both came back dynamic. The warning says peaks were not the cause.
- Otherwise the warning is "loudnorm fell back to dynamic mode (the target needs more gain than the peaks allow); dynamics were changed. Lower the target or accept it." (from the code; no run here met it).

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
 "normalization": "dynamic",
 "before": {
  "lufs_i": -13.3,
  "true_peak_dbtp": -5.2,
  "lra": 0.0
 },
 "after": {
  "lufs_i": -12.0,
  "true_peak_dbtp": -3.6,
  "lra": 0.0,
  "duration_s": 12.0,
  "sample_rate": 48000
 },
 "warnings": [
  "loudnorm used dynamic mode on a source with almost no loudness range (LRA 0.0), as it does on steady tones and drones; peaks were not the cause. Check the result's level; the sound is usually unchanged."
 ]
}
[exit 0]
```

Files whose measured range was above zero (the stand-in take at 1.9 LU, the joined score at 8.3 LU, the trimmed download at 0.3 LU) got `linear` for every target tried. The numbers still landed on the target here (-23.0 and -12.0 LUFS). The produce skill's advice for fades follows from this: fade before `master` when it reports `linear`, after it when it reports `dynamic`.
