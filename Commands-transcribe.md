[Commands](Commands) > transcribe

# transcribe

New in 0.1.1. A recording to MIDI, and with `--to` ABC, MusicXML or tab beside it: librosa's pyin for one line (the default), or basic-pitch for several notes at once, which you install yourself (`doctor` reports it). Notes more than `--gate` dB under the recording's loud passages, or outside `--lowest` and `--highest`, are dropped. Options: `--out` (required: the MIDI file), `--to`, `--engine pyin|basic-pitch`, `--bpm`, `--meter`, `--lowest`, `--highest`, `--gate`, `--program`, `--tuning`, `--grid`.

The rendered fixture tune, written down again (Windows run, librosa 1.0.0):

```sh
python mw.py transcribe out/tune.wav --out out/tune_heard.mid --to abc --bpm 120 --lowest C3 --highest C6
cat out/tune_heard.abc
```

```text
{
 "ok": true,
 "audio": "<work>\\out\\tune.wav",
 "engine": "pyin",
 "gate": {
  "threshold_db": -47.2,
  "dropped_quiet": 0,
  "dropped_out_of_range": 0
 },
 "files": {
  "midi": "<work>\\out\\tune_heard.mid",
  "abc": "<work>\\out\\tune_heard.abc"
 },
 "title": "tune",
 "tracks": [
  {
   "name": "tune",
   "program": 73,
   "drums": false,
   "notes": 47,
```

28 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-transcribe-1.txt).

The pitches, range and key came back as written. The rhythm did not: pyin split most notes in two (47 notes for the 25 written; `B B3` where the score has `B2`), and the repeat came back written out. A transcription is a draft; render it and compare by ear. Without librosa (Linux run):

```sh
python mw.py transcribe out/tune.wav --out out/tune_heard.mid
```

```text
{
 "ok": false,
 "error": "librosa is not installed in this Python (transcribe uses its pyin pitch tracker)",
 "fix": "uv run --no-project --python 3.12 --with librosa --with soundfile python \"<plugin>/skills/musicwright/scripts/mw.py\" transcribe \"out/tune.wav\" \"--out\" \"out/tune_heard.mid\""
}
[exit 1]
```
