# "Dictionary" files

## Internal include (headers/dictionary.h)
 - prototype/tree_proto.h

## External include (headers/prototype/dictionary_proto.h)
 - basic_proto.h

## Public functions
 - void register_dico(FILE* output_file, const dico* d)
 - void register_tree(FILE* output_file, const huffman* tree)
 - dico* compute_dico(const char* input_path, const char* output_path)