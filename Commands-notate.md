[Commands](Commands) > notate

# notate

New in 0.1.1. Converts between ABC, MusicXML, MIDI and ASCII tab, chosen by `--to` or the `--out` extension (`.abc`, `.musicxml`, `.mid`, `.txt`). MIDI and tab are snapped to a grid (`--grid 4`, sixteenths, by default). Options: `--out` (required), `--to`, `--grid 2|4`, `--max-fret`, and `render`'s score options.

The fixture tune to MusicXML, then the MIDI that `render` wrote to guitar tab:

```sh
python mw.py notate tune.abc --out out/tune.musicxml
python mw.py notate out/tune.mid --out out/tune_tab.txt --to tab
cat out/tune_tab.txt
```

```text
{
 "ok": true,
 "from": "abc",
 "to": "musicxml",
 "out": "<work>/out/tune.musicxml",
 "title": "Fixture tune",
 "tracks": [
  {
   "name": "1",
   "program": 0,
   "drums": false,
   "notes": 25,
   "range": [
    "E4",
    "E5"
   ]
  }
 ],
 "notes": 25,
 "beats": 24.0,
```

57 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-notate-1.txt).

The riff from tab to ABC:

```sh
python mw.py notate riff.txt --tuning dropd --out out/riff.abc
cat out/riff.abc
```

```text
{
 "ok": true,
 "from": "tab",
 "to": "abc",
 "out": "<work>/out/riff.abc",
 "title": "tab",
 "tracks": [
  {
   "name": "tab",
   "program": 25,
   "drums": false,
   "notes": 11,
   "range": [
    "D2",
    "C4"
   ]
  }
 ],
 "notes": 11,
 "beats": 4.0,
```

20 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-notate-2.txt).
