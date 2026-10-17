`musicwright-game` handles music for games: seamless loops (bar-exact length, tail crossfaded into the head, a seam check), intro then loop, vertical layers and stems, stingers, victory and defeat cues, conventions and lengths for menu, map, combat and boss music, listener fatigue, Unity import, OGG loop tags, FMOD and Wwise basics, and Steam's AI disclosure. It runs `mw.py loop` and `seam`.

## When it starts

"make this loop seamless", "music for my deckbuilder", "combat music with layers", "import music into Unity", "why does my loop click", "intro then loop", "refresh musicwright-game". Generating the audio is [generate](Musicwright-Generate).

## The steps

1. Plan the set by game state (menu, map, combat, boss, shop, victory, defeat, stingers). Long sessions tire players: 2 to 4 minute loops with A/B variation, several tracks per area, a sparse 1 to 4 kHz range left for sound effects, silence between fights. Loop length in seconds = bars x beats per bar x 60 / bpm: at 96 bpm in 4/4, 32 bars = 80 s.
2. Generate for looping: a take at the planned bpm and key, 10 to 20 s longer than the loop, with a steady caption ("steady loop, no intro, no ending"), WAV or FLAC only.
3. Cut the loop: `mw.py loop <take> --start <s> --bars <N> --bpm <bpm> --xfade 1.5 --out out/<name>_loop.wav [--ogg]`. The tail after the loop end is crossfaded into the head, so reverb tails carry over; the result is exactly N bars ([Commands](Commands#loop)).
4. Read the seam, then ask a person to play it three times through and listen at the seams: only a listener can tell whether the last bar leads back to the first.
5. Master after looping to `game-music`, then run `seam` again on the mastered file.
6. Into the engine, and disclose (below).

## What the seam check measures

`seam` compares the jump between the file's last and first sample with the file's own 99th-percentile step (`ratio`), and the loudness of its first and last 50 ms (`level_jump_db`). From the code: "clean" needs a ratio of 2 or less and a level jump under 3 dB; "check by ear" a ratio of 5 or less and under 6 dB; anything else is "audible seam likely". A loop that starts on a drum hit can read "check by ear" with a smooth seam, because the first 50 ms hold the hit and the last 50 ms its decay: on the stand-in take, the 12-bar loop from 5.0 s read a ratio of 0.85 and a level jump of 4.51 dB; the same loop from 5.3 s read 0.89 and 0.47 dB, "clean" ([the outputs](Errors-and-Edge-Cases#seam-on-a-downbeat)).

## Unity

From `references/unity.md` (Unity 6.6 manual, checked 2026-10-17): music clips as Streaming with Vorbis compression, Load In Background on, Preload off; short loops and stingers Compressed In Memory. Unity ignores OGG loop tags and has no loop import setting, so a simple loop is `AudioSource.loop = true` on the file `mw.py loop` wrote, and intro then loop is two sources started with `PlayScheduled`, the second at the end of the first. The FAQ has [the snippet](FAQ#how-do-i-play-a-loop-in-unity).

## Disclosure

Steam's Content Survey covers AI-made sound that ships with the game; the disclosure line goes on the store page (generate's `references/licences.md` has the wording). Each deliverable goes into `music.json` with its loop data (bars, bpm, length) and model.

## Rules

- No MP3 anywhere in the loop chain; no fades or silence inside a loop file.
- Every music file of one game at one loudness.
- Layers of one piece come from one take (stems) or one seed, never from unrelated renders.

Files: `skills/musicwright-game/references/loops.md`, `unity.md`, `adaptive.md`. Maintenance: tier `moderate` (next check due 2026-11-16); 6 eval cases, no run recorded.
