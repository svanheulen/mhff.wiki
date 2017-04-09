## Header

Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Magic (float, 1.0)
0004|4|Count
0008|2|[Flag](#flag) 1
...|...|...
0016|2|[Flag](#flag) 8
0018|4|[Reward](#item) box slot 1
...|...|...
00B4|4|[Reward](#item) box slot 40

## Flag

Offset (Hex)|Size|Description
------------|----|-----------
0000|1|Flag ID
0001|1|Count

## Item

Offset (Hex)|Size|Description
------------|----|-----------
0000|2|Item ID
0002|1|Count
0003|1|Chance

