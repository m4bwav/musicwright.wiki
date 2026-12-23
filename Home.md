# musicwright

musicwright lets an AI agent make music with you: generate takes with local or hosted AI models, judge takes it cannot hear, check a mix and compare takes at one loudness, finish them to a loudness target, cut seamless game loops, fit a score to a film cut, layer a part over a kept take, play notation and tabs and write recordings down, and remember what you liked. It is seven agent skills plus one command-line tool, `mw.py`, written in standard-library Python on top of ffmpeg, which prints one JSON object per command. It is not a music model, a DAW or an MCP server. The models run in your ComfyUI, the ACE-Step REST server or a hosted API, and you listen and decide.

The rule running through it: the agent cannot listen, so it reports what numbers and a picture show. Here `measure` reads two stand-in files: one went quiet for its last 6 seconds, the other was clipped flat at full scale.

```sh
python mw.py measure quiet_end.wav hot.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "quiet_end.wav",
   "duration_s": 26.0,
   "sample_rate": 48000,
   "channels": 1,
   "codec": "pcm_s16le",
   "lufs_i": -21.8,
   "lra": 1.8,
   "true_peak_dbtp": -18.1,
   "head_silence_s": 0.0,
   "tail_silence_s": 6.0,
   "gaps": [],
   "sample_peak_db": -18.063921,
   "flat_factor": 0.0,
   "warnings": [
    "6.0 s of silence at the end (render went quiet early: trim or re-roll)"
   ]
  },
  {
   "file": "hot.wav",
   "duration_s": 6.0,
   "sample_rate": 48000,
   "channels": 1,
   "codec": "pcm_s16le",
   "lufs_i": -2.2,
   "lra": 0.0,
   "true_peak_dbtp": 0.0,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": 0.0,
   "flat_factor": 29.303764,
   "warnings": [
    "clipping likely: peak at 0 dBFS with a high flat factor",
    "true peak above -1 dBTP"
   ]
  }
 ]
}
[exit 0]
```

The `[exit 0]` line is the exit code, added by the run that produced the output; `mw.py` prints only the JSON.

## Hear it

Four clips made with `mw.py gen --recipe acestep-xl-sft` (ACE-Step 1.5 XL SFT, MIT weights) on one RTX 5060 Ti. Two takes each, picked with `mw.py mixcheck` and loudness-matched `mw.py preview`, then trimmed to the best stretch with a fade-out. Re-run a command with the same seed for the same take.

**Battle loop** (seed 38100, 75 s take, bass folded with `mw.py monobass`; this clip is 28 s from 0:10).

https://github.com/user-attachments/assets/7c6d269e-f0cc-4729-a0f4-a79d92367558

```
mw.py gen --recipe acestep-xl-sft --seed 38100 --caption "epic orchestral boss battle theme, heroic brass melody that develops and modulates, soaring string countermelody, taiko and snare drive, choir swells, call-and-response between sections, evolving arrangement, cinematic video game combat music" --sections "Intro - drums and low brass build|Theme A - heroic horn melody|Theme B - strings take the melody, choir enters|Bridge - breakdown, tension rising|Climax - full orchestra restates the theme" --bpm 140 --key "D minor"
```

**Calm menu** (seed 36437, bass folded with `mw.py monobass`).

https://github.com/user-attachments/assets/f046e483-1dc7-45ac-899b-5cce1a99ee03

```
mw.py gen --recipe acestep-xl-sft --seed 36437 --caption "calm ambient game menu music, soft felt piano, warm synth pads, gentle harp arpeggios, airy, peaceful, lush reverb" --bpm 80 --key "F major"
```

**Victory sting** (seed 36478).

https://github.com/user-attachments/assets/e857c065-f09f-4295-8d92-2815e44e24aa

```
mw.py gen --recipe acestep-xl-sft --seed 36478 --caption "short triumphant victory jingle fanfare, bright brass and glockenspiel, orchestral hit ending, game level complete sting" --duration 12 --bpm 120 --key "C major"
```

**Song with vocals** (seed 36387).

https://github.com/user-attachments/assets/aaba7fa9-475d-4bd8-876c-78aa652e6b24

```
mw.py gen --recipe acestep-xl-sft --seed 36387 --caption "upbeat indie pop song, female lead vocal, clean electric guitar, bass, punchy drums, catchy chorus, bright modern production" --bpm 110 --key "A major" --lyrics "[Verse] City lights are calling out my name ... [Chorus] We run, we run into the gold ..."
```

## Pages

- [Getting started](Getting-Started): install the plugin or the skills, what `mw.py` needs, `doctor`, the first commands.
- The skills, one page each: [the hub](Musicwright-Hub), [generate](Musicwright-Generate), [compose](Musicwright-Compose), [produce](Musicwright-Produce), [game](Musicwright-Game), [score](Musicwright-Score), [curate](Musicwright-Curate).
- [Commands](Commands): all 26 `mw.py` commands and their options with real output.
- [Command list](Command-List): every command of `mw.py` 0.2.1 with its options, from the tool's own help.
- [Recipes and loudness presets](Recipes-and-Loudness-Presets): the nine generation recipes, the eight loudness presets, overriding them.
- [The project contract and studio](The-Project-Contract-and-Studio): the project folder, `music.json`, the ledger and the private studio other plugins and later sessions read.
- [Workflows](Workflows): a game loop, a film score under dialogue, a finished download and choosing between takes, end to end.
- [Errors and edge cases](Errors-and-Edge-Cases): every error a run showed, exit codes, and the behaviour the README does not mention.
- [FAQ](FAQ): listening, licences, Suno and Udio, game loops in Unity, GPUs, privacy.
- [Works with](Works-With): the plugins it pairs with and why.
- [Versions and upgrading](Versions-and-Upgrading): the releases, what changed in each, and what to check when you upgrade.
- [Development](Development): the checks, the tests, CI and how a release is made.

Elsewhere: the [README](https://github.com/m4bwav/musicwright#readme), the [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md), the [research notes](https://github.com/m4bwav/musicwright/blob/main/ai-docs/research/index.md) and the [issues](https://github.com/m4bwav/musicwright/issues). These pages describe release 0.2.0 (tag `v0.2.0`, commit fb9c567, 2026-12-23).

## How the examples on these pages were made

On 2026-12-23 the program behind these pages ran again from `v0.2.0` on Windows (ffmpeg 9.0.1). Where 0.2.0 answers something else, the page shows the new output, with `/` in its paths. The commands of 0.1.18 and 0.1.19 (`diff`, `seam --chords`, `analyze --bpm`) were run on 2026-11-07 from `v0.1.19`. All others were first run on 2026-11-06 from a fresh clone of the `v0.1.17` tag (6eef41b), in an empty scratch folder, on Windows 11 (Python 3.14.6, ffmpeg 9.0.1, librosa 1.0.0) and on Linux (Ubuntu under WSL 2, Python 3.14.4, a static ffmpeg 7.0.2, no librosa). Apart from the versions `doctor` prints and the wording of one argparse message, the two runs printed the same output, with three exceptions: the path separators (`\` on Windows), the commands that need librosa, and the quietest bands of `mixcheck` on files the 7.0.2 build has to pad (the flags are the same). On 0.1.1, `mixcheck` and `compare` stopped on that Linux ffmpeg for two files; 0.1.2 measures them there too, and since 0.1.6 their loudness, true peak, length and contour there match the Windows run ([Errors](Errors-ffmpeg-missing-or-failing#mixcheck-and-ffmpeg-70)). Most outputs come from the Linux run; the pages say where an output comes from the Windows run (`doctor` against a local ComfyUI, `analyze` and `transcribe` with librosa, `mixcheck` and `compare`). The audio is synthetic: the repository's test fixtures (`tests/fixtures/`: 8 kHz tones and two notation files) and stand-in takes made with ffmpeg, shown on [Workflows](Workflows-a-stand-in-take). No take was generated with a model for these pages, and `gen` appears only with `--dry-run`, against a closed port, or (for `--no-wait` and `--collect`) against a small stand-in inside the verification program that serves one fixture as every take. `render` used its built-in synth (neither run was given FluidSynth). The scratch folder prints as `<work>`, the clone as `<plugin>`, and local timestamps as `<now>`.
