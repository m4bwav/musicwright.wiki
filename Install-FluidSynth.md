**FluidSynth is optional.** `mw.py render` turns a score into audio. With FluidSynth and a General MIDI SoundFont it uses real instrument samples; without them it uses its own sketch synth and says so.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
fluidsynth --version
```

If it prints `FluidSynth runtime version` and a number, you only need a SoundFont ([below](#get-a-soundfont)). If it prints `'fluidsynth' is not recognized` or `command not found`, install it.

## Windows

1. Open the official download page, <https://github.com/FluidSynth/fluidsynth/wiki/Download>, and follow it to the latest release's Windows `.zip`.
2. Unpack it to a folder of your choice, for example `C:\Tools\fluidsynth`.
3. Either add its `bin` folder to the PATH, or set `MUSICWRIGHT_FLUIDSYNTH` to the full path of `fluidsynth.exe`.

This was run on Windows 11 with FluidSynth 2.6.1 from the release archive.

## macOS

Not tested on macOS; written from the official download page, read 2026-12-06. With [Homebrew](https://brew.sh): `brew install fluid-synth`.

## Linux

These steps are for Debian and Ubuntu. Not tested here; the packages exist in Ubuntu 26.04 (checked 2026-12-06):

```sh
sudo apt install fluidsynth fluid-soundfont-gm
```

The second package is a General MIDI SoundFont, installed under `/usr/share/sounds/sf2/`.

## Get a SoundFont

A SoundFont is one `.sf2` file of instrument samples. Any General MIDI SoundFont works; GeneralUser GS was used for this project. Tell `mw.py` where it is with `--sf2`, the `MUSICWRIGHT_SOUNDFONT` variable, or `soundfont` in your studio's `config.json`.

## Check the install

```sh
python mw.py doctor
```

`"fluidsynth"` and `"soundfont"` show the paths it found, or `null`.

## If something goes wrong

- `FluidSynth not found: put fluidsynth on PATH or set MUSICWRIGHT_FLUIDSYNTH`: as the message says.
- `SoundFont not found`: the path given is wrong; check `--sf2` or `MUSICWRIGHT_SOUNDFONT`.
- More in [Troubleshooting](Troubleshooting).
