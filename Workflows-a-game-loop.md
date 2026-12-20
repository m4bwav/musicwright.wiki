[Workflows](Workflows) > A game loop

# A game loop

A battle theme at 96 bpm needs a 12-bar loop (30 seconds) mastered to the game's level. In a real session the take comes from `gen` with a steady caption ("steady loop, no intro, no ending") rendered 10 to 20 seconds longer than the loop, and the sheet shows where the intro swell ends.

```sh
python mw.py new music/battle --name "Battle loop" --use game-loop --duration 40
python mw.py loop take.wav --start 5 --bars 12 --bpm 96 --out music/battle/out/battle_loop.wav
python mw.py master music/battle/out/battle_loop.wav --preset game-music --out music/battle/out/battle_loop_master.wav
python mw.py seam music/battle/out/battle_loop_master.wav
```

```text
{
 "ok": true,
 "dir": "<work>/music/battle",
 "manifest": {
  "musicwright": "0.1.17",
  "name": "Battle loop",
  "use": "game-loop",
  "duration_s": 40.0,
  "loudness_preset": "game-music",
  "created": "<now>",
  "ai_generated": true,
  "deliverables": [],
  "disclosure": null
 },
 "next": "fill brief.md, then mw.py gen ... --out music/battle/takes"
}
[exit 0]
{
 "ok": true,
 "out": "<work>/music/battle/out/battle_loop.wav",
```

58 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Workflows-a-game-loop-1.txt).

What to read in it: the loop is exactly 30.0 s; `master` applied one gain (`linear`) from -15.8 to -17.9 LUFS; the seam ratio stayed 0.85 after mastering. The loop starts on the kick and the level jump reads 1.29 dB, "clean" (0.1.1 read 3.5 dB and "check by ear": [why](Errors-seam-on-a-downbeat)); a listener plays the loop three times through before it ships. For Unity, import the WAV and set Loop on the AudioSource ([FAQ](FAQ#how-do-i-play-a-loop-in-unity)).
