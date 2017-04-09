## Header

Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Magic
0004|4|Unknown
0008|4|Offset to [area](#area) 1
...|...|...
0054|4|Offset to [area](#area) 20

## Area

Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Magic
0004|4|Unknown
0008|4|Count of [small monsters](#small-monster)

## Small Monster

Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Monster ID
0004|36|Unknown

