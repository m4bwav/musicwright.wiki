musicwright has no tagged release yet. The repository was created on 2026-10-17 with version 0.1.0 in `.claude-plugin/plugin.json` and `mw.py` (`mw.py --version` prints `0.1.0`), and the root CHANGELOG lists 0.1.0 as "unreleased". Installing from the marketplace takes the `main` branch as it is.

| Version | Date | State | What it holds |
|---|---|---|---|
| 0.1.0 | 2026-10-17 | on `main`, not tagged | the seven skills, `mw.py` with 15 commands, 4 recipes, 8 loudness presets, the checks and CI |

## Changes on main since the first commit

All on 2026-10-17, still version 0.1.0:

- 62231a9 (pull request #1): `loop` builds the crossfade on raw samples in Python instead of an ffmpeg `amix`/`concat` graph, which ffmpeg 6.1 refused; `join` names its `atrim` options; `.ogg` output falls back to ffmpeg's built-in Vorbis encoder when the build has no libvorbis (Homebrew's ffmpeg). Callers see the same options and fields. In these pages' runs, the seam numbers of the same loops moved slightly (ratio 0.87 to 0.85 on the 12-bar stand-in loop) and the OGG loop's seam ratio fell from 1.06 to 0.56.
- 639a18c: the eval fixtures in `tests/fixtures/` were added to the repository.
- 21220f2: the first commit, version 0.1.0.

## Upgrading

Nothing to upgrade from yet. When a release is tagged, the release workflow attaches `musicwright-X.Y.Z.zip` to a GitHub release, and the [releases page](https://github.com/m4bwav/musicwright/releases) lists them. The project folder and the studio are designed to carry across versions: `contract.md` says fields are added, never renamed, and `music.json` records the version that made each folder.

The root [CHANGELOG](https://github.com/m4bwav/musicwright/blob/main/CHANGELOG.md) has the plugin's versions; each skill's `CHANGELOG.md` has every change to that skill with its reason.
