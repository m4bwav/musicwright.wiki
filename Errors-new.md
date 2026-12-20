[Errors and Edge Cases](Errors-and-Edge-Cases) > new

# new

`new` refuses a folder that already has `music.json`:

```sh
python mw.py new music/menu --name "Main menu" --use game-loop
```

```text
{
 "ok": false,
 "command": "new",
 "error": "music/menu already has music.json"
}
[exit 1]
```

Since 0.1.1 it also refuses a `--preset` that is not in `loudness.json`, before it creates anything (0.1.0 wrote the misspelt name into `music.json`):

```sh
python mw.py new music/odd --name "Odd" --use song --preset louder
```

```text
{
 "ok": false,
 "command": "new",
 "error": "unknown preset louder; choose from apple, broadcast, broadcast-us, game-console-mix, game-mobile-mix, game-music, streaming, web-video"
}
[exit 1]
```
