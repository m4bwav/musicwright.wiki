[Commands](Commands) > join

# join

Joins two or more files with equal-power (quarter-sine) crossfades, resampled to 48 kHz. With `--lengths`, each part holds that many seconds, then crossfades into the next for `--xfade` seconds; the crossfades start on the hit points listed in `crossfade_centres_s` (despite the name, the times are where each crossfade starts, as `note` says). Options: `--out` (required), `--xfade` (default 2), `--lengths` (one value per file), `--fade-out`.

Three movements of 27, 13 and 15 seconds, held for 24, 10 and 12:

```sh
python mw.py join m1.wav m2.wav m3.wav --lengths 24,10,12 --xfade 2 --fade-out 1.5 --out out/score.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/score.wav",
 "duration_s": 46.0,
 "crossfade_centres_s": [
  24.0,
  34.0
 ],
 "note": "each crossfade starts at the hit point and lasts --xfade seconds"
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
 "crossfade_centres_s": [],
 "note": "each crossfade starts at the hit point and lasts --xfade seconds"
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
