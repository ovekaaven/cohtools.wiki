# The PIGG Texture File Format

A PIGG texture file contains a texture image in a fairly standard format (like DDS or JPG), but it starts with a metadata block, which can get inserted into the metadata blocks of the PIGG file.

The file starts with a metadata header of size 20h:

 Offset | Size | Type  | Description
--------|------|-------|-------------
0       | 4    | dword | Size of metadata block (including this field)
4       | 4    | dword | Size of texture image file
8       | 4    | dword | Texture width
c       | 4    | dword | Texture height
10      | 4    | dword | Unknown
14      | 4    | dword | Unknown
18      | 4    | dword | Unknown
1c      | 4    | dword | Signature (32585400h, aka "TX2")

The metadata header is followed by the original image filename, in the form of a null-terminated string. The meaning of any further metadata is currently unknown.
