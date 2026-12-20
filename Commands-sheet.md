[Commands](Commands) > sheet

# sheet

One PNG with, per file, a spectrogram row (log frequency, 0 to `--max-hz`, time left to right) and a waveform row, stacked top to bottom in the order given. Options: `--out` (required; its folder is created), `--width` (1200), `--spec-height` (240), `--wave-height` (70), `--max-hz` (8000), `--measure` (also measure each file).

```sh
python mw.py sheet take.wav take_s1.flac quiet_end.wav --out sheets/demo.png --measure
```

```text
{
 "ok": true,
 "sheet": "<work>/sheets/demo.png",
 "rows": [
  "take.wav",
  "take_s1.flac",
  "quiet_end.wav"
 ],
 "layout": "per take, top to bottom: spectrogram 1200x240 (log frequency, 0-8000 Hz, time left to right) then waveform 1200x70",
 "read_it": "open the PNG and look: one bright line with harmonics = one melodic voice; broad vertical stripes = drums; a wide low band = pad, drone or bass; dark columns = silence; a dark block at the end = the render went quiet",
 "measure": [
  {
   "file": "take.wav",
   "duration_s": 45.0,
   "sample_rate": 44100,
   "channels": 2,
   "codec": "pcm_s16le",
   "lufs_i": -16.0,
   "lra": 1.9,
   "true_peak_dbtp": -4.3,
```

44 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-sheet-1.txt).

The PNG is on [the hub page](Musicwright-Hub#reading-a-sheet). Each row spans its own file's length.
