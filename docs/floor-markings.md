[← Drakkhen index](../README.md)

# Floor switches and healing emblems

The effects of the grilles and emblems on castle floors vary from room to room. Some markings have no effect at all.

## Floor markings by castle

Stepping on a marking has an effect in six of the fourteen rooms. Seven rooms ignore the markings entirely. Room `92` checks for a magician on the emblem but gives no reward.

| Castle | Room | Marking | Effect |
|---|:---:|---|---|
| Hordkhen | [`01`](#the-dragons-head-handle) | Two circles with four small shapes around each | Both emblems must be active to turn the handle |
| Hordkhen | `08` | Circle with four small shapes around it | None |
| Hordkhen | [`14`](#the-door-to-the-coffins) | Grille | Opens the front right exit of room `18` |
| Hordkhen | [`17`](#the-scorpion-grille) | Grille | Triggers repeated scorpion attacks |
| Hordkhen | [`1A`](#the-healing-emblem-and-the-four-coffins) | Star in a circle | Restores 10 HP per update until the sixth warrior appears |
| Haaggkhen | [`24`](#the-priest-and-the-stonehenge-clue) | Star in a circle | Restores 0–15 HP to a priest |
| Haaggkhen | `2C` | Grille | None |
| Naakhtkha | `3A` | Star in a circle | None |
| Naakhtkha | `45` | Grille | None |
| Naakhtkha | `53` | Two circles with four small shapes around each | None |
| Naakhtkha | `54` | Grille | None |
| Haaggkha | `69` | Grille | None |
| Haaggkha | [`71`](#healing-in-haaggkhas-castle) | Star in a circle | Restores 1 HP per update |
| Hazhulkhen | [`92`](#the-missing-magicians-reward) | Star in a circle | Checks for a magician but awards no items |

The seven inactive markings include circular emblems, grilles, and a star.

| Room `08` | Room `53` |
|:---:|:---:|
| ![The emblem in front of the stairs in room 08](../images/floor-markings/room-08-stairway-emblem.png) | ![The two emblems on the left and right of room 53](../images/floor-markings/room-53-twin-emblems.png) |

| Room `2C` | Room `45` |
|:---:|:---:|
| ![The grille in front of the doorway in room 2C](../images/floor-markings/room-2c-doorway-grille.png) | ![The grille below the tapestry in room 45](../images/floor-markings/room-45-tapestry-grille.png) |

| Room `54` | Room `69` |
|:---:|:---:|
| ![The grille at the front of room 54](../images/floor-markings/room-54-front-grille.png) | ![The grille in the middle of room 69](../images/floor-markings/room-69-center-grille.png) |

| Room `3A` |
|:---:|
| ![The emblem in front of the curtain in room 3A](../images/floor-markings/room-3a-curtain-emblem.png) |

**ROM** At `$0D:804E`, the game stores the selected character’s floor tile at `$7F0049`. Rooms `01`, `14`, `17`, `1A`, `24`, `71`, and `92` check that value against the position of a marking.

* Room `08` (`$0D:8B28`) checks tiles along the back wall when the eye or pointing hand icon is selected. The emblem lies outside those tiles.
* The routines for rooms `2C` (`$0D:9904`), `3A` (`$0D:9DCA`), `53` (`$0D:A67F`), and `54` (`$0D:A6C8`) never read the character’s tile.
* The routines for rooms `45` (`$0D:A10F`) and `69` (`$0D:AEB6`) each contain a single return instruction.

## The dragon’s-head handle

Turning the dragon’s-head handle in room `01` opens the passage between rooms `10` and `16`. The two floor emblems become active once the Lizardman Champion is defeated. Until then, the champion appears on each visit.

Stepping on both emblems enables the pointing hand to turn the handle. Examining the pedestal with the eye icon reveals the instructions, but the handle works without reading them.

The emblems themselves give different clues. The left one mentions a blue elixir in a god’s stomach, and the right one mentions drinking from a holy fountain.

![The elixir and fountain messages, followed by the discovery and use of the handle](../images/floor-markings/room-01-dragon-head-handle.gif)

| Before turning the handle | After turning the handle |
|:---:|:---:|
| ![The character stops at the front of room 10](../images/floor-markings/room-10-passage-closed.gif) | ![The character walks out of room 10 into room 16](../images/floor-markings/room-10-passage-open.gif) |

**ROM** The room routine at `$0D:8677` skips the floor checks while an enemy is present. Each mark sets a separate flag. With both flags set, the handle opens the passage at `$0D:87B7`. The messages begin at `$0D:E6AB`, `$0D:E6EA`, and `$0D:E75D`.

## The door to the coffins

The grille in room `14` opens the front right exit of room `18`, which leads to [Hordkhen’s two coffins](coffins.md) in room `19`. The message confirms that a door has opened without identifying its location.

![Stepping on the grille and the message about a door](../images/floor-markings/room-14-door-switch.gif)

| Before stepping on the grille | After stepping on the grille |
|:---:|:---:|
| ![The character stops at the front of room 18](../images/floor-markings/room-18-coffin-passage-closed.gif) | ![The character walks out of room 18 into the coffin room](../images/floor-markings/room-18-coffin-passage-open.gif) |

**ROM** The routine at `$0D:8FF4` checks the selected character’s tile. Stepping on the grille activates the code at `$0D:903A` that opens the passage in both directions.

## The scorpion grille

Stepping on the grille in room `17` triggers repeated scorpion attacks. Moving off the grille doesn’t stop them. Only one scorpion appears at a time, always at the left doorway. Each is one level higher than the previous one.

![A character on the grille, then the scorpion at the doorway on the left](../images/floor-markings/room-17-scorpion-grille.gif)

**ROM** The grille sets a flag at `$7F1618`. Entering a castle clears it, but moving between rooms leaves it set. The room routine at `$0D:90FD` uses a timer to space out the attacks.

The timer at `$7F0001` counts down once per room update, about 44 times a second during combat. At zero, the game checks three conditions. The grille must be active, no enemy can be present, and the selected character’s status byte must be zero (`$7EA0F6` for the first character, with `$100` bytes between characters).

* If all three conditions hold, the game adds a scorpion and sets the timer to a random byte. It then subtracts one, so a value of zero becomes 255.
* If any condition fails, the timer drops from zero to 255. The next check occurs about six seconds later.

## The healing emblem and the four coffins

The star in room `1A` of Hordkhen’s castle restores HP until the sixth Lizardman Warrior appears. The first warrior appears on entry. The other five appear one at a time, each one level higher than the last. The emblem remains inactive after the fight, even on later visits.

In all four SNES releases, a framed message in room `0D` describes a landmark missing from the healing room (`1A`).

> AT THE CROSS OF THE FOUR COFFINS THE TOTAL ENERGY WILL BE RETURNED.

In the Atari ST, Amiga, DOS, and FM Towns versions, four coffins surround the star. The DOS hint book calls this room "Warrior Regenerator." Standing on the star restores 10 HP per check, up to maximum HP.

| The clue in room `0D` | Healing from 7 to 43 HP in room `1A` |
|:---:|:---:|
| ![The message about the cross of the four coffins](../images/floor-markings/room-0d-four-coffins-clue.gif) | ![The first character's HP number rising to 43](../images/floor-markings/room-1a-rapid-healing.gif) |

**ROM** The routine at `$0D:8D61` displays the clue. At `$0D:920A`, the game checks whether the character stands on tile `2E` and restores 10 HP per update, up to maximum HP. The game checks the emblem about 42 times per second, including the update that summons the sixth warrior. On subsequent updates the encounter counter is 7, so the routine returns before the healing check.

The computer versions check for position marker `$12` and call the healing routine with a value of 10.

## The priest and the Stonehenge clue

Only priests recover HP on the star in room `24` of Haaggkhen’s castle. The wall inscription mentions chanting a spell at the center of Stonehenge, but standing on the star is enough.

The eye icon reveals the inscription. In the European English release, a text bug makes every inscription and message in Haaggkhen’s castle unreadable. The star still restores HP to priests.

In the example below, the second character is a priest whose HP rises from 8 to 16 and later from 20 to 35.

![Reading the words on the wall](../images/floor-markings/room-24-stonehenge-clue.gif)

![The priest on the emblem and the message about recovered health](../images/floor-markings/room-24-priest-healing.gif)

**ROM** The routine at `$0D:9593` increments a counter whether the selected character stands on the emblem or elsewhere. Once the counter reaches 50, standing on the emblem resets it. For a priest, the game also restores 0–15 HP and displays a message. The count resumes when the message closes. A priest who stays on the emblem can recover HP every 50 updates, about 1.2 seconds of active play.

## Healing in Haaggkha’s castle

The star in room `71` restores HP more slowly than the one in room `1A`. It remains active regardless of how many battles the party fights.

In this example, the first character’s HP rises from 5 to 43.

![The first character's HP number climbing to 43](../images/floor-markings/room-71-slow-healing.gif)

**ROM** The routine at `$0D:B1A1` restores 1 HP per update while the selected character stands on the emblem, up to maximum HP. The game updates the room about 31 times per second.

## The missing magician’s reward

The emblem on the rug in front of the door in room `92` of Hazhulkhen’s castle gives no items in any of the four SNES releases. The room still checks whether a magician stands on the emblem in full daylight.

In the Atari ST, Amiga, DOS, and FM Towns versions, a magician who stands on the emblem in full daylight can receive three items. The game chooses between a dagger and a weapon called "drags" for the first item, a cuirass and a greave for the second, and a greave and a pair of shoes for the third.

![The emblem on the rug in front of the door in room 92](../images/floor-markings/room-92-magician-emblem.png)

**ROM** At `$0D:B831`, the room checks the marked tile, the character’s class, a one-time flag, and the time of day at `$7E0291`. The day has nine periods. Full daylight (period 0) lasts about 97 seconds. The clock runs only outdoors, so the time of entry determines whether the check passes. The first qualifying update clears `$7F0024` and resets `$7F0064`. The routine never adds an item to the inventory.

---

[Back to the index](../README.md)
