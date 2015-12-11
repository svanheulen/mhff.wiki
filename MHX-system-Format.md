##Header
Offset (Hex)|Size|Description
------------|----|-----------
00000|4|Unknown
00004|1|First character slot (0 = unused, 1 = used)
00005|1|Second character slot (0 = unused, 1 = used)
00006|1|Third character slot (0 = unused, 1 = used)
00007|1|Last loaded character slot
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
00028|2|Hunter rank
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
01476|4|HR points
0147A|4|Funds
0147E|4|Unknown
01482|4|Academy points
01486|4|Beruna points
0148A|4|Kokoto points
0148E|4|Pokke points
01492|4|Yukumo points
01496|1|Unknown
01497|1|Arzuros special permits
01498|1|Lagombi special permits
01499|1|Daimyo Hermitaur special permits
0149A|1|Rathian special permits
0149B|1|Tetsucabra special permits
0149C|1|Nargacuga special permits
0149D|1|Uragaan special permits
0149E|1|Yian Garuga special permits
0149F|1|Rathalos special permits
014A0|1|Zinogre special permits
014A1|1|Tigrex special permits
014A2|1|Dinovaldo special permits
014A3|27|Unknown
014BE|1|Quests completed in Ancient Forest (day)
014BF|1|Quests completed in Ancient Forest (night)
014C0|1|Quests completed in Forest and Hills (day)
014C1|1|Quests completed in Forest and Hills (night)
014C2|1|Quests completed in Snowy Mountains (day)
014C3|1|Quests completed in Snowy Mountains (night)
014C4|1|Quests completed in Misty Peaks (day)
014C5|1|Quests completed in Misty Peaks (night)
014C6|1|Quests completed in Dunes (day)
014C7|1|Quests completed in Dunes (night)
014C8|1|Quests completed in Deserted Island (day)
014C9|1|Quests completed in Deserted Island (night)
014CA|1|Quests completed in Swamp (day)
014CB|1|Quests completed in Swamp (night)
014CC|1|Quests completed in Volcano (day)
014CD|1|Quests completed in Volcano (night)
014CE|1|Quests completed in Ancestral Steppe (day)
014CF|1|Quests completed in Ancestral Steppe (night)
014D0|1|Quests completed in Primal Forest (day)
014D1|1|Quests completed in Primal Forest (night)
014D2|1|Quests completed in Frozen Seaway (day)
014D3|1|Quests completed in Frozen Seaway (night)
014D4|1|Quests completed in Volcanic Hollow (day)
014D5|1|Quests completed in Volcanic Hollow (night)
014D6|1|Quests completed in Tower (day)
014D7|1|Quests completed in Tower (night)
014D8|1|Quests completed in Sanctuary (day)
014D9|1|Quests completed in Sanctuary (night)
014DA|1|Quests completed in Ingle Isle (day)
014DB|1|Quests completed in Ingle Isle (night)
014DC|1|Quests completed in Polar Field (day)
014DD|1|Quests completed in Polar Field (night)
014DE|1|Quests completed in Sacred Mountain (day)
014DF|1|Quests completed in Sacred Mountain (night)
014E0|1|Quests completed in Dragon Graveyard (day)
014E1|1|Quests completed in Dragon Graveyard (night)
014E2|1|Quests completed in Arena (day)
014E3|1|Quests completed in Arena (night)
014E4|1|Quests completed in Slayground (day)
014E5|1|Quests completed in Slayground (night)
014E6|1|Quests completed in Moat Arena (day)
014E7|1|Quests completed in Moat Arena (night)
014E8|570|Unknown
01722|256|Cleared quests (bit field, 0 = not clear, 1 = clear)
01822|256|New quests (bit field, 0 = new, 1 = old)
01922|1948|Unknown
020BE|4|Unknown
020C2|16|Available crafted great swords (bit field, 0 = hidden, 1 = available)
020D2|4|Unknown
020D6|16|New crafted great swords (bit field, 0 = old, 1 = new)
020E6|4|Unknown
020EA|16|Available crafted sword & shields (bit field, 0 = hidden, 1 = available)
020FA|4|Unknown
020FE|16|New crafted sword & shields (bit field, 0 = old, 1 = new)
0210E|4|Unknown
02112|16|Available crafted hammers (bit field, 0 = hidden, 1 = available)
02122|4|Unknown
02126|16|New crafted hammers (bit field, 0 = old, 1 = new)
02136|4|Unknown
0213A|16|Available crafted lances (bit field, 0 = hidden, 1 = available)
0214A|4|Unknown
0214E|16|New crafted lances (bit field, 0 = old, 1 = new)
0215E|4|Unknown
02162|16|Available crafted heavy bowguns (bit field, 0 = hidden, 1 = available)
02172|4|Unknown
02176|16|New crafted heavy bowguns (bit field, 0 = old, 1 = new)
02186|40|Unknown
021AE|4|Unknown
021B2|16|Available crafted light bowguns (bit field, 0 = hidden, 1 = available)
021C2|4|Unknown
021C6|16|New crafted light bowguns (bit field, 0 = old, 1 = new)
021D6|4|Unknown
021DA|16|Available crafted long swords (bit field, 0 = hidden, 1 = available)
021EA|4|Unknown
021EE|16|New crafted long swords (bit field, 0 = old, 1 = new)
021FE|4|Unknown
02202|16|Available crafted switch axes (bit field, 0 = hidden, 1 = available)
02212|4|Unknown
02216|16|New crafted switch axes (bit field, 0 = old, 1 = new)
02226|4|Unknown
0222A|16|Available crafted gun lances (bit field, 0 = hidden, 1 = available)
0223A|4|Unknown
0223E|16|New crafted gun lances (bit field, 0 = old, 1 = new)
0224E|4|Unknown
02252|16|Available crafted bows (bit field, 0 = hidden, 1 = available)
02262|4|Unknown
02266|16|New crafted bows (bit field, 0 = old, 1 = new)
02276|4|Unknown
0227A|16|Available crafted dual blades (bit field, 0 = hidden, 1 = available)
0228A|4|Unknown
0228E|16|New crafted dual blades (bit field, 0 = old, 1 = new)
0229E|4|Unknown
022A2|16|Available crafted hunting horns (bit field, 0 = hidden, 1 = available)
022B2|4|Unknown
022B6|16|New crafted hunting horns (bit field, 0 = old, 1 = new)
022C6|4|Unknown
022CA|16|Available crafted insect glaves (bit field, 0 = hidden, 1 = available)
022DA|4|Unknown
022DE|16|New crafted insect glaves (bit field, 0 = old, 1 = new)
022EE|4|Unknown
022F2|16|Available crafted charge blades (bit field, 0 = hidden, 1 = available)
02302|4|Unknown
02306|16|New crafted charge blades (bit field, 0 = old, 1 = new)
02316|4|Unknown
0231A|192|Available crafted head armor (bit field, 2 low bits of each nibble, 0 = hidden, 1 = available)
023DA|4|Unknown
023DE|192|New crafted head armor (bit field, 2 low bits of each nibble, 0 = old, 1 = new)
0249E|4|Unknown
024A2|192|Available crafted chest armor (bit field, 2 low bits of each nibble, 0 = hidden, 1 = available)
02562|4|Unknown
02566|192|New crafted chest armor (bit field, 2 low bits of each nibble, 0 = old, 1 = new)
02626|4|Unknown
0262A|192|Available crafted arms armor (bit field, 2 low bits of each nibble, 0 = hidden, 1 = available)
026EA|4|Unknown
026EE|192|New crafted arms armor (bit field, 2 low bits of each nibble, 0 = old, 1 = new)
027AE|4|Unknown
027B2|192|Available crafted waist armor (bit field, 2 low bits of each nibble, 0 = hidden, 1 = available)
02872|4|Unknown
02876|192|New crafted waist armor (bit field, 2 low bits of each nibble, 0 = old, 1 = new)
02936|4|Unknown
0293A|192|Available crafted legs armor (bit field, 2 low bits of each nibble, 0 = hidden, 1 = available)
029FA|4|Unknown
029FE|192|New crafted legs armor (bit field, 2 low bits of each nibble, 0 = old, 1 = new)
02ABE|7081|Unknown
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
E54C2|16460|Unknown (junk?)
E950E|96|Unknown
E956E|438|Hunter for hire 1
...|...|...
EA9F6|438|Hunter for hire 13
EABAC|450|Unknown
EAD6E|60|Shout out 1
...|...|...
EB2D2|60|Shout out 24
EB30E|60|Automatic shout out 1
...|...|...
EB4EE|60|Automatic shout out 9
EB52A|2|Unknown

##Items
Item lists are bit packed with each item being 18 bits long. The 11 low bits are the item ID and the 7 high bits are the item count.

