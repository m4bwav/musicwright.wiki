[Commands](Commands) > [gen](Commands-gen) > Cover, repaint and extract inside ComfyUI

# Cover, repaint and extract inside ComfyUI

Since 0.1.6, `--task cover` and `--task repaint` run on the ACE-Step ComfyUI recipes, and since 0.1.7 `--task extract` runs on `acestep-xl-base`. `gen` uploads `--src` to ComfyUI's `input/musicwright` folder. With `--strength`, cover is a partial denoise of the encoded source at 1 - `--strength`; without it, since 0.1.8, cover follows the semantic hints, which won one listener's blind pair against a plain cover at denoise 0.7. Repaint uses the `AudioLatentRepaintMask` node.

The other custom nodes, `MWAceStep15TaskTextEncode`, `MWAceStep15ExtractGuider` and `MWAceStep15CoverGuider`, are vendored from ComfyUI_RyanOnTheInside at 52daf66 (MIT) with its import-time mask patch left out. All of them ship in `skills/musicwright/comfy_nodes/musicwright_nodes`: copy that folder into ComfyUI's `custom_nodes` and restart ComfyUI. A real run checks the host for the node first ([Errors](Errors-gen#gen-with-a-source-inside-comfyui)).

Since 0.3.0 the folder also holds three ready workflows, so none of this needs a graph drawn by hand: after the restart, open Browse Templates in ComfyUI and pick "Cover a song", "Redo a part of a song" or "Take one instrument out" under musicwright_nodes. Load your song in the node YOUR SONG and run. If you copied the folder before 0.3.1, copy it again.

- "Redo a part of a song": both seconds must lie inside the song. Past its end the song comes back unchanged, with no message.
- "Take one instrument out": pick the part as the track_name in WHAT IT SHOULD SOUND LIKE. The track_name in the guider changes nothing (the note in 0.3.0 said to set both). A part that the song lacks comes out nearly silent.
- "Cover a song": set the tempo and key of the song you load.

```sh
python mw.py gen --task cover --src take.wav --strength 0.7 --caption "warm felt piano, same tune" --duration 45 --bpm 96 --key "A minor" --seeds 21 --name cover --out music/cover/takes --dry-run
```

<details><summary>The dry run</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 21,
   "graph": {
    "1": {
     "class_type": "UNETLoader",
     "inputs": {
      "unet_name": "acestep_v1.5_xl_sft_bf16.safetensors",
      "weight_dtype": "default"
     }
    },
    "2": {
     "class_type": "DualCLIPLoader",
     "inputs": {
      "clip_name1": "qwen_0.6b_ace15.safetensors",
      "clip_name2": "qwen_1.7b_ace15.safetensors",
```

142 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-8.txt).

</details>

```sh
python mw.py gen --task repaint --src take.wav --start 10 --end 20 --caption "warm felt piano" --duration 45 --bpm 96 --key "A minor" --seeds 22 --name fix --out music/fix/takes --dry-run
```

<details><summary>The dry run</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 22,
   "graph": {
    "1": {
     "class_type": "UNETLoader",
     "inputs": {
      "unet_name": "acestep_v1.5_xl_sft_bf16.safetensors",
      "weight_dtype": "default"
     }
    },
    "2": {
     "class_type": "DualCLIPLoader",
     "inputs": {
      "clip_name1": "qwen_0.6b_ace15.safetensors",
      "clip_name2": "qwen_1.7b_ace15.safetensors",
```

155 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-9.txt).

</details>

Extract takes no caption:

```sh
python mw.py gen --recipe acestep-xl-base --task extract --src take.wav --track drums --duration 45 --seeds 31 --name drums --out music/parts --dry-run
```

<details><summary>The dry run</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 31,
   "graph": {
    "1": {
     "class_type": "UNETLoader",
     "inputs": {
      "unet_name": "acestep_v1.5_xl_base_bf16.safetensors",
      "weight_dtype": "default"
     }
    },
    "2": {
     "class_type": "DualCLIPLoader",
     "inputs": {
      "clip_name1": "qwen_0.6b_ace15.safetensors",
      "clip_name2": "qwen_1.7b_ace15.safetensors",
```

188 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-10.txt).

</details>

`--hints` (implied since 0.1.8 when `--strength` is absent) replaces the partial denoise with `MWAceStep15CoverGuider` at denoise 1:

```sh
python mw.py gen --task cover --hints --src take.wav --caption "warm felt piano, same tune" --duration 45 --bpm 96 --key "A minor" --seeds 32 --name hints --out music/cover/takes --dry-run
```

<details><summary>The dry run</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 32,
   "graph": {
    "1": {
     "class_type": "UNETLoader",
     "inputs": {
      "unet_name": "acestep_v1.5_xl_sft_bf16.safetensors",
      "weight_dtype": "default"
     }
    },
    "2": {
     "class_type": "DualCLIPLoader",
     "inputs": {
      "clip_name1": "qwen_0.6b_ace15.safetensors",
      "clip_name2": "qwen_1.7b_ace15.safetensors",
```

182 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-11.txt).

</details>

The skill's `references/acestep-rest.md` and `acestep.md` hold what the project measured on one machine, none of it run for this wiki. Cover at strength 0.7 kept a 30-second source's structure with new timbre, and 0.85 was nearly a copy and clipped at 0 dBTP, so they advise 0.5 to 0.75. Repaint's kept audio comes back through a VAE round trip, with correlation 0.96 to 1.00. Extract's first run took 15 s warm for 30 s, but its drums and vocals takes of one source correlated 0.97, and the note calls isolation unproven until a listener checks it.
