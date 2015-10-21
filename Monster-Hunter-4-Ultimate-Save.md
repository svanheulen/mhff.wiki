##Character Section
Offset (Hex)|Size|Description
------------|----|-----------
00000|24|Name
00018|1|Gender
00019|1|Face
0001a|1|Hair style
0001b|1|Clothing type
0001c|1|Voice
0001d|1|Eye color
0001e|1|Features type
0001f|3|Features color
00022|3|Hair color
00025|3|Clothing color
00028|3|Skin tone
0002B|1|Unknown (padding)
0002C|4|Hunter rank
00030|4|Total HR points
00034|4|Funds
00038|4|Play time
0003C|4|Unknown (padding)
00040|28|Equipment slot 1
...|...|...
000E8|28|Equipment slot 7
00104|2|Equip. box index for equipment slot 1
...|...|...
00110|2|Equip. box index for equipment slot 7
00112|78|Unknown
0015E|4|Item box, slot 1
...|...|...
0173A|4|Item box, slot 1400
0173E|28|Equip. box, slot 1
...|...|...
0BB32|28|Equip. box, slot 1500
0BB4E|4|Palico equip. box slot 1
...|...|...
0C4AA|4|Palico equip. box slot 600
0C4AE|2|Unknown
0C4B0|24|Palico name
0C4C8|8|Unknown
0C4D0|4|Palico coat color
0C4D4|4|Palico clothing color
0C4D8|1|Palico coat type
0C4D9|1|Palico clothing type
0C4DA|1|Palico eyes type
0C4DB|1|Palico ears type
0C4DC|1|Palico tail type
0C4DD|1|Palico voice
0C4DE|1558|Unknown
0CAF4|4|Gunner pouch slot 1
...|...|...
0CB10|4|Gunner pouch slot 8
0CB14|4|Item pouch slot 1
...|...|...
0CB70|4|Item pouch slot 24
0CB74|4404|Unknown
0DCA8|304|Registered guild quest 1
...|...|...
0E758|304|Registered guild quest 10
0E888|24|Unknown
0E8A0|4|Caravan points
0E8A4|12|Unknown
0E8B0|264|Expedition (low)
0E9B8|264|Expedition (high)
0EAC0|264|Expedition (g-rank)
0EBC8|25972|Unknown (guild hall hunters?)
0F13C|2|Leadership forte
0F13E|2|Fighting forte
0F140|2|Protection forte
0F142|2|Support forte
0F144|2|Healing forte
0F146|2|Bombing forte
0F148|2|Stealing forte
0F14A|2|Treasure forte
0F14C|2|Launching forte
0F14E|2|Stamina forte
0F150|488|Unknown
0F338|232|Palico 1st stringer 1
...|...|...
0F6D8|232|Palico 1st stringer 5
0F7C0|232|Palico reserve 1
...|...|...
12428|232|Palico reserve 50
12510|144|Unknown

##Guild Card Section
Offset (Hex)|Size|Description
------------|----|-----------
12600|1|Unknown (crown?)
12601|1|Title 2
12602|2|Title 1
12604|2|Title 3
12606|2|Hunter rank
12608|24|Name
12620|2|Completed caravan (low) quests
12622|2|Completed guild hall (low) quests
12624|2|Completed guild hall (high)
12626|2|Completed guild quests
12628|2|Completed arena quests
1262A|2|Completed caravan (high) quests
1262C|2|Compelted G-rank quests
1262E|2|Unknown (padding)
12630|28|Equipment slot 1
...|...|...
126D8|28|Equipment slot 7
126F4|4|Unity level
126F8|4|StreetPass tags
126FC|52|Greeting
12730|74|Unknown (padding?)
1277A|1|Gender
1277B|1|Face
1277C|1|Voice
1277D|1|Eye color
1277E|1|Features type
1277F|1|Clothing type
12780|1|Hair style
12781|1|Equipment registered
12782|1|Scene
12783|1|Pose
12784|2|Clothing color
12786|2|Hair color
12788|2|Features color
1278A|2|Skin tone
1278C|8|Unknown
12794|32|Weapon use count (caravan)
127B4|32|Weapon use count (guild hall)
127D4|32|Weapon use count (arena)
127F4|4|Unknown (padding?)
127F8|4|Play time
127FC|160|Hunter's journal 1
...|...|...
12D9C|160|Hunter's journal 10
12E3C|32|Awards
12E5C|10|Monster log 1
...|...|...
130FA|10|Monster log 68
13104|160|Unknown
131A4|20|Arena log 1
...|...|...
132D0|20|Arena log 16
132E4|990|Unknown
136C2|2|Main Palico weapon
136C4|24|Main Palico name
136DC|30|Unknown
136FA|1|Main Palico clothing (bit 0), ears (bits 1-2), tail types (bits 3-4)
136FB|1|Main Palico eye type
136FC|1|Main Palico coat type
136FD|9|Unknown
13706|1|Main Palico head
13707|1|Main Palico chest
13708|2|Main Palico coat color
1370A|2|Main Palico clothing color
1370C|2|Unknown
1370E|24|Sub Palico name
13726|60|Unknown
13744|1|Sub Palico clothing (bit 0), ears (bits 1-2), tail types (bits 3-4)
13745|1|Sub Palico eye type
13746|1|Sub Palico coat type
13747|9|Unknown
13750|1|Sub Palico head
13751|1|Sub Palico chest
13752|2|Sub Palico coat color
13754|2|Sub Palico clothing color
13756|2|Unknown
13758|20|Main Palico forte counts
1376C|148|Unknown

##StreetPass Palico Section
Offset (Hex)|Size|Description
------------|----|-----------
13800|192|Palico

##StreetPass Guild Quest Section
Offset (Hex)|Size|Description
------------|----|-----------
138C0|304|Guild quest

##Guild Quest
Offset (Hex)|Size|Description
------------|----|-----------
000|24|Original owner name
025|1|Relic weapon type (0=ig 1=gs 2=sns 3=ln 4=hm 5=bg)
026|1|Relic armor series (0-5=original 6-11=tri 12-17=freedom)
027|1|Relic armor type (0=body 1=arms 2=waist 3=legs 4=head)
028|1|Boss monster ID 1
031|1|Boss monster spawn area 1
050|1|Boss monster ID 2
059|1|Boss monster spawn area 2
078|1|gq intruder id
081|1|gq intruder spawn area
0F0|1|gq boss1 other area
0F1|1|gq boss1 sleep area
0F2|5|gq boss1 spawn subareas
0F7|1|gq boss2 other area
0F8|1|gq boss2 sleep area
0F9|5|gq boss2 spawn subareas
0FE|1|gq intruder other area
0FF|1|gq intruder sleep area
100|5|gq intruder spawn subareas
114|1|gq area1 map
115|1|gq area1 entrance
116|1|gq area1 exit
118|1|gq area2 map
119|1|gq area2 entrance
11A|1|gq area2 exit
11C|1|gq area3 map
11D|1|gq area3 entrance
11E|1|gq area3 exit
120|1|gq area4 map
121|1|gq area4 entrance
122|1|gq area4 exit
124|1|gq area5 map
125|1|gq area5 entrance
126|1|gq area5 exit
128|1|gq level initial
129|1|gq level
12B|1|gq boss1 frenzy(1frenzyStart? 3frenzy 9apex)
12C|1|gq boss2 frenzy
12D|1|gq intruder frenzy

