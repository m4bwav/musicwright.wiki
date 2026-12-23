`mw.py` 0.2.0 has 37 commands. The ones without a page here (`lora-check`, `lyriccheck`, `stemcheck`, `fatigue`, `groove`, `envelopes`, `reverb`, `spread`, `arrange`, `slots`) are in the [command list](Command-List). Every one prints exactly one JSON object on standard output, indented by one space. A failure prints `{"ok": false, "command": ..., "error": ...}` and exits 1; an argument error is printed by Python's argparse instead, as usage text on standard error with exit code 2 ([Errors](Errors-exit-codes)). Paths in `out`, `dir` and `sheet` fields are absolute; paths in `file` fields are as you typed them.

In the outputs below, `[exit N]` is the exit code, added by the program that ran the examples; `<work>` is the scratch folder they ran in. Most examples use the stand-in files described on [Workflows](Workflows-a-stand-in-take). Since 0.1.1 every command that writes a file creates the output's folder when it is missing ([Errors](Errors-ffmpeg-missing-or-failing#output-folders)).

| Group | Commands |
|---|---|
| Set up | [doctor](Commands-doctor), [new](Commands-new) |
| Generate | [gen](Commands-gen) |
| Measure and look | [measure](Commands-measure), [sheet](Commands-sheet), [mixcheck](Commands-mixcheck), [compare](Commands-compare), [analyze](Commands-analyze), [pulse](Commands-pulse), [curve](Commands-curve), [answer](Commands-answer) |
| Listen fairly | [preview](Commands-preview) |
| Finish | [master](Commands-master), [edit](Commands-edit), [join](Commands-join), [loop](Commands-loop), [seam](Commands-seam), [diff](Commands-diff), [duck](Commands-duck), [mix](Commands-mix), [monobass](Commands-monobass) |
| Notation | [render](Commands-render), [notate](Commands-notate), [transcribe](Commands-transcribe) |
| Remember | [verdict](Commands-verdict), [ledger](Commands-ledger), [note](Commands-note) |

The ten commands new in 0.1.1 are `mix`, `pulse`, `answer`, `mixcheck`, `compare`, `preview`, `monobass`, `render`, `notate` and `transcribe`. `curve` is new in 0.1.7.

| Page | What it covers |
|---|---|
| [Usage](Commands-usage) | <details><summary>The help text</summary> |
| [doctor](Commands-doctor) | What is installed and reachable: |
| [new](Commands-new) | Scaffolds a project folder: |
| [gen](Commands-gen) | Renders takes through ComfyUI (recipes `acestep-xl-sft`, `acestep-xl-sft-classic`, `acestep-xl-sft-pack`, `acestep-xl-base`,... |
| [measure](Commands-measure) | Duration, sample rate, channels, codec, integrated loudness (`lufs_i`), loudness range (`lra`), true peak, head and tail silence, interior... |
| [sheet](Commands-sheet) | One PNG with, per file, a spectrogram row (log frequency, 0 to `--max-hz`, time left to right) and a waveform row, stacked top to bottom in... |
| [mixcheck](Commands-mixcheck) | New in 0.1.1. |
| [compare](Commands-compare) | New in 0.1.1. |
| [preview](Commands-preview) | New in 0.1.1. |
| [master](Commands-master) | Brings a file to a loudness preset with one gain where the peaks allow it, with before and after numbers |
| [edit](Commands-edit) | Trim, fade and convert one file. |
| [join](Commands-join) | Joins two or more files with equal-power (quarter-sine) crossfades, resampled to 48 kHz. |
| [loop](Commands-loop) | Makes a seamless loop: |
| [seam](Commands-seam) | Scores how audible a file's loop point is, at its loop points when it has them |
| [diff](Commands-diff) | New in 0.1.18. |
| [duck](Commands-duck) | Ducks music under dialogue or a video's own sound with a sidechain compressor keyed by the `--under` input, and mixes the two. |
| [mix](Commands-mix) | Layers files into one, summed in Python at 48 kHz: |
| [monobass](Commands-monobass) | New in 0.1.1. |
| [analyze](Commands-analyze) | Tempo, beat count and a key estimate (Krumhansl profiles on a chroma average) per file, with librosa, and since 0.1.1 tuning, repetition... |
| [pulse](Commands-pulse) | New in 0.1.1, standard library only. |
| [curve](Commands-curve) | New in 0.1.7, for film cues. |
| [answer](Commands-answer) | New in 0.1.1. |
| [render](Commands-render) | New in 0.1.1. |
| [notate](Commands-notate) | New in 0.1.1. |
| [transcribe](Commands-transcribe) | New in 0.1.1. |
| [verdict](Commands-verdict) | Records a listener's `keep`, `reject` or `maybe` with their words, in the project ledger (found at or above the take) and in the studio's... |
| [ledger](Commands-ledger) | Lists the ledger's takes with their verdicts, and the takes nobody has judged. |
| [note](Commands-note) | Appends a dated line to one of the studio's notes files: |
