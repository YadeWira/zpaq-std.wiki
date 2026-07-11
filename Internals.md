# Internals

This page covers the precompression pipeline and the on-disk container formats
that `-ytool` and the legacy `-pc` add on top of a normal zpaq archive. The
underlying archive (dedup engine, journaling, block format) is inherited
unchanged from `zpaqfranz`/zpaq 7.15 and is not re-documented here.

## Precompress pipeline

Precompression sits **between** the file bytes and zpaq's fragmenting/CM codec.

**Add path:**

1. Sniff each file's head for a magic that suggests embedded compressed streams
   (gzip/zlib/zip/pdf, JPEG `FF D8 FF`, PNG `89 50 4E 47`, RIFF/WAV, MP3 `ID3`
   or an `FF` sync). Gate: `yt_magic_candidate()` / `pc_transform_candidate()`.
2. Candidates ≥ 18 bytes go to `pc_transform_encode` → `ytool_file_encode`
   (or `pcf_file_encode` for legacy `-pc`), which runs the external precompressor
   and **verifies a byte-exact round-trip** before accepting.
3. On success the file is replaced by a **self-describing container** and stored;
   on any failure the **original bytes** are stored verbatim.

Precompression happens per file in parallel via zpaq's `PcfPrefetch` worker pool
(one external process per file, `-t1` each → deterministic + parallel).

**Extract path:**

1. zpaq decodes the archive normally (this is what the main `%` tracks).
2. A **reverse post-pass** walks the extracted files: `pc_reverse_file` inspects
   each, dispatches `zYTL` → `ytool_authentic_reverse` and the legacy PCF magic →
   `pcf_authentic_reverse2`, and restores the exact original bytes. Non-container
   files are filtered out inside `pc_reverse_file` (it is universal — every file
   is offered, only real containers are touched).
3. Progress line: `Reversing precompressed streams: N ... done` (counts files;
   runs in parallel after decode, so it is separate from the main `%`).

`pc_reverse_file` returns `bool` — `true` only on a real, verified reversal, so
the progress counter and the "done" summary reflect actual work.

## `zYTL` container (`-ytool`)

Produced by `ytool_file_encode`, magic **`z Y T L`**, version byte `1`:

```
"zYTL" | ver(1) | verstr(len8 + bytes) | origsize(varint) | origcrc32(4) | pmp
```

| Field | Purpose |
|---|---|
| `zYTL` | magic; `ytool_is_container()` is the cheap pre-check |
| `ver` | container format version (currently `1`) |
| `verstr` | the **ytool version string** (e.g. `0.9.7`) — ytool's `.pmp` has no version field of its own, so we add this guard |
| `origsize` | original byte length (varint) — checked on reverse |
| `origcrc32` | IEEE CRC-32 (poly `0xEDB88320`) of the original — checked on reverse |
| `pmp` | ytool's precompressed payload (the expanded stream) |

**Authenticity is by stored hash, not by re-encoding.** On extract, ytool decodes
`pmp` and the result must match both `origsize` and `origcrc32`. Re-encoding to
verify would be fragile because ytool's multi-thread `precomp` is
non-deterministic — so we hash instead. This also makes the format immune to
ytool `-t>1` behavior.

The `verstr` guard means a mismatched ytool version does not silently produce
garbage: extraction emits a warning (code `00568`) and leaves the file untouched
rather than trusting an incompatible decoder. `.pmp` streams are
**cross-architecture** compatible but **not cross-version** (ytool is pre-1.0).

## PCF container (legacy `-pc`)

The old preflate-based `-pc` path uses its own `zPCF`-style container and
`pcf_authentic_reverse2`, which returns `0` (ok), or `2` (recognized but
un-reversible → warning `00566`, file left as-is). `-ytool` supersedes `-pc`;
both currently coexist in the code and dispatch through the same universal
`pc_reverse_file`.

## Key design decisions

- **External subprocess, single bridge.** ytool is FPC + codec `.so/.dll` with no
  clean C library, so it is shelled out through **one** call point
  (`compressors/ytool/ytool_bridge.cpp`). A future ytool CLI change is a one-line
  edit. Binary resolution: explicit path > `ZPAQ_YTOOL` env > `ytool` on `PATH`.
- **`-t1` per process, parallel across files.** Determinism where it matters
  (stable, dedup-friendly output), throughput from the worker pool.
- **`-l0`, no `-dd`.** Store-only (skip ytool's own final lzma2 — zpaq's `-ma:`
  does that better) and no ytool-side dedup (leave dedup to zpaq's CDC).
- **Verify-then-store + hash-on-reverse.** Correctness never depends on the
  precompressor being deterministic or even present; worst case is lost ratio.
- **File-count progress over intra-file `-bar`.** ytool exposes a `-bar` flag
  emitting `PROGRESS <done> <total>` on stderr; zpaq-std currently reports the
  reverse pass at **file-count** granularity and keeps `-bar` wired-ready for
  finer single-huge-file progress later.

## Source map

| Thing | Location |
|---|---|
| Bridge API | `compressors/ytool/ytool_bridge.h` |
| Bridge impl | `compressors/ytool/ytool_bridge.cpp` |
| `-ytool` flag + `-ytool:` parse | `zpaq-std.cpp` (flag registry + option loop) |
| Add gate / dispatch | `yt_magic_candidate`, `pc_transform_encode` |
| Extract reverse pass | `pc_reverse_file` + reverse post-pass loop |

See **[[ytool Precompressor|ytool-Precompressor]]** for the user-facing view.
