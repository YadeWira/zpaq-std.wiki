# zpaq-std wiki

**zpaq-std** — a deduplicated, versioned, append-only archiver maintained as a
C++ program with **17 bundled compression libraries** (23 `-ma` switches, 20 of them
opening in any zpaq) and
**zero system dependencies**: every flag works with nothing installed on the host.

A personal fork by [YadeWira](https://github.com/YadeWira), based on Franco
Corbelli's [`zpaqfranz`](https://github.com/fcorbelli/zpaqfranz) — currently on
its **65.3** release (65.3y) — derived in turn from Matt Mahoney's public-domain zpaq
7.15. Latest builds: **[Releases](https://github.com/YadeWira/zpaq-std/releases)**.

Think of it as a single-file "Time Machine": every run only adds the deltas, so
5 daily backups of the same data cost roughly the space of 1, not 5×. The
archive is append-only, so `rsync --append` over a slow link only transfers what
was actually added.

## Pages

- **[[Usage]]** — commands (`a` / `x` / `l` / `t`), core flags, the `-ma:`
  external compressors, and **what `-ma` costs in portability**.
- **[[Portable codecs|Portable-codecs]]** — the ZPAQL decoders that let 20 of the
  23 `-ma` switches open in any zpaq: how each works, its size, speed and tests.
- **[[Building]]** — Linux and Windows (x64/x86) builds, Makefile targets, the
  optional `mount` switch, and the release procedure.
- **[[Internals]]** — how an `-ma` block is stored and tagged, and what happens
  to archives written by removed features.
- **[[Removed features|ytool-Precompressor]]** — `-ytool` and `-pc`: gone, and
  how to recover archives that used them.

## What it does

- **Deduplicated** — identical blocks across files and versions are stored once
- **Versioned** — each run is a new snapshot inside the same `.zpaq` file
- **Compressed** — zpaq's internal CM codec, or an external compressor chosen
  per archive with `-ma:`
- **Append-only** — never modifies existing data; ideal for incremental sync
- **Self-verifying** — per-block CRC-32 / XXHASH64 / SHA-1, optional
  SHA-2/SHA-3/Whirlpool/BLAKE3
- **One archive file** — no repositories, no databases, no temp files

## Quick start

```bash
# Create / update an archive (dedup + versioned)
zpaq-std a backup.zpaq /data

# Extract
zpaq-std x backup.zpaq -to /restore

# List contents
zpaq-std l backup.zpaq

# Stronger compression with a bundled external codec
zpaq-std a backup.zpaq /data -ma:flzma2:9
```

> **Before using `-ma`, read [Usage → Portability](Usage#portability).** An archive with `-ma`
> blocks only extracts in zpaq-std — no other zpaq can read those blocks. The
> native methods (`-m0`…`-m5`) stay readable everywhere.
