# Option_struct.h

## Basic information
##### Location
headers/common/
##### Size
1 ko

## Content
#### struct option (typedef option)
list of the options
#### char mode
0 for decompression ; 1 for compression
#### char* source
The path to the source file for compression, or the the source folder for decompression
#### char* out
The path to the output file for decompression, or the the source folder for compression
#### char* compress_file_name
The name of the compressed_file
#### char* tree_file_name
The name of the tree_file