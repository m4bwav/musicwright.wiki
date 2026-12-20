[Commands](Commands) > measure

# measure

Duration, sample rate, channels, codec, integrated loudness (`lufs_i`), loudness range (`lra`), true peak, head and tail silence, interior gaps (up to 20), sample peak, flat factor and warnings, for each file. Options: `--silence-db` (default -50) and `--silence-min` (seconds, default 0.3) set what counts as silence.

```sh
python mw.py measure tone.wav take.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "tone.wav",
   "duration_s": 12.0,
   "sample_rate": 8000,
   "channels": 1,
   "codec": "pcm_s16le",
   "lufs_i": -13.3,
   "lra": 0.0,
   "true_peak_dbtp": -5.2,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": -5.199689,
   "flat_factor": 0.0,
   "warnings": []
  },
  {
```

18 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-measure-1.txt).

The warnings, from the code: more than 3 s of silence at the end, more than 1 s at the start, a true peak above -1 dBTP, "clipping likely" when the sample peak is above -0.1 dBFS with a flat factor over 20, and "no measurable loudness" for a silent file. A take that went quiet for its last 6 seconds and a tone 12 dB too hot: see [Home](Home). Measuring a file that is not there:

```sh
python mw.py measure nothing.wav
```

```text
{
 "ok": false,
 "command": "measure",
 "error": "no such file: nothing.wav"
}
[exit 1]
```
