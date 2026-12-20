[Commands](Commands) > analyze

# analyze

Tempo, beat count and a key estimate (Krumhansl profiles on a chroma average) per file, with librosa, and since 0.1.1 tuning, repetition and sections. librosa stays optional. When it is not importable, `analyze` exits 1 with the command that runs it through uv, with nothing installed (Linux run):

```sh
python mw.py analyze take.wav
```

```text
{
 "ok": false,
 "error": "librosa is not installed in this Python",
 "fix": "uv run --no-project --python 3.12 --with librosa --with soundfile python \"<plugin>/skills/musicwright/scripts/mw.py\" analyze \"take.wav\""
}
[exit 1]
```

With librosa 1.0.0 installed (Windows run), the same command gives:

```text
{
 "ok": true,
 "librosa": "1.0.0",
 "files": [
  {
   "file": "take.wav",
   "tempo_bpm": 47.85,
   "beats": 35,
   "key": "A major",
   "key_confidence": 0.88,
   "runner_up": "A minor",
   "key_margin": 0.168,
   "runner_up_relation": "parallel",
   "onset_strength_mean": 0.46,
   "note": "tempo can come back doubled or halved; key estimates on modal or pentatonic music often name the relative major/minor",
   "tuning": {
    "cents": -3.0,
    "spread_cents": 0.0,
    "trend_cents": null,
    "windows": 4
```

16 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-analyze-1.txt).

The tempo came back near half of 96, as `note` warns. The new fields, from the code and the `reading` text:

| Field | Meaning |
|---|---|
| `tuning.cents` | offset from A440, one estimate per 10-second window averaged on the circle (+49 and -49 are 2 cents apart) |
| `tuning.spread_cents` | 10th to 90th percentile range of the windows; bends and vibrato raise it |
| `tuning.trend_cents` | the last third against the first; null under nine windows |
| `harmony` | new in 0.1.13: `changes_per_min`, `longest_span_s` (longest one-chord span) and `top2_share`; not flagged and uncalibrated |
| `repetition.share` | the part of the track that repeats an 8-second block heard earlier; reported, not flagged |
| `cents_from_first` | on every file after the first: its tuning gap from the first file |
| `sections` | with `--sections`: start and end in seconds and bars (4/4 assumed), named from the tags |

Flags: OFF-A440 (`cents` 15 or more either way), DRIFT (`trend_cents` 15 or more) and TUNING-GAP (a gap over 30 cents). A REPEATS flag, added while 0.1.1 was in development, was removed by the listening checks before the release ([Versions](Versions-and-Upgrading#011-2026-10-23)).

Two 30-second A-major chords, the second 40 cents sharp, the lead first (Windows run):

```sh
python mw.py analyze in_tune.wav sharp.wav
```

<details><summary>The output (Windows run)</summary>

```text
{
 "ok": true,
 "librosa": "1.0.0",
 "files": [
  {
   "file": "in_tune.wav",
   "tempo_bpm": 0.0,
   "beats": 0,
   "key": "A major",
   "key_confidence": 0.87,
   "runner_up": "C# minor",
   "key_margin": 0.228,
   "runner_up_relation": null,
   "onset_strength_mean": 0.08,
   "note": "tempo can come back doubled or halved; key estimates on modal or pentatonic music often name the relative major/minor",
   "tuning": {
    "cents": -3.0,
    "spread_cents": 0.0,
    "trend_cents": null,
    "windows": 3
```

56 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-analyze-2.txt).

</details>

The sharp chord reads +41.0 cents (OFF-A440) and +44.0 from the first file (TUNING-GAP). The pure-A440 chord reads -3.0. The two steady chords also got different repetition shares (0.0 and 0.66): treat `share` as a pointer, as its `reading` says.

`--sections` alone picks the number of sections, a number fixes it, and tags joined by `\|` fix it and name them. The three-movement score, whose crossfades start at 24 and 34 seconds:

```sh
python mw.py analyze out/score.wav --sections "Dread|Turn|Dawn"
```

<details><summary>The output (Windows run)</summary>

```text
{
 "ok": true,
 "librosa": "1.0.0",
 "files": [
  {
   "file": "out/score.wav",
   "tempo_bpm": 0.0,
   "beats": 0,
   "key": "C major",
   "key_confidence": 0.72,
   "runner_up": "E minor",
   "key_margin": 0.028,
   "runner_up_relation": null,
   "onset_strength_mean": 0.023,
   "note": "tempo can come back doubled or halved; key estimates on modal or pentatonic music often name the relative major/minor",
   "tuning": {
    "cents": -3.4,
    "spread_cents": 4.6,
    "trend_cents": null,
    "windows": 5
```

46 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-analyze-3.txt).

</details>

The boundaries came back at 25.4 and 35.1 seconds, inside the two crossfades. The score has no beat, so `tempo_bpm` is 0.0 and the bar fields are null.

Since 0.1.6 each file also reports `key_margin` (the top key's profile score minus the runner-up's) and `runner_up_relation` (`relative`, `parallel`, `fifth` or null), and a margin under 0.05 flags KEY-AMBIGUOUS, as on `out/score.wav` above (Windows run).

### `--bpm` and `key_ends`

New in 0.1.18. `--bpm N` passes an expected tempo to librosa as `start_bpm`, and the file's result reports it as `tempo_prior_bpm`. `analyze` also reports `key_ends`, the key of the head and the tail. The tail and head need a file of at least 9 seconds. On a 40-second test tone, `analyze long.wav --bpm 120` gave:

```json
{
 "tempo_prior_bpm": 120.0,
 "key": "A minor",
 "key_ends": {
  "head": "A minor",
  "tail": "A minor",
  "agree_with_whole": [
   "head",
   "tail"
  ]
 }
}
```
