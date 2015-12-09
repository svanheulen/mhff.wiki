##Header
Offset (Hex)|Size|Description
------------|----|-----------
00000|4|Unknown
00004|4|Unknown
00008|4|Offset to unknown
0000C|4|Offset to DLC
00010|4|Offset to first [character](#character)
00014|4|Offset to second [character](#character)
00018|4|Offset to third [character](#character)

##Character
Offset (Hex)|Size|Description
------------|----|-----------
00000|32|Name
00020|4|Play time
00024|4|Funds
00028|2|Hunter rank?
0002A|1|Unknown
0002B|1|Unknown
0002C|2|Hunter art 1
0002E|2|Hunter art 2
00030|2|Hunter art 3
00032|218|Unknown
0010C|48|Equipped weapon
0013C|48|Equipped head
0016C|48|Equipped chest
0019C|48|Equipped arms
001CC|48|Equipped waist
001FC|48|Equipped legs
0022C|48|Equipped talisman
0025C|1|Weapon type
0025D|1|Voice
0025E|1|Eye color
0025F|1|Clothing
00260|1|Gender
00261|1|Hunting style
00262|1|Hairstyle
00263|1|Face
00264|1|Features
00265|3|Unknown
00268|4|Chest armor pigment
0026C|4|Arms armor pigment
00270|4|Waist armor pigment
00274|4|Legs armor pigment
00278|4|Head armor pigment
0027C|4|Skin color
00280|4|Hair color
00284|4|Features color
00288|4|Clothing color
0028C|4|Unknown
00290|3150|[Item](#items) box slots 1-1400
00EDE|170|Item set 1
...|...|...
01384|170|Item set 8
0142E|72|Inventory [item](#items) slots 1-32
01476|4|Unknown
0147A|4|Funds
0147E|4|Unknown
01482|4|Academy points
01486|4|Beruna points
0148A|4|Kokoto points
0148E|4|Pokke points
01492|4|Yukumo points
01496|12753|Unknown
04667|36|Equipment box slot 1
...|...|...
10B32|36|Equipment box slot 1400
10B47|36|Palico equipment box slot 1
...|...|...
16D93|36|Palico equipment box slot 700
16DB7|136|Equipment set 1
...|...|...
1826F|136|Equipment set 40
182F7|48|Palico equipment set 1
...|...|...
18747|48|Palico equipment set 24
18777|27|Unknown
18792|4|Play time
18796|3108|Unknown
193BA|1|Weapon type
193BB|1|Voice
193BC|1|Eye color
193BD|1|Clothing
193BE|1|Gender
193BF|1|Hunting style
193C0|1|Hairstyle
193C1|1|Face
193C2|1|Features
193C3|3|Unknown
193C6|4|Chest armor pigment
193CA|4|Arms armor pigment
193CE|4|Waist armor pigment
193D2|4|Legs armor pigment
193D6|4|Head armor pigment
193DA|4|Skin color
193DE|4|Hair color
193E2|4|Features color
193E6|4|Clothing color
193EA|3|Unknown
193ED|32|Name
1940D|25|Unknown
19426|319|Palico 1
...|...|...
1DDAB|319|Palico 60
1DEEA|319|Palico for hire 1
...|...|...
1FB93|319|Palico for hire 24
1FCD2|117|Unknown
1FD47|32|Feni name
1FD67|32|Kokoto poogie name
1FD87|32|Pokke poogie name
1FDA7|32|Yukumo poogie name
1FDC7|215|Unknown
1FE9E|5208|Guild card 1
...|...|...
9DCA6|5208|Guild card 100
9F0FE|5208|Player guild card
A0556|4400|Unknown
A1686|260400|Unknown
E0FB6|1800|Unknown
E16BE|276|Unknown
E17D2|13800|Unknown
E4DBA|1800|Unknown
E54C2|22700|Unknown
EAD6E|60|Shout out 1
...|...|...
EB2D2|60|Shout out 24
EB30E|60|Automatic shout out 1
...|...|...
EB4EE|60|Automatic shout out 9
EB52A|2|Unknown

##Items
Item lists are bit packed with each item being 18 bits long. The 11 low bits are the item ID and the 7 high bits are the item count.

