## Guild Card

Offset (Hex)|Size|Description
------------|----|-----------
0000|20|Name (UTF-16)
0014|4|Unknown
0018|1|Weapon type
0019|1|Voice
001A|1|Eye color
001B|1|Clothing
001C|1|Gender
001D|1|Hunting style
001E|1|Hairstyle
001F|1|Face
0020|1|Features
0021|3|Unknown
0024|4|Chest armor pigment
0028|4|Arms armor pigment
002C|4|Waist armor pigment
0030|4|Legs armor pigment
0034|4|Head armor pigment
0038|4|Skin color
003C|4|Hair color
0040|4|Features color
0044|4|Clothing color
0048|288|Unknown
0168|548|[Prowler](#Palico)
038C|548|First [Palico](#Palico)
05B0|548|Second [Palico](#Palico)
07D4|6|Unknown
07DA|2|Total completed Village quests
07DC|2|Total completed Low Hub quests
07DE|2|Total completed High Hubs quests
07E0|2|Total completed Special Permits quests
07E2|2|Total completed Arena quests
07E4|2|Total Street Pass tags
07E6|66|Unknown
0828|8|Guild Card ID
0830|30|Village Weapons Usage (15 Weapons, 2 bytes each)
084E|30|Hub Weapon Usage (15 Weapons, 2 bytes each)
086C|30|Arena Weapon Usage (15 Weapons, 2 bytes each)
088A|2|Unknown
088C|4|Play Time
0890|160|[Hunting Log](#Hunting Log) 1
...|...|...
0E30|160|[Hunting Log](#Hunting Log) 10
0EE0|552|Monster Hunts (69 Monsters, 8 bytes each)
1108|200|Arena Quest best time data (4 bytes per entry, 5 entries per quest, 10 quests)
11d0|648|Unknown

## Palico

Offset (Hex)|Size|Description
------------|----|-----------
000|36|Unknown (UTF-16 Name @000)
024|4|Coat RGBA value
028|4|Right Eye RGBA Value
02C|4|Left Eye RGBA Value
030|4|Vest/Apron RGBA Value
034|20|Unused color values (RGBA - always sets of 00 00 00 FF)
048|4|Experience
04C|1|Level
04D|1|Forte
04E|1|Enthusiasm
04F|1|Target
050|8|Equipped Action 1-8
058|8|Equipped Skill 1-8
060|16|Learned Action 1-16
070|12|Learned Skill 1-12
07C|2|Learned Action "RNG"
07E|2|Learned Skill "RNG"
080|4|Original owner's ID (first half of Guild Card ID)
084|3|Forte-specific ID (has no effect on legality)
087|1|Palico ID (always 0?)
088|60|Greeting
0C4|32|Name Giver
0E4|32|Previous Master
104|288|Unknown

## Hunting Log

Offset (Hex)|Size|Description
------------|----|-----------
00|8|Unknown
08|32|Title of the quest
28|28|Unknown (Time? Rare Reward? Size Record?)
44|22|Unknown (First Character) (UTF-16 Name @00)
5A|16|Second Hunter Name (UTF-16)
6A|6|Second Hunter Terminator (90 D9 FF 0F 28 7E)
70|16|Third Hunter Name (UTF-16)
80|6|Third Hunter Terminator (90 D9 FF 0F 28 7E)
86|16|Fourth Hunter Name (UTF-16)
96|6|Fourth Hunter Terminator (90\|00 D9\|00 FF 0F 28 7E)
9C|1|First Hunter Weapon Type
9D|1|Second Hunter Weapon Type
9E|1|Third Hunter Weapon Type
9F|1|Fourth Hunter Weapon Type

