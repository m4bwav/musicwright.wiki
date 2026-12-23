[Commands](Commands) > join

# join

Joins two or more files with equal-power (quarter-sine) crossfades, resampled to 48 kHz. With `--lengths`, each part holds that many seconds, then crossfades into the next for `--xfade` seconds. `crossfade_starts_s` lists where the crossfades start, which are the hit points; `crossfade_centres_s` is the old name of the same list. Options: `--out` (required), `--xfade` (default 2; 0.05 for a hit that must land hard), `--lengths` (one value per file), `--fade-out`.

Three movements of 27, 13 and 15 seconds, held for 24, 10 and 12:

```sh
python mw.py join m1.wav m2.wav m3.wav --lengths 24,10,12 --xfade 2 --fade-out 1.5 --out out/score.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/score.wav",
 "duration_s": 46.0,
 "crossfade_starts_s": [
  24.0,
  34.0
 ],
 "crossfade_centres_s": [
  24.0,
  34.0
 ],
 "xfade_s": 2.0,
 "note": "each crossfade starts at its hit point: the next part is as loud as the last one 1 s later and alone after 2 s. For a hit that must land hard on the next part's first beat, join with --xfade 0.05. crossfade_centres_s is the old name of crossfade_starts_s",
 "warnings": []
}
[exit 0]
```

Without `--lengths`, whole files are chained; two 8-second fixtures with a 3-second crossfade make 13 seconds:

```sh
python mw.py join a.wav b.wav --xfade 3 --out out/ab.flac
```

```text
{
 "ok": true,
 "out": "<work>/out/ab.flac",
 "duration_s": 13.0,
 "crossfade_starts_s": [],
 "crossfade_centres_s": [],
 "xfade_s": 3.0,
 "note": "each crossfade starts at its hit point: the next part is as loud as the last one 1.5 s later and alone after 3 s. For a hit that must land hard on the next part's first beat, join with --xfade 0.05. crossfade_centres_s is the old name of crossfade_starts_s",
 "warnings": []
}
[exit 0]
```

```sh
python mw.py join a.wav --out out/x.wav
python mw.py join a.wav b.wav --lengths 5 --out out/x.wav
```

```text
{
 "ok": false,
 "command": "join",
 "error": "join needs two or more files"
}
[exit 1]
{
 "ok": false,
 "command": "join",
 "error": "--lengths needs one value per file"
}
[exit 1]
```

### A part that is too short

Since 0.2.0 `join` refuses a part that ends before its slot and the crossfade are over. Before, the next part came in early and every later hit with it:

```sh
python mw.py join m1.wav m2.wav --lengths 26,20 --out out/x.wav
```

```text
{
 "ok": false,
 "command": "join",
 "error": "m1.wav lasts 27 s but needs 28 (its --lengths 26 plus --xfade 2), so every hit after it would come early; render it longer, or lower its --lengths or --xfade"
}
[exit 1]
```

A part that is long enough but goes quiet before its hit is joined, with a warning that names the hole.
