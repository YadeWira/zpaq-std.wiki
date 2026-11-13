# Adding a compressor

zpaq-std bundles its compressors and exposes each one as `-ma:<name>:<level>`. Every `-ma` block carries its own decoder, written in ZPAQL, so the archive opens in **any** zpaq (zpaq 7.15, zpaqfranz, every zpaq-std since pre20); zpaq-std recognises its own decoders and decodes natively, at full speed. See [[Portable codecs|Portable-codecs]].

This page is for authors who want their compressor in zpaq-std: what it has to meet, what makes it go in fast, and what happens to it once it is proposed. To propose one, open an issue with the **[Propose a compressor](https://github.com/YadeWira/zpaq-std/issues/new?template=new-compressor.yml)** form, or comment on [issue #3](https://github.com/YadeWira/zpaq-std/issues/3).

## The three conditions

1. **It builds and runs on 32 bits** (x86). zpaq-std ships 32-bit Windows and Linux builds, and the 32-bit Windows build is the one that restores archives on older machines.
2. **It runs on Windows 7 or later.** zpaq-std's Windows builds are static MinGW binaries built for `_WIN32_WINNT` = `0x0601`.
3. **Its license is compatible with zpaq-std's (MIT)**, so the code can be bundled: MIT, BSD, Apache 2.0, zlib, public domain and similar permissive licenses are fine. GPL code cannot be bundled.

Anything else is negotiable. The rest of this page is what makes the difference between going in in a day and going in in weeks.

## What the library should offer

zpaq-std compresses one block at a time, in memory, from several threads at once. What it needs is two calls:

```c
/* compress: returns the compressed size, or <= 0 on failure */
size_t my_compress(const void* src, size_t srclen, void* dst, size_t dstcap, int level);
/* decompress: returns 0 on success; dstlen is the exact original size */
int my_decompress(const void* src, size_t srclen, void* dst, size_t dstlen);
```

Any shape close to that works: zpaq-std wraps it. What matters:

- **Buffer to buffer, one shot.** A streaming API is fine too, if it can be driven from one buffer to another. A worst-case bound for the output (`my_compress_bound(n)`) helps.
- **The output capacity is a hard limit.** Given a buffer of `dstcap` bytes, the compressor never writes past it, even when the data does not compress, and the decompressor never writes past the original size. One bundled LZ library wrote past its own advertised bound at some levels.
- **Deterministic.** The same input and level always give the same bytes, on every platform and thread count. zpaq-std's whole test harness compares archives byte for byte, so a compressor whose output depends on timing, threads or uninitialised memory cannot be verified.
- **Thread-safe, no global state.** Several blocks are compressed and decompressed at the same time. If the library needs a one-time initialisation, say so (zpaq-std runs it once, safely).
- **Safe on damaged input.** Decompressing a corrupted stream must fail cleanly: never write past the output buffer, never read past the input, never loop forever. zpaq-std fuzzes every codec with damaged blocks; this is where bundled libraries have failed before (a missing bounds update in an LZ decoder, a fixed iteration cap that cut real data).
- **Global symbols with a prefix of their own.** zpaq-std links many libraries into one binary; two of them sharing internal names (as fast-lzma2 and its fork ultra-fast-lzma2 do) means renaming every symbol of one at build time.
- **No dependencies.** zpaq-std has no system dependencies at all, so the library has to build from its own sources, with no other library, crate or unit. It can be written in C, C++, Rust or Free Pascal; see [Languages](#languages).

## Languages

zpaq-std is written in C++, but a compressor does not have to be. Whatever the language, it is called through a plain C interface (one compress and one decompress function, as above) and has to build for every target zpaq-std ships: Linux x86_64, Windows x64 and Windows x86, the Windows builds running on Windows 7 or later.

**A compressor in Rust or Free Pascal is always a plugin, never part of the program.** C and C++ compressors are linked into the full binary (and are plugins too in the plugins download); a Rust or Free Pascal one ships only as `codecs/<name>.dll` or `.so`, which both builds load. The release has an `extra-codecs` download with these plugins, to put next to the full program. Its blocks still carry a ZPAQL decoder inside zpaq-std, so any zpaq reads them without the plugin. sylz (Free Pascal) went in this way.

- **C and C++** build with the project's compilers, GCC and MinGW-w64.
- **Rust** builds with **Rust 1.77.2**, the last release whose Windows targets run on Windows 7, for `x86_64-unknown-linux-gnu`, `x86_64-pc-windows-gnu` and `i686-pc-windows-gnu`. The crate is built as a `cdylib` (the plugin) and exports `zpaqstd_codec_v1`. Two more conditions:
  - no other crates (zpaq-std vendors nothing from crates.io);
  - a panic must not abort the program: build with `panic = "unwind"` and catch it at the C boundary (`std::panic::catch_unwind`), returning an error. A damaged archive has to give an error message, not a crash.

- **Free Pascal** builds with **Free Pascal 3.2.2**, for `x86_64-linux`, `x86_64-win64` and `i386-win32`, as a `library` that exports `zpaqstd_codec_v1` (`cdecl`) and uses no units beyond the RTL. `make fpc-plugins` builds it; for Windows x86 it takes a cross `ppc386` (see [Building](Building)).

Rust and Free Pascal are newer here: the first compressor in each language also sets up its build in zpaq-std, so it takes longer to go in than a C one (Free Pascal's is in place since sylz). Every codec is also built as a plugin (`make plugins`, see [Building](Building#codecs-as-plugins-make-plugins)): a DLL or `.so` that exports `zpaqstd_codec_v1()`, the same C interface in any language. [`codec_check`](#check-it-yourself-first) works the same way for them: its adapter is a few lines of C that call your exported functions.

## Check it yourself first

[`tools/codec_check`](https://github.com/YadeWira/zpaq-std/tree/main/tools/codec_check) runs the checks zpaq-std runs before bundling a codec: round trips from exact-size buffers, determinism, output caps, and a few hundred damaged copies of every block, under AddressSanitizer and UndefinedBehaviorSanitizer. You fill in a small adapter with your codec's compress and decompress calls; [`examples/adapter_lz5.c`](https://github.com/YadeWira/zpaq-std/blob/main/tools/codec_check/examples/adapter_lz5.c) is a complete one. Run on LZ5 1.5, it finds the decoder over-read that the spare room in zpaq-std's buffers had hidden.

It is not required, but a codec that passes it skips the slowest part of the review. Paste its last lines in the proposal.

## Try it inside zpaq-std: -mat and -mae

Since 1.3.0 a codec can be used in real archives **without rebuilding zpaq-std**.
Build it as a plugin (the interface in
[`compressors/plug/zs_codec.h`](https://github.com/YadeWira/zpaq-std/blob/main/compressors/plug/zs_codec.h)),
put it in `codecs/` next to zpaq-std, and name it without the extension:

```
zpaq-std a test.zpaq files -mat:<file>:<codec>[:<level>]     test
zpaq-std a data.zpaq files -mae:<file>:<codec>[:<level>]     external, for a finished codec
```

- One file may hold several codecs: export `zpaqstd_codecs_v1(int i)`, returning the
  i-th one, or NULL past the last.
- Give your ZPAQL decoder through `data(ZS_DATA_ZPAQL, &size)`: a whole configuration
  as text. It decodes a segment made of the original size (u32 little endian) and
  what your `compress()` wrote, and must output exactly the original bytes; `$1` and
  `$2` in it are log2 of the segment and of the original size, rounded up.
- **`-mat`** shows your plugin and every block: sizes, ratio, times, and each block
  decoded back by your plugin and by your ZPAQL and compared. It works without a
  ZPAQL decoder too, so you can try the compressor first; for safety those blocks
  then carry a decoder that writes nothing, so another zpaq reports them damaged
  instead of giving back wrong data, and only zpaq-std with your plugin extracts them.
- **`-mae`** is for a finished codec: it needs your ZPAQL decoder (so the archive opens
  in any zpaq, whatever happens to the plugin), and zpaq-std warns that it is not an
  official codec and that its support is not guaranteed.

[`tools/plugin_example/zs_example.c`](https://github.com/YadeWira/zpaq-std/blob/main/tools/plugin_example/zs_example.c)
is a complete plugin with two codecs, one with its ZPAQL decoder and one without.
A codec that passes `-mat` (with `OK` from both decoders on your files) is most of
the way to becoming an official `-ma` codec.

### A codec for a specific format: -sat and -sae

Since 1.4.0, a codec that only makes sense for one kind of file (a JPEG or audio
recompressor, say) can be tried the same way, on the files it takes:

```
zpaq-std a test.zpaq files -sat:<file>:<codec>[+<level>][:<codec>[+<level>]...]
zpaq-std a data.zpaq files -sae:<file>:<codec>[+<level>][:<codec>[+<level>]...]
```

- Export one more function, `int zpaqstd_detect_v1(const char* codec, const void* src,
  size_t n)`: zpaq-std calls it with each whole file (up to 64 MB) and it returns 1 if
  that codec takes the file. Decide from the bytes only, never the name; give the same
  answer on every machine; never read outside `src`; and be safe on damaged or hostile
  files and with several threads calling at once.
- `compress()` then gets that file's block: the file followed by zpaq-std's list of
  fragments (8 + 4 × fragments bytes), which it must give back too, so your format
  has to keep bytes that follow its own end. So must your ZPAQL decoder.
- zpaq-std decodes every such block with your plugin (and with `-sat`, your ZPAQL)
  before writing it; one that does not come back identical is compressed as `-m` says.
- `-sae` needs your ZPAQL decoder, like `-mae`; `-sat` can do without it.

### Your codec's card: codecinfo

`data(ZS_DATA_INFO, &size)` may return `key=value` lines (`author`, `repo`, `license`,
`version`, `commit`, `format`, `notes`, or any other key). `zpaq-std codecinfo
<file>:<codec>` shows them, next to what zpaq-std works out itself: the SHA-256 of
your plugin file and of your ZPAQL decoder's text, and which of `-mae`, `-mat`, `-sae`
and `-sat` can use the codec. The card is only shown, never acted on.

### Writing a good -sa / -sae codec

What PJA's codecs taught us. None of it is required to pass `-sat`; all of it decides
whether the codec is worth using.

**You write the ZPAQL decoder.** For `-ma` zpaq-std writes the decoder; for a codec
for a specific format the model is yours, and so is its decoder.

- It is copied into every block, so its size counts against what the codec saves:
  measure the archive with the decoder in it, against `-m` and `-ma` on the same files.
- The limit is 64 KB of bytecode; stay well under it, so a better model still fits
  later (PJA's stream v7 decoders are about 35 KB).
- Other zpaqs, and zpaq-std without your plugin, extract by running it, so its
  speed is how slow your archives are for everyone else. Time it in zpaq 7.15.
- **Generate it; don't write it by hand.** PJA compiles a small language to ZPAQL
  (at build time only) and takes the model's constants, tables and mixers from its
  own Pascal source, so the model and the decoder cannot drift apart.
- **Freeze the generated decoder.** Once archives hold it, it must not change even
  when your generator gets better: build the frozen ones with frozen options, and
  keep a check that regenerates them and compares byte for byte.

**Making the decoder small.** The biggest lever is where variables live. R0..R255
and H[0..255] are one instruction away; anything above costs an address build at
every use. Put the most used variables there, and let functions that never call
each other share places. PJA's numbers:

| step | `pjaz` | v7 decoder |
|---|---:|---:|
| as first generated | 63,925 B | 71,052 B (over the 64 KB limit) |
| short constants ([issue #4](https://github.com/YadeWira/zpaq-std/issues/4), kaitz) | 56,635 B | |
| variables placed by use | 39,458 B | |
| frames shared between functions that never share a call chain | | 35,573 B |
| kaitz's peephole patterns (`a=r N` right after `r=a N`, a dead `b=a`, skipping a table's zeros at start) | | 35,104 B |

**ZPAQL is 32-bit integer arithmetic.** If your native model uses 64 bits (sums,
divisions, masks), the decoder has to reproduce it exactly: sums mod 2^32 when that
is all they are used for, divisions split into a quotient and a remainder that fit
in 32 bits, 64-bit masks as counts and loops. Better: design the model for ZPAQL
from the start. No floating point in the model.

**Say what you recommend for the files you do not take (2.9.0).** `zpaqstd_detect_v1`
may answer **2**: "of my format, but I do not take it". Your card (`ZS_DATA_INFO`) may
carry `fallback_ma=<codec>[:<level>],...` and `fallback_m=<n>,...`, up to five each,
the best first; an entry zpaq-std does not know is skipped. With `+rcmd` or `-rcmd`
zpaq-std writes those files with the first method of your lists that it has. Without
it, and in older versions, 2 is 0.

**Cap the weight of a group if your decoder is slow by something other than bytes
(2.9.0).** Answer `query(ZS_QUERY_GROUP_WEIGHT)` (5) with the most "weight" a group
of your files may hold, and `query(ZS_QUERY_WEIGHT)` (4) with the weight of one file,
in your own measure (PPA: the bytes of an image's pixels). zpaq-std closes the group
before the file that would pass the cap; a file heavier than the cap goes alone.
`tools/plugin_example/zs_example.c` has both (`rlew`, and detect's answer 2).

**Let several files share a block.** Answer 1 to `query(ZS_QUERY_SEGMENTS)` and make
the decoder start afresh at the end of each segment (it sees `a > 255` there). Only
H, M and the registers persist: everything your decoder keeps between bytes
(counters, state, a heap) must go back to zero. zpaq-std then puts the files your
codec takes in one block, one segment each, up to 32 MB (the other files wait until
it is full), and the decoder travels
once per block instead of once per file. For files of a few hundred KB this is most
of the gain.

**Size the decoder's memory per block.** A decoder that uses `$3`..`$5` goes through
`data(ZS_DATA_ZPAQL_ARGS)` (and NULL for `ZS_DATA_ZPAQL`), and `query(ZS_QUERY_ZPAQL_ARGS)`
says, for each block, how much it needs, so a small file does not ask for the memory
of the biggest one. Compute that answer from the very allocations the decoder makes:
counted separately, an error shows only with big files. And `detect` should say no
to a file whose decoder would need more than the limit.

**Give a z variant, if your files repeat.** Similar files (one picture coded several
ways, a series of scans) share long stretches of your codec's output. Export a second
codec named `<codec>z` whose library string is the base's with `, lz77` added before
the final ` (...)` (`pja stream v7 (YadeWira/PJA)` → `pja stream v7, lz77 (YadeWira/PJA)`).
It gives only a ZPAQL: zpaq's level 1 LZ77 expander in front of your decoder.

- zpaq-std runs the LZ77 over the block's segments, and a match may reach back into
  earlier files of the block. The block goes as z only when that takes fewer bytes,
  decoder included. A z codec is never used by itself.
- M is a ring of 2^`$1` bytes (16 to 24). Test with the smallest window that holds
  the biggest segment, so M wraps several times.
- The z decoder's `$3` is the largest your base codec's query gives over the block's
  segments.
- With PJA, 244 arithmetic-coded variants of 12 images (about 20 codings each) went
  from 71% to 19% of their size.

**Detect cheaply, and say no when another codec does better.** `zpaqstd_detect_v1`
sees every file up to 64 MB, so decide from the header and stop. Take a file only if
you can compress it and give it back: a file you take and then fail on costs a
compress, a check and a fallback to `-m`. A codec may also refuse what another does
better: `pjax` takes only what `pja` cannot do, or where it gains enough to pay for
its bigger decoder. So the order matters; with `-sae` it is the order written in
`-sae:file:c1:c2`.

**Threads.** zpaq-std compresses, checks and extracts a block's segments on several
threads at once, so `detect`, `compress` and `decompress` must not share mutable
state. A codec that can split one big file may also export
`void zpaqstd_threads_v1(int n)` (since PJA 0.5.1): zpaq-std calls it once, when it
loads the plugin, with the threads `-t` gives, and the plugin shares them among the
calls running. PJA: 4 big MPOs, 2x faster to compress and 2.6x to extract.

**The same bytes everywhere.** x86 and x64, Linux and Windows must write the very same
archive. In C: `-fwrapv` and `-ffp-contract=off`. C inside a Windows DLL without its
runtime: `-fno-stack-protector`, and with gcc `-fno-tree-loop-distribute-patterns`
(otherwise gcc puts in calls to `memset`/`memcpy`).

**Test before sending it.**

- Native and ZPAQL bit for bit in your own suite, not only through `-sat` (PJA runs
  its decoders in libzpaq and in its own Python interpreter).
- Sets of real files, and at least one with files that repeat or resemble each other.
- Each archive extracted three ways and compared: zpaq-std with the plugin (native),
  zpaq-std without it, and zpaq 7.15 (both run your ZPAQL).
- `-sat` on all of them: it checks every block with your plugin and your ZPAQL.
- Damaged and truncated files: `detect` and `compress` must say no, not crash. A
  damaged segment must not hang the decoder: bound every loop, and fuzz it.

**A new format, a new name.** Once an archive holds blocks of your codec, the name
means that decoder for good: a reader decodes natively only when the block's ZPAQL is
byte for byte the one your plugin gives for that name, and otherwise runs the block's
ZPAQL (correct, but slow). Keep the old codec in the plugin, so old archives still
decode natively, and put the new format next to it under a new name (PJA's `pja`
stays, and `pja7` is another codec beside it).

## Format stability

Every block carries a frozen copy of its decoder. So:

- **A frozen format is the easy case.** It gets a decoder once, and that is it.
- **A format that still changes can still come in, as experimental.** What an archive already holds never changes (its decoder travels with it); a new format gets a **new** decoder with a new name, next to the old one. `-ma:lz6` worked this way until 1.9.0, when it became stable.
- A version or format byte at the start of the stream is welcome, but not required.

Tell us which of the two it is, and whether the format depends on the level.

## How hard is the ZPAQL decoder?

For `-ma`, zpaq-std writes the ZPAQL decoder itself; you do not need to know ZPAQL (for `-sa`/`-sae` it is yours: see above). But the format decides how big, and how fast for other tools, that decoder will be. For reference, the decoders already done:

| kind of format | examples | decoder size |
|---|---|---|
| byte-aligned LZ, no entropy coding | LZ5 / lz6, snappy, LZAV, heatshrink | 0.3–0.6 KB |
| LZ + static Huffman | deflate, Lizard 30–49 | 3–4 KB |
| LZ + adaptive range coder | LZMA, LZMA2 | ~2 KB |
| BWT / sort transform + entropy | bzip2, bzip3, libbsc | 2–11 KB |
| tANS / FSE, big static tables | zstd, lzfse, brotli | 5–10 KB (+ a data prefix for brotli) |
| adaptive Huffman, many models | LZHAM | ~24 KB |
| model tied to its memory allocator | PPMd | ~9 KB, 128 MB per block |

What helps:

- **Simple entropy coding** (or none) makes the decoder small and fast for other tools.
- **Fixed tables that are data, not code** can travel as a data prefix in the block (brotli's dictionary does), but they cost that size in every block.
- **A decoder whose behaviour depends on memory addresses or allocation order** (PPMd) has to be emulated exactly; it works, but it is the heaviest case.

The limits a ZPAQL decoder lives in: at most 64 KB of bytecode, no subroutines, two memory arrays (bytes and 32-bit words) of a declared power-of-two size, and 32-bit integer arithmetic.

## Things that break 32-bit or Windows 7 builds

- 64-bit-only code: `size_t` or `long` assumed to be 64 bits, pointer-to-integer casts, 64-bit atomics without a fallback.
- SIMD without a portable fallback (the build has to work without AVX2).
- Windows APIs newer than Windows 7 (for example `GetSystemTimePreciseAsFileTime`, `CreateFile2`, `VirtualAlloc2`), or runtime libraries that need them (the UCRT `api-ms-win-crt-*` DLLs): zpaq-std links against the classic msvcrt, which every Windows since XP has.
- Thread-local storage or `std::thread` features the MinGW toolchain cannot provide in a static build.

If you are not sure, say so: zpaq-std builds and tests on real Windows 7 x64 and x86 virtual machines anyway.

## What to send

The [Propose a compressor](https://github.com/YadeWira/zpaq-std/issues/new?template=new-compressor.yml) form asks for all of this:

- A link to the source (a **tag**, or a commit), and its license. Tagged releases make it easy to pin a version and to say which one fixed what.
- Whether the format is frozen or still changing.
- The levels you would expose, and the one you would make the default.
- If you have them: test vectors (inputs and their compressed streams), and how much memory compression and decompression take.

## What happens next

The same process every codec so far went through:

1. The library is bundled under `compressors/`, unmodified, with a `VERSION` file that pins the tag or commit.
2. A reference decoder is written in Python first and checked against your library on real streams.
3. The ZPAQL decoder is generated from it and checked against both, on hundreds of streams at every level.
4. The codec is wired into `-ma`, and zpaq-std's battery runs: round trips of every command and switch, damaged archives, stress, and cross-reading by zpaq 7.15, zpaqfranz and older zpaq-std versions.
5. It is built for Linux x64 and Windows x64 and x86, and tested on real Windows 7.
6. It ships in the next release, marked experimental if its format may still change. You are credited in the release notes, the README and the [CONTRIBUTORS](https://github.com/YadeWira/zpaq-std/blob/main/CONTRIBUTORS) file.

## When a bug is found

Anything found on the way, or later (a crash on damaged input, a platform issue), is reported to you with the input that triggers it, and fixed in **your** repository: zpaq-std waits for the fix and bundles the new version. zpaq-std does not patch your code on its own. The one exception is a library nobody maintains any more: fast-lzma2 1.0.1 carries a decoder-only patch, backported by the maintainer of its fork ultra-fast-lzma2 and documented in `compressors/fl2/PATCHES`.

Fixes that only touch the decoder are the easy kind: compressed bytes do not change, and archives already written are unaffected.

## From experimental to stable

A codec comes in as **experimental** while its encoder or format may still change. It loses the label, and the `00603` warning, when:

- its damaged-input fuzzing in zpaq-std, under AddressSanitizer, is clean, and so is the ZPAQL decoder's (it must reject damaged data quickly, never hang, never write past the original size);
- it round-trips at every level on a large set of real files and on big blocks (the 16 MB and larger blocks of `-m` levels 4 and up), extracted identically by zpaq-std, zpaq 7.15 and zpaqfranz, natively and through its ZPAQL;
- it passes zpaq-std's battery and Windows 7 x64 and x86.

A frozen format is not required: each format of a codec gets its own ZPAQL decoder and its own tag (`zxc9`, `sylz2`), so a later format never makes older archives unreadable. What a format change does bring is a different output from that codec in a later zpaq-std release, as a new zstd or brotli version can.

kanzi (in pre54), ultra-fast-lzma2 (in pre58) and zxc (after 1.3.0) went this way.
