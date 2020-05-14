## Definitions
`ELF_STATUS_OK` (`0`) - the executable file was successfully loaded\
`ELF_STATUS_FILE_INACCESSIBLE` (`1`) - the executable file is inaccessible or non-existent\
`ELF_STATUS_INCOMPATIBLE` (`2`) - the executable files is incompatible with the platform

## System call subfunction numbers

### 0 - Get task UID
**nlib name**: `_task_get_uid`\
**Takes**:\
nothing\
**Returns**:\
The UID of this task

### 1 - Terminate task
**nlib name**: `_task_terminate`\
**Takes**:\
`rsi` (`p0`): UID of the task to terminate\
**Returns**:\
Nothing

### 2 - Load executable
**nlib name**: `_task_load`\
**Takes**:\
`rsi` (`p0`): pointer to a zero-terminated string (the path if the file to load)\
**Returns**:\
Status