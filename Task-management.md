## Definitions

### ELF load status
`ELF_STATUS_OK` (`0`) - the executable file was successfully loaded\
`ELF_STATUS_FILE_INACCESSIBLE` (`1`) - the executable file is inaccessible or non-existent\
`ELF_STATUS_INCOMPATIBLE` (`2`) - the executable files is incompatible with the platform\
`ELF_STATUS_ESCALATION_ERROR` (`3`) - the requested privileges are non-existent in the current process and the user has disallowed the escalation

### Task privileges
`TASK_PRIVL_KMESG` (`1 << 0`) - access the kernel message buffer (read/append)\
`TASK_PRIVL_SUDO_MODE` (`1 << 1`) - after the first approved escalation request this privilege is set. When it is set, subsequent escalation requests are always approved\
`TASK_PRIVL_SYSFILES` (`1 << 2`) - allows access to virtual files in the `/sys/` directory\
`TASK_PRIVL_SYSFILES` (`1 << 3`) - allows access to virtual files in the `/dev/` directory\
`TASK_PRIVL_INHERIT` (`1 << 63`) - inherits the privileges from the current task except for `TASK_PRIVL_SUDO_MODE`

## System call subfunction numbers

### 0 - Get task PID
**nlib name**: `_task_get_pid`\
**Takes**:\
nothing\
**Returns**:\
The PID of this task

### 1 - Terminate task
**nlib name**: `_task_terminate`\
**Takes**:\
`rsi` (`p0`): PID of the task to terminate\
**Returns**:\
Nothing

### 2 - Load executable
**nlib name**: `_task_load`\
**Takes**:\
`rsi` (`p0`): pointer to a zero-terminated string (the path of the file to load)\
`rdx` (`p1`): privileges of the task\
**Returns**:\
ELF file load status (see the `Definitions` section above)

### 3 - Allocate pages
Allocates a specified amount of 4KiB pages and maps them for the current process. Virtual memory pages are placed sequentially at the starting address.\
**nlib name**: `_task_palloc`\
**Takes**:\
`rsi` (`p0`): number of the pages to allocate\
**Returns**:\
Pointer to the start of the first page on success, `NULL` on failure.

### 4 - Free pages
Deallocates previously allocated pages and unmaps them for the current process.\
**nlib name**: `_task_pfree`\
**Takes**:\
`rsi` (`p0`): pointer to the start of the first page\
**Returns**:\
nothing