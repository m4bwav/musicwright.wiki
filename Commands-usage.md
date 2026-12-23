[Commands](Commands) > Usage

# Usage

```sh
python mw.py --help
```

<details><summary>The help text</summary>

```text
usage: mw.py [-h] [--version]
             {doctor,new,gen,lora-check,lyriccheck,measure,sheet,master,edit,join,loop,seam,diff,duck,mix,analyze,fatigue,pulse,groove,envelopes,stemcheck,curve,answer,mixcheck,compare,preview,monobass,reverb,render,spread,arrange,notate,transcribe,verdict,ledger,slots,note} ...

musicwright CLI: generate, measure, look at, finish and log music.

Standard-library Python 3.9+. Needs ffmpeg and ffprobe on PATH (or MUSICWRIGHT_FFMPEG
pointing at ffmpeg) for audio work; ComfyUI or the ACE-Step REST server only for `gen`.
Every command prints exactly one JSON object on stdout and fails soft with
{"ok": false, "error": ...}. Run `mw.py <command> -h` for options.

Commands
  doctor   what is installed and reachable (ffmpeg, ComfyUI hosts, music models, ACE-Step REST)
  new      scaffold a music project folder (brief.md, music.json, takes/, out/, sheets/)
  gen      render takes through ComfyUI (ACE-Step 1.5 XL, MiniMax Music 3) or the ACE-Step REST API,
           including parts added to an existing track (--task lego --src --track)
  measure  loudness (LUFS, LRA, true peak), duration, head and tail silence, clipping signs
  sheet    one PNG of spectrogram + waveform rows for several takes (the agent's way to look)
  master   bring a file to a named loudness preset: one gain where the peaks allow it, else a two-pass loudnorm that says so
  edit     trim, fade and convert one file
  join     crossfade movements into one cue
```

87 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-usage-1.txt).

</details>

Each command takes `-h` for its own options.
