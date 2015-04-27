# Monster Hunter 4 Ultimate Textures

## Header Format

```C
char[4] magic = "MOD\x00";
short constant = 0xE6;
short bone_count;
short mesh_count;
short material_count;
int total_vertex_count;
int unknown1;
int unknown2;
int vertex_buffer_length;
int unknown3;
int unknown4;
int unknown5;
int bones_offset;
int unknown_offset;
int materials_offset;
int meshes_offset;
int vertex_buffer_offset;
int face_buffer_offset;
```

## Mesh Data

```C
short unknown1;
short vertex_count;
int unknown2;
short unknown3;
char vertex_size;
char vertex_type;
int vertex_start_index;
int vertex_buffer_offset;
int unknown5;
int face_start_index;
int face_count;
int unknown6;
int unknown7;
int unknown8;
int unknown9;
```

## Code

Looking at the disassembled code for Monster Hunter 4 Ultimate, the function that parses the MOD header starts at 0x006804A8