[Commands](Commands) > [gen](Commands-gen) > The SFT pack and the YuE2 melody cover

# The SFT pack and the YuE2 melody cover

New in 0.1.13. `acestep-xl-sft-pack` runs through the optional ComfyUI-AceStep_SFT custom nodes, which `gen` and `doctor` check for. It does text to music only, so a cover on it is refused, and since 0.1.18 the refusal says so and names the recipes that can. `--task cover` on `yue2-3b-int8` sings new style and lyrics over a melody that SheetSage2 transcribes from the source (`melody_encoder` in the recipe):

```sh
python mw.py gen --recipe acestep-xl-sft-pack --caption "calm ambient pads" --duration 30 --seeds 45 --name pack --out music/pack --dry-run
python mw.py gen --recipe acestep-xl-sft-pack --task cover --src take.wav --caption "x" --dry-run
python mw.py gen --recipe yue2-3b-int8 --task cover --src take.wav --caption "folk rock" --lyrics "[verse] walking home" --duration 30 --seeds 46 --name yuecover --out music/yuecover --dry-run
```

<details><summary>The dry runs</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 45,
   "graph": {
    "1": {
     "class_type": "AceStepSFTModelLoader",
     "inputs": {
      "diffusion_model": "acestep_v1.5_xl_sft_bf16.safetensors",
      "text_encoder_1": "qwen_0.6b_ace15.safetensors",
      "text_encoder_2": "qwen_1.7b_ace15.safetensors",
      "vae_name": "ace_1.5_vae.safetensors"
     }
    },
    "2": {
     "class_type": "AceStepSFTTextEncode",
     "inputs": {
```

251 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-13.txt).

</details>
