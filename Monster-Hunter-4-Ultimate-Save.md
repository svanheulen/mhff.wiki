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
00038|4|Play time (MH4G)
0003C|4|Play time (MH4)
00040|28|Equipped [weapon](Monster-Hunter-4-Ultimate-Equipment-Structure#weapons)
0005C|28|Equipped chest [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
00078|28|Equipped arms [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
00094|28|Equipped waist [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
000B0|28|Equipped legs [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
000CC|28|Equipped head [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
000E8|28|Equipped [talisman](Monster-Hunter-4-Ultimate-Equipment-Structure#talismans)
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
0173E|28|[Equipment](Monster-Hunter-4-Ultimate-Equipment-Structure) box slot 1
...|...|...
0BB32|28|[Equipment](Monster-Hunter-4-Ultimate-Equipment-Structure) box slot 1500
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
0DCA8|304|Registered [guild quest](Monster-Hunter-4-Ultimate-Guild-Quest) 1
...|...|...
0E758|304|Registered [guild quest](Monster-Hunter-4-Ultimate-Guild-Quest) 10
0E888|24|Unknown
0E8A0|4|Caravan points
0E8A4|12|Unknown
0E8B0|264|[Expedition](Monster-Hunter-4-Ultimate-Guild-Quest) (low)
0E9B8|264|[Expedition](Monster-Hunter-4-Ultimate-Guild-Quest) (high)
0EAC0|264|[Expedition](Monster-Hunter-4-Ultimate-Guild-Quest) (g-rank)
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
1262C|2|Completed G-rank quests
1262E|2|Unknown (completed something?)
12630|28|Equipped [weapon](Monster-Hunter-4-Ultimate-Equipment-Structure#weapons)
1264C|28|Equipped chest [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
12668|28|Equipped arms [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
12684|28|Equipped waist [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
126A0|28|Equipped legs [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
126BC|28|Equipped head [armor](Monster-Hunter-4-Ultimate-Equipment-Structure#armor)
126D8|28|Equipped [talisman](Monster-Hunter-4-Ultimate-Equipment-Structure#talismans)
126F4|4|Unity level
126F8|4|StreetPass tags
126FC|126|Greeting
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
1278C|8|Unique ID
12794|1|Unknown
12795|1|Unknown
12796|32|Weapon use count (caravan)
127B6|32|Weapon use count (guild hall)
127D6|32|Weapon use count (arena)
127F6|2|Unknown (padding)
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
132E4|144|Unknown (16 items, 9 bytes each)
13374|832|Unknown (26 items, 32 bytes each)
136B4|4|Unknown
136B8|4|Main Palico total experience
136BC|5|Unknown (ability?)
136C1|1|Unknown (team attack?)
136C2|2|Main Palico weapon
136C4|74|Main [Palico](#guild-card-palico)
1370E|74|Sub [Palico](#guild-card-palico)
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
1376C|4|Unknown
13770|1|Unknown
13771|1|Unknown (determines if greeting is 0x36 or 0x7e bytes long)
13772|142|Unknown

###StreetPass Palico Section
Offset (Hex)|Size|Description
------------|----|-----------
13800|192|Palico

###StreetPass Guild Quest Section
Offset (Hex)|Size|Description
------------|----|-----------
138C0|304|[Guild quest](Monster-Hunter-4-Ultimate-Guild-Quest)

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
02F|1|Unknown (team attack?)
030|2|Unknown
032|2|Unknown (sub [xxx2], rest [4xxx], train [5xxx], deploy [Cxxx])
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
04A|30|Custom greeting
068|2|Unknown
06A|1|Forte skill 1, quest skill 1
06B|1|Forte skill 2, quest skill 2
06C|1|Forte skill 3, quest skill 3
06D|1|Forte skill 4, signature skill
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

##Hunter's Journal
Offset (Hex)|Size|Description
------------|----|-----------
000|1|Day
001|1|Month
002|2|Year
...|...|...

##Monster Log
Offset (Hex)|Size|Description
------------|----|-----------
000|2|Kill count
002|2|Capture count
004|2|Largest size
006|2|Smallest size
008|2|Crowns

##Arena Log
Offset (Hex)|Size|Description
------------|----|-----------
000|4|Log 1
004|4|Log 2
008|4|Log 3
00C|4|Log 4
010|4|Log 5

##Guild Card Palico
Offset (Hex)|Size|Description
------------|----|-----------
000|24|Name
018|30|Custom greeting
036|1|Clothing type (bit 0), ears type (bits 1-2), tail type (bits 3-4)
037|1|Eye type
038|1|Coat type
039|1|Voice
03A|1|Default greeting
03B|1|Forte
03C|1|Forte skill 1
03D|1|Forte skill 2, quest skill 1
03E|1|Forte skill 3, quest skill 2
03F|1|Forte skill 4, quest skill 3
040|1|Meownster Hunter skill
041|1|Casting machine skill
042|1|Equipment ID (head)
043|1|Equipment ID (chest)
044|2|Coat color (16bit 565 BGR)
046|2|Clothing color (16bit 565 BGR)
048|2|Unknown (= Palico @ 032)

