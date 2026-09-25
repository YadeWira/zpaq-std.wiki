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

**`-ma:lz4`, `-ma:lz4hc`, `-ma:lz4f`, `-ma:lz5`, `-ma:lz5hc`, `-ma:lz5f`, `-ma:lz6`, `-ma:lzma`, `-ma:flzma2`, `-ma:lz`, `-ma:snappy`, `-ma:lzav`, `-ma:deflate`, `-ma:hs`, `-ma:lizard` (all levels, 10–49), `-ma:bzip2`, `-ma:zstd` and `-ma:lzfse` extract in any zpaq.** They are named after the decoder their blocks carry: ZPAQLZ5, ZPAQLZMA, ZPAQFLZMA2, ZPAQLZIP, ZPAQSNAPPY, ZPAQDEFLATE, ZPAQHS, ZPAQLIZARD (levels 10–29) ZPAQLIZARDH (30–49, since `v65.3y-pre34`) ZPAQBZIP2 (since `v65.3y-pre35`), ZPAQZSTD and ZPAQLZFSE (since `v65.3y-pre36`). Since `v65.3y-pre32`, `-ma:lz4` and `-ma:lzav` are **another way of writing zpaqfranz's `-m6` and `-m7`**: the very same blocks, with zpaqfranz's own decoder (`-ma:lz4:1…4` = `-m6aN`, `-ma:lz4:5…12` and `-ma:lz4hc:N` = `-m6hN`, `-ma:lz4f:N` = `-m6aN`, `-ma:lzav:0` = `-m7`, `-ma:lzav` = `-m7h`). `-turbo` (from 65.3) works with every `-ma` codec since `v65.3y-pre33`, writing the same archive as without it. Their blocks carry
their own decoder written in ZPAQL (see [[Internals]]). **Every other `-ma` codec
only extracts in zpaq-std**: its payload is compressed by a codec no other zpaq
has. Measured against the references:

| method | zpaq 7.15 | zpaqfranz |
|---|---|---|
| `-m0` … `-m5` (native) | extracts correctly | extracts correctly |
| `lz5` `lz5hc` `lz5f` `lz6` `lzma` `flzma2` `lz` `snappy` `lzav` `deflate` `hs` `lizard` `bzip2` `zstd` `lzfse` | **extracts correctly** | **extracts correctly** |
| any other `-ma:algo` | skips those blocks, non-zero exit | skips those blocks, non-zero exit |

Other tools reject those blocks **by name** — `unknown post processing type` —
instead of failing on a hash, still **list** the archive correctly, and in a
mixed archive still recover the **native** files. Nothing wrong is ever written
to disk. zpaq-std prints a warning (`00596!`) whenever it creates such an
archive.

The tag is placed only on blocks that really carry external payload: if `-ma`
does not help on some data, those blocks stay native and portable.

### Upgrading between zpaq-std versions

Since `v65.2k-pre21` the compatibility is **one-way**:

| | |
|---|---|
| a newer zpaq-std reading older archives | **yes** |
| an older zpaq-std reading newer `-ma` blocks | **no** — except the portable codecs, which every version from pre20 on extracts |
| an older zpaq-std reading newer **native** archives | **yes** — unchanged bytes |

In a mixed or appended archive, an older version still recovers everything it
could recover before, file by file. **Upgrade the machine that restores before
the one that compresses.**

**Use `-m0`…`-m5` or a portable `-ma` codec if the archive has to be readable anywhere else.** `-ma:lz6` (level 0) is the low-CPU choice: about the CPU of lz4 with a smaller archive. `-ma:lzma` is the high-ratio one: LZMA-class archives that zpaq-std extracts fast.

> **lz6 is experimental and subject to major changes.** What can change is lz6's
> *encoder*: its ratio, speed and levels, so `-ma:lz6` may compress differently
> from one zpaq-std release to the next, and its levels may be renumbered. What
> cannot change is the *block format* `-ma:lz6` writes, which lz6 froze as its
> portable profile: every archive already written carries its own decoder and
> stays readable, by zpaq-std and by any other zpaq. Any future lz6 format would
> get a new name, never this one.


## 32-bit note

The Windows **x86** build is **extract-only** — it cannot create archives
("compression is not supported on the 32-bit build"). It restores and tests
archives produced by the x64 and Linux builds. See [[Building]].
