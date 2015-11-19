##MOD Header
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Magic
0004|2|Format version
0006|2|Bone count
0008|2|Mesh count
000A|2|Material count
000C|4|Total vertex count
0010|4|Total face count
0014|4|Unknown
0018|4|Vertex buffer size
001C|4|Unknown (unused)
0020|4|Unknown count
0024|4|Used bone count
0028|4|Offset to [bones](#bones)
002C|4|Unknown offset
0030|4|Offset to [material names](#material-names)
0034|4|Offset to [mesh info](#mesh-info)
0038|4|Offset to vertex buffer
003C|4|Offset to face buffer
0040|16|Unknown
0050|4|Unknown
0054|4|Unknown
0058|4|Unknown
005C|4|Unknown (float, overwritten with 0.0)
0060|4|Unknown
0064|4|Unknown
0068|4|Unknown
006C|4|Unknown (float, overwritten with 0.0)
0070|16|Unknown

##Bones

###Section 1
Offset (Hex)|Size|Description
------------|----|-----------
0000|1|Unknown
0001|1|Unknown
0002|1|Unknown
0003|1|Unknown
0004|4|Unknown
0008|4|Unknown
000C|4|Unknown
0010|4|Unknown
0014|4|Unknown

###Section 2
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Unknown
0004|4|Unknown
0008|4|Unknown
000C|4|Unknown
0010|4|Unknown
0014|4|Unknown
0018|4|Unknown
001C|4|Unknown
0020|4|Unknown
0024|4|Unknown
0028|4|Unknown
002C|4|Unknown
0030|4|Unknown
0034|4|Unknown
0038|4|Unknown
003C|4|Unknown

###Section 3
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Unknown
0004|4|Unknown
0008|4|Unknown
000C|4|Unknown
0010|4|Unknown
0014|4|Unknown
0018|4|Unknown
001C|4|Unknown
0020|4|Unknown
0024|4|Unknown
0028|4|Unknown
002C|4|Unknown
0030|4|Unknown
0034|4|Unknown
0038|4|Unknown
003C|4|Unknown

###Section 4
Offset (Hex)|Size|Description
------------|----|-----------
0000|256|Unkown

###Section 5
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Unknown count
0004|24|Unknown

##Material Names
Offset (Hex)|Size|Description
------------|----|-----------
0000|128|Name (ASCII string)

##Mesh Info
Offset (Hex)|Size|Description
------------|----|-----------
0000|2|Unknown
0002|2|Vertex count
0004|1|Unknown
0005|1|Material ID
0006|1|Unknown
0007|1|Unknown
0008|1|Unknown
0009|1|Unknown
000A|1|Vertex size
000B|1|Vertex type
000C|4|Vertex start index
0010|4|Vertex buffer offset
0014|4|Unknown
0018|4|Face start index
001C|4|Face count
0020|4|Unknown
0024|2|Unknown
0026|2|Mesh ID
0028|4|Unknown
002C|4|Unknown

