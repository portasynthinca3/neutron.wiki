`nlib` is the standard library implementation for Neutron. It provides direct access to system calls and "ordinary" standard library fuunctions. Here are functions that are implemented:\
**Strimg/memory operations**: `strcat`, `memcmp`, `strcmp`, `memset`, `memcpy`, `strcpy`, `memchr`, `strchr`, `strpbrk`, `strstr`, `strlen`, `atoi`, `atol`\
**File I/O**: `fopen`, `fgetc`, `fgets`, `fread`\
**Flow control**: `abort`, `exit`, `atexit`\
**Maths**: `abs`, `rand`, `srand`\
Function names for system call wrappers are listed in the [[System Calls]] section.\