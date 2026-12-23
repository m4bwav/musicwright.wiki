[Errors and Edge Cases](Errors-and-Edge-Cases) > duck length and mix

# duck length and mix

- Since 0.1.1 an audio output keeps the music's length: the 46-second score ducked under the 20-second dialogue file came out 46 seconds long (0.1.0 cut it to 20 without a warning). A video output still ends with the video: 20 seconds for the 20-second stand-in cut ([Commands](Commands-duck)).
- Without `--stem` the output is the ducked music mixed with the `--under` audio. `--stem` writes the ducked music alone, at its own length. The result's `returns` field says which you got.
- The video is remuxed only when `--under` has a video stream and `--out` ends in `.mp4`, `.mov`, `.mkv`, `.m4v` or `.webm`; otherwise the output is audio in the format of `--out`.
