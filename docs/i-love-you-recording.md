[← Drakkhen index](../README.md)

# The "I love you" recording

The pink monster’s battle cry contains the words "I love you." The phrase is difficult to hear in battle but clear when the recording plays on its own.

## The pink monster’s battle cry

The pink monster appears in the western half of Fire, in columns 0–15 and rows 24–31.

During battle, the voice repeats at different pitches. The echo of one repetition carries into the next.

![The party encounters the pink monster at (15, 26) in the western desert](../images/monsters/pink-monster-western-fire.gif)

**ROM** The pink monster (`$08`) appears twice in the western Fire encounter list at `$00:D125`. The sound table at `$02:E71A` assigns it sound `$6F`. The entry at `$1D:F2B8` selects bank 5, track 8. The track plays six overlapping copies of the sample with echo in a repeating 16-note pattern. Some notes restart the sample before it ends.

## The isolated voice sample

The SNES stores all three words in a single compressed sample. The full phrase is clear when the sample plays on its own.

[Listen to "I love you" from the SNES ROM (uncompressed WAV)](../audio/monsters/i-love-you-snes.wav)

**ROM** All four SNES ROMs contain identical sample data at file offset `$0FADDD`. The SNES uses Bit Rate Reduction (BRR) to store 16 samples in each nine-byte block. The 282 blocks decode to 4,512 samples of 16-bit mono audio.

## The recording in other versions

The Amiga and FM Towns versions assign "I love you" to monster `$07`. The SNES recording most closely matches the Amiga sample. The English Atari ST version plays a laugh instead. The French Atari ST and DOS versions omit the voice.

**Game files** The FM Towns sound routine reads the offset at `$58` in `SND.CC4`, which points to the recording at `$030C86`. On Amiga, block 4 of `son.mc1` begins at `$048F6B` on disk 2. The English Atari ST sound sequence is in block 1 of `son.tc1`.

---

[Back to the index](../README.md)
