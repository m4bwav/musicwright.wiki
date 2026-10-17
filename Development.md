The repository's rules for people and agents are in [AGENTS.md](https://github.com/m4bwav/musicwright/blob/main/AGENTS.md); `CLAUDE.md` imports it and `.github/copilot-instructions.md` points to it. Session notes, decisions and the research pass are in [ai-docs](https://github.com/m4bwav/musicwright/tree/main/ai-docs).

## Layout

| Path | Holds |
|---|---|
| `skills/<name>/SKILL.md` | the seven skills, each under 200 lines with a description of at most 700 characters |
| `skills/<name>/` companions | `RESEARCH.md`, `CHANGELOG.md`, `LEARNINGS.md`, `TESTS.md`, `MAINTENANCE.md`, `evergreen.json`, `evals/evals.json` |
| `skills/musicwright/scripts/mw.py` | the command-line tool, standard-library Python 3.9+ |
| `skills/musicwright/references/recipes.json`, `loudness.json` | the data `mw.py` reads |
| `tests/check_skills.py`, `tests/test_mw.py` | the checks and the tests |
| `tests/fixtures/` | four small synthetic signals for the agent eval cases |
| `scripts/budget.py` | the size budget |
| `.claude-plugin/plugin.json`, `marketplace.json` | the plugin and its one-plugin marketplace |

## The checks

Run from the repository root before every commit. On a clone of `main` (62231a9) on 2026-10-17, on Linux with ffmpeg 7.0.2 (Windows 11 with ffmpeg 9.0.1 printed the same):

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
.................................................
----------------------------------------------------------------------
Ran 49 tests in <s>s

OK
[exit 0]

$ python scripts/budget.py
largest description characters (always loaded; spec limit 1,024)            679  green<=700   yellow<=1024  green  musicwright-score
all descriptions characters together (always loaded; 7 skills x 700)       4681  green<=4900  yellow<=6000  green  7 skills, ~1170 tokens
largest SKILL.md tokens (loaded on every use)                              1689  green<=2500  yellow<=3500  green  musicwright
largest reference tokens (loaded on demand; scripts are run, not read)     1245  green<=3500  yellow<=5000  green  musicwright-compose/theory.md
installed skills folder KB                                                  256  green<=400   yellow<=800   green  
tracked repository KB                                                      2977  green<=2048  yellow<=4096  yellow 
budget: YELLOW
[exit 0]
```

- `check_skills.py` (standard library only) checks each skill's frontmatter, description length, line count and companion files, the manifests, `recipes.json` and `loudness.json`, relative links, and the public-safety guards: no absolute home-folder path, no private network address, no AI attribution line.
- `test_mw.py` runs every command on synthetic audio it makes in a temporary folder, and `gen` against a fake local ComfyUI and ACE-Step server; it uses no network. It skips the audio tests when ffmpeg is missing, unless `MUSICWRIGHT_REQUIRE_FFMPEG=1`; `MUSICWRIGHT_REQUIRE_LIBROSA=1` makes the `analyze` test required.
- `budget.py` measures what every session loads (the seven descriptions, 4,681 characters together, about 1,170 tokens) and the installed size (256 KB for `skills/`). Red fails CI. On 2026-10-17 every measure was green except the tracked repository size, which was yellow (2,977 KB against a green limit of 2,048): the README's MP3 sample and two images take about 1.2 MB, and the four eval fixtures in `tests/fixtures/` about 1.3 MB.

## CI

`.github/workflows/tests.yml` runs on pushes to `main` and on pull requests:

| Job | Runs |
|---|---|
| `structure` | Ubuntu, macOS and Windows, each on Python 3.9 and 3.14, with ffmpeg from the system's package manager (apt, Homebrew, Chocolatey): `check_skills.py`, then `test_mw.py` with ffmpeg required |
| `analyze` | Ubuntu, Python 3.12, with librosa and soundfile installed: `test_mw.py` with librosa required |
| `budget` | Ubuntu, Python 3.14: `budget.py` |

The first push of `main` (639a18c) failed on Ubuntu's ffmpeg 6.1 (the loop's filter graph) and Homebrew's ffmpeg (no libvorbis). Pull request #1 moved the loop's crossfade into Python and added a fallback to ffmpeg's built-in Vorbis encoder, and `main` at 62231a9 passed every job on 2026-10-17. Dependabot keeps the workflow actions current, weekly.

## Making a release

From AGENTS.md and `.github/workflows/release.yml`:

1. When a packaged file changes, bump the version in `.claude-plugin/plugin.json`, `VERSION` in `mw.py` and the root `CHANGELOG.md`.
2. Push a tag `vX.Y.Z`. The release workflow checks the tag against `plugin.json` (it fails when they differ), installs ffmpeg, runs the three checks, zips `skills/` with the README, LICENSE and SECURITY.md as `musicwright-X.Y.Z.zip`, and publishes a GitHub release with generated notes and install instructions.

No tag has been pushed yet ([Versions and upgrading](Versions-and-Upgrading)). Work goes to `main` through pull requests, and merged branches are deleted.

## Changing a skill

Each skill is an evergreen unit. Before editing one, read its `evergreen.json`: if `next_due` has passed or `contradiction` is set, refresh after the task. Every edit to a SKILL.md gets a CHANGELOG entry with its reason. Model names, licences, prices, ComfyUI nodes and loudness numbers change only with a dated source in that skill's RESEARCH.md. A new `mw.py` command or option gets a test in `test_mw.py`. Nothing in the repository names a person other than the author, a private project, a machine or a local path.

## This wiki

The examples were produced by a verification program that clones `main` into a scratch folder and runs every command a page shows, as the page shows it, on Linux and on Windows; the pages copy its output. The next update reruns it against the new version and compares the outputs section by section.
