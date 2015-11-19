##TEX Header
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Magic
0004|4|Version (bits 0-11), unknown (bits 12-23), size shift (bits 24-27), [cube map](#cube-map-data) (bits 28-31)
0008|4|Mipmap count (bits 0-5), width (bits 6-18), height (bits 19-31)
000C|1|[Texture count](#texture-offsets)
000D|1|[Color type](#pixel-data)
000E|2|Unknown (bits 0-12), padding (13-15)

##Cube Map Data
Offset (Hex)|Size|Description
------------|----|-----------
0000|108|Unknown

##Texture Offsets
Offset (Hex)|Size|Description
------------|----|-----------
0000|4|Offset to [pixel data](#pixel-data)

##Pixel Data
Color Type|Description
----------|-----------
0001|16 bits per pixel, 4444 ABGR
0002|16 bits per pixel, 1555 ABGR
0003|32 bits per pixel, 8888 ABGR
0004|16 bits per pixel, 565 BGR
0005|8 bits per pixel, 8 L
0007|16 bits per pixel, 88 AL
000B|8 bytes per block, ETC1
000C|16 bytes per block, 4bit alpha with ETC1

