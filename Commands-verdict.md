[Commands](Commands) > verdict

# verdict

Records a listener's `keep`, `reject` or `maybe` with their words, in the project ledger (found at or above the take) and in the studio's `verdicts.jsonl`, with the take's recipe when the ledger has the take. Options: `--note`, `--by` (default `listener`). Since 0.1.1 the take must exist as a file or as a logged take:

```sh
python mw.py verdict music/flute/takes/flute_s99999.flac reject
```

```text
{
 "ok": false,
 "command": "verdict",
 "error": "no such file and no logged take named music/flute/takes/flute_s99999.flac"
}
[exit 1]
```

A file `gen` never logged (here a copy of a fixture made with `edit`) is recorded by its stem:

```sh
python mw.py new music/flute --name "Flute solo" --use listening --duration 60
python mw.py edit take_s1.flac --out music/flute/takes/flute_s63389.flac
python mw.py verdict music/flute/takes/flute_s63389.flac keep --note "clean, breathy, good ending"
```

```text
{
 "ok": true,
 "dir": "<work>/music/flute",
 "manifest": {
  "musicwright": "0.1.17",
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
 "out": "<work>/music/flute/takes/flute_s63389.flac",
```

23 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-verdict-1.txt).

`"matched_take": false` because the ledger has no `take` line for it; the verdict is recorded without a recipe, under the name `flute_s63389` (0.1.0 used `flute_s63389.flac`, which no take line could match).
