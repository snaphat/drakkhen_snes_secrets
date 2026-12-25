[← Drakkhen index](../README.md)

# The guitars and punk head in the end credits

The beach scene in Osamu Tani’s "Inside Programmer" credit can change from one playthrough to the next.

## Extra guitars for fallen characters

A white guitar stands on a stone pedestal on the beach. The caption reads "The Thrash Metal!!" Up to five colored guitars can appear on the sand to the right of the pedestal.

Each party member with 0 HP when the credit appears adds one colored guitar, up to three.

In this example, three characters have 0 HP. The yellow, blue, and red guitars on the sand bring the total to four.

![A white guitar on the pedestal and three colored guitars on the sand](../images/staff-roll/four-guitars-three-fallen-characters.gif)

**ROM** The routine at `$08:AA93` counts party members with 0 HP and stores the count at `$7E9B1E`.

## The DRAKKHEN name trick

If the first character is named **DRAKKHEN**, all six guitars appear regardless of how many party members are alive. In the Japanese release, pressing **L** on the hiragana name entry screen switches to the Latin alphabet.

![A white guitar on the pedestal and five colored guitars on the sand](../images/staff-roll/drakkhen-six-guitars.gif)

**ROM** The routine at `$08:ABD1` compares the first character’s name with DRAKKHEN one letter at a time. If all eight letters match, the game replaces the count at `$7E9B1E` with `$FF`. That value passes the checks for the first three colored guitars and is the only value that makes the last two appear.

## The orange punk head

An orange punk head sometimes appears to the left of the guitar statue. After counting the guitars, the game makes a separate random check to decide whether to draw the head.

![The orange punk head at the left and the guitar statue beside it](../images/staff-roll/orange-punk-head.gif)

**ROM** At `$08:AAF6`, the game calls the random number generator at `$02:E57B`. The game draws the head if the number returned is a multiple of 32, including zero.

1. The generator reads the SNES video counters to capture the current scanline and the horizontal position along that line.
2. It adds the low bytes of the party’s X and Y coordinates, the facing direction, and the frame counter. Each addition includes the CPU’s carry bit, so an overflow adds one to the next sum.
3. It clears the carry bit and adds the horizontal screen position. If the sum exceeds 255, it keeps the low byte, clears the carry bit again, and adds the scanline.
4. It combines the low byte of the sum with the previous random number using XOR. Each bit is 1 where the two values differ and 0 where they match.
5. It squares that value, shifts the product right three bits, and saves the low byte as the new random number.

For example, an XOR result of 16 produces 32 after squaring and shifting, so the game draws the head. An XOR result of 17 produces 36, which fails the test because it is not divisible by 32.

Of the 256 possible XOR results, 28 make the head appear.

---

[Back to the index](../README.md)
