Every error below was printed by `mw.py` 0.1.17 on 2026-11-06 or, where 0.2.0 answers something else, by 0.2.0 on 2026-12-23, unless it says "from the code". The behaviour notes are things the README and the skills do not say.

| Page | What it covers |
|---|---|
| [Exit codes](Errors-exit-codes) | An argparse error is the one failure that is not JSON: |
| [ffmpeg missing or failing](Errors-ffmpeg-missing-or-failing) | With no ffmpeg on `PATH` and no `MUSICWRIGHT_FFMPEG`, an audio command names the first tool it looked for (`measure` asks ffprobe first): |
| [new](Errors-new) | `new` refuses a folder that already has `music.json`: |
| [gen](Errors-gen) | The third and fourth commands point at a closed port, so nothing was submitted. |
| [master says "dynamic"](Errors-master-says-dynamic) | The target needs more gain than the peaks allow, or you asked for a smaller loudness range; the piece was re-levelled. |
| [seam on a downbeat](Errors-seam-on-a-downbeat) | 0.1.1 changed `seam`'s `level_jump_db` from the first and last 50 ms to the median of 50 ms windows over the first and last half second, so... |
| [duck length and mix](Errors-duck-length-and-mix) |  |
| [monobass on opposite-phase lows](Errors-monobass-on-opposite-phase-lows) | `monobass` sends the mid signal of the lows to both channels. |
| [curve](Errors-curve) | Two points at the same time are not refused. |
| [pulse on a sustained tone](Errors-pulse-on-a-sustained-tone) | 0.1.1's `pulse` called `m1.wav`, a slowly swelling tone with no beat, "steady" at 120 bpm, with an `ioi_cv` of 3.39: |
| [transcribe and render](Errors-transcribe-and-render) |  |
| [verdict and ledger](Errors-verdict-and-ledger) |  |
| [Other errors](Errors-other-errors) |  |
