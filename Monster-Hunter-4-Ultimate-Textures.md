# Monster Hunter 4 Ultimate Textures

## Header Format

```C
char[4] magic = "TEX\x00";
bit[12] constant = 0xA5;
bit[12] unknown1;
bit[4] size_shift;
bit[4] unknown2;

bit[6] mipmap_count;
bit[13] width;
bit[13] height;

bit[8] unknown3;
bit[8] unknown4;
bit[13] unknown5;
bit[3] padding;
```

The width, height and unknown5 are left shifted by the value in size_shift. The mipmap_count is the number of mipmaps in the texture including the main image and it is multiplied by the value in unknown3.

The value in unknown1 is checked to see if it's 0x40, 0x80 or 0x100, and the value in unknown2 is checked to see if it's 6.

After that there are a number of 32bit integers equal to the mipmap_count that give the offsets of each mipmap in the file. And after that is the actual pixel data.

## Pixel Data

There seems to be many different pixel formats, and I believe the unknown4 value in the header indicates the format.

When unknown4 is 11, the image is encoded with ETC1. It's also tiled in 4x4 blocks of the ETC1 blocks.
When unknown4 is 12, the image is encoded with ETC1 and also includes 4bit alpha for each pixel. The first 8 bytes before each ETC1 block is the alpha data.

## Code

Looking at the disassembled code for Monster Hunter 4G, the function that parses the TEX header starts at 0x00B9945C