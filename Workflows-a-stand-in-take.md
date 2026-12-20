[Workflows](Workflows) > A stand-in take

# A stand-in take

A 45-second stereo file at 44.1 kHz: an A3 tone with a slow swell, an E4 above it, and a decaying 70 Hz kick every 0.625 seconds (96 bpm). It has no melody; it exists so that loudness, loops and seams have something with a beat to work on.

```sh
ffmpeg -v error -f lavfi -i "aevalsrc='0.25*sin(2*PI*220*t)*(0.7+0.3*sin(2*PI*0.2*t))+0.15*sin(2*PI*329.63*t)+0.5*exp(-25*mod(t,0.625))*sin(2*PI*70*t)':s=44100:d=45" -ac 2 take.wav
```

<details><summary>The other stand-ins used on these pages</summary>

`quiet_end.wav` (a tone that stops 6 s before the file ends), `hot.wav` (a tone 12 dB too hot, clipped), `hardcut.wav` (a tone cut mid-cycle), `m1.wav` to `m3.wav` (three movements in G, C and E with slow swells), `dialogue.wav` (two-second bursts of a 900 Hz tone every six seconds) and `cut.mp4` (a 20-second test pattern with that sound):

```sh
ffmpeg -v error -f lavfi -i "sine=frequency=440:sample_rate=48000:duration=20" -af apad=pad_dur=6 quiet_end.wav
ffmpeg -v error -f lavfi -i "sine=frequency=440:sample_rate=48000:duration=6" -af volume=12 hot.wav
ffmpeg -v error -f lavfi -i "sine=frequency=440:sample_rate=48000:duration=3" -af atrim=end_sample=96027 hardcut.wav
ffmpeg -v error -f lavfi -i "aevalsrc='0.3*sin(2*PI*196*t)*(0.6+0.4*sin(2*PI*0.1*t))':s=48000:d=27" -ac 2 m1.wav
ffmpeg -v error -f lavfi -i "aevalsrc='0.3*sin(2*PI*261.63*t)*(0.6+0.4*sin(2*PI*0.3*t))':s=48000:d=13" -ac 2 m2.wav
ffmpeg -v error -f lavfi -i "aevalsrc='0.3*sin(2*PI*329.63*t)*(0.6+0.4*sin(2*PI*0.2*t))':s=48000:d=15" -ac 2 m3.wav
ffmpeg -v error -f lavfi -i "aevalsrc='if(between(mod(t,6),2,4),0.4*sin(2*PI*900*t)*(0.5+0.5*sin(2*PI*5*t)),0)':s=48000:d=20" dialogue.wav
ffmpeg -v error -f lavfi -i testsrc=size=320x180:rate=24:duration=20 -i dialogue.wav -c:v libx264 -pix_fmt yuv420p -c:a aac -shortest cut.mp4
```

`tone.wav`, `a.wav`, `b.wav` and `take_s1.flac` are the repository's own fixtures in `tests/fixtures/` (8 kHz mono tones; `take_s1.flac` is `a.wav` as FLAC), and so are `tune.abc`, `riff.txt` and `wander.abc`, the notation examples on [Commands](Commands-render).

For the 0.1.1 commands: `wide.wav` (a 55 Hz bass in opposite phase in the two channels under a centred 440 Hz tone), `lead.wav` (a 440 Hz tone for two seconds in every four), `reply.wav` (a 660 Hz tone in the lead's gaps), `double.wav` (the same tone with the lead), and two 30-second A-major chords, `in_tune.wav` at A440 and `sharp.wav` 40 cents sharp:

```sh
ffmpeg -v error -f lavfi -i "aevalsrc='0.3*sin(2*PI*55*t)+0.2*sin(2*PI*440*t)|-0.3*sin(2*PI*55*t)+0.2*sin(2*PI*440*t)':s=48000:d=20" wide.wav
ffmpeg -v error -f lavfi -i "aevalsrc='if(lt(mod(t,4),2),0.4*sin(2*PI*440*t),0)':s=48000:d=16" lead.wav
ffmpeg -v error -f lavfi -i "aevalsrc='if(gte(mod(t,4),2),0.3*sin(2*PI*660*t),0)':s=48000:d=16" reply.wav
ffmpeg -v error -f lavfi -i "aevalsrc='if(lt(mod(t,4),2),0.3*sin(2*PI*660*t),0)':s=48000:d=16" double.wav
ffmpeg -v error -f lavfi -i "aevalsrc='0.2*sin(2*PI*220*t)+0.15*sin(2*PI*277.18*t)+0.15*sin(2*PI*329.63*t)':s=22050:d=30" in_tune.wav
ffmpeg -v error -f lavfi -i "aevalsrc='0.2*sin(2*PI*225.15*t)+0.15*sin(2*PI*283.66*t)+0.15*sin(2*PI*337.33*t)':s=22050:d=30" sharp.wav
```

</details>
