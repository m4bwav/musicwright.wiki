[Workflows](Workflows) > A film score under dialogue

# A film score under dialogue

A 46-second cut with hits at 24 and 34 seconds: three movements, each rendered a few seconds longer than its slot, joined on the hits, mastered for the web, then ducked under the cut's dialogue and put back into the video.

```sh
python mw.py join m1.wav m2.wav m3.wav --lengths 24,10,12 --xfade 2 --fade-out 1.5 --out music/short/out/score.wav
python mw.py master music/short/out/score.wav --preset web-video --out music/short/out/score_web.wav
python mw.py duck music/short/out/score_web.wav --under cut.mp4 --out music/short/out/cut_scored.mp4
```

```text
{
 "ok": true,
 "out": "<work>/music/short/out/score.wav",
 "duration_s": 46.0,
 "crossfade_centres_s": [
  24.0,
  34.0
 ],
 "note": "each crossfade starts at the hit point and lasts --xfade seconds"
}
[exit 0]
{
 "ok": true,
 "out": "<work>/music/short/out/score_web.wav",
 "preset": "web-video",
 "target": {
  "lufs": -16,
  "true_peak": -1.5
 },
 "preset_note": "music bed or score under web video; one level for every cue in a film.",
```

33 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Workflows-a-film-score-under-dialogue-1.txt).

The crossfades start on the hits (24.0 and 34.0). The score was mastered before ducking, so `score_web.wav` stays the music stem at -15.9 LUFS for the film's own mix; `cut_scored.mp4` is the review copy with the video stream copied unchanged. Here the stand-in cut is 20 seconds, shorter than the score, so the review copy is 20 seconds long ([duck's length](Errors-duck-length-and-mix)).
