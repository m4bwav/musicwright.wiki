`musicwright-generate` is used whenever music audio should come from an AI model. It picks the model for the job and the licence, writes the caption and section tags, fishes with seeds, fixes harsh, boring or off-brief takes one knob at a time, and builds long pieces from movements. It runs `mw.py gen` from the hub's `scripts/` folder; the hub's take loop (sheet, report, verdict) applies to every render.

## When it starts

"generate music", "which music model", "ACE-Step settings", "write the caption", "it sounds harsh", "can I use Suno output commercially", "refresh musicwright-generate". Theory goes to [compose](Musicwright-Compose), finishing to [produce](Musicwright-Produce).

## Choosing the model

It checks `mw.py doctor`'s `recipes_runnable` first, then picks by job:

| Job | First choice |
|---|---|
| Instrumental, 30 s to 4 min | recipe `acestep-xl-sft` through ComfyUI (MIT) |
| Fast drafts, many seeds | recipe `acestep-rest` (ACE-Step 1.5 2B turbo through the REST server) |
| Cover, repaint a time range, extend, stems | ACE-Step REST tasks (not in ComfyUI core) |
| Song with sung lyrics | `acestep-xl-sft` with lyrics, `minimax-music3` as a second opinion |
| Lyrics-led song with an editable score | YuE2 (ComfyUI native; not measured on 16 GB) |
| Loops and SFX from licensed training data | Stable Audio 3 Small or Medium (no vocals) |
| Hosted, paid | Lyria 3.5 or ElevenLabs Music, after the cost is approved |
| Suno, Udio | manual only, never automated |

The four recipes `gen` can run, with their parameters and sources, are on [Recipes and loudness presets](Recipes-and-Loudness-Presets). Models, VRAM, licences and prices with dates are in `references/models.md`, `licences.md` and `hosted.md` (checked 2026-10-17).

## Writing the prompt (ACE-Step)

- The caption says what it sounds like: genre, era or production, 3 to 5 instruments, 2 to 3 mood words, "instrumental" or a vocal description, a structure hint.
- Tempo and key stay out of the caption: they go in `--bpm` and `--key`. Leave them out and `gen` still sends 90 bpm and C major to ACE-Step ([why](Errors-and-Edge-Cases#gen-and-tempo-and-key)).
- Sections say what happens over time: `--sections "Intro - breathy flute|Verse - melody|Outro - fading flute"` becomes bracketed lyrics; without sections the lyrics are `[Instrumental]`.
- Say what is there: "solo flute, unaccompanied" works better than "no drums".
- Noise textures (static, hiss, beeps) come out loud: qualify them or add them later.
- MiniMax Music 3 takes a three-heading caption instead (`references/minimax3.md`): Global Metadata, Vocal Details, and an Arrangement timeline. Pass it with `--caption-file`.

## Fish, then lock

Render 3 to 6 seeds of one caption, look and report, get a verdict, lock the best seed, then change one knob and re-render that seed. The cheat-sheet for ACE-Step XL:

| Problem | Change |
|---|---|
| harsh, brittle | cfg down (`--cfg 4`); the default recipe is already 4.5 |
| boring, static | better sections; LM temperature up (`--set '{"temperature":1.0}'`) |
| ignores the caption | LM cfg up (`--set '{"lm_cfg":3}'`) or recipe `acestep-xl-sft-classic` |
| mushy | `--shift 4` |
| sterile, stiff | `--shift 1.5` to `2` |
| wrong tempo or key | set `--bpm` and `--key` |
| goes quiet at the end | render 5 to 10 s longer, then trim with `edit` |

What each override changes in the graph is shown on [Commands](Commands#gen).

## Long pieces

One caption holds one colour. A cue that travels from dread to dawn is rendered as movements, each with its own caption, key and length a few seconds longer than its slot, then joined on the hit points with `mw.py join` ([Commands](Commands#join), [Workflows](Workflows#a-film-score-under-dialogue)).

## Rules

- Every take goes in the ledger (`gen` writes it).
- A recipe enters `recipes.json` only after a listener kept a take made with it.
- On a shared 16 GB GPU, one heavy job at a time; the REST server and ComfyUI's ACE-Step each hold 10 to 13 GB, so not both.
- Hosted APIs cost money: say the price and ask before the first paid call.

Files: `skills/musicwright-generate/references/` holds `models.md`, `acestep.md`, `minimax3.md`, `acestep-rest.md`, `hosted.md` and `licences.md`. Maintenance: tier `fast` (next check due 2026-10-31); 6 eval cases, no run recorded.
