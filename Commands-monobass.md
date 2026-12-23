[Commands](Commands) > monobass

# monobass

New in 0.1.1. A Linkwitz-Riley crossover (`--hz`, default 160): above it both channels are kept as they are; below it the mid signal goes to both channels. It prints `mixcheck`'s stereo numbers before and after. Options: `--out` (required), `--hz`.

```sh
python mw.py monobass wide.wav --out out/wide_monobass.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/wide_monobass.wav",
 "hz": 160.0,
 "before": {
  "correlation": -0.38,
  "low_correlation": -1.0,
  "mono_fold_db": -5.1
 },
 "after": {
  "correlation": 1.0,
  "low_correlation": null,
  "mono_fold_db": -0.0
 },
 "warnings": [],
 "next": "listen: the low end should sit centred and firmer; nothing above the crossover changes"
}
[exit 0]
```

The correlation went from -0.38 to 1.0, and `low_correlation` became null: no low end was left to measure. The stand-in's bass was in exactly opposite phase, so its mid is silence, and the fold removed it. Measuring the result shows the loudness falling from -11.6 to -14.7 LUFS:

```sh
python mw.py mixcheck out/wide_monobass.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "out/wide_monobass.wav",
   "duration_s": 20.0,
   "lufs_i": -14.7,
   "true_peak_dbtp": -11.5,
   "plr_db": 3.2,
   "psr_db": 3.2,
   "contour": {
    "short_term_p10": -14.7,
    "short_term_median": -14.7,
    "short_term_p90": -14.7,
    "spread_lu": 0.0,
    "loudest_10s_at_s": 0,
    "by_tenth_lufs": [
     -120.0,
     -14.7,
     -14.7,
```

37 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-monobass-1.txt).

On real renders the lows are rarely in full opposite phase; listen to the result either way.
