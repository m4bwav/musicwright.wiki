Every error below was printed by `mw.py` 0.1.0 (main, 62231a9) in the runs these pages come from, unless it says "from the code". The behaviour notes are things the README and the skills do not say.

## Exit codes

| Code | When | Where the message goes |
|---|---|---|
| 0 | the command did its job, including `doctor` when nothing is reachable | one JSON object on standard output |
| 1 | `"ok": false`: a missing file, a bad value, ffmpeg failing, a host that does not answer, librosa missing for `analyze` | one JSON object on standard output, with `command` and `error` (and `fix` for `analyze`) |
| 2 | an argument error caught by argparse: a missing required option, a value not in the choices | usage text on standard error; nothing on standard output |

An argparse error is the one failure that is not JSON:

```sh
python mw.py verdict take_s1.flac great
```

```text
[stderr] usage: mw.py verdict [-h] [--note NOTE] [--by BY] take {keep,reject,maybe}
mw.py verdict: error: argument verdict: invalid choice: 'great' (choose from keep, reject, maybe)
[exit 2]
```

## ffmpeg missing or failing

With no ffmpeg on `PATH` and no `MUSICWRIGHT_FFMPEG`, an audio command names the first tool it looked for (`measure` asks ffprobe first):

```sh
python mw.py measure take.wav
```

```text
{
 "ok": false,
 "command": "measure",
 "error": "ffprobe not found on PATH; install ffmpeg (winget install ffmpeg, brew install ffmpeg, apt install ffmpeg) or set MUSICWRIGHT_FFMPEG"
}
[exit 1]
```

When ffmpeg runs and fails, the error is `ffmpeg failed (<code>):` followed by the last six lines of ffmpeg's own error output. The code is ffmpeg's exit status: 254 on Linux, 4294967294 on Windows (the same failure, printed unsigned), and the program's name is `ffmpeg.EXE` there.

### The output folder must exist

`master`, `edit`, `join`, `loop` and `duck` hand `--out` to ffmpeg as it is, and ffmpeg does not create folders. `sheet`, `new` and `gen` create theirs. Before `mkdir out`:

```sh
python mw.py master take.wav --preset streaming --out out/take_streaming.wav
```

```text
{
 "ok": false,
 "command": "master",
 "error": "ffmpeg failed (254):     encoder         : Lavf61.1.100\n  Duration: 00:00:45.00, bitrate: 1411 kb/s\n  Stream #0:0: Audio: pcm_s16le ([1][0][0][0] / 0x0001), 44100 Hz, stereo, s16, 1411 kb/s\n[out#0/wav @ <addr>] Error opening output out/take_streaming.wav: No such file or directory\nError opening output file out/take_streaming.wav.\nError opening output files: No such file or directory"
}
[exit 1]
```

Inside a project made with `new`, `out/` already exists.

## new

`new` refuses a folder that already has `music.json`:

```sh
python mw.py new music/menu --name "Main menu" --use game-loop
```

```text
{
 "ok": false,
 "command": "new",
 "error": "music/menu already has music.json"
}
[exit 1]
```

It does not check `--preset` against `loudness.json`. A misspelt preset is written into `music.json` without a warning, and only `master --preset` with that name would fail later:

```sh
python mw.py new music/odd --name "Odd" --use song --preset louder
```

```text
{
 "ok": true,
 "dir": "<work>/music/odd",
 "manifest": {
  "musicwright": "0.1.0",
  "name": "Odd",
  "use": "song",
  "duration_s": 120,
  "loudness_preset": "louder",
  "created": "<now>",
  "ai_generated": true,
  "deliverables": [],
  "disclosure": null
 },
 "next": "fill brief.md, then mw.py gen ... --out music/odd/takes"
}
[exit 0]
```

## gen

```sh
python mw.py gen --recipe acestep-turbo --caption "x" --dry-run
python mw.py gen --duration 30 --dry-run
python mw.py gen --caption "ambient pads" --seeds 5 --host http://127.0.0.1:9 --out music/none
python mw.py gen --recipe acestep-rest --caption "ambient pads" --seeds 5 --host http://127.0.0.1:9 --out music/none
python mw.py gen --caption "ambient pads" --set "{temperature: 1}" --dry-run
```

```text
{
 "ok": false,
 "command": "gen",
 "error": "unknown recipe acestep-turbo; choose from acestep-rest, acestep-xl-sft, acestep-xl-sft-classic, minimax-music3"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "give --caption or --caption-file"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "no ComfyUI host can run this recipe: http://127.0.0.1:9: unreachable (URLError)"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "no ACE-Step REST server at http://127.0.0.1:9 (URLError); start it (see musicwright-generate references/acestep-rest.md) or use a comfy recipe"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "JSONDecodeError: Expecting property name enclosed in double quotes: line 1 column 2 (char 1)"
}
[exit 1]
```

The third and fourth commands point at a closed port, so nothing was submitted. Behaviour to know:

- `gen` creates the `--out` folder (default `takes`) before it contacts a host, so a failed or dry run leaves an empty folder behind. After the commands above, both `takes/` and `music/none/` existed.
- With several ComfyUI hosts, `gen` takes the first that answers and lists the recipe's diffusion model; when none can, the error says why each was skipped ("unreachable" or "no <model>"). A dry run takes the first host in the list without asking it.
- A ComfyUI job that fails stops `gen` with `ComfyUI job <id> failed: ...`; a graph ComfyUI rejects stops it with `ComfyUI rejected the graph: ...`; waiting longer than `--timeout` (default 3600 s) stops it with `timed out after <n> s` and the jobs still pending (from the code). Jobs already queued keep running on the host.
- `--no-wait` returns once the jobs are queued; those takes are not downloaded, measured or logged. Its `next` field says where ComfyUI saves them.
- When a seed's file name is taken, the next take is saved as `<name>_s<seed>_2.<ext>`, then `_3` (from the code).

### gen and tempo and key

The ACE-Step graph always carries a tempo and a key. Without `--bpm` and `--key` they are 90 bpm and C major, because the recipes set neither and `gen` falls back to those values (the `acestep-xl-sft-classic` dry run on [Commands](Commands#gen) shows `"bpm": 90` and `"keyscale": "C major"`). The brief template's "Tempo feel and key (or leave to the model)" therefore means C major at 90 bpm to ACE-Step: pass `--bpm` and `--key` whenever the brief has them. The MiniMax Music 3 graph has no tempo or key input, so `--bpm` and `--key` are not used on `minimax-music3`; put them in the caption's Global Metadata instead. The REST recipe sends them only when given.

## master says "dynamic"

`master` runs ffmpeg's `loudnorm` twice and asks for one linear gain (`linear=true`). When loudnorm declines, `normalization` is `"dynamic"` and the warning says "the target needs more gain than the peaks allow". That is one reason. The other one these runs met: loudnorm's first pass measured the input's loudness range as 0.00 LU, which a steady tone gives, and loudnorm then used dynamic mode whichever way the gain went. Turning the steady test tone down 9.5 LU to `broadcast` came back dynamic ([Commands](Commands#master)), and so did turning it up 1.5 LU, which left the true peak 2.7 dB under the -1 dBTP ceiling:

```sh
python mw.py master tone.wav --lufs -12 --tp -1 --out out/tone_up.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/tone_up.wav",
 "preset": "streaming",
 "target": {
  "lufs": -12.0,
  "true_peak": -1.0
 },
 "preset_note": "Spotify normalises to -14 LUFS; keep TP below -1 dBTP (-2 if the master is louder than -14). YouTube turns loud tracks down to about -14.",
 "normalization": "dynamic",
 "before": {
  "lufs_i": -13.5,
  "true_peak_dbtp": -5.2,
  "lra": 0.0
 },
 "after": {
  "lufs_i": -12.0,
  "true_peak_dbtp": -3.6,
  "lra": 0.0,
  "duration_s": 12.0,
  "sample_rate": 48000
 },
 "warnings": [
  "loudnorm fell back to dynamic mode (the target needs more gain than the peaks allow); dynamics were changed. Lower the target or accept it."
 ]
}
[exit 0]
```

Files whose measured range was above zero (the stand-in take at 1.9 LU, the joined score at 8.3 LU, the trimmed download at 0.3 LU) got `linear` for every target tried. In practice: on a drone, a pad or any very steady file, "dynamic" does not mean the peaks were too high. The numbers still landed on the target here (-23.0 and -12.0 LUFS).

## seam on a downbeat

`seam`'s `level_jump_db` compares the first and the last 50 ms of the file. A loop that starts on a drum hit begins with the hit's attack and ends in the previous hit's decay, so the level jump reads high even when the crossfade is smooth. The 12-bar loop from 5.0 s:

```sh
python mw.py loop take.wav --start 5 --bars 12 --bpm 96 --xfade 1.5 --out out/take_loop.wav --ogg
```

```text
{
 "ok": true,
 "out": "<work>/out/take_loop.wav",
 "loop_length_s": 30.0,
 "source_window_s": [
  5.0,
  36.5
 ],
 "xfade_s": 1.5,
 "seam": {
  "file": "out/take_loop.wav",
  "seam_jump": 262,
  "p99_step": 308,
  "ratio": 0.85,
  "level_jump_db": 4.51,
  "verdict": "check by ear"
 },
 "ogg": "<work>/out/take_loop.ogg",
 "ogg_note": "LOOPSTART/LOOPLENGTH (in samples) are read by RPG Maker and some players; Unity ignores them, so set Loop on the AudioSource and import the WAV or this OGG",
 "bars": 12,
 "bpm": 96.0
}
[exit 0]
```

The ratio is 0.85, the level jump 4.51 dB, and the verdict "check by ear". Starting 0.3 s later gave a level jump of 0.47 dB and "clean" ([Commands](Commands#loop)). Read the ratio first; when only the level jump is high and the loop starts on a beat, listen at the seam rather than moving the start. The skill text and `references/cli.md` describe "clean" as a ratio of "about 1 or less"; the code calls ratios up to 2 clean.

## duck length and mix

- The output is the ducked music mixed with the `--under` audio, not a music stem. Keep the file you ducked as the stem.
- In the run on [Commands](Commands#duck), a 46-second score ducked under a 20-second dialogue file came out 20 seconds long; the rest of the score was dropped without a warning. When the output is a video, `-shortest` also ends it with the shorter stream. Make the `--under` file as long as the music.
- The video is remuxed only when `--under` has a video stream and `--out` ends in `.mp4`, `.mov` or `.mkv`; otherwise the output is audio in the format of `--out`.

## verdict and ledger

- `verdict` accepts a path to a file that does not exist and a take `gen` never logged. It records the verdict anyway, with `"matched_take": false` and no recipe, using the file name with its extension as `take` ([Commands](Commands#verdict)).
- `ledger` lists only takes `gen` logged, so such a verdict does not appear in `ledger`'s output.
- When no ledger is found at or above the take, `verdict` creates `ledger.jsonl` in the take's folder (from the code).

```sh
python mw.py ledger music/nowhere
```

```text
{
 "ok": false,
 "command": "ledger",
 "error": "no ledger.jsonl at or above music/nowhere"
}
[exit 1]
```

## Other errors

| Command | Error | Shown on |
|---|---|---|
| `measure`, `sheet`, `master`, `edit`, `loop`, `seam`, `duck` | `no such file: <path>` | [Commands](Commands#measure) |
| `master` | `unknown preset <name>; choose from ...` | [Commands](Commands#master) |
| `edit` | `end must be after start` | [Commands](Commands#edit) |
| `join` | `join needs two or more files`, `--lengths needs one value per file` | [Commands](Commands#join) |
| `loop` | `loop needs <n> s of source but the file is <n> s; lower --bars or --start`, `--bars needs --bpm`, `loop body must be longer than the crossfade` | [Commands](Commands#loop) |
| `seam` | `file too short for a seam check` (under 1,000 samples; from the code) | |
| `analyze` | `librosa is not installed in this Python`, with a `fix` line | [Commands](Commands#analyze) |
| `ledger` | `no ledger.jsonl at or above <dir>` | above |
