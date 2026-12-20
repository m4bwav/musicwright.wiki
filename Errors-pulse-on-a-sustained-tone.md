[Errors and Edge Cases](Errors-and-Edge-Cases) > pulse on a sustained tone

# pulse on a sustained tone

0.1.1's `pulse` called `m1.wav`, a slowly swelling tone with no beat, "steady" at 120 bpm, with an `ioi_cv` of 3.39: the swell's small ripples counted as onsets. Since 0.1.2 it reports `onset_rise_db`, the median level rise over an onset, and says `none` with a `why` when that is under 1 dB. `m1.wav` reads 0.41 dB and `none`; the stand-in take's kick reads 6.46 dB and stays steady ([Commands](Commands-pulse)). 0.1.2 still printed the autocorrelation's best tempo beside `none` (120.0 for `m1.wav`, with a `grid_deviation` and `grid_chance`); since 0.1.3 those three fields are null when `pulse` is `none`, so a script cannot read a tempo that is not there.
