# Usage

zpaq-std is invoked as `zpaq-std <command> <archive> [files...] [flags...]`.

## Commands

| Command | Does |
|---|---|
| `a` | **Add** — create or update an archive; adds a new version with only the deltas |
| `x` | **Extract** — restore files (use `-to <dir>` for the destination) |
| `l` | **List** — show archive contents / versions |
| `t` | **Test** — verify integrity without extracting |
| `v` | **Verify** — compare the stored hashes against the files on disk |
| `backup` / `w` | Managed multi-part backup, and its restore |
| `-repack F [X]` | Extract into a new archive `F`, optionally re-keyed with password `X` |

```bash
zpaq-std a backup.zpaq /data          # snapshot /data
zpaq-std a backup.zpaq /data          # run again -> only deltas added
zpaq-std x backup.zpaq -to /restore   # restore everything
zpaq-std l backup.zpaq                # list versions + files
zpaq-std t backup.zpaq                # integrity test
zpaq-std v backup.zpaq /data          # stored hashes vs the files on disk
```

`zpaq-std h <command>` gives help on one command; `zpaq-std h h` the full list.

## Core flags

| Flag | Meaning |
|---|---|
| `-tN` / `-threads N` | Use N threads (default `0` = all cores) |
| `-mNB` / `-method NB` | Native method + block size = 2^B MiB |
| `-fragment N` | Average fragment size = 2^N KiB (default 6) |
| `-ma:algo:N` | Compress with a bundled external codec — see below |
| `-force` | Overwrite / force the operation |
| `-nodedup` | Turn off the deduplicator |
| `-append` | Append-only anti-ransomware mode (slower) |
| `-noeta` | Do not show ETA |
| `-nomore` | Disable the internal pager (needed over SSH) |
| `-space` | Do not check free space / writeability |
| `-key <pass>` / `FRANZKEY` env | Encrypt the archive (AES); the env var keeps the password off the command line |

## External compression: `-ma:algo:N`

Pick **which bundled codec** compresses each block. Nothing to install — all 17
libraries live under `compressors/`. If the external pass would not beat the
original by more than 16 bytes, the block is stored natively instead.

The codecs: `lz4` / `lz4hc` / `lz4f`, `zstd`, `flzma2`, `lz5` / `lz5hc` / `lz5f`,
`lizard`, `bzip2`, `bzip3`, `brotli`, `snappy`, `deflate`, `lz`, `lzav`, `hs`,
`lzfse`, `bsc`, `lzh`, `ppmd`.

**Ranges, defaults and versions live in one place only:** the
[`-ma` table in the README](https://github.com/YadeWira/zpaq-std#external-compression--maalgon).
It used to be duplicated here, and the two copies drifted.

**Always name the algorithm.** A bare `-ma` with nothing after it is ignored:
no external codec is applied.

### Examples

```bash
# Nightly backup: fast + balanced
zpaq-std a nightly.zpaq /data -ma:zstd:3

# Best ratio for text/documents
zpaq-std a docs.zpaq ~/Documents -ma:brotli:11

# Strong LZMA2
zpaq-std a media.zpaq /photos -ma:flzma2:9

# Encrypted, no password on the command line
FRANZKEY='hunter2' zpaq-std a secret.zpaq /private -ma:flzma2:5
```

## Portability

**19 of the 23 `-ma` switches write archives that any zpaq extracts** (zpaq 7.15,
zpaqfranz, and zpaq-std from pre20 on): everything except `bzip3`, `bsc`, `lzh` and
`ppmd`, which only extract in zpaq-std. `-ma:lz4*` and `-ma:lzav` are zpaqfranz's
`-m6` and `-m7`; `-turbo` works with every `-ma` codec. The details are on
[[Portable codecs|Portable-codecs]].

**Upgrading:** new versions read every older archive; old versions read the
portable codecs and native blocks, but not the newer non-portable ones — upgrade
the machine that RESTORES first.

## 32-bit note

The Windows **x86** build is **extract-only** — it cannot create archives
("compression is not supported on the 32-bit build"). It restores and tests
archives produced by the x64 and Linux builds. See [[Building]].
