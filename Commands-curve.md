[Commands](Commands) > curve

# curve

New in 0.1.7, for film cues. Ranks takes against a target loudness shape: per-second short-term loudness against the interpolated `--shape`, rms error after removing the level offset, correlation, the worst second and the mean error per span. Shape points are `time:lufs`, with time in seconds, a percent of the take, or `end`. `--absolute` scores the level too. The first 3 seconds are skipped, since short-term loudness needs a full window.

The stand-ins are 40-second 220 Hz tones, `arc.wav` rising and falling and `level.wav` steady:

```sh
ffmpeg -v error -f lavfi -i "aevalsrc='0.3*sin(2*PI*220*t)*(0.08+0.92*sin(PI*t/40))':s=48000:d=40" -ac 2 arc.wav
ffmpeg -v error -f lavfi -i "aevalsrc='0.15*sin(2*PI*220*t)':s=48000:d=40" -ac 2 level.wav
python mw.py curve level.wav arc.wav --shape 0:-30,10:-18,50%:-14,end:-24
```

```text
[exit 0]
[exit 0]
{
 "ok": true,
 "shape": "0:-30,10:-18,50%:-14,end:-24",
 "absolute": false,
 "takes": [
  {
   "file": "arc.wav",
   "duration_s": 40.0,
   "offset_lu": 0.6,
   "rms_error_lu": 1.48,
   "correlation": 0.94,
   "worst_s": 40,
   "worst_error_lu": -5.0,
   "spans": [
    {
     "from_s": 0.0,
     "to_s": 10.0,
     "target_lufs": [
```

69 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-curve-1.txt).

`arc.wav` ranks first, at 1.48 LU rms and correlation 0.94; the steady tone misses by 3.35 LU, and its correlation is null because its loudness never moves. The output's `reading` calls under about 2 LU a follow and over 4 a miss; the project's research notes say those lines have not been judged on real cues. With `--absolute`, the offset stays in the score:

```sh
python mw.py curve arc.wav --shape 0:-30,10:-18,50%:-14,end:-24 --absolute
```

<details><summary>The output</summary>

```text
{
 "ok": true,
 "shape": "0:-30,10:-18,50%:-14,end:-24",
 "absolute": true,
 "takes": [
  {
   "file": "arc.wav",
   "duration_s": 40.0,
   "offset_lu": 0.0,
   "rms_error_lu": 1.61,
   "correlation": 0.94,
   "worst_s": 40,
   "worst_error_lu": -4.4,
   "spans": [
    {
     "from_s": 0.0,
     "to_s": 10.0,
     "target_lufs": [
      -30.0,
      -18.0
```

28 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-curve-2.txt).

</details>

The errors are on [Errors](Errors-curve).
