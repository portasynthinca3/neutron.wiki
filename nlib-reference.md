`nlib` is the standard library implementation for Neutron. It provides direct access to system calls and implements some ordinary standard library functions.
# libc-like
**String/memory operations**: `strcat`, `memcmp`, `strcmp`, `memset`, `memcpy`, `strcpy`, `memchr`, `strchr`, `strpbrk`, `strstr`, `strlen`, `atoi`, `atol`, `sprintf`\
**File I/O**: `fopen`, `fgetc`, `fgets`, `fread`, `fputc`, `fputs`, `fwrite`, `fseek` *(not to spec)*, `fclose`\
**Flow control**: `abort`, `exit`, `atexit`\
**Maths**: `abs`, `rand`, `srand`\
**Memory control**: `malloc` *(very inefficient implementation, a new implementation is currently staging)*, `free`
# System calls
Generic function: `_syscall`\
Function names for system call wrappers are listed in the [[System Calls]] section.
# Linked lists
I decided that having double-linked lists in the main library would be nice :)\
Linked lists store `void*` values (generic pointers)\
`ll_t* ll_create(void)` creates a linked list and returns the pointer to it\
`void ll_destroy(ll_t* list)` destroys the linked list and frees up all memory used by it (but not the elements)\
`void ll_insert(ll_t* list, void* item, uint64_t idx)` inserts a value into the list at a specified index\
`void ll_set(ll_t* list, void* item, uint64_t idx)` changes the value of an already existing element\
`void ll_append(ll_t* list, void* item)` appends a value to the end of the list\
`void ll_remove(ll_t* list, uint64_t idx)` removes an element at the specified index\
`void ll_swap(ll_t* list, int64_t idx1, int64_t idx2)` swaps two elements at the specified indicies\
`uint64_t ll_size(ll_t* list)` returns the number of elements in the list\
`void* ll_get(ll_t* list, uint64_t idx)` returns the element at a specified index\
`void* ll_iter(ll_t* list, uint8_t dir)` allows you to iterate through the list from the start to the end (`dir`=`LL_ITER_DIR_UP`) or the other way around (`dir`=`LL_ITER_DIR_DOWN`). When the end of the list has been reached, `NULL` is returned. Changing the list while iterating can result in undefined behavior. The suggested way of using this function:
```c
void* element;
while((element = ll_iter(list, direction))){
    //do stuff with the element
}
```
Supplying an index that is out of the bounds of the list to any function can result in undefined behavior.
# Dictionaries
I wanted to go full python and implement dictionaries as well. Dictionaries are just lists of key-pair values. Here is what functions they provide:\
`dict_t* dict_create(void)` creates a dictionary\
`void dict_destroy(dict_t* dict)` destroys a dictionary\
`void dict_set(dict_t* dict, char* key, void* val)` sets the value of a key\
`void* dict_get(dict_t* dict, char* key)` gets the value of a key