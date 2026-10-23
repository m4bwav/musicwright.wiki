The repository's rules for people and agents are in [AGENTS.md](https://github.com/m4bwav/musicwright/blob/main/AGENTS.md); `CLAUDE.md` imports it and `.github/copilot-instructions.md` points to it. Session notes, decisions and the research pass are in [ai-docs](https://github.com/m4bwav/musicwright/tree/main/ai-docs).

## Layout

| Path | Holds |
|---|---|
| `skills/<name>/SKILL.md` | the seven skills, each under 200 lines with a description of at most 700 characters |
| `skills/<name>/` companions | `RESEARCH.md`, `CHANGELOG.md`, `LEARNINGS.md`, `TESTS.md`, `MAINTENANCE.md`, `evergreen.json`, `evals/evals.json` |
| `skills/musicwright/scripts/mw.py` | the command-line tool, standard-library Python 3.9+ |
| `skills/musicwright/scripts/notation.py` | the ABC, tab, MusicXML and MIDI readers and writers, the built-in synth and the melody hints (new in 0.1.1, standard library) |
| `skills/musicwright/references/recipes.json`, `loudness.json` | the data `mw.py` reads |
| `tests/check_skills.py`, `tests/test_mw.py` | the checks and the tests |
| `tests/fixtures/` | four small synthetic signals, two notation files, a melody-check file and a level plan for the agent eval cases |
| `scripts/budget.py` | the size budget |
| `.claude-plugin/plugin.json`, `marketplace.json` | the plugin and its one-plugin marketplace |

## The checks

Run from the repository root before every commit. On a clone of the `v0.1.1` tag on 2026-10-23, on Linux with ffmpeg 7.0.2 and no librosa, so five librosa tests were skipped (Windows 11 with ffmpeg 9.0.1 and librosa 1.0.0 ran all 92):

```sh
python tests/check_skills.py
python tests/test_mw.py
python scripts/budget.py
```

```text
$ python tests/check_skills.py
ok: 7 skills, companions, manifests, recipes and presets, links and text guards
[exit 0]

$ python tests/test_mw.py
.sssss......................................................................................
----------------------------------------------------------------------
Ran 92 tests in <s>s

OK (skipped=5)
[exit 0]

$ python scripts/budget.py
largest description characters (always loaded; spec limit 1,024)            691  green<=700   yellow<=1024  green  musicwright-produce
all descriptions characters together (always loaded; 7 skills x 700)       4738  green<=4900  yellow<=6000  green  7 skills, ~1184 tokens
largest SKILL.md tokens (loaded on every use)                              2041  green<=2500  yellow<=3500  green  musicwright-generate
largest reference tokens (loaded on demand; scripts are run, not read)     2308  green<=3500  yellow<=5000  green  musicwright-produce/mixing.md
installed skills folder KB                                                  446  green<=400   yellow<=800   yellow 
tracked repository KB                                                      2254  green<=2048  yellow<=4096  yellow 
budget: YELLOW
[exit 0]
```

- `check_skills.py` (standard library only) checks each skill's frontmatter, description length, line count and companion files, the manifests, `recipes.json` and `loudness.json`, relative links, and the public-safety guards: no absolute home-folder path, no private network address, no AI attribution line.
- `test_mw.py` runs every command on synthetic audio it makes in a temporary folder (and the two notation fixtures), and `gen` against a fake local ComfyUI and ACE-Step server; it uses no network. It skips the audio tests when ffmpeg is missing, unless `MUSICWRIGHT_REQUIRE_FFMPEG=1`; `MUSICWRIGHT_REQUIRE_LIBROSA=1` makes the librosa tests (`analyze`, `transcribe`) required. It passed on the Linux ffmpeg 7.0.2 build that aborts `mixcheck` on 44.1 kHz files ([Errors](Errors-and-Edge-Cases#mixcheck-and-ffmpeg-70)), so that case is not covered.
- `budget.py` measures what every session loads (the seven descriptions, 4,738 characters together, about 1,184 tokens), the largest SKILL.md and reference, and the installed size. Red fails CI. At 0.1.1 two measures were yellow: the installed `skills/` folder (446 KB against a green limit of 400; it was 256 KB at 0.1.0) and the tracked repository (2,254 KB against 2,048). The 0.1.1 CHANGELOG says the shared MAINTENANCE.md "takes the installed skills from 446 KB to 420 KB"; `budget.py` on the tag printed 446.

## CI

`.github/workflows/tests.yml` runs on pushes to `main` and on pull requests:

| Job | Runs |
|---|---|
| `structure` | Ubuntu, macOS and Windows, each on Python 3.9 and 3.14, with ffmpeg from the system's package manager (apt, Homebrew, Chocolatey): `check_skills.py`, then `test_mw.py` with ffmpeg required |
| `analyze` | Ubuntu, Python 3.12, with librosa and soundfile installed: `test_mw.py` with librosa required, so `analyze` and `transcribe` run for real |
| `budget` | Ubuntu, Python 3.14: `budget.py` |

The first push of `main` (639a18c) failed on Ubuntu's ffmpeg 6.1 (the loop's filter graph) and Homebrew's ffmpeg (no libvorbis). Pull request #1 moved the loop's crossfade into Python and added a fallback to ffmpeg's built-in Vorbis encoder, and `main` at 62231a9 passed every job on 2026-10-17. Dependabot keeps the workflow actions current, weekly.

## Making a release

From AGENTS.md and `.github/workflows/release.yml`:

1. When a packaged file changes, bump the version in `.claude-plugin/plugin.json`, `VERSION` in `mw.py` and the root `CHANGELOG.md`.
2. Push a tag `vX.Y.Z`. The release workflow checks the tag against `plugin.json` (it fails when they differ), installs ffmpeg, runs the three checks, zips `skills/` with the README, LICENSE and SECURITY.md as `musicwright-X.Y.Z.zip`, and publishes a GitHub release with generated notes and install instructions.

Two tags have been released, `v0.1.0` and `v0.1.1` ([Versions and upgrading](Versions-and-Upgrading)). Work goes to `main` through pull requests, and merged branches are deleted.

## Changing a skill

Each skill is an evergreen unit. Before editing one, read its `evergreen.json`: if `next_due` has passed or `contradiction` is set, refresh after the task. Every edit to a SKILL.md gets a CHANGELOG entry with its reason. Model names, licences, prices, ComfyUI nodes and loudness numbers change only with a dated source in that skill's RESEARCH.md. A new `mw.py` command or option gets a test in `test_mw.py`. Nothing in the repository names a person other than the author, a private project, a machine or a local path.

## This wiki

The examples were produced by a verification program that runs every command a page shows, as the page shows it, against a fresh clone of the release tag in a scratch folder, on Linux and on Windows; the pages copy its output. Each update reruns it against the new version and compares the outputs section by section: for 0.1.1 the comparison found every behaviour change listed on [Versions and upgrading](Versions-and-Upgrading#upgrading-from-010), and the Linux run found the `mixcheck` abort.
