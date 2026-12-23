[Commands](Commands) > render

# render

New in 0.1.1. Notation to audio: ABC, ASCII guitar and bass tab, MusicXML or MIDI to a MIDI file plus audio, through FluidSynth and a SoundFont when both are found, otherwise a built-in sketch synth. The readers and writers are standard-library Python in `scripts/notation.py`. Options: `--out` (audio: `.wav`, `.flac`, `.mp3`, `.ogg`), `--midi` (default beside `--out`), `--synth auto|fluidsynth|builtin`, `--sf2` (or `MUSICWRIGHT_SOUNDFONT`, or `soundfont` in the studio `config.json`), `--gain` (FluidSynth), `--tail` (seconds of silence after a FluidSynth render), `--check`, `--bpm`, `--program` (General MIDI number or name), `--transpose`, `--chords` (play ABC chord symbols), `--tuning` (tab: `guitar`, `dropd`, `dadgad`, `openg`, `bass`, `bass5`, `guitar7`, `ukulele`, or pitches), `--tab-step` (beats per tab column), `--tune` (which `X:` of a multi-tune ABC file). Since 0.1.63 it also reads procwright `chords`/`melody`/`rhythm` JSON, and takes `--mp4` (a piano-roll video lighting each part as it sounds), `--title` (drawn on that video) and `--twice` (built-in synth rendered twice, `determinism.same_bytes`). `mw.py spread <score>...` (0.1.63) reports notes, notes per beat, pitch span and classes per score, their min and max, `distinct` fingerprints and a `samey` flag. Examples with players: [Musicwright-Compose](Musicwright-Compose#procwrights-seeded-music-as-input-0163).

`--check` reads the score without rendering, lists bars that do not add up, and gives melody hints per line. The repository's fixture tune (4 bars in G with a repeat, first and second endings, a triplet and chord symbols):

```sh
python mw.py render tune.abc --check
```

```text
{
 "ok": true,
 "score": "<work>/tune.abc",
 "read_as": "abc",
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
 "duration_s": 12.0,
```

67 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-render-1.txt).

Rendered with the built-in synth (this machine had no FluidSynth). The result is 13.5 seconds: 12 seconds of notes and the synth's decay:

```sh
python mw.py render tune.abc --out out/tune.wav --synth builtin
```

```text
{
 "ok": true,
 "score": "<work>/tune.abc",
 "read_as": "abc",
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
 "duration_s": 12.0,
```

18 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-render-2.txt).

A two-bar drop D riff from the fixtures. Tab carries no rhythm, so `render` took each column as 0.125 beats, which makes the usual four-column gap between notes an eighth note, and played it at 100 bpm; the warning says so:

```sh
python mw.py render riff.txt --tuning dropd --out out/riff.wav --synth builtin
```

```text
{
 "ok": true,
 "score": "<work>/riff.txt",
 "read_as": "tab",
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
 "duration_s": 2.4,
```

18 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-render-3.txt).

The melody hints, on the fixture written to trip them (a random walk of leaps whose rhythm never repeats). They are rules of thumb from musicwright-compose's `references/theory.md`, calibrated on public-domain tunes against random walks:

```sh
python mw.py render wander.abc --check
```

```text
{
 "ok": true,
 "score": "<work>/wander.abc",
 "read_as": "abc",
 "title": "Wandering line",
 "tracks": [
  {
   "name": "1",
   "program": 0,
   "drums": false,
   "notes": 20,
   "range": [
    "C3",
    "B6"
   ]
  }
 ],
 "notes": 20,
 "beats": 18.25,
 "duration_s": 9.125,
```

48 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-render-4.txt).

The MIDI file goes beside the audio under the same name. Since 0.2.1 `render` replaces such a file only when `render` wrote it. With a MIDI file of your own at `out/tune.mid`, `python mw.py render tune.abc --out out/tune.wav` leaves it alone, writes `out/tune_render.mid` and says so in `warnings`: "tune.mid was there and is not from mw.py render, so it stays; the MIDI of this render is tune_render.mid". A file that an older version of `render` wrote carries no mark and counts as yours. `--midi` still names the file yourself.

```sh
python mw.py render tune.abc
python mw.py render tune.abc --out out/tune.mid
```

```text
{
 "ok": false,
 "command": "render",
 "error": "give --out (an audio file), or --check to only read the score"
}
[exit 1]
{
 "ok": false,
 "command": "render",
 "error": "--out is the MIDI file; give an audio file (.wav, .flac, .mp3, .ogg) and --midi for the MIDI"
}
[exit 1]
```

Since 0.1.4 `render --check` adds `key_fit`: the pitch-class histogram against the declared or estimated key, the share of notes outside it, and out-of-key notes on strong beats. It is a hint, not an error.
