##Header
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Unknown (float, 200.6)
0004|4|Unknown (int, 1)
0008|4|Unknown (int, 0)
000C|4|[Quest ID](#quest-id)
0010|1|Type (0 = hunt, 1 = slay, 2 = capture, 3 = deliver, 4 = hunt-a-thon, 5 = marathon)
0011|1|Village (options are 1-11)
0012|1|Star (special permit add 0x64)
0013|1|Rank (0 = offline low, 1 = online low, 3 = online high)
0014|1|Map (night add 0x64)
0015|1|Unknown
0016|1|Time
0017|1|Defeats
0018|5|Unknown
001D|1|Urgent
001E|2|Unknown
0020|1|Intruder
0021|10|Unknown
002B|1|Main objective type
002C|2|Main objective target
002E|1|Main objective count
002F|9|Unknown
0038|1|Subquest type
0039|3|Unknown
003C|2|Subquest target
003E|1|Subquest count
003F|4|Unknown
0043|4|Fee
0047|4|Village points
004B|4|Main objective reward
004F|4|Subquest reward
0053|4|Main objective academy points
0057|4|Unknown
005B|4|Subquest academy points
005F|4|Main objective HR points
0063|4|Subquest HR points
0067|23|Unknown
007E|21|Boss monster 1
0093|21|Boss monster 2
00A8|21|Boss monster 3
00BD|21|Boss monster 4
00D2|21|Boss monster 5
00E7|4|Unknown
00EB|4|Unknown
00EF|4|Unknown
00F3|9|Unknown (Supply delivery condition?)
00FC|9|Unknown
0106|9|Unknown
010F|32|Unknown
012F|1|Quest icon 1
0130|1|Quest icon 2
0131|1|Quest icon 3
0132|1|Quest icon 4
0133|1|Quest icon 5
0134|4|Unknown
0138|68|[File reference](#file-reference) to messages
017C|68|[File reference](#file-reference) to [boss monster](MHX-rSetEmMain-Format) 1
01C0|68|[File reference](#file-reference) to [boss monster](MHX-rSetEmMain-Format) 2
0204|68|[File reference](#file-reference) to [boss monster](MHX-rSetEmMain-Format) 3
0248|68|[File reference](#file-reference) to [boss monster](MHX-rSetEmMain-Format) 4
028C|68|[File reference](#file-reference) to [boss monster](MHX-rSetEmMain-Format) 5
02D0|68|[File reference](#file-reference) to small monsters 1
0314|68|[File reference](#file-reference) to small monsters 2
0358|68|[File reference](#file-reference) to small monsters 3
039C|68|[File reference](#file-reference) to [reward box](MHX-rRem-Format) 1
03E0|68|[File reference](#file-reference) to [reward box](MHX-rRem-Format) 2
0424|68|[File reference](#file-reference) to [reward box](MHX-rRem-Format) 3
0468|68|[File reference](#file-reference) to [reward box](MHX-rRem-Format) 4
04AC|68|[File reference](#file-reference) to [reward box](MHX-rRem-Format) 5
04F0|68|[File reference](#file-reference) to [supply box](MHX-rSupplyList-Format)
0534|4|Unknown

##Quest ID
If you convert the quest ID to a decimal number it will be in this format `ABCDDEE`

Section|Description
-------|-----------
A|DLC (0 = normal, 1 = DLC)
B|Palico (0 = normal, 1 = nyanter)
C|Type (0 = offline, 1 = online, 2 = arena, 3 = training, 4 = special permit)
DD|Star or special permit monster
EE|Quest number or special permit level

##File Reference
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|File type code
0004|64|File path

