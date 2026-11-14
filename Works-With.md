# Works with

musicwright owns music: composing, generating, producing, game loops and scoring to picture. The plugins next to it own other parts of a soundtrack or project. They share files on disk (a cue list, `voices.json`, `sounds.json`, an askwright page) and never import each other, so each pairing is optional.

## sfxwright

- **The line between them:** notes, key or tempo stay here. Single hits and non-musical stingers go to sfxwright. The line was recorded on 2026-11-06 in both plugins.
- **What crosses:** sfxwright uses `mw.py seam` and `mw.py master` on its own loops and beds.
- **Why both:** a game needs music and effects that sit together. Splitting the work by ownership stops a stinger from being made twice in two styles.

## voicewright

voicewright owns a voice's identity record (`voices.json`, including a `singing` note). musicwright owns generating songs. When a character speaks and sings, the song is built from the same record, so the singer and the speaker stay one person.

## cinewright

cinewright plans the film and cuts it. `musicwright-score` takes the cut, spots the cues, picks a tempo so hits land on beats (bpm = 60 x beats / seconds), joins the movements and ducks them under dialogue. Sound design and dialogue stay with cinewright.

**Example:** a 90-second short is cut in cinewright. musicwright marks three hit points, renders two movements in different keys, joins them on the reveal and masters to the delivery loudness. cinewright drops the result under the picture.

## askwright

When takes need a human ear, they go on a blind, loudness-matched askwright page. Without matching, the louder take wins. If askwright is missing, `doctor` reports it and you get a labelled list of files instead.

## grindwright

On a long game or film, grindwright keeps the music lane open alongside art, code and writing, so the score gets built across the project rather than in the last week.

## madnesswright

For a Project Nexus scene, madnesswright-scenes writes a design one-pager, and musicwright-game builds the cue list from it instead of from genre defaults.

## everscout

The `ai-music` beat brings model news and distilled music books. Refreshes and new rules start from its leads.

## fractalwright

[fractalwright](https://github.com/m4bwav/fractalwright): musicwright's per-frame band levels and beats drive fractalwright's audio-reactive fractal visuals.
