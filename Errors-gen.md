[Errors and Edge Cases](Errors-and-Edge-Cases) > gen

# gen

```sh
python mw.py gen --recipe acestep-turbo --caption "x" --dry-run
python mw.py gen --duration 30 --dry-run
python mw.py gen --caption "ambient pads" --seeds 5 --host http://127.0.0.1:9 --out music/none
python mw.py gen --recipe acestep-rest --caption "ambient pads" --seeds 5 --host http://127.0.0.1:9 --out music/none
python mw.py gen --caption "ambient pads" --set "{temperature: 1}" --dry-run
```

```text
{
 "ok": false,
 "command": "gen",
 "error": "unknown recipe acestep-turbo; choose from acestep-rest, acestep-rest-lego, acestep-xl-base, acestep-xl-sft, acestep-xl-sft-classic, acestep-xl-sft-pack, minimax-music3, stable-audio3-medium, yue2-3b-int8"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "give --caption or --caption-file"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "no ComfyUI host can run this recipe: http://127.0.0.1:9: unreachable (URLError)"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "no ACE-Step REST server at http://127.0.0.1:9 (URLError); start it (see musicwright-generate references/acestep-rest.md) or use a comfy recipe"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "JSONDecodeError: Expecting property name enclosed in double quotes: line 1 column 2 (char 1)"
}
[exit 1]
```

The third and fourth commands point at a closed port, so nothing was submitted. The errors for `--task`, `--src` and `--track` are on [Commands](Commands-gen-adding-a-part-to-a-kept-take). Behaviour to know:

- A host may be given as `127.0.0.1:8001`; `http://` is added. In 0.1.0 a host without it read as "unreachable (URLError)".
- With several ComfyUI hosts, `gen` takes the first that answers and lists the recipe's diffusion model; when none can, the error says why each was skipped ("unreachable" or "no <model>"). A dry run takes the first host in the list without asking it.
- A ComfyUI job that fails stops `gen` with `ComfyUI job <id> failed: ...`; a graph ComfyUI rejects stops it with `ComfyUI rejected the graph: ...`; waiting longer than `--timeout` (default 3600 s) stops it with `timed out after <n> s` and the jobs still pending (from the code). Jobs already queued keep running on the host.
- `--no-wait` returns once the jobs are queued and logs each as a `queued` row in the ledger (since 0.1.6). `gen --collect DIR` fetches the finished ones ([Commands](Commands-gen-queue-now-collect-later)). On the REST route `--no-wait` is an error.
- When a seed's file name is taken, the next take is saved as `<name>_s<seed>_2.<ext>`, then `_3` (from the code).
- On the REST route, `--sampler`, `--scheduler` and `--planner` are not used, and the result lists them under `ignored` (from the code).

### gen with a source inside ComfyUI

`--task` errors for the ComfyUI recipes, and the error for a host without the custom node:

```sh
python mw.py gen --task extract --src take.wav --track drums --dry-run
python mw.py gen --recipe acestep-xl-base --task extract --src take.wav --dry-run
python mw.py gen --task cover --hints --strength 0.5 --src take.wav --caption "x" --dry-run
python mw.py gen --recipe acestep-rest --task cover --hints --src take.wav --caption "x" --dry-run
```

```text
{
 "ok": false,
 "command": "gen",
 "error": "--task extract in ComfyUI needs the base checkpoint: use --recipe acestep-xl-base (or acestep-rest)"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "--task extract needs --track, one of: woodwinds, brass, fx, synth, strings, percussion, keyboard, guitar, bass, drums, backing_vocals, vocals"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "--hints runs at denoise 1, so --strength does not apply"
}
[exit 1]
{
 "ok": false,
 "command": "gen",
 "error": "--hints is for --task cover on an ACE-Step ComfyUI recipe (REST cover already uses the source's audio codes)"
}
[exit 1]
```

```sh
python mw.py gen --recipe acestep-xl-base --task extract --src take.wav --track drums --duration 45 --seeds 31 --name drums --host http://127.0.0.1:18199 --out music/parts
```

```text
{
 "ok": false,
 "command": "gen",
 "error": "http://127.0.0.1:18199 has no MWAceStep15ExtractGuider node; copy <plugin>/skills/musicwright/comfy_nodes/musicwright_nodes into ComfyUI's custom_nodes folder and restart ComfyUI, or use --recipe acestep-rest"
}
[exit 1]
```

The port is a stand-in with no custom nodes. The `--no-wait` and `--collect` errors:

```sh
python mw.py gen --recipe acestep-rest --caption "ambient pads" --seeds 5 --no-wait --out music/none
```

```text
{
 "ok": false,
 "command": "gen",
 "error": "--no-wait is for ComfyUI recipes; the REST route waits for each take"
}
[exit 1]
```

```sh
python mw.py gen --collect music/nowhere
```

```text
{
 "ok": false,
 "command": "gen",
 "error": "no ledger.jsonl at or above music/nowhere"
}
[exit 1]
```

An extract without `--caption` sends an empty `"text"` in the graph since 0.1.8 (see the dry run on [Commands](Commands-gen-cover-repaint-and-extract-inside-comfyui)). 0.1.7 sent null, which ComfyUI's validation would have turned into the caption `None`.

### gen and tempo and key

The ACE-Step graph always carries a tempo and a key. Without `--bpm` and `--key` they are 90 bpm and C major, because the recipes set neither and `gen` falls back to those values. Since 0.1.1 the result says so in `filled_in` (the `acestep-xl-sft-classic` dry run on [Commands](Commands-gen)). The brief template's "Tempo feel and key (or leave to the model)" therefore means C major at 90 bpm to ACE-Step: pass `--bpm` and `--key` whenever the brief has them. The MiniMax Music 3 graph has no tempo or key input; given anyway, they are listed under `ignored`, so put them in the caption's Global Metadata. The REST recipes send them only when given.
