[Commands](Commands) > compare

# compare

New in 0.1.1. `mixcheck` on a take and a reference the user owns, then the take minus the reference: loudness, PLR, contour spread, each band and the correlation. Option: `--lowest`. The bands are relative to each file's own level, so a loudness gap does not move them.

```sh
python mw.py compare take.wav out/score.wav
```

<details><summary>The output (Windows run)</summary>

```text
{
 "ok": true,
 "take": {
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
    -16.0,
```

105 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-compare-1.txt).

</details>

The `reading` repeats the skill's rule: rank takes only on loudness-matched copies ([preview](Commands-preview)), and use a reference for the idea, not to copy its spectrum.
