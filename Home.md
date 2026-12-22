# zpaq-std wiki

**zpaq-std** — a deduplicated, versioned, append-only archiver maintained as a
C++ program with **23 bundled compression libraries** (LZ4 and LZAV among them, which
zpaqfranz embedded up to 65.4), and sylz and sylzec as a plugin (30 `-ma` switches, **every one of them opening in any zpaq**),
**lossless JPEG, JPEG-LS and JPEG 2000 recompression** with `-sa` ([PJA](https://github.com/YadeWira/PJA), a plugin; PNG and JNG too with [PPA](https://github.com/YadeWira/PPA)), and
**zero system dependencies**: every flag works with nothing installed on the host.

A personal fork by [YadeWira](https://github.com/YadeWira), based on Franco
Corbelli's [`zpaqfranz`](https://github.com/fcorbelli/zpaqfranz) — currently on
its **66.2** release (66.2u, the "open" build) — derived in turn from Matt Mahoney's
public-domain zpaq 7.15. Latest builds: **[Releases](https://github.com/YadeWira/zpaq-std/releases)**.

**Version numbers** are `MAJOR.MINOR.PATCH`: MAJOR for big changes in zpaq-std
itself, MINOR for a small update of the zpaqfranz base or a small new feature,
PATCH for bug fixes. Release candidates before a release are tagged
`vX.Y.Z-rcN` (pre-releases). 1.0.0 is the first stable release; the `0.0.1-preNN` and
`v65.4m-preNN` tags before it were pre-releases.

Think of it as a single-file "Time Machine": every run only adds the deltas, so
5 daily backups of the same data cost roughly the space of 1, not 5×. The
archive is append-only, so `rsync --append` over a slow link only transfers what
was actually added.

## Pages

- **[[Usage]]** — commands (`a` / `x` / `l` / `t`), core flags, the `-ma:`
  external compressors, `codecinfo`, and **what `-ma` costs in portability**.
- **[[Portable codecs|Portable-codecs]]** — the ZPAQL decoders that let all 28
  `-ma` switches open in any zpaq: how each works, its size, speed and tests.
- **[[Adding a compressor|Adding-a-compressor]]** — what a codec needs to go in, and how to try it inside zpaq-std without rebuilding it (`-mat`, `-mae`; for codecs of specific formats, `-sat`, `-sae`).
- **[[The library (libzpaqstd)|Library]]** — the compressor inside your own program: a stream in, a
  stream out, zpaq's levels and the `-ma` codecs in C/C++ (experimental, 2.19.0).
- **[[Building]]** — Linux and Windows (x64/x86) builds, Makefile targets, the
  optional `mount` switch, and the release procedure.
- **[[Verification]]** — the test harness in `test/testlab/`: what each tool and
  suite checks.
- **[[Internals]]** — how an `-ma` block is stored and tagged, and what happens
  to archives written by removed features.
- **[[Removed features|ytool-Precompressor]]** — `-ytool` and `-pc`: gone, and
  how to recover archives that used them.

## What it does

- **Deduplicated** — identical blocks across files and versions are stored once
- **Versioned** — each run is a new snapshot inside the same `.zpaq` file
- **Compressed** — zpaq's internal CM codec, or an external compressor chosen
  per archive with `-ma:`
- **Photos too** — `-sa` recompresses JPEG, JPEG-LS and JPEG 2000 losslessly (PJA), PNG and JNG (PPA, since 2.9.0, stable since 2.24.0), Ogg Vorbis (POA, experimental since 2.25.0) and MP1, MP2 and MP3 (PMPA, experimental since 2.26.0),
  and the archive still opens in any zpaq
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

> **`-ma` archives open in any zpaq.** Every `-ma` block carries its own decoder,
> written in ZPAQL, so zpaq 7.15, zpaqfranz and every zpaq-std from pre20 on extract
> it; zpaq-std decodes natively, at full speed. Some decoders are slow or need a lot
> of memory in other zpaqs (`-ma:kanzi:8`/`9`): see
> [Usage → Portability](Usage#portability).
