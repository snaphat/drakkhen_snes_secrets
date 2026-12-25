[← Drakkhen index](../README.md)

# The eight coffin inscriptions

Eight stone coffins across four castles bear fragments of a prayer required to complete the Atari ST, Amiga, DOS, and FM Towns versions of Drakkhen. The SNES version retains the inscriptions but removes that requirement.

## The inscriptions by castle

Four castles contain two stone coffins each. The inscription on the left begins a line of the prayer, and the one on the right completes it. The eye icon reveals the inscriptions.

In the European English SNES release, a text bug makes every inscription and message in Haaggkhen’s castle unreadable. The game still records each inscription as read when the party examines its coffin.

| Castle | SNES room | Coffin | US and European English SNES | Japanese SNES | German SNES | English computer versions | French Atari ST | Japanese FM Towns |
| --- | :---: | --- | --- | --- | --- | --- | --- | --- |
| Hordkhen | `19` | Left | <samp>THE ALMIGHTY...</samp> | <samp>ぜんのうの………。</samp> | <samp>ALLMÄCHTIGER...</samp> | <samp>ALMIGHTY...</samp> | <samp>DIEU...</samp> | <samp>全能の…</samp> |
| Hordkhen | `19` | Right | <samp>...THE GODS.</samp> | <samp>………かみ。</samp> | <samp>...GOTT.</samp> | <samp>...GOD.</samp> | <samp>...OMNIPOTENT.</samp> | <samp>……神</samp> |
| Haaggkhen | `2B` | Left | <samp>OF LIFE AND DEATH...</samp> | <samp>いのちと しの………。</samp> | <samp>DES LEBENS UND DES TODES</samp> | <samp>SOURCE OF LIFE...</samp> | <samp>PUITS DE VIE...</samp> | <samp>生命と死の……</samp> |
| Haaggkhen | `2B` | Right | <samp>...THE SOURCE.</samp> | <samp>………みなもと。</samp> | <samp>...QUELLE.</samp> | <samp>... AND DEATH.</samp> | <samp>... ET DE MORT.</samp> | <samp>……源。</samp> |
| Naakhtkha | `52` | Left | <samp>FROM YOUR HUMBLE..</samp> | <samp>おまえの ちゅうじつな………。</samp> | <samp>VON DEINEM TREUEN..</samp> | <samp>FROM YOUR HUMBLE...</samp> | <samp>DE VOS HUMBLES ...</samp> | <samp>己の忠実なる……</samp> |
| Naakhtkha | `52` | Right | <samp>...SERVANTS.</samp> | <samp>………しもべより。</samp> | <samp>...DIENER.</samp> | <samp>...SERVANTS.</samp> | <samp>...SERVANTS.</samp> | <samp>……下僕より……</samp> |
| Hazhulkhen | `A7` | Left | <samp>REMORSE...</samp> | <samp>こうかいを………</samp> | <samp>ERHÖRE...</samp> | <samp>ACCEPT ...</samp> | <samp>ACCEPTEZ ...</samp> | <samp>責めを……</samp> |
| Hazhulkhen | `A7` | Right | <samp>...MUST BE ACCEPTED.</samp> | <samp>………うけいれよ。</samp> | <samp>...DASS FLEHENY</samp> | <samp>... THE REMORSE.</samp> | <samp>... LES REMORDS.</samp> | <samp>……受けよ。</samp> |

| Hordkhen | Haaggkhen |
|:---:|:---:|
| ![Reading both coffins in Hordkhen's castle](../images/coffins/room-19-hordkhen-inscriptions.gif) | ![Reading both coffins in Haaggkhen's castle](../images/coffins/room-2b-haaggkhen-inscriptions.gif) |

| Naakhtkha | Hazhulkhen |
|:---:|:---:|
| ![Reading both coffins in Naakhtkha's castle](../images/coffins/room-52-naakhtkha-inscriptions.gif) | ![Reading both coffins in Hazhulkhen's castle](../images/coffins/room-a7-hazhulkhen-inscriptions.gif) |

**ROM** Each inscription has its own bit in `$7F006B`. Examining a coffin sets the corresponding bit. The room routines begin at `$0D:91C0` (`19`), `$0D:9874` (`2B`), `$0D:A63E` (`52`), and `$0D:BD46` (`A7`).

## The inscriptions and the ending

In all four SNES releases, the party can finish the game after defeating Prince Hazhulkhen and collecting all eight gems, even if no one has examined a coffin.

The Atari ST, Amiga, DOS, and FM Towns versions require the party to collect all eight gems and read all eight inscriptions.

**ROM** In the computer versions, all six castle scripts advance [story progress](roads-and-travelers.md#story-progress-and-dialogue) from 13 to 14 once all eight gem flags and all eight inscription flags are set. The ending requires progress 14.

The SNES version still records each inscription in `$7F006B` but omits the transition from 13 to 14. Defeating Prince Hazhulkhen sets story progress to 13 at `$0D:B751`. The ending check at `$00:CE78` (US, Europe, and Germany) or `$00:CE6F` (Japan) requires story progress to equal 13 and all eight gem bits in `$7F006A` to be set.

## Repeatable experience in room `52`

The selected character gains 150 experience points each time they examine either coffin in Naakhtkha’s castle, including repeated readings of the same inscription.

**ROM** At `$0D:A63E`, using the eye icon on tile `11` or `25` displays the inscription and calls `$0D:BDFA` with reward number `$4B` or `$4C`. Both entries in the table at `$0D:BE14` hold 150 (`$0096`). The game adds the experience at `$1B:C644` before setting the coffin’s bit (`$10` or `$20`) in `$7F006B`. Neither branch checks for a previous reading.

## The clue about the eight spells

In all four SNES releases, the wall inscription in room `4E` of Naakhtkha’s castle calls the eight fragments of the prayer "spells." The English Atari ST, Amiga, DOS, and FM Towns versions use "mystic stanzas" for the French Atari ST phrase "stances mystiques." The Japanese FM Towns text uses 魔法の詩 ("magic verse"). Reading the inscriptions teaches no spells in any of these versions.

| Version | Wall inscription |
|---|---|
| SNES (US and European English) | <samp>SEEK THE 8 SPELLS HIDDEN IN THE HEART OF THE RIDDLES... CARVED INTO THE STONE COFFIN BURIED IN THE TOMBS BELOW.</samp> |
| SNES (German) | <samp>SUCHT DIE 8 VERSTECKTEN ZAUBERSPRÜCHE VERBORGEN IN DEN RÄTSELN... EINGEMEISSELT IN DEN TIEF EINGEGRABENEN STEINSARG</samp> |
| SNES (Japanese) | <samp>なぞの ちゅうしんに かくされた ８つの じゅもんを さがせ………。 それは ちかの ぼちにある いしの ひつぎに きざまれている。</samp> |
| Atari ST (French) | <samp>Cherchez les stances mystiques cachées au coeur des énigmes et des souterrains, où dorment les savants gisants.</samp> |
| DOS (English) | <samp>Look for the mystic stanzas hidden in the heart of the riddles found in the catacombs where the wise men rest.</samp> |
| Atari ST, Amiga, and FM Towns (English) | <samp>Look for the mystic stanzas hidden in the heart of the riddles and catacombs where the wise men rest.</samp> |
| FM Towns (Japanese) | <samp>謎の中心に隠された魔法の詩を捜せ。それは賢い男が眠る墓地の中。</samp> |

![The message about the 8 spells](../images/coffins/room-4e-eight-spells-clue.gif)

**ROM** The routine at `$0D:A536` displays the wall message when the selected character uses the eye icon on tile `14`. The routine for room `52` awards experience without changing the character’s spell list.

---

[Back to the index](../README.md)
