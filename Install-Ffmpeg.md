You need **ffmpeg and ffprobe** for every musicwright audio command: `mw.py` uses them to read, measure, cut, mix and master audio. ffprobe comes in the same download as ffmpeg.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
ffmpeg -version
ffprobe -version
```

If each first line starts `ffmpeg version` or `ffprobe version`, any version works; skip to [Getting started](Getting-Started). If it prints `'ffmpeg' is not recognized` or `command not found`, install it below.

## Windows

The ffmpeg project does not publish Windows installers itself; its download page, <https://ffmpeg.org/download.html>, links to builds by gyan.dev, which is what winget installs:

```sh
winget install --id Gyan.FFmpeg --exact
```

Then close the terminal and open a new one, so it sees the new PATH.

## macOS

Not tested on macOS; written from <https://ffmpeg.org/download.html>, read 2026-12-06. With [Homebrew](https://brew.sh) installed:

```sh
brew install ffmpeg
```

Homebrew's `ffmpeg` is built without libvorbis, so `mw.py` writes OGG files with ffmpeg's own, plainer encoder; their length is right since 0.2.0. `brew install ffmpeg-full` has libvorbis. `mw.py doctor` says when it is missing.

## Linux

These steps are for Debian and Ubuntu.

```sh
sudo apt update
sudo apt install ffmpeg
```

## Check the install

```sh
ffmpeg -version
```

```text
ffmpeg version 9.0.1-full_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers
```

That is the first line on Windows 11 on 2026-12-06. Then `python mw.py doctor` shows the same line under `"ffmpeg"`.

## If something goes wrong

- `'ffmpeg' is not recognized` right after installing: open a new terminal. If it persists, sign out of Windows and back in.
- `doctor` still says `"ffmpeg": null`: the agent was started before the install. Restart the agent.
- ffmpeg is installed but not on the PATH: set `MUSICWRIGHT_FFMPEG` to the full path of `ffmpeg`; ffprobe is looked for beside it.
- More in [Troubleshooting](Troubleshooting).
