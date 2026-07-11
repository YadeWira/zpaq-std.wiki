# Usage

zpaq-std is invoked as `zpaq-std <command> <archive> [files...] [flags...]`.

## Commands

| Command | Does |
|---|---|
| `a` | **Add** — create or update an archive; adds a new version with only the deltas |
| `x` | **Extract** — restore files (use `-to <dir>` for the destination) |
| `l` | **List** — show archive contents / versions |
| `t` | **Test** — verify integrity without extracting |
| `-repack F [X]` | Extract into a new archive `F`, optionally re-keyed with password `X` |

```bash
zpaq-std a backup.zpaq /data          # snapshot /data
zpaq-std a backup.zpaq /data          # run again -> only deltas added
zpaq-std x backup.zpaq -to /restore   # restore everything
zpaq-std l backup.zpaq                # list versions + files
zpaq-std t backup.zpaq                # integrity test
```

## Core flags

| Flag | Meaning |
|---|---|
| `-tN` / `-threads N` | Use N threads (default `0` = all cores) |
| `-mNB` / `-method NB` | Block size = 2^B MiB (0..11; defaults 04, 14, 26..56) |
| `-fragment N` | Average fragment size = 2^N KiB (default 6) |
| `-ma:algo:N` | Second-pass external compressor (see table below) |
| `-ytool[:params]` | Precompress embedded streams first — see **[[ytool Precompressor|ytool-Precompressor]]** |
| `-force` | Overwrite / force the operation |
| `-nodedup` | Turn off the deduplicator |
| `-append` | Append-only anti-ransomware mode (slower) |
| `-noeta` | Do not show ETA |
| `-nomore` | Disable the internal pager |
| `-space` | Do not check free space / writeability |
| `-key <pass>` / `FRANZKEY` env | Encrypt the archive (AES); env var avoids the password on the command line |

Run `zpaq-std` with no args for the built-in help; expert `-method` string
syntax (context-model chains) is documented under the "nerd switches" help
section.

## External compression: `-ma:algo:N`

Pick **which bundled algorithm** compresses each block after zpaq's own CM pass.
Nothing to install — all 18 codecs live under `compressors/`. If the external
pass would produce output larger than `orig - 16` bytes, the original block is
kept (no regression).

| Switch | Algorithm | Range | Default | Best for |
|---|---|---|---|---|
| `-ma:lz4:N` / `lz4hc` / `lz4f` | LZ4 | 1–12 | 9 | speed (fastest) |
| `-ma:zstd:N` | zstd | 1–22 | 3 | balanced, general purpose |
| `-ma:flzma2:N` | fast-lzma2 | 1–10 | 5 | LZMA2 fast, 2–8× faster than ref |
| `-ma:lz5:N` / `lz5hc` / `lz5f` | LZ5 | 1–15 | 9 | LZ4-compatible, denser |
| `-ma:lizard:N` | Lizard | 10–49 | 17 | LZ4-class, better ratio |
| `-ma:bzip2:N` | bzip2 | 1–9 | 9 | BWT+HF, classic |
| `-ma:bzip3:N` | bzip3 | 1–9 | 5 | BWT+ANS, modern bzip2 successor |
| `-ma:brotli:N` | brotli | 0–11 | 11 | text |
| `-ma:snappy:N` | Snappy | 1–2 | 1 | very fast, like lz4 |
| `-ma:deflate:N` | libdeflate | 0–12 | 6 | fast deflate, ~2× faster than zlib |
| `-ma:lz:N` | lzlib (LZMA) | 0–9 | 6 | LZMA stream, 64K..32M dict |
| `-ma:lzav:N` | LZAV | 0–1 | 0 | very fast, ~lz4 speed |
| `-ma:hs:N` | heatshrink | 0–2 | 0 | tiny/embedded (2KB/8KB/32KB window) |
| `-ma:lzfse:N` | Apple LZFSE | 0–1 | 0 | high ratio on text/structured data |
| `-ma:bsc:N` | libbsc | 1–9 | 3 | BWT/ST + LZP, very slow, high ratio |
| `-ma:lzh:N` | LZHAM | 1–4 | 1 | LZMA-class, very slow |
| `-ma:ppmd:N` | PPMd var.H | 2–32 (order) | 6 | natural-language text |

`-ma` with no algorithm uses the default (`flzma2:5`).

### Examples

```bash
# Nightly backup: fast + balanced
zpaq-std a nightly.zpaq /data -ma:zstd:3

# Best ratio for text/documents
zpaq-std a docs.zpaq ~/Documents -ma:brotli:11

# Precompress embedded streams, then strong LZMA2
zpaq-std a media.zpaq /photos -ytool -ma:flzma2:9

# Encrypted, no password on the command line
FRANZKEY='hunter2' zpaq-std a secret.zpaq /private -ma:flzma2:5
```

## Progress display

- Compress / extract show the usual `%` + ETA over the archive bytes.
- When `-ytool` (or the legacy `-pc`) is active, extraction runs a **reverse
  post-pass** after the main decode that restores the precompressed streams. It
  shows its own line: `Reversing precompressed streams: N ... done`. This pass is
  **not** part of the main `%` (it runs in parallel after the decode).

## 32-bit note

The Windows **x86** build is **extract-only** — it cannot create archives
("compression is not supported on the 32-bit build"). Use it to restore archives
produced by the x64/Linux builds. See [[Building]].
