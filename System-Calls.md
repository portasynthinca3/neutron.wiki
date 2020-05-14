Neutron uses the `syscall` instruction to perform system calls from userland. This instruction clobbers the `rcx` and `r11` registers. On top of that, Neutron gets syscall parameters from the registers, more specifically `rdi`, `rsi`, `rdx`, `r8`, `r9`, `r10` in that order and saves the return value into `rax`. The rest of the registers are saved by the kernel. The included nlib library takes care of this, so you don't have to if you're using it.\
Upon executing the `syscall` instruction, the `rdi` register should contain the function number in the higher 32 bits, and the lower 32 bits of the same register should contain the subfunction number (`n` and `p0` arguments to `_syscall` in nlib).
## Function numbers
0. [[Graphics]]
1. [[Task management]]
2. [[Filesystem]]