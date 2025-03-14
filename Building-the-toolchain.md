Set initial variables and create the toolchain's directory:

```
RISCV="${HOME}/riscv"
MARCH=rv32ic_zba_zbb_zbc_zbkb_zbs_zicsr_zifencei
MABI=ilp32
mkdir -p "$RISCV"
```
<br>Build `riscv-gnu-toolchain`:

```
cd "$RISCV"
git clone https://github.com/riscv-collab/riscv-gnu-toolchain
cd riscv-gnu-toolchain
mkdir build
cd build
../configure --prefix="$RISCV" --with-arch=$MARCH --with-abi=$MABI
make -j$(nproc)
rm -rf *
../configure --prefix="$RISCV"
make -j$(nproc)
```

<br>Build `spike`:

```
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

```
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

```
cd "$RISCV"
git clone https://sourceware.org/git/newlib-cygwin.git
cd newlib-cygwin/newlib
mkdir build
cd build
export CC="${RISCV}/bin/riscv32-unknown-elf-gcc"
export LD="${RISCV}/bin/riscv32-unknown-elf-ld"
export CFLAGS_FOR_TARGET="-march=$MARCH -mabi=$MABI -O3"
export LDFLAGS_FOR_TARGET="$CFLAGS_FOR_TARGET"
../configure --host=riscv32-unknown-elf
make -j$(nproc)
```