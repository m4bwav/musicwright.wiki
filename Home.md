# musicwright

musicwright lets an AI agent make music with you: generate takes with local or hosted AI models, judge takes it cannot hear, finish them to a loudness target, cut seamless game loops, fit a score to a film cut, and remember what you liked. It is seven agent skills plus one command-line tool, `mw.py`, written in standard-library Python on top of ffmpeg, which prints one JSON object per command. It is not a music model, a DAW or an MCP server. The models run in your ComfyUI, the ACE-Step REST server or a hosted API, and you listen and decide.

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
- [Commands](Commands): every `mw.py` command and option with real output.
- [Recipes and loudness presets](Recipes-and-Loudness-Presets): the four generation recipes, the eight loudness presets, overriding them.
- [The project contract and studio](The-Project-Contract-and-Studio): the project folder, `music.json`, the ledger and the private studio other plugins and later sessions read.
- [Workflows](Workflows): a game loop, a film score under dialogue and a finished download, end to end.
- [Errors and edge cases](Errors-and-Edge-Cases): every error a run showed, exit codes, and the behaviour the README does not mention.
- [FAQ](FAQ): listening, licences, Suno and Udio, game loops in Unity, GPUs, privacy.
- [Versions and upgrading](Versions-and-Upgrading): what has been released and what changed.
- [Development](Development): the checks, the tests, CI and how a release is made.

Elsewhere: the [README](https://github.com/m4bwav/musicwright#readme), the [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md), the [research notes](https://github.com/m4bwav/musicwright/blob/main/ai-docs/research/index.md) and the [issues](https://github.com/m4bwav/musicwright/issues). The plugin is version 0.1.0; no release has been tagged yet, so these pages describe the `main` branch as of 2026-10-17 (commit 62231a9).

## How the examples on these pages were made

Every command on these pages was run on 2026-10-17 from a fresh clone of `main` (62231a9), in an empty scratch folder, on Linux (Ubuntu under WSL 2, Python 3.14.4, a static ffmpeg 7.0.2). The same program ran on Windows 11 (Python 3.14.6, ffmpeg 9.0.1) and printed the same numbers; only the path separators differed (`\` on Windows). Two outputs come from the Windows run only, and their pages say so: `doctor` against a local ComfyUI, and `analyze` with librosa. The audio is synthetic: the repository's test fixtures (`tests/fixtures/`, 22.05 kHz tones) and stand-in takes made with ffmpeg, shown on [Workflows](Workflows#a-stand-in-take). No take was generated with a model for these pages, and `gen` appears only with `--dry-run`. The scratch folder prints as `<work>`, the clone as `<plugin>`, and local timestamps as `<now>`.
