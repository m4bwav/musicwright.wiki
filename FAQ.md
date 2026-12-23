Questions the README, the skills and the runs behind these pages raise, answered from the skills' references and those runs.

## Can the agent hear the music?

No. It reads numbers (`mw.py measure`: loudness, peaks, silences, clipping signs) and looks at a picture (`mw.py sheet`: a spectrogram and waveform per take). Since 0.1.1 it also reads `mw.py mixcheck` (band balance, peak-to-loudness, stereo and low-end width, a part below the instrument's range) and, with librosa, `mw.py analyze` (tuning and repetition). Those rule takes out: a render that went quiet, a drone under a solo, drums in an ambient bed, clipping, a layer out of tune with the lead. Only a listener says a take is good, and the skills tell the agent to say plainly that it has not heard the takes and never to write that one sounds good. Your verdict, in your words, goes into the ledger and your studio ([the hub](Musicwright-Hub)).

## What do I need to generate music locally?

ComfyUI with the ACE-Step 1.5 XL weights (or MiniMax Music 3), or the ACE-Step REST server. The recipes record ACE-Step XL peaking at about 12.9 GB of VRAM on a 16 GB card, and the REST server's 2B turbo model at about 10.4 GB, so the two should not run at once on one 16 GB card. `mw.py doctor` lists the music models each host has and the recipes that can run ([Getting started](Getting-Started#first-commands)). Without a GPU, the finishing and checking commands (`measure`, `sheet`, `mixcheck`, `compare`, `preview`, `master`, `edit`, `join`, `loop`, `seam`, `duck`, `mix`, `monobass`) and the notation commands still work on audio and scores from anywhere, and hosted models (Lyria, ElevenLabs Music) are an option you pay for.

## Who owns music made with these models?

The generate skill's `references/licences.md` (checked 2026-10-17, not legal advice) summarises it. The US Copyright Office's position (Part 2, 2025-01-29) is that purely AI-generated material is not protectable and prompts alone are not authorship; human selection, arrangement and changes can be. So "you own the output" in a model licence is a contract term with the vendor. Per model: ACE-Step 1.5 is MIT; MiniMax Music 3 is free for commercial use under USD 20M yearly revenue with "MiniMax-Music3" shown in the product and AI output disclosed; YuE2 lets individuals sell outputs while companies need a licence; Stable Audio 3 is free under USD 1M revenue; MusicGen is non-commercial. The ledger documents the human part: which takes you chose, and what you changed.

## Do I have to disclose AI music?

On the platforms `licences.md` covers: Steam's Content Survey covers AI-made sound that ships with a game; YouTube asks for disclosure of realistic AI content, including AI music that is the focus of a video; Spotify supports DDEX AI credits; the EU AI Act's Article 50 disclosure duties apply from 2026-08-02. `music.json` has a `disclosure` field for the line, and the file has templates for a game store and a video description ([the contract](The-Project-Contract-and-Studio#musicjson)).

## Can musicwright drive Suno or Udio?

Not through musicwright's automation. Suno has no public API, so the skills never automate it; paid tiers get rights within a monthly download cap (Pro 20, Premier 60 a month), remixes are non-commercial and the free tier is for personal use. Udio downloads have been disabled since 2025-10-29 (both as of the generate skill's `references/hosted.md`, checked 2026-10-17). A track you made there yourself is audio to finish: measure, trim, master ([Workflows](Workflows-finishing-a-download)). Keep which plan made it and the date in the project's ledger or brief.

## How do I play a loop in Unity?

Cut it with `mw.py loop` ([Commands](Commands-loop)), import the WAV and set Loop on the AudioSource. For an intro that runs into its loop, add `--intro-from` ([example](Commands-loop#an-intro-in-the-same-file)): Unity reads the loop points in the WAV, plays the intro once and repeats the rest. It ignores the `LOOPSTART` and `LOOPLENGTH` tags of an OGG. Test it in the build you ship: the game skill's `references/unity.md` lists the cases where Unity handled loop points differently. Two AudioSources work everywhere; schedule the second to start when the first ends:

<!-- snippets: skip (from the game skill's references/unity.md; not compiled for this wiki) -->
```csharp
// two AudioSources: intro (loop off) and body (loop on)
double t = AudioSettings.dspTime + 0.2;               // schedule ~100-200 ms ahead
intro.PlayScheduled(t);
body.PlayScheduled(t + (double)intro.clip.samples / intro.clip.frequency);
```

Import long music as Streaming with Vorbis compression; short loops and stingers as Compressed In Memory. The same file notes a past WebGL loop playback bug, so test loops in a WebGL build if you ship one. The snippet was not run in Unity for this wiki.

## Why does my loop click?

The usual causes, from the game and produce skills: an MP3 in the chain (encoder padding adds silence: +1,728 samples when the gapless tag is missing), a fade or silence inside the loop file, or a cut that is not crossfaded. `mw.py loop` crossfades the audio after the loop's end into its head, and `mw.py seam` scores any file's loop point ([Commands](Commands-seam)). A high `level_jump_db` on a loop that starts on a drum hit is usually the hit itself ([Errors](Errors-seam-on-a-downbeat)).

## Why did analyze give half my tempo?

Beat trackers often return half or double the tempo; `analyze` says so in its `note`. On the 96 bpm stand-in it returned 47.85 ([Commands](Commands-analyze)). Key estimates on modal or pentatonic music often name the relative major or minor. Set `--bpm` and `--key` from the brief when you know them, and use `analyze` on audio you did not make.

## Why does the louder take always win?

A listener hears the louder of two copies as better, even by a fraction of a dB (the produce skill cites Oltheten, *Mixing With Impact* 5.3). `mw.py preview` writes copies at one loudness, and `--blind` hides which take is which until the listener has ranked them ([Workflows](Workflows-choosing-between-takes)). The owner's own listening checks for 0.1.1 were made this way.

## Two layers sound out of tune. Can it tell?

`mw.py analyze lead.flac layer.flac` (librosa) reports each file's tuning against A440 and each later file's `cents_from_first`, and flags a gap over 30 cents (TUNING-GAP). The line was 15 cents until a listener heard a layer 27.6 cents off as in tune; where a gap becomes audible above 30 is untested ([Commands](Commands-analyze)).

## Can it play my guitar tab or write down a melody?

Yes, as sketches. `mw.py render` plays ABC, ASCII tab, MusicXML or MIDI (FluidSynth with a SoundFont when installed, otherwise a built-in synth), `notate` converts between them, and `transcribe` turns a recording into notes. Tabs carry no rhythm, so give the tempo and check the step `render` chose. In this wiki's run, a transcription of a rendered tune got the pitches and key right and split most notes in two, so treat it as a draft ([Commands](Commands-transcribe)). Guitar Pro files are not read; export MusicXML from MuseScore or TuxGuitar (from the project's handoff notes).

## Can I ask for music "in the style of" an artist?

The skills never put a living artist's, band's or composer's name in a prompt, caption, recipe or example, even where a model allows it. They describe the style instead: instruments, tempo, era and production. Long-dead composers and historical styles are fine ("baroque"). They also never upload someone else's recording as a reference unless you say you hold the rights.

## Does it work with GitHub Copilot, Cursor or Codex?

The README says the skills were written for Claude Code, GitHub Copilot, Cursor and Codex, and the plain-skills install links them into any agent's skills folder ([Getting started](Getting-Started#as-plain-skills-for-any-agent)). `mw.py` is a normal command-line program and does not depend on the agent. Only Claude Code's plugin validation was run for this wiki; the other agents were not tested.

## What does "evergreen" mean here?

Each skill keeps its own research notes with dates and a schedule for checking them again (`evergreen.json`: a tier and a `next_due` date), plus a changelog, lessons learned and an eval suite. Models, prices, licences and loudness targets change monthly, so the skills say when their facts are due for a check. The [evergreen protocol](https://github.com/m4bwav/evergreen-protocol) plugin runs those checks; the skills work without it.

## Does anything leave my machine?

`mw.py` talks to the network only for `gen` and `doctor`, and only to the ComfyUI hosts and ACE-Step server you configure (localhost by default). Hosted APIs are called only when you ask and approve. Verdicts and taste notes stay in your studio folder. The README's Privacy section says the same.

## Will it disturb other jobs on a shared GPU?

The skills tell the agent to run one GPU-heavy job at a time, queue behind other jobs (`doctor` and `gen` report the queue) and never cancel someone else's job. `gen` only submits and polls; it never cancels anything. The REST server's base model for `acestep-rest-lego` peaked at 7.5 GB, per its recipe.
