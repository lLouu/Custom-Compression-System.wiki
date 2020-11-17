# "Error" files

## Internal include (headers/error.h)
 - [common/header.h](https://github.com/lLouu/Custom-Compression-System/wiki/Header)
 - <math.h>

## Internal definition
 - ONE_ONE "basic.c"
 - ONE_TWO "error.c"
 - ONE_THREE "options.c"
 - TWO_ONE "dictionary.c"
 - TWO_TWO "tree.c"
 - THREE_ONE "encrypt.c"
 - THREE_TWO "decrypt.c"
 - FOUR_ONE "main.c"
 - UNKNOWN_FILE "File not registered"


 - SLL_LOOP_MESSAGE "SLL LOOP ERROR : A looping SLL has been detected"
 - FILE_NOT_FOUND_MESSAGE "FILE NOT FOUND : One of the file has not been open successfully"
 - CORRUPTION_MESSAGE "CORRUPTION ERROR : A sign of file corruption has been detected"
 - INVALID_INPUT_MESSAGE "INVALID INPUT : One of the input given is not the one expected"
 - INCOMPLETE_OPTION_MESSAGE "INCOMPLETE OPTION (Warning) : Your option file is incomplete. Default values are used"
 - UNKNOWN_ERROR "Error not defined"

## External include (headers/prototype/error_proto.h)
**No External Include**

## Public functions
 - [void error(const int code_error, const int file_weight, const int file_id, const int error_id)](https://github.com/lLouu/Custom-Compression-System/wiki/error)