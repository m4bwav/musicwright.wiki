musicwright is released as tags on GitHub. Each tag runs the release workflow, which attaches `musicwright-X.Y.Z.zip` (the skills with the README, LICENSE and SECURITY.md) to a [GitHub release](https://github.com/m4bwav/musicwright/releases). Installing from the marketplace takes the `main` branch as it is. `mw.py --version` prints the version, and every `music.json` records the version that made its folder.

| Version | Date | Tag points at | What it holds |
|---|---|---|---|
| 0.1.2 | 2026-10-25 | b56242e (pull request #14) | the 0.1.1 commands and skills with three fixes found by this wiki's 0.1.1 run: `mixcheck` and `compare` on static ffmpeg 7.0.2, `seam` on a downbeat loop, `pulse` on a swelling tone |
| 0.1.1 | 2026-10-23 | 2e5052d (pull request #10) | 25 `mw.py` commands, 5 recipes, 8 loudness presets with an `lra_hint`, notation, mix checks, layering, the listening-check rulings and the bug fixes below |
| 0.1.0 | 2026-10-17 | e22d9f9 (pull request #4) | the seven skills, `mw.py` with 15 commands, 4 recipes, 8 loudness presets, the checks and CI |

## 0.1.2 (2026-10-25)

From the root [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md), with what these pages' runs showed. No command, option or recipe was added; the fixes come from pull request #13.

- `mixcheck` and `compare` no longer stop on ffmpeg builds that abort with `Assertion best_input >= 0` (the static 7.0.2 build) when the 48 kHz stream does not end on a whole second: `mw.py` pads a copy to whole seconds and measures again. On that build the stand-in take now prints the same numbers as the Windows run ([Errors](Errors-and-Edge-Cases#mixcheck-and-ffmpeg-70)).
- `seam` reads the level jump from a robust (Theil-Sen) line through the 50 ms window levels at the seam. The 12-bar loop that starts on the stand-in take's kick went from 3.5 dB, "check by ear", to 1.29 dB, "clean"; a tone that drops to half level still reads 6.02 dB, "audible seam likely" ([Errors](Errors-and-Edge-Cases#seam-on-a-downbeat)).
- `pulse` reports `onset_rise_db` and says `none` when onsets rise under 1 dB. The swelling tone `m1.wav`, called steady at 120 bpm by 0.1.1, now reads 0.41 dB and `none` ([Errors](Errors-and-Edge-Cases#pulse-on-a-sustained-tone)).
- The CHANGELOG corrects 0.1.1's size line: the installed skills are 450 KB (`budget.py`, yellow).

The tests went from 92 to 97. Between the two tags, CI on Ubuntu moved from apt's ffmpeg to a static 9.0 build ([Development](Development#ci)).

## 0.1.1 (2026-10-23)

From the root [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md), with what these pages' runs showed.

New commands, each on [Commands](Commands):

- Listening checks: `mixcheck` (bands, peak-to-loudness, contour, stereo, flags), `compare` (a take beside a reference), `preview` (loudness-matched copies, `--blind`, `--as phone|quiet`), `monobass`.
- Layering: `mix` (gain, offset, pan, `--shelves`, `--automate`, aligned stems), `pulse` (is there a beat), `answer` (does a part sit in the lead's rests), and `gen --task cover|repaint|lego|complete|extract` on the REST server with the new recipe `acestep-rest-lego`.
- Notation: `render` (ABC, tab, MusicXML or MIDI to audio, `--check` with melody hints), `notate` (between the four), `transcribe` (a recording to notes with librosa's pyin or basic-pitch).

Changed commands:

- `analyze` adds tuning against A440, each later file's gap from the first, a repetition share and `--sections`, with the flags OFF-A440, DRIFT and TUNING-GAP. Tempo and key are unchanged (47.85 bpm and A major on the stand-in take, as in 0.1.0).
- `master` adds `--peak` (gain only, no limiter), the preset's `lra_hint`, the name `custom` when only `--lufs` or `--tp` is given, and a dynamic-mode warning that no longer blames peaks on a source with no loudness range.
- `duck` keeps the music's length when the key is shorter, adds `--stem`, and reports `returns` and `duration_s`.
- `seam` reads the level jump as the median of 50 ms windows over half a second each side.
- `gen` adds a scheme to a host given without `http://`, reports `filled_in` and `ignored`, creates `--out` only after checking the options and never on a dry run, and sends `--cfg`, `--steps`, `--shift` and `--set` on the REST route.
- `new` refuses an unknown `--preset`; `verdict` fails on a missing file and records an unlogged take by its stem.
- `master`, `edit`, `join`, `loop`, `duck` and `sheet` create a missing `--out` folder.

The listening checks: the owner judged four blind pairs made with `preview --blind`, and they changed four rules before the release ([decision record](https://github.com/m4bwav/musicwright/blob/main/ai-docs/decisions/2026-10-23-listening-checks.md)). REPEATS was dropped as a flag (a bed at a share of 0.98 sounded less stuck than one at 0.13; the share is still reported). TUNING-GAP fires over 30 cents instead of 15 (a layer 27.6 cents off was heard as in tune). BRIGHT reads as a fatigue pointer (a take at -7.6 dB was slightly tiring, not harsh). Section tags that say who plays are kept in the generate skill but marked as not shown to help.

The skills gained craft from two books (Oltheten, *Mixing With Impact*; DeSantis, *Making Music*) and the game skill builds cue lists from a level plan (after Rogers, *Level Up!*). The skill pages say what changed in each.

## 0.1.0 (2026-10-17)

The first release: seven skills, `mw.py` with 15 commands (doctor, new, gen, measure, sheet, master, edit, join, loop, seam, duck, analyze, verdict, ledger, note), four generation recipes, eight loudness presets, `tests/check_skills.py`, `tests/test_mw.py`, `scripts/budget.py` and CI on Ubuntu, macOS and Windows. This wiki's first version (2026-10-17) described `main` at 62231a9, three pull requests before the tag; between them the eval fixtures in `tests/fixtures/` were remade at 8 kHz, so `tone.wav` measured -13.5 LUFS then and -13.3 now.

## Upgrading from 0.1.1

Update the plugin as below; nothing in a project folder or the studio changes. What a script or an agent that read 0.1.1's output may notice:

| If you relied on | 0.1.2 does |
|---|---|
| `mixcheck` or `compare` exiting 1 with `Assertion best_input >= 0` on some ffmpeg builds | measures a padded copy and exits 0 |
| `seam`'s `level_jump_db` as the median of each half second | a robust line read at the seam; a loop starting on a hit can move from "check by ear" to "clean" |
| `pulse` calling a file `steady` or `weak` from its onset timing alone | `onset_rise_db` on every file with enough onsets; under 1 dB the file is `none`, with a `why` |

## Upgrading from 0.1.0

Update the plugin (Claude Code's `/plugin` menu, or `git pull` in a plain-skills clone; the links stay valid). Nothing in a project folder or the studio needs converting: `contract.md` says fields are added, never renamed. What can change behaviour in a script or an agent that called 0.1.0:

| If you relied on | 0.1.1 does |
|---|---|
| `master --lufs N` reporting `"preset": "streaming"` and writing `<name>_streaming.wav` | `"preset": "custom"`, `<name>_custom.wav`, `preset_note` and `lra_hint` null |
| `duck` output being as long as the `--under` audio | an audio output keeps the music's length; a video output still ends with the video |
| `seam`'s `level_jump_db` from the first and last 50 ms | the median over the first and last half second; the verdict can change ([Errors](Errors-and-Edge-Cases#seam-on-a-downbeat)) |
| `verdict` accepting any path | a missing file that is not a logged take exits 1 |
| verdict lines with `take` set to the file name with its extension | the stem; older lines keep their old value |
| `new --preset <unknown>` writing the name | exits 1 |
| `gen --dry-run` creating `--out` | creates nothing |
| an `--out` folder that did not exist failing `master`, `edit`, `join`, `loop` or `duck` | the folder is created |

Each skill's `CHANGELOG.md` has every change to that skill with its reason.
