# Building

zpaq-std is one big C++ translation unit (`zpaq-std.cpp`, ~104k lines) plus the
bundled codecs under `compressors/`. The `Makefile` drives everything; there are
no external system dependencies to install for the codecs.

## Native (Linux)

```bash
make            # == make build; produces ./zpaq-std
make -jN build  # parallel is fine for a NATIVE build
```

Handy targets:

| Target | Does |
|---|---|
| `make build` | Native optimized binary (default) |
| `make debug` | `-g -O0 -Wall -Wextra`, no optimization |
| `make static` | Statically-linked native binary |
| `make m32` | 32-bit Linux (i386/i686) via g++-multilib |
| `make nointel` | Drop Intel JIT (`-DNOJIT`) |
| `make install` | Build + install |
| `make clean` | Remove object files + binary |
| `make help` | Full target list |

## Windows (mingw cross-compile)

Cross builds are selected by `CROSS_COMPILE`. The Makefile auto-detects the
mingw prefix and turns on `-mconsole -static -static-libgcc -static-libstdc++`
(so the `.exe` has no libgcc/libstdc++/winpthread DLL dependency), runs
`windres` on the resource file, appends `.exe`, and strips `.comment`.

Use the **posix** thread variant of the toolchain (`*-posix`) — the win32
variant lacks the C++ threading the code needs.

```bash
# Windows x64
make clean
make CROSS_COMPILE=x86_64-w64-mingw32- CXX=g++-posix
# -> zpaq-std.exe (PE32+)

# Windows x86 (extract-only build)
make clean
make CROSS_COMPILE=i686-w64-mingw32- CXX=g++-posix
# -> zpaq-std.exe (PE32)
```

`CXX := $(CROSS_COMPILE)$(CXX)`, so `CXX=g++-posix` becomes
`x86_64-w64-mingw32-g++-posix`.

> The Windows **x86** binary is **extract-only** — it can restore archives but
> not create them. x64 and Linux are full builds.

## ⚠ Cross-build rules (learned the hard way)

- **Deep-clean `.o` before every cross build.** Object files from a different
  target silently poison the link. Always `make clean` first.
- **Never run two cross-compiles in parallel.** They clobber each other's `.o`
  files (same object paths). Build **serially**: clean → x64 → clean → x86.
- Parallel `-jN` is fine for a single **native** build; do not `-j` across
  targets.

## The ytool bridge object

The `-ytool` bridge compiles as its own object and links after the PPMd object:

```make
YTOOLOBJ := compressors/ytool/ytool_bridge.o
# added to the link line and to the prerequisites; built with:
$(YTOOLOBJ): compressors/ytool/%.o: compressors/ytool/%.cpp
	$(CXX) $(ZPAQ_CXXFLAGS) -c $< -o $@
```

It uses `popen`/`pclose` on POSIX and `_popen`/`_pclose` on Windows (guarded by
`#if defined(_WIN32)`), so it builds cleanly under mingw. Note this only links
the **bridge** — the ytool binary itself is a separate runtime dependency, see
**[[ytool Precompressor|ytool-Precompressor]]**.

## Release procedure (per version)

1. `make clean && make build` → linux-x64.
2. `make clean && make CROSS_COMPILE=x86_64-w64-mingw32- CXX=g++-posix` →
   windows-x64.exe.
3. `make clean && make CROSS_COMPILE=i686-w64-mingw32- CXX=g++-posix` →
   windows-x86.exe.
4. `sha256sum` all three into `SHA256SUMS.txt`.
5. Publish with `gh release create` (pre-releases are tagged `vXX-preN`).
6. Ship a **matched ytool** build per platform alongside — `-ytool` streams are
   not cross-version. See [[ytool Precompressor|ytool-Precompressor]].
