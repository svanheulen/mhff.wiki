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
00028|576|Unknown
00268|4|Armor pigment
0026C|4|Armor pigment
00270|4|Armor pigment
00274|4|Armor pigment
00278|4|Armor pigment
0027C|4|Armor pigment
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
01486|12769|Unknown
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
18777|863669|Unknown

##Items
Item lists are bit packed with each item being 18 bits long. The 11 low bits are the item ID and the 7 high bits are the item count.

