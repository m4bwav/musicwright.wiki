[Commands](Commands) > answer

# answer

New in 0.1.1. Does a layered part answer the lead or double it: the part's level under the lead's notes, in the lead's rests and in its tail, from 10 ms frames. `rests_minus_under_db` of 3 or more "answers"; -3 or less "doubles". Options: `--lead` (required), `--below` (dB under the lead's loud frames that still count as playing, default 30).

Two stand-ins against `lead.wav` (a 440 Hz tone for two seconds in every four): `reply.wav` plays in the gaps, `double.wav` with the lead:

```sh
python mw.py answer reply.wav --lead lead.wav
python mw.py answer double.wav --lead lead.wav
```

```text
{
 "ok": true,
 "part": "reply.wav",
 "lead": "lead.wav",
 "lead_threshold_db": -40.9,
 "lead_active_share": 0.5,
 "part_under_lead_db": -37.1,
 "part_in_rests_db": -13.5,
 "part_in_tail_db": -13.5,
 "rests_minus_under_db": 23.6,
 "part_active_in_rests": 1.0,
 "shape": "answers (louder in the lead's rests)",
 "next": "to make a part answer, duck it under the lead: mw.py duck PART --under LEAD --stem --out answer.wav, then measure again"
}
[exit 0]
{
 "ok": true,
 "part": "double.wav",
 "lead": "lead.wav",
 "lead_threshold_db": -40.9,
 "lead_active_share": 0.5,
 "part_under_lead_db": -13.5,
 "part_in_rests_db": -80.6,
 "part_in_tail_db": -80.7,
 "rests_minus_under_db": -67.1,
 "part_active_in_rests": 0.0,
 "shape": "doubles (quieter in the rests)",
 "next": "to make a part answer, duck it under the lead: mw.py duck PART --under LEAD --stem --out answer.wav, then measure again"
}
[exit 0]
```
