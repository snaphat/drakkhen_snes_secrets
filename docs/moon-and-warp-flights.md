[← Drakkhen index](../README.md)

# The full moon and warp flights

Holding **X and Y** together can reveal a smile on the full moon. Holding **Select** as the party enters a Water warp can make a calico cat run across the screen during the flight.

## The smiling full moon

A smiley face can appear on the full moon if **X and Y** are held together as dusk turns to night.

If the full moon is already visible, the smile can still appear. The game checks **X and Y** again the next time the clock advances to a new part of the night.

| Full moon | Smiling moon |
|:---:|:---:|
| ![The normal full moon](../images/moon-and-warp-flights/full-moon.png) | ![The full moon with a smiling face](../images/moon-and-warp-flights/smiling-full-moon.png) |

**ROM** When the time of day changes, the game checks the moon phase at `$00:B5AC`. Only phase zero, the full moon, reaches the button check at `$00:B667`. If both X and Y are held, the game loads the smiling face from `$00:BBA7` instead of the normal full moon at the start of the graphics table, `$00:BAB7`.

## The calico cat on the warp flight

A calico cat runs along the bottom of the screen if **Select** is held when the party enters the Water warp at (0, 11) or (31, 11). The cat runs in the direction of travel. The other two routes, Earth and Air ↔ Fire, never show the cat.

**Select** normally opens the map, but it can be held during a flight without opening it. The game checks for the cat only as the party enters the warp. If the flight has already started, keeping **Select** held through landing and reentering the warp makes the cat appear on the next flight.

![A calico cat running from right to left along the bottom of the screen during a flight](../images/moon-and-warp-flights/calico-cat-water-warp.gif)

**ROM** At `$00:ACEC`, the game checks for **Select** only if the party is on row 11. Entering from the west with **Select** held starts the cat just beyond the left edge of the screen. Entering from the east starts it beyond the right edge. The routine at `$00:D023` moves the cat one pixel per update toward the opposite edge. The cat’s graphics start at file offset `$041500`.

---

[Back to the index](../README.md)
