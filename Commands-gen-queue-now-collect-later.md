[Commands](Commands) > [gen](Commands-gen) > Queue now, collect later

# Queue now, collect later

`--no-wait` queues the jobs on ComfyUI, logs each as a `queued` row and returns. `--collect` asks each row's host about its job, then downloads, measures and logs what has finished, reports what is pending and logs a failed job once. These runs use a stand-in server inside the verification program, on port 18199, which serves `tone.wav` as every take and runs no model, so the measurements describe that file.

```sh
python mw.py gen --caption "slow harp, warm room" --duration 30 --seeds 4,5 --name harp --host http://127.0.0.1:18199 --out music/queue/takes --no-wait
```

```text
{
 "ok": true,
 "queued": true,
 "host": "http://127.0.0.1:18199",
 "queue_before": {
  "running": 0,
  "pending": 0
 },
 "jobs": [
  {
   "seed": 4,
   "prompt_id": "p1"
  },
  {
   "seed": 5,
   "prompt_id": "p2"
  }
 ],
 "params": {
  "unet": "acestep_v1.5_xl_sft_bf16.safetensors",
```

23 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Commands-gen-14.txt).

With the second job still running:

```sh
python mw.py gen --collect music/queue
```

```text
{
 "ok": true,
 "ledger": "<work>/music/queue/ledger.jsonl",
 "takes": [
  {
   "seed": 4,
   "file": "<work>/music/queue/takes/harp_s4.wav",
   "prompt_id": "p1",
   "measure": {
    "duration_s": 12.0,
    "lufs_i": -13.3,
    "true_peak_dbtp": -5.2,
    "tail_silence_s": 0.0,
    "warnings": []
   }
  }
 ],
 "pending": [
  {
   "prompt_id": "p2",
   "seed": 5
  }
 ],
 "failed": [],
 "next": "run mw.py gen --collect again later for the pending jobs"
}
[exit 0]
```

Once it has finished, the same command fetches the rest:

```text
{
 "ok": true,
 "ledger": "<work>/music/queue/ledger.jsonl",
 "takes": [
  {
   "seed": 5,
   "file": "<work>/music/queue/takes/harp_s5.wav",
   "prompt_id": "p2",
   "measure": {
    "duration_s": 12.0,
    "lufs_i": -13.3,
    "true_peak_dbtp": -5.2,
    "tail_silence_s": 0.0,
    "warnings": []
   }
  }
 ],
 "pending": [],
 "failed": [],
 "next": "mw.py sheet <takes> --out sheets/<name>.png, look at it, then ask the listener and record mw.py verdict"
}
[exit 0]
```

A third run finds nothing left to do:

```text
{
 "ok": true,
 "ledger": "<work>/music/queue/ledger.jsonl",
 "takes": [],
 "pending": [],
 "failed": [],
 "next": "mw.py sheet <takes> --out sheets/<name>.png, look at it, then ask the listener and record mw.py verdict"
}
[exit 0]
```
