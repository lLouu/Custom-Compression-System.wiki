# "Options" files

## Internal include (headers/options.h)
 - common/header.h
 - [common/option_struct.h](https://github.com/lLouu/Custom-Compression-System/wiki/option_struct.h)
 - [prototype/error_proto.h](https://github.com/lLouu/Custom-Compression-System/wiki/Error-files)

## External include (headers/prototype/options_proto.h)
 - [../common/option_struct.h](https://github.com/lLouu/Custom-Compression-System/wiki/option_struct.h)

## Public functions
 - void read_option_file(option* buffer, const char* option_path)
 - void free_option(option* o)
 - char* get_compress_path(option* o)
 - char* get_tree_path(option* o)