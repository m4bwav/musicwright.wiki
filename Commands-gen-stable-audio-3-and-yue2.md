[Commands](Commands) > [gen](Commands-gen) > Stable Audio 3 and YuE2

# Stable Audio 3 and YuE2

New in 0.1.8. `stable-audio3-medium` takes its tempo and key from the caption. `yue2-3b-int8` needs `--lyrics`, `--lyrics-file` or `--sections`, treats the caption as the style, and saves its ABC plan beside the take. The last two lines show the cover default (no `--strength`) and an extract:

```sh
python mw.py gen --recipe stable-audio3-medium --caption "calm ambient pads" --duration 20 --seeds 41 --name sa3 --out music/sa3 --dry-run
python mw.py gen --recipe yue2-3b-int8 --caption "folk rock" --lyrics "[verse] walking home" --duration 30 --seeds 42 --name yue --out music/yue --dry-run
python mw.py gen --recipe yue2-3b-int8 --caption "folk rock" --dry-run
python mw.py gen --task cover --src take.wav --caption "warm felt piano, same tune" --duration 45 --seeds 43 --name defcover --out music/cover/takes --dry-run
python mw.py gen --recipe acestep-xl-base --task extract --src take.wav --track vocals --seeds 44 --name vox --out music/parts --dry-run
```

<details><summary>The dry runs</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 41,
   "graph": {
    "1": {
     "class_type": "CheckpointLoaderSimple",
     "inputs": {
      "ckpt_name": "stable_audio_3_medium.safetensors"
     }
    },
    "2": {
     "class_type": "CLIPLoader",
     "inputs": {
      "clip_name": "t5gemma_b_b_ul2.safetensors",
      "type": "stable_audio",
      "device": "default"
```

669 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-12.txt).

</details>
