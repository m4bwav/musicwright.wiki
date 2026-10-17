`musicwright-compose` holds the musical thinking behind a piece: keys, modes and scales by mood, chord progressions, tempo by genre, form, motifs and how to develop them, instrument ranges and timbre words, the vocabulary music models respond to, and notes-first routes (MIDI, ABC, MusicXML, LilyPond, Strudel, DAW and MuseScore MCP servers). It runs no `mw.py` command of its own.

## When it starts

"what key sounds heroic", "chords for a sad cue", "write a motif", "make a MIDI", "describe this style for a prompt", "teach me music theory", "refresh musicwright-compose". Rendering audio from a caption is [generate](Musicwright-Generate).

## Three kinds of request

- A prompt or brief (the usual one): turn the user's words or a reference into caption vocabulary, a key, a tempo and a section plan, write them into the project's `brief.md` Decisions list, then hand over to generate.
- Notes: a motif, chord chart, MIDI file, score or live-code pattern.
- A question about music: answer from the tables, with one thing to listen for.

## From feeling to settings

| Step | Rule of thumb from `references/theory.md` |
|---|---|
| Mood to mode | wonder = Lydian (I-II), heroic = Mixolydian (I-bVII-IV-I), menace = Phrygian (i-bII), sad = vi-IV-I-V, epic = i-VI-III-VII |
| Use to tempo | ambient 60-80 bpm, card and strategy beds 80-110, combat 130-170 |
| Form | verse-chorus for songs, through-composed for film, A-B-A'-C for game loops (never one 8-bar loop) |
| Instruments | by register and colour, 3 to 5 focal parts at once |
| Words | genre + era/production + instruments + mood + vocal or "instrumental" + structure hint (`references/vocabulary.md`) |

A reference track or artist is translated into those descriptors. No living artist's name goes in a prompt; long-dead composers and historical styles are fine ("baroque", "in the manner of Debussy"). For world scales it names instruments and the scale, never a people or a sacred practice.

## Notes first

| Want | Format | Checked by |
|---|---|---|
| a melody to show or hum | ABC notation | abcjs or abc2midi; parse it back |
| a MIDI file for a DAW or game | MIDI via mido or pretty_midi | re-read and print bars and notes; FluidSynth to hear it |
| a printable score | MusicXML (music21) or LilyPond | render to PDF or PNG and look at the page |
| a looping pattern | Strudel or Sonic Pi code | a share link; the user presses play |
| the user's own DAW | a DAW MCP server (Ableton, REAPER, Logic) | read back the project after every write |

Everything written is parsed back and, when possible, rendered to audio or an image. A theme that must return across separate AI renders is kept as notes here, because captions do not reproduce a motif; use cover or repaint from one render instead.

Nothing is installed (MuseScore, LilyPond, FluidSynth, a DAW bridge) without saying what it is for.

Files: `skills/musicwright-compose/references/theory.md`, `vocabulary.md`, `symbolic.md`. Maintenance: tier `moderate` (next check due 2026-11-16); 6 eval cases, no run recorded.
