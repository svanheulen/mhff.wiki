##MRL Header
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Magic string "MRL\x00"
0004|4|Magic value 0x20
0008|4|Count of items in second part
000C|4|Count of items in first part
0010|4|Unknown (check)
0014|4|Offset to first part
0018|4|Offset to second part

Offset (Hex)|Size|Description
------------|----|-----------
0000|4|File type
0004|4|Unknown (store)
0008|4|Unknown (unused)
000C|64|File path (null terminated, ASCII string)

Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Magic value 0
0004|4|Unknown
0008|4|Unknown (store)
000C|4|Unkonwn (switch 6 cases)
0010|4|Unknown (always 0xD)
0014|4|Unknown
0018|4|Unknown
001C|4|Unknown (float)
0020|4|Unknown (float)
0024|4|Unknown (float)
0028|36|Unknown (unused)

