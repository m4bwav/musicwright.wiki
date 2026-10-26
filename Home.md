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

## Pages

- [Getting started](Getting-Started): install the plugin or the skills, what `mw.py` needs, `doctor`, the first commands.
- The skills, one page each: [the hub](Musicwright-Hub), [generate](Musicwright-Generate), [compose](Musicwright-Compose), [produce](Musicwright-Produce), [game](Musicwright-Game), [score](Musicwright-Score), [curate](Musicwright-Curate).
- [Commands](Commands): all 25 `mw.py` commands and their options with real output.
- [Recipes and loudness presets](Recipes-and-Loudness-Presets): the five generation recipes, the eight loudness presets, overriding them.
- [The project contract and studio](The-Project-Contract-and-Studio): the project folder, `music.json`, the ledger and the private studio other plugins and later sessions read.
- [Workflows](Workflows): a game loop, a film score under dialogue, a finished download and choosing between takes, end to end.
- [Errors and edge cases](Errors-and-Edge-Cases): every error a run showed, exit codes, and the behaviour the README does not mention.
- [FAQ](FAQ): listening, licences, Suno and Udio, game loops in Unity, GPUs, privacy.
- [Versions and upgrading](Versions-and-Upgrading): the releases, what changed in each, and what to check when you upgrade.
- [Development](Development): the checks, the tests, CI and how a release is made.

Elsewhere: the [README](https://github.com/m4bwav/musicwright#readme), the [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md), the [research notes](https://github.com/m4bwav/musicwright/blob/main/ai-docs/research/index.md) and the [issues](https://github.com/m4bwav/musicwright/issues). These pages describe release 0.1.3 (tag `v0.1.3`, commit 9ad2572, 2026-10-25).

## How the examples on these pages were made

Every command on these pages was run on 2026-10-25 from a fresh clone of the `v0.1.3` tag (9ad2572), in an empty scratch folder, on Windows 11 (Python 3.14.6, ffmpeg 9.0.1, librosa 1.0.0) and on Linux (Ubuntu under WSL 2, Python 3.14.4, a static ffmpeg 7.0.2, no librosa). Apart from the versions `doctor` prints and the wording of one argparse message, the two runs printed the same output, with four exceptions: the path separators (`\` on Windows), the commands that need librosa, the quietest bands and the short-term contour of `mixcheck` on files the 7.0.2 build has to pad (the flags are the same), and `mixcheck`'s true peak on the mono 8 kHz fixture (3 dB apart since 0.1.3). On 0.1.1, `mixcheck` and `compare` stopped on that Linux ffmpeg for two files; 0.1.2 measures them there too, and since 0.1.3 their loudness and length there match the Windows run ([Errors](Errors-and-Edge-Cases#mixcheck-and-ffmpeg-70)). Most outputs come from the Linux run; the pages say where an output comes from the Windows run (`doctor` against a local ComfyUI, `analyze` and `transcribe` with librosa, `mixcheck` and `compare`). The audio is synthetic: the repository's test fixtures (`tests/fixtures/`: 8 kHz tones and two notation files) and stand-in takes made with ffmpeg, shown on [Workflows](Workflows#a-stand-in-take). No take was generated with a model for these pages, and `gen` appears only with `--dry-run`. `render` used its built-in synth (no FluidSynth on either machine). The scratch folder prints as `<work>`, the clone as `<plugin>`, and local timestamps as `<now>`.
