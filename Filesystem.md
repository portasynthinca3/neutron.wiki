## Definitions

### File modes
`FS_MODE_READ` (`1`) - Read only\
`FS_MODE_WRITE` (`2`) - Erase file if exists, create a new one else, write\
`FS_MODE_APPEND` (`4`) - Create a file if it doesn't exist, write

### Status codes
`FS_STATUS_FILE_OK` (`0`) - The requested operation performed successfully\
`FS_STATUS_FILE_DOESNT_EXIST` (`1`) - The requested file doesn't exist\
`FS_STATUS_MODE_NOT_APPLICABLE` (`2`) - The requested mode is not applicable to the file (for example, if `FS_MODE_WRITE` is requested and the file is read-only or exists in a read-only medium)\
`FS_STATUS_FILE_BUSY` (`3`) - The requested file is taken by another process\
`FS_RD_STATUS_INVL_PTR` (`4`) - The specified internal structure pointer is invalid for the current process\
`FS_RD_STATUS_ERROR` (`5`) - There was an error trying to read the file\
`FS_RD_STATUS_EOF` (`6`) - End of File (EOF) has been reached while reading or end of buffer has been reached while writing\
`FS_STATUS_ALREADY_OPENED` (`7`) - The current process has already opened this file\
`FS_STATUS_SEEK_ERROR` (`8`) - The current file doesn't support seeking

### Special paths
#### Bridges
`/bridge/<pid>` - the bridge between the current process and the process with PID `<pid>`. See `Bridges` section below. *[unseekable]*\
`/bridge/pending` - lists all processes that have pending data to this process in the buffer. See `Bridges` section below. *[unseekable]*
#### System info
Access to these files requires the `TASK_PRIVL_SYSFILES` privilege. See [[Task Management]] for details.\
`/sys/cpufq` - reads the CPU frequency in Hz in decimal representation. Read-only.\
`/sys/kvern` - reads the kernel version number in decimal representation. Read-only.\
`/sys/kvers` - reads the kernel version string. Read-only.\
`/sys/dres` - reads the display resolution string in the `<X>x<Y>` format. Read-only.\
`/sys/time` - reads the current timestamp. It's _highly_ recommended to be stored as a signed 64-bit value. The stamp counts milliseconds since midnight Jan 1, 1970 (just like Unix timestamp, but in milliseconds)
#### Devices
Access to these files requires the `TASK_PRIVL_DEVFILES` privilege. See [[Task Management]] for details.\
`/dev/ps21` - reads and writes data from/to the first PS/2 port. *[unseekable]*\
`/dev/ps22` - reads and writes data from/to the second PS/2 port. *[unseekable]*\
`/dev/fb` - writes the framebuffer. Write-only.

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
The count of bytes that were actually read in the lower 32 bits, status code in the higher 32 bits.

### 2 - Write bytes
**nlib name**: `_fs_write_bytes`\
**Takes**:\
`rsi` (`p0`) - internal structure pointer returned by subfunction `0` (Open file)\
`rdx` (`p1`) - pointer to the buffer to write the data from\
`r8` (`p2`) - the amount of bytes to write\
**Returns**:\
The count of bytes that were actually written in the lower 32 bits, status code in the higher 32 bits.

### 3 - Seek
**nlib name**: `_fs_seek`\
**Takes**:\
`rsi` (`p0`) - internal structure pointer returned by subfunction `0` (Open file)\
`rdx` (`p1`) - absolute position in file to seek\
**Returns**:\
`FS_RD_STATUS_EOF` if the specified position exceeds file or buffer limits\
`FS_STATUS_SEEK_ERROR` if the file doesn't support seeking\
`FS_STATUS_FILE_OK` on success

### 4 - Close file
**nlib name**: `_fs_close`\
**Takes**:\
`rsi` (`p0`) - internal structure pointer returned by subfunction `0` (Open file)\
**Returns**:\
`FS_STATUS_FILE_OK` on success

## Bridges
Bridges are a way for processes to communicate with each other.\
To send data to the process, one should write data to the `/bridge/<pid>` virtual file. The data gets sent to process with PID `<pid>`. If process with the specfied PID doesn't exist, code `FS_STATUS_FILE_DOESNT_EXIST` is returned upon trying to open the file. If there's not enough space in the buffer, only some data is written and the number of the bytes written is returned along with the `FS_RD_STATUS_EOF` status code.\
To read data from the process, one should read data from the `/bridge/<pid>` virtual file. If process with the specfied PID doesn't exist or the process with the specified PID hasn't opened a bridge to the current process, code `FS_STATUS_FILE_DOESNT_EXIST` is returned upon trying to open the file.\
Bridge files should be opened with read/write access only. Attempts to open the file as read-only or write-only result in the `FS_STATUS_MODE_NOT_APPLICABLE` status code.\
To get the list of processes that have sent data to the current one, one should read the `/bridge/pending` virtual file. Each read, no matter the previous reads, returns the following structure (truncated to the requested size):
| Offset        | Size | Name                               |
|---------------|------|------------------------------------|
| 0             | 4    | Number of entries (n)              |
| 4             | 4    | Entry 0: PID                       |
| 8             | 4    | Entry 0: number of bytes pending   |
| 12            | 8    | Entry 0: file handle pointer       |
| 20            | 4    | Entry 1: PID                       |
| 24            | 4    | Entry 1: number of bytes pending   |
| 28            | 8    | Entry 1: file handle pointer       |
| ...           | ...  | ...                                |
| 4+((n-1)*16)  | 4    | Entry n-1: PID                     |
| 8+((n-1)*16)  | 4    | Entry n-1: number of bytes pending |
| 12+((n-1)*16) | 8    | Entry n-1: file handle pointer     |

File handle pointer is `NULL` if the current process hasn't opened a bridge to the corresponding process.\
Bridge list file should be opened with read-only access.