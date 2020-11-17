# Common Header

A common header file, located in headers/common/header.h, is used for an easier include system

## External include
 - <stdio.h>
 - <stdlib.h>


## External definition
#### CODE_BASE 7
The constant wich define how many bytes are used in an octet. It must be between 1 and 8. The default value is 7. The optimal value is 8, but it is at risk of corruption events


### Error Code Constant
For every following constant, it defines the code error constant unit
#### SLL_LOOP_ERROR 1
#### FILE_NOT_FOUD 2
#### CORRUPTION_ERROR 3
#### INVALID_INPUT 4
#### INCOMPLETE_OPTION 5

