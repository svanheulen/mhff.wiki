##Header
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Unknown (float, 200.6)
0004|4|Unknown (int, 1)
0008|4|Unknown
000C|4|Quest ID
0010|51|Unknown
0043|4|Fee
0047|4|Unknown
004B|4|Main objective reward
004F|4|Subquest reward
0053|12|Unknown
005F|4|Hunter Rank Points
0061|27|Unknown
007E|21|Boss monster 1
0093|21|Boss monster 2
00A8|21|Boss monster 3
00BD|21|Boss monster 4
00D2|21|Boss monster 5
00E7|72|Unknown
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

##File Reference
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|File type code
0004|64|File path

