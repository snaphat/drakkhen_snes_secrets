# Drakkhen (SNES): Mechanics and Secrets

<p align="center">
  <a href="docs/moon-and-warp-flights.md#the-calico-cat-on-the-warp-flight"><img src="images/moon-and-warp-flights/calico-cat-water-warp.gif" width="384" alt="Calico cat"></a>
</p>

## Easter eggs

**[The full moon and warp flights](docs/moon-and-warp-flights.md)**<br>
Hidden animations triggered by controller inputs.

**[The guitars and punk head in the end credits](docs/staff-roll.md)**<br>
The effects of fallen party members, character names, and chance on the end credits.

## Overworld encounters

**[Roadside landmarks and travelers](docs/roads-and-travelers.md)**<br>
An annotated overworld map, encounter conditions, and dialogue from across the island.

**[The “I love you” recording](docs/i-love-you-recording.md)**<br>
How the SNES turns a single voice sample into the pink monster’s battle cry.

## Castle secrets

**[Floor switches and healing emblems](docs/floor-markings.md)**<br>
Floor markings that open passages, summon enemies, or restore HP.

**[The eight coffin inscriptions](docs/coffins.md)**<br>
Repeatable experience and the role of the inscriptions in different versions of the ending.

---

## Map coordinates and ROM notation

Overworld coordinates list the column first, then the row.

ROM references use the US release without a copier header (CRC32 `7DAE5C2A`). A dollar sign (`$`) marks a hexadecimal value. Room numbers use hexadecimal without the prefix.

| Notation | Meaning |
|---|---|
| `$00:B5AC` | The game checks the moon phase at address `B5AC` in ROM bank `00`. |
| File offset `$041500` | The cat’s graphics begin `$041500` bytes from the start of the ROM file. |
| `$7F0056` | Banks `7E` and `7F` hold working RAM. The game stores story progress at address `0056` in bank `7F`. |
