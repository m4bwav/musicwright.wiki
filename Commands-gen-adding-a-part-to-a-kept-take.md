[Commands](Commands) > [gen](Commands-gen) > Adding a part to a kept take

# Adding a part to a kept take

`--task lego` asks the REST server for one new part that plays along with `--src`. The recipe `acestep-rest-lego` (kept by a listener on 2026-10-18, per its `source`) needs the server started on the 2B base model. The payload turns the planner off (`thinking`, `use_cot_caption` and `use_cot_language` false) so the new part hears the source, turns DCW off and asks for 50 steps; the duration is the source's length (45 s here), and the source is uploaded as `src_audio`:

```sh
python mw.py gen --recipe acestep-rest-lego --task lego --src take.wav --track woodwinds --caption "jazzy flute answering the lead, warm room" --bpm 96 --key "A major" --seeds 8101 --name reply --out music/reply/takes --dry-run
```

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8001",
 "task": "lego",
 "jobs": [
  {
   "seed": 8101,
   "payload": {
    "audio_duration": 45.0,
    "audio_format": "wav",
    "batch_size": 1,
    "thinking": false,
    "prompt": "jazzy flute answering the lead, warm room",
    "lyrics": "[instrumental]",
    "use_random_seed": false,
    "seed": 8101,
    "bpm": 96,
    "key_scale": "A major",
    "task_type": "lego",
```

13 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-7.txt).

The task options are checked before anything is created or sent:

```sh
python mw.py gen --task lego --src take.wav --track woodwinds --caption "flute" --dry-run
python mw.py gen --recipe acestep-rest-lego --task lego --src take.wav --track flute --caption "flute" --dry-run
python mw.py gen --recipe acestep-rest-lego --task lego --src take.wav --caption "flute" --dry-run
python mw.py gen --recipe acestep-rest --track woodwinds --caption "flute" --dry-run
```

```text
{
 "ok": false,
 "command": "gen",
 "error": "--task lego runs on the ACE-Step REST server; use --recipe acestep-rest (in ComfyUI the ACE-Step recipes do cover and repaint, acestep-xl-base does extract)"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "unknown track flute; ACE-Step knows woodwinds, brass, fx, synth, strings, percussion, keyboard, guitar, bass, drums, backing_vocals, vocals (a flute is woodwinds)"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "--task lego needs --track, one of: woodwinds, brass, fx, synth, strings, percussion, keyboard, guitar, bass, drums, backing_vocals, vocals"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "--src and --track need --task (cover, repaint, lego, complete or extract)"
}
[exit 1]
```

A real run returns the host, the queue before submitting, the jobs, the merged parameters, `elapsed_s`, each take's file and measure numbers (duration, loudness, true peak, tail silence, warnings) and the ledger path. That output is not shown here because no take was rendered for this wiki. `gen`'s other errors are on [Errors and edge cases](Errors-gen).
