# Free Functions

The create functions are define in [basic files](https://github.com/lLouu/Custom-Compression-System/wiki/Basic-files) and are linked to the structures in [struct.h](https://github.com/lLouu/Custom-Compression-System/wiki/Struct.h)

#### void free_occ(occurence* o)
Free all the node of the given occurence tree

#### void free_tree(huffman* h)
Free all the node of the given huffman tree

#### void free_list(node_list* n)
Free all the node and all the huffman tree of a node_list list

#### void free_char(char_SLL* c)
Free all the node of a char_SLL list

#### void free_dico(dico* d)
Free all the node of a dictionary tree