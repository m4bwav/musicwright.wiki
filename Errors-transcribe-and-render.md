[Errors and Edge Cases](Errors-and-Edge-Cases) > transcribe and render

# transcribe and render

- `transcribe` needs librosa for pyin; without it, it exits 1 with a `uv run` line, like `analyze` ([Commands](Commands-transcribe)). basic-pitch is never installed for you; `doctor` reports whether it is found.
- pyin split most notes of the rendered fixture tune in two (47 notes for 25), and wrote the repeat out. Pitches and key came back right.
- `render` without `--out` or `--check`, or with a MIDI file as `--out`:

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

- Without FluidSynth and a SoundFont, `render --synth auto` uses the built-in sketch synth and warns. A tab has no rhythm, and an ABC file without `Q:` plays at 120; both get a warning ([Commands](Commands-render)).
