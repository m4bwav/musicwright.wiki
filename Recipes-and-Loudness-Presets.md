`mw.py` reads two data files in the hub's `references/` folder: `recipes.json` (named generation settings for `gen`) and `loudness.json` (delivery targets for `master`). Both carry a source for every number. The repository's rule (AGENTS.md): a recipe is added only after a listener kept a take made with it, and a loudness number changes only with a source.

## Generation recipes

| Recipe | Route | Model and licence | Use | Key settings | Timing noted in the file |
|---|---|---|---|---|---|
| `acestep-xl-sft` (default) | ComfyUI | ACE-Step 1.5 XL SFT (MIT) | instrumentals from 30 s to 4 min: game beds, themes, solos, film movements | cfg 4.5, 50 steps, `er_sde` / `linear_quadratic`, shift 3, 1.7B planner, LM cfg 2, temperature 0.85, top-p 0.9 | about 80 to 100 s per 180 s track on a 16 GB card once loaded; peaks about 12.9 GB VRAM |
| `acestep-xl-sft-classic` | ComfyUI | ACE-Step 1.5 XL SFT (MIT) | the ComfyUI template's defaults: firmer adherence, harsher top end; try when 4.5 drifts off the caption | cfg 7, 50 steps, `euler` / `simple`, shift 3, 4B planner | 10-minute tracks in about 9.5 to 10 minutes on a 16 GB card |
| `acestep-xl-sft-pack` (new in 0.1.13) | ComfyUI, with the optional ComfyUI-AceStep_SFT nodes (MIT) | ACE-Step 1.5 XL SFT (MIT) | calm or combat instrumentals when the pack is installed, a second opinion, or when `acestep-xl-sft` fades out before the asked length; text to music only | cfg 7, 50 steps, `jkass_quality` / `ace_step`, shift 3 | not noted |
| `minimax-music3` | ComfyUI | MiniMax Music 3 (MiniMax-Music3 Community License: free commercial use under USD 20M yearly revenue, show "MiniMax-Music3" in the product, disclose AI output) | a second opinion for songs and long instrumentals | cfg 1.7, 30 steps, `euler` / `simple`, LM cfg 2, top-k 50, duration padded x1.2, at most 340 s | 3 to 7 min per take; takes came back shorter than asked (98 to 170 s for 180 to 195 s); one 240 s request hung over an hour |
| `acestep-xl-base` (new in 0.1.7) | ComfyUI | ACE-Step 1.5 XL base (MIT) | extract one part inside ComfyUI: `--task extract --track drums`; the only 1.5 checkpoint trained for extract | cfg 7, 50 steps, `er_sde` / `linear_quadratic`, shift 3, 1.7B planner, LM cfg 2, temperature 0.85, top-p 0.9 | untested |
| `stable-audio3-medium` (new in 0.1.8) | ComfyUI | Stable Audio 3 Medium (Stability Community Licence: free under USD 1M revenue, you own outputs) | very fast instrumental drafts and beds, no vocals; tempo and key go in the caption | cfg 1, 8 steps, `lcm` / `simple` | 60 s in 9 s on a 16 GB card, exactly the asked length |
| `yue2-3b-int8` (new in 0.1.8) | ComfyUI | YuE2-3B int8 (CC BY-NC 4.0 weights plus creator permission: individuals may sell outputs, companies need a licence) | lyrics-led songs with a saved ABC plan; needs lyrics or sections, the caption is the style | cfg 1, 32 steps, `dpm_2` / `sgm_uniform` | 90 s asked, 78 s returned in 33 s, about 8.5 GB; peaks reached +0.1 dBTP, so master before use |
| `acestep-rest` | ACE-Step REST server | ACE-Step 1.5 2B turbo with the 5Hz LM planner (MIT) | fast drafts, and the source tasks without custom nodes (cover, repaint, extend, extract) | WAV, `thinking` on | a 60 s take in about 22 s warm, 120 s in 31 s; the first request after a server start loads models for about 2.5 min |
| `acestep-rest-lego` (new in 0.1.1) | ACE-Step REST server | ACE-Step 1.5 2B base (MIT); start the server with `ACESTEP_CONFIG_PATH=acestep-v15-base` | add one part to a kept take: `--task lego --src LEAD --track woodwinds` | WAV, `thinking` off; `mw.py` sends 50 steps and `dcw_enabled` false | 16 to 25 s per 60 s take on a 16 GB card, peak 7.5 GB |

Where the numbers came from, as each recipe's `source` says:

- `acestep-xl-sft`: listener-approved batches in 2026-08 (bright melodic electronica with flute leads). cfg 7 sounded harsh to that listener and cfg 4.5 did not. The 1.7B planner fits beside the 10 GB model on a 16 GB card far better than the 4B one.
- `acestep-xl-sft-classic`: ComfyUI's ACE-Step 1.5 XL template, used for long-form and short film cues from 2026-08 to 2026-10.
- `acestep-xl-sft-pack`: one listener preferred it blind on two seeds of one caption on 2026-11-06, then on calm and combat in a wider blind test the same day. It stays off the default.
- `minimax-music3`: ComfyUI's `audio_minimax_music_3` template, from an album attempt in 2026-08. A listener kept a pair of takes on 2026-11-03, singling out no seed; ask for about 1.4 times the length you need.
- `acestep-xl-base`: the Comfy-Org ACE-Step 1.5 split files, with extract nodes vendored from ComfyUI_RyanOnTheInside at 52daf66 (MIT). A listener rated drums and vocals extracted from one punk mix as mostly that part alone on 2026-11-03 (seed 4002).
- `stable-audio3-medium`: ComfyUI's bundled template; a listener kept one take, a calm ambient space theme, on 2026-11-03 (seed 3301).
- `yue2-3b-int8`: ComfyUI's bundled template; a listener kept one take, a folk ballad with lyrics, on 2026-11-03 (seed 3401).
- `acestep-rest`: measured on 2026-09-12 and 2026-10-12 on a 16 GB RTX 5060 Ti.
- `acestep-rest-lego`: kept by a listener on 2026-10-18: a second, jazzier flute (seed 8101, 50 steps, DCW off) over a free-time solo flute. Both the plain mix and the mix with the part ducked under the lead were kept, the ducked one best.

The README lists the MiniMax Music 3 timings among the things not yet verified, and the project's handoff notes list the MiniMax and REST recipes, and REST cover, repaint and extract, as not yet run through `mw.py gen` on real hardware.

### Overriding a recipe

On the ComfyUI recipes, `--cfg`, `--steps`, `--sampler`, `--scheduler` and `--shift` replace those settings, `--planner` replaces the ACE-Step planner file (`clip2`), and `--set '{"key": value}'` replaces any parameter by name, for example `{"temperature":1.0}` or `{"lm_cfg":3}`. A named option beats the same key in `--set`. The merged settings are printed as `params` and stored with every take in the ledger. Since 0.1.1 the REST recipes take `--cfg` (as `guidance_scale`), `--steps` (`inference_steps`), `--shift` and `--set` (merged into the payload), and list `--sampler`, `--scheduler` and `--planner` as `ignored`. [Commands](Commands#gen) shows each override in a dry-run graph.

## Loudness presets

| Preset | LUFS | True peak (dBTP) | Note in `loudness.json` |
|---|---|---|---|
| `streaming` | -14 | -1.0 | Spotify normalises to -14 LUFS; keep the true peak below -1 dBTP (-2 if the master is louder than -14). YouTube turns loud tracks down to about -14. |
| `apple` | -16 | -1.0 | Apple Sound Check at about -16 LUFS (secondary sources); AES TD1008 also suggests -16 for music streams. |
| `web-video` | -16 | -1.5 | a music bed or score under web video; one level for every cue in a film. |
| `game-music` | -18 | -1.0 | music assets for a game, mastered consistently below the full mix; balance in the engine mixer. |
| `game-console-mix` | -24 | -1.0 | Sony ASWG / IESD whole-mix target (±2 LU over a long capture), for the final game mix, not a single music file. |
| `game-mobile-mix` | -18 | -1.0 | handheld and mobile whole-mix target; sources disagree (-18 or -16). |
| `broadcast` | -23 | -1.0 | EBU R128 v5.0 (Nov 2023): -23 LUFS ±0.5 LU. |
| `broadcast-us` | -24 | -2.0 | ATSC A/85: -24 LKFS ±2. |

Since 0.1.1 each preset also has an `lra_hint`, advice in words on how much loudness range suits the destination (after Oltheten, *Mixing With Impact*), which `master` prints:

| Preset | `lra_hint` |
|---|---|
| `streaming`, `apple` | wide is fine: normalisation turns loud masters down, so dynamics cost nothing here |
| `web-video` | narrow: phones and laptops under speech; keep sections within a few LU of each other |
| `game-music` | narrow for beds heard for minutes under sound effects; let one-shot cues swell |
| `game-console-mix` | the whole mix: living-room playback allows more range than handhelds |
| `game-mobile-mix` | the whole mix: narrow, for small speakers and noisy places |
| `broadcast`, `broadcast-us` | moderate: narrower than cinema, wider than phones |

The file says the targets were checked on 2026-10-17 (musicwright-produce RESEARCH.md, R-213). Game targets apply to the whole game mix: master every music asset of one game to one level and balance against sound effects in the engine.

`new` picks a default preset from the project's use: `game-music` for `game-loop` and `game-cue`, `web-video` for `film-cue`, `streaming` for `listening` and `song`. `master` defaults to `streaming`. `--lufs` and `--tp` override a preset's numbers (with no `--preset`, the result is named `custom`), `--lra` (default 11) sets loudnorm's loudness-range target, and `--peak` skips the presets for a gain-only pre-master. Results on a real file are on [Commands](Commands#master); the "dynamic" fallback is on [Errors and edge cases](Errors-and-Edge-Cases#master-says-dynamic).
