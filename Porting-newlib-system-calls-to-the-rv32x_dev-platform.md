## Porting newlib system calls to the rv32x_dev platform

RISC-V dependent part of [newlib](https://github.com/riscv/riscv-newlib) are ported, however almost all code in newlib are archived by calling system calls underling execution environments might supports. Although, porting major part of newlib is not required, however porting platform dependent part of the code such as system call as in libgloss are required.  
This page describes porting guide to libgloss library (contains platform-dependent system calls) and start up files, linker script for rv32x_dev platform.  
In addition, system calls supported in this platform are also listed.

### structure of newlib
### Porting system calls in libloss
### Writing linker script for rv32x_dev
### Writing startup file, crt0.s for rv32x_dev
### Supported system calls in rv32x_dev
### References



