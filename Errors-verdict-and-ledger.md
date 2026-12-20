[Errors and Edge Cases](Errors-and-Edge-Cases) > verdict and ledger

# verdict and ledger

- Since 0.1.1, `verdict` fails on a path that is neither a file nor a take the ledger logged ([Commands](Commands-verdict)). 0.1.0 recorded it anyway.
- A file `gen` never logged is recorded by its stem (`flute_s63389`) with `"matched_take": false` and no recipe. 0.1.0 used the file name with its extension.
- `ledger` lists only takes `gen` logged, so such a verdict does not appear in `ledger`'s output.
- When no ledger is found at or above the take, `verdict` creates `ledger.jsonl` in the take's folder (from the code).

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
