## Definitions

### File modes
`FS_MODE_READ` (`0`) - Read only\
`FS_MODE_WRITE` (`1`) - Erase file if exists, create a new one else, write\
`FS_MODE_APPEND` (`2`) - Create a file if it doesn't exist, write

### Status codes
`FS_STATUS_FILE_OK` (`0`) - The requested operation performed successfully\
`FS_STATUS_FILE_DOESNT_EXIST` (`1`) - The requested file doesn't exist\
`FS_STATUS_MODE_NOT_APPLICABLE` (`2`) - The requested mode is not applicable to the file (for example, if `FS_MODE_WRITE` is requested and the file is read-only or exists in a read-only medium)\
`FS_STATUS_FILE_BUSY` (`3`) - The requested file is taken by another process\
`FS_RD_STATUS_INVL_PTR` (`4`) - The specified internal structure pointer is invalid for the current process\
`FS_RD_STATUS_ERROR` (`5`) - There was an error trying to read the file\
`FS_RD_STATUS_EOF` (`6`) - End of File (EOF) has been reached while reading

## System call subfunction numbers

### 0 - Open file
**nlib name**: `_fs_open`\
**Takes**:\
`rsi` (`p0`) - null-terminated string (file path)\
`rdx` (`p1`) - file access mode\
**Returns**:\
If the value is greater than `0xFF`, it's an internal structure pointer that must be passed to other FS-related syscalls.\
Else, it's a status code (see the `Definitions` section above)

### 1 - Read bytes
**nlib name**: `_fs_read_bytes`\
**Takes**:\
`rsi` (`p0`) - internal structure pointer returned by subfunction `0` (Open file)\
`rdx` (`p1`) - pointer to the buffer to read the data into\
`r8` (`p2`) - the amount of bytes to read\
**Returns**:\
The count of bytes that were actually read in the lower 32 bits, status code in the higher 32 bits.\