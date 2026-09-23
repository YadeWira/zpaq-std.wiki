# Internals

The underlying archive — dedup engine, journaling, block format — is inherited
unchanged from `zpaqfranz` / zpaq 7.15 and is not re-documented here. This page
covers what zpaq-std adds on top of it.

## How an `-ma` block is stored

zpaq is self-describing: a block normally carries its own decompressor as ZPAQL
bytecode, which is why any zpaq can read any zpaq archive. `-ma` does not work
that way: its codecs run as native C in zpaq-std, and the block carries no ZPAQL
decoder for them. So an `-ma` block is written like this:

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

### Could `-ma` archives be made readable everywhere?

For some codecs, yes. An earlier version of this page said they "cannot be
expressed in ZPAQL"; that was wrong. [zpaqlpy](https://github.com/pothos/zpaqlpy)
compiles a complete **brotli** decoder to ZPAQL and writes valid zpaq blocks that
any zpaq can decode — more slowly than native brotli. An LZMA decoder in ZPAQL
has also been reported. Carrying such a decoder in the block would make those
`-ma` archives genuinely portable, not just honest about failing. Being evaluated
(bytecode size against the 64 KB post-processor limit, and decode speed) — see
[issue #1](https://github.com/YadeWira/zpaq-std/issues/1).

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
