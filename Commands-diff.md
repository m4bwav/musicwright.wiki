[Commands](Commands) > diff

# diff

New in 0.1.18. Writes what changed between two aligned versions as audio, level-matched unless `--raw`, and reports the residual in dB. The files must start together. Options: `--out` (required), `--raw`, `--rate`.

```sh
python mw.py diff a.wav b.wav --out delta.wav
```

```json
{
 "ok": true,
 "out": ".\\delta.wav",
 "residual_db": -10.9,
 "gain_applied_db": 3.42,
 "length_gap_s": 0.0,
 "reading": "residual_db is the difference's energy against the first file; null means identical. The files must start together: an offset makes this read loud whatever changed."
}
```
