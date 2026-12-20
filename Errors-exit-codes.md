[Errors and Edge Cases](Errors-and-Edge-Cases) > Exit codes

# Exit codes

| Code | When | Where the message goes |
|---|---|---|
| 0 | the command did its job, including `doctor` when nothing is reachable | one JSON object on standard output |
| 1 | `"ok": false`: a missing file, a bad value, ffmpeg failing, a host that does not answer, librosa missing for `analyze` or `transcribe` | one JSON object on standard output, with `command` and `error` (and `fix` when librosa is missing) |
| 2 | an argument error caught by argparse: a missing required option, a value not in the choices | usage text on standard error; nothing on standard output |

An argparse error is the one failure that is not JSON:

```sh
python mw.py verdict take_s1.flac great
```

```text
[stderr] usage: mw.py verdict [-h] [--note NOTE] [--by BY] take {keep,reject,maybe}
mw.py verdict: error: argument verdict: invalid choice: 'great' (choose from keep, reject, maybe)
[exit 2]
```

That is Python 3.14.4 on Linux. Python 3.14.6 on Windows quoted the choices (`'keep', 'reject', 'maybe'`); the text comes from argparse, not from `mw.py`.
