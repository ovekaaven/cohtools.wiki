# The PIGG File Format

A PIGG file is a collection of compressed files, much like a Zip file. However, for certain types of files, such as textures and geometry, it also stores an associated metadata block. This metadata block seems to simply be the header portion of the file itself, so it's not required for decompression. It probably exists just to let the game get the essential properties of each of its assets without having to decompress the whole thing.

Each PIGG file starts with a file header, size 10h:

 Offset | Size | Type  | Description
--------|------|-------|-------------
0       | 4    | dword | Signature, always 123h
4       | 2    |  word | Unknown, always 2h?
6       | 2    |  word | Unknown, always 2h?
8       | 2    |  word | Unknown, always 10h?
a       | 2    |  word | Unknown, always 30h?
c       | 4    | dword | Number of directory entries

The header is followed by all the directory entries, each of size 30h:

 Offset | Size | Type  | Description
--------|------|-------|-------------
0       | 4    | dword | Signature, always 3456h
4       | 4    | dword | Filename table index
8       | 4    | dword | Original file size
c       | 4    | dword | Original file timestamp, as UNIX time
10      | 4    | dword | Offset to file contents
14      | 4    | dword | Unknown, always 0?
18      | 4    | dword | Index of associated metadata block (>= number of metadata blocks if there's no such block)
1c      | 10h  | bytes | MD5 hash of original file
2c      | 4    | dword | Compressed file size (zero if not compressed)

Next is a filename table header, size ch:

 Offset | Size | Type  | Description
--------|------|-------|-------------
0       | 4    | dword | Signature, always 6789h
4       | 4    | dword | Number of filenames in table
8       | 4    | dword | Number of bytes in table

Each filename is encoded as follows

 Offset | Size     | Type  | Description
--------|----------|-------|-------------
0       | 4        | dword | Length of string, including terminating null byte
4       | variable | bytes | ASCII string, with terminating null byte

Next is a metadata table header, size ch:

 Offset | Size | Type  | Description
--------|------|-------|-------------
0       | 4    | dword | Signature, always 9abch
4       | 4    | dword | Number of metadata blocks in table
8       | 4    | dword | Number of bytes in table

Metadata table entries are variable width and may be compressed. To accommodate the variable width, each entry is handled like a variable-length string:

 Offset | Size     | Type  | Description
--------|----------|-------|-------------
0       | 4        | dword | Length of possibly-compressed metadata table entry
4       | variable | bytes | Possibly-compressed metadata table entry

A possibly-compressed metadata entry starts with a header of size 4:

 Offset | Size     | Type  | Description
--------|----------|-------|-------------
0       | 4        | dword | Length of decompressed metadata entry (including this field)

If the possibly-compressed and decompressed sizes are equal, then the entry is not compressed, and the metadata follows. Otherwise, a compression header follows, of size 8:

 Offset | Size     | Type  | Description
--------|----------|-------|-------------
0       | 4        | dword | Length of decompressed metadata
4       | 4        | dword | Length of compressed metadata

This header is then followed by zlib-compressed data.

After all these tables, the actual files finally follow, each starting at the file offset given in the directory entry. If the compressed size is not zero, then the file is zlib-compressed.