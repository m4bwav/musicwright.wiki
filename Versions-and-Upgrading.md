musicwright is released as tags on GitHub. Each tag runs the release workflow, which attaches `musicwright-X.Y.Z.zip` (the skills with the README, LICENSE and SECURITY.md) to a [GitHub release](https://github.com/m4bwav/musicwright/releases). Installing from the marketplace takes the `main` branch as it is. `mw.py --version` prints the version, and every `music.json` records the version that made its folder.

| Version | Date | Tag points at | What it holds |
|---|---|---|---|
| 0.3.1 | 2026-12-26 | c7e6d70 (pull request #235) | corrected notes in two of the ComfyUI templates |
| 0.3.0 | 2026-12-25 | a8d1483 (pull request #234) | ComfyUI templates for cover, repaint and extract, shown in Browse Templates |
| 0.2.1 | 2026-12-23 | d3ce8b3 (pull request #232) | `render` keeps a MIDI file it did not write; on the REST server a failed seed no longer costs the ledger rows of the other takes |
| 0.2.0 | 2026-12-23 | fb9c567 (pull request #230) | an intro and its loop in one file, one gain in `master`, `join` refuses short parts, `seam` on every channel, right OGG lengths; REST cover options |
| 0.1.77 | 2026-12-22 | see the [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md) for 0.1.64 to 0.1.77 | `lora-check` reads PEFT and ai-toolkit files, `gen` waits for a busy ComfyUI and keeps the good seeds, `lyriccheck` hears singing again |
| 0.1.63 | 2026-12-19 | 83088b5 (pull request #197) | `render` reads procwright JSON, `render --mp4` synced piano-roll video, `--twice` determinism check, `mw.py spread` |
| 0.1.19 | 2026-11-07 | 3211a94 (pull request #114) | blind test results: under-speech caption words removed, `qsin` kept for fade-outs, a roll-off note for 128 kbps MP3 |
| 0.1.18 | 2026-11-06 | bbcb436 (pull request #110) | `diff`, `seam --chords`, `analyze --bpm` and `key_ends`, dither and `--bits` in `loop`, a clearer pack refusal |
| 0.1.17 | 2026-11-06 | 6eef41b (pull request #104) | `master --shared-gain`; the SFT pack recommended for calm and combat; stingers play at once by default |
| 0.1.16 | 2026-11-06 | 45eb45a (pull request #96) | craft notes in produce, `analyze` and `pulse` readings, and compose, from three books |
| 0.1.15 | 2026-11-06 | d6cd6cc (pull request #95) | craft notes in score, produce, compose and generate, from four books |
| 0.1.14 | 2026-11-06 | f47f139 (pull request #94) | craft notes in produce's `mixing.md` |
| 0.1.13 | 2026-11-06 | 243981f (pull request #93) | the recipe `acestep-xl-sft-pack`, YuE2 melody cover, `analyze` `harmony`, the intro join fix, `references/interactive.md` |
| 0.1.12 | 2026-11-05 | a85b59b (pull request #88) | research notes only |
| 0.1.11 | 2026-11-04 | d595ea6 (pull request #82) | listener verdicts in recipe sources and extract notes; no setting changed |
| 0.1.10 | 2026-11-03 | 3324a09 (pull request #76) | `doctor` reports the askwright `ask.py`; produce, generate, score and compose carry the sound-test rule |
| 0.1.9 | 2026-11-03 | b86391e (pull request #75) | the hub's take loop puts sound tests on an askwright page when that plugin is installed |
| 0.1.8 | 2026-11-03 | 23b35cd (pull request #69) | the recipes `stable-audio3-medium` and `yue2-3b-int8`, ComfyUI cover follows semantic hints by default, and three fixes from this wiki's 0.1.7 run |
| 0.1.7 | 2026-11-03 | f9482a1 (pull request #67) | adds `mw.py curve`, extract and semantic-hint cover inside ComfyUI, the recipe `acestep-xl-base` and vendored custom nodes |
| 0.1.6 | 2026-11-02 | 48127f9 (pull request #51) | `pulse --threshold adaptive`, `analyze` key margin, the `mixcheck` true peak and contour fix, cover and repaint inside ComfyUI, `gen --no-wait` logging and `--collect` |
| 0.1.5 | 2026-11-01 | 85daa78 (pull request #20) | craft only: a rhythm and groove section in Compose's `theory.md` |
| 0.1.4 | 2026-11-01 | 7fe75fb (pull request #19) | `render --check` `key_fit`, and notes in Compose and Generate |
| 0.1.3 | 2026-10-25 | 9ad2572 (pull request #16) | the 0.1.2 commands and skills with three fixes found by this wiki's 0.1.2 run: loudness and true peak after `mixcheck`'s padded retry, `mixcheck`'s exact `duration_s`, no tempo beside `pulse` `none` |
| 0.1.2 | 2026-10-25 | b56242e (pull request #14) | the 0.1.1 commands and skills with three fixes found by this wiki's 0.1.1 run: `mixcheck` and `compare` on static ffmpeg 7.0.2, `seam` on a downbeat loop, `pulse` on a swelling tone |
| 0.1.1 | 2026-10-23 | 2e5052d (pull request #10) | 25 `mw.py` commands, 5 recipes, 8 loudness presets with an `lra_hint`, notation, mix checks, layering, the listening-check rulings and the bug fixes below |
| 0.1.0 | 2026-10-17 | e22d9f9 (pull request #4) | the seven skills, `mw.py` with 15 commands, 4 recipes, 8 loudness presets, the checks and CI |

## 0.2.0 (2026-12-23)

What to check when you upgrade:

- `master` keeps the loudness range. `--lra` has no default any more (it was 11); give it when you want the range squeezed. Files that an older version reported as `dynamic` are worth mastering again.
- `join` refuses a part that is too short for its slot. Read `crossfade_starts_s` for the hits; `crossfade_centres_s` still carries the same list.
- `seam` reads every channel and finds silence at the seam, so a file that read "clean" can now read worse. Its reply has new fields: `gap_ms`, `why`, `channel`, `samples`, `rate`.
- `edit`, `join`, `loop`, `curve` and `monobass` now always reply with a `warnings` list.
- No command writes over one of its inputs any more.
- An OGG that an older version tagged can be up to 841 samples too long with ffmpeg 9.1. Write it again if it has to loop.

New: `loop --intro-from`, `gen --cover-noise` and `--no-fsq` on the REST route.

## 0.1.19 (2026-11-07)

No command changed. The advice to caption cues under speech with texture words is gone after it failed a blind test, so do not expect those words to clear a cue for a voice.

## 0.1.18 (2026-11-06)

Adds `diff` and the options under [seam](Commands-seam), [loop](Commands-loop) and [analyze](Commands-analyze). `loop`'s default 16-bit WAV is now dithered, so its samples differ from an earlier version's.

## 0.1.17 (2026-11-06)

Update the plugin as below. `master` takes several files with `--shared-gain`; without it, several files are refused and one file behaves as before. No recipe default changed.

## 0.1.14 to 0.1.16 (2026-11-06)

No command changes. The `reading` text of `analyze` and `pulse` changed in 0.1.16; anything that matches that text needs a look.

## 0.1.13 (2026-11-06)

`analyze` gains `harmony` per file, and the recipe list gains `acestep-xl-sft-pack`, which `doctor` lists as runnable only with its custom nodes. `gen --recipe yue2-3b-int8 --task cover` is new. If you built an intro then loop by the old advice, cutting the intro at S, recut it at S+L: on real takes the old cut jumped 0.17-0.58 at the join against a typical step near 0.01 (`musicwright-game`).

## 0.1.11 and 0.1.12 (2026-11-04, 2026-11-05)

Notes only. No command changes.

## 0.1.10 (2026-11-03)

Update the plugin as below. `doctor` gains `askwright`, the path of `ask.py` or `null`, and `askwright_hint` when it is `null`. It looks in `MUSICWRIGHT_ASKWRIGHT`, then `askwright` in the studio `config.json`, then the plugin cache. The tests went from 112 to 113 and the installed skills from 576 to 582 KB.

## 0.1.9 (2026-11-03)

No command changes. With the askwright plugin installed, the take loop puts a sound test on an askwright page, reads the answers back and records them with `mw.py verdict`. Without it, the test stays in chat.

## 0.1.8 (2026-11-03)

- New recipes from a listener's keeps: `stable-audio3-medium` and `yue2-3b-int8`. YuE2 needs lyrics and saves its ABC plan beside the take. `doctor` also looks for checkpoints.
- `gen --task cover` in ComfyUI follows the source's semantic hints unless `--strength` is given. The old default was denoise 0.6.
- Fixes from this wiki's 0.1.7 run: extract without a caption sends empty text instead of null, `curve` prints no zero-length span, and the `acestep-rest` recipe's `use` line no longer says ComfyUI lacks the source tasks.

The tests went from 110 to 112 and the installed skills from 569 to 576 KB.

## 0.1.7 (2026-11-03)

- `mw.py curve` ranks takes against a target loudness shape ([Commands](Commands-curve)).
- `gen --recipe acestep-xl-base --task extract --track NAME` runs ACE-Step 1.5 extract inside ComfyUI, through nodes vendored from ComfyUI_RyanOnTheInside at 52daf66 (MIT). `sft` recipes refuse extract.
- `gen --task cover --hints` covers inside ComfyUI from the source's semantic hints at denoise 1, refused with `--strength` or on REST.

## 0.1.6 (2026-11-02)

- `pulse --threshold adaptive`; the default stays global, so earlier readings hold, and each row says which threshold ran.
- `analyze` reports `key_margin` and `runner_up_relation`, and flags KEY-AMBIGUOUS under 0.05.
- `gen --task cover|repaint` runs on the ACE-Step ComfyUI recipes, with the `AudioLatentRepaintMask` node shipped in `comfy_nodes/`.
- `gen --no-wait` logs `queued` rows and `gen --collect DIR` fetches finished jobs. `--no-wait` on the REST route is now an error.
- `mixcheck` and `compare` read loudness and true peak from the file as it is: on the mono `take_s1.flac`, -10.5 dBTP on both builds. After the padded retry, the contour drops the seconds that reach into the padding.
- A `fluidsynth` key in the studio `config.json`, and Generate says to listen for a known tune before releasing any cue.

## 0.1.5 (2026-11-01)

Compose gains a "Rhythm and groove" section in `theory.md`. `mw.py` did not change behaviour.

## 0.1.4 (2026-11-01)

`render --check` adds `key_fit`. Compose adds a MIDI and ABC header rule and events over grids. Generate adds a temperature ladder, melody-copy check rows and an ACE-Step control map.

Across 0.1.4 to 0.1.7 the tests went from 97 to 110 and the installed skills from 452 to 569 KB.

## 0.1.3 (2026-10-25)

From the root [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md), with what these pages' runs showed. No command, option or recipe was added; the fixes come from pull request #16.

- On ffmpeg builds that abort with `best_input` (the static 7.0.2 build), `mixcheck` and `compare` still measure the padded copy for bands, stereo and contour, but take integrated loudness and true peak from the original file. A 3.5-second 44.1 kHz tone reads -21.8 LUFS on 7.0.2 and on 9.0.1 (0.1.2 read -22.0 on 7.0.2). On the 8 kHz mono `take_s1.flac` the 7.0.2 run's true peak moved from -13.5 to -10.5 dBTP, which now differs from the Windows run's -13.5 ([Errors](Errors-ffmpeg-missing-or-failing#mixcheck-and-ffmpeg-70)).
- `mixcheck` `duration_s` is the file's length, not a count of whole-second blocks: 3.5 for that tone (0.1.2 printed 4), and whole-second files now print `45.0` where 0.1.2 printed `45`.
- `pulse` sets `tempo_bpm`, `grid_deviation` and `grid_chance` to null when it says `none`: `m1.wav` printed 120.0, 0.02 and 0.219 in 0.1.2 ([Commands](Commands-pulse)).

The tests stay at 97; the installed skills went from 450 to 452 KB.

## 0.1.2 (2026-10-25)

From the root [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md), with what these pages' runs showed. No command, option or recipe was added; the fixes come from pull request #13.

- `mixcheck` and `compare` no longer stop on ffmpeg builds that abort with `Assertion best_input >= 0` (the static 7.0.2 build) when the 48 kHz stream does not end on a whole second: `mw.py` pads a copy to whole seconds and measures again. On that build the stand-in take now prints the same numbers as the Windows run ([Errors](Errors-ffmpeg-missing-or-failing#mixcheck-and-ffmpeg-70)).
- `seam` reads the level jump from a robust (Theil-Sen) line through the 50 ms window levels at the seam. The 12-bar loop that starts on the stand-in take's kick went from 3.5 dB, "check by ear", to 1.29 dB, "clean"; a tone that drops to half level still reads 6.02 dB, "audible seam likely" ([Errors](Errors-seam-on-a-downbeat)).
- `pulse` reports `onset_rise_db` and says `none` when onsets rise under 1 dB. The swelling tone `m1.wav`, called steady at 120 bpm by 0.1.1, now reads 0.41 dB and `none` ([Errors](Errors-pulse-on-a-sustained-tone)).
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

## Upgrading from 0.1.7

Update the plugin as below, and copy `comfy_nodes/musicwright_nodes` into ComfyUI's `custom_nodes` again if you use it. What a script or an agent that read 0.1.7's output may notice:

| If you relied on | 0.1.8 does |
|---|---|
| `gen --task cover` in ComfyUI without `--strength` | follows semantic hints at denoise 1 and needs the custom nodes; pass `--strength` for a partial denoise |
| the list of recipes in `doctor` or in `gen`'s error | two more, `stable-audio3-medium` and `yue2-3b-int8` |
| `ignored_note` on `minimax-music3` | says "this model" instead of naming MiniMax Music 3 |

## Upgrading from 0.1.3

Update the plugin as below; nothing in a project folder or the studio changes. Copy `skills/musicwright/comfy_nodes/musicwright_nodes` into ComfyUI's `custom_nodes` and restart it before using repaint, extract or `--hints` there. What a script or an agent that read 0.1.3's output may notice:

| If you relied on | 0.1.7 does |
|---|---|
| `mixcheck` or `compare` true peak on a mono file | 3 dB higher on the normal pass (`hot.wav` -3.0 to 0.0 dBTP), with `plr_db` and `psr_db` up by the same amount |
| the short-term contour after a padded retry | drops the seconds that reach into the padding (-22.5 to -21.8 LUFS on the 3.5-second tone) |
| `--no-wait` logging nothing | a `queued` ledger row per job; `ledger` readers may meet the new row type, and on REST it is now an error |
| exact `analyze`, `pulse` or `render --check` fields | new fields `key_margin`, `runner_up_relation`, `threshold`, `key_fit`, and a KEY-AMBIGUOUS flag |
| the list of recipes in `doctor` or in `gen`'s error | one more, `acestep-xl-base` |

## Upgrading from 0.1.2

Update the plugin as below; nothing in a project folder or the studio changes. What a script or an agent that read 0.1.2's output may notice:

| If you relied on | 0.1.3 does |
|---|---|
| `mixcheck` `duration_s` as a whole number | a float with the file's real length (`3.5`, `45.0`) |
| `tempo_bpm`, `grid_deviation` or `grid_chance` as numbers on every `pulse` file | null when `pulse` is `none` |
| `mixcheck` loudness and true peak on a build that pads (static 7.0.2) | read from the original file: loudness matches other builds; true peak on a mono file can read 3 dB higher than on a build that does not pad |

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
| `seam`'s `level_jump_db` from the first and last 50 ms | the median over the first and last half second; the verdict can change ([Errors](Errors-seam-on-a-downbeat)) |
| `verdict` accepting any path | a missing file that is not a logged take exits 1 |
| verdict lines with `take` set to the file name with its extension | the stem; older lines keep their old value |
| `new --preset <unknown>` writing the name | exits 1 |
| `gen --dry-run` creating `--out` | creates nothing |
| an `--out` folder that did not exist failing `master`, `edit`, `join`, `loop` or `duck` | the folder is created |

Each skill's `CHANGELOG.md` has every change to that skill with its reason.
