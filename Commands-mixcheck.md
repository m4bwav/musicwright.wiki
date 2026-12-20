[Commands](Commands) > mixcheck

# mixcheck

New in 0.1.1. One ffmpeg pass per file gives what a mix engineer listens for, and flags to listen for. It reads the mid signal in seven bands (sub 20-60 Hz, bass 60-250, lowmid 250-500, mid 500-2000, presence 2-5 kHz, sibilance 5-10 kHz, air 10-16 kHz) against the whole, the peak-to-loudness ratio (`plr_db`, true peak minus integrated loudness), a short-term loudness contour (10th, 50th and 90th percentile, the loudest 10 seconds, one value per tenth of the file), the stereo correlation, how much a mono speaker loses (`mono_fold_db`) and the correlation under 120 Hz. Option: `--lowest NOTE`, the lowest note the brief's instruments play.

| Flag | Fires when (from the code) |
|---|---|
| OVER-LIMITED | `plr_db` under 8 |
| FLAT | longer than 90 s and the short-term loudness spread is under 2 LU |
| MUDDY | 250-500 Hz more than 3 dB above the average of bass and mid, when the bass band is above -15 dB |
| BRIGHT | 2-5 kHz above -10 dB against 200 Hz-2 kHz for half the playing time |
| MONO-LOSS | stereo correlation under 0 |
| LOW-WIDE | correlation under 120 Hz below 0.7 |
| BELOW-RANGE | with `--lowest`: energy from a whole tone under that note down to 0 Hz above -15 dB |

How often each fired on 78 real AI renders is in musicwright-produce's `references/mixing.md`. The flags say what to listen for, not whether a take is good; the 0.1.1 listening checks moved BRIGHT to a fatigue pointer ([Versions](Versions-and-Upgrading#011-2026-10-23)). The stand-in take and the clipped tone:

```sh
python mw.py mixcheck take.wav hot.wav
```

<details><summary>The output (Windows run)</summary>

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

76 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-mixcheck-1.txt).

</details>

The take's 220 Hz tone sits in the lowmid band, so it reads MUDDY (6.1 dB); the clipped tone has a peak-to-loudness ratio of 2.2 dB. Any pure tone reads OVER-LIMITED, because a sine's peak is only 3 dB above its level. A brief for a solo flute, against `take_s1.flac`, a G3 tone under the flute's range:

```sh
python mw.py mixcheck take_s1.flac --lowest C4
```

<details><summary>The output (Windows run)</summary>

```text
{
 "ok": true,
 "files": [
  {
   "file": "take_s1.flac",
   "duration_s": 8.0,
   "lufs_i": -18.0,
   "true_peak_dbtp": -10.5,
   "plr_db": 7.5,
   "psr_db": 6.6,
   "contour": {
    "short_term_p10": -19.1,
    "short_term_median": -19.1,
    "short_term_p90": -17.1,
    "spread_lu": 2.0,
    "loudest_10s_at_s": 0,
    "by_tenth_lufs": []
   },
   "bands_db": {
    "sub": -40.9,
```

41 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-mixcheck-2.txt).

</details>

`below_lowest` reads -3.5 dB under 233.1 Hz (a whole tone under C4), so BELOW-RANGE fires. A stereo stand-in whose 55 Hz bass is in opposite phase in the two channels:

```sh
python mw.py mixcheck wide.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "wide.wav",
   "duration_s": 20.0,
   "lufs_i": -11.6,
   "true_peak_dbtp": -6.1,
   "plr_db": 5.5,
   "psr_db": 5.5,
   "contour": {
    "short_term_p10": -11.6,
    "short_term_median": -11.6,
    "short_term_p90": -11.6,
    "spread_lu": 0.0,
    "loudest_10s_at_s": 3,
    "by_tenth_lufs": [
     -120.0,
     -11.6,
     -11.6,
```

47 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-mixcheck-3.txt).

On Linux with the static ffmpeg 7.0.2 build, 0.1.1's `mixcheck` stopped with an ffmpeg assertion on the 44.1 kHz and 8 kHz files above. Since 0.1.2 it pads a copy to whole seconds and measures again; on that build `take.wav` and `hot.wav` print the same numbers as the Windows run. Since 0.1.3 `duration_s` is the file's real length (3.5, not 4, for a 3.5-second file). Since 0.1.6 loudness and true peak are read from the file as it is on every path, like `measure`, so a mono file no longer reads 3 dB low (`hot.wav` printed -3.0 dBTP in 0.1.3, 0.0 now; [Errors](Errors-ffmpeg-missing-or-failing#mixcheck-and-ffmpeg-70)).
