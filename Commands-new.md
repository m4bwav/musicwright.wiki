[Commands](Commands) > new

# new

Scaffolds a project folder: `brief.md`, `music.json`, `ledger.jsonl` (empty), `takes/`, `out/`, `sheets/`. Options: `--name` (required), `--use` (required: `game-loop`, `game-cue`, `film-cue`, `listening` or `song`), `--duration` (seconds, default 120), `--preset` (default by use: `game-music` for game uses, `web-video` for `film-cue`, `streaming` for `listening` and `song`).

```sh
python mw.py new music/menu --name "Main menu" --use game-loop --duration 150
```

```text
{
 "ok": true,
 "dir": "<work>/music/menu",
 "manifest": {
  "musicwright": "0.1.17",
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

`new` refuses a folder that already has `music.json`, and since 0.1.1 a `--preset` that is not in `loudness.json` ([Errors](Errors-new)). The fields of `music.json` are on [The project contract and studio](The-Project-Contract-and-Studio#musicjson).
