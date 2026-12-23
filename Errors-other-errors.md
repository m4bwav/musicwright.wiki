[Errors and Edge Cases](Errors-and-Edge-Cases) > Other errors

# Other errors

| Command | Error | Shown on |
|---|---|---|
| `measure`, `sheet`, `master`, `edit`, `loop`, `seam`, `duck` and the other commands that read audio | `no such file: <path>` | [Commands](Commands-measure) |
| `master` | `unknown preset <name>; choose from ...`; `--peak is a level in dBFS at or below 0, such as -6` | [Commands](Commands-master) |
| `edit` | `end must be after start` | [Commands](Commands-edit) |
| `join` | `join needs two or more files`, `--lengths needs one value per file`, `<file> lasts <n> s but needs <n> ...` (since 0.2.0), `--xfade must be above 0; ...` | [Commands](Commands-join) |
| `loop` | `loop needs <n> s of source but the file is <n> s; lower --bars or --start`, `--bars needs --bpm`, `loop body must be longer than the crossfade` | [Commands](Commands-loop) |
| `mix` | `--gains needs one value per file (<n>), got <n>`, `--automate <spec>: file number must be 1 to <n>, with at least one breakpoint` | [Commands](Commands-mix) |
| `seam` | `file too short for a seam check` (under 1,000 samples; from the code) | |
| `analyze`, `transcribe` | `librosa is not installed in this Python`, with a `fix` line | [Commands](Commands-analyze) |
| `ledger` | `no ledger.jsonl at or above <dir>` | above |
