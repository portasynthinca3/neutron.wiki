`nlib` is the standard library implementation for Neutron. It provides direct access to system calls and "ordinary" standard library functions. Here are functions that are implemented:\
**String/memory operations**: `strcat`, `memcmp`, `strcmp`, `memset`, `memcpy`, `strcpy`, `memchr`, `strchr`, `strpbrk`, `strstr`, `strlen`, `atoi`, `atol`, `sprintf`\
**File I/O**: `fopen`, `fgetc`, `fgets`, `fread`, `fputc`, `fputs`, `fwrite`, `fseek` *(not to spec)*, `fclose`\
**Flow control**: `abort`, `exit`, `atexit`\
**Maths**: `abs`, `rand`, `srand`\
**Memory control**: `malloc` *(very inefficient implementation)*, `free`\
Function names for system call wrappers are listed in the [[System Calls]] section.