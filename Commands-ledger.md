[Commands](Commands) > ledger

# ledger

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
