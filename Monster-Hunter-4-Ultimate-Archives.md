##ARC Header
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Magic
0004|2|Unknown
0006|2|[File count](#file-entry)
0008|4|Unknown

##File Entry
Offset (Hex)|Size|Description
------------|----|-----------
0000|64|File name (ASCII string)
0040|4|File type
0044|4|Compressed file size
0048|4|Unknown
004C|4|[File offset](#file-data)

##File Data
File data is compressed with DEFLATE (zlib)

