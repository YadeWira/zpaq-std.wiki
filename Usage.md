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

## Renaming with `-to`

`-to` maps the files you name to new paths, in order: the first file to the first
`-to` name, the second to the second, and so on. The file's path is replaced as a
prefix. With no file, `-to` is the folder everything is extracted into.

```bash
zpaq-std x backup.zpaq -to /restore                      # everything under /restore
zpaq-std x backup.zpaq /data/docs -to /restore/docs      # only /data/docs, renamed
zpaq-std a backup.zpaq /data/docs/ /data/mail/ -to docs/ mail/   # store relative names
```

**Wildcards** (since 65.4m-pre55): with a pattern such as `/data/docs/*` or
`C:\data\*.txt`, the literal part of the pattern (up to the last `/` or `\` before the
first `*` or `?`) is what `-to` replaces:

```bash
zpaq-std a backup.zpaq "/data/docs/*" -to docs/          # stores docs/...
zpaq-std x backup.zpaq "/data/docs/*.txt" -to /restore/  # extracts to /restore/...
```

Up to pre54, as in zpaq 7.15 and zpaqfranz, a pattern was never treated as a prefix,
so `-to` was ignored without a warning. `a` stored the full path, and `x` extracted to
the stored path, overwriting the original files with `-force`. zpaqfranz 65.6i and later
refuse that `x` command (`71386!`) instead.

## External compression: `-ma:algo:N`

Pick **which bundled codec** compresses each block. Nothing to install — all 21
libraries live under `compressors/`. If the external pass would not beat the
original by more than 16 bytes, the block is stored natively instead.

The codecs: `lz4` / `lz4hc` / `lz4f`, `zstd`, `flzma2`, `lz5` / `lz5hc` / `lz5f`,
`lzma`, `lizard`, `bzip2`, `bzip3`, `brotli`, `snappy`, `deflate`, `lz`, `lzav`,
`hs`, `lzfse`, `bsc`, `lzh`, `ppmd`, `kanzi`, `uflzma2`, `zxc`, and the experimental `lz6`, `bz2` and `sylz` (sylz only as a plugin, `codecs/sylz.dll` or `.so`; its levels are 0 to 10, 0 the fastest).

Codecs that are not part of zpaq-std can be used from a plugin in `codecs/` without rebuilding: `-mae:<file>:<codec>[:<level>]` for finished external codecs (it requires the codec's ZPAQL decoder and warns that the codec is not official) and `-mat:...` to test one while writing it (it shows every block's sizes and times and checks both decoders). See [[Adding a compressor|Adding-a-compressor]].

**JPEG and JPEG-LS: `-sa`** (since 1.7.0; **experimental, not recommended yet**: keep another copy of what you archive with it) uses zpaq-std's own codecs for specific formats, [PJA](https://github.com/YadeWira/PJA)'s `pja` (JPEG: baseline, progressive, arithmetic) and `pjals` (JPEG-LS), losslessly and on top of any `-m`/`-ma`: `-sa` alone uses both, `-sa:pja+2` only one. PJA is in Free Pascal, so it is a plugin (`codecs/pja.dll` or `.so`, in the extra-codecs download); every block carries its ZPAQL decoder, so any zpaq extracts the archive without it.

**Codecs for specific formats** (since 1.4.0): `-sae:<file>:<codec>+<level>` and `-sat:...` do the same for codecs that only take some files (a JPEG recompressor, say). The plugin says, from each file's contents, never its name, which files are its own; each of those goes alone in its block, compressed by that codec and decoded back before it is written, and the rest is compressed as `-m`/`-ma` say. Since 1.7.0, a codec whose ZPAQL decoder handles several segments (it answers `ZS_QUERY_SEGMENTS`) gets consecutive files it takes in one block, one segment each, so that its decoder is written once per block instead of once per file.

**`codecinfo`** lists every `-ma` codec: stable or experimental, levels, default, ZPAQL decoder, library and version, and whether it is built in, a plugin, or missing; then the plugins in `codecs/` that are not part of zpaq-std. **`codecinfo <codec>`** (or `codecinfoex <codec>`) shows one codec's card: author, repository, licence, the release or commit it comes from, format, and the SHA-256 of its plugin file and of its ZPAQL decoder. `codecinfoex` alone shows every card.

**Ranges, defaults and versions live in one place only:** the
[`-ma` table in the README](https://github.com/YadeWira/zpaq-std#external-compression--maalgon),
which `codecinfo` shows too (a test checks that the two agree).
It used to be duplicated here, and the two copies drifted.

**Always name the algorithm.** A bare `-ma` with nothing after it, or a level that
is not a number, stops with `00563!` (up to pre43 they were silently ignored).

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

**All 28 `-ma` switches write archives that any zpaq extracts** (zpaq 7.15,
zpaqfranz, and zpaq-std from pre20 on). `-ma:lz4*` and `-ma:lzav` are zpaqfranz's
`-m6` and `-m7`; `-turbo` works with every `-ma` codec. The details are on
[[Portable codecs|Portable-codecs]].

In other zpaqs the decoders run as ZPAQL bytecode: most at tens of MB/s with JIT,
but `-ma:kanzi:8` and `9` (TPAQ) run at about 1 MB/s and need a lot of memory (a
63 MB block took 440 MB and 1 GB in zpaq 7.15). zpaq-std decodes all of them
natively.

**Upgrading:** new versions read every archive made with ZPAQL decoders and every
native one, and every zpaq-std from pre20 on reads what this version writes (by
running the ZPAQL decoders). The old `-ma` format, from before the ZPAQL decoders
(up to pre23, and bsc/lzh/ppmd until pre40-pre42), is no longer read since pre49:
use zpaq-std pre48 or older for those archives.

## 32-bit note

The Windows **x86** build creates and updates archives again since 65.4m-pre53
(it was extract-only from 64.7g-pre15 to pre52). It compresses with at most 2
threads, also when `-t` asks for more, and it is large-address-aware: 4 GB of
address space on 64-bit Windows, 2 GB on 32-bit Windows. Every method fits: the
heaviest per thread is about 1.2 GB (`-ma:lz5:15`). See [[Building]].

## For GUIs: `pakka` and `-catpaqmode`

Two interfaces, inherited from zpaqfranz, are meant for programs rather than people:

- **`pakka archive.zpaq`** lists an archive in a form that is easy to parse: the
  version list (`| N date`), the number of item lines (`+N`), then 4 lines per item:
  `-version`, the date (`dd/mm/yyyy hh:mm:ss`, UTC, or `D` if deleted in that
  version), the size (with thousands dots) and the name (`?` = same as the previous
  item). Log lines appear only between items. Add `-all` for every version of every
  file.
- **`-catpaqmode`** turns progress into telemetry, one line a second (since
  65.4m-pre51; before, about one per run):
  - `@SPK@EXT@pct@done@total@eta_s@x` while adding, extracting or testing, and
    `@SPK@PRG@...` with `pakka`. The percentage and `done` never go back, and
    nothing is printed below 1,000,000 bytes done;
  - when adding, `done` is what has really been compressed, not what has been read;
  - when extracting or testing, `total` is what the blocks to decode hold (with
    deduplication it can be less than the files' size) and `done` moves inside each
    block;
  - `@SPK@DEC@pct@done@total@eta_s` while the archive's index is read.

