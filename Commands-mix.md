[Commands](Commands) > mix

# mix

Layers files into one, summed in Python at 48 kHz: per-file gain in dB, offset in seconds (negative trims the head), pan from -1 to 1 (equal power), a high shelf per file, and gain envelopes. When the sum peaks above -1 dBFS, the mix and its stems are scaled down to peak there (with a warning), unless `--no-limit`; a quieter sum is left alone (`scaled_db` 0.0 below). Options: `--out` (required), `--gains`, `--offsets`, `--pans`, `--shelves` (high-shelf dB per file; negative darkens a background part), `--shelf-hz` (default 3000), `--automate N:T=DB,T=DB` (file N, 1-based, gets a gain envelope on the mix timeline, linear in dB; repeat per file), `--length longest|first|<seconds>` (default `longest`), `--stems DIR` (also write each processed layer, aligned to the mix), `--rate`, `--no-limit`.

Two movements, the second 6 dB down, starting 4 seconds in, panned apart, with the aligned stems:

```sh
python mw.py mix m1.wav m2.wav --gains 0,-6 --offsets 0,4 --pans -0.3,0.3 --stems out/stems --out out/mix.wav
ls out/stems
```

```text
{
 "ok": true,
 "out": "<work>/out/mix.wav",
 "duration_s": 27.0,
 "layers": [
  {
   "file": "m1.wav",
   "gain_db": 0.0,
   "offset_s": 0.0,
   "pan": -0.3,
   "high_shelf_db": 0.0,
   "automation": null,
   "pan_keys": null
  },
  {
   "file": "m2.wav",
   "gain_db": -6.0,
   "offset_s": 4.0,
   "pan": 0.3,
   "high_shelf_db": 0.0,
```

21 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-mix-1.txt).

The second file darkened by 6 dB above 3 kHz and faded from 0 to -12 dB over its first 6 seconds, the mix cut to the first file's length:

```sh
python mw.py mix m1.wav m2.wav --shelves 0,-6 --automate 2:0=0,6=-12,10=-12 --length first --out out/mix_auto.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/mix_auto.wav",
 "duration_s": 27.0,
 "layers": [
  {
   "file": "m1.wav",
   "gain_db": 0.0,
   "offset_s": 0.0,
   "pan": 0.0,
   "high_shelf_db": 0.0,
   "automation": null,
   "pan_keys": null
  },
  {
   "file": "m2.wav",
   "gain_db": 0.0,
   "offset_s": 0.0,
   "pan": 0.0,
   "high_shelf_db": -6.0,
```

28 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-mix-2.txt).

```sh
python mw.py mix m1.wav m2.wav --gains 0,-6,3 --out out/x.wav
python mw.py mix m1.wav m2.wav --automate 3:0=0 --out out/x.wav
```

```text
{
 "ok": false,
 "command": "mix",
 "error": "--gains needs one value per file (2), got 3"
}
[exit 1]
{
 "ok": false,
 "command": "mix",
 "error": "--automate 3:0=0: file number must be 1 to 2, with at least one breakpoint"
}
[exit 1]
```
