You need **ComfyUI with a music model** for `mw.py gen`, which renders songs with ACE-Step 1.5 XL or MiniMax Music 3 on your own graphics card. ComfyUI is a free program that runs AI models locally. Without it, every other command works on audio you already have, and `gen --dry-run` still prints what it would send. A hosted API is the other route, at a cost you approve.

## Hardware

ComfyUI wants an NVIDIA graphics card. On a 16 GB RTX 5060 Ti, ACE-Step 1.5 XL rendered three 60-second takes of one prompt; the README's samples come from that card. Smaller cards: not tested here. An Apple Silicon Mac also ran ACE-Step 1.5 XL through ComfyUI for this project, but its timings were not recorded.

## Do you already have it?

If ComfyUI is running, open <http://127.0.0.1:8188> in a browser; you should see its node editor. From a terminal you can ask its API:

```sh
curl http://127.0.0.1:8188/system_stats
```

If it prints a JSON reply with `"comfyui_version"`, skip to [Get a music model](#get-a-music-model). If it says it could not connect, ComfyUI is not running or not installed.

## Windows

The official desktop app is the simplest route.

1. Go to <https://www.comfy.org/download> and click the Windows download (it needs an NVIDIA card).
2. Run the installer. It asks where to keep models and files; pick a drive with room.
3. When the window opens, ComfyUI is running.

Or with winget:

```sh
winget install --id Comfy.ComfyUI-Desktop --exact
```

The portable build from <https://github.com/Comfy-Org/ComfyUI/releases> works as well: unpack it and run `run_nvidia_gpu.bat`.

## macOS

Not tested on macOS; written from <https://docs.comfy.org/installation/desktop/overview>, read 2026-12-06. The desktop app needs an Apple Silicon Mac.

## Linux

Not tested on Linux; follow the manual install at <https://docs.comfy.org/installation/manual_install>, read 2026-12-06 (a git clone, then `pip install -r requirements.txt` in a virtual environment).

## Get a music model

1. In ComfyUI, open **Templates** and pick the audio category.
2. Choose an ACE-Step 1.5 template. ComfyUI lists the model files it needs and offers to download them.
3. Run it once so the model is in place. `python mw.py doctor` then lists the file under `music_models` and the recipe under `recipes_runnable`.

## Point musicwright at it

`mw.py` tries `http://127.0.0.1:8188` and `http://127.0.0.1:8000` (the desktop app's port) unless you set `MUSICWRIGHT_COMFYUI` to a comma-separated list of hosts, for example a second PC:

```sh
# Windows (PowerShell), for this terminal only
$env:MUSICWRIGHT_COMFYUI = "http://127.0.0.1:8188,http://192.168.1.20:8188"
# macOS and Linux
export MUSICWRIGHT_COMFYUI=http://127.0.0.1:8188,http://192.168.1.20:8188
```

## Check the install

```sh
python mw.py doctor
```

Part of the reply from Windows 11 on 2026-12-06, for a ComfyUI on port 8199:

```text
 "comfyui": [
  {
   "host": "http://127.0.0.1:8199",
   "up": true,
   "comfyui": "0.44.2",
   "device": "cuda:0 NVIDIA GeForce RTX 5060 Ti : cudaMallocAsync",
   "vram_gb": 15.9,
   "music_models": [
    "acestep_v1.5_turbo_bf16.safetensors",
    "acestep_v1.5_xl_base_bf16.safetensors",
    "acestep_v1.5_xl_sft_bf16.safetensors",
```

## If something goes wrong

- `doctor` shows the host with `"up": false`: ComfyUI is not running, or runs on another port. Start it, or set `MUSICWRIGHT_COMFYUI`.
- `"music_models": []`: that ComfyUI has no music model yet. See [Get a music model](#get-a-music-model).
- More in [Troubleshooting](Troubleshooting).
