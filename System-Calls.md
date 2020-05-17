# Introduction
Neutron uses the `syscall` instruction to perform system calls from userland. This instruction clobbers the `rcx` and `r11` registers. On top of that, Neutron gets syscall parameters from the registers, more specifically `rdi`, `rsi`, `rdx`, `r8`, `r9`, `r10` in that order and saves the return value into `rax`. Neutron also uses the `rbx` register. The rest of the registers (`r10`, `r12`, `r13`, `r14`, `r15`, `rbp` and `rsp`) are saved by the kernel. The included nlib library takes care of this, so you don't have to if you're using it.\
Upon executing the `syscall` instruction, the `rdi` register should contain the function number in the higher 32 bits, and the lower 32 bits of the same register should contain the subfunction number (`n` and `p0` arguments to `_syscall` in nlib).
# System-wide definitions
A system call always returns a value. If the value returned is `0xFFFFFFFFFFFFFFFF` and it should not be returned by the nature of the system call, this means that an attempt was made to violate protection mechanisms. For example, drawing a rectangle outside of the screen borders would return this value.
# Function numbers
0. [[Graphics]]
1. [[Task management]]
2. [[Filesystem]]
3. [[Kernel messages]]