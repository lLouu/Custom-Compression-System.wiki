# Register functions

There are two register function to write or a huffman tree, or a dictionnary AVL in a .txt file

### void register_dico(FILE* output_file, const dico* d)
Put for each node the binary code, then a separative '-' and the corresponding char. When there is a NULL value, it puts a dot

### void register_tree(FILE* output_file, const huffman* tree)
Put for each node a ":", and for each leaves its character with a '#' before.

## Location
[Dictionary Files](https://github.com/lLouu/Custom-Compression-System/wiki/Dictionary-Files)