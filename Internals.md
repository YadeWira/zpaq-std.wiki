# Internals

The underlying archive — dedup engine, journaling, block format — is inherited
unchanged from `zpaqfranz` / zpaq 7.15 and is not re-documented here. This page
covers what zpaq-std adds on top of it.

## How an `-ma` block is stored

zpaq is self-describing: a block normally carries its own decompressor as ZPAQL
bytecode, which is why any zpaq can read any zpaq archive. `-ma` does not work
that way for most codecs: they run as native C in zpaq-std, and the block carries
no ZPAQL decoder for them (LZ5, lz6 and LZMA are the exceptions, below). So such a block is
written like this:

- the block method is **`store`** (`m="04,0"`): the payload is kept as-is;
- the payload is the **externally compressed** bytes;
- the codec is named in the block's comment:
  `zpaqstd-ma:<algo>:<level>:<original size>`.

On extraction zpaq-std reads the comment, runs the matching decoder, and checks
the result against the original size. Because the comment is per block, **one
archive can mix codecs** freely.

### The portability tag

A foreign zpaq obeys the block: "this is stored, copy it as is". It gets the
compressed bytes, and the fragment hash then fails — which is exactly what a
corrupt archive looks like.

To make that failure honest, **since `v65.2k-pre21`** every `-ma` block is tagged
in the one place the format reserves for it. The first byte of the
post-processing stream is `0` = PASS or `1` = PROG, and every implementation
derived from Mahoney's reference code rejects anything else **by name**. zpaq-std
writes `2` on `-ma` blocks, so other tools report

```
skipping [2..2] at 1319: unknown post processing type
```

and move on: they still list the archive and still extract the native files.

Rules the tag follows:

- **Per block, decided by the block's own comment** — not by the global `-ma`
  flag. Marking by the global also caught the index blocks and corrupted the
  listing other tools produce; that was the first attempt, and it was wrong.
- **Only on blocks that really carry external payload.** When `-ma` does not
  beat the original, the block stays native and untagged.
- **Readers accept `2` in addition to `0`**, treating it as PASS. That is what
  keeps every archive written before the tag readable.

An older zpaq-std does not know the tag either, which is why the compatibility is
one-way — see [Usage → Portability](Usage#portability).

### ZPAQLZ5: the `-ma:lz5` blocks that ARE readable everywhere

For some codecs the answer to "could `-ma` be portable?" is yes, and LZ5 is the
first one done. Every `-ma:lz5`, `-ma:lz5hc` and `-ma:lz5f` block carries an LZ5
block decoder written in ZPAQL as its post-processor — the way zpaq's own `-m1`
carries its LZ77 decoder. Any zpaq runs it without knowing what LZ5 is.

- **Size:** about 430 bytes of bytecode per block. The window is not in the
  bytecode but in the block header (4 MB for LZ5), so one program serves every
  LZ5-format block — including lz6's HC blocks, whose format is the same with a
  16 MB window (checked against lz6's 13 test vectors, offsets up to 16,777,039).
- **Speed in other tools:** 62–103 MB/s with the ZPAQL JIT, 11 MB/s without.
- **zpaq-std itself does not run it.** When the post-processor finishes loading a
  program, it compares it byte for byte with the canonical ZPAQLZ5 bytecode; if it
  matches, it switches to pass-through and the `-ma` layer decodes LZ5 natively.
  The paranoid `p` command's decoder has no such shortcut on purpose.
- **Frozen.** Every archive carries its own copy and zpaq-std recognises it byte
  for byte, so the program can never change; a different one would be added
  alongside.
- **The segment SHA-1 is the original's**, not the LZ5 bytes', because a foreign
  zpaq compares it against the decoder's output.
- **`-ma:lz6` uses the same program.** lz6's block format is LZ5 v1.5's, frozen
  by lz6 as its portable profile; zpaq-std caps its window at 4 MB. Its blocks
  are tagged `zpaqstd-ma2:lz5-lz6:` so that pre24, which skips the program and
  looks for `zpaqstd-ma2:lz5` to decode natively, reads them too. lz6 itself is
  experimental and its encoder may change a lot; the block format may not.
- **Tagged `zpaqstd-ma2:`** instead of `zpaqstd-ma:`. With the old tag, pre21–pre23
  ran the ZPAQL and then decoded LZ5 a second time (measured: `31319`). No released
  version knows the new tag, so every version from pre20 on simply runs the
  decoder and extracts correctly.

### ZPAQLZMA: `-ma:lzma`

The second portable codec, and the first with entropy coding. Each block is LZMA1
from the LZMA SDK and carries **kaitz's LZMA decoder in ZPAQL**, taken unchanged
from [zpaqf](https://github.com/kaitz/zpaqf) (public domain), where it serves his
`-m3`.

- **Byte-identical to zpaqf's program.** Its body does not depend on block size
  or level; only the `comp` line does: `ph=15` (probabilities, for lc=3 lp=0) and
  `pm` = 2 × the dictionary, because the program keeps the whole output in M with
  the compressed data behind it.
- **The stream** is what that program reads: 5 bytes of LZMA properties, 4 bytes
  of original size, then raw LZMA without an end marker.
- **Size and speed:** about 2 KB of bytecode (1,998 bytes); 13–36 MB/s in other tools with
  the JIT, 0.8–2.3 MB/s without; 32 MB per thread for a 16 MB block.
- **The shortcut needs the tag.** zpaqf's own `-m3` blocks carry the same program
  and no zpaq-std tag, so recognising the bytecode is not enough: zpaq-std takes
  the native path only when the block comment has `zpaqstd-ma2:`. Since pre27 this
  applies to ZPAQLZ5 as well.

### ZPAQFLZMA2, ZPAQLZIP, ZPAQSNAPPY (pre28)

- **ZPAQFLZMA2** (`-ma:flzma2`): an LZMA2 decoder in ZPAQL, written for zpaq-std on
  top of kaitz's LZMA1 decoder. His per-symbol loop is verbatim, except that
  posState and the lp bits count from the last dictionary reset (fast-lzma2 resets
  the dictionary mid-stream at low levels). Around it, a chunk walker: control
  byte, uncompressed chunks, state / property / dictionary resets, and a
  range-coder restart per chunk, jumping to the next chunk by its packed size.
  Block: original size (4 bytes) + FL2_compress's output. 2,155 bytes of bytecode.
- **ZPAQLZIP** (`-ma:lz`): lzip is LZMA1 (lc=3 lp=0 pb=2) inside a 6-byte header
  and a 20-byte trailer; zpaq-std stores the LZMA with ZPAQLZMA's header, so the
  same program extracts it. Tagged `zpaqstd-ma2:lzma:<level>:<size>:lzip`, because
  pre27 recognises ZPAQLZMA and needs that tag to decode natively.
- **ZPAQSNAPPY** (`-ma:snappy`): snappy's raw block decoded one byte at a time,
  with a 64 KB circular window (pm=16). 307 bytes of bytecode.

- **ZPAQLZAV** (`-ma:lzav`, pre29): LZAV format 3, one byte at a time. Its offset
  carry spans blocks: literal blocks add 2 low bits for the next offset, 2/3-byte
  offsets carry 3/5 bits into the next, and a reference right after a literal
  block with type 0 has no offset bytes (the offset is the carry). Offsets can
  therefore reach back to the start of the block, so pm covers the whole block.
  The block starts with the original size, because LZAV pads small streams with
  zeros. 644 bytes of bytecode.

- **ZPAQDEFLATE** (`-ma:deflate`, pre30): raw DEFLATE, canonical Huffman decoded
  bit by bit from per-length counts (puff's method), stored/fixed/dynamic blocks.
  Generated by `compressors/zpaqdeflate/gen.py`, because ZPAQL has no subroutines:
  bit reading, decoding and table building are expanded macros. 2,898 bytes.
- **ZPAQHS** (`-ma:hs`, pre30): heatshrink, bit buffer MSB first, window = M with
  pm = window bits. 265 bytes.

- **ZPAQLIZARD** (`-ma:lizard` 10–29, pre31): five streams per Lizard block, so
  the block is kept and decoded at the end; fastLZ4 and LIZv1 modes. Generated by
  `compressors/zpaqlizard/gen.py`. 1,210 bytes. Levels 30–49 (Huffman) stay
  non-portable.

Sizes are measured by compiling the program (`pz.hend - pz.hbegin`), not from
zpaqd's listing, which does not give them.

Why so few portable codecs: someone has to write the decoder in ZPAQL, small and
fast enough, under a licence zpaq-std can ship. A brotli decoder in ZPAQL exists
([zpaqlpy](https://github.com/pothos/zpaqlpy)) and works, but measured at about
63 KB of bytecode and 1.6 MB/s, and it is GPL-3, which zpaq-std (MIT) cannot ship.
The roadmap, codec by codec, is issue #2.

## Attribute-only updates and the stored hash

When `a` finds a file whose **only** change is an attribute (same size, same
date), it does not re-read it: the new entry reuses the previous fragments. The
per-file hash is then **carried over** from the previous version.

If there is no usable previous hash — the old one is all zeros (written by a
version that had upstream bug #282), or it was computed with a different hash
algorithm — the file is **re-read** instead (since `v65.2k-pre22`). Content is
unchanged, so dedup finds the same fragments: it costs one read, not space.
Without that, the zero was carried into every new version and `v` reported the
file as FAILED forever.

The "re-read?" test uses **the same attribute expression** as the "write an
entry?" test, on purpose: the bug existed because those two decisions looked at
different things.

## Archives written by removed features

`-ytool` (removed in `v64.8j-pre19`) and `-pc` (removed in `v64.8j-pre14`) did not
store the original file: they stored a **container**, and needed code to turn it
back. That code is gone. What remains is a 4-byte magic check on extraction, so
a container is never left on disk behind a silent "all OK":

| container | magic | warning | recover with |
|---|---|---|---|
| `-ytool` | `zYTL` | `00568!` | `v64.8j-pre18` or earlier, plus the ytool binary |
| `-pc` | `zPCF` | `00566!` | `v64.8j-pre13` or earlier |

See [[Removed features|ytool-Precompressor]].
