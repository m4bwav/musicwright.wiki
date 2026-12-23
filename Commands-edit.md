[Commands](Commands) > edit

# edit

Trim, fade and convert one file. The fades use a quarter-sine curve; the codec comes from the extension (`.wav` 24-bit PCM, `.flac`, `.ogg` Vorbis (libvorbis at quality 6, or ffmpeg's built-in encoder when the build has no libvorbis), `.mp3` LAME V0, `.opus` 160 kb/s, `.m4a` AAC 256 kb/s). Options: `--out` (required), `--start`, `--end`, `--fade-in`, `--fade-out` (seconds), `--rate`.

```sh
python mw.py edit quiet_end.wav --end 20 --fade-out 3 --out out/trimmed.wav
python mw.py edit take.wav --start 5 --end 35 --fade-in 0.5 --fade-out 2 --rate 48000 --out out/take_30s.ogg
```

```text
{
 "ok": true,
 "out": "<work>/out/trimmed.wav",
 "length_s": 20.0,
 "duration_s": 20.0,
 "sample_rate": 48000,
 "channels": 1,
 "codec": "pcm_s24le",
 "warnings": []
}
[exit 0]
{
 "ok": true,
 "out": "<work>/out/take_30s.ogg",
 "length_s": 30.0,
 "duration_s": 30.0,
 "sample_rate": 48000,
 "channels": 2,
 "codec": "vorbis",
 "warnings": []
}
[exit 0]
```

```sh
python mw.py edit take.wav --start 30 --end 10 --out out/bad.wav
```

```text
{
 "ok": false,
 "command": "edit",
 "error": "end must be after start"
}
[exit 1]
```
