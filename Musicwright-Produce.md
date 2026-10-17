`musicwright-produce` finishes and checks audio that exists: loudness to a destination with a true-peak ceiling, two-pass mastering, trimming and fades, formats and sample rates, clipping and silence checks, stems with Demucs or RoFormer, mixing fixes for AI output. Everything is measured before and after. It runs `mw.py measure`, `master`, `edit` and `analyze`.

## When it starts

"master this", "how loud should it be", "normalise to -14", "is this clipping", "convert to ogg", "split the stems", "it's too quiet", "refresh musicwright-produce". Loops for games are [game](Musicwright-Game); fitting a video is [score](Musicwright-Score).

## The steps

1. Measure with `mw.py measure` (duration, rate, integrated loudness, loudness range, true peak, head and tail silence, interior gaps, clipping signs, warnings), optionally `analyze` for tempo and key, and `sheet` to look.
2. Pick the destination preset from `loudness.json` ([the eight presets](Recipes-and-Loudness-Presets#loudness-presets)). Game targets apply to the whole game mix: master every music file of one game to one level and balance against sound effects in the engine.
3. Fix, then master last: trim and fade (`edit`), repair, then loudness (`master`). Too much tail silence: `edit --end <t> --fade-out 2-4`. Clipping in the source: a lower target or a gentle limiter in a DAW, never more compression on dense AI output. Muddy, harsh or dull: it describes the problem and suggests EQ moves from `references/mixing.md`, because the agent cannot judge by ear.
4. Formats: work in WAV or FLAC at the source rate, 48 kHz for games and video, OGG Vorbis for engines, MP3 only for distribution and never for loops (its padding adds silence: +1,728 samples measured when the gapless tag is missing). `edit --out name.ext` converts by extension.
5. Report and record: every deliverable with its path and after-numbers, added to `music.json`.

## What the numbers looked like

`master` on the 45-second stand-in take ([Commands](Commands#master)) went from -16.0 LUFS to -13.9 LUFS for `streaming` and to -17.9 for `game-music`, with one linear gain each. On a steady test tone it reported "dynamic" instead, which is a property of ffmpeg's loudnorm, explained on [Errors and edge cases](Errors-and-Edge-Cases#master-says-dynamic).

## Rules

- Measure before and after every change; never claim an improvement without the numbers.
- Master last, once: re-mastering a mastered file stacks artefacts.
- Keep the original take untouched in `takes/`; write results to `out/`.
- GPL or AGPL tools (Matchering, Essentia) are called as separate programs, never vendored.

Files: `skills/musicwright-produce/references/loudness.md` (targets with sources), `mixing.md`, `ffmpeg.md` (tested recipes, including some `mw.py` does not wrap), `stems.md`. Maintenance: tier `moderate` (next check due 2026-11-16); 6 eval cases, no run recorded.
