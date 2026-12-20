[Errors and Edge Cases](Errors-and-Edge-Cases) > monobass on opposite-phase lows

# monobass on opposite-phase lows

`monobass` sends the mid signal of the lows to both channels. Lows that are in exactly opposite phase in the two channels have no mid, so they disappear: the stand-in `wide.wav` lost its 55 Hz bass and 3.1 LU of loudness, and `low_correlation` became null ([Commands](Commands-monobass)). `mixcheck` flags such a file LOW-WIDE and MONO-LOSS and suggests `monobass`; listen to the result.
