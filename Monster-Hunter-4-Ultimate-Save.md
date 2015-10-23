##Structure of "userN" Files
###Character Section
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
0001f|3|Features color (24bit RGB)
00022|3|Hair color (24bit RGB)
00025|3|Clothing color (24bit RGB)
00028|3|Skin tone (24bit RGB)
0002B|1|Unknown (padding)
0002C|4|Hunter rank
00030|4|Total HR points
00034|4|Funds
00038|4|Play time
0003C|4|Unknown (padding)
00040|28|Equipped [weapon](Monster Huner 4 Ultimate Equipment Structure#weapons)
0005C|28|Equipped chest armor
00078|28|Equipped arms armor
00094|28|Equipped waist armor
000B0|28|Equipped legs armor
000CC|28|Equipped head armor
000E8|28|Equipped talisman
00104|2|Equipment box index for equipped weapon
00106|2|Equipment box index for equipped chest armor
00108|2|Equipment box index for equipped arms armor
0010A|2|Equipment box index for equipped waist armor
0010C|2|Equipment box index for equipped legs armor
0010E|2|Equipment box index for equipped head armor
00110|2|Equipment box index for equipped talisman
00112|78|Unknown
0015E|2|Item box slot 1, item ID
00160|2|Item box slot 1, item count
...|...|...
0173A|2|Item box slot 1400, item ID
0173C|2|Item box slot 1400, item count
0173E|28|Equipment box slot 1
...|...|...
0BB32|28|Equipment box slot 1500
0BB4E|2|Palico equipment box slot 1, equipment type
0BB50|2|Palico equipment box slot 1, equipment ID
...|...|...
0C4AA|2|Palico equipment box slot 600, equipment type
0C4AC|2|Palico equipment box slot 600, equipment ID
0C4AE|2|Unknown (padding)
0C4B0|232|Main [Palico](#palico)
0C598|1372|Unknown
0CAF4|2|Gunner pouch slot 1, item ID
0CAF6|2|Gunner pouch slot 1, item count
...|...|...
0CB10|2|Gunner pouch slot 8, item ID
0CB12|2|Gunner pouch slot 8, item count
0CB14|2|Item pouch slot 1, item ID
0CB16|2|Item pouch slot 1, item count
...|...|...
0CB70|2|Item pouch slot 24, item ID
0CB72|2|Item pouch slot 24, item count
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
0EBC8|1396|Unknown (guild hall hunters?)
0F13C|2|Palico leadership forte count
0F13E|2|Palico gighting forte count
0F140|2|Palico protection forte count
0F142|2|Palico support forte count
0F144|2|Palico healing forte count
0F146|2|Palico bombing forte count
0F148|2|Palico stealing forte count
0F14A|2|Palico treasure forte count
0F14C|2|Palico launching forte count
0F14E|2|Palico stamina forte count
0F150|488|Unknown
0F338|232|First stringer [Palico](#palico) 1
...|...|...
0F6D8|232|First stringer [Palico](#palico) 5
0F7C0|232|Reserve [Palico](#palico) 1
...|...|...
12428|232|Reserve [Palico](#palico) 50
12510|240|Unknown

###Guild Card Section
Offset (Hex)|Size|Description
------------|----|-----------
12600|1|Unknown (crown?)
12601|1|Middle title
12602|2|First title
12604|2|Last title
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
12630|28|Equipped weapon
1264C|28|Equipped chest armor
12668|28|Equipped arms armor
12684|28|Equipped waist armor
126A0|28|Equipped legs armor
126BC|28|Equipped head armor
126D8|28|Equipped talisman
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
1319A|10|Monster log 82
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
13708|2|Main Palico coat color (16bit 565 BGR)
1370A|2|Main Palico clothing color (16bit 565 BGR)
1370C|2|Unknown
1370E|24|Sub Palico name
13726|30|Unknown
13744|1|Sub Palico clothing (bit 0), ears (bits 1-2), tail types (bits 3-4)
13745|1|Sub Palico eye type
13746|1|Sub Palico coat type
13747|9|Unknown
13750|1|Sub Palico head
13751|1|Sub Palico chest
13752|2|Sub Palico coat color (16bit 565 BGR)
13754|2|Sub Palico clothing color (16bit 565 BGR)
13756|2|Unknown
13758|2|Palico leadership forte count
1375A|2|Palico gighting forte count
1375C|2|Palico protection forte count
1375E|2|Palico support forte count
13760|2|Palico healing forte count
13762|2|Palico bombing forte count
13764|2|Palico stealing forte count
13766|2|Palico treasure forte count
13768|2|Palico launching forte count
1376A|2|Palico stamina forte count
1376C|148|Unknown

###StreetPass Palico Section
Offset (Hex)|Size|Description
------------|----|-----------
13800|192|Palico

###StreetPass Guild Quest Section
Offset (Hex)|Size|Description
------------|----|-----------
138C0|304|Guild quest

##Palico
Offset (Hex)|Size|Description
------------|----|-----------
000|24|Name
018|8|Unique ID
020|4|Coat color (32bit RGBA)
024|4|Clothing color (32bit RGBA)
028|1|Coat type
029|1|Clothing type
02A|1|Eyes type
02B|1|Ears type
02C|1|Tail type
02D|1|Voice
02E|1|Forte
02F|1|Team attack
030|4|Unknown
034|2|Equipment type (weapon)
036|2|Equipment ID (weapon)
038|2|Equipment type (chest)
03A|2|Equipment ID (chest)
03C|2|Equipment type (head)
03E|2|Equipment ID (head)
040|2|Palico equipment box index for equipped weapon
042|2|Palico equipment box index for equipped chest
044|2|Palico equipment box index for equipped head
046|2|Unknown
048|1|Enthusiasm
049|1|Default greeting
04A|28|Custom greeting
068|4|Unknown
06A|1|Quest skill 1
06B|1|Quest skill 2
06C|1|Quest skill 3
06D|1|Unknown (padding)
06E|1|Meownster Hunter skill
06F|1|Casting machine skill
070|4|Total experience
074|4|Unknown
078|8|Namegiver unique ID
080|24|Namegiver name
098|24|Unknown
0B0|8|Former master unique ID
0B8|24|Former master name
0D0|24|Unknown

##Guild Quest
Offset (Hex)|Size|Description
------------|----|-----------
000|24|Original owner name
018|13|Unknown
025|1|Weapon type bias (0=ig 1=gs 2=sns 3=ln 4=hm 5=bg)
026|1|Armor series bias (0-5=original 6-11=tri 12-17=freedom)
027|1|Armor type bias (0=chest 1=arms 2=waist 3=legs 4=head)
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

