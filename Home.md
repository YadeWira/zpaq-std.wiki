# zpaq-std wiki

**zpaq-std** — a deduplicated, versioned, append-only archiver maintained as a
**single-file C++ program** with **18 bundled, swappable compression algorithms**
and **zero system dependencies**.

A personal fork by [YadeWira](https://github.com/YadeWira), based on Franco
Corbelli's `zpaqfranz`, derived in turn from Matt Mahoney's public-domain
zpaq 7.15. Current version: **64.8j**.

Think of it as a single-file "Time Machine": every run only adds the deltas, so
5 daily backups of the same data cost roughly the space of 1, not 5×. The
archive is append-only, so `rsync --append` over a slow link only transfers what
was actually added.

## Pages

- **[[Usage]]** — commands (`a` / `x` / `l`), core flags, the `-ma:` external
  compressor table, worked examples.
- **[[ytool Precompressor|ytool-Precompressor]]** — the `-ytool` external
  precompressor (replaces the old `-pc`): what it is, how to use it, custom
  params, the runtime dependency, and why it is safe by construction.
- **[[Building]]** — building for Linux and Windows (x64/x86) via the mingw
  cross toolchain; Makefile targets and gotchas.
- **[[Internals]]** — on-disk container formats (`zYTL`, PCF), the precompress
  pipeline, and key design decisions.

## What it does

- **Deduplicated** — identical blocks across files and versions are stored once
- **Versioned** — each run is a new snapshot inside the same `.zpaq` file
- **Compressed** — zpaq's internal CM codec, then an optional second-pass
  external compressor chosen per-archive (`-ma:`)
- **Precompressed** — optional `-ytool` pass expands embedded compressed streams
  (deflate/JPEG/PNG/MP3/…) so they recompress far better
- **Append-only** — never modifies existing data; ideal for incremental sync
- **Self-verifying** — per-block CRC-32 / XXHASH64 / SHA-1, optional
  SHA-2/SHA-3/Whirlpool/BLAKE3
- **Single file** — no repositories, no databases, no temp files

## Quick start

```bash
# Create / update an archive (dedup + versioned)
zpaq-std a backup.zpaq /data

# Extract
zpaq-std x backup.zpaq -to /restore

# List contents
zpaq-std l backup.zpaq

# Best practical ratio: precompress + strong external pass
zpaq-std a backup.zpaq /data -ytool -ma:flzma2:9
```

> Releases: <https://github.com/YadeWira/zpaq-std/releases>
