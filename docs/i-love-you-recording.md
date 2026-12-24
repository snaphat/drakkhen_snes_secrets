[← Drakkhen index](../README.md)

# The “I love you” recording

The pink monster’s battle cry uses a recording of “I love you” that also appears in the FM Towns and Amiga versions. On the SNES, overlapping voices and echo make the words difficult to distinguish.

## The pink monster’s battle cry

The pink monster appears in the western half of Fire, in columns 0–15 and rows 24–31.

During battle, the voice repeats at different pitches. The echo of one repetition carries into the next.

![The party encounters the pink monster at (15, 26) in the western desert](../images/monsters/pink-monster-western-fire.gif)

**ROM** The pink monster (`$08`) appears twice in the western Fire encounter list at `$00:D125`. The sound table at `$02:E71A` assigns it sound `$6F`. The entry at `$1D:F2B8` selects bank 5, track 8. The track plays six overlapping copies of the sample with echo in a repeating 16-note pattern. Some notes restart the sample before it ends.

## The isolated voice sample

The SNES stores all three words in a single compressed sample. The full phrase is clear when the sample plays on its own.

[Listen to “I love you” from the SNES ROM (uncompressed WAV)](../audio/monsters/i-love-you-snes.wav)

**ROM** The sample begins at file offset `$0FADDD` in the US ROM. The SNES uses Bit Rate Reduction (BRR) to store 16 samples in each nine-byte block. The 282 blocks decode to 4,512 samples of 16-bit mono audio.

## The recording in other versions

The SNES, FM Towns, and Amiga versions use different encodings of the same voice sample. The SNES sample most closely matches the Amiga version. The DOS version omits the voice.

**Game files** The FM Towns recording is entry 21 in `SND.CC4`, counting from zero. The Amiga recording is in the compressed block at offset `$048F6B` on disk 2.

---

[Back to the index](../README.md)
