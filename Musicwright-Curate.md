`musicwright-curate` is the plugin's memory. It records a listener's verdict on a take, turns verdicts into a taste profile, saves lessons, dead ends and recipes that worked, promotes a judged recipe into `mw.py`'s recipes, and answers "what have I learned". It runs `mw.py verdict`, `note` and `ledger`.

## When it starts

"remember that I liked this", "I didn't like the drone", "note that cfg 7 sounds harsh", "what music have I made", "what do I like", "update my music notes", "add this to the music knowledge", "refresh musicwright-curate". Making music is the other skills.

## Two stores

- The studio (private, one per person): `MUSICWRIGHT_HOME`, default `~/.musicwright`. Verdicts, taste, lessons, recipes, ideas, host config. It can point at a private notes folder or vault so it is backed up with other notes.
- The plugin (shared, public): skill references, `recipes.json`, LEARNINGS and RESEARCH files. Only general knowledge goes there: no names, paths, projects or machines.

The files and their formats are on [The project contract and studio](The-Project-Contract-and-Studio#the-studio).

## Capture, as it happens

| Heard | Command |
|---|---|
| a verdict on a take ("keep 2", "too harsh") | `mw.py verdict <take> keep\|reject\|maybe --note "<their words>"` |
| a standing preference | `mw.py note taste "<in their words>" --source "<project or date>"` |
| a lesson or dead end | `mw.py note lesson "<what happened, the fix>"`, plus an L- entry in the owning skill's LEARNINGS.md when it is general |
| a recipe that produced a kept take | `mw.py note recipe "<recipe, caption, settings, seed>"`, then promote it |
| an idea for later | `mw.py note idea "<idea>"` |

It keeps the listener's own words: a paraphrase loses the detail that makes taste usable. Examples with output are on [Commands](Commands-verdict).

## Distil, promote, answer

- Taste: when `verdicts.jsonl` has new entries, it groups keeps against rejects by what differs (model, cfg, sampler, tempo, key, instruments, caption words, length) and rewrites the Profile section at the top of `taste.md`: 5 to 15 lines, each with its evidence, guesses marked as guesses. Since 0.1.1 `taste.md` also keeps a "Tired of" list: a tempo band, timbre, drum sound or section shape the listener has heard too often, with what to try instead (after DeSantis, *Making Music*). The other skills read both before writing a brief or a caption.
- Promote: a recipe kept twice or more (or once, explicitly praised) goes into the hub's `recipes.json` with a `source` naming the kind of run, not the person or project, and a CHANGELOG entry. A lesson that holds beyond one project goes to the owning skill's LEARNINGS.md.
- Answer from the record: `taste.md`, `lessons.md`, `recipes.md`, the verdicts and the project ledgers, with dates and paths, saying what is missing (takes nobody judged, recipes never tried).

## Rules

- Private stays private: names, paths, machines and other people's projects never go into the plugin's public files.
- Never invent a verdict; "unjudged" is a valid state, and `mw.py ledger` lists unjudged takes.
- Append verdicts and notes; only the Profile section and the "Tired of" list are rewritten.
- Since 0.1.1 `mw.py verdict` refuses a path that is neither a file nor a logged take, and records an unlogged file by its stem ([Commands](Commands-verdict)).

Files: `skills/musicwright-curate/references/studio.md`. Maintenance: tier `slow` (next check due 2027-02-14); 6 eval cases, one run recorded in `TESTS.md` (6/6 on 2026-10-17).
