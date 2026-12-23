[Workflows](Workflows) > Finishing a download

# Finishing a download

A track from a web generator that went quiet for its last 6 seconds, finished for streaming: measure, trim with a fade, master. `edit` creates `out/` when it is missing. Keep the plan and date it was made on in the ledger ([FAQ](FAQ#can-musicwright-drive-suno-or-udio)).

```sh
python mw.py measure quiet_end.wav
python mw.py edit quiet_end.wav --end 20 --fade-out 3 --out out/song.wav
python mw.py master out/song.wav --preset streaming --out out/song_master.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "quiet_end.wav",
   "duration_s": 26.0,
   "sample_rate": 48000,
   "channels": 1,
   "codec": "pcm_s16le",
   "lufs_i": -21.8,
   "lra": 1.8,
   "true_peak_dbtp": -18.1,
   "head_silence_s": 0.0,
   "tail_silence_s": 6.0,
   "gaps": [],
   "sample_peak_db": -18.063921,
   "flat_factor": 0.0,
   "warnings": [
    "6.0 s of silence at the end (render went quiet early: trim or re-roll)"
   ]
```

42 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Workflows-finishing-a-download-1.txt).

The trimmed file is 20 seconds of 24-bit WAV; `master` raised it 8.0 LU (from -22.0 to -14.0 LUFS) with one gain, and the true peak stayed far below the -1 dBTP ceiling.
