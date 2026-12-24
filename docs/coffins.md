[← Drakkhen index](../README.md)

# The eight coffin inscriptions

Eight stone coffins across four castles bear fragments of a prayer required to complete the DOS, Amiga, and FM Towns versions of Drakkhen. The SNES version retains the inscriptions but removes that requirement.

## The inscriptions by castle

Four castles contain two stone coffins each. The inscription on the left begins a line of the prayer, and the one on the right completes it. Examining a coffin with the eye icon reveals its inscription.

| Castle | SNES room | Coffin | SNES inscription | DOS inscription |
|---|:---:|---|---|---|
| Hordkhen | `19` | Left | <samp>THE ALMIGHTY...</samp> | <samp>ALMIGHTY...</samp> |
| Hordkhen | `19` | Right | <samp>...THE GODS.</samp> | <samp>...GOD.</samp> |
| Haaggkhen | `2B` | Left | <samp>OF LIFE AND DEATH...</samp> | <samp>SOURCE OF LIFE...</samp> |
| Haaggkhen | `2B` | Right | <samp>...THE SOURCE.</samp> | <samp>... AND DEATH.</samp> |
| Naakhtkha | `52` | Left | <samp>FROM YOUR HUMBLE..</samp> | <samp>FROM YOUR HUMBLE...</samp> |
| Naakhtkha | `52` | Right | <samp>...SERVANTS.</samp> | <samp>...SERVANTS.</samp> |
| Hazhulkhen | `A7` | Left | <samp>REMORSE...</samp> | <samp>ACCEPT ...</samp> |
| Hazhulkhen | `A7` | Right | <samp>...MUST BE ACCEPTED.</samp> | <samp>... THE REMORSE.</samp> |

| Hordkhen | Haaggkhen |
|:---:|:---:|
| ![Reading both coffins in Hordkhen's castle](../images/coffins/room-19-hordkhen-inscriptions.gif) | ![Reading both coffins in Haaggkhen's castle](../images/coffins/room-2b-haaggkhen-inscriptions.gif) |

| Naakhtkha | Hazhulkhen |
|:---:|:---:|
| ![Reading both coffins in Naakhtkha's castle](../images/coffins/room-52-naakhtkha-inscriptions.gif) | ![Reading both coffins in Hazhulkhen's castle](../images/coffins/room-a7-hazhulkhen-inscriptions.gif) |

**ROM** Each inscription has its own bit in `$7F006B`. Examining a coffin sets the corresponding bit. The room routines begin at `$0D:91C0` (`19`), `$0D:9874` (`2B`), `$0D:A63E` (`52`), and `$0D:BD46` (`A7`).

## The inscriptions and the ending

On the SNES, the party can finish the game after defeating Prince Hazhulkhen and collecting all eight gems, even if no one has examined a coffin.

The DOS, Amiga, and FM Towns versions require the party to collect all eight gems and read all eight inscriptions.

**ROM** In the DOS, Amiga, and FM Towns versions, all six castle scripts advance [story progress](roads-and-travelers.md#story-progress-and-dialogue) from 13 to 14 once all eight gem flags and all eight inscription flags are set. The ending requires progress 14.

The SNES version still records each inscription in `$7F006B` but omits the transition from 13 to 14. Defeating Prince Hazhulkhen sets story progress to 13 at `$0D:B751`. The ending check at `$00:CE78` requires story progress to equal 13 and all eight gem bits in `$7F006A` to be set.

## Repeatable experience in room `52`

The selected character gains 150 experience points each time they examine either coffin in Naakhtkha’s castle, including repeated readings of the same inscription.

**ROM** At `$0D:A63E`, using the eye icon on tile `11` or `25` displays the inscription and calls `$0D:BDFA` with reward number `$4B` or `$4C`. Both entries in the table at `$0D:BE14` hold 150 (`$0096`). The game adds the experience at `$1B:C644` before setting the coffin’s bit (`$10` or `$20`) in `$7F006B`. Neither branch checks for a previous reading.

## The clue about the eight spells

The wall inscription in room `4E` of Naakhtkha’s castle calls the eight fragments of the prayer “spells.” The DOS, Amiga, and English FM Towns texts call them “mystic stanzas.” The Japanese FM Towns text uses 魔法の詩 (“magic verse”). Reading the inscriptions teaches no spells in any of the four versions.

| Version | Wall inscription |
|---|---|
| SNES | <samp>SEEK THE 8 SPELLS HIDDEN IN THE HEART OF THE RIDDLES... CARVED INTO THE STONE COFFIN BURIED IN THE TOMBS BELOW.</samp> |
| DOS | <samp>Look for the mystic stanzas hidden in the heart of the riddles found in the catacombs where the wise men rest.</samp> |
| Amiga and FM Towns (English) | <samp>Look for the mystic stanzas hidden in the heart of the riddles and catacombs where the wise men rest.</samp> |
| FM Towns (Japanese) | <samp>謎の中心に隠された魔法の詩を捜せ。それは賢い男が眠る墓地の中。</samp> |

![The message about the 8 spells](../images/coffins/room-4e-eight-spells-clue.gif)

**ROM** The routine at `$0D:A536` displays the wall message when the selected character uses the eye icon on tile `14`. The routine for room `52` awards experience without changing the character’s spell list.

---

[Back to the index](../README.md)
