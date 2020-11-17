# Create Functions

The create functions are define in [basic files](https://github.com/lLouu/Custom-Compression-System/wiki/Basic-files) and are linked to the structures in [struct.h](https://github.com/lLouu/Custom-Compression-System/wiki/Struct.h)

### occurence* create_occ()
Function which create a new allocated occurence structure node with 0 values and no following nodes

### huffman* create_tree()
Function which create a new allocated huffman tree structure node with 0 values and no following nodes

### node_list* create_list()
Function which create a new allocated node list structure node with a, allocated tree created by create_tree() and no following node

### char_SLL* create_char()
Function which create a new allocated char_SLL structure node with 0 values and no following node

### dico* create_dico()
Function which create a new allocated dictionary structure node with 0 values, no code allocated and no following nodes