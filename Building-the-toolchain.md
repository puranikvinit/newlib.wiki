Set initial variables and create the toolchain's directory:

```bash
RISCV="${HOME}/riscv"
MARCH=rv32ic_zba_zbb_zbc_zbkb_zbs_zca_zcb_zicntr_zicond_zicsr_zifencei
#MARCH=rv32ic_zba_zbb_zbc_zbkb_zbs_zca_zcb_zclsd_zicntr_zicond_zicsr_zifencei_zilsd
MABI=ilp32
mkdir -p "$RISCV"
```
<br>Build `riscv-gnu-toolchain`:

```bash
cd "$RISCV"
git clone https://github.com/riscv-collab/riscv-gnu-toolchain
cd riscv-gnu-toolchain
git submodule set-branch -b main llvm
git submodule update --init --remote llvm
mkdir build
cd build
../configure --prefix="$RISCV" --with-arch=$MARCH --with-abi=$MABI --enable-llvm
make -j$(nproc)
rm -rf *
../configure --prefix="$RISCV"
make -j$(nproc)
```

<br>Build `spike`:

```bash
cd "$RISCV"
git clone https://github.com/riscv-software-src/riscv-isa-sim.git
cd riscv-isa-sim
mkdir build
cd build
../configure --prefix="$RISCV"
make -j$(nproc)
make install
```

<br>For building `pk`, because the path to the toolchain's binaries aren't in my `$PATH` variable, I have to prefix some of the build commands with `PATH="${RISCV}/bin:$PATH"`:

```bash
cd "$RISCV"
git clone https://github.com/riscv-software-src/riscv-pk.git
cd riscv-pk
mkdir build
cd build
PATH="${RISCV}/bin:$PATH" ../configure --prefix="$RISCV" --host=riscv64-unknown-elf
PATH="${RISCV}/bin:$PATH" make -j$(nproc)
make install
rm -rf *
PATH="${RISCV}/bin:$PATH" ../configure --prefix="$RISCV" --host=riscv32-unknown-elf --with-arch=$MARCH --with-abi=$MABI
PATH="${RISCV}/bin:$PATH" make -j$(nproc)
make install
```

<br>Build standalone `newlib`:

```bash
cd "$RISCV"
git clone https://sourceware.org/git/newlib-cygwin.git
cd newlib-cygwin/newlib
mkdir build
cd build
export CC="${RISCV}/bin/riscv32-unknown-elf-gcc"
export CFLAGS="-march=$MARCH -mabi=$MABI -g -O3 -Werror=implicit-function-declaration -frecord-gcc-switches"
../configure --host=riscv32-unknown-elf
make -j$(nproc)
```

<br>64-bit `newlib` notes:

```bash
MARCH=rv64idc_zba_zbb_zbc_zbkb_zbs_zca_zcb_zicntr_zicond_zicsr_zifencei
MABI=lp64d
export CC="${RISCV}/bin/riscv64-unknown-elf-gcc"
export CFLAGS="-march=$MARCH -mabi=$MABI -g -O3 -Werror=implicit-function-declaration -frecord-gcc-switches"
../configure --host=riscv64-unknown-elf
```

<br>Notes about manually building a cross compiler:

```bash
# Linux kernel system headers
make headers_install ARCH=riscv INSTALL_HDR_PATH=$HOME/riscv/cc

# binutils
../configure --prefix=$HOME/riscv/cc --target=riscv32-unknown-elf

# glibc
../configure --prefix=$HOME/riscv/cc --with-headers=$HOME/riscv/cc/include --target=riscv32-unknown-elf
../configure --prefix=$HOME/riscv/cc --with-headers=$HOME/riscv/cc/include CC="gcc -m32" CXX="g++ -m32" --target=riscv32-unknown-elf

# gcc
../configure --prefix=$HOME/riscv/cc --target=riscv32-unknown-elf --with-sysroot=$HOME/riscv/cc --with-native-system-header-dir=/include --enable-languages=c --disable-bootstrap
```