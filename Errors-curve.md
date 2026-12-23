[Errors and Edge Cases](Errors-and-Edge-Cases) > curve

# curve

```sh
python mw.py curve arc.wav --shape nonsense
python mw.py curve arc.wav --shape 0:-20
python mw.py curve nothing.wav --shape 0:-30,end:-24
python mw.py curve hardcut.wav --shape 0:-30,end:-24
```

```text
{
 "ok": false,
 "command": "curve",
 "error": "--shape point 'nonsense' needs time:lufs"
}
[exit 1]
{
 "ok": false,
 "command": "curve",
 "error": "--shape needs at least two points"
}
[exit 1]
{
 "ok": false,
 "command": "curve",
 "error": "no such file: nothing.wav"
}
[exit 1]
{
 "ok": false,
 "command": "curve",
 "error": "hardcut.wav: under 3 s of measurable short-term loudness"
}
[exit 1]
```

Two points at the same time are not refused. On the 40-second `arc.wav`, `20:-18,50%:-14` both land on 20 s. Since 0.1.8 the output skips the zero-length span that 0.1.7 printed, going from 0 to 20 and then 20 to 40:

```sh
python mw.py curve arc.wav --shape 0:-30,20:-18,50%:-14,end:-24
```

<details><summary>The output</summary>

```text
{
 "ok": true,
 "shape": "0:-30,20:-18,50%:-14,end:-24",
 "absolute": false,
 "takes": [
  {
   "file": "arc.wav",
   "duration_s": 40.0,
   "offset_lu": 2.7,
   "rms_error_lu": 2.43,
   "correlation": 0.81,
   "worst_s": 40,
   "worst_error_lu": -7.1,
   "spans": [
    {
     "from_s": 0.0,
     "to_s": 20.0,
     "target_lufs": [
      -30.0,
      -18.0
```

20 more lines: [full output](https://raw.githubusercontent.com/wiki/m4bwav/musicwright/outputs/Errors-curve-1.txt).

</details>
