# "Options" files

## Internal include (headers/options.h)
 - [common/header.h](https://github.com/lLouu/Custom-Compression-System/wiki/Header)
 - [common/option_struct.h](https://github.com/lLouu/Custom-Compression-System/wiki/option_struct.h)
 - [prototype/error_proto.h](https://github.com/lLouu/Custom-Compression-System/wiki/Error-files)

## External include (headers/prototype/options_proto.h)
 - [../common/option_struct.h](https://github.com/lLouu/Custom-Compression-System/wiki/option_struct.h)

## Public functions
 - [void read_option_file(option* buffer, const char* option_path)](https://github.com/lLouu/Custom-Compression-System/wiki/read_option_file)
 - [void free_option(option* o)](https://github.com/lLouu/Custom-Compression-System/wiki/free_option)
 - [char* get_compress_path(option* o)](https://github.com/lLouu/Custom-Compression-System/wiki/get-*-path)
 - [char* get_tree_path(option* o)](https://github.com/lLouu/Custom-Compression-System/wiki/get-*-path)