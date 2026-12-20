[Commands](Commands) > note

# note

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

- 2026-11-06: flute leads, never a drone under a solo (source: flute solo, October)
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
{"type": "verdict", "date": "<now>", "take": "flute_s63389", "file": "music/flute/takes/flute_s63389.flac", "verdict": "keep", "note": "clean, breathy, good ending", "by": "listener"}
[exit 0]
```
