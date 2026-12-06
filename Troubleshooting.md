Errors a missing or wrong prerequisite gives, and their fixes. For errors from `mw.py` itself, see [Errors and edge cases](Errors-and-Edge-Cases).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `mw.py` starts.** The Python is older than 3.9. Install a newer one.

## ffmpeg

- **`ffmpeg not found on PATH; install ffmpeg ... or set MUSICWRIGHT_FFMPEG`.** See [Install ffmpeg](Install-Ffmpeg). If you just installed it, open a new terminal or restart the agent.

## ComfyUI

- **`doctor` shows every ComfyUI host with `"up": false`.** None is running at the addresses tried. Start ComfyUI, or set `MUSICWRIGHT_COMFYUI` ([Install ComfyUI](Install-ComfyUI)).
- **`"music_models": []`.** That ComfyUI has no music model ([Get a music model](Install-ComfyUI#get-a-music-model)).

## FluidSynth

- **`render` says it used the sketch synth.** FluidSynth or a SoundFont is missing; that is fine for a sketch. For real instruments see [Install FluidSynth](Install-FluidSynth).
