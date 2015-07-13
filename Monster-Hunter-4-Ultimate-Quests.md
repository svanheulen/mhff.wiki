#MIB Header
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Offset to the flags in this header
0004|4|Magic string "v005"
0008|4|Offset to [supply boxes](#supply-boxes)
000C|4|Unknown (sub quest related)
0010|4|Unknown
0014|4|Unknown
0018|4|Unknown
001C|4|Offset to main [reward box](#reward-boxes)
0020|4|Offset to unknown [reward box](#reward-boxes)
0024|4|Offset to sub [reward box](#reward-boxes)
0028|4|Offset to [large monsters](#large-monsters)
002C|4|Offset to small monsters
0030|4|Offset to intruder monsters
0034|8|Large monster stats
003C|8|Large monster stats
0044|8|Large monster stats
004C|8|Large monster stats
0054|8|Large monster stats
005C|8|Small monster stats
0064|4|Unknown
0068|4|Unknown
006C|4|Unknown
0070|4|Unknown
0074|4|Main hunter rank points
0078|4|Unknown
007C|4|Sub hunter rank points
0080|4|Unknown
0084|4|Unknown
0088|1|Unknown
0089|1|Unknown
008A|1|Carve Table (00=Arena, 01=LR, 02=HR, 03=G)
008B|1|Unknown 
008C|4|Unknown
0090|4|Unknown
0094|4|Unknown
0098|4|Unknown
009C|4|Unknown
00A0|4|Flags
00A4|4|Posting fee
00A8|4|Main reward
00AC|4|Main reward cart penalty
00B0|4|Sub reward
00B4|4|Time in minutes
00B8|4|Probability of intruder monster
00BC|4|Offset to text
00C0|2|ID
00C2|2|Star ranking
00C4|1|Map
00C5|1|Requirement to join
00C6|1|Requirement to join
00C7|1|Unknown
00C8|4|Unknown
00CC|4|Main objective type
00D0|2|Main objective ID
00D2|2|Main objective count
00D4|4|Main objective type
00D8|2|Main objective ID
00DA|2|Main objective count
00DC|4|Sub objective type
00E0|2|Sub objective ID
00E2|2|Sub objective count
00E4|4|Offset to armor/item presets
00E8|2|Objective icon ID
00EA|2|Objective icon ID
00EC|2|Objective icon ID
00EE|2|Objective icon ID
00F0|2|Objective icon ID
00F2|2|Unknown

#Supply Boxes
Offset (Hex)|Size|Description
------------|----|-----------
0000|1|Supply box ID
0001|1|Number of slots in the supply box
0002|2|Unknown
0004|4|Offset to [supply box items](#supply-box-items)

#Supply Box Items
Offset (Hex)|Size|Description
------------|----|-----------
0000|2|Item ID
0002|2|Item count

#Reward Boxes
Offset (Hex)|Size|Description
------------|----|-----------
0000|1|Unknown
0001|1|Unknown
0002|2|Unknown
0004|4|Offset to [reward box items](#reward-box-items)

#Reward Box Items
Offset (Hex)|Size|Description
------------|----|-----------
0000|2|Probability of item
0002|2|Item ID
0004|2|Item count

#Large Monsters
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Offset to [large monster definitions](#large-monster-definitions)

#Large Monster Definitions
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Large monster ID
0004|4|Spawn count
0008|1|Spawn condition
0009|1|Spawn map area
000A|1|Unknown
000B|1|Unknown (size related)
000C|1|Unknown (size related)
000D|1|Unknown
000E|1|Unknown
000F|1|Frenzy status
0010|4|Floating point X position
0014|4|Floating point Y position
0018|4|Floating point Z position
001C|4|Unknown
0020|4|Unknown
0024|4|Unknown

@ monster offset
```C
int areas_offset;
...
```

@ intruder offset
```C
int probability;
int boss_type;
int spawn_quantity;
char unknown;
int spawn_area;
int unknown[6];
```

@ boss / monster stats
```C
short size_percentage;
char size_variation;
char health;
char attack;
char defense;
char stamina;
char unknown;
```

@ areas offset
```C
int monster_group_offset;
...
```

@ monster group offset
```C
int monster_type;
int monster_quantity;
char spawn_condition;
char spawn_area;
char unknown[6];
float unknown[3];
int unknown[3];
```

@ challenge quest offset
```C
int unknown[7];
char weapon[28];
char chest[28];
char waist[28];
char arms[28];
char legs[28];
char head[28];
char talisman[28];
int unknown;
short item_id;
short count;
...
```

@ text offset
```C
int language1_offset;
int language2_offset;
int language3_offset;
int language4_offset;
int language5_offset;
```

@ language offset
```C
int title_offset;
int success_offset;
int failure_offset;
int summary_offset;
int main_monsters_offset;
int client_offset;
int sub_quest_offset;
```

@ title offset
```C
short[32] title; // Each short represents a Unicode character
```
