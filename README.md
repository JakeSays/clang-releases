# Clang Cross-Compilation Toolchain — Releases

Prebuilt **Clang + compiler-rt + libc++ + LLDB** toolchains for Linux targeting:

| Target | Triple |
|--------|--------|
| x86_64 glibc | `x86_64-linux-gnu` |
| x86_64 musl | `x86_64-linux-musl` |
| x86 (i686) glibc | `i686-linux-gnu` |
| x86 (i686) musl | `i686-linux-musl` |
| armv7 glibc | `armv7-linux-gnueabihf` |
| armv7 musl | `armv7-linux-musleabihf` |
| aarch64 glibc | `aarch64-linux-gnu` |
| aarch64 musl | `aarch64-linux-musl` |
| riscv64 glibc | `riscv64-linux-gnu` |
| riscv64 musl | `riscv64-linux-musl` |

The host toolchain (clang, lld, lldb, llvm-\*) is fully statically linked against musl libc and requires no runtime dependencies on the machine you run it on.

---

## Downloads

Each release publishes these archives (`<ver>` is the LLVM version, e.g. `22.1.4`):

| Archive | Contents |
|---------|----------|
| `clang-<ver>-linux-x86_64.tar.zst` | The toolchain: clang/lld/lldb, runtimes, and CMake toolchain files |
| `clang+llvm-<ver>-linux-x86_64-musl-dev.tar.zst` | LLVM/Clang static libraries (for tools that link against LLVM) |
| `clang-<ver>-linux-x86_64-symbols.tar.zst` | Split debug info for the host binaries |

Extract the `-dev` or `-symbols` archive on top of an unpacked toolchain to add those pieces in place. Only the main archive is needed to compile.

```bash
tar --zstd -xf clang-<ver>-linux-x86_64.tar.zst
```

---

## Using the Toolchain

The default target triple is `x86_64-linux-gnu`. Pass `--target` to cross-compile. This toolchain does **not** bundle target sysroots — supply your own (the target's libc and headers) via `--sysroot`:

```bash
TOOLCHAIN=/path/to/clang-<ver>-linux-x86_64

# Cross-compile for aarch64 glibc
$TOOLCHAIN/bin/clang++ \
  --target=aarch64-linux-gnu \
  --sysroot=/path/to/aarch64-glibc-sysroot \
  -stdlib=libc++ -rtlib=compiler-rt \
  hello.cpp -o hello

# Cross-compile for aarch64 musl (static)
$TOOLCHAIN/bin/clang++ \
  --target=aarch64-linux-musl \
  --sysroot=/path/to/aarch64-musl-sysroot \
  -stdlib=libc++ -rtlib=compiler-rt -static \
  hello.cpp -o hello
```

Clang finds compiler-rt and libc++ automatically via its resource directory — no manual `-L` or `-I` flags needed.

### CMake toolchain files

The toolchain bundles ready-made CMake toolchain files under `cmake/`, one per target, with a `-static` variant for fully static (no dynamic linker) executables:

```bash
cmake -S . -B build \
  -DCMAKE_TOOLCHAIN_FILE=$TOOLCHAIN/cmake/aarch64-linux-gnu.cmake \
  -DCMAKE_SYSROOT=/path/to/aarch64-glibc-sysroot

# fully static build
cmake -S . -B build \
  -DCMAKE_TOOLCHAIN_FILE=$TOOLCHAIN/cmake/aarch64-linux-musl-static.cmake \
  -DCMAKE_SYSROOT=/path/to/aarch64-musl-sysroot
```

Each file pins the target triple, lld, compiler-rt, and libc++ (libc++ is C++-only; pure-C targets are not burdened with it). Supply the target sysroot with `-DCMAKE_SYSROOT=...` — if you omit it (and haven't populated the conventional `<toolchain>/sysroots/<arch>` path), configuration fails with an error rather than silently using a missing sysroot.

---

## Remote Debugging with LLDB

Copy the appropriate `lldb-server` binary from `bin/<arch>-linux/` to the target device and start it:

```bash
# Platform mode — attach to any process or launch new ones
lldb-server platform --listen "*:9999" --server

# gdbserver mode — debug a single process
lldb-server gdbserver 0.0.0.0:9999 -- /path/to/binary
```

Then connect from the host using `lldb`. Both binaries are built from the same LLVM version for protocol compatibility. The `lldb-server` binary is statically linked against musl and has no runtime dependencies.

---

## Building

These toolchains are produced by the [clang-builder](https://github.com/JakeSays/clang-builder) project. To build the toolchain yourself — or to build sysroots, add targets, or change the LLVM version — see the build instructions there.
