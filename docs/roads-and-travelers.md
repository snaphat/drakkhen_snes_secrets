[← Drakkhen index](../README.md)

# Roadside landmarks and travelers

Travelers offer clues about the dragon princes and their castles. What the party hears along the roads and at the inn changes as the story unfolds.

## Overworld map

Each square on the 32 × 32 map is a **cell**. Coordinates identify the whole square by column and row.

[![SNES overworld with traveler meeting places and landmarks. Open the map without markers.](../images/roads-and-travelers/traveler-meeting-map.png)](../images/roads-and-travelers/overworld-without-markers.png)

**ROM** The grid at file offset `$008000` defines the terrain in each cell.

## Traveler encounters

The map has 32 **meeting cells**, one in each column. While the party is on the road in one of these cells, the game makes a random check for a traveler about once a second, whether the party is moving or waiting.

After a meeting, the party must enter a cell with no meeting place before another traveler can appear. Crossing the cell boundary on grass is enough. The party can then return to the same stretch of road and meet the same traveler again.

![A traveler appears on the right as the party waits on the road at (14, 18).](../images/roads-and-travelers/roadside-traveler.gif)

**ROM** At `$00:CD1E`, the game looks up the meeting row for the party’s column in the table at `$00:D09D`. If the row differs from the one listed for the current column, `$00:CD7F` clears the repeat flag at `$0830` and returns. If the row matches, the flag must be clear and both terrain readings at `$1BE6` and `$1BE8` must equal `$00FF`. A result below 30 from `$02:E57B` then starts a meeting and sets the flag.

## Story progress and dialogue

The game tracks story progress with a number from 0 to 13. The **Progress** entries in the tables below show when travelers, residents, and inn patrons give each message. Entries without a number apply throughout the story.

| Progress | Story event |
|:---:|---|
| 0 | The party begins the game. |
| 1 | Prince Hordkhen asks the party to visit his sister, Princess Hordkha. |
| 2 | The party reaches the ruins of Hordkha’s castle. |
| 3 | The party reports Hordkha’s abduction to Hordkhen. |
| 4 | The party opens the prisoner’s cell in room `2D` of Prince Haaggkhen’s castle. |
| 5 | Prince Naakhtkhen greets the party at the ice castle at (26, 3). |
| 6 | The party receives Hordkha’s gem. |
| 7 | Princess Haaggkha welcomes the party to her castle. |
| 8 | The party defeats Hordkhen. |
| 9 | The party returns to Haaggkha and receives her gem. |
| 10 | The party defeats the Lizardman Champion in Princess Hazhulkha’s castle. |
| 11 | The party defeats Princess Naakhtkha. |
| 12 | The party defeats Haaggkhen. |
| 13 | The party defeats Prince Hazhulkhen. |

**ROM** The game stores the current value at `$7F0056`. For example, opening the prisoner’s cell sets it to 4 at `$0D:99A3`. The next visit to the ice castle advances it from 4 to 5 at `$0A:E8FE`.

## Travelers by location

The travelers all look alike. At 22 meeting places, the same message appears throughout the story. At the other 10, the dialogue changes with [story progress](#story-progress-and-dialogue).

**Air**

<table>
<thead><tr><th>Cell</th><th>Context</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td>(3,&nbsp;4)</td>
  <td>A traveler lost on the ice</td>
  <td><samp>"AHA!! YOU SEEM TO BE LOST, LIKE ME. I'VE WANDERED FOR DAYS IN THIS ICY, WILD LAND. THE MOON LEFT ITS ORBIT AND SITS IN THE SOUTHERN SKY. IF I COULD OPEN MY EYES AND SEE THE MOON, I WOULD NOT BE LOST..."</samp></td>
</tr>
<tr>
  <td>(17,&nbsp;0)</td>
  <td>An old man recounts the dying prisoner’s clue</td>
  <td><samp>"BRRR... IT IS COLD!! TAKE CARE, IF YOU WANT TO GO BEYOND THIS PLACE!! THE REALM TO THE WEST IS THAT OF PRINCESS NAAKHTKHA!! STRANGE, BUT NONE KNOW WHERE PRINCESS NAAKHTKHA'S CASTLE IS LOCATED. BUT, YOU MET A VERY BADLY WHIPPED AND DYING PRISONER. HE SAID FAINTLY, 'GO WEST ALONG THE BANK, THE MOON...' AND THEN HE DIED."</samp></td>
</tr>
<tr>
  <td>(19,&nbsp;5)</td>
  <td>Navigating by the stars</td>
  <td><samp>"ARE YOU LOST? THEN YOU SHOULD LOOK TO THE STARS TO TELL YOU THE WAY."</samp></td>
</tr>
<tr>
  <td>(23,&nbsp;1)</td>
  <td>The way to Naakhtkhen’s castle</td>
  <td><samp>"TO REACH PRINCE NAAKHTKHEN'S CASTLE, GO EAST TO THE INTERSECTION. PROCEED SOUTH. AT THE NEXT CROSS-ROADS, GO EAST AND THERE IT LIES."</samp></td>
</tr>
<tr>
  <td>(24,&nbsp;6)</td>
  <td>The remaining weapons traders</td>
  <td><samp>"YOU RECALL THE DAYS WHEN THIS STREET WAS FILLED WITH MERCHANTS. SOME OF THEM STILL LIVE HERE... BUT LIFE BECAME HARD FOR THEM. NOW, ONLY WEAPONS TRADERS ARE LEFT."</samp></td>
</tr>
<tr>
  <td>(28,&nbsp;1)</td>
  <td>A promise of warmer weather</td>
  <td><samp>"OH!! MY... AM I GOING TO FREEZE TO DEATH HERE? YOU TOLD ME LAST WEEK, IT WOULD GET WARMER FROM NOW ON..."</samp></td>
</tr>
<tr>
  <td>(29,&nbsp;5)</td>
  <td>The western shrine</td>
  <td><samp>"THE SHRINE YOU SEEK IS IN THE WEST."</samp></td>
</tr>
</tbody>
</table>

**Water**

<table>
<thead><tr><th>Cell</th><th>Context</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td>(1,&nbsp;9)</td>
  <td>Haaggkhen hunts humans<br>Progress 0–11</td>
  <td><samp>"BE CAREFUL!! PRINCE HAAGGKHEN LOVES TO HUNT. HE AIMS TO HUNT YOU HUMANS!!"</samp></td>
</tr>
<tr>
  <td>(1,&nbsp;9)</td>
  <td>The end of the hunt<br>Progress 12–13</td>
  <td><samp>"SINCE PRINCE HAAGGKHEN WAS SLAIN, NO ONE ELSE HUNTS HUMANS. SO YOU HUMANS CAN NOW FEEL SAFE!!"</samp></td>
</tr>
<tr>
  <td>(4,&nbsp;13)</td>
  <td>The Khuurth River crossing</td>
  <td><samp>"GO WEST ON THIS ROAD AND CROSS THE KHUURTH RIVER. THEN YOU'LL ENTER PRINCE HAAGGKHEN'S REALM. FROM THERE YOU CAN WARP TO PRINCESS HAAGGKHA'S REALM."</samp></td>
</tr>
<tr>
  <td>(6,&nbsp;13)</td>
  <td>Haaggkhen’s castle</td>
  <td><samp>"HELLO, STRANGER!! IF YOU WALK IN PRINCE HAAGGKHEN'S LAND, BE CAREFUL. KNOW THIS, YOU MAY NOT GET OUT ALIVE. PRINCE HAAGGKHEN'S CASTLE IS NORTH OF THE INTERSECTION."</samp></td>
</tr>
<tr>
  <td>(8,&nbsp;10)</td>
  <td>The survivor of Haggor</td>
  <td><samp>"A LARGE TOWN CALLED HAGGOR WAS HERE BEFORE. IT'S RUMORED THAT A RESIDENT SHELTERED AN ESCAPED HUMAN PRISONER. AS A RESULT, THIS TOWN WAS DESTROYED. NO ONE LIVES HERE ANYMORE. ONLY I ESCAPED. I AM THE SOLE SURVIVOR OF PRINCE HAAGGKHEN'S ATTACK."</samp></td>
</tr>
<tr>
  <td>(16,&nbsp;13)</td>
  <td>The flooded road</td>
  <td><samp>"THIS ROAD ONCE LED TO THE NORTH... REPEATED FLOODS OF THE KHUURTH RIVER CREATED A GREAT SWAMP. NOW, THE ROAD IS BURIED BENEATH IT. STRANGELY, THE SHRINE SURVIVES AND SITS IN THE SWAMP'S CENTER."</samp></td>
</tr>
<tr>
  <td>(22,&nbsp;13)</td>
  <td>The way to Haaggkhen’s castle<br>Progress 0–5</td>
  <td><samp>"ARE YOU LOST...? YOU WANT TO GO TO HAAGGKHEN'S CASTLE, DON'T YOU? IF SO, YOU MUST GO WEST TO REACH IT!!"</samp></td>
</tr>
<tr>
  <td>(22,&nbsp;13)</td>
  <td>The southern cemetery<br>Progress 6–13</td>
  <td><samp>"IN THE PAST, GREAT HAAGGKHEN'S REALM WAS ATTACKED MORE THAN ONCE. HIS ENEMIES ARE BURIED IN THE SOUTH CEMETARY, BUT TAKE CARE!! THOUGH DEAD, THEY CAN STILL BE DANGEROUS TO YOU!!</samp></td>
</tr>
<tr>
  <td>(31,&nbsp;11)</td>
  <td>The warp zones<br>Progress 0–5</td>
  <td><samp>"BOTH THE EAST AND WEST ENDS OF THE SWAMP AND GRASSLAND ARE CONNECTED. THEY ARE CONNECTED BY THE WARP ZONES."</samp></td>
</tr>
<tr>
  <td>(31,&nbsp;11)</td>
  <td>The way to Haaggkha’s castle<br>Progress 6–13</td>
  <td><samp>"PRINCESS HAAGGKHA'S CASTLE IS WEST OF THE INTERSECTION THAT YOU'LL REACH BY WALKING SOUTH ALONG THIS ROAD."</samp></td>
</tr>
</tbody>
</table>

**Earth**

<table>
<thead><tr><th>Cell</th><th>Context</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td>(9,&nbsp;19)</td>
  <td>The drunk man’s directions</td>
  <td><samp>"HEY!! DON'T GO TO THAT INN!! THEY SERVE LOUSY DRINKS!! JUST KIDDING!! THEIRS IS THE BEST!! IT'S SOUTH OF THE INTERSECTION. IT'S A NEW JOINT... AHH...OH...WHAT... GO THERE, WHEN YOU GOT TROUBLES!! HIC!! GULP!! EXCUSE ME!!"</samp></td>
</tr>
<tr>
  <td>(12,&nbsp;20)</td>
  <td>Resurrection at the shrines</td>
  <td><samp>"FOR YOU TO RAISE THE DEAD, YOU MUST GO TO THE SHRINE. OF THIS ISLAND'S 4 SHRINES, YOU KNOW ONLY THE ONE IN THE EAST."</samp></td>
</tr>
<tr>
  <td>(14,&nbsp;18)</td>
  <td>An old man near the sacred center</td>
  <td><samp>"WE ARE NOW NEAR THE ISLAND'S CENTER, THE SACRED PLACE. WITHOUT ITS BLESSING, NONE ARE ALLOWED TO ENTER!!"</samp></td>
</tr>
<tr>
  <td>(18,&nbsp;19)</td>
  <td>The proverb about four roads</td>
  <td><samp>"ARE YOU LOST? DO YOU KNOW THIS PROVERB? WHERE 4 ROADS MEET. THERE ARE 3 ROCKS. 2 ROADS DIFFER. 1 LEADS TO ICE."</samp></td>
</tr>
<tr>
  <td>(20,&nbsp;20)</td>
  <td>The dangers of the island’s center</td>
  <td><samp>"TO BE LOST IN THIS FOREST IS BETTER THAN GOING TO THE ISLAND'S CENTER!!"</samp></td>
</tr>
<tr>
  <td>(21,&nbsp;21)</td>
  <td>The northern priest</td>
  <td><samp>"IT'S SAID A PRIEST LIVING IN THE NORTH CAN CURE WOUNDS."</samp></td>
</tr>
<tr>
  <td>(26,&nbsp;20)</td>
  <td>Advice to visit the inn<br>Progress 0</td>
  <td><samp>"WHEN CONFUSED ABOUT YOUR NEXT MOVE, GO TO THE WEST INN. YOU'LL SURELY FIND SOMETHING USEFUL THERE..."</samp></td>
</tr>
<tr>
  <td>(26,&nbsp;20)</td>
  <td>An old man’s account of the invasion<br>Progress 1–13</td>
  <td><samp>"IT WAS A MOST TERRIBLE THING... MANY HUNDREDS OF WARRIORS INVADED FROM THE PLAINS IN THE NORTH. THEY PITILESSLY DESTROYED WHOLE VILLAGES, LEAVING NOTHING. "EVEN HORDKHEN'S CASTLE WAS LEFT A PILE OF RUBBLE. TO SEE THE RUBBLE, THAT WAS ONCE A CASTLE, GO EAST TO THAT INTERSECTION."</samp></td>
</tr>
</tbody>
</table>

**Fire**

<table>
<thead><tr><th>Cell</th><th>Context</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td>(0,&nbsp;24)</td>
  <td>Entering Hazhulkha’s castle<br>Progress 0–9</td>
  <td><samp>"YOU SEE PRINCESS HAZHULKHA'S CASTLE AS YOU WALK ALONG THE ROAD SOUTH. BUT IT WILL BE DIFFICULT FOR YOU TO ENTER. IF YOU REALLY WANT TO ENTER, YOU CAN ASK THE MASTER HOW TO DO IT. HE IS IN HIS TENT IN THE DESERT EAST OF THE CASTLE."</samp></td>
</tr>
<tr>
  <td>(0,&nbsp;24)</td>
  <td>The death of the princess of Fire<br>Progress 10–13</td>
  <td><samp>"THE PRINCESS WHO CONTROLLED THE FIRE SEEMS TO HAVE BEEN RECENTLY SLAIN."</samp></td>
</tr>
<tr>
  <td>(2,&nbsp;28)</td>
  <td>The warning at the desert star<br>Progress 0–9 or 11–13</td>
  <td><samp>"BE CAREFUL!! THESE DESERT MONSTERS ARE VERY STRONG!!"</samp></td>
</tr>
<tr>
  <td>(2,&nbsp;28)</td>
  <td>Zartok at the desert star<br>Progress 10</td>
  <td><samp>"I'M THE ASTRONOMER, ZARTOK. EMPLOYED BY PRINCESS HAZHULKHA. AFTER THE CASTLE SLAYINGS, MY WIFE AND I HAVE LIVED AT THIS OASIS. WE HIDE FROM THE SLAYERS. REMEMBER MY WORDS!! DON'T GAZE TOO LONG AT THE STARS WITH TERRIBLE NAMES!!"</samp></td>
</tr>
<tr>
  <td>(5,&nbsp;25)</td>
  <td>A rare human sighting</td>
  <td><samp>"I SEE... IT'S A HUMAN... IT'S THE FIRST SEEN, SINCE THE LAST ONE..."</samp></td>
</tr>
<tr>
  <td>(7,&nbsp;30)</td>
  <td>The road to Hordkhen’s castle<br>Progress 0–8</td>
  <td><samp>"GO EAST ON THIS ROAD, THEN TURN TO THE NORTH. THERE YOU WILL SEE PRINCE HORDKHEN'S CASTLE. HE IS THE PRINCE OF THIS REALM."</samp></td>
</tr>
<tr>
  <td>(7,&nbsp;30)</td>
  <td>The attack on Hazhulkha’s castle<br>Progress 9</td>
  <td><samp>"RUFFIANS ATTACKED PRINCESS HAZHULKHA'S CASTLE. THE CASTLE IS THE GREATEST SYMBOL OF OUR CULTURE."</samp></td>
</tr>
<tr>
  <td>(7,&nbsp;30)</td>
  <td>Hazhulkha’s death<br>Progress 10–13</td>
  <td><samp>"THIEVES SLEW PRINCESS HAZHULKHA AND HER CASTLE IS EMPTY. AND NOW, NO ONE CARES FOR OUR GREAT CULTURAL SYMBOL."</samp></td>
</tr>
<tr>
  <td>(10,&nbsp;27)</td>
  <td>The proverb about four roads</td>
  <td><samp>"ARE YOU LOST? DO YOU KNOW THIS PROVERB? WHERE 4 ROADS MEET. THERE ARE 3 ROCKS. 2 ROADS DIFFER. 1 LEADS TO ICE."</samp></td>
</tr>
<tr>
  <td>(11,&nbsp;30)</td>
  <td>The sun and the stars<br>Progress 0–12</td>
  <td><samp>"WHEN A NEW SECRET IS REVEALED, THE STARS WILL TELL OF THE CALAMITY... ALSO, IF YOU STARE TOO LONG AT THE SUN, YOU'LL GO BLIND."</samp></td>
</tr>
<tr>
  <td>(11,&nbsp;30)</td>
  <td>The highest gods<br>Progress 13</td>
  <td><samp>"THE HIGHEST GODS LIVE AT THE CENTER OF THIS ISLAND."</samp></td>
</tr>
<tr>
  <td>(13,&nbsp;30)</td>
  <td>Cassiopeia</td>
  <td><samp>"THE LION, SNAKE, EAGLE, SCORPION... AND MOST TERRIBLE IS CASSIOPEIA!! THESE ASTERISMS ARE ALL USED FOR EVIL!!"</samp></td>
</tr>
<tr>
  <td>(15,&nbsp;27)</td>
  <td>Hazhulkhen’s private road<br>Progress 0–12</td>
  <td><samp>"THIS ROAD WAS BUILT BY SLAVES, ONLY FOR PRINCE HAZHULKHEN'S USE!! IT'S DANGEROUS FOR YOU TO USE IT!!"</samp></td>
</tr>
<tr>
  <td>(15,&nbsp;27)</td>
  <td>The highest gods<br>Progress 13</td>
  <td><samp>"THE HIGHEST GODS LIVE AT THE CENTER OF THIS ISLAND."</samp></td>
</tr>
<tr>
  <td>(25,&nbsp;25)</td>
  <td>The proverb about four roads</td>
  <td><samp>"ARE YOU LOST? DO YOU KNOW THIS PROVERB? WHERE 4 ROADS MEET. THERE ARE 3 ROCKS. 2 ROADS DIFFER. 1 LEADS TO ICE."</samp></td>
</tr>
<tr>
  <td>(27,&nbsp;30)</td>
  <td>The desert shrine<br>Progress 0–11</td>
  <td><samp>"IT'S SAID A SHRINE STANDS ON THE WEST EDGE OF THIS DESERT."</samp></td>
</tr>
<tr>
  <td>(27,&nbsp;30)</td>
  <td>The moon and the pyramid<br>Progress 12</td>
  <td><samp>"IF YOU TRAVEL AIMLESSLY SEEKING KNOWLEDGE, THEN YOU SHOULD SEEK TO KNOW THE PYRAMID'S SECRETS. YOU WILL KNOW THEM, IF YOU STAND WITH THE MOON SHINING BEHIND YOU..."</samp></td>
</tr>
<tr>
  <td>(27,&nbsp;30)</td>
  <td>Hazhulkhen’s slayer<br>Progress 13</td>
  <td><samp>"IT'S SAID THERE IS ONE WHO SLEW PRINCE HAZHULKHEN. AND IT IS HE WHO KNOWS THE PYRAMID'S SECRETS."</samp></td>
</tr>
<tr>
  <td>(30,&nbsp;30)</td>
  <td>The pyramid guards</td>
  <td><samp>"THERE IS ONLY ONE WAY TO GET TO THE SACRED HEART OF THE PYRAMID. YOU MUST STAND BEFORE THE DRAGON OR YOU'LL NEVER ENTER. HEAR ME!! DON'T BATTLE THE STRONG PYRAMID GUARDS, FACE TO FACE!! REMEMBER, IF YOU RUN AWAY TODAY, YOU CAN RETURN TO FIGHT ANOTHER DAY."</samp></td>
</tr>
</tbody>
</table>

**ROM** The routine at `$00:CF51` reads a four-byte entry for the current column from the table at `$00:CF94`. The first byte determines how the game chooses the dialogue.

* `$00` (22 cells) selects the dialogue number in the second byte without checking story progress.
* `$01` (5 cells) reads the counter at `$00:CF66` and compares its value with the second byte. Below that value, the game uses the third byte as the dialogue number. At or above it, the game uses the fourth byte.
* `$02` (5 cells) reads the counter at `$00:CF7C` and makes the same comparison. The last two bytes point to three dialogue numbers, one for an exact match, one for a lower value, and one for a higher value.

## Octagonal roads

All five roads that pass through an octagon are traveler meeting places. Travelers never appear at the five octagons where the road ends.

![Ground view of an octagonal road, with a gravestone in the center and others on both sides.](../images/roads-and-travelers/octagonal-road-ground-view.png)

![Overhead views of all ten roads. The road continues through the octagon at (17, 0), (19, 5), (14, 18), (20, 20), and (10, 27). It ends at the octagon at (31, 2), (5, 14), (22, 14), (20, 29), and (0, 31).](../images/roads-and-travelers/octagonal-road-overhead.png)

**ROM** The five roads that pass through an octagon share layout `$70` at file offset `$00BF46`. The roads that end at an octagon use layouts `$11`, `$2E`, and `$63`.

## Gravestones and the giant dog’s head

Walking straight into a [gravestone](anak-shrines.md#crosses-on-shrines-and-gravestones) can start a battle with a giant black dog’s head.

The [octagonal road](#octagonal-roads) at (14, 18) has seven gravestones, one directly in the party’s path. The lone gravestone at (12, 17) can trigger the same battle.

![The party approaches the gravestone in the middle of the road at (14, 18) and faces a giant black dog’s head in battle.](../images/roads-and-travelers/gravestone-dog-head.gif)

**ROM** The 441 gravestones spread across 307 cells all use object type `$02`. The routine at `$00:BD0B` checks the distance and screen position of each object in view. When a gravestone is close enough and within 32 pixels of the screen’s horizontal center, the game selects enemy `$0C` at `$00:BE3D`.

## Six-pointed stars

The game counts all five six-pointed stars as roads when checking for travelers. Only the desert star lies in a meeting cell.

| Ice: (12, 1), (16, 2), and (25, 5) | Grass: (19, 19) | Desert: (2, 28) |
|:---:|:---:|:---:|
| ![A green star on pale ice](../images/roads-and-travelers/ice-star-overhead.png) | ![A gray star on green grass](../images/roads-and-travelers/grassland-star-overhead.png) | ![A dark green star on sand](../images/roads-and-travelers/desert-star-overhead.png) |

![The gray star from ground level, with the two black center triangles in front](../images/roads-and-travelers/grassland-star-ground-view.png)

**ROM** The three ice stars share layout `$10` at file offset `$008C40`. The grassland star uses `$47` at `$00A88B`, and the desert star uses `$62` at `$00B7A7`. All three layouts use the same two overlapping triangles to form the star. At the center of the desert star, both readings at `$1BE6` and `$1BE8` equal `$00FF`, the value the traveler check requires.

## Zartok at the desert star

After defeating the Lizardman Champion in room `8C` of Princess Hazhulkha’s castle, the party can meet her astronomer, Zartok, at the desert star at (2, 28). He stops appearing when the party defeats Princess Naakhtkha.

![The astronomer Zartok appearing at the desert star and speaking to the party](../images/roads-and-travelers/zartok-at-desert-star.gif)

**ROM** Defeating the Champion advances story progress from 9 to 10 at `$0D:B5ED`. The entry for column 2 at `$00:CF9C` points to three dialogue numbers at `$00:D014`. An exact match with 10 selects Zartok’s dialogue (`$0A`) at `$0D:CFCC`. Values below or above 10 select the warning about desert monsters (`$0E`).

## The old man at Earth’s borders

Early in the game, an old man turns the party back whenever they try to leave Earth for Water to the north or Fire to the south. He warns them, “YOUR BODY CONDITION WON'T ALLOW YOU TO LEAVE THIS LAND!! IF YOU LEAVE, YOU GO OUT TO DIE.”

When the party reports Princess Hordkha’s abduction to her brother, Prince Hordkhen, he promises to make them strong enough to rescue her. From then on, the party can cross either border freely.

![The old man warns the party as they cross from Earth into the desert.](../images/roads-and-travelers/earth-border-warning.png)

**ROM** At `$00:CECA`, the game checks story progress at `$7F0056` against the limit for the region the party just entered. The entries for Water and Fire in the table at `$00:CF41` both select warning `$6E` at progress 0–2. The conversation with Hordkhen sets progress to 3 at `$0D:8E5B`.

## Igloos, houses, and desert tents

The party can speak to residents in four igloos, eight houses, and four desert tents.

Only the resident of the igloo at (22, 0) changes what they say. The change lasts from the moment the party receives Hordkha’s gem until Princess Haaggkha welcomes the party to her castle.

**Air igloos**

<table>
<thead><tr><th>Cell</th><th>Context</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td>(19,&nbsp;1)</td>
  <td>A report about Naakhtkha</td>
  <td><samp>PRINCESS NAAKHTKHA, THE LORD OF THE AIR,IS HELD BY THE FIRE TROOPS. THE SAME ONES WHO RAZED HER CASTLE. "PRINCESS NAAKHTKHA LIVES ON THE GREAT ICE BARRIER IN THE WEST. LEAVE!! THIS PLACE SWARMS WITH SPIES AND THE GUARDS LOOK FOR YOU."</samp></td>
</tr>
<tr>
  <td>(22,&nbsp;0)</td>
  <td>A scythe to sharpen<br>Progress 0–5 and 7–13</td>
  <td><samp>"SORRY, I'M IN A HURRY. I MUST GO AND HAVE MY SCYTHE SHARPENED."</samp></td>
</tr>
<tr>
  <td>(22,&nbsp;0)</td>
  <td>Haaggkha’s invitation<br>Progress 6</td>
  <td><samp>"PRINCESS HAAGGKHA WISHES TO MEET YOU. DON'T KEEP HER WAITING."</samp></td>
</tr>
<tr>
  <td>(24,&nbsp;0)</td>
  <td>Fire troops near Naakhtkhen</td>
  <td><samp>"THE FIRE TROOPS GATHER ABOUT THE AIR PRINCE NAAKHTKHEN."</samp></td>
</tr>
<tr>
  <td>(28,&nbsp;0)</td>
  <td>A warning about Naakhtkha</td>
  <td><samp>"BEWARE OF NAAKHTKHA, THE AIR PRINCE NAAKHTKHEN'S SISTER!!"</samp></td>
</tr>
</tbody>
</table>

**Water houses**

<table>
<thead><tr><th>Cell</th><th>Context</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td>(7,&nbsp;13)</td>
  <td>Haaggkhen’s former servant</td>
  <td><samp>"THE WATER PRINCE HAAGGKHEN IS A MEMBER OF THE FIRE FORCES. IN FUN, HAAGGKHEN HAS DISMISSED ME, HIS FAITHFUL SERVANT. IN REVENGE, I'LL TELL YOU THE SECRET OF HIS CASTLE KEYS. OK!! ONLY MAGIC CAN UNLOCK THE CASTLE ENTRANCE. THERE'S NO OTHER WAY. HAAGGKHEN IS VERY TERRIBLE AND HURTS ALL HE TOUCHES. NOW YOU MUST GO!! SOMEONE COMES."</samp></td>
</tr>
<tr>
  <td>(27,&nbsp;13)</td>
  <td>A warning about the swamp</td>
  <td><samp>"DON'T SLIP AND FALL DOWN IN THE WEST SWAMP."</samp></td>
</tr>
<tr>
  <td>(29,&nbsp;13)</td>
  <td>Directions to the priest</td>
  <td><samp>"IF INJURED, THE WEST SWAMP PRIEST WILL TREAT YOU. TO FIND HIM, FOLLOW THE KHUURTH RIVER INTO THE SWAMP."</samp></td>
</tr>
<tr>
  <td>(31,&nbsp;13)</td>
  <td>Haaggkha’s forces</td>
  <td><samp>"BE CAREFUL, HUMANS!! THE FIRE TROOPS SEARCH FOR YOU. PRINCESS HAAGGKHA GATHERS TROOPS. I GO TO SERVE HER. EXCUSE ME."</samp></td>
</tr>
</tbody>
</table>

**Earth houses**

<table>
<thead><tr><th>Cell</th><th>Context</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td>(1,&nbsp;21)</td>
  <td>A human prisoner</td>
  <td><samp>"WELCOME. MAY I HELP YOU? A HUMAN? YES... I SAW ONE LED OFF BY PRINCE HORDKHEN'S GUARDS. FINE!! I'VE NEVER MET YOU ALL. YOU KNOW WHAT I MEAN, DON'T YOU?"</samp></td>
</tr>
<tr>
  <td>(4,&nbsp;21)</td>
  <td>Preparing for battle</td>
  <td><samp>"IDIOTS!! LOOK AT YOU. IF YOU WANT TO FIGHT, PREPARE YOUR EQUIPMENT!! WELL, SORRY IF I PUT IT A LITTLE STRONGLY. FORGIVE ME!!</samp></td>
</tr>
<tr>
  <td>(6,&nbsp;21)</td>
  <td>Hordkhen’s tower</td>
  <td><samp>"NO, NO!! GET OUT!! OR I'LL CALL PRINCE HORDKHEN'S GUARDS. HE LIVES IN THE HEXAGON TOWER NEAR HERE."</samp></td>
</tr>
<tr>
  <td>(10,&nbsp;21)</td>
  <td>Treating poison</td>
  <td><samp>"IF POISONED, TAKE THE MAGIC CURE QUICKLY OR YOU'LL BE BEYOND HELP!!"</samp></td>
</tr>
</tbody>
</table>

**Fire tents**

<table>
<thead><tr><th>Cell</th><th>Context</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td>(3,&nbsp;27)</td>
  <td>A massacre by Fire troops</td>
  <td><samp>"TERRIBLE!! THE FIRE TROOPS CAME HERE AND RAZED ALL. THEY EVEN SLEW ALL THE WOMEN AND CHILDREN!!"</samp></td>
</tr>
<tr>
  <td>(9,&nbsp;30)</td>
  <td>When Hazhulkha’s gate opens</td>
  <td><samp>"ONLY FOOLS TRY TO APPROACH PRINCESS HAZHULKHA'S CLOSED CASTLE. WHEN MORNING DEW FALLS, THEN THE GATE WILL OPEN SLIGHTLY."</samp></td>
</tr>
<tr>
  <td>(20,&nbsp;30)</td>
  <td>A startled resident</td>
  <td><samp>"A HUMAN!! IT'S A HUMAN!!"</samp></td>
</tr>
<tr>
  <td>(23,&nbsp;30)</td>
  <td>A call for the guards</td>
  <td><samp>"DIE YOU DOGS!! LONG LIVE ANAK, DRAKKHEN, AND THE THE FIRE ALLIES!! DEATH TO HUMANS!! HAKK HAKK DRAKKHEN!! CURSE YOU DOGS!! GUARDS!! THE HUMANS ARE HERE!!"</samp></td>
</tr>
</tbody>
</table>

**ROM** The table at `$00:B2A9` gives the building graphic and interior type for each row. At `$0A:E82E`, the game uses the column to look up a pair of bytes at `$0A:EBAB`. For 15 of these buildings, the second byte gives the dialogue number directly. For the igloo in column 22, the first byte (`$40`) selects the check at `$0A:E8B2`. A value of 6 at `$7F0056` selects the invitation (`$23`). Every other value selects the scythe message (`$22`).

## Rumors at the inn

At the inn west of Hordkhen’s castle, the party can overhear the patrons discussing news from across the island. Their conversation changes as the story progresses.

The inn at (8, 20) looks like an ordinary house from the road. It stands one cell southwest of the drunk man who gives directions at (9, 19).

| The drunk man | The inn |
|:---:|:---:|
| ![The drunk man talking to the party on the road](../images/roads-and-travelers/drunk-man-directions.png) | ![The party in front of the inn](../images/roads-and-travelers/inn-exterior.png) |

![Three people drinking at a table, one of them raising a mug](../images/roads-and-travelers/inn-interior.png)

At [progress](#story-progress-and-dialogue) 1, 3, and 7–13, the [wandering merchant](#the-wandering-merchant) approaches immediately. At the other stages, the party hears the patrons first.

<table>
<thead><tr><th>Progress</th><th>Dialogue</th></tr></thead>
<tbody>
<tr>
  <td rowspan="9" valign="top">0</td>
  <td><samp>"THE DRAGON PRINCES EACH LIVE IN THEIR OWN CASTLE."</samp></td>
</tr>
<tr>
  <td><samp>"PRINCE HORDKHEN IS A REALLY TERRIBLE FELLOW."</samp></td>
</tr>
<tr>
  <td><samp>"THE DRAGON PRINCES CONTROL THE ELEMENTS."</samp></td>
</tr>
<tr>
  <td><samp>"ANAK'S PRIESTS TREAT TRAVELER'S INJURIES."</samp></td>
</tr>
<tr>
  <td><samp>"PRINCESS HORDKHA IS A VERY NICE PERSON."</samp></td>
</tr>
<tr>
  <td><samp>"PRINCESS HORDKHA IS SHELTERING A HUMAN."</samp></td>
</tr>
<tr>
  <td><samp>"THE HUMANS ARE HUNTED DOWN AND SLAIN."</samp></td>
</tr>
<tr>
  <td><samp>"BEWARE OF THE SHARK!! IF YOU ARE TOO SLOW, YOU'LL BE EATEN."</samp></td>
</tr>
<tr>
  <td><samp>"I HEARD THAT TROOPS LED BY PRINCE HAZHULKHEN HAVE BEEN SEEN ABOUT."</samp></td>
</tr>
<tr>
  <td rowspan="3" valign="top">2</td>
  <td><samp>"OH, NO!! PRINCESS HORDKHA HAS BEEN SNATCHED AND IS BEING TAKEN AWAY. THEY ARE TAKING HER TO THE CASTLE OF PRINCE HAAGGKHEN."</samp></td>
</tr>
<tr>
  <td><samp>"BEWARE OF WATER PRINCE HAAGGKHEN. HE IS DANGEROUS AND CRUEL."</samp></td>
</tr>
<tr>
  <td><samp>"IT'S RUMORED THAT PRINCE HAAGGKHEN HAS JOINED WITH THE FIRE TROOPS."</samp></td>
</tr>
<tr>
  <td rowspan="5" valign="top">4</td>
  <td><samp>"THE COMING WEDDING OF FIRE PRINCE HAZHULKHEN IS KNOWN BY ALL."</samp></td>
</tr>
<tr>
  <td><samp>"IN THE SOUTHWEST DESERT, THE TENT MASTER LIVES IN HIS PITCHED TENT."</samp></td>
</tr>
<tr>
  <td><samp>"THE ADVICE OF THE DESERT TENT MASTER IS WORTHWHILE."</samp></td>
</tr>
<tr>
  <td><samp>"BEWARE OF THE DESERT MONSTERS."</samp></td>
</tr>
<tr>
  <td><samp>"AIR PRINCESS NAAKHTKHA'S TROOPS SEARCH FOR YOU. BEWARE!!"</samp></td>
</tr>
<tr>
  <td rowspan="7" valign="top">5</td>
  <td><samp>"PRINCESS NAAKHTKHA WILL SOON MARRY PRINCE HAZHULKHEN. SHE IS AN ENEMY!! SHE IS A MEMBER OF THE EVIL ALLIES."</samp></td>
</tr>
<tr>
  <td><samp>"IT'S DANGEROUS FOR THE PRINCES TO OPPOSE THE EVIL FIRE ALLIES."</samp></td>
</tr>
<tr>
  <td><samp>"DON'T YOU FEEL IT'S GETTING RATHER COLD LATELY?"</samp></td>
</tr>
<tr>
  <td><samp>"I'VE HEARD THAT A SACRIFICE HAS BEEN PREPARED. BUT, KEEP IT QUIET. YOU WON'T TELL ANYONE WHAT I SAID, WILL YOU?"</samp></td>
</tr>
<tr>
  <td><samp>BUT, KEEP IT QUIET. YOU WON'T TELL ANYONE WHAT I SAID, WILL YOU?"</samp></td>
</tr>
<tr>
  <td><samp>"A HUMAN IS SAID TO HAVE ESCAPED. ANAK PRIESTS WERE THREATENED AS THE SHELTERERS OF THE ESCAPEE!!"</samp></td>
</tr>
<tr>
  <td><samp>"TROUBLE!! LEAVE HERE SOON!! A SPY COMES!!"</samp></td>
</tr>
<tr>
  <td rowspan="3" valign="top">6</td>
  <td><samp>"RELY ON PRINCESS HAAGGKHA, SHE CAN BE TRUSTED."</samp></td>
</tr>
<tr>
  <td><samp>"THE PRIEST'S WORDS ARE FOR YOU. 'GEMS ARE TEARS'..."</samp></td>
</tr>
<tr>
  <td><samp>"ESCAPE QUICKLY!! THERE'S NOTHING MORE TO SAY!!"</samp></td>
</tr>
</tbody>
</table>

**ROM** At `$0A:E962`, the game uses story progress at `$7F0056` to select a dialogue sequence from the pointer table at `$0A:EB5B`. At progress 5, the last screen of the sacrifice rumor appears twice because entry `$66` continues into `$67`, which the sequence then calls again.

## The wandering merchant

In all four regions, a random encounter can bring the wandering merchant in place of a monster. The party can meet him off the road and outside the 32 meeting cells. The party can always find him at [the inn](#rumors-at-the-inn).

In the wilderness, he asks, “I'M A WANDERING MERCHANT. WILL YOU BUY SOMETHING FROM ME?”

Pressing **A** opens the menu for buying and selling weapons, armor, and items. Pressing **B** ends the encounter.

![The wandering merchant offers to trade on the grass in Earth at (14, 17).](../images/roads-and-travelers/wandering-merchant.png)

**ROM** At `$00:D089`, the game selects one of eight encounter lists, one for the western half and one for the eastern half of each region. The last of the 16 entries in every list is the merchant (`$28`). At `$00:CDF6`, the game uses the low four bits of a random number to choose an entry. If it picks `$28`, the game sets the merchant flag at `$0831` and selects dialogue `$6F`. At the inn, every dialogue sequence ends with the merchant’s arrival (`$B6`).

---

[Back to the index](../README.md)
