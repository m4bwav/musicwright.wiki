[Commands](Commands) > preview

# preview

New in 0.1.1. Copies of several files at one loudness, for listening: a listener hears the louder of two copies as better, so raw takes are never compared. The level is `--lufs` (default -16), lowered when a copy would need more than plain gain to stay under -1 dBTP. Options: `--out` (required: the folder), `--lufs`, `--as normal|phone|quiet` (phone: mono, 300 Hz-6 kHz; quiet: 20 dB down, the low-level check), `--blind` (names the copies `take_A`, `take_B` ... in a shuffled order), `--seed` (the shuffle). Copies are 48 kHz WAV.

```sh
python mw.py preview take.wav m1.wav quiet_end.wav --out previews
```

```text
{
 "ok": true,
 "as": "normal",
 "matched_lufs": -16.0,
 "previews": [
  {
   "preview": "<work>/previews/take_normal.wav",
   "gain_db": 0.0,
   "source_lufs": -16.0,
   "file": "take.wav"
  },
  {
   "preview": "<work>/previews/m1_normal.wav",
   "gain_db": 1.4,
   "source_lufs": -17.4,
   "file": "m1.wav"
  },
  {
   "preview": "<work>/previews/quiet_end_normal.wav",
   "gain_db": 5.8,
   "source_lufs": -21.8,
   "file": "quiet_end.wav"
  }
 ],
 "reading": "every copy plays at one loudness, so the louder take no longer wins by being louder; rank on these, never on the raw takes"
}
[exit 0]
```

Blind, with seed 7. The key goes to `<folder>_blind_key.json` beside the folder, not in it, so the listener can open the folder without seeing it:

```sh
python mw.py preview take.wav m1.wav quiet_end.wav --out blind --blind --seed 7
ls blind
cat blind_blind_key.json
```

```text
{
 "ok": true,
 "as": "normal",
 "matched_lufs": -16.0,
 "previews": [
  {
   "preview": "<work>/blind/take_A.wav",
   "gain_db": 5.8
  },
  {
   "preview": "<work>/blind/take_B.wav",
   "gain_db": 0.0
  },
  {
   "preview": "<work>/blind/take_C.wav",
   "gain_db": 1.4
  }
 ],
 "reading": "every copy plays at one loudness, so the louder take no longer wins by being louder; rank on these, never on the raw takes; the key file (beside the folder, not in it) maps letters to takes: do not open it until the listener has ranked them",
 "key_file": "<work>/blind_blind_key.json"
```

12 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-preview-1.txt).

The phone check filters before matching, so the 196 Hz movement (`m1.wav`) needed 17.6 dB of gain to reach -16 LUFS through a 300 Hz high-pass:

```sh
python mw.py preview take.wav m1.wav --out phone --as phone
```

```text
{
 "ok": true,
 "as": "phone",
 "matched_lufs": -16.0,
 "previews": [
  {
   "preview": "<work>/phone/take_phone.wav",
   "gain_db": 7.9,
   "source_lufs": -23.9,
   "file": "take.wav"
  },
  {
   "preview": "<work>/phone/m1_phone.wav",
   "gain_db": 17.6,
   "source_lufs": -33.6,
   "file": "m1.wav"
  }
 ],
 "reading": "every copy plays at one loudness, so the louder take no longer wins by being louder; rank on these, never on the raw takes"
}
[exit 0]
```
