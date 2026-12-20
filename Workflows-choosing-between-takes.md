[Workflows](Workflows) > Choosing between takes

# Choosing between takes

The agent cannot hear the takes, and a listener hears the louder of two copies as better, so the hub and produce skills hand over matched copies, not the raw takes. The steps, each with its output on [Commands](Commands):

1. Look and measure: `sheet --measure` on every take, then `mixcheck` (with `--lowest` when the brief names a solo instrument). The flags say what to listen for: BELOW-RANGE on a flute solo usually means a drone or bass under it ([mixcheck](Commands-mixcheck)).
2. Write matched copies: `preview <takes> --out <folder> --blind --seed <n>`. The listener opens the folder and ranks `take_A`, `take_B` and so on; the key stays beside the folder until the ranking is in ([preview](Commands-preview)). `--as phone` and `--as quiet` give the small-speaker and low-level checks.
3. Record the words: `verdict <take> keep|reject|maybe --note "<their words>"` for each take, by its real name from the key ([verdict](Commands-verdict)).
4. Change one knob on the kept seed and compare again on matched copies. The generate skill stops after three or four changes that no longer help.

For a layer over a kept take, `pulse` says whether the lead has a beat to lock to, `gen --task lego` renders the part, `duck --stem` makes it answer, and `answer` checks that it sits in the lead's rests ([Commands](Commands-gen-adding-a-part-to-a-kept-take)).
