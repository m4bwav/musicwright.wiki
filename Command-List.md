<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `mw.py` 0.2.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`doctor`](#doctor) | what is installed and reachable |
| [`new`](#new) | scaffold a music project folder |
| [`gen`](#gen) | render takes |
| [`lora-check`](#lora-check) | check a LoRA/LoKr/LoHa adapter's keys, shapes and zero weights against an ACE-Step 1.5 ComfyUI model; --install copies it to loras/ |
| [`lyriccheck`](#lyriccheck) | screen sung takes: faster-whisper transcript vs the lyrics, word error rate and missed lines |
| [`measure`](#measure) | loudness, peaks, silences |
| [`sheet`](#sheet) | spectrogram + waveform contact sheet |
| [`master`](#master) | two-pass loudness normalisation to a preset; --shared-gain gives several files one gain |
| [`edit`](#edit) | trim, fade, convert |
| [`join`](#join) | crossfade movements into one cue |
| [`loop`](#loop) | make a seamless loop |
| [`seam`](#seam) | score a loop seam |
| [`diff`](#diff) | write what changed between two aligned versions as audio |
| [`duck`](#duck) | duck music under dialogue or a video's sound |
| [`mix`](#mix) | layer stems with gain, offset and pan into one file |
| [`analyze`](#analyze) | tempo, key, tuning, repetition and sections (librosa) |
| [`fatigue`](#fatigue) | music fraction and plays per hour for track lengths with seeded rests |
| [`pulse`](#pulse) | is there a beat? onsets, IOI spread, autocorrelation, grid fit (stdlib) |
| [`groove`](#groove) | drum microtiming: ms offsets of kick, snare and hat hits per step of the bar, swing (stdlib) |
| [`envelopes`](#envelopes) | per-frame band energies, 200 ms loudness, onsets, beats and chroma for visuals (stdlib) |
| [`stemcheck`](#stemcheck) | do separated stems add back up to the mix? residual overall and per band, stem shares, pairwise bleed |
| [`curve`](#curve) | rank takes against a target loudness shape (film cues) |
| [`answer`](#answer) | does a part answer the lead? its level in the lead's rests vs under its notes |
| [`mixcheck`](#mixcheck) | band balance, peak-to-loudness, loudness contour, stereo and low-end mono, with flags |
| [`compare`](#compare) | mixcheck a take beside a reference, with the differences |
| [`preview`](#preview) | loudness-matched copies of takes for fair listening |
| [`monobass`](#monobass) | fold the lows under a crossover to mono, leave the rest |
| [`reverb`](#reverb) | synthesised seeded-noise room (no recorded impulse needed), convolved under the dry signal |
| [`render`](#render) | notation to audio: ABC, ASCII tab, MusicXML or MIDI -> MIDI + WAV/FLAC |
| [`spread`](#spread) | expressive range over several scores (e.g. procwright seeds): notes, density, span, pitch classes, samey flag |
| [`arrange`](#arrange) | short part list + chords -> a .mws score with preset parts (kick, shaker, pad, lead...) |
| [`notate`](#notate) | convert between notations: ABC, MusicXML, MIDI, ASCII tab |
| [`transcribe`](#transcribe) | audio to notation: one instrument (librosa pyin) or polyphonic (basic- pitch) -> MIDI, ABC, MusicXML, tab |
| [`verdict`](#verdict) | record a listener's verdict on a take |
| [`ledger`](#ledger) | list takes, recipes and verdicts |
| [`slots`](#slots) | sound slots with candidate takes: which a person picked, which wait; --ship copies picks to out/ |
| [`note`](#note) | append to the studio notes |

## Options for every command

```text
usage: mw.py [-h] [--version]
             {doctor,new,gen,lora-check,lyriccheck,measure,sheet,master,edit,join,loop,seam,diff,duck,mix,analyze,fatigue,pulse,groove,envelopes,stemcheck,curve,answer,mixcheck,compare,preview,monobass,reverb,render,spread,arrange,notate,transcribe,verdict,ledger,slots,note} ...

musicwright CLI: generate, measure, look at, finish and log music.

Standard-library Python 3.9+. Needs ffmpeg and ffprobe on PATH (or MUSICWRIGHT_FFMPEG
pointing at ffmpeg) for audio work; ComfyUI or the ACE-Step REST server only for `gen`.
Every command prints exactly one JSON object on stdout and fails soft with
{"ok": false, "error": ...}. Run `mw.py <command> -h` for options.

Commands
  doctor   what is installed and reachable (ffmpeg, ComfyUI hosts, music models, ACE-Step REST)
  new      scaffold a music project folder (brief.md, music.json, takes/, out/, sheets/)
  gen      render takes through ComfyUI (ACE-Step 1.5 XL, MiniMax Music 3) or the ACE-Step REST API,
           including parts added to an existing track (--task lego --src --track)
  measure  loudness (LUFS, LRA, true peak), duration, head and tail silence, clipping signs
  sheet    one PNG of spectrogram + waveform rows for several takes (the agent's way to look)
  master   bring a file to a named loudness preset: one gain where the peaks allow it, else a two-pass loudnorm that says so
  edit     trim, fade and convert one file
  join     crossfade movements into one cue
  loop     make a seamless loop (tail crossfaded into head), optionally bar-aligned, and check the seam; with --intro-from, one
           file with an intro that plays once and its loop points
  seam     score how audible a file's loop seam is, at its loop points when it has them
  duck     duck music under dialogue or a video's own sound, optionally remux the video
  mix      layer stems (gain, offset, pan) into one file and write the aligned stems
  pulse    is there a beat: onsets, inter-onset spread, autocorrelation and grid fit (stdlib)
  groove   drum microtiming: offsets of each hit from the beat in ms, per band and step of the bar; swing (stdlib)
  answer   does a layered part answer the lead: its level in the lead's rests against under its notes
  mixcheck band balance, peak-to-loudness, loudness contour, stereo and low-end mono, with flags (stdlib)
  compare  mixcheck a take beside a reference the user owns, with the differences
  preview  loudness-matched copies for fair listening (optionally blind, phone-speaker or quiet)
  monobass fold the lows under a crossover to mono and leave the rest alone
  analyze  tempo, key, tuning drift, repetition and --sections (needs librosa; prints the uv one-liner when missing)
  render   notation to audio: ABC, ASCII tab, MusicXML or MIDI -> MIDI and audio (FluidSynth or a built-in synth)
  notate   convert between ABC, MusicXML, MIDI and ASCII tab
  transcribe audio to MIDI and notation (librosa pyin for one instrument, basic-pitch for several)
  verdict  record a listener's keep/reject/maybe with notes, copied to the studio
  ledger   list a project's takes with recipes and verdicts
  slots    sound slots (slots.json) with candidate takes; a slot ships only a take a person kept
  note     append a taste note, lesson or recipe to the studio

positional arguments:
  {doctor,new,gen,lora-check,lyriccheck,measure,sheet,master,edit,join,loop,seam,diff,duck,mix,analyze,fatigue,pulse,groove,envelopes,stemcheck,curve,answer,mixcheck,compare,preview,monobass,reverb,render,spread,arrange,notate,transcribe,verdict,ledger,slots,note}
    doctor              what is installed and reachable
    new                 scaffold a music project folder
    gen                 render takes
    lora-check          check a LoRA/LoKr/LoHa adapter's keys, shapes and zero weights against an
                        ACE-Step 1.5 ComfyUI model; --install copies it to loras/
    lyriccheck          screen sung takes: faster-whisper transcript vs the lyrics, word error
                        rate and missed lines
    measure             loudness, peaks, silences
    sheet               spectrogram + waveform contact sheet
    master              two-pass loudness normalisation to a preset; --shared-gain gives several
                        files one gain
    edit                trim, fade, convert
    join                crossfade movements into one cue
    loop                make a seamless loop
    seam                score a loop seam
    diff                write what changed between two aligned versions as audio
    duck                duck music under dialogue or a video's sound
    mix                 layer stems with gain, offset and pan into one file
    analyze             tempo, key, tuning, repetition and sections (librosa)
    fatigue             music fraction and plays per hour for track lengths with seeded rests
    pulse               is there a beat? onsets, IOI spread, autocorrelation, grid fit (stdlib)
    groove              drum microtiming: ms offsets of kick, snare and hat hits per step of the
                        bar, swing (stdlib)
    envelopes           per-frame band energies, 200 ms loudness, onsets, beats and chroma for
                        visuals (stdlib)
    stemcheck           do separated stems add back up to the mix? residual overall and per band,
                        stem shares, pairwise bleed
    curve               rank takes against a target loudness shape (film cues)
    answer              does a part answer the lead? its level in the lead's rests vs under its
                        notes
    mixcheck            band balance, peak-to-loudness, loudness contour, stereo and low-end mono,
                        with flags
    compare             mixcheck a take beside a reference, with the differences
    preview             loudness-matched copies of takes for fair listening
    monobass            fold the lows under a crossover to mono, leave the rest
    reverb              synthesised seeded-noise room (no recorded impulse needed), convolved
                        under the dry signal
    render              notation to audio: ABC, ASCII tab, MusicXML or MIDI -> MIDI + WAV/FLAC
    spread              expressive range over several scores (e.g. procwright seeds): notes,
                        density, span, pitch classes, samey flag
    arrange             short part list + chords -> a .mws score with preset parts (kick, shaker,
                        pad, lead...)
    notate              convert between notations: ABC, MusicXML, MIDI, ASCII tab
    transcribe          audio to notation: one instrument (librosa pyin) or polyphonic (basic-
                        pitch) -> MIDI, ABC, MusicXML, tab
    verdict             record a listener's verdict on a take
    ledger              list takes, recipes and verdicts
    slots               sound slots with candidate takes: which a person picked, which wait;
                        --ship copies picks to out/
    note                append to the studio notes

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
```

## doctor

What is installed and reachable

<details><summary>Usage and options</summary>

```text
usage: mw.py doctor [-h] [--host HOST]

options:
  -h, --help   show this help message and exit
  --host HOST  ComfyUI hosts, comma separated (default MUSICWRIGHT_COMFYUI or studio config)
```

</details>

## new

Scaffold a music project folder

<details><summary>Usage and options</summary>

```text
usage: mw.py new [-h] --name NAME --use {game-loop,game-cue,film-cue,listening,song}
                 [--duration DURATION] [--preset PRESET]
                 dir

positional arguments:
  dir

options:
  -h, --help            show this help message and exit
  --name NAME
  --use {game-loop,game-cue,film-cue,listening,song}
  --duration DURATION
  --preset PRESET       loudness preset (default by use)
```

</details>

## gen

Render takes

<details><summary>Usage and options</summary>

```text
usage: mw.py gen [-h] [--recipe RECIPE] [--caption CAPTION] [--caption-file CAPTION_FILE]
                 [--lyrics LYRICS] [--lyrics-file LYRICS_FILE] [--sections SECTIONS]
                 [--duration DURATION] [--bpm BPM] [--key KEY] [--language CODE] [--seeds SEEDS]
                 [--takes TAKES] [--name NAME] [--out OUT] [--host HOST] [--cfg CFG]
                 [--steps STEPS] [--sampler SAMPLER] [--scheduler SCHEDULER] [--shift SHIFT]
                 [--planner PLANNER] [--set SET]
                 [--task {text2music,cover,repaint,lego,complete,extract}] [--src SRC]
                 [--track TRACK] [--start START] [--end END] [--hints] [--strength STRENGTH]
                 [--cover-noise 0-1] [--no-fsq] [--model MODEL] [--timeout TIMEOUT] [--no-wait]
                 [--collect DIR] [--lora NAME[:STRENGTH]] [--dry-run]

options:
  -h, --help            show this help message and exit
  --recipe RECIPE       see references/recipes.json
  --caption CAPTION     what it sounds like: genre, instruments, mood, production
  --caption-file CAPTION_FILE
  --lyrics LYRICS       lyrics or section tags; default [Instrumental]
  --lyrics-file LYRICS_FILE
  --sections SECTIONS   section tags joined by |, e.g. 'Intro - soft flute|Verse - melody|Outro -
                        fade'
  --duration DURATION   seconds; default 120, or the --src length for source tasks
  --bpm BPM
  --key KEY             e.g. 'A minor', 'D major'
  --language CODE       ACE-Step: the language the lyrics are in, e.g. ja, ko, zh, es (ComfyUI
                        `language`, REST `vocal_language`); default en in ComfyUI, the planner's
                        guess on REST
  --seeds SEEDS         comma separated; default random
  --takes TAKES         number of seeds when --seeds is not given
  --name NAME
  --out OUT
  --host HOST           ComfyUI hosts (comma list) or the REST host
  --cfg CFG
  --steps STEPS
  --sampler SAMPLER
  --scheduler SCHEDULER
  --shift SHIFT
  --planner PLANNER     ACE-Step planner LM file (clip_name2)
  --set SET             JSON object of recipe param overrides
  --task {text2music,cover,repaint,lego,complete,extract}
                        work from --src: cover and repaint on REST or the ACE-Step ComfyUI
                        recipes; extract on acestep-xl-base in ComfyUI; lego, complete, extract on
                        REST with a base model
  --src SRC             source audio for --task (uploaded to the server)
  --track TRACK         lego/extract: the part, e.g. woodwinds or percussion; complete: comma list
  --start START         repaint/lego window start, seconds
  --end END             repaint/lego window end, seconds (-1 = end)
  --hints               cover in ComfyUI, the default unless --strength is given: follow the
                        source's semantic hints (its audio codes) through MWAceStep15CoverGuider
                        instead of a partial denoise
  --strength STRENGTH   cover: how closely to follow the source, 0-1 (REST: the share of steps
                        steered by the source; ComfyUI: denoise = 1 - strength, in place of
                        semantic hints)
  --cover-noise 0-1     REST cover: start from the source mixed with noise instead of pure noise;
                        higher stays closer (cover_noise_strength); a server on a Mac ignores it
  --no-fsq              REST cover: steer by the source's full latents instead of its 5 Hz codes
                        (task cover-nofsq)
  --model MODEL         REST route: DiT the server should use, e.g. acestep-v15-base
  --timeout TIMEOUT     ComfyUI: seconds for one take, from the start of its render; time behind
                        other jobs is not counted
  --no-wait             ComfyUI: queue the jobs, log them as queued and return
  --collect DIR         fetch, measure and log the finished --no-wait jobs in DIR's ledger
  --lora NAME[:STRENGTH]
                        ComfyUI: LoRA/LoKr file in models/loras, strength default 1.0; repeat to
                        stack
  --dry-run             print the graph or payload, submit nothing
```

</details>

## lora-check

Check a LoRA/LoKr/LoHa adapter's keys, shapes and zero weights against an ACE-Step 1.5 ComfyUI model; --install copies it to loras/

<details><summary>Usage and options</summary>

```text
usage: mw.py lora-check [-h] --unet UNET [--install DIR] [--name NAME] adapter

positional arguments:
  adapter        .safetensors adapter, e.g. Side-Step's lokr_weights.safetensors

options:
  -h, --help     show this help message and exit
  --unet UNET    the ComfyUI diffusion model file it should load on
  --install DIR  copy it here when it fits (ComfyUI models/loras)
  --name NAME    file name for --install, e.g. the trigger word
```

</details>

## lyriccheck

Screen sung takes: faster-whisper transcript vs the lyrics, word error rate and missed lines

<details><summary>Usage and options</summary>

```text
usage: mw.py lyriccheck [-h] --lyrics-file LYRICS_FILE [--model MODEL] [--transcript TRANSCRIPT]
                        [--show-text]
                        takes [takes ...]

positional arguments:
  takes

options:
  -h, --help            show this help message and exit
  --lyrics-file LYRICS_FILE
                        the lyrics the takes were made from; section tags are ignored
  --model MODEL         faster-whisper model name
  --transcript TRANSCRIPT
                        text file to score instead of running faster-whisper
  --show-text           include the transcript
```

</details>

## measure

Loudness, peaks, silences

<details><summary>Usage and options</summary>

```text
usage: mw.py measure [-h] [--silence-db SILENCE_DB] [--silence-min SILENCE_MIN] files [files ...]

positional arguments:
  files

options:
  -h, --help            show this help message and exit
  --silence-db SILENCE_DB
  --silence-min SILENCE_MIN
```

</details>

## sheet

Spectrogram + waveform contact sheet

<details><summary>Usage and options</summary>

```text
usage: mw.py sheet [-h] --out OUT [--width WIDTH] [--spec-height SPEC_HEIGHT]
                   [--wave-height WAVE_HEIGHT] [--max-hz MAX_HZ] [--measure]
                   files [files ...]

positional arguments:
  files

options:
  -h, --help            show this help message and exit
  --out OUT
  --width WIDTH
  --spec-height SPEC_HEIGHT
  --wave-height WAVE_HEIGHT
  --max-hz MAX_HZ
  --measure             also measure each take
```

</details>

## master

Two-pass loudness normalisation to a preset; --shared-gain gives several files one gain

<details><summary>Usage and options</summary>

```text
usage: mw.py master [-h] [--shared-gain] [--preset PRESET] [--lufs LUFS] [--tp TP] [--lra LRA]
                    [--peak PEAK] [--rate RATE] [--out OUT]
                    input [input ...]

positional arguments:
  input

options:
  -h, --help       show this help message and exit
  --shared-gain    several files, one gain and no limiter, so their level differences are kept;
                   the loudest lands on the target and --out is a folder
  --preset PRESET  loudness preset (default streaming; with only --lufs/--tp the result is named
                   custom)
  --lufs LUFS
  --tp TP
  --lra LRA        squeeze the loudness range to this many LU (loudnorm, 1 to 20; newer ffmpeg to
                   50); default: keep the source's range
  --peak PEAK      instead of loudness: gain so the sample peak sits here (-6 for a mastering
                   engineer); no limiter, source rate
  --rate RATE
  --out OUT
```

</details>

## edit

Trim, fade, convert

<details><summary>Usage and options</summary>

```text
usage: mw.py edit [-h] --out OUT [--start START] [--end END] [--fade-in FADE_IN]
                  [--fade-out FADE_OUT] [--rate RATE]
                  input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  --out OUT
  --start START
  --end END
  --fade-in FADE_IN
  --fade-out FADE_OUT
  --rate RATE
```

</details>

## join

Crossfade movements into one cue

<details><summary>Usage and options</summary>

```text
usage: mw.py join [-h] --out OUT [--xfade XFADE] [--lengths LENGTHS] [--fade-out FADE_OUT]
                  files [files ...]

positional arguments:
  files

options:
  -h, --help           show this help message and exit
  --out OUT
  --xfade XFADE
  --lengths LENGTHS    seconds each part holds before its crossfade, comma separated
  --fade-out FADE_OUT
```

</details>

## loop

Make a seamless loop

<details><summary>Usage and options</summary>

```text
usage: mw.py loop [-h] --out OUT [--start START] [--end END] [--bars BARS] [--bpm BPM]
                  [--beats-per-bar BEATS_PER_BAR] [--xfade XFADE] [--intro-from S] [--rate RATE]
                  [--ogg] [--bits {16,24}]
                  input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  --out OUT
  --start START
  --end END
  --bars BARS           loop exactly this many bars (needs --bpm)
  --bpm BPM
  --beats-per-bar BEATS_PER_BAR
  --xfade XFADE
  --intro-from S        keep the take from S seconds up to --start as an intro that plays once,
                        with the loop's points in the file
  --rate RATE
  --ogg                 also write an OGG with LOOPSTART/LOOPLENGTH tags
  --bits {16,24}        WAV depth: 16 is dithered, 24 needs no dither
```

</details>

## seam

Score a loop seam

<details><summary>Usage and options</summary>

```text
usage: mw.py seam [-h] [--chords] files [files ...]

positional arguments:
  files

options:
  -h, --help  show this help message and exit
  --chords    also compare the notes in the last and first second (uncalibrated)
```

</details>

## diff

Write what changed between two aligned versions as audio

<details><summary>Usage and options</summary>

```text
usage: mw.py diff [-h] --out OUT [--raw] [--rate RATE] a b

positional arguments:
  a
  b

options:
  -h, --help   show this help message and exit
  --out OUT
  --raw        no level match before subtracting
  --rate RATE
```

</details>

## duck

Duck music under dialogue or a video's sound

<details><summary>Usage and options</summary>

```text
usage: mw.py duck [-h] --under UNDER --out OUT [--music-gain MUSIC_GAIN] [--threshold THRESHOLD]
                  [--ratio RATIO] [--attack ATTACK] [--release RELEASE] [--stem]
                  music

positional arguments:
  music

options:
  -h, --help            show this help message and exit
  --under UNDER         dialogue audio or a video whose sound keys the duck
  --out OUT
  --music-gain MUSIC_GAIN
                        dB applied to the music before ducking
  --threshold THRESHOLD
  --ratio RATIO
  --attack ATTACK
  --release RELEASE
  --stem                write the ducked music alone (its own length), not the mix
```

</details>

## mix

Layer stems with gain, offset and pan into one file

<details><summary>Usage and options</summary>

```text
usage: mw.py mix [-h] --out OUT [--gains GAINS] [--offsets OFFSETS] [--pans PANS]
                 [--length LENGTH] [--stems STEMS] [--rate RATE] [--no-limit] [--shelves SHELVES]
                 [--shelf-hz SHELF_HZ] [--automate AUTOMATE] [--pan-keys PAN_KEYS]
                 files [files ...]

positional arguments:
  files

options:
  -h, --help           show this help message and exit
  --out OUT
  --gains GAINS        dB per file, comma separated (default 0)
  --offsets OFFSETS    seconds per file; positive starts it later, negative trims its head
  --pans PANS          -1 left .. 0 centre .. 1 right, per file
  --length LENGTH      longest, first, or seconds
  --stems STEMS        also write each aligned, processed layer to this folder
  --rate RATE
  --no-limit           keep the sum even if it peaks above -1 dBFS
  --shelves SHELVES    high-shelf dB per file (negative darkens a background part), comma
                       separated
  --shelf-hz SHELF_HZ  corner of --shelves (default 3000)
  --automate AUTOMATE  gain envelope for one file: FILE:SECONDS=DB,SECONDS=DB (1-based file
                       number; repeat per file)
  --pan-keys PAN_KEYS  moving pan for one file: FILE:SECONDS=PAN,SECONDS=PAN (-1..1, linear
                       between keys, held outside them; replaces --pans for that file)
```

</details>

## analyze

Tempo, key, tuning, repetition and sections (librosa)

<details><summary>Usage and options</summary>

```text
usage: mw.py analyze [-h] [--sections [SECTIONS]] [--bpm BPM] files [files ...]

positional arguments:
  files                 with several files, each after the first also reports its tuning gap from
                        the first

options:
  -h, --help            show this help message and exit
  --sections [SECTIONS]
                        also find section boundaries: alone for an automatic count, a number, or
                        the tags joined by | to name them
  --bpm BPM             expected tempo: librosa's start_bpm, a prior that fights doubled or halved
                        readings
```

</details>

## fatigue

Music fraction and plays per hour for track lengths with seeded rests

<details><summary>Usage and options</summary>

```text
usage: mw.py fatigue [-h] [--session SESSION] [--gap GAP] [--seed SEED] [--runs RUNS]
                     tracks [tracks ...]

positional arguments:
  tracks

options:
  -h, --help         show this help message and exit
  --session SESSION
  --gap GAP          MIN,MAX seconds
  --seed SEED
  --runs RUNS
```

</details>

## pulse

Is there a beat? onsets, IOI spread, autocorrelation, grid fit (stdlib)

<details><summary>Usage and options</summary>

```text
usage: mw.py pulse [-h] [--threshold {global,adaptive}] files [files ...]

positional arguments:
  files

options:
  -h, --help            show this help message and exit
  --threshold {global,adaptive}
                        adaptive: a moving-median onset threshold, for tracks whose level changes
                        (a quiet intro, a build)
```

</details>

## groove

Drum microtiming: ms offsets of kick, snare and hat hits per step of the bar, swing (stdlib)

<details><summary>Usage and options</summary>

```text
usage: mw.py groove [-h] --bpm BPM [--steps STEPS] [--beats BEATS] [--anchor ANCHOR]
                    [--first-beat FIRST_BEAT] [--no-bands] [--max-share MAX_SHARE]
                    file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --bpm BPM             the tempo (from pulse or analyze); the grid is then fitted to the hits
  --steps STEPS         steps in a bar
  --beats BEATS         beats in a bar
  --anchor ANCHOR       band the grid is fitted to: low (kick), mid (snare), high (hats)
  --first-beat FIRST_BEAT
                        seconds: a downbeat; fits the grid through it and numbers steps from it
  --no-bands            one band, the whole signal
  --max-share MAX_SHARE
                        a hit further than this share of a step from it is off grid
```

</details>

## envelopes

Per-frame band energies, 200 ms loudness, onsets, beats and chroma for visuals (stdlib)

<details><summary>Usage and options</summary>

```text
usage: mw.py envelopes [-h] [--fps FPS] [--bands BANDS] [--json JSON] [--rate RATE] [--allow-mp3]
                       file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --fps FPS
  --bands BANDS  'critical' (Bark edges) or a number of log-spaced bands
  --json JSON    write the envelopes here; without it they are printed
  --rate RATE    analysis sample rate (sub-bass runs at a quarter of it)
  --allow-mp3    measure an MP3 anyway (refused by default)
```

</details>

## stemcheck

Do separated stems add back up to the mix? residual overall and per band, stem shares, pairwise bleed

<details><summary>Usage and options</summary>

```text
usage: mw.py stemcheck [-h] [--residual RESIDUAL] [--bleed BLEED] [--rate RATE] [--json JSON]
                       mix stems [stems ...]

positional arguments:
  mix
  stems

options:
  -h, --help           show this help message and exit
  --residual RESIDUAL  flag a residual (mix minus the stems' sum) above this many dB of the mix
  --bleed BLEED        flag a pair whose energy envelopes correlate above this
  --rate RATE          common sample rate every file is resampled to
  --json JSON          also write the report here
```

</details>

## curve

Rank takes against a target loudness shape (film cues)

<details><summary>Usage and options</summary>

```text
usage: mw.py curve [-h] --shape SHAPE [--absolute] files [files ...]

positional arguments:
  files

options:
  -h, --help     show this help message and exit
  --shape SHAPE  time:lufs points, e.g. 0:-30,20:-18,50%:-14,end:-24 (seconds, percent of the
                 take, or end)
  --absolute     score the level too, not just the shape
```

</details>

## answer

Does a part answer the lead? its level in the lead's rests vs under its notes

<details><summary>Usage and options</summary>

```text
usage: mw.py answer [-h] --lead LEAD [--below BELOW] part

positional arguments:
  part

options:
  -h, --help     show this help message and exit
  --lead LEAD
  --below BELOW  the lead counts as playing within this many dB of its loud frames
```

</details>

## mixcheck

Band balance, peak-to-loudness, loudness contour, stereo and low-end mono, with flags

<details><summary>Usage and options</summary>

```text
usage: mw.py mixcheck [-h] [--lowest LOWEST] files [files ...]

positional arguments:
  files

options:
  -h, --help       show this help message and exit
  --lowest LOWEST  lowest note the brief's instruments play (C4 for a flute solo): flags energy
                   under it
```

</details>

## compare

Mixcheck a take beside a reference, with the differences

<details><summary>Usage and options</summary>

```text
usage: mw.py compare [-h] [--lowest LOWEST] take ref

positional arguments:
  take
  ref

options:
  -h, --help       show this help message and exit
  --lowest LOWEST
```

</details>

## preview

Loudness-matched copies of takes for fair listening

<details><summary>Usage and options</summary>

```text
usage: mw.py preview [-h] --out OUT [--lufs LUFS] [--as {normal,phone,quiet}] [--blind]
                     [--seed SEED]
                     files [files ...]

positional arguments:
  files

options:
  -h, --help            show this help message and exit
  --out OUT             folder for the copies
  --lufs LUFS           matched level (lowered when a copy would peak over -1 dBTP)
  --as {normal,phone,quiet}
                        phone: mono, 300 Hz-6 kHz; quiet: 20 dB down (the low-level check)
  --blind               name the copies take_A, take_B ... in a shuffled order; the key goes to a
                        file
  --seed SEED           shuffle seed for --blind
```

</details>

## monobass

Fold the lows under a crossover to mono, leave the rest

<details><summary>Usage and options</summary>

```text
usage: mw.py monobass [-h] --out OUT [--hz HZ] input

positional arguments:
  input

options:
  -h, --help  show this help message and exit
  --out OUT
  --hz HZ     crossover; the lows are fully mono about an octave under it (200 for a mono low end
              to 120 Hz)
```

</details>

## reverb

Synthesised seeded-noise room (no recorded impulse needed), convolved under the dry signal

<details><summary>Usage and options</summary>

```text
usage: mw.py reverb [-h] --out OUT [--seconds SECONDS] [--power POWER] [--wet WET] [--seed SEED]
                    [--ir-out IR_OUT]
                    input

positional arguments:
  input

options:
  -h, --help         show this help message and exit
  --out OUT
  --seconds SECONDS  impulse length; the tail is padded on
  --power POWER      decay (1 - t/T)^p; higher dies sooner
  --wet WET          wet share 0-1 (0.1-0.25 sits behind a mix)
  --seed SEED        the same seed is the same room
  --ir-out IR_OUT    also keep the impulse WAV here
```

</details>

## render

Notation to audio: ABC, ASCII tab, MusicXML or MIDI -> MIDI + WAV/FLAC

<details><summary>Usage and options</summary>

```text
usage: mw.py render [-h] [--out OUT] [--midi MIDI] [--synth {auto,fluidsynth,builtin}] [--sf2 SF2]
                    [--gain GAIN] [--tail TAIL] [--slide-engine {midi,string}] [--check]
                    [--roll ROLL] [--mp4 MP4] [--title TITLE] [--twice] [--bpm BPM]
                    [--program PROGRAM] [--transpose TRANSPOSE] [--chords] [--tuning TUNING]
                    [--tab-step TAB_STEP] [--tune TUNE] [--root-chords]
                    score

positional arguments:
  score

options:
  -h, --help            show this help message and exit
  --out OUT             audio file to write (.wav, .flac, .mp3, .ogg)
  --midi MIDI           where to write the MIDI (default beside --out)
  --synth {auto,fluidsynth,builtin}
  --sf2 SF2             SoundFont for FluidSynth (or MUSICWRIGHT_SOUNDFONT, or soundfont in the
                        studio config.json)
  --gain GAIN           FluidSynth gain (its default 0.2 renders quietly)
  --tail TAIL           seconds of silence added after a FluidSynth render for reverb to ring
  --slide-engine {midi,string}
                        tab slides (/ \ s) and vibrato (~): midi = pitch-bend glide in the
                        SoundFont (bend range set to +-12); string = a plucked-string model that
                        glides (always used by the built-in synth)
  --check               only read the score and report bars, notes and problems
  --roll ROLL           with --check: also write a piano-roll PNG here for a vision check
  --mp4 MP4             also write an H.264+AAC MP4 whose piano-roll video lights each note, drum
                        and chord as it sounds (avclip.py)
  --title TITLE         title drawn on the --mp4 video
  --twice               determinism check: render the built-in synth twice and compare sha256
  --bpm BPM             tempo in quarter notes a minute (overrides the score's)
  --program PROGRAM     General MIDI instrument for every part: a number 0-127 or a name (flute,
                        guitar, piano)
  --transpose TRANSPOSE
                        semitones up (negative for down)
  --chords              play ABC chord symbols ("Am" "G7") as a block-chord part
  --tuning TUNING       tab tuning: guitar, dropd, dadgad, openg, bass, bass5, guitar7, ukulele,
                        or pitches low to high (E2,A2,D3,G3,B3,E4)
  --tab-step TAB_STEP   beats per tab column (default: the usual gap between notes is an eighth
                        note)
  --tune TUNE           which X: tune of a multi-tune ABC file (default the first)
  --root-chords         play every chord in root position (default: each chord after the first
                        takes the inversion nearest the last)
```

</details>

## spread

Expressive range over several scores (e.g. procwright seeds): notes, density, span, pitch classes, samey flag

<details><summary>Usage and options</summary>

```text
usage: mw.py spread [-h] [--bpm BPM] [--program PROGRAM] [--transpose TRANSPOSE] [--chords]
                    [--tuning TUNING] [--tab-step TAB_STEP] [--tune TUNE] [--root-chords]
                    scores [scores ...]

positional arguments:
  scores

options:
  -h, --help            show this help message and exit
  --bpm BPM             tempo in quarter notes a minute (overrides the score's)
  --program PROGRAM     General MIDI instrument for every part: a number 0-127 or a name (flute,
                        guitar, piano)
  --transpose TRANSPOSE
                        semitones up (negative for down)
  --chords              play ABC chord symbols ("Am" "G7") as a block-chord part
  --tuning TUNING       tab tuning: guitar, dropd, dadgad, openg, bass, bass5, guitar7, ukulele,
                        or pitches low to high (E2,A2,D3,G3,B3,E4)
  --tab-step TAB_STEP   beats per tab column (default: the usual gap between notes is an eighth
                        note)
  --tune TUNE           which X: tune of a multi-tune ABC file (default the first)
  --root-chords         play every chord in root position (default: each chord after the first
                        takes the inversion nearest the last)
```

</details>

## arrange

Short part list + chords -> a .mws score with preset parts (kick, shaker, pad, lead...)

<details><summary>Usage and options</summary>

```text
usage: mw.py arrange [-h] --parts PARTS [--chords CHORDS] [--bars BARS] [--bpm BPM]
                     [--meter METER] [--title TITLE] --out OUT

options:
  -h, --help       show this help message and exit
  --parts PARTS    comma list of presets: drums kick snare brush rim clap hat openhat shaker ride
                   tom; pitched pad lead bass keys piano strings harp bells flute pluck organ
  --chords CHORDS  one chord a bar, cycled, e.g. 'Am F C G'
  --bars BARS
  --bpm BPM
  --meter METER
  --title TITLE
  --out OUT        the .mws file to write
```

</details>

## notate

Convert between notations: ABC, MusicXML, MIDI, ASCII tab

<details><summary>Usage and options</summary>

```text
usage: mw.py notate [-h] --out OUT [--to {abc,musicxml,midi,tab}] [--grid {2,4}]
                    [--max-fret MAX_FRET] [--bpm BPM] [--program PROGRAM] [--transpose TRANSPOSE]
                    [--chords] [--tuning TUNING] [--tab-step TAB_STEP] [--tune TUNE]
                    [--root-chords]
                    score

positional arguments:
  score

options:
  -h, --help            show this help message and exit
  --out OUT             .abc, .musicxml, .mid or .txt (tab)
  --to {abc,musicxml,midi,tab}
  --grid {2,4}          steps a beat when snapping MIDI or tab to notation (4 = sixteenths)
  --max-fret MAX_FRET
  --bpm BPM             tempo in quarter notes a minute (overrides the score's)
  --program PROGRAM     General MIDI instrument for every part: a number 0-127 or a name (flute,
                        guitar, piano)
  --transpose TRANSPOSE
                        semitones up (negative for down)
  --chords              play ABC chord symbols ("Am" "G7") as a block-chord part
  --tuning TUNING       tab tuning: guitar, dropd, dadgad, openg, bass, bass5, guitar7, ukulele,
                        or pitches low to high (E2,A2,D3,G3,B3,E4)
  --tab-step TAB_STEP   beats per tab column (default: the usual gap between notes is an eighth
                        note)
  --tune TUNE           which X: tune of a multi-tune ABC file (default the first)
  --root-chords         play every chord in root position (default: each chord after the first
                        takes the inversion nearest the last)
```

</details>

## transcribe

Audio to notation: one instrument (librosa pyin) or polyphonic (basic- pitch) -> MIDI, ABC, MusicXML, tab

<details><summary>Usage and options</summary>

```text
usage: mw.py transcribe [-h] --out OUT [--to TO] [--engine {pyin,basic-pitch}] [--bpm BPM]
                        [--meter METER] [--lowest LOWEST] [--highest HIGHEST] [--gate GATE]
                        [--program PROGRAM] [--tuning TUNING] [--grid {2,4}]
                        audio

positional arguments:
  audio

options:
  -h, --help            show this help message and exit
  --out OUT             the MIDI file to write
  --to TO               also write these beside it, comma separated: abc,musicxml,tab
  --engine {pyin,basic-pitch}
  --bpm BPM             tempo to notate against (default: estimated)
  --meter METER         time signature for the notation, such as 4/4 or 3/4
  --lowest LOWEST       lowest note to keep, such as E2 for guitar or C4 for flute (narrower is
                        better)
  --highest HIGHEST     highest note to keep, such as A5 for a wooden flute
  --gate GATE           drop notes more than this many dB under the recording's loud passages
  --program PROGRAM     General MIDI instrument for the MIDI (default flute for pyin)
  --tuning TUNING       tuning for --to tab (default guitar)
  --grid {2,4}
```

</details>

## verdict

Record a listener's verdict on a take

<details><summary>Usage and options</summary>

```text
usage: mw.py verdict [-h] [--note NOTE] [--by BY] take {keep,reject,maybe}

positional arguments:
  take                 take file or take name
  {keep,reject,maybe}

options:
  -h, --help           show this help message and exit
  --note NOTE
  --by BY
```

</details>

## ledger

List takes, recipes and verdicts

<details><summary>Usage and options</summary>

```text
usage: mw.py ledger [-h] [dir]

positional arguments:
  dir

options:
  -h, --help  show this help message and exit
```

</details>

## slots

Sound slots with candidate takes: which a person picked, which wait; --ship copies picks to out/

<details><summary>Usage and options</summary>

```text
usage: mw.py slots [-h] [--ship] [dir]

positional arguments:
  dir

options:
  -h, --help  show this help message and exit
  --ship      copy each picked take to out/<slot>; fails while any slot waits
```

</details>

## note

Append to the studio notes

<details><summary>Usage and options</summary>

```text
usage: mw.py note [-h] [--source SOURCE] {idea,lesson,recipe,taste} text

positional arguments:
  {idea,lesson,recipe,taste}
  text

options:
  -h, --help            show this help message and exit
  --source SOURCE
```

</details>
