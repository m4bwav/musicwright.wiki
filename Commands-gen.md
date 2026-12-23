[Commands](Commands) > gen

# gen

Renders takes through ComfyUI (recipes `acestep-xl-sft`, `acestep-xl-sft-classic`, `acestep-xl-sft-pack`, `acestep-xl-base`, `minimax-music3`, `stable-audio3-medium`, `yue2-3b-int8`) or the ACE-Step REST server (recipes `acestep-rest` and `acestep-rest-lego`), downloads each take into `--out` as `<name>_s<seed>.<ext>`, measures it, and appends one `take` line per file to the ledger it finds at or above `--out`. Options:

| Option | Default | Meaning |
|---|---|---|
| `--recipe` | `acestep-xl-sft` | a name from `recipes.json` |
| `--caption`, `--caption-file` | | what it sounds like (one is required, except for `--task extract`) |
| `--lyrics`, `--lyrics-file` | `[Instrumental]` (ACE-Step), `[instrumental]` (MiniMax, REST) | lyrics or section tags |
| `--sections` | | section tags joined by `\|`, each becoming `[tag]` on its own paragraph |
| `--duration` | 120, or the `--src` length for source tasks | seconds |
| `--bpm`, `--key` | 90 and `C major` on the ACE-Step graph | tempo and key (`"A minor"`) |
| `--seeds` | from the clock | comma list; one take per seed |
| `--takes` | 3 | how many seeds when `--seeds` is not given |
| `--name`, `--out` | `take`, `takes` | file names and folder |
| `--host` | hosts from the environment, studio config or default | ComfyUI hosts or the REST host; `http://` may be left off |
| `--cfg`, `--steps`, `--sampler`, `--scheduler`, `--shift` | the recipe's | sampler overrides (`--cfg`, `--steps` and `--shift` also reach the REST server) |
| `--planner` | the recipe's | ACE-Step planner LM file (`clip_name2`) |
| `--set` | | a JSON object of recipe parameter overrides (merged into the payload on the REST route) |
| `--task` | `text2music` | `cover`, `repaint`, `lego`, `complete` or `extract` work from `--src`. On REST: all five. In ComfyUI: `cover` and `repaint` on the ACE-Step recipes, `extract` on `acestep-xl-base` |
| `--src` | | the source audio for `--task`, uploaded to the server |
| `--track` | | the part for `lego` and `extract` (`woodwinds`, `brass`, `strings`, `drums` and eight more), a comma list for `complete` |
| `--start`, `--end`, `--strength`, `--model` | | repaint or lego window, cover strength (0 to 1; in ComfyUI denoise is 1 - strength, and without it cover follows the semantic hints since 0.1.8), the server's DiT |
| `--hints` | | cover in ComfyUI: follow the source's semantic hints at denoise 1, the default since 0.1.8 when `--strength` is absent; refused with `--strength` or on REST |
| `--timeout` | 3600 | seconds to wait for the takes |
| `--no-wait` | | ComfyUI: queue, log each job as a `queued` ledger row and return |
| `--collect DIR` | | fetch, measure and log the finished `--no-wait` jobs in DIR's ledger |
| `--dry-run` | | print the graph or payload, submit nothing, create no folder |

Without `--seeds`, the first seed is the current Unix time modulo 90,000 plus 1,000, and each further take adds 111. The ComfyUI route uses the first host in the list that answers and lists the recipe's diffusion model; `--dry-run` takes the first host without asking it.

The examples here are dry runs or use a stand-in server: no job was submitted to a model for this wiki. The default recipe for a 150-second menu theme at 96 bpm in D major, seed 4021:

```sh
python mw.py gen --caption "warm melodic electronica, soft synth pads, plucked bass, flute lead, hopeful, instrumental" --duration 150 --bpm 96 --key "D major" --seeds 4021 --name menu --out music/menu/takes --dry-run
```

The output is the ComfyUI API graph `gen` would queue: a UNET loader for the XL SFT model, the dual text encoder (0.6B and the 1.7B planner), ACE-Step's text encode node with the caption, `[Instrumental]`, bpm, duration and key, an empty latent of 150 seconds, a KSampler at cfg 4.5, 50 steps, `er_sde` and `linear_quadratic`, the audio decoder and `SaveAudio` with the prefix `musicwright/menu_s4021`:

<details><summary>The dry-run output (about 150 lines)</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 4021,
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

130 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-1.txt).

</details>

Section tags and overrides: two seeds of a flute solo, with `--cfg 4` and the LM temperature raised through `--set`. The sections become the lyrics `"[Intro - breathy flute]\n\n[Verse - melody]\n\n[Outro - fading flute]"`, the KSampler gets `"cfg": 4.0`, the text encoder `"temperature": 1.0`, and `params` at the end shows the merged recipe:

```sh
python mw.py gen --caption "solo flute, unaccompanied, breathy, intimate room" --sections "Intro - breathy flute|Verse - melody|Outro - fading flute" --duration 66 --bpm 66 --key "A minor" --seeds 63389,63500 --name flute --out music/flute/takes --cfg 4 --set '{"temperature":1.0}' --dry-run
```

<details><summary>The dry-run output (two graphs)</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 63389,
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

256 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-2.txt).

</details>

The `acestep-xl-sft-classic` recipe (the ComfyUI template's settings) with no `--bpm` or `--key`: the graph still says `"bpm": 90` and `"keyscale": "C major"`, and since 0.1.1 the result says so in `filled_in` and `filled_note`. Its `params` are cfg 7, `euler`, `simple` and the 4B planner:

```sh
python mw.py gen --recipe acestep-xl-sft-classic --caption "orchestral fanfare, brass, timpani, triumphant" --duration 20 --seeds 7 --name fanfare --out music/fanfare/takes --dry-run
```

<details><summary>The dry-run output</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 7,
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
      "clip_name2": "qwen_4b_ace15.safetensors",
```

135 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-3.txt).

</details>

MiniMax Music 3 with its three-heading caption in a file (`caption.txt` holds a Global Metadata, a Vocal Details and an Arrangement line). Its graph has no tempo or key input; `max_duration` is the duration times 1.2 (216 for 180 s), capped at 340:

```sh
python mw.py gen --recipe minimax-music3 --caption-file caption.txt --duration 180 --seeds 11 --name song --out music/song/takes --dry-run
```

<details><summary>The dry-run output</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 11,
   "graph": {
    "3": {
     "class_type": "CLIPLoader",
     "inputs": {
      "clip_name": "minimax_music3_text_encoder_pruned_int8_convrot.safetensors",
      "type": "minimax",
      "device": "default"
     }
    },
    "6": {
     "class_type": "UNETLoader",
     "inputs": {
      "unet_name": "minimax_music3_dit_fp16.safetensors",
```

113 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-4.txt).

</details>

Given `--bpm` and `--key` anyway, the same graph comes back unchanged and the result ends with `"ignored": ["bpm", "key"]` and a note to put them in the caption:

```sh
python mw.py gen --recipe minimax-music3 --caption-file caption.txt --duration 180 --bpm 92 --key "G major" --seeds 11 --name song --out music/song/takes --dry-run
```

<details><summary>The dry-run output</summary>

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8188",
 "jobs": [
  {
   "seed": 11,
   "graph": {
    "3": {
     "class_type": "CLIPLoader",
     "inputs": {
      "clip_name": "minimax_music3_text_encoder_pruned_int8_convrot.safetensors",
      "type": "minimax",
      "device": "default"
     }
    },
    "6": {
     "class_type": "UNETLoader",
     "inputs": {
      "unet_name": "minimax_music3_dit_fp16.safetensors",
```

118 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-5.txt).

</details>

On the REST server a seed can fail while the others work. Since 0.2.1 the run then goes on: the finished takes are in the ledger and `failed` names the seeds that gave nothing. When the server stops answering, the run ends and keeps what it has.

The REST route prints one payload per seed, and since 0.1.1 the task. It takes `--bpm` and `--key` (as `bpm` and `key_scale`):

```sh
python mw.py gen --recipe acestep-rest --caption "lofi hip hop, dusty drums, mellow piano, instrumental" --duration 60 --bpm 80 --seeds 1,2 --name draft --out music/drafts --dry-run
```

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8001",
 "task": "text2music",
 "jobs": [
  {
   "seed": 1,
   "payload": {
    "audio_duration": 60.0,
    "audio_format": "wav",
    "batch_size": 1,
    "thinking": true,
    "prompt": "lofi hip hop, dusty drums, mellow piano, instrumental",
    "lyrics": "[instrumental]",
    "use_random_seed": false,
    "seed": 1,
    "bpm": 80
   }
  },
```

20 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-6.txt).

A host given without `http://` gets it added (in 0.1.0 it read as unreachable):

```sh
python mw.py gen --recipe acestep-rest --caption "ambient pads" --duration 30 --seeds 5 --host 127.0.0.1:8001 --dry-run
```

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8001",
 "task": "text2music",
 "jobs": [
  {
   "seed": 5,
   "payload": {
    "audio_duration": 30.0,
    "audio_format": "wav",
    "batch_size": 1,
    "thinking": true,
    "prompt": "ambient pads",
    "lyrics": "[instrumental]",
    "use_random_seed": false,
    "seed": 5
   }
  }
 ],
 "warnings": [
  "this seed will not re-render this take: the server's planner samples without the seed (batch size 1, ACE-Step PR #1283 open), and with thinking or caption rewrite on its output differs every run. To lock seeds on this route, fish with --set '{\"thinking\": false, \"use_cot_caption\": false}' and give --bpm and --key, or use a ComfyUI recipe, which seeds its planner"
 ]
}
[exit 0]
```

More on `gen`:

- [Adding a part to a kept take](Commands-gen-adding-a-part-to-a-kept-take)
- [Cover, repaint and extract inside ComfyUI](Commands-gen-cover-repaint-and-extract-inside-comfyui)
- [Stable Audio 3 and YuE2](Commands-gen-stable-audio-3-and-yue2)
- [The SFT pack and the YuE2 melody cover](Commands-gen-the-sft-pack-and-the-yue2-melody-cover)
- [Queue now, collect later](Commands-gen-queue-now-collect-later)
