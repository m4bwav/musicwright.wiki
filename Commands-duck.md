[Commands](Commands) > duck

# duck

Ducks music under dialogue or a video's own sound with a sidechain compressor keyed by the `--under` input, and mixes the two. When `--under` has a video stream and `--out` ends in `.mp4`, `.mov`, `.mkv`, `.m4v` or `.webm`, the video is copied and the new mix becomes its sound (AAC 256 kb/s). Options: `--under` and `--out` (required), `--music-gain` (dB before ducking, default 0), `--threshold` (0.03), `--ratio` (4), `--attack` (40 ms), `--release` (500 ms), `--stem` (write the ducked music alone instead of the mix). Since 0.1.1 the result says what it `returns` and its `duration_s`.

The joined score under a 20-second dialogue stand-in (bursts of a 900 Hz tone, two seconds in every six):

```sh
python mw.py duck out/score.wav --under dialogue.wav --out out/score_ducked.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/score_ducked.wav",
 "returns": "the ducked music mixed with the key",
 "duration_s": 46.0,
 "remuxed_video": false,
 "settings": {
  "music_gain_db": 0.0,
  "threshold": 0.03,
  "ratio": 4,
  "attack_ms": 40,
  "release_ms": 500
 },
 "next": "run measure on the result and master it to the destination preset"
}
[exit 0]
```

Under a video, 3 dB quieter and with a harder ratio. A video output still ends with the video (20 seconds here):

```sh
python mw.py duck out/score.wav --under cut.mp4 --music-gain -3 --ratio 6 --out out/cut_scored.mp4
```

```text
{
 "ok": true,
 "out": "<work>/out/cut_scored.mp4",
 "returns": "the video with the ducked mix",
 "duration_s": 20.0,
 "remuxed_video": true,
 "settings": {
  "music_gain_db": -3.0,
  "threshold": 0.03,
  "ratio": 6.0,
  "attack_ms": 40,
  "release_ms": 500
 },
 "next": "run measure on the result and master it to the destination preset"
}
[exit 0]
```

Measuring the score and the ducked mix: since 0.1.1 the audio mix keeps the music's 46 seconds when the dialogue file is shorter (0.1.0 cut it to 20):

```sh
python mw.py measure out/score.wav out/score_ducked.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "out/score.wav",
   "duration_s": 46.0,
   "sample_rate": 48000,
   "channels": 2,
   "codec": "pcm_s24le",
   "lufs_i": -17.4,
   "lra": 8.3,
   "true_peak_dbtp": -10.6,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": -10.626413,
   "flat_factor": 0.0,
   "warnings": []
  },
  {
```

18 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-duck-1.txt).

`--stem` writes the ducked music without the dialogue, at the music's length. It is the part to hand to a film mix, or a layer ducked under a lead so it answers it ([answer](Commands-answer)):

```sh
python mw.py duck out/score.wav --under dialogue.wav --stem --out out/score_stem.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/score_stem.wav",
 "returns": "the ducked music alone, at the music's length",
 "duration_s": 46.0,
 "remuxed_video": false,
 "settings": {
  "music_gain_db": 0.0,
  "threshold": 0.03,
  "ratio": 4,
  "attack_ms": 40,
  "release_ms": 500
 },
 "next": "run measure on the result and master it to the destination preset"
}
[exit 0]
```
