# Portable codecs

**All 30 `-ma` switches write archives that any zpaq extracts.** A zpaq block
can carry its own decompressor as a ZPAQL program (the post-processor), and every
zpaq that follows the specification runs it without knowing what algorithm it is —
that is how zpaq's own `-m1`/`-m2` work. zpaq-std writes such a program for each
codec, and recognises its own programs byte for byte to decode natively instead,
at full speed (only for blocks tagged `zpaqstd-ma2:`: zpaqf's `-m3` carries the very
same LZMA program and still runs it).

Measured against the two reference implementations:

| method | zpaq 7.15 | zpaqfranz |
|---|---|---|
| `-m0` … `-m9` (native; `-m7` … `-m9` are zstd blocks with their ZPAQL decoder) | extracts correctly | extracts correctly |
| `-ma` with lz4, lz4hc, lz4f, lzav, lz5, lz5hc, lz5f, lz6, lz6hc, lz6hc1, lzma, flzma2, uflzma2, kanzi, lz, snappy, deflate, hs, lizard, bzip2, bz2, bzip3, zstd, lzfse, brotli, lzh, bsc, ppmd, sylz, zxc | **extracts correctly** | **extracts correctly** |
| old-format `-ma` blocks (no ZPAQL decoder: every codec up to pre23, bsc/lzh/ppmd until pre40–pre42) | skips those blocks, non-zero exit | skips those blocks, non-zero exit |

The old-format blocks carry a **post-processing type that no zpaq knows**, so other
tools reject them by name (`unknown post processing type`) instead of failing on a
hash like a corrupt archive. **Since pre49 zpaq-std no longer reads them either**
(`31320 old -ma block format, no longer supported`): use zpaq-std pre48 or older for
archives that hold them. zpaq-std no longer writes them.

## The portable codecs, by name

**`-ma:lz4` and `-ma:lzav` write the blocks of zpaqfranz 65.3–65.4's `-m6` and
`-m7`**, with the same frozen ZPAQL decoders, so the archives of zpaq-std 1.x and of
those zpaqfranz versions are read natively. zpaqfranz dropped LZ4 and LZAV in 65.5d
(its `-m6` is now an enhanced `-m4`, its `-m7` zstd); since 2.0.0 zpaq-std bundles them itself
(LZ4 and LZAV in `compressors/`). `-ma:lz4:1…4` and `-ma:lz4f` compress fast,
`-ma:lz4:5…12` and `-ma:lz4hc` with LZ4's HC; `-ma:lzav:0` is LZAV's fast mode,
`-ma:lzav:1` its high-ratio one.

**Since 2.5.0 `-ma:lzav` writes LZAV's format 4.** LZAV 7.0 brought a new data
format and no longer writes format 3, so the blocks carry a new frozen decoder,
`LZAV4_PCOMP` (any zpaq runs it; zpaq-std decodes natively). It writes 1–4% less
than format 3 (text gains the most). The format 3 blocks, of zpaq-std 2.0.0–2.4.0
and of zpaqfranz 65.3–65.4's `-m7`, are read as before: natively only when the
stream's format is the one its decoder reads.

Each portable codec is named after the ZPAQL decoder its blocks carry. The
switch stays the same; the name is what the block holds.

| switch | name | decoder in the block | bytecode | in other tools (JIT / no JIT) | memory per thread |
|---|---|---|---|---|---|
| `-ma:lz5` / `lz5hc` / `lz5f` | **ZPAQLZ5** | LZ5 v1.5 block, zpaq-std | 433 B | 62–103 / 11 MB/s | 4 MB |
| `-ma:lz6hc1` (`-ma:lz6` up to 2.9.0, `-ma:lz6hc` up to 2.24.0) | **ZPAQLZ6** | lz6's portable profile (LZ5 v1.5 blocks), its own program since 65.4m-pre43 (up to pre42: ZPAQLZ5) | 427 B | same | 4 MB |
| `-ma:lz6` (since 2.10.0) | **ZPAQLZ6SEQ** | lz6's seq blocks (format 2), in chunks of up to 16 MiB; zpaq-std | 6,810 B | about 60 / 7 MB/s | 64 MiB |
| `-ma:lz6hc` (since 2.23.0; `-ma:lz6hc2` up to 2.24.0) | **ZPAQLZ6HC2** | lz6's hc v2 blocks, in chunks of up to 16 MiB; zpaq-std | 1,525 B | about 75 MB/s with JIT (zpaq 7.15, 240 MB) | 64 MiB |
| `-ma:lzma` | **ZPAQLZMA** | LZMA1, **kaitz** (zpaqf) | 1,998 B | 13–36 / 0.8–2.3 MB/s | 2 × dictionary |
| `-ma:lz` | **ZPAQLZIP** | the same ZPAQLZMA program (lzip's LZMA1, re-wrapped) | 1,998 B | same | 2 × dictionary |
| `-ma:flzma2` | **ZPAQFLZMA2** | LZMA2, zpaq-std, derived from kaitz's | 2,155 B | 22–40 / 1.6–2.3 MB/s | block + compressed |
| `-ma:kanzi` 1–2 | **ZPAQKANZI1B** (since pre54; **ZPAQKANZI** before) | kanzi 2.6.0, bitstream 7 (LZX; DNA + LZ + Huffman), zpaq-std | ~4.2 KB | 25–73 / 5.5–8.3 MB/s | block + compressed + entropy output |
| `-ma:kanzi` 3–4 | **ZPAQKANZI3B** (since pre54; **ZPAQKANZI3** before) | kanzi 2.6.0, bitstream 7 (TEXT, UTF, PACK, MM, LZX + Huffman; EXE, ROLZ with ANS), zpaq-std | ~24.8 KB + 5,487 B dictionary prefix | 13–39 MB/s (JIT) | level 3: M about 2 x the block; level 4: about 6 x + 8 MB; H 32 MB for a 16 MB block |
| `-ma:kanzi` 5–6 | **ZPAQKANZI5C** (since pre54; **ZPAQKANZI5B** in pre51–53, **ZPAQKANZI5** before) | kanzi 2.6.0, bitstream 7 (TEXT, UTF, BWT, RANK/SRT, ZRLT; ANS0 / FPAQ), zpaq-std | ~10.1 KB + 5,487 B dictionary prefix | 2.6–12 MB/s (JIT) | M about 2 x the block, H 4 bytes per byte of block (BWT) |
| `-ma:kanzi` 7 | **ZPAQKANZI7B** (since pre54; **ZPAQKANZI7** before) | kanzi 2.6.0, bitstream 7 (LZP, TEXT, UTF, BWT, LZP; CM), zpaq-std | ~8.3 KB + 5,487 B dictionary prefix | 4–7 MB/s (JIT) | M about 2 x the block, H 4 bytes per byte of block (BWT) |
| `-ma:kanzi` 8–9 | **ZPAQKANZI8B** (since pre54; **ZPAQKANZI8** before) | kanzi 2.6.0, bitstream 7 (EXE, RLT, TEXT, UTF, DNA; TPAQ / TPAQX), zpaq-std | ~18.9 KB + 5,487 B dictionary prefix | ~1 MB/s (JIT) | large: a 63 MB block took 440 MB (8) and 1 GB (9) in zpaq 7.15 |
| `-ma:uflzma2` | **ZPAQUFLZMA2** | the same LZMA2 program + one instruction, its own since 65.4m-pre45 | 2,159 B | same | block + compressed |
| `-ma:snappy` | **ZPAQSNAPPY** | snappy block, zpaq-std | 307 B | 50–100 / 13 MB/s | 64 KB |
| `-ma:lz4` / `lz4hc` / `lz4f` | frozen LZ4 decoder (zpaqfranz 65.3–65.4's `-m6`) | LZ4 block, LZ4 1.11.0 | — | — | 64 KB |
| `-ma:lzav` | frozen LZAV decoder `LZAV4_PCOMP` (since 2.5.0; up to 2.4.0 zpaqfranz 65.3–65.4's `-m7`, format 3) | LZAV format 4, LZAV 7.1 | — | — | the block |
| `-ma:deflate` | **ZPAQDEFLATE** | raw DEFLATE, zpaq-std (puff's method) | 2,898 B | 35–54 / 2.1–2.7 MB/s | block + compressed |
| `-ma:hs` | **ZPAQHS** | heatshrink (heatshrink-ex), zpaq-std | 265 B | ~64 / 5.8 MB/s | 2–16 KB |
| `-ma:lizard` 10–29 | **ZPAQLIZARD** | Lizard fastLZ4 + LIZv1, zpaq-std | 1,210 B | 70–95 / 10–12 MB/s | block + compressed |
| `-ma:bzip2` | **ZPAQBZIP2** | bzip2 (libbzip2 1.0.8), zpaq-std | 1,964 B | ~17 / ~1 MB/s | compressed + 4 MB (H) |
| `-ma:bz2` (experimental) | **ZPAQBZ2** | ZPAQBZIP2 + one instruction (same format) | 1,968 B | as ZPAQBZIP2 | as ZPAQBZIP2 |
| `-ma:sylz` (plugin only) | **ZPAQSYLZ4** | sylz formats v4 and v2 (syc v0.8.0, v4 frozen): three streams, a token table each chunk can change. Generated by `compressors/zpaqsylz45/gen.py 4` | 2,361 B | ~73 MB/s in zpaq 7.15 (level 1) | the segment and a 64 KiB output window in M (pm 17–31, sized per block); H: the token table |
| `-ma:sylz` up to 2.10.0 | **ZPAQSYLZ** | sylz format v2 (syc v0.4.2), generated from sylz's token table | ~1.9 KB | 60 / 7.8 MB/s | H: 4 bytes × (256 + control stream), about 3 × the block at most; M 128 KB |
| `-ma:sylzec` (plugin only, in sylz's file) | **ZPAQSYLZ5** | sylz formats v5, v4, v3 and v2 (syc v0.8.0, v5 frozen): v4 with Huffman-coded literals in chunks of 65,536 symbols, 8 streams. Generated by `compressors/zpaqsylz45/gen.py 5` | 3,234 B | ~66 MB/s in zpaq 7.15 (level 1) | the segment, one literal chunk and a 64 KiB output window in M (pm 18–31, sized per block) |
| `-ma:sylzec` up to 2.10.0 | **ZPAQSYLZ3** | sylz format v3 (syc v0.4.2): Huffman-coded literals in chunks of 65,536 symbols, 4 streams; reads v2 blocks too. Generated by `compressors/zpaqsylz3/gen.py`, checked against `ref3.py` | 4,489 B | ~54 MB/s in zpaq 7.15 (level 1) | the segment, the literals and the output in M (pm 17–31, sized per block) |
| `-ma:zxc` | **ZPAQZXC** | zxc format 9 (zxc 0.15.0): RAW, GLO and GHI blocks, RLE and PivCo Huffman literals, Huffman tokens | 4,804 B | 58–73 / 11–12 MB/s at level 3; 27–33 / 1.2–1.6 MB/s at level 7 | the segment, two zxc blocks (512 KB each) and the output; H 4096 words |
| `-ma:zstd` | **ZPAQZSTD** | zstd (RFC 8878), zpaq-std; Huff0 and FSE from ZPAQLIZARDH | 7,505 B | 47–70 / 3.5–4 MB/s | compressed + 128 KB + output |
| `-ma:lzfse` | **ZPAQLZFSE** | lzfse (FSE + LZVN), zpaq-std | 4,931 B | ~48 / ~3.5 MB/s | compressed + 64 KB + output |
| `-ma:lizard` 30–49 | **ZPAQLIZARDH** | the same + Huff0 (zstd's Huffman), zpaq-std | 3,651 B | 42–102 / 3–8.5 MB/s | block + compressed + 512 KB |
| `-ma:bzip3` | **ZPAQBZIP3** | bzip3 (libbz3 1.5.5), zpaq-std | 2,272 B | ~5 / ~0.2 MB/s | compressed + 2.3 MB + 8 MB (H) |
| `-ma:brotli` | **ZPAQBROTLI** | brotli (RFC 7932), zpaq-std, from the specification | 9,535 B | 40–44 / 2.3–2.5 MB/s | 126 KB prefix + compressed + output |
| `-ma:lzh` | **ZPAQLZHAM10** | LZHAM 1.0 (lzham-ex, 1 MB dictionary), zpaq-std | 17,542 B | 32–94 / 2.7–8.5 MB/s | compressed + output + 64 KB (H) |
| `-ma:lzh` up to 1.5.1 | **ZPAQLZHAM** | LZHAM's pre-1.0 alpha format (1 MB dictionary), zpaq-std | ~23.7 KB | 5–50 / 0.4–4 MB/s | compressed + output + 512 KB (H) |
| `-ma:bsc` | **ZPAQBSC** | libbsc 3.4.0 (ST3–ST5 + static QLFC), zpaq-std | ~11.1 KB | 2–9 / 0.3–0.6 MB/s | 40 KB prefix + compressed + 2 × block (M), 4 MB + 4 × block (H) |
| `-ma:bsc:10` | **ZPAQBSCB** | libbsc 3.4.0 (BWT + static QLFC), zpaq-std, since 2.13.1 | ~10.3 KB | as ZPAQBSC | as ZPAQBSC |
| `-ma:ppmd` | **ZPAQPPMD** | PPMd var.H (Ppmd7, 7-Zip SDK, 7z range coder), zpaq-std | ~9.1 KB | 0.6–3.5 / 0.1–0.2 MB/s | the model heap (64 MB, or the M of `-ma:ppmd:N:M`) + compressed (M) |

`lz6` has its own decoder, ZPAQLZ6, since 65.4m-pre43: same block format as ZPAQLZ5, a program of its own, so lz5 and lz6 never share a decoder again (if either needs a new one, the other is untouched).

## ZPAQLZ5: an `-ma` codec any zpaq can extract

A zpaq block can carry its own decompressor as a ZPAQL program (the
post-processor), and any zpaq that follows the specification runs it without
knowing what algorithm it is — that is how zpaq's own `-m1`/`-m2` work. ZPAQLZ5 is
an LZ5 block decoder written in ZPAQL, and every `-ma:lz5` block carries it:

| | |
|---|---|
| decoder size | about **430 bytes** per block |
| decode speed in other tools | **62–103 MB/s** with the ZPAQL JIT, **11 MB/s** without |
| zpaq-std itself | recognises its own decoder byte for byte and decodes LZ5 **natively** |
| older zpaq-std versions (pre20 on) | run the ZPAQL, so they extract these archives too |

One decoder serves the three LZ5 switches, because `lz5`, `lz5hc` and `lz5f`
write the same block format. Since 65.4m-pre56 they compress with
[lz5-ex](https://github.com/YadeWira/lz5-ex), a fork of LZ5 1.5 that writes that same
format (two out-of-bounds reads of LZ5 1.5 fixed; since pre58, lz5-ex 1.5.2, 1.5.3 since
1.0.1 and 1.5.4 since 2.1.1, with the same code, whose
decoder also checks match offsets by distance and whose HC levels compress faster):
ZPAQLZ5 did not change, and it decodes the blocks of both, checked with
zpaq 7.15 on 180 combinations and on Windows 7. lz6's portable profile is that format too (LZ5 v1.5,
frozen by lz6), and up to pre42 `-ma:lz6` carried ZPAQLZ5; since pre43 it carries
**ZPAQLZ6**, which decodes the same blocks with a program of its own. Its bytecode
has to differ from ZPAQLZ5's: pre24 to pre42 recognise ZPAQLZ5 byte for byte and skip
the ZPAQL, so with a tag they do not know they would hand back the compressed
bytes; with an unknown bytecode they simply run it. Measured: identical output and
speed to ZPAQLZ5, and zpaq 7.15, zpaqfranz and pre20 to pre42 (pre24 included)
extract it identically. `-ma:lz6` caps its window at 4 MB, so a foreign zpaq needs 4 MB
per thread, not 16.

> **Since 2.10.0 `-ma:lz6` is lz6's seq engine, and the profile described here is `-ma:lz6hc1`** (`-ma:lz6hc` from 2.10.0 to 2.24.0)
> (the same bytes, decoder and tag: archives written with `-ma:lz6` up to 2.9.0 are read as ever).
> In this section, `-ma:lz6` is that profile, as it was when each measurement was made.
>
> **The seq engine (`-ma:lz6`, ZPAQLZ6SEQ).** lz6's own format: an LZ match finder with tANS-coded
> sequences and Huffman or rANS literals. zpaq-std writes each zpaq block as self-contained seq
> blocks of up to 16 MiB (`[n][size][block]...`), so the decoder's memory is bounded: 64 MiB for
> another zpaq. It asks lz6 (`LZ6_compress_seq_opt`) for the parts the decoder covers: normal,
> stored and x86 blocks, literal modes 0, 1, 5, 7 and 8. The decoder is written once, in a small
> subset of Python (`compressors/zpaqlz6seq/lz6seq_src.py`): `zref.py` runs it as the model and
> `gen.py` compiles the same text to ZPAQL. It writes a chunk only after it decoded and checked
> whole. Checked on 2,578 cases (lz6's 80 test vectors, real blocks at levels 1 to 13, 898 damaged
> streams, archives extracted by zpaq 7.15). Silesia (212 MB, 16 threads): `-ma:lz6:5` 27.3% in
> 10 s, `-ma:lz6:9` 25.7% in 60 s; `-ma:zstd:19` 25.3% in 82 s.
>
> **hc v2 (`-ma:lz6hc`, ZPAQLZ6HC2, since 2.23.0; named `-ma:lz6hc2` up to 2.24.0).** lz6's third block format (lz6 2.2.0,
> `lz6_HC2_format.md`, frozen): a byte-aligned LZ with two repeat offsets and 1-, 2- and 3-byte
> offsets in three streams, made for decoding speed, without entropy coding. Levels 1 to 15 (9 by
> default) are lz6's `LZ6_compress_hc2`. zpaq-std writes chunks of up to 16 MiB in the same
> container as the seq engine, and its decoder is written the same way (`compressors/zpaqlz6hc2/`,
> 1,525 bytes of ZPAQL). Checked on lz6's 110 hc v2 vectors in zpaqd, every level extracted by zpaq
> 7.15, and 300 damaged archives. 240 MB (silesia.tar and 27 MB of other data), one thread:
> `-ma:lz6hc2:9` 74.8 MB, compressed in 8.5 s, extracted in 0.68 s; `-ma:lz6hc:9` 76.2 MB, 11.1 s,
> 0.77 s; `-ma:lz6:7` 58.9 MB, 31.1 s, 0.87 s.
>
> **lz6 is stable since 1.9.0** (lz6 1.7.1; lz6 has had stable releases since 1.7.0).
> The *block format* `-ma:lz6` writes is the one lz6 froze as its portable profile:
> every archive carries its own decoder and stays readable, by zpaq-std and by any
> other zpaq. Any future lz6 format would get a new name, never this one.

Measured on 19.9 MB (text, binary, 3 MB of random data), one thread:

| method | archive | CPU | opens in zpaq 7.15 |
|---|---|---|---|
| `-m1` | 8.47 MB | 1.11 s | yes |
| `-ma:lz4f` | 13.96 MB | 0.26 s | no |
| `-ma:lz5f` | 10.52 MB | 0.31 s | yes |
| **`-ma:lz6`** (0, fast) | **10.22 MB** | **0.31 s** | **yes** |
| `-ma:lz6:9` | 9.09 MB | 1.09 s | yes |
| `-ma:lz6:15` | 8.34 MB | 5.70 s | yes |

The decoder is frozen: every archive already written carries its own copy, and
zpaq-std recognises it byte for byte.

## ZPAQLZMA: LZMA that any zpaq can extract

`-ma:lzma` compresses each block with the LZMA SDK and carries **kaitz's LZMA
decoder written in ZPAQL**, taken unchanged from his
[zpaqf](https://github.com/kaitz/zpaqf) (public domain), where it serves his own
`-m3`. zpaq 7.15 and zpaqfranz extract these archives byte for byte.

| | |
|---|---|
| decoder size | about **2 KB** per block (1,998 bytes) |
| decode speed in other tools | **13–36 MB/s** with the ZPAQL JIT, **0.8–2.3 MB/s** without |
| memory in other tools | 2 × the dictionary, per thread: **32 MB** for a 16 MB block |
| zpaq-std itself | recognises the decoder byte for byte and decodes LZMA **natively** |
| older zpaq-std versions (pre20 on) | run the ZPAQL, so they extract these archives too |

What it adds is the combination: LZMA's ratio **and** fast extraction, readable
anywhere. `-m3` compresses about as well but extracts as slowly as it compresses;
`lz6` extracts faster but compresses much less. Measured (extraction in zpaq-std,
one thread; for the zpaqf row, zpaq 7.15 running the ZPAQL):

| data | `-ma:lzma` (zpaqf's LZMA) | `-m3` | `-ma:lz6:15` |
|---|---|---|---|
| dickens, 10.2 MB text | 2.84 MB, x 0.37 s | 2.30 MB, x 2.5 s | 3.76 MB, x 0.11 s |
| samba, 21.6 MB binary | 3.93 MB, x 0.54 s | 4.05 MB, x 5.0 s | 4.92 MB, x 0.17 s |

zpaq-std only takes the native shortcut for blocks tagged as its own
(`zpaqstd-ma2:`): zpaqf's `-m3` blocks carry the very same program, and zpaq-std
still runs it for them, exactly as before.

## The others

- **ZPAQFLZMA2** (`-ma:flzma2`): fast-lzma2 writes LZMA2 — LZMA cut into chunks
  of up to 2 MB, each with its own header, which can restart the decoder, change
  properties, reset the dictionary or be stored uncompressed. No LZMA2 decoder in
  ZPAQL existed, so zpaq-std wrote one on top of kaitz's LZMA1 decoder: his
  per-symbol loop is kept verbatim, and a chunk walker goes around it. Verified
  with zpaq 7.15 on 80 fast-lzma2 streams (8 inputs × levels 1–10, every chunk
  type).
  zpaq-std itself decodes `-ma:flzma2` and `-ma:uflzma2` blocks natively, with the
  libraries' own decoders. Since 65.4m-pre57 both reject two kinds of corrupt chunk
  they used to accept: one could make them read up to 20 bytes past their input,
  the other left `pb` uninitialized and crashed ultra-fast-lzma2's assembler
  decoder. `-ma:uflzma2` moved to ultra-fast-lzma2 1.6.1, and fast-lzma2 1.0.1
  carries a backported patch (`compressors/fl2/PATCHES`). Since pre58 both also
  reject an LZMA chunk that declares more packed bytes than its data uses
  (ultra-fast-lzma2 1.6.2, and the same fix in the fast-lzma2 patch). Compressed
  bytes, and the ZPAQL programs, did not change. Since 1.5.1 fast-lzma2 is 1.1.1,
  from the `fast-lzma2/` directory of ultra-fast-lzma2, which carries these fixes
  (its `lzma2_dec.c` is byte for byte the patched one), so the patch is gone.
- **ZPAQKANZI** (`-ma:kanzi`, levels 1 and 2, pre47 to pre53): kanzi writes a chain of
  transforms and one entropy coder per level, in blocks with their own header. zpaq-std
  stores kanzi's stream without its stream header (headerless) and puts the level in
  a 5-byte header of its own, so the decoder only reads blocks: a mode byte (normal,
  raw copy or transformed copy, and which transforms were skipped), the size, and the
  payload. Level 1 is LZX (literals, tokens, distances and extra lengths in four
  areas, two repeat distances); level 2 is DNA (2 or 4 bases per byte, or aliases)
  and LZ, under canonical Huffman (12-bit codes, 16 KB chunks, each split into 4
  interleaved streams). Written from a Python reference that was checked against
  kanzi's decoder, and verified with zpaq 7.15 on 141 streams, including a
  hand-built block for the one case kanzi's compressor never produces (a one-symbol
  Huffman chunk). kanzi's format changes about once a year and its CM/TPAQ entropy
  (levels 7-9) once changed without a new version number, so kanzi is pinned and
  each new format gets a new decoder. Levels 5-6 came in 65.4m-pre48 (ZPAQKANZI5),
  3-4 in pre50 (ZPAQKANZI3), 7 in pre51 (ZPAQKANZI7, with ZPAQKANZI5B for 5-6), and 8-9 in pre52 (ZPAQKANZI8):
  all of kanzi's levels.
- **ZPAQKANZI5** (`-ma:kanzi`, levels 5 and 6, written by pre48 to pre50; since pre51
  levels 5-6 write ZPAQKANZI5B, below, and ZPAQKANZI5 stays recognised for the
  archives that carry it): kanzi's levels 5 and 6 exactly, a
  separate program so that ZPAQKANZI (levels 1-2) stays untouched. It undoes, in order,
  the entropy coder (order-0 rANS with 4 interleaved states for level 5; FPAQ, an
  adaptive binary coder with a 56-bit range, for level 6, done in 24 + 32-bit halves),
  ZRLT, RANK (level 5) or SRT (level 6), the BWT (with kanzi's chunk indexes), UTF
  (aliases for UTF-8 code points) and TEXT. TEXT is kanzi's word dictionary: 1024
  static English words, which travel as a 5,487-byte data prefix in the block, and a
  dynamic dictionary rebuilt exactly as kanzi does: its hash, its rule of inserting
  only into empty slots, its expansions (which rebuild the hash map in entry order),
  and its sizes, taken from the block size and from the buffer lengths kanzi's
  transform chain uses. Written from a Python reference checked against kanzi's
  decoder, and verified with zpaq 7.15 on 194 streams, including blocks rebuilt to
  exercise every combination of skipped transforms that kanzi's compressor makes
  possible (TEXT and UTF never apply together: TEXT marks the data as text, and UTF
  then steps aside).
- **ZPAQKANZI3** (`-ma:kanzi`, levels 3 and 4, since 65.4m-pre50): kanzi's levels 3
  (TEXT + UTF + PACK + MM + LZX, Huffman) and 4 (TEXT + UTF + EXE + PACK + MM + ROLZ,
  no entropy coder), a third program so that ZPAQKANZI and ZPAQKANZI5 stay untouched.
  Its generator reuses their frozen macros (Huffman and LZX from the first; alphabet,
  TEXT and UTF from the second) and adds the rest: PACK (kanzi's alias codec), MM
  (the FSD codec: delta or xor, plain or bucketed in 32 KB lanes), EXE (x86 CALL/JMP
  and Jcc, ARM64 B/BL, with their escapes) and ROLZ (ROLZCodec1: match length 3, 4 or
  7; a 16-bit key or a hash of 8 bytes, done in 16-bit limbs; literals with order-0
  or order-1 ANS, tokens, lengths and match indexes with order-0 ANS; 16 MB chunks).
  Same block as levels 5-6, with the dictionary prefix. Written from a Python
  reference checked against kanzi's library (198 streams) and verified with zpaq 7.15
  on 210 streams, including blocks rebuilt for FSD's xor modes, which kanzi's encoder
  never writes but its decoder accepts.
- **ZPAQKANZI5B** (`-ma:kanzi`, levels 5 and 6, since 65.4m-pre51): ZPAQKANZI5 with
  the BWT inverse of ZPAQKANZI7, and nothing else changed. ZPAQKANZI5 packs (position
  << 8 | byte) into one 32-bit word, so it fails on blocks with more than 2^24
  positions: a block of more than 16 MB (`-m5` makes 64 MB blocks) could not be
  extracted by another zpaq; zpaq-std always decoded it natively. ZPAQKANZI5 stays
  frozen for the archives that carry it.
- **ZPAQKANZI7** (`-ma:kanzi`, level 7, since 65.4m-pre51): kanzi's level 7 (LZP +
  TEXT + UTF + BWT + LZP, CM). CM is kanzi's binary context-mixing coder: two tables
  of 16-bit counters (order 0 and order 1 with a run flag) mixed and refined by an
  adaptive probability map, behind the same 56-bit binary arithmetic decoder as FPAQ
  but with a 12-bit probability. LZP is kanzi's LZP codec (a hash of the last 4
  bytes, matches from 64 bytes). Its BWT inverse keeps one 32-bit position per word
  and rebuilds the bytes from the first column, so it has no 16 MB limit. Written from
  a Python reference checked against kanzi's library (99 streams) and verified with
  zpaq 7.15 on 114 streams.
- **ZPAQKANZI8** (`-ma:kanzi`, levels 8 and 9, since 65.4m-pre52): kanzi's levels 8
  (EXE + RLT + TEXT + UTF + DNA, TPAQ) and 9 (the same with TPAQX), one program for
  both. TPAQ is kanzi's PAQ8-style coder (after Tangelo 2.4): bit histories in hashed
  context slots (orders 0 to 3, a sparse context and a word/record context, plus one
  more for TPAQX), a match model, a neural mixer of 8 inputs selected by the last
  byte, and one or two adaptive probability maps, behind the 56-bit binary arithmetic
  decoder of CM. Signed arithmetic runs on ZPAQL's unsigned registers: two's
  complement for sums and products, arithmetic shifts as ~((~x) >> k). TPAQ sizes its
  tables from the kanzi block size and the block's input length, TPAQX makes them 4
  times larger, and TEXT gets one more hash bit with TPAQX (as kanzi does), so ph and
  pm grow with the block. Written from a Python reference checked against kanzi's
  library (198 streams) and verified with zpaq 7.15 on 222 streams and on 63 MB
  blocks.
- **ZPAQKANZI1B, 3B, 5C, 7B and 8B** (`-ma:kanzi`, all levels, since 65.4m-pre54): the
  five programs above with the loops guarded that took their count from the block.
  With damaged data such a count could start at 0, and the loop ran about 2^32 times
  before the checksum caught the result: zpaq 7.15 took minutes instead of reporting
  the damage (296 of 1,350 fuzzed archives, most at levels 3 to 5). The guarded loops
  are TEXT's dictionary copy and the hashing of its static dictionary, UTF, DNA and
  Huffman, where a code length above 12 is now an error, as in kanzi. Intact data
  never made those counts 0, so the new programs decode exactly what the old ones do;
  the old ones stay frozen and recognised. Generated by the same generators with
  `KZROBUST=1`. Verified with zpaq 7.15 on 2,700 fuzzed archives (no hang, crash or
  silent corruption) and on the streams that checked the old programs. zpaq-std
  decodes kanzi natively and was never affected.
- **ZPAQUFLZMA2** (`-ma:uflzma2`; experimental up to pre57): ultra-fast-lzma2 writes standard
  LZMA2 too, and its level 11 picks lc/lp/pb per block (3/0/2, 4/0/1 or 1/2/2),
  which fast-lzma2 never does. ZPAQFLZMA2's chunk walker already reads the
  properties of every chunk (and H has room for lc+lp = 4), so ZPAQUFLZMA2 is that
  program with one instruction more (it sets a register nothing reads). The
  instruction is there so that uflzma2 has a decoder of its own, and it has to
  change the size: since pre44 a `-ma` block whose program has the size of a known
  decoder and differs in at most 32 bytes is rejected as damaged. Verified with zpaq
  7.15 on 1,007 ultra-fast-lzma2 1.5.1 streams: 41 inputs × levels 1, 3, 5, 7, 9,
  10 and 11, plus every lc/lp with lc+lp ≤ 4 × pb 0, 2, 4.
- **ZPAQLZIP** (`-ma:lz`): an lzip member is plain LZMA1 (lc=3 lp=0 pb=2) between
  a 6-byte header and a 20-byte trailer. zpaq-std keeps only the LZMA inside,
  with the header ZPAQLZMA reads, so **the very same program** extracts it; its
  blocks are tagged like `-ma:lzma` blocks (with `:lzip` at the end), which is
  what lets pre27 — the first version that knows ZPAQLZMA — read them too.
- **ZPAQSNAPPY** (`-ma:snappy`): snappy's raw block, decoded one byte at a time
  with a 64 KB circular window (snappy never emits an offset of 64 KB or more).
  Checked also on the cases snappy does not produce but the format allows
  (4-byte offsets, 3- and 4-byte literal lengths).

- **ZPAQLZAV** (`-ma:lzav`, pre29–pre31; since 65.3y-pre32 `-ma:lzav` writes
  `-m7` instead, and these blocks still extract): LZAV's format 3, decoded one byte at a time. The
  subtle part is its offset carry: literal blocks hold 2 bits of the *next*
  reference's offset, 2- and 3-byte offsets hold more in their high bits, and a
  reference right after a literal block may carry no offset bytes at all — its
  offset is the carry alone. That lets offsets reach far beyond LZAV's nominal 2 MB
  window, but never before the start of the block, so the window covers the whole
  block. The block also holds the original size: LZAV pads small streams with
  zeros, and the size is what stops the decoder.

- **ZPAQDEFLATE** (`-ma:deflate`): the first portable codec with Huffman coding
  written for zpaq-std. Canonical Huffman decoded one bit at a time from
  per-length counts, the method of Mark Adler's puff.c, rewritten in ZPAQL;
  stored, fixed and dynamic blocks. ZPAQL has no subroutines, so the program is
  generated (compressors/zpaqdeflate/gen.py): bit reading, symbol decoding and
  table building are macros expanded in place. Verified with zpaq 7.15 on 143
  libdeflate streams (11 inputs × levels 0–12, all three block types).
- **ZPAQHS** (`-ma:hs`): heatshrink's bit stream, one byte at a time. The window
  is the circular M with pm = the window bits, which starts zeroed like
  heatshrink's own buffer.

- **ZPAQLIZARD** (`-ma:lizard`, levels 10–29): Lizard keeps five streams per
  block (lengths, 16- and 24-bit offsets, tokens, literals), so the block is kept
  in M and decoded at the end, in its two modes — fastLZ4 (10–19) and LIZv1
  (20–29, with repeated offsets). Verified with zpaq 7.15 on 110 Lizard streams.
- **ZPAQLIZARDH** (`-ma:lizard`, levels 30–49): the same two modes (30–39
  fastLZ4, 40–49 LIZv1), with the token, literal and offset streams coded by
  Huff0 — the Huffman coder of zstd 1.4 that Lizard embeds: code weights coded
  with FSE (or raw, 4 bits each), four bit streams read backwards, or one
  repeated byte. Each Huffman stream is decoded into M behind the compressed
  data, then the ZPAQLIZARD loop runs; the four streams go through one loop, so
  the Huff0 decoder is in the program once. Its own program, so levels 10–29
  keep writing exactly what they did. Verified with zpaq 7.15 on 1,402 Lizard
  streams (35 inputs × levels 10–49, plus hand-made RLE streams also checked
  against Lizard's own decoder); pre20 to pre33, zpaqfranz and zpaq 7.15 extract
  levels 30–49 identically.
- **ZPAQBZIP2** (`-ma:bzip2`): the whole bzip2 stream, as libbzip2 writes it.
  bzip2 blocks are not byte-aligned, so the stream is kept in M and decoded at
  the end: the byte map, the selectors (unary + MTF), the code lengths (deltas),
  canonical Huffman one bit at a time (the ZPAQDEFLATE method), MTF and
  RUNA/RUNB, the inverse BWT with a 32-bit `tt[]` in H (libbzip2's fast mode:
  byte below, pointer above), and the final run-length step; the output goes out
  directly. It needs 4 MB of H in the reader (a 900 KB block). The slowest of
  the portable decoders for other tools (~17 MB/s with the JIT, ~1 MB/s
  without); zpaq-std decodes natively. Verified with zpaq 7.15 on 198 streams
  (22 inputs × levels 1–9), on concatenated streams and on 12 MB at levels 1, 5
  and 9; pre20 to pre34, zpaqfranz and zpaq 7.15 extract it identically.
- **ZPAQBZ2** (`-ma:bz2`, experimental since v0.0.1-pre60): the stream that
  [bz2-ng](https://github.com/tfenne/bz2-ng) writes, which is libbzip2's format
  (byte for byte the same output). It is ZPAQBZIP2's program with one
  instruction more (`r60 = 'N'`, read by nothing), so that bzip2 and bz2 each have
  a decoder of their own: a block whose program had the size of a known one and
  differed in a few bytes would be rejected as damaged. zpaq 7.15, pre59 and
  pre60 extract levels 1, 5 and 9 identically.
- **ZPAQSYLZ** (`-ma:sylz` up to 2.10.0): [sylz](https://github.com/YadeWira/syc)
  format v2, a fast LZ in Free Pascal that ships only as a plugin. The block is a
  control stream (a token indexing a 256-entry table, a 16-bit offset, length
  extensions) and a literal stream; the decoder keeps the control stream in H and
  decodes as the literals arrive. Generated from sylz's `SYLZ_TOKENS` by
  `compressors/zpaqsylz/gen_zpaqsylz.py`. zpaq-std puts the original size before
  the block and the decoder never writes past it: a damaged block ends at once
  (a crafted 1 MB block that would write 255 MB stops after the original size). The
  tag is `sylz2`: the native shortcut is taken only with a plugin that writes format
  v2, so a later format gets ZPAQSYLZ3 next to this one. zpaq 7.15, zpaqfranz 65.4m
  and 65.11 extract levels 1, 6 and 12 identically, on Linux and from Windows 7.
- **ZPAQSYLZ4** and **ZPAQSYLZ5** (`-ma:sylz` and `-ma:sylzec` since 2.11.0,
  stable since 2.13.0): sylz formats v4 and v5, frozen at syc v0.8.0. They left experimental after
  82 million damaged blocks through the plugin's decoders against guard pages (64 and 32 bits), blocks
  of 16 MiB to 512 MiB at every level read by the plugin, by ZPAQL, by zpaq 7.15 and by zpaqfranz 65.21,
  1,347 real files, 9,000 damaged archives and Windows 7 x64 and x86. A block is three
  streams (one-byte tokens indexing a 256-entry table that each chunk can change,
  16-bit offsets taken only by the tokens that need one, literals), with matches at
  the previous offset; v5 has the literals in Huffman chunks of eight interleaved
  streams. The encoders may write a block of an older format where that is smaller,
  so ZPAQSYLZ4 reads v2 and v4 and ZPAQSYLZ5 reads all four. One source
  (`compressors/zpaqsylz45/sylz_src.py`, a Python subset) is both the generator's
  input and the model the tests run, so the two cannot drift. The whole segment is
  kept in M and decoded at its end; the output goes through a 64 KiB window at the
  top of M, and ZPAQSYLZ5 decodes one literal chunk at a time, so M follows the
  compressed size alone. Every loop is bounded by a count known before it starts,
  and the last byte of the output is written only when every check has passed: a
  rejected block always gives fewer bytes than its size. Checked on 140,658 cases
  (syc's 59 format cases, its vectors, real blocks at every level up to 212 MB,
  12,698 damaged segments, 49,780 damaged blocks against syc's reference decoder).
  Tags `sylz4` and `sylz5`; the blocks tagged `sylz2` and `sylzec3` keep ZPAQSYLZ
  and ZPAQSYLZ3.
- **ZPAQZXC** (`-ma:zxc`, since 1.2.0; stable since 2026-10-21): one
  [zxc](https://github.com/hellobertrand/zxc) frame (format 9, no dictionary) per
  block, kept in M and decoded at the end: RAW, GLO and GHI blocks, literals raw, RLE or
  Huffman, tokens raw or Huffman (level 7). zxc's Huffman uses the PivCo layout (bits
  grouped by tree level, with "flat" complete subtrees packed MSB-first); the decoder
  rebuilds the canonical tree and keeps one bit cursor per node. Generated by
  `compressors/zpaqzxc/gen_zpaqzxc.py`, the same algorithm as `zxc_ref.py`, both written
  from zxc's specification and checked against the library: 574 blocks (82 files ×
  levels 1–7) identical. The original size goes in front and the decoder never writes
  past it; the Huffman code lengths must satisfy Kraft before a tree is built. 600
  damaged frames end in at most 0.03 s. The tag is `zxc9`. Before it left
  experimental: blocks of 16, 67 and 163 MB at every level, extracted identically by
  zpaq 7.15, zpaqfranz, and zpaq-std natively and through the ZPAQL; 1,424 real files
  (13 kinds, 503 MB) at every level, the same; 33,600 damaged blocks, none hanging
  and none writing past the original size; the library under AddressSanitizer,
  236,800 blocks; and Windows 7 x64 and x86, a 64 MB block included.
- **ZPAQZSTD** (`-ma:zstd`): the zstd frame as `ZSTD_compress` writes it, kept in
  M and decoded at the end, with the whole output in M behind it (matches look
  back into it). Raw, RLE and compressed blocks; raw, RLE, Huffman and treeless
  literals with 1 or 4 streams; sequences with predefined, RLE, transmitted and
  repeated FSE tables; the three repeat offsets. The literals' Huff0 and the FSE
  table reader and builder are ZPAQLIZARDH's own (`compressors/zpaqlizard/huff0.py`,
  split into pieces so both programs share them; ZPAQLIZARDH still comes out byte
  for byte). The largest portable decoder (7,505 bytes, most of it the constant
  tables) and one of the fastest (47–70 MB/s with the JIT). Also handles several
  frames, skippable frames and the checksum. Verified with zpaq 7.15 on 506
  frames (23 inputs × levels 1–22); pre20 to pre35 extract it identically.
- **ZPAQLZFSE** (`-ma:lzfse`): lzfse's own FSE is not zstd's — every symbol gets
  a contiguous run of states, and the L/M/D "value" decoders read the state bits
  and the extra bits in one pull — so it is a decoder of its own: the bit-packed
  block header, the frequency tables with lzfse's fixed prefix code, literals
  from four interleaved states, L/M/D with D = 0 repeating the last distance, and
  LZVN, which lzfse writes for inputs under 4 KB (every opcode class). Verified
  with zpaq 7.15 on 37 streams (including cuts around the 4 KB threshold, random
  data and 12 MB); pre20 to pre35 extract it identically.
- **ZPAQBROTLI** (`-ma:brotli`, since 65.3y-pre37): written for zpaq-std from the
  specification, RFC 7932 — it does not derive from zpaqlpy's GPL-3 decoder. brotli
  reads prefix codes in many places, and ZPAQL has no subroutines, so the program is
  a **state machine**: one loop, where "calling" the prefix-code reader means saving
  the state to return to; symbols, literals, copies and dictionary words stay inline.
  Every meta-block type, simple and complex prefix codes, block switching, context
  maps with RLE and inverse move-to-front, the four literal context modes,
  NPOSTFIX/NDIRECT, the distance ring buffer, and static-dictionary words with all
  121 transforms. The block carries a **fixed 126 KB data prefix** before the stream
  (the 122 KB static dictionary, the context table, the transforms and constant
  tables), which zpaq-std builds from libbrotli itself; when that prefix would eat
  the gain (blocks under ~130 KB) the block stays native instead, still portable.
  9,535 bytes of bytecode and 40–44 MB/s with the JIT — against zpaqlpy's 63 KB and
  1.6 MB/s. Verified with zpaq 7.15 on 182 streams (22 inputs × qualities 0–11, 38
  more texts, windows 10–24) and on hand-made streams for the transforms the
  encoder never writes, also checked with libbrotli's decoder; pre20 to pre35,
  zpaqfranz and zpaq 7.15 extract it identically.

Archives written by older versions with these codecs (non-portable, the
`zpaqstd-ma:` tag) still extract: zpaq-std keeps both readers.

- **ZPAQBZIP3** (`-ma:bzip3`, since 65.3y-pre38): bzip3 is BWT plus a small
  context-mixing coder — an order-0 table by bit context, an order-1 table by the
  previous byte and an APM with interpolation, over a 32-bit arithmetic coder. Its
  32×32→64 multiply is split so no partial product passes 32 bits (ZPAQL has only
  32-bit registers), and the APM's shift of a negative number is floored the way C
  does it. Then the inverse BWT (libsais' convention: the sentinel sits in the row
  of the primary index), bzip3's LZP and its run-length step, block by block. The
  slowest portable decoder for other tools (~5 MB/s with the JIT, ~0.2 without:
  every bit goes through the model); zpaq-std decodes natively. Verified with zpaq
  7.15 on 77 streams (26 inputs × levels 1, 5 and 9; 12 MB at level 1 is 120
  blocks); pre20 to pre37, zpaqfranz and zpaq 7.15 extract it identically.

- **ZPAQLZHAM10** (`-ma:lzh`, since 1.6.0): the decoder of LZHAM 1.0 (`LZHAM_DLL_VERSION`
  0x1010), the format of [lzham-ex](https://github.com/YadeWira/lzham-ex), which
  `-ma:lzh` uses since 1.6.0. Generated by `compressors/zpaqlzham10/gen.py`, adapted
  from ZPAQLZHAM's generator: 1.0 has no configuration bits at the start, one literal
  and one delta-literal table instead of 64 of each, the `is_match` flag indexed by
  the LZ state alone, no polar codes (always Moffat-Katajainen), a table cycle that
  doubles up to (max(24, n) + 6) × 64 symbols, and an Adler-32 after the last block
  (not checked: zpaq checks the SHA-1). With 8 tables instead of 134 it is smaller
  and faster than ZPAQLZHAM. Its Python reference (`ref.py`) matches lzham-ex's C
  decoder and lzham-ex's own `tools/lzham_ref.py`; verified with zpaqd 7.15 on 400
  lzham-ex streams (100 corpus files up to 12 MB, random data, zeros, runs, empty
  and one-byte inputs × levels 1-4). zpaq 7.15, zpaqfranz, zpaq-std 1.5.1 and 1.6.0
  extract it identically. Compared with the alpha format on that corpus, 1.0 is
  0.07% smaller at level 1 and 0.59% bigger at level 4 (the alpha chose the literal
  table from 64 contexts of the previous bytes).

- **ZPAQLZHAM** (`-ma:lzh` from 65.4m-pre40 to 1.5.1): **LZHAM's pre-1.0 alpha
  format** (0x1008, with polar codes), which zpaq-std's LZHAM sources turned out to
  be, not LZHAM 1.0: the two are incompatible in both directions. Since 1.6.0 it is
  no longer written and zpaq-std has no native decoder for it, so its blocks are
  decoded by this program, like any other zpaq does. LZHAM's LZ layer (12 states, four
  rep distances, delta literals after a match), its binary arithmetic coder, and
  134 quasi-adaptive Huffman tables that rebuild themselves every few hundred
  symbols. The decoder rebuilds them exactly as the encoder did: the same stable
  radix sort by frequency, polar codes (levels 1-3) or Moffat-Katajainen Huffman
  lengths (level 4), the same LHArc-style length limit and rescaling. A Python
  reference decoder (`ref.py`, next to `gen.py`) was checked against LZHAM first,
  and the ZPAQL against both. The biggest program (the table rebuild is written
  out at each of its call sites), and fast on text (~50 MB/s with the JIT), slower
  on binaries (~5). Verified with zpaq 7.15 on 240 streams (61 inputs × levels
  1-4); pre20 to pre39, zpaqfranz and zpaq 7.15 extract it identically.

- **ZPAQBSC** (`-ma:bsc`, since 65.4m-pre41): zpaq-std calls libbsc without LZP,
  so a block is the sort transform (ST3, ST4 or ST5 by level) and the static QLFC
  coder: a 32-bit range coder over 16-bit words, every bit predicted by a fixed mix
  of three adaptive counters (by state, by symbol, static) whose signed `>> 12`
  updates are reproduced with floor shifts, sub-block by sub-block; then libbsc's
  inverse sort transform, generalised so it has no 2^23 limit. Every block carries
  QLFC's two state tables as a fixed 40 KB data prefix, like brotli's dictionary.
  Memory for other tools is about 12 bytes per byte of the block. Verified with zpaq
  7.15 on 177 streams (59 inputs up to 17.5 MB, ST3/ST4/ST5); pre20 to pre40,
  zpaqfranz and zpaq 7.15 extract it identically.

- **ZPAQBSCB** (`-ma:bsc:10`, since 2.13.1): the same block with libbsc's
  Burrows-Wheeler transform in place of the sort transform. It is ZPAQBSC with the
  inverse sort transform replaced by the inverse BWT (count the bytes, one link per
  byte, then one walk from the row of the last byte): the same data prefix, the same
  QLFC decoder, the same memory. The secondary indexes libbsc appends to blocks of
  64 KiB or more are not read. Verified against a Python reference and libbsc, with
  blocks up to 181 MB; zpaq 7.15, zpaqfranz 65.21 and zpaq-std 1.6.0 to 2.13.0
  extract it identically.

- **ZPAQPPMD** (`-ma:ppmd`, since 65.4m-pre42): PPMd var.H as the 7-Zip SDK has it
  (Ppmd7 with 7z's range coder). Its model lives in a heap and depends on the
  allocator -- it compares heap offsets, glues free blocks and restarts when the
  memory runs out -- so the decoder reproduces the SDK's heap byte for byte (64 MB, or what the block says since 2.13.1's `-ma:ppmd:N:M`: the program always read the size from the block):
  12-byte units, free lists, GlueFreeBlocks, RestartModel. ZPAQL has no
  subroutines, so each symbol is done in phases (decode, Rescale, then NextContext
  or UpdateModel, with RestartModel as a flag for the next symbol) and every heavy
  function appears once. A portable block starts with a 9-byte header (order, model
  memory, original size: the 7z stream has none of them). Verified with zpaq 7.15 on
  213 streams (orders 2-32, 64 MB and small memories that force restarts and
  glueing); pre20 to pre41, zpaqfranz and zpaq 7.15 extract it identically.

With ZPAQPPMD every `-ma` codec is portable.

## The `-sa` codecs: PJA's decoders

Since 2.9.0 there is a second family, stable since 2.24.0: [PPA](https://github.com/YadeWira/PPA)'s
`ppa1` (PNG, APNG, MNG), since 2.24.0 `ppa2` (JNG, and MNG holding a JNG: ppa1's
model with PJA's JPEG decoder, 51,009 bytes of PCOMP) and since 2.25.0 `ppa3` (ppa1's
files, each image with PPA's static or fast model), each with its own ZPAQL decoder,
written by PPA's project as PJA's are. Their decoders take time by the pixels of the
images, so zpaq-std keeps a group of their files to 7 MiB of image (the codec gives the
cap: see "Adding a compressor").

Since 2.25.0 a third, experimental: [POA](https://github.com/YadeWira/POA)'s `poa1`, Ogg with
Vorbis audio, 33,114 bytes of ZPAQL (about 66 KB/s in zpaq 7.15, so a group is kept to 4 MiB).

Since 2.26.0 a fourth, experimental: [PMPA](https://github.com/YadeWira/PMPA)'s `pmpa1`, MP1, MP2
and MP3, with its own ZPAQL decoder.

Stable since 2.6.0: PJA 0.9.0 froze its codecs (names, streams and ZPAQL decoders),
and 0.9.6 added `pja2k`, JPEG 2000, frozen too.

`-sa` (since 1.7.0) is portable too, but its decoders are not zpaq-std's: they come
from [PJA](https://github.com/YadeWira/PJA), the codec's own project, which wrote
them in ZPAQL and froze them: `pja` and `pjals` with its version 0.0.1, `pjax` with
0.0.3 (in zpaq-std since 1.8.0, with PJA 0.0.4), `pjall` with 0.0.5 and `pjalsx` with
0.0.6 (both in zpaq-std since 1.9.0, with PJA 0.0.8), and `pja7` and `pjax7`, PJA's
stream v7, with 0.6.0 (in zpaq-std since 2.1.0, where they take the place of `pja`
and `pjax`; those two stay in the plugin, to read the archives made with them).
PJA 0.7.0 (in zpaq-std since 2.4.0) recompiled the decoders of `pjall`, `pjals` and
`pjalsx`, which had been built without zpaqlc's optimizer, with opt=2: the o codecs
`pjallo`, `pjalso` and `pjalsxo` (and their z) read the same streams, take half the
bytes and run 2.2 to 2.3 times as fast in zpaq 7.15; they take the place of the old
three, which stay in the plugin, to read. PJA 0.8.0 (in zpaq-std since 2.5.0) compiled
every decoder `-sa` uses at zpaqlc's next level, opt=3: the 8 codecs `pjax78`, `pja78`,
`pjall8`, `pjals8` and `pjalsx8` (and their z, `pjax7z8`, `pja7z8`, `pjallz8`...) are
3 to 8% smaller and a little faster, and take the place of `pjax7`, `pja7` and the o
codecs, which stay in the plugin too. PJA 0.9.6 (in zpaq-std since 2.6.0) adds
`pja2k`, JPEG 2000 (JP2, JPX, JPM, Motion JPEG 2000 and raw codestreams), with no z
variant; its decoder is the only one that takes two arguments, H and M, from the
codec's query (`comp 0 0 $3 $4 0`).
zpaq-std writes them into the
blocks as it gets them from the plugin (`data(ZS_DATA_ZPAQL_ARGS)`).

| codec | what | ZPAQL (bytecode) | memory |
|---|---|---|---|
| `pja78` | JPEG: Huffman and arithmetic, sequential and progressive (stream v7) | 32,954 B | H sized per block by the codec (`$3`) |
| `pjax78` | JPEG that needs PJA's format v6: MPO, Ultra HDR, 12-bit, DNL, DRI without RST (stream v7) | 33,197 B | the same |
| `pja7`, `pjax7` (2.1.0 to 2.4.0) | the same, compiled with opt=2 | 35,104 B, 35,211 B | the same |
| `pja` (up to 2.0.3) | JPEG: Huffman and arithmetic, sequential and progressive | 62,294 B | the same |
| `pjals8` | JPEG-LS: lossless and near-lossless, any interleave | 22,430 B | the same |
| `pjalso` (2.4.0) | the same, compiled with opt=2 | 24,076 B | the same |
| `pjals` (up to 2.3.0) | the same, its decoder without the optimizer | 55,989 B | the same |
| `pjax` (up to 2.0.3) | JPEG that needs PJA's format v6: MPO, Ultra HDR, 12-bit, DNL, DRI without RST | 57,709 B | the same |
| `pjall8` | lossless JPEG (SOF3, Huffman): 2 to 16 bits, predictors 1–7 | 13,901 B | the same |
| `pjallo` (2.4.0) | the same, compiled with opt=2 | 15,058 B | the same |
| `pjall` (up to 2.3.0) | the same, its decoder without the optimizer | 30,508 B | the same |
| `pjalsx8` | JPEG-LS with subsampled components | 24,611 B | the same |
| `pjalsxo` (2.4.0) | the same, compiled with opt=2 | 25,623 B | the same |
| `pjalsx` (up to 2.3.0) | the same, its decoder without the optimizer | 60,776 B | the same |
| `pja2k` | JPEG 2000: codestreams in PJA's modes 0 and 1 (HTJ2K stays as bytes) | 51,521 B | H and M sized per block by the codec (`$3`, `$4`) |

- **Speed in other zpaqs:** PJA models every coefficient, so its decoders are slow:
  22 MB of photos take about a minute in zpaq 7.15 or in zpaq-std without the
  plugin, against 6 s with it. `pja2k` is slower still: 18 MB of JPEG 2000 take
  about 5 minutes without the plugin, against 10 s with it.
- **Several files per block:** the decoders start afresh at the end of each segment
  (`ZS_QUERY_SEGMENTS`), so zpaq-std puts the photos into one block, one
  segment each (since 2.3.0 the other files wait until it is full), and the 60 KB
  decoder is written once per block instead of once per photo. Those blocks are tagged `zpaqstd-sm<e|t>:`; zpaq-std 1.4.0 to 1.6.0 do
  not know the tag and run the block's ZPAQL, which reads them correctly.
- **Checked:** 79 JPEG and JPEG-LS files of the corpus, with one file per block and
  several, extract identically with zpaq 7.15, zpaq-std with and without the
  plugin, and zpaq-std 1.6.0 with the plugin; PJA's own test covers JPEG of every
  kind, MPO and JPEG-LS of every interleave on Windows 10 x64 and x86.


## Upgrading

The tag is not understood by **older zpaq-std versions either**. For the
non-portable codecs the compatibility is one-way, and it is the useful direction:

| | |
|---|---|
| new version reading old archives | **yes** — verified over pre9…pre20 × 7 codecs, plus native |
| old version reading new `-ma` blocks | no — **except the portable codecs** (all of them), which every version from pre20 on extracts by running their ZPAQL decoder |
| old version reading new **native** archives | **yes** — those bytes are unchanged |

In a mixed or appended archive an old version still recovers everything it could
recover before, file by file; it fails only on the new `-ma` blocks. Still, the
rule when upgrading is simple: **upgrade the machine that RESTORES before the one
that compresses.**

**Extracting with pre38 or older? Upgrade to 65.4m-pre39.** Up to pre38 the
reader stopped reading an `-ma` block once it had the bytes of the fragments it
needed. On a nearly incompressible block with thousands of small files the
compressed stream is longer than that, so it was cut short and extraction failed
with `31319 <codec> decompression failed` (flzma2, zstd, bzip2, lz5, lizard,
lzh...). **The archives are fine**: pre39 extracts them, and so do zpaq 7.15 and
zpaqfranz for the portable codecs, because they run the ZPAQL decoder. Nothing
needs to be recompressed.

**Use `-m0`…`-m7` or a portable `-ma` codec if the archive has to be readable anywhere else.** Raised as
issue #1 by kaitz, and the report is correct on the substance (the header,
however, is unchanged — it is byte-for-byte a standard zpaq header).

