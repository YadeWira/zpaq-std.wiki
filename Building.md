# Building

zpaq-std is one large C++ translation unit (`zpaq-std.cpp`, ~113k lines), the
extracted `libdivsufsort/` module, and the bundled codecs under `compressors/`.
The `Makefile` drives everything; there is nothing to install for the codecs.

**Compiler:** a C11/C++ capable GCC. libdeflate 1.26 requires **C11** (it dropped
its own `restrict` fallback); gcc 14 and the mingw cross compilers used for the
releases all report `__STDC_VERSION__ 201710L`.

## What is bundled

Every `-ma` library lives in `compressors/` (LZ4 and LZAV too, since 2.0.0: zpaqfranz
embedded them up to 65.4), together with the ZPAQL decoders and the `gen.py` scripts that generate
them. Nothing is linked from the system:

```
compressors/
├── zstd/         1 src +  2 h   (amalgamated)
├── fl2/         13 src + 22 h   (fast-lzma2)
├── lz5/          2 src +  4 h
├── lz6/         11 src + 14 h   (lz6 2.5.0: lz6.c, lz6hc.c BSD-2; entropy/ seq, hc2/ hc v2, MIT; VERSION.txt)
├── lzmasdk/      7 src + 14 h   (LZMA SDK 26.05, public domain)
├── zpaqlzma/     ZPAQL decoders: kaitz's LZMA1 and ZPAQFLZMA2 (public domain)
├── zpaqdeflate/  ZPAQDEFLATE, and gen.py that generates it
├── zpaqlizard/   ZPAQLIZARD and ZPAQLIZARDH, and gen.py (+ huff0.py) that generates them
├── zpaqbzip2/    ZPAQBZIP2, and gen.py that generates it
├── zpaqzstd/     ZPAQZSTD, and gen.py (uses ../zpaqlizard/huff0.py)
├── zpaqlzfse/    ZPAQLZFSE, and gen.py that generates it
├── zpaqbrotli/   ZPAQBROTLI, and gen.py that generates it
├── zpaqbzip3/    ZPAQBZIP3, and gen.py that generates it
├── zpaqlzham/    ZPAQLZHAM (the alpha format, read only), gen.py and ref.py
├── zpaqlzham10/  ZPAQLZHAM10 (LZHAM 1.0), gen.py that generates it, and ref.py
├── zpaqbsc/      ZPAQBSC, ZPAQBSCB and their data prefix, gen.py and ref.py
├── zpaqppmd/     ZPAQPPMD, gen.py and ref.py
├── lizard/      10 src + 26 h   (lizard-ex 2.3.2, Lizard 2.1's format, unmodified)
├── bzip2/        7 src +  2 h
├── bzip3/        1 src +  4 h
├── brotli/      35 src + 71 h   (enc+dec+common)
├── snappy/       4 src +  6 h   (Google, BSD-3; .cc)
├── libdeflate/  11 src + 28 h   (ebiggers, MIT)
├── lzlib/        7 src +  7 h   (lzip, BSD-2)
├── hs/           3 src +  5 h   (+ hs_wrapper.c glue)
├── lzfse/        7 src +  7 h   (lzfse-ex, + lzvn helpers)
├── bsc/         12 src + 15 h   (+libsais)
├── lzham/       19 src + 29 h   (lzham-ex; needs -fno-strict-aliasing)
├── sylz/         3 .pas + 1 .c  (syc v1.0.0; Free Pascal, plugin only)
├── pja/         16 .pas + 12 .inc + 7 .c + 4 .h (PJA 0.9.22, -sa: JPEG, lossless JPEG, JPEG-LS, JPEG 2000; Free Pascal and C, plugin only)
├── ppa/         PPA 0.9.3 (-sa: PNG, APNG, MNG, JNG; Free Pascal and C, plugin only; brings its own copies of PJA, of libdeflate's compressor and of zlib-ng's and zopfli's deflate in vendor/)
├── poa/         POA 0.6.1 (-sa, experimental: Ogg with Vorbis audio; Free Pascal and C, plugin only; brings its own copies of PJA and PPA in vendor/, BSD licences of libopus, libvorbis, libtheora and libspeex parts in doc/)
├── pmpa/        PMPA 0.9.3 (-sa, experimental: MP1, MP2, MP3; Free Pascal and C, plugin only)
└── ppmd/         4 src +  7 h   (7-Zip SDK, + ppmd_wrapper.c glue)
```

## Native (Linux)

```bash
make            # == make build; produces ./zpaq-std
make -jN        # parallel is fine for a single native build
```

Handy targets:

| Target | Does |
|---|---|
| `make build` | Native optimized binary (default) |
| `make debug` | `-g -O0 -Wall -Wextra`, no optimization |
| `make static` | Statically-linked native binary |
| `make m32` | 32-bit Linux (i386/i686) via g++-multilib |
| `make nointel` | Drop the JIT (`-DNOJIT`) |
| `make install` | Build + install |
| `make clean` | Remove every object file and the binary |
| `make help` | Full target list |

## Other platforms: Linux x86 and AArch64, macOS AArch64

```bash
make m32                                  # 32-bit Linux (i686), needs g++-multilib
make CROSS_COMPILE=aarch64-linux-gnu-     # Linux AArch64, cross (or plain make on an ARM host)
make                                      # macOS on Apple Silicon: needs llvm-objcopy (brew install llvm)
```

The Makefile picks the x86 JIT and SHA intrinsics from the **target** (the compiler's
`-dumpmachine`), not the host, so a cross build for AArch64 does not get them. Since
2.15.0 AArch64 has a JIT of its own, on Linux and macOS (`jit/zs_jit_a64.inc`: the model
of `-m3`..`-m5` and every ZPAQL program turned into ARM64 code, with the results of the
interpreter; `-m5` is about twice as fast); any other target that is not x86 interprets
the ZPAQL code (`-DNOJIT`, which also leaves the JIT out where there is one; `-nojit`
turns it off at run time). A build with `-DZS_JITTEST` has the test of the ARM64 JIT:
`ZS_JITTEST=seed,count ./zpaq-std` runs programs made at random on the interpreter and
on the JIT and compares (the CI runs it on its ARM machines). Since 2.14.0 an AArch64 build uses the CPU's
SHA-1 and SHA-256 (ARMv8, found at run time), and BLAKE3 runs its own SIMD code
(`compressors/blake3`: BLAKE3 1.8.2's assembly on x86-64, NEON on AArch64; the 32-bit
builds keep the portable C).
Every codec's version note is `compressors/<codec>/VERSION.txt`: a file called
`VERSION` in an include directory is what C++'s `<version>` finds on macOS, whose file
system ignores case.

All six platforms are built and tested by CI (`.github/workflows/ci.yml`), but macOS
support is theoretical since 2.26.1: we have no Mac, and a release does not wait for its
job. On each platform every built-in method compresses, extracts and tests,
and the archives are compared byte for byte. AArch64 and macOS write the very bytes
of Linux x86-64; the 32-bit builds differ in four methods (`-ma:brotli`, `-ma:lz6hc1:0`,
`-ma:lz4f`, `-ma:lz5f`: other valid streams). Windows archives also store each file's
creation date, so Windows x86 is compared with Windows x64. Since 1.9.1 every
platform has a release binary (the macOS one is CI's, built with
`MACOSX_DEPLOYMENT_TARGET=11.0`); since 1.9.2 `extra-codecs` and `plugins` exist for
Linux x86 and AArch64 too, and `extra-codecs` for macOS (sylz only until PJA's next
release, which exports Darwin's symbol names).

## Windows (mingw cross-compile)

Cross builds are selected with `CROSS_COMPILE`. The Makefile detects mingw and
turns on `-mconsole -static -static-libgcc -static-libstdc++` (no libgcc /
libstdc++ DLL dependency), runs `windres` on the resource file, and appends
`.exe`. It links **msvcrt only, never ucrt**: mixing them drags in the
`api-ms-win-crt-*` stubs, which Windows 7 does not guarantee.

```bash
# Windows x64
make clean
make CROSS_COMPILE=x86_64-w64-mingw32-
# -> zpaq-std.exe (PE32+)

# Windows x86 (32-bit; large-address-aware)
make clean
make CROSS_COMPILE=i686-w64-mingw32-
# -> zpaq-std.exe (PE32)
```

This is exactly how the releases are built: the stock `x86_64-w64-mingw32-g++`
(thread model **win32**). An older version of this page said the `-posix`
toolchain was required; that requirement came from packPNG, which is gone, and
it does not apply to the current code.

**Reproducible `.exe`.** The linker is told `--no-insert-timestamp`, and the
post-link `strip` runs with `SOURCE_DATE_EPOCH` (default `0`). Both are needed:
`strip` rewrites the PE header with the current time even when the linker wrote
none, and it has no option of its own to stop that. So the TimeDateStamp is `0`,
and two builds of the same source are byte-identical. Pass your own
`SOURCE_DATE_EPOCH=...` to `make` if you package it.

**Target: Windows 7 SP1 and later**, x86 and x64 (`_WIN32_WINNT` is `0x0601` on
purpose). Releases are checked on a real Windows 7 SP1 before publishing.

> The Windows **x86** binary is a full build again since 65.4m-pre53 (it was
> extract-only from 64.7g-pre15 to pre52). It compresses with at most 2 threads,
> and it is linked `--large-address-aware`, so on 64-bit Windows it has 4 GB of
> address space.

## ⚠ Cross-build rules (learned the hard way)

- **`make clean` before every cross build.** Objects from another target
  silently poison the link.
- **Never run two builds in parallel on the same tree.** They share object
  paths and clobber each other. Build **serially**: clean → Linux → clean → x64
  → clean → x86.
- `-jN` is fine *within* one build; do not overlap targets.

## Codecs as plugins: `make plugins`

Each release has, per platform:

| Download | What it is |
|---|---|
| `zpaq-std-<version>-<platform>` | the full program, every C/C++ codec inside |
| `...-extra-codecs.zip` | `codecs/` with the plugin-only codecs (sylz and pja), to put next to the full program |
| `...-plugins.zip` | a small program (about 5 MB instead of 10) and the codecs as plugins, sylz and pja included. zstd is not one of them: the default method (`-m8l`) is zstd, so since 2.16.0 the program has it built in (one library, `compressors/zstd`, for `-m8` and `-ma:zstd`). LZ4 and LZAV are plugins since 2.16.0 (`codecs/lz4`, `codecs/lzav`) |

With a codec's plugin, the archives are the full build's, byte for byte, and the
speed is within a few percent of it. `-m0`..`-m9` (and `-ma:lz4`, `-ma:lzav`) need no
plugin. A codec that is not part of zpaq-std is used from a plugin with
`-mae`/`-mat` (or `-sae`/`-sat` for specific formats): see
[[Adding a compressor|Adding-a-compressor]].

Since v0.0.1-pre61 the `-ma` codecs can also be built apart, like 7-Zip-zstd's codec
DLLs. Each release has, per platform, a `-plugins.zip` next to the usual binary.

```bash
make clean && make plugins                                   # Linux: plugins/zpaq-std, plugins/codecs/*.so
make clean && make plugins CROSS_COMPILE=x86_64-w64-mingw32- # Windows x64: .exe and codecs/*.dll
make clean && make plugins CROSS_COMPILE=i686-w64-mingw32- \
     FPC=$X/compiler/ppc386 FPCUNITS=-Fu$X/rtl/units/i386-win32  # Windows x86
```

### Free Pascal and Rust codecs: always plugins

A codec in Free Pascal or Rust is never linked into the program: both builds load it
from `codecs/` (today sylz, and PJA and PPA for `-sa`, built as their `VENDOR.md`
say). `make fpc-plugins` builds just those, into
`plugins/codecs/`, for the `extra-codecs` download that goes next to the full
program; `make plugins` builds them with the rest. They need **Free Pascal 3.2.2**
(`fpc`, with the x86_64-linux and x86_64-win64 units). For Windows x86 they need a
cross `ppc386` and its i386-win32 RTL, built from Debian's `fpc-source` without
installing anything, as in syc's
[Building: Cross compilers](https://github.com/YadeWira/syc/wiki/Building) (`$X`
above is that source tree). The plugins are reproducible, and the same bytes as
syc's own release builds of sylz.

Linux x86 and AArch64 use cross compilers built from Debian's `fpc-source` 3.2.2 the
same way (`ppc386`, `ppca64`; for AArch64, `rtl/aarch64/makefile.cpu` and the
`rtl/linux/aarch64/*prt0.as` start-up files come from FPC's `release_3_2_2` tag), with
their run-time libraries built position-independent so the plugins have no text
relocations:

```bash
make -C rtl/linux all FPC=$X/compiler/ppc386 OS_TARGET=linux CPU_TARGET=i386 OPT=-Cg
make -C rtl/linux all FPC=$X/compiler/ppca64 OS_TARGET=linux CPU_TARGET=aarch64 \
     BINUTILSPREFIX=aarch64-linux-gnu- OPT=-Cg
# then (-n: not the host's fpc.cfg, whose library path is x86_64's)
CXXFLAGS="-O3 -m32" CFLAGS="-O3 -m32" make plugins FPC=$X/compiler/ppc386 \
     FPCUNITS="-n -Fu$X/rtl/units/i386-linux -Fl/usr/lib32"
make plugins CROSS_COMPILE=aarch64-linux-gnu- FPC=$X/compiler/ppca64 \
     FPCUNITS="-n -Fu$X/rtl/units/aarch64-linux -Fl/usr/aarch64-linux-gnu/lib"
```

macOS builds with Homebrew's `fpc` (`MACOSX_DEPLOYMENT_TARGET=11.0 make fpc-plugins`);
the plugins keep the `.so` name, which is what zpaq-std looks for. CI builds and checks
the Free Pascal plugins on Linux x64, Linux AArch64 and macOS.

- **`make clean` first, always.** On Linux every library is compiled
  position-independent (`-fPIC`) for the plugins; the Makefile does not track
  flags, so objects of the full build and of the plugin build must not mix.
- The program leaves out every codec library and loads `codecs/<name>.dll|.so`
  from its own folder, by absolute path, once at start-up (`LoadLibraryExW` with
  `LOAD_WITH_ALTERED_SEARCH_PATH`, or `dlopen`).
- A plugin is its adapter (`compressors/plug/zs_<name>.cpp`) linked with the
  library's objects. On Windows it links its runtime statically, like the program,
  and imports only `KERNEL32` and `msvcrt`.
- Without a plugin: `00605!` when compressing with that codec; its blocks extract
  through their ZPAQL decoder.
- The interface: [`compressors/plug/README.md`](https://github.com/YadeWira/zpaq-std/blob/main/compressors/plug/README.md).

## Optional: `MOUNT=1`

`zpaqfranz` 65.x brought a `mount` command (the archive as a read-only drive).
It is **off by default**, because it needs FUSE (Linux) or WinFsp (Windows) at
build time *and* at run time — and zpaq-std keeps the promise that no flag needs
anything installed.

```bash
make MOUNT=1                                        # Linux: needs libfuse3-dev
make MOUNT=1 CROSS_COMPILE=x86_64-w64-mingw32-      # Windows: needs the WinFsp
                                                    # headers (WINFSP_INC=...)
```

Nothing is bundled and nothing is linked statically: on Linux it links the
system libfuse3 dynamically (what LGPL-2.1 contemplates); on Windows the code
loads WinFsp at run time. Untested by us — verify it before relying on it.

## Release procedure (per version)

1. `make clean && make` → `zpaq-std-<ver>-linux-x64`
2. `make clean && make CROSS_COMPILE=x86_64-w64-mingw32-` → `…-windows-x64.exe`
3. `make clean && make CROSS_COMPILE=i686-w64-mingw32-` → `…-windows-x86.exe`
4. For each platform, `make [CROSS_COMPILE=...] fpc-plugins` → `…-<platform>-extra-codecs.zip`
   (`codecs/` with the Free Pascal and Rust codecs, `LICENSE` and the licences), and
   `make clean && make [CROSS_COMPILE=...] plugins` →
   `…-<platform>-plugins.zip` (the core program, `codecs/`, `LICENSE` and
   `THIRD-PARTY-LICENSES.txt`; fixed dates and order, so the zip is reproducible)
5. `python3 tools/third_party_licenses.py > THIRD-PARTY-LICENSES.txt`, then
   `sha256sum` the binaries and zips into `SHA256SUMS.txt`
6. Run the verification battery (`test/testlab/`) on the exact binaries, plus a
   pass on real Windows 7 for the two `.exe`. **All three builds are
   reproducible**, so "the published binary is the one that was tested" is a
   `sha256sum` comparison — if a rebuild gives a different hash, the source or the
   toolchain changed.
7. `gh release create v<X.Y.Z> --title "zpaq-std v<X.Y.Z>"` with the binaries,
   the zips, `THIRD-PARTY-LICENSES.txt` and `SHA256SUMS.txt`. Tags are
   `vMAJOR.MINOR.PATCH` since 1.0.0 (see [[Home]]). A release candidate before a
   release is published with `--prerelease` and tagged `vX.Y.Z-rcN` (e.g.
   `v1.1.0-rc1`), with the title "zpaq-std vX.Y.Z-rcN", and `ZPAQSTD_VERSION` is
   `"X.Y.Z-rcN"`, so the banner reads `zpaq-std v1.1.0-rc1 | zf ...`. Up to 1.0.0 they were
   pre-releases, tagged `v0.0.1-pre<N>` and, before them, `v<zpaqfranz-base>-pre<N>`.

**Never pack the binaries with UPX** (or any packer): it is not bit-exact, and the
whole verification relies on comparing binaries and archives byte for byte.
