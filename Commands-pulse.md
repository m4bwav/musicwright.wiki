[Commands](Commands) > pulse

# pulse

New in 0.1.1, standard library only. Is there a beat a percussion part can lock to: onsets from a 10 ms envelope, their spread (`ioi_cv`, the inter-onset intervals' coefficient of variation), the onset autocorrelation's peak against its median, the best tempo, how far the onsets sit from the best grid (beat, halves or thirds) against random onsets (`grid_chance`), and since 0.1.2 the median level rise over an onset (`onset_rise_db`). `pulse` is `steady`, `weak` or `none`; an `onset_rise_db` under 1 dB is a swell or a level ripple, not hits, so it is `none` with a `why`, and since 0.1.3 with no tempo or grid fields (null). No options.

```sh
python mw.py pulse take.wav m1.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "take.wav",
   "duration_s": 44.99,
   "threshold": "global",
   "onsets": 71,
   "onsets_per_min": 94.7,
   "onset_rise_db": 6.46,
   "ioi_cv": 0.01,
   "autocorr_peak": 0.92,
   "autocorr_median": -0.05,
   "autocorr_contrast": 0.97,
   "tempo_bpm": 96.0,
   "grid_deviation": 0.016,
   "grid_chance": 0.217,
   "pulse": "steady"
  },
  {
```

20 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-pulse-1.txt).

The take's kick reads steady at 96.0 bpm with `ioi_cv` 0.01, its onsets rising 6.46 dB. The slowly swelling tone `m1.wav`, which has no beat, reads `none`: its onsets rise 0.41 dB. 0.1.1 called it "steady" at 120 bpm ([Errors](Errors-pulse-on-a-sustained-tone)). Since 0.1.3 `tempo_bpm`, `grid_deviation` and `grid_chance` are null beside `none` (0.1.2 still printed 120.0, 0.02 and 0.219 there).

### Adaptive threshold

New in 0.1.6. The default global onset threshold can miss a quiet intro's hits once a loud section raises it. `--threshold adaptive` uses a moving median (median plus spread over a 3-second window). The stand-in has 3 dB hits for 12 seconds, then 30 dB hits. The global threshold found 24 onsets, and the adaptive one 47. Each row says which threshold ran.

```sh
ffmpeg -v error -f lavfi -i "aevalsrc='0.01*if(lt(mod(t,0.5),0.05),if(lt(t,12),1.41,31),1)*sin(2*PI*200*t)':s=48000:d=24" build.wav
python mw.py pulse build.wav
python mw.py pulse build.wav --threshold adaptive
```

<details><summary>The output</summary>

```text
[exit 0]
{
 "ok": true,
 "files": [
  {
   "file": "build.wav",
   "duration_s": 23.99,
   "threshold": "global",
   "onsets": 24,
   "onsets_per_min": 60.0,
   "onset_rise_db": 29.82,
   "ioi_cv": 0.0,
   "autocorr_peak": 0.96,
   "autocorr_median": -0.04,
   "autocorr_contrast": 1.0,
   "tempo_bpm": 120.0,
   "grid_deviation": 0.005,
   "grid_chance": 0.2,
   "pulse": "steady"
  }
```

27 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-pulse-2.txt).

</details>
