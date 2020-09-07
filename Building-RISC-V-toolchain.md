## Building RISC-V toolchain

### Abstract

This page documents how to build and install RISC-V toolchain(like gcc, newlib, etc..)  
We use gcc, binutils, newlib, gdb as cross-compile tool for this projects.  
In addition, we also use libopcodes and libbfd in simulator for disassemble and loading ELF object file.  
Optionally, we might need spike if we use spike as golden reference to compare log output with that of simulator outputs.    
So, we need to build and install these tool in your host system.  
We also provide Dockerfile for build these tools and can be used for building software you write or simulator itself.

### Assumption 
- Host machine Ubuntu 20.04.1 LTS with x64
- Docker (if you build with docker)

### Prerequisite (not needed if you use Docker)
```bash
sudo apt install -y autoconf automake autotools-dev curl python3 libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev
```
### Building riscv-gnu-toolchain
```bash
git clone https://github.com/riscv/riscv-gnu-toolchain
# clone submodules except for qemu (it takes while to complete)
git -c submodule."qemu".update=none submodule update --init --recursive --progress
mkdir riscv-gnu-toolchain/build
cd $_
# Tool for RV32IM with softfloat
# Toolchain will be installed under /opt/riscv
../configure --prefix=/opt/riscv --with-arch=rv32im --with-abi=ilp32 --target=riscv32-unknown-elf
# This will install to /opt/riscv so might need privilege for writing.
sudo make all -j $(nproc)
export PATH="/opt/riscv/bin:$PATH"
# Install libopcode and libbfd
cd ../../
mkdir riscv-gnu-toolchain/riscv-binutils/build
cd $_
../configure --prefix=/opt/riscv --target=riscv32-elflittle --enable-commonbfdlib --disable-gdb --enable-install-libbfd 
make install-bfd -j $(nproc)
make install-opcodes -j $(nproc)
# libopcodes and libbfd will be installed under /opt/riscv/x86_64-pc-linux-gnu/riscv32-elflittle/{include,lib}
```
### Building Spike
```bash
git clone --recursive https://github.com/riscv/riscv-isa-sim.git
mkdir riscv-isa-sim/build
cd $_
../configure --prefix=/opt/riscv --with-isa=RV32IM --with-priv=MU --enable-commitlog=yes
sudo make install -j $(nproc)
```

### Build toolchain with Docker
You can use [Dockerfile](https://github.com/koyamanX/rv32x_dev/blob/master/Dockerfile) in project directory.