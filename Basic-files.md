# "Basic" files

## Internal include (headers/basic.h)

 - common/header.h
 - [common/struct.h](https://github.com/lLouu/Custom-Compression-System/wiki/Struct.h)

 - [prototype/error_proto.h](https://github.com/lLouu/Custom-Compression-System/wiki/Error-files)

## External include (headers/prototype/basic_proto.h)

 - ../common/header.h
 - [../common/struct.h](https://github.com/lLouu/Custom-Compression-System/wiki/Struct.h)

 - [../prototype/error_proto.h](https://github.com/lLouu/Custom-Compression-System/wiki/Error-files)

## Public functions
 - occurence* create_occ()
 - huffman* create_tree()
 - node_list* create_list()
 - char_SLL* create_char()
 - dico* create_dico()
 - void free_occ(occurence* o)
 - void free_tree(huffman* h)
 - void free_list(node_list* n)
 - void free_char(char_SLL* c)
 - void free_dico(dico* d)
 - int secure_size(const char_SLL* c)
 - char_SLL* copy(const char_SLL* original);