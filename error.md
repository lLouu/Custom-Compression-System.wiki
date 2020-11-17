# void error(const int code_error, const int file_weight, const int file_id, const int error_id)

### Parameters
**const int code_error**

_Copied parameter_

The error id according to the constants in [header.h](https://github.com/lLouu/Custom-Compression-System/wiki/Header)

**const int file_weight**

_Copied parameter_

The File weight, depending on it's imporantance

**const int file_id**

_Copied parameter_

The File id

**const int error_id**

_Copied parameter_

The particular error id


### Return
It will print the error code (= (code_error * pow(10, file_weight) + file_id) * 100 + error_id )
and then give some explaination depending on what is recognized

### Location
[Error files](https://github.com/lLouu/Custom-Compression-System/wiki/Error-files)