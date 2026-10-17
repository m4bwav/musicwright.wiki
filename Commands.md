`mw.py` 0.1.0 has 15 commands. Every one prints exactly one JSON object on standard output, indented by one space. A failure prints `{"ok": false, "command": ..., "error": ...}` and exits 1; an argument error is printed by Python's argparse instead, as usage text on standard error with exit code 2 ([Errors](Errors-and-Edge-Cases#exit-codes)). Paths in `out`, `dir` and `sheet` fields are absolute; paths in `file` fields are as you typed them.

In the outputs below, `[exit N]` is the exit code, added by the program that ran the examples; `<work>` is the scratch folder they ran in. Most examples use the stand-in files described on [Workflows](Workflows#a-stand-in-take). The commands that write a file (`master`, `edit`, `join`, `loop`, `duck`) need the output's folder to exist; `new` makes `out/`, `takes/` and `sheets/` for you.

## Usage

```sh
python mw.py --help
```

<details><summary>The help text</summary>

```text
usage: mw.py [-h] [--version]
             {doctor,new,gen,measure,sheet,master,edit,join,loop,seam,duck,analyze,verdict,ledger,note} ...

musicwright CLI: generate, measure, look at, finish and log music.

Standard-library Python 3.9+. Needs ffmpeg and ffprobe on PATH (or MUSICWRIGHT_FFMPEG
pointing at ffmpeg) for audio work; ComfyUI or the ACE-Step REST server only for `gen`.
Every command prints exactly one JSON object on stdout and fails soft with
{"ok": false, "error": ...}. Run `mw.py <command> -h` for options.

Commands
  doctor   what is installed and reachable (ffmpeg, ComfyUI hosts, music models, ACE-Step REST)
  new      scaffold a music project folder (brief.md, music.json, takes/, out/, sheets/)
  gen      render takes through ComfyUI (ACE-Step 1.5 XL, MiniMax Music 3) or the ACE-Step REST API
  measure  loudness (LUFS, LRA, true peak), duration, head and tail silence, clipping signs
  sheet    one PNG of spectrogram + waveform rows for several takes (the agent's way to look)
  master   two-pass loudness normalisation to a named preset
  edit     trim, fade and convert one file
  join     crossfade movements into one cue
  loop     make a seamless loop (tail crossfaded into head), optionally bar-aligned, and check the seam
  seam     score how audible a file's loop seam is
  duck     duck music under dialogue or a video's own sound, optionally remux the video
  analyze  tempo and key estimate (needs librosa; prints the uv one-liner when missing)
  verdict  record a listener's keep/reject/maybe with notes, copied to the studio
  ledger   list a project's takes with recipes and verdicts
  note     append a taste note, lesson or recipe to the studio

positional arguments:
  {doctor,new,gen,measure,sheet,master,edit,join,loop,seam,duck,analyze,verdict,ledger,note}
    doctor              what is installed and reachable
    new                 scaffold a music project folder
    gen                 render takes
    measure             loudness, peaks, silences
    sheet               spectrogram + waveform contact sheet
    master              two-pass loudness normalisation to a preset
    edit                trim, fade, convert
    join                crossfade movements into one cue
    loop                make a seamless loop
    seam                score a loop seam
    duck                duck music under dialogue or a video's sound
    analyze             tempo and key (librosa)
    verdict             record a listener's verdict on a take
    ledger              list takes, recipes and verdicts
    note                append to the studio notes

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
[exit 0]
```

</details>

Each command takes `-h` for its own options.

## doctor

What is installed and reachable: ffmpeg and the five filters `mw.py` uses (`ebur128`, `loudnorm`, `showspectrumpic`, `sidechaincompress`, `acrossfade`), librosa, the studio folder, each ComfyUI host (version, GPU, VRAM, music models, queue), the ACE-Step REST server, and the recipes that can run. Option: `--host` (ComfyUI hosts, comma list). Output with nothing running and with a local ComfyUI: [Getting started](Getting-Started#first-commands).

## new

Scaffolds a project folder: `brief.md`, `music.json`, `ledger.jsonl` (empty), `takes/`, `out/`, `sheets/`. Options: `--name` (required), `--use` (required: `game-loop`, `game-cue`, `film-cue`, `listening` or `song`), `--duration` (seconds, default 120), `--preset` (default by use: `game-music` for game uses, `web-video` for `film-cue`, `streaming` for `listening` and `song`).

```sh
python mw.py new music/menu --name "Main menu" --use game-loop --duration 150
```

```text
{
 "ok": true,
 "dir": "<work>/music/menu",
 "manifest": {
  "musicwright": "0.1.0",
  "name": "Main menu",
  "use": "game-loop",
  "duration_s": 150.0,
  "loudness_preset": "game-music",
  "created": "<now>",
  "ai_generated": true,
  "deliverables": [],
  "disclosure": null
 },
 "next": "fill brief.md, then mw.py gen ... --out music/menu/takes"
}
[exit 0]
```

The folder it made, and the brief it wrote:

```sh
ls music/menu
cat music/menu/brief.md
```

```text
brief.md
ledger.jsonl
music.json
out/
sheets/
takes/
[exit 0]
# Main menu

- Use: game-loop (game-loop, game-cue, film-cue, listening, song)
- Length: 150.0 s
- Destination loudness preset: game-music
- Mood and story arc:
- Instruments (and ones to keep out):
- Tempo feel and key (or leave to the model):
- References described in words (never upload or name a living artist):
- Must hit (times in seconds, for film cues):

## Decisions
[exit 0]
```

`new` refuses a folder that already has `music.json`; it never overwrites. The fields of `music.json` are on [The project contract and studio](The-Project-Contract-and-Studio#musicjson).

## gen

Renders takes through ComfyUI (recipes `acestep-xl-sft`, `acestep-xl-sft-classic`, `minimax-music3`) or the ACE-Step REST server (recipe `acestep-rest`), downloads each take into `--out` as `<name>_s<seed>.<ext>`, measures it, and appends one `take` line per file to the ledger it finds at or above `--out`. Options:

| Option | Default | Meaning |
|---|---|---|
| `--recipe` | `acestep-xl-sft` | a name from `recipes.json` |
| `--caption`, `--caption-file` | | what it sounds like (one is required) |
| `--lyrics`, `--lyrics-file` | `[Instrumental]` (ACE-Step), `[instrumental]` (MiniMax, REST) | lyrics or section tags |
| `--sections` | | section tags joined by `\|`, each becoming `[tag]` on its own paragraph |
| `--duration` | 120 | seconds |
| `--bpm`, `--key` | 90 and `C major` on the ACE-Step graph | tempo and key (`"A minor"`) |
| `--seeds` | from the clock | comma list; one take per seed |
| `--takes` | 3 | how many seeds when `--seeds` is not given |
| `--name`, `--out` | `take`, `takes` | file names and folder |
| `--host` | hosts from the environment, studio config or default | ComfyUI hosts or the REST host |
| `--cfg`, `--steps`, `--sampler`, `--scheduler`, `--shift` | the recipe's | sampler overrides (ComfyUI recipes) |
| `--planner` | the recipe's | ACE-Step planner LM file (`clip_name2`) |
| `--set` | | a JSON object of recipe parameter overrides |
| `--timeout` | 3600 | seconds to wait for the takes |
| `--no-wait` | | queue and return; nothing is downloaded, measured or logged |
| `--dry-run` | | print the graph or payload, submit nothing |

Without `--seeds`, the first seed is the current Unix time modulo 90,000 plus 1,000, and each further take adds 111. The ComfyUI route uses the first host in the list that answers and lists the recipe's diffusion model; `--dry-run` takes the first host without asking it.

The examples here are dry runs only: no job was submitted for this wiki. The default recipe for a 150-second menu theme at 96 bpm in D major, seed 4021:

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
      "type": "ace",
      "device": "default"
     }
    },
    "3": {
     "class_type": "VAELoader",
     "inputs": {
      "vae_name": "ace_1.5_vae.safetensors"
     }
    },
    "4": {
     "class_type": "ModelSamplingAuraFlow",
     "inputs": {
      "shift": 3.0,
      "model": [
       "1",
       0
      ]
     }
    },
    "5": {
     "class_type": "TextEncodeAceStepAudio1.5",
     "inputs": {
      "clip": [
       "2",
       0
      ],
      "tags": "warm melodic electronica, soft synth pads, plucked bass, flute lead, hopeful, instrumental",
      "lyrics": "[Instrumental]",
      "seed": 4021,
      "bpm": 96,
      "duration": 150.0,
      "timesignature": "4",
      "language": "en",
      "keyscale": "D major",
      "generate_audio_codes": true,
      "cfg_scale": 2.0,
      "temperature": 0.85,
      "top_p": 0.9,
      "top_k": 0,
      "min_p": 0.0
     }
    },
    "6": {
     "class_type": "ConditioningZeroOut",
     "inputs": {
      "conditioning": [
       "5",
       0
      ]
     }
    },
    "7": {
     "class_type": "EmptyAceStep1.5LatentAudio",
     "inputs": {
      "seconds": 150.0,
      "batch_size": 1
     }
    },
    "8": {
     "class_type": "KSampler",
     "inputs": {
      "model": [
       "4",
       0
      ],
      "positive": [
       "5",
       0
      ],
      "negative": [
       "6",
       0
      ],
      "latent_image": [
       "7",
       0
      ],
      "seed": 4021,
      "steps": 50,
      "cfg": 4.5,
      "sampler_name": "er_sde",
      "scheduler": "linear_quadratic",
      "denoise": 1.0
     }
    },
    "9": {
     "class_type": "VAEDecodeAudio",
     "inputs": {
      "samples": [
       "8",
       0
      ],
      "vae": [
       "3",
       0
      ]
     }
    },
    "10": {
     "class_type": "SaveAudio",
     "inputs": {
      "audio": [
       "9",
       0
      ],
      "filename_prefix": "musicwright/menu_s4021"
     }
    }
   }
  }
 ],
 "params": {
  "unet": "acestep_v1.5_xl_sft_bf16.safetensors",
  "clip1": "qwen_0.6b_ace15.safetensors",
  "clip2": "qwen_1.7b_ace15.safetensors",
  "vae": "ace_1.5_vae.safetensors",
  "shift": 3.0,
  "steps": 50,
  "cfg": 4.5,
  "sampler": "er_sde",
  "scheduler": "linear_quadratic",
  "lm_cfg": 2.0,
  "temperature": 0.85,
  "top_p": 0.9,
  "timesignature": "4",
  "language": "en"
 }
}
[exit 0]
```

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
      "type": "ace",
      "device": "default"
     }
    },
    "3": {
     "class_type": "VAELoader",
     "inputs": {
      "vae_name": "ace_1.5_vae.safetensors"
     }
    },
    "4": {
     "class_type": "ModelSamplingAuraFlow",
     "inputs": {
      "shift": 3.0,
      "model": [
       "1",
       0
      ]
     }
    },
    "5": {
     "class_type": "TextEncodeAceStepAudio1.5",
     "inputs": {
      "clip": [
       "2",
       0
      ],
      "tags": "solo flute, unaccompanied, breathy, intimate room",
      "lyrics": "[Intro - breathy flute]\n\n[Verse - melody]\n\n[Outro - fading flute]",
      "seed": 63389,
      "bpm": 66,
      "duration": 66.0,
      "timesignature": "4",
      "language": "en",
      "keyscale": "A minor",
      "generate_audio_codes": true,
      "cfg_scale": 2.0,
      "temperature": 1.0,
      "top_p": 0.9,
      "top_k": 0,
      "min_p": 0.0
     }
    },
    "6": {
     "class_type": "ConditioningZeroOut",
     "inputs": {
      "conditioning": [
       "5",
       0
      ]
     }
    },
    "7": {
     "class_type": "EmptyAceStep1.5LatentAudio",
     "inputs": {
      "seconds": 66.0,
      "batch_size": 1
     }
    },
    "8": {
     "class_type": "KSampler",
     "inputs": {
      "model": [
       "4",
       0
      ],
      "positive": [
       "5",
       0
      ],
      "negative": [
       "6",
       0
      ],
      "latent_image": [
       "7",
       0
      ],
      "seed": 63389,
      "steps": 50,
      "cfg": 4.0,
      "sampler_name": "er_sde",
      "scheduler": "linear_quadratic",
      "denoise": 1.0
     }
    },
    "9": {
     "class_type": "VAEDecodeAudio",
     "inputs": {
      "samples": [
       "8",
       0
      ],
      "vae": [
       "3",
       0
      ]
     }
    },
    "10": {
     "class_type": "SaveAudio",
     "inputs": {
      "audio": [
       "9",
       0
      ],
      "filename_prefix": "musicwright/flute_s63389"
     }
    }
   }
  },
  {
   "seed": 63500,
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
      "type": "ace",
      "device": "default"
     }
    },
    "3": {
     "class_type": "VAELoader",
     "inputs": {
      "vae_name": "ace_1.5_vae.safetensors"
     }
    },
    "4": {
     "class_type": "ModelSamplingAuraFlow",
     "inputs": {
      "shift": 3.0,
      "model": [
       "1",
       0
      ]
     }
    },
    "5": {
     "class_type": "TextEncodeAceStepAudio1.5",
     "inputs": {
      "clip": [
       "2",
       0
      ],
      "tags": "solo flute, unaccompanied, breathy, intimate room",
      "lyrics": "[Intro - breathy flute]\n\n[Verse - melody]\n\n[Outro - fading flute]",
      "seed": 63500,
      "bpm": 66,
      "duration": 66.0,
      "timesignature": "4",
      "language": "en",
      "keyscale": "A minor",
      "generate_audio_codes": true,
      "cfg_scale": 2.0,
      "temperature": 1.0,
      "top_p": 0.9,
      "top_k": 0,
      "min_p": 0.0
     }
    },
    "6": {
     "class_type": "ConditioningZeroOut",
     "inputs": {
      "conditioning": [
       "5",
       0
      ]
     }
    },
    "7": {
     "class_type": "EmptyAceStep1.5LatentAudio",
     "inputs": {
      "seconds": 66.0,
      "batch_size": 1
     }
    },
    "8": {
     "class_type": "KSampler",
     "inputs": {
      "model": [
       "4",
       0
      ],
      "positive": [
       "5",
       0
      ],
      "negative": [
       "6",
       0
      ],
      "latent_image": [
       "7",
       0
      ],
      "seed": 63500,
      "steps": 50,
      "cfg": 4.0,
      "sampler_name": "er_sde",
      "scheduler": "linear_quadratic",
      "denoise": 1.0
     }
    },
    "9": {
     "class_type": "VAEDecodeAudio",
     "inputs": {
      "samples": [
       "8",
       0
      ],
      "vae": [
       "3",
       0
      ]
     }
    },
    "10": {
     "class_type": "SaveAudio",
     "inputs": {
      "audio": [
       "9",
       0
      ],
      "filename_prefix": "musicwright/flute_s63500"
     }
    }
   }
  }
 ],
 "params": {
  "unet": "acestep_v1.5_xl_sft_bf16.safetensors",
  "clip1": "qwen_0.6b_ace15.safetensors",
  "clip2": "qwen_1.7b_ace15.safetensors",
  "vae": "ace_1.5_vae.safetensors",
  "shift": 3.0,
  "steps": 50,
  "cfg": 4.0,
  "sampler": "er_sde",
  "scheduler": "linear_quadratic",
  "lm_cfg": 2.0,
  "temperature": 1.0,
  "top_p": 0.9,
  "timesignature": "4",
  "language": "en"
 }
}
[exit 0]
```

</details>

The `acestep-xl-sft-classic` recipe (the ComfyUI template's settings) with no `--bpm` or `--key`: the graph still says `"bpm": 90` and `"keyscale": "C major"`, and its `params` are cfg 7, `euler`, `simple` and the 4B planner:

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
      "type": "ace",
      "device": "default"
     }
    },
    "3": {
     "class_type": "VAELoader",
     "inputs": {
      "vae_name": "ace_1.5_vae.safetensors"
     }
    },
    "4": {
     "class_type": "ModelSamplingAuraFlow",
     "inputs": {
      "shift": 3.0,
      "model": [
       "1",
       0
      ]
     }
    },
    "5": {
     "class_type": "TextEncodeAceStepAudio1.5",
     "inputs": {
      "clip": [
       "2",
       0
      ],
      "tags": "orchestral fanfare, brass, timpani, triumphant",
      "lyrics": "[Instrumental]",
      "seed": 7,
      "bpm": 90,
      "duration": 20.0,
      "timesignature": "4",
      "language": "en",
      "keyscale": "C major",
      "generate_audio_codes": true,
      "cfg_scale": 2.0,
      "temperature": 0.85,
      "top_p": 0.9,
      "top_k": 0,
      "min_p": 0.0
     }
    },
    "6": {
     "class_type": "ConditioningZeroOut",
     "inputs": {
      "conditioning": [
       "5",
       0
      ]
     }
    },
    "7": {
     "class_type": "EmptyAceStep1.5LatentAudio",
     "inputs": {
      "seconds": 20.0,
      "batch_size": 1
     }
    },
    "8": {
     "class_type": "KSampler",
     "inputs": {
      "model": [
       "4",
       0
      ],
      "positive": [
       "5",
       0
      ],
      "negative": [
       "6",
       0
      ],
      "latent_image": [
       "7",
       0
      ],
      "seed": 7,
      "steps": 50,
      "cfg": 7.0,
      "sampler_name": "euler",
      "scheduler": "simple",
      "denoise": 1.0
     }
    },
    "9": {
     "class_type": "VAEDecodeAudio",
     "inputs": {
      "samples": [
       "8",
       0
      ],
      "vae": [
       "3",
       0
      ]
     }
    },
    "10": {
     "class_type": "SaveAudio",
     "inputs": {
      "audio": [
       "9",
       0
      ],
      "filename_prefix": "musicwright/fanfare_s7"
     }
    }
   }
  }
 ],
 "params": {
  "unet": "acestep_v1.5_xl_sft_bf16.safetensors",
  "clip1": "qwen_0.6b_ace15.safetensors",
  "clip2": "qwen_4b_ace15.safetensors",
  "vae": "ace_1.5_vae.safetensors",
  "shift": 3.0,
  "steps": 50,
  "cfg": 7.0,
  "sampler": "euler",
  "scheduler": "simple",
  "lm_cfg": 2.0,
  "temperature": 0.85,
  "top_p": 0.9,
  "timesignature": "4",
  "language": "en"
 }
}
[exit 0]
```

</details>

MiniMax Music 3 with its three-heading caption in a file (`caption.txt` holds a Global Metadata, a Vocal Details and an Arrangement line). Its graph has no tempo or key input, so `--bpm` and `--key` are not used on this recipe; `max_duration` is the duration times 1.2 (216 for 180 s), capped at 340:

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
      "weight_dtype": "default"
     }
    },
    "7": {
     "class_type": "VAELoader",
     "inputs": {
      "vae_name": "minimax_music3_dav.safetensors"
     }
    },
    "13": {
     "class_type": "MiniMaxMusic3TextEncode",
     "inputs": {
      "clip": [
       "3",
       0
      ],
      "caption": "Global Metadata: indie folk, 2010s, warm and acoustic, 92 bpm\nVocal Details: none, instrumental\nArrangement: 0:00 fingerpicked guitar, 1:00 strings join, 2:30 guitar alone",
      "lyrics": "[instrumental]",
      "seed": 11,
      "max_duration": 216.0,
      "cfg_scale": 2.0,
      "top_k": 50
     }
    },
    "15": {
     "class_type": "EmptyMiniMaxMusic3LatentAudio",
     "inputs": {
      "seconds": [
       "13",
       1
      ],
      "batch_size": 1
     }
    },
    "10": {
     "class_type": "ConditioningZeroOut",
     "inputs": {
      "conditioning": [
       "13",
       0
      ]
     }
    },
    "9": {
     "class_type": "KSampler",
     "inputs": {
      "model": [
       "6",
       0
      ],
      "seed": 11,
      "steps": 30,
      "cfg": 1.7,
      "sampler_name": "euler",
      "scheduler": "simple",
      "positive": [
       "13",
       0
      ],
      "negative": [
       "10",
       0
      ],
      "latent_image": [
       "15",
       0
      ],
      "denoise": 1.0
     }
    },
    "42": {
     "class_type": "VAEDecodeAudioTiled",
     "inputs": {
      "samples": [
       "9",
       0
      ],
      "vae": [
       "7",
       0
      ],
      "tile_size": 1536,
      "overlap": 64
     }
    },
    "35": {
     "class_type": "SaveAudio",
     "inputs": {
      "audio": [
       "42",
       0
      ],
      "filename_prefix": "musicwright/song_s11"
     }
    }
   }
  }
 ],
 "params": {
  "text_encoder": "minimax_music3_text_encoder_pruned_int8_convrot.safetensors",
  "unet": "minimax_music3_dit_fp16.safetensors",
  "vae": "minimax_music3_dav.safetensors",
  "steps": 30,
  "cfg": 1.7,
  "sampler": "euler",
  "scheduler": "simple",
  "lm_cfg": 2.0,
  "top_k": 50,
  "duration_pad": 1.2,
  "max_seconds": 340.0
 }
}
[exit 0]
```

</details>

The REST route prints one payload per seed. It takes `--bpm` and `--key` (as `bpm` and `key_scale`), and none of the sampler overrides or `--set`:

```sh
python mw.py gen --recipe acestep-rest --caption "lofi hip hop, dusty drums, mellow piano, instrumental" --duration 60 --bpm 80 --seeds 1,2 --name draft --out music/drafts --dry-run
```

```text
{
 "ok": true,
 "dry_run": true,
 "host": "http://127.0.0.1:8001",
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
  {
   "seed": 2,
   "payload": {
    "audio_duration": 60.0,
    "audio_format": "wav",
    "batch_size": 1,
    "thinking": true,
    "prompt": "lofi hip hop, dusty drums, mellow piano, instrumental",
    "lyrics": "[instrumental]",
    "use_random_seed": false,
    "seed": 2,
    "bpm": 80
   }
  }
 ]
}
[exit 0]
```

A real run returns the host, the queue before submitting, the jobs, the merged parameters, `elapsed_s`, each take's file and measure numbers (duration, loudness, true peak, tail silence, warnings) and the ledger path. That output is not shown here because no take was rendered for this wiki. `gen`'s errors are on [Errors and edge cases](Errors-and-Edge-Cases#gen).

## measure

Duration, sample rate, channels, codec, integrated loudness (`lufs_i`), loudness range (`lra`), true peak, head and tail silence, interior gaps (up to 20), sample peak, flat factor and warnings, for each file. Options: `--silence-db` (default -50) and `--silence-min` (seconds, default 0.3) set what counts as silence.

```sh
python mw.py measure tone.wav take.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "tone.wav",
   "duration_s": 12.0,
   "sample_rate": 22050,
   "channels": 1,
   "codec": "pcm_s16le",
   "lufs_i": -13.5,
   "lra": 0.0,
   "true_peak_dbtp": -5.2,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": -5.194385,
   "flat_factor": 0.0,
   "warnings": []
  },
  {
   "file": "take.wav",
   "duration_s": 45.0,
   "sample_rate": 44100,
   "channels": 2,
   "codec": "pcm_s16le",
   "lufs_i": -16.0,
   "lra": 1.9,
   "true_peak_dbtp": -4.3,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": -4.343293,
   "flat_factor": 0.0,
   "warnings": []
  }
 ]
}
[exit 0]
```

The warnings, from the code: more than 3 s of silence at the end, more than 1 s at the start, a true peak above -1 dBTP, "clipping likely" when the sample peak is above -0.1 dBFS with a flat factor over 20, and "no measurable loudness" for a silent file. A take that went quiet for its last 6 seconds and a tone 12 dB too hot: see [Home](Home). Measuring a file that is not there:

```sh
python mw.py measure nothing.wav
```

```text
{
 "ok": false,
 "command": "measure",
 "error": "no such file: nothing.wav"
}
[exit 1]
```

## sheet

One PNG with, per file, a spectrogram row (log frequency, 0 to `--max-hz`, time left to right) and a waveform row, stacked top to bottom in the order given. Options: `--out` (required; its folder is created), `--width` (1200), `--spec-height` (240), `--wave-height` (70), `--max-hz` (8000), `--measure` (also measure each file).

```sh
python mw.py sheet take.wav take_s1.flac quiet_end.wav --out sheets/demo.png --measure
```

```text
{
 "ok": true,
 "sheet": "<work>/sheets/demo.png",
 "rows": [
  "take.wav",
  "take_s1.flac",
  "quiet_end.wav"
 ],
 "layout": "per take, top to bottom: spectrogram 1200x240 (log frequency, 0-8000 Hz, time left to right) then waveform 1200x70",
 "read_it": "open the PNG and look: one bright line with harmonics = one melodic voice; broad vertical stripes = drums; a wide low band = pad, drone or bass; dark columns = silence; a dark block at the end = the render went quiet",
 "measure": [
  {
   "file": "take.wav",
   "duration_s": 45.0,
   "sample_rate": 44100,
   "channels": 2,
   "codec": "pcm_s16le",
   "lufs_i": -16.0,
   "lra": 1.9,
   "true_peak_dbtp": -4.3,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": -4.343293,
   "flat_factor": 0.0,
   "warnings": []
  },
  {
   "file": "take_s1.flac",
   "duration_s": 8.0,
   "sample_rate": 22050,
   "channels": 1,
   "codec": "flac",
   "lufs_i": -17.9,
   "lra": 1.9,
   "true_peak_dbtp": -10.5,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": -10.457928,
   "flat_factor": 0.0,
   "warnings": []
  },
  {
   "file": "quiet_end.wav",
   "duration_s": 26.0,
   "sample_rate": 48000,
   "channels": 1,
   "codec": "pcm_s16le",
   "lufs_i": -21.8,
   "lra": 1.8,
   "true_peak_dbtp": -18.1,
   "head_silence_s": 0.0,
   "tail_silence_s": 6.0,
   "gaps": [],
   "sample_peak_db": -18.063921,
   "flat_factor": 0.0,
   "warnings": [
    "6.0 s of silence at the end (render went quiet early: trim or re-roll)"
   ]
  }
 ]
}
[exit 0]
```

The PNG is on [the hub page](Musicwright-Hub#reading-a-sheet). Each row spans its own file's length.

## master

Two-pass loudness normalisation with ffmpeg's `loudnorm` to a preset from `loudness.json`, resampled to 48 kHz, with before and after numbers. Options: `--preset` (default `streaming`), `--lufs` and `--tp` (override the preset's targets), `--lra` (default 11), `--rate` (default 48000), `--out` (default `<input name>_<preset>.wav` beside the input). WAV output is 24-bit.

```sh
mkdir out
python mw.py master take.wav --preset streaming --out out/take_streaming.wav
```

```text
[exit 0]
{
 "ok": true,
 "out": "<work>/out/take_streaming.wav",
 "preset": "streaming",
 "target": {
  "lufs": -14,
  "true_peak": -1.0
 },
 "preset_note": "Spotify normalises to -14 LUFS; keep TP below -1 dBTP (-2 if the master is louder than -14). YouTube turns loud tracks down to about -14.",
 "normalization": "linear",
 "before": {
  "lufs_i": -16.0,
  "true_peak_dbtp": -4.3,
  "lra": 1.9
 },
 "after": {
  "lufs_i": -13.9,
  "true_peak_dbtp": -2.2,
  "lra": 1.9,
  "duration_s": 45.0,
  "sample_rate": 48000
 },
 "warnings": []
}
[exit 0]
```

`"normalization": "linear"` means one gain for the whole file, so the dynamics are unchanged. The same take to `game-music`:

```sh
python mw.py master take.wav --preset game-music --out out/take_game.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_game.wav",
 "preset": "game-music",
 "target": {
  "lufs": -18,
  "true_peak": -1.0
 },
 "preset_note": "music assets for a game, mastered consistently below the full mix; balance in the engine mixer.",
 "normalization": "linear",
 "before": {
  "lufs_i": -16.0,
  "true_peak_dbtp": -4.3,
  "lra": 1.9
 },
 "after": {
  "lufs_i": -17.9,
  "true_peak_dbtp": -6.2,
  "lra": 1.9,
  "duration_s": 45.0,
  "sample_rate": 48000
 },
 "warnings": []
}
[exit 0]
```

`--lufs` and `--tp` override the targets. The result still names the preset it started from (`streaming`, the default) and that preset's note:

```sh
python mw.py master take.wav --lufs -20 --tp -2 --out out/take_minus20.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_minus20.wav",
 "preset": "streaming",
 "target": {
  "lufs": -20.0,
  "true_peak": -2.0
 },
 "preset_note": "Spotify normalises to -14 LUFS; keep TP below -1 dBTP (-2 if the master is louder than -14). YouTube turns loud tracks down to about -14.",
 "normalization": "linear",
 "before": {
  "lufs_i": -16.0,
  "true_peak_dbtp": -4.3,
  "lra": 1.9
 },
 "after": {
  "lufs_i": -19.9,
  "true_peak_dbtp": -8.2,
  "lra": 1.9,
  "duration_s": 45.0,
  "sample_rate": 48000
 },
 "warnings": []
}
[exit 0]
```

Without `--out`, the file is written beside the input. This one is a steady test tone, which loudnorm will not treat linearly; why is on [Errors and edge cases](Errors-and-Edge-Cases#master-says-dynamic):

```sh
python mw.py master tone.wav --preset broadcast
```

```text
{
 "ok": true,
 "out": "<work>/tone_broadcast.wav",
 "preset": "broadcast",
 "target": {
  "lufs": -23,
  "true_peak": -1.0
 },
 "preset_note": "EBU R128 v5.0 (Nov 2023): -23 LUFS +-0.5 LU.",
 "normalization": "dynamic",
 "before": {
  "lufs_i": -13.5,
  "true_peak_dbtp": -5.2,
  "lra": 0.0
 },
 "after": {
  "lufs_i": -23.0,
  "true_peak_dbtp": -14.6,
  "lra": 0.0,
  "duration_s": 12.0,
  "sample_rate": 48000
 },
 "warnings": [
  "loudnorm fell back to dynamic mode (the target needs more gain than the peaks allow); dynamics were changed. Lower the target or accept it."
 ]
}
[exit 0]
```

An unknown preset lists the eight names:

```sh
python mw.py master take.wav --preset spotify
```

```text
{
 "ok": false,
 "command": "master",
 "error": "unknown preset spotify; choose from apple, broadcast, broadcast-us, game-console-mix, game-mobile-mix, game-music, streaming, web-video"
}
[exit 1]
```

## edit

Trim, fade and convert one file. The fades use a quarter-sine curve; the codec comes from the extension (`.wav` 24-bit PCM, `.flac`, `.ogg` Vorbis (libvorbis at quality 6, or ffmpeg's built-in encoder when the build has no libvorbis), `.mp3` LAME V0, `.opus` 160 kb/s, `.m4a` AAC 256 kb/s). Options: `--out` (required), `--start`, `--end`, `--fade-in`, `--fade-out` (seconds), `--rate`.

```sh
python mw.py edit quiet_end.wav --end 20 --fade-out 3 --out out/trimmed.wav
python mw.py edit take.wav --start 5 --end 35 --fade-in 0.5 --fade-out 2 --rate 48000 --out out/take_30s.ogg
```

```text
{
 "ok": true,
 "out": "<work>/out/trimmed.wav",
 "length_s": 20.0,
 "duration_s": 20.0,
 "sample_rate": 48000,
 "channels": 1,
 "codec": "pcm_s24le"
}
[exit 0]
{
 "ok": true,
 "out": "<work>/out/take_30s.ogg",
 "length_s": 30.0,
 "duration_s": 30.0,
 "sample_rate": 48000,
 "channels": 2,
 "codec": "vorbis"
}
[exit 0]
```

```sh
python mw.py edit take.wav --start 30 --end 10 --out out/bad.wav
```

```text
{
 "ok": false,
 "command": "edit",
 "error": "end must be after start"
}
[exit 1]
```

## join

Joins two or more files with equal-power (quarter-sine) crossfades, resampled to 48 kHz. With `--lengths`, each part holds that many seconds, then crossfades into the next for `--xfade` seconds; the crossfades start on the hit points listed in `crossfade_centres_s` (despite the name, the times are where each crossfade starts, as `note` says). Options: `--out` (required), `--xfade` (default 2), `--lengths` (one value per file), `--fade-out`.

Three movements of 27, 13 and 15 seconds, held for 24, 10 and 12:

```sh
python mw.py join m1.wav m2.wav m3.wav --lengths 24,10,12 --xfade 2 --fade-out 1.5 --out out/score.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/score.wav",
 "duration_s": 46.0,
 "crossfade_centres_s": [
  24.0,
  34.0
 ],
 "note": "each crossfade starts at the hit point and lasts --xfade seconds"
}
[exit 0]
```

Without `--lengths`, whole files are chained; two 8-second fixtures with a 3-second crossfade make 13 seconds:

```sh
python mw.py join a.wav b.wav --xfade 3 --out out/ab.flac
```

```text
{
 "ok": true,
 "out": "<work>/out/ab.flac",
 "duration_s": 13.0,
 "crossfade_centres_s": [],
 "note": "each crossfade starts at the hit point and lasts --xfade seconds"
}
[exit 0]
```

```sh
python mw.py join a.wav --out out/x.wav
python mw.py join a.wav b.wav --lengths 5 --out out/x.wav
```

```text
{
 "ok": false,
 "command": "join",
 "error": "join needs two or more files"
}
[exit 1]
{
 "ok": false,
 "command": "join",
 "error": "--lengths needs one value per file"
}
[exit 1]
```

## loop

Makes a seamless loop: the audio after the loop's end is crossfaded into its head, so a reverb tail carries over instead of cutting off, and the result is checked with `seam`. With `--bars N --bpm B` the loop is exactly N bars (`N x --beats-per-bar x 60 / B` seconds). Options: `--out` (required), `--start`, `--end`, `--bars`, `--bpm`, `--beats-per-bar` (default 4), `--xfade` (default 1.5), `--rate` (default 48000), `--ogg` (also write an OGG with `LOOPSTART` and `LOOPLENGTH` tags, in samples). A `.wav` loop is 16-bit.

Twelve bars at 96 bpm (30 seconds) from 5 seconds into the 45-second stand-in take; the window read is 31.5 seconds, the loop plus the crossfade:

```sh
python mw.py loop take.wav --start 5 --bars 12 --bpm 96 --xfade 1.5 --out out/take_loop.wav --ogg
```

```text
{
 "ok": true,
 "out": "<work>/out/take_loop.wav",
 "loop_length_s": 30.0,
 "source_window_s": [
  5.0,
  36.5
 ],
 "xfade_s": 1.5,
 "seam": {
  "file": "out/take_loop.wav",
  "seam_jump": 262,
  "p99_step": 308,
  "ratio": 0.85,
  "level_jump_db": 4.51,
  "verdict": "check by ear"
 },
 "ogg": "<work>/out/take_loop.ogg",
 "ogg_note": "LOOPSTART/LOOPLENGTH (in samples) are read by RPG Maker and some players; Unity ignores them, so set Loop on the AudioSource and import the WAV or this OGG",
 "bars": 12,
 "bpm": 96.0
}
[exit 0]
```

The seam ratio (0.85) is well under 1, but the level jump (4.51 dB) makes it "check by ear": the loop starts on the take's kick. The same loop from 5.3 seconds:

```sh
python mw.py loop take.wav --start 5.3 --bars 12 --bpm 96 --out out/take_loop_b.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/take_loop_b.wav",
 "loop_length_s": 30.0,
 "source_window_s": [
  5.3,
  36.8
 ],
 "xfade_s": 1.5,
 "seam": {
  "file": "out/take_loop_b.wav",
  "seam_jump": 273,
  "p99_step": 308,
  "ratio": 0.89,
  "level_jump_db": 0.47,
  "verdict": "clean"
 },
 "bars": 12,
 "bpm": 96.0
}
[exit 0]
```

Without `--bars`, the loop is the window from `--start` to `--end` (default the file's end) minus the crossfade:

```sh
python mw.py loop take.wav --start 2.5 --end 40 --out out/take_window_loop.flac
```

```text
{
 "ok": true,
 "out": "<work>/out/take_window_loop.flac",
 "loop_length_s": 36.0,
 "source_window_s": [
  2.5,
  40.0
 ],
 "xfade_s": 1.5,
 "seam": {
  "file": "out/take_window_loop.flac",
  "seam_jump": 71,
  "p99_step": 296,
  "ratio": 0.24,
  "level_jump_db": 0.4,
  "verdict": "clean"
 }
}
[exit 0]
```

```sh
python mw.py loop take.wav --bars 32 --bpm 96 --out out/x.wav
python mw.py loop take.wav --bars 8 --out out/x.wav
python mw.py loop take.wav --start 10 --end 12 --out out/x.wav
```

```text
{
 "ok": false,
 "command": "loop",
 "error": "loop needs 81.50 s of source but the file is 45.0 s; lower --bars or --start"
}
[exit 1]
{
 "ok": false,
 "command": "loop",
 "error": "--bars needs --bpm"
}
[exit 1]
{
 "ok": false,
 "command": "loop",
 "error": "loop body must be longer than the crossfade"
}
[exit 1]
```

## seam

Scores how audible a file's loop point is: `seam_jump` is the difference between the last and the first sample (16-bit, left channel), `p99_step` the file's own 99th-percentile sample-to-sample step, `ratio` the first over the second, and `level_jump_db` the loudness of the first 50 ms against the last 50 ms. Verdicts: "clean" (ratio 2 or less, level jump under 3 dB), "check by ear" (ratio 5 or less, under 6 dB), otherwise "audible seam likely". Files that are not 16-bit WAV are converted first.

A tone cut mid-cycle, the loop above, and its OGG:

```sh
python mw.py seam hardcut.wav out/take_loop.wav out/take_loop.ogg
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "hardcut.wav",
   "seam_jump": 4084,
   "p99_step": 236,
   "ratio": 17.31,
   "level_jump_db": 0.0,
   "verdict": "audible seam likely"
  },
  {
   "file": "out/take_loop.wav",
   "seam_jump": 262,
   "p99_step": 308,
   "ratio": 0.85,
   "level_jump_db": 4.51,
   "verdict": "check by ear"
  },
  {
   "file": "out/take_loop.ogg",
   "seam_jump": 173,
   "p99_step": 311,
   "ratio": 0.56,
   "level_jump_db": 4.46,
   "verdict": "check by ear"
  }
 ]
}
[exit 0]
```

## duck

Ducks music under dialogue or a video's own sound with a sidechain compressor keyed by the `--under` input, and mixes the two. When `--under` has a video stream and `--out` ends in `.mp4`, `.mov` or `.mkv`, the video is copied and the new mix becomes its sound (AAC 256 kb/s). Options: `--under` and `--out` (required), `--music-gain` (dB before ducking, default 0), `--threshold` (0.03), `--ratio` (4), `--attack` (40 ms), `--release` (500 ms).

The joined score under a 20-second dialogue stand-in (bursts of a 900 Hz tone, two seconds in every six):

```sh
python mw.py duck out/score.wav --under dialogue.wav --out out/score_ducked.wav
```

```text
{
 "ok": true,
 "out": "<work>/out/score_ducked.wav",
 "remuxed_video": false,
 "settings": {
  "music_gain_db": 0.0,
  "threshold": 0.03,
  "ratio": 4,
  "attack_ms": 40,
  "release_ms": 500
 },
 "next": "run measure on the result and master it to the destination preset"
}
[exit 0]
```

Under a video, 3 dB quieter and with a harder ratio:

```sh
python mw.py duck out/score.wav --under cut.mp4 --music-gain -3 --ratio 6 --out out/cut_scored.mp4
```

```text
{
 "ok": true,
 "out": "<work>/out/cut_scored.mp4",
 "remuxed_video": true,
 "settings": {
  "music_gain_db": -3.0,
  "threshold": 0.03,
  "ratio": 6.0,
  "attack_ms": 40,
  "release_ms": 500
 },
 "next": "run measure on the result and master it to the destination preset"
}
[exit 0]
```

Measuring the score and the ducked mix shows the length: the 46-second score came out 20 seconds long, the length of the dialogue file:

```sh
python mw.py measure out/score.wav out/score_ducked.wav
```

```text
{
 "ok": true,
 "files": [
  {
   "file": "out/score.wav",
   "duration_s": 46.0,
   "sample_rate": 48000,
   "channels": 2,
   "codec": "pcm_s24le",
   "lufs_i": -17.4,
   "lra": 8.3,
   "true_peak_dbtp": -10.6,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": -10.626413,
   "flat_factor": 0.0,
   "warnings": []
  },
  {
   "file": "out/score_ducked.wav",
   "duration_s": 20.0,
   "sample_rate": 48000,
   "channels": 2,
   "codec": "pcm_s24le",
   "lufs_i": -16.6,
   "lra": 8.0,
   "true_peak_dbtp": -9.6,
   "head_silence_s": 0.0,
   "tail_silence_s": 0.0,
   "gaps": [],
   "sample_peak_db": -9.645288,
   "flat_factor": 0.0,
   "warnings": []
  }
 ]
}
[exit 0]
```

## analyze

Tempo, beat count and a key estimate (Krumhansl profiles on a chroma average) per file, with librosa. When librosa is not importable it exits 1 with the command that runs it through uv, with nothing installed:

```sh
python mw.py analyze take.wav
```

```text
{
 "ok": false,
 "error": "librosa is not installed in this Python",
 "fix": "uv run --no-project --python 3.12 --with librosa --with soundfile python \"<plugin>/skills/musicwright/scripts/mw.py\" analyze \"take.wav\""
}
[exit 1]
```

Running that `fix` line on Windows (uv fetched librosa 1.0.0 into its cache) gave, for the stand-in take with a pulse every 0.625 s (96 bpm):

```text
{
 "ok": true,
 "librosa": "1.0.0",
 "files": [
  {
   "file": "take.wav",
   "tempo_bpm": 47.85,
   "beats": 35,
   "key": "A major",
   "key_confidence": 0.88,
   "runner_up": "A minor",
   "onset_strength_mean": 0.46,
   "note": "tempo can come back doubled or halved; key estimates on modal or pentatonic music often name the relative major/minor"
  }
 ]
}
[exit 0]
```

The tempo came back near half of 96, as the result's `note` warns. The key named the take's root (A) with the major and minor as the two candidates.

## verdict

Records a listener's `keep`, `reject` or `maybe` with their words, in the project ledger (found at or above the take) and in the studio's `verdicts.jsonl`, with the take's recipe when the ledger has the take. Options: `--note`, `--by` (default `listener`).

```sh
python mw.py new music/flute --name "Flute solo" --use listening --duration 60
python mw.py verdict music/flute/takes/flute_s63389.flac keep --note "clean, breathy, good ending"
```

```text
{
 "ok": true,
 "dir": "<work>/music/flute",
 "manifest": {
  "musicwright": "0.1.0",
  "name": "Flute solo",
  "use": "listening",
  "duration_s": 60.0,
  "loudness_preset": "streaming",
  "created": "<now>",
  "ai_generated": true,
  "deliverables": [],
  "disclosure": null
 },
 "next": "fill brief.md, then mw.py gen ... --out music/flute/takes"
}
[exit 0]
{
 "ok": true,
 "ledger": "<work>/music/flute/ledger.jsonl",
 "studio": "<work>/studio/verdicts.jsonl",
 "recorded": {
  "type": "verdict",
  "date": "<now>",
  "take": "flute_s63389.flac",
  "file": "music/flute/takes/flute_s63389.flac",
  "verdict": "keep",
  "note": "clean, breathy, good ending",
  "by": "listener"
 },
 "matched_take": false
}
[exit 0]
```

`"matched_take": false` because this take was never rendered by `gen`, so the ledger has no `take` line for it; the verdict is recorded anyway, without a recipe.

## ledger

Lists the ledger's takes with their verdicts, and the takes nobody has judged. The argument is a folder at or below the project (default the current folder).

```sh
python mw.py ledger music/flute
```

```text
{
 "ok": true,
 "ledger": "<work>/music/flute/ledger.jsonl",
 "takes": [],
 "unjudged": []
}
[exit 0]
```

`takes` lists only lines `gen` wrote, so the verdict above does not show here. With no ledger at or above the folder:

```sh
python mw.py ledger music/nowhere
```

```text
{
 "ok": false,
 "command": "ledger",
 "error": "no ledger.jsonl at or above music/nowhere"
}
[exit 1]
```

## note

Appends a dated line to one of the studio's notes files: `taste` (`taste.md`), `lesson` (`lessons.md`), `recipe` (`recipes.md`) or `idea` (`ideas.md`), creating the studio folder and the file with a heading on first use. Option: `--source`.

```sh
python mw.py note taste "flute leads, never a drone under a solo" --source "flute solo, October"
python mw.py note lesson "cfg 7 on ACE-Step XL sounded harsh; 4.5 did not"
cat studio/taste.md
```

```text
{
 "ok": true,
 "file": "<work>/studio/taste.md",
 "kind": "taste"
}
[exit 0]
{
 "ok": true,
 "file": "<work>/studio/lessons.md",
 "kind": "lesson"
}
[exit 0]
# Taste notes

Appended by mw.py note; curate with musicwright-curate.

- 2026-10-17: flute leads, never a drone under a solo (source: flute solo, October)
[exit 0]
```

The studio after the verdict and the two notes:

```sh
ls studio
cat studio/verdicts.jsonl
```

```text
lessons.md
taste.md
verdicts.jsonl
[exit 0]
{"type": "verdict", "date": "<now>", "take": "flute_s63389.flac", "file": "music/flute/takes/flute_s63389.flac", "verdict": "keep", "note": "clean, breathy, good ending", "by": "listener"}
[exit 0]
```
