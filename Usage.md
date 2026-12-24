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
| `version` | How this zpaq-std was built, what is inside, where it runs, and the SHA-256 of the executable (since 2.12.0; also `-v` or `--version` as the first argument). Paste it when reporting a problem |

```bash
zpaq-std a backup.zpaq /data          # snapshot /data
zpaq-std a backup.zpaq /data          # run again -> only deltas added
zpaq-std x backup.zpaq -to /restore   # restore everything
zpaq-std l backup.zpaq                # list versions + files
zpaq-std t backup.zpaq                # integrity test
zpaq-std v backup.zpaq /data          # stored hashes vs the files on disk
```

`zpaq-std h <command>` gives help on one command; `zpaq-std h h` the full list.

**Since 2.0.0:**
- **Without `-m`, `a` writes `-m8`** (zstd blocks with their ZPAQL decoder: any zpaq extracts
  them, zpaq-std very fast), as zpaqfranz 65.6 does. Before 2.0.0 it was `-m1`.
- **`-m7` is zstd level 19 (64 MB blocks), `-m9` zstd level 9, `-m6` an enhanced `-m4`**, as in
  zpaqfranz. In 1.x, `-m6` and `-m7` were LZ4 and LZAV: those are `-ma:lz4` and `-ma:lzav`.
- **The help in five languages:** `-eng`, `-it`, `-ru`, `-es` (Spanish, neutral Latin American),
  `-pt` (Portuguese, Brazil); or `ZPAQFRANZ_LANG=es` (`en it ru es pt`), or the system's language.
- **`a` adds through the parallel path** (zpaqfranz's `-turbo`, now the default; `-noturbo` turns
  it off). It writes the same archives with any number of threads.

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
| `-franzen <pass>` / `FRANZFRANZEN` env | Encrypt the archive with Franzen (ChaCha20-Poly1305), as `archive.zpaq.franzen` (since 2.8.0, with zpaqfranz 65.18's built-in franzsodium; the same files as zpaqfranz). The `franzen` command encrypts and decrypts single files. From 2.2.0 to 2.7.2 these stopped with an error |
| `-lean` `-fast` `-normal` `-good` `-better` `-ultra` `-max` | The levels by name (since 2.8.0): `-m80` with two threads, `-m80`, `-m8l` (the default since 2.15.0; `-m8` before), `-m9`, `-m7`, `-m6`, `-m5`; and `-xl` (since 2.15.0): `-m86l`, for virtual machines, disk images and big files. One only, and not with `-m` |
| `-mindate X` / `-maxdate Y` / `-minsize N` / `-maxsize N` | Only the files inside those dates and sizes. Since 2.12.0 in `x` too (`x` ignored them and extracted everything); the dates are also `-datefrom` / `-dateto`: `x a.zpaq -to out -mindate 2025 -maxdate 2025`, `x a.zpaq -to out -maxsize 10m` |
| `-listfrom thefile` | `x`: the names to extract come from a file (UTF-8, one per line), not from the command line; `name<TAB>destination` gives each name its own `-to` (since 2.12.0) |
| `-ifexist X` | `a`: abort (exit code 2) if the file or folder X is not there, such as a backup disk that is not plugged in (a file since 2.12.0) |
| `-pause` / `-timer X` | Wait for a key at the end, at most X seconds (default 10; `-timer` since 2.12.0) |
| `-m8l`, `-m86l`, `-m7l`... | The letter `l` in a zstd method (since 2.15.0, zpaqfranz 65.22): zstd's long distance matching, the repetitions far apart in a block. `-m8l` is the default. Any zpaq extracts it |
| `-compress X` / `-compressgroup X` | A method for each kind of file (since 2.15.0): `-compress "text:5;media:0;packed:0;*:8"`. The keys are groups (`text exe raw db office disk packed media`), extensions, `none` (no extension) and `*` (the rest); by size too: `text:5/20MB:7/1GB:8`. A table at the end says what each group did. `-compressgroup name:ext,ext` makes a group. With `-sa`, a file a codec takes is the codec's, and the method of its group compresses what the codec leaves |
| `-jit2` | A faster JIT for `-m3`, `-m4` and `-m5` (since 2.26.0, from zpaqfranz 66.7; x86-64 only, elsewhere it warns and the usual JIT runs). The archive is the same, byte for byte |
| `-nojit` | Run the ZPAQL code on the interpreter, not on the JIT (x86, and ARM64 since 2.15.0). It did nothing before 2.15.0 |
| `-wim` / `-wimcheck` | Windows, NTFS, with `-image` or `ac`: the blocks of the drive image that did not change since the run before are not read (since 2.12.0, from zpaqfranz 65.21). `-wimcheck` reads them anyway and compares. Start a new archive for it |
| `-lfast` / `-nolfast` | Store (the default) or not the history for a fast `l`. Until 2.7.2 this was `-fast` / `-nofast`; `-fast` is now a level, `-nofast` still works |

## Renaming with `-to`

`-to` maps the files you name to new paths, in order: the first file to the first
`-to` name, the second to the second, and so on. The file's path is replaced as a
prefix. With no file, `-to` is the folder everything is extracted into.

```bash
zpaq-std x backup.zpaq -to /restore                      # everything under /restore
zpaq-std x backup.zpaq /data/docs -to /restore/docs      # only /data/docs, renamed
zpaq-std a backup.zpaq /data/docs/ /data/mail/ -to docs/ mail/   # store relative names
```

**Wildcards:** since 2.0.0, as in zpaqfranz, `-to` with a wildcard pattern is refused
(71386): give one `-to` per file, or no file and `-only` (`x a.zpaq -only "t1/*" -to dest`).
From 65.4m-pre55 to 1.10.0, zpaq-std applied it like this (the literal part of the pattern,
up to the last `/` or `\` before the first `*` or `?`, was what `-to` replaced):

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
`hs`, `lzfse`, `bsc`, `lzh`, `ppmd`, `kanzi`, `uflzma2`, `zxc`, `lz6`, `lz6hc`, `lz6hc1`, `sylz`, `sylzec`, and the experimental `bz2` (sylz and sylzec only as a plugin, `codecs/sylz.dll` or `.so`; its levels are 0 to 10, 0 the fastest).

Codecs that are not part of zpaq-std can be used from a plugin in `codecs/` without rebuilding: `-mae:<file>:<codec>[:<level>]` for finished external codecs (it requires the codec's ZPAQL decoder and warns that the codec is not official) and `-mat:...` to test one while writing it (it shows every block's sizes and times and checks both decoders). See [[Adding a compressor|Adding-a-compressor]].

**Codecs for specific formats** (since 1.4.0): `-sae:<file>:<codec>+<level>` and `-sat:...` do the same for codecs that only take some files (a JPEG recompressor, say). The plugin says, from each file's contents, never its name, which files are its own; each of those goes alone in its block, compressed by that codec and decoded back before it is written, and the rest is compressed as `-m`/`-ma` say. Since 1.7.0, a codec whose ZPAQL decoder handles several segments (it answers `ZS_QUERY_SEGMENTS`) gets consecutive files it takes in one block, one segment each, so that its decoder is written once per block instead of once per file.

**`codecinfo`** lists every `-ma` codec: stable or experimental, levels, default, ZPAQL decoder, library and version, and whether it is built in, a plugin, or missing; then the plugins in `codecs/` that are not part of zpaq-std. **`codecinfo <codec>`** (or `codecinfoex <codec>`) shows one codec's card: author, repository, licence, the release or commit it comes from, format, and the SHA-256 of its plugin file and of its ZPAQL decoder. `codecinfoex` alone shows every card.

**`scanfiles <folder>...`** (since 2.7.0) shows what kinds of files a folder holds, before you archive it: how many and how big, the biggest kind first, judged by their contents (the signature in each file's first 4 KB; 64 KB of a JPEG), with the `-sa` codec that would try each kind. It also counts the files whose extension says another kind, such as a PNG named `.jpg` or a base64 text named `.jpg`; `-verbose` lists them one by one. `-fastsf` judges by the extension only: much faster, but a PNG named `.jpg` counts as a JPEG, and there is no check of the extensions. `-t` reads with several threads (`-t0`: one per core; on a hard disk, few).

```
zpaq-std scanfiles c:\photos -t0
zpaq-std scanfiles /home/me -t0 -fastsf
```

```
  kind                                    files         size       %  -sa
  JPEG                                       74      78.5 MB   74.8%  pja78
  JPEG 2000 (JP2)                            10      13.0 MB   12.3%  pja2k
  JPEG (MPO)                                  2      11.5 MB   10.9%  pjax78
  JPEG 2000 (JPM)                             1     868.0 KB    0.8%  pja2k
  JPEG 2000 (codestream)                      3     626.1 KB    0.6%  pja2k
  JPEG-LS                                     8     530.5 KB    0.5%  pjals8
  JPEG-LS (subsampled)                        1      50.6 KB    0.0%  pjalsx8
  JPEG (12 bits)                              2      24.8 KB    0.0%  pjax78

8 kinds; 101 files (105.0 MB) are of a kind -sa tries
1 file whose extension says another kind (-verbose lists them):
       1 .jp2 file that is JPEG
```

**Ranges, defaults and versions live in one place only:** the
[`-ma` table in the README](https://github.com/YadeWira/zpaq-std#external-compression--maalgon),
which `codecinfo` shows too (a test checks that the two agree).
It used to be duplicated here, and the two copies drifted.

**Always name the algorithm.** A bare `-ma` with nothing after it, or a level that
is not a number, stops with `00563!` (up to pre43 they were silently ignored).

### Codec notes

Every `-ma` block carries its decoder in ZPAQL, named here; the details of each are on
[[Portable codecs|Portable-codecs]].

| Switch | Decoder | Notes |
|---|---|---|
| `zstd` | ZPAQZSTD | |
| `brotli` | ZPAQBROTLI | |
| `lzma` | ZPAQLZMA | the decoder is kaitz's |
| `flzma2` | ZPAQFLZMA2 | Conor McCarthy's fast-lzma2, maintained in [ultra-fast-lzma2](https://github.com/YadeWira/ultra-fast-lzma2) with its decoder fixes |
| `uflzma2` | ZPAQUFLZMA2 | a fork of fast-lzma2; level 11 also picks lc/lp/pb per block |
| `lz` | ZPAQLZIP | lzlib (lzip) |
| `bzip2` | ZPAQBZIP2 | |
| `deflate` | ZPAQDEFLATE | libdeflate |
| `lizard` | ZPAQLIZARD, ZPAQLIZARDH | |
| `lz5` / `lz5hc` / `lz5f` | ZPAQLZ5 | lz5-ex, a fork of LZ5 1.5 with the same format |
| `snappy` | ZPAQSNAPPY | level 2 is the default since 1.5.1 |
| `lzfse` | ZPAQLZFSE | lzfse-ex, a maintained fork of Apple's LZFSE (same stream) |
| `hs` | ZPAQHS | heatshrink-ex, a maintained fork of heatshrink 0.4.1 (same stream) |
| `bzip3` | ZPAQBZIP3 | |
| `bsc` | ZPAQBSC (1 to 9), ZPAQBSCB (10) | the level picks the block sorter: the sort transform ST3 to ST5 (1 to 9, default 3), or the BWT (10, since 2.13.1: about 5 % smaller on text) |
| `lzh` | ZPAQLZHAM10 | lzham-ex, LZHAM 1.0. Archives from 1.5.1 and earlier hold LZHAM's older alpha format (ZPAQLZHAM): still read, through their own ZPAQL |
| `ppmd` | ZPAQPPMD | PPMd var.H (7-Zip SDK); the level is the model order. Since 2.13.1 `-ma:ppmd:N:M` gives the model M MB of memory (1 to 1024; 64 without `:M`): with a large text, try `-ma:ppmd:10:256`. Each thread takes that memory, and another zpaq needs it again to extract a block |
| `kanzi` | ZPAQKANZI1B, 3B, 5C, 7B, 8B | kanzi's own levels: 1 = LZX, 2 = DNA + LZ + Huffman, 3 = TEXT + UTF + PACK + MM + LZX with Huffman, 4 = TEXT + UTF + EXE + PACK + MM + ROLZ, 5 = TEXT + UTF + BWT + RANK + ZRLT with ANS, 6 = the same with SRT and FPAQ, 7 = LZP + TEXT + UTF + BWT + LZP with CM, 8 = EXE + RLT + TEXT + UTF + DNA with TPAQ, 9 = the same with TPAQX. 8 and 9 are slow and need a lot of memory in other zpaqs |
| `zxc` | ZPAQZXC | format 9, a fast LZ built for decompression speed; 6 and 7 add Huffman |
| `lz6` | ZPAQLZ6SEQ | since 2.10.0, lz6's seq engine (LZ + tANS and Huffman): levels 1 to 13, 7 by default; other zpaqs need 64 MiB a block to extract |
| `lz6hc` | ZPAQLZ6HC2 | lz6's hc v2 format (since 2.23.0, named `lz6hc2` up to 2.24.0, still accepted): a byte-aligned LZ made for decoding speed, 1 to 15 (9 by default) |
| `lz6hc1` | ZPAQLZ6 | lz6's frozen "portable profile" (the LZ5 1.5 format): 0 fast (the default), 1 to 15 HC. It was `-ma:lz6` up to 2.9.0 and `-ma:lz6hc` up to 2.24.0 |
| `bz2` (experimental) | ZPAQBZ2 | bz2-ng (commit 517948e, no release yet): libbz2 1.0.8's format with a new encoder and decoder, about 2x faster than `bzip2` inside zpaq-std, same compression |
| `sylz` (stable since 2.13.0) | ZPAQSYLZ4 | syc's sylz, in Free Pascal, so a plugin only (`codecs/sylz.dll` or `.so`); level 0 is the fastest. Since 2.11.0 it writes sylz format v4 (syc v0.8.0, frozen); what older versions wrote (v2, ZPAQSYLZ) is read as before |
| `sylzec` (stable since 2.13.0) | ZPAQSYLZ5 | sylz with Huffman-coded literals, in the same plugin file. Since 2.11.0 it writes format v5; what older versions wrote (v3, ZPAQSYLZ3) is read as before |
| `lz4` / `lz4hc` / `lz4f`, `lzav` | LZ4 / LZAV, frozen | LZ4 1.11.0 and LZAV 7.1, zpaq-std's own again since 2.0.0 (zpaqfranz dropped them in 65.5d); LZ4 writes the blocks of 1.x, LZAV its format 4 since 2.5.0 |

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

## Specific Algorithms: `-sa`

Stable since 2.6.0 (experimental from 1.7.0 to 2.5.0).

`-sa` (*specific algorithms*) uses zpaq-std's own codecs for specific formats, losslessly and on top of any
`-m`/`-ma`. Today that is [PJA](https://github.com/YadeWira/PJA)'s family, six
codecs in one plugin, tried in this order:

- `pjax78` (since 2.5.0; `pjax7` 2.1.0 to 2.4.0, `pjax` 1.8.0 to 2.0.3): JPEG that
  needs PJA's format v6: MPOs and Ultra HDR photos (big JPEGs after the first
  image's end), 12-bit JPEG, a height in a DNL, a DRI without restart markers;
- `pja78` (since 2.5.0; `pja7` 2.1.0 to 2.4.0, `pja` up to 2.0.3): JPEG (baseline,
  progressive, arithmetic-coded);
- `pjall8` (since 2.5.0; `pjallo` in 2.4.0, `pjall` 1.9.0 to 2.3.0): lossless JPEG
  (SOF3, Huffman): 2 to 16 bits, predictors 1 to 7, point transform, restarts, DNL;
- `pjals8` (since 2.5.0; `pjalso` in 2.4.0, `pjals` up to 2.3.0): JPEG-LS (lossless
  and near-lossless, any interleave);
- `pjalsx8` (since 2.5.0; `pjalsxo` in 2.4.0, `pjalsx` 1.9.0 to 2.3.0): JPEG-LS whose
  components are subsampled;
- `pja2k` (since 2.6.0): JPEG 2000: JP2, JPX, JPM, Motion JPEG 2000 and raw
  codestreams (HTJ2K codestreams stay as bytes; a file that is only HTJ2K is not
  taken). It has no z variant. It is slow: the plugin writes and reads about 0.3 MB/s,
  and a zpaq without the plugin runs its ZPAQL decoder several times slower still.

The o codecs (PJA 0.7.0, in 2.4.0) were `pjall`, `pjals` and `pjalsx` with the same
streams and a decoder compiled with more optimization: half the size, and more than
twice as fast in a zpaq without the plugin. The 8 codecs (PJA 0.8.0, since 2.5.0) do
the same for all five, at PJA's compiler's next level: 3 to 8% smaller than `pja7`,
`pjax7` and the o codecs. The older names (`pja7`, `pjax7`, `pjax`, `pjallo`, `pjall`,
`pjals`, `pjalsx`...) still work and mean the 8 codecs; archives written with any of
the older codecs are still read.

`-sa:pja` uses the whole family; a codec's own name uses only that
codec. The family writes the same blocks as
`-sae:pja:pjax78+2:pja78+2:pjall8+2:pjals8+2:pjalsx8+2:pja2k+2`.

**PNG and JNG: `ppa3` (since 2.25.0), `ppa1` (since 2.9.0) and `ppa2` (since 2.24.0); stable since 2.24.0.**
A second plugin, [PPA](https://github.com/YadeWira/PPA) 0.9.3 (`codecs/ppa.dll` or
`.so`, in the same `extra-codecs` download). `ppa1` takes PNG, APNG and MNG files whose
images are 8-bit gray, gray+alpha, RGB or RGBA (Adam7 too), up to 7 MiB of image a
file: it rebuilds their deflate streams and gives each file back byte for byte.
`ppa2` takes JNG (PNG outside, JPEG inside) and MNG files holding a JNG: the JPEG
with PJA's model, the rest with `ppa1`'s, in one ZPAQL decoder of about 51 KB, so a
JNG of a few KB does not gain and goes as `-m` says. `ppa3` (since 2.25.0) takes the
same files as `ppa1`, each image with PPA's static or fast model, whichever is smaller,
up to 6 MiB of image a file (bigger ones go to `ppa1`). `-sa:ppa` uses the three. A group
of their files holds at most 7 MiB of image: a zpaq without the plugin runs the
ZPAQL decoder, which takes time by the pixels. Up to 2.23.0 PPA was experimental
(warning 00737).

**`-sa` alone** means, since 2.9.0, every codec whose plugin is in `codecs/`: PJA's
six, then `ppa3`, `ppa1` and `ppa2`, then `poa1` and `pmpa1` (experimental). A plugin that is not there is named and its codecs are left out
(00788); with no plugin at all `-sa` stops (00730). A codec you write by name needs
its plugin, as before. `-sa:pja` is what `-sa` was up to 2.8.0.

**Ogg Vorbis: `poa1` (since 2.25.0, experimental).** A third plugin,
[POA](https://github.com/YadeWira/POA) 0.6.1 (`codecs/poa.dll` or `.so`, in the
`extra-codecs` download), takes Ogg files with Vorbis audio; other Ogg (Opus, FLAC,
Speex, Theora) is left to `-m`. Its ZPAQL decoder (33,114 bytes) is slow without the
plugin, about 66 KB/s in zpaq 7.15, so a group of its files is kept to 4 MiB. While it is
experimental, `-sa` warns (00737) and its stream may change.

**MP1, MP2 and MP3: `pmpa1` (since 2.26.0, experimental).** A fourth plugin,
[PMPA](https://github.com/YadeWira/PMPA) 0.9.3 (`codecs/pmpa.dll` or `.so`, in the
`extra-codecs` download), takes MPEG audio files of up to about 63 MB; cover pictures
inside them are not recompressed. On 157 files (68.5 MB): `-m1` 66.3 MB, `-m5` 61.0 MB,
`pmpa1` 52.7 MB. As with `poa1`, `-sa` warns (00737) and its stream may change.

### Using it: commands and examples

**Set it up once.** PJA is a plugin: unzip the `extra-codecs` download of your
platform so that `codecs/pja.dll` (Windows) or `codecs/pja.so` (Linux, macOS) sits
next to the zpaq-std program. `zpaq-std codecinfo` then lists `pja:pja78`,
`pja:pjax78`... Without the plugin, `-sa` stops (00730) instead of writing a normal
archive in silence.

**What each form uses:**

| You write | Codecs tried on each file, in order |
|---|---|
| `-sa` | every codec whose plugin is there: PJA's family, then `ppa3`, `ppa1` and `ppa2`, then `poa1` and `pmpa1` (2.9.0, `ppa2` 2.24.0, `ppa3` and `poa1` 2.25.0, `pmpa1` 2.26.0; up to 2.8.0, PJA's family) |
| `-sa:pja` | PJA's family: `pjax78`, `pja78`, `pjall8`, `pjals8`, `pjalsx8`, `pja2k` |
| `-sa:ppa` | PPA's family: `ppa3`, then `ppa1` (PNG, APNG, MNG), then `ppa2` (JNG, MNG with JNG) |
| `-sa:ppa3`, `-sa:ppa1`, `-sa:ppa2` | only that codec |
| `-sa:poa`, `-sa:poa1` | POA's codec (experimental, 2.25.0): Ogg with Vorbis audio |
| `-sa:pmpa`, `-sa:pmpa1` | PMPA's codec (experimental, 2.26.0): MP1, MP2, MP3 |
| `-sa:pja+rcmd`, or `-sa -rcmd` | the same codecs; the files of their formats that they do not take go with the method the codec recommends (see below) |
| `-sa:pja78` (or `-sa:pja7`) | only `pja78` (ordinary JPEG) |
| `-sa:pjax78` (or `-sa:pjax7`, `-sa:pjax`) | only `pjax78` (MPO, Ultra HDR, 12-bit JPEG...) |
| `-sa:pjall8:pjals8:pjalsx8` (or `-sa:pjall:pjals:pjalsx`) | those three, in that order |
| `-sa:pja2k` | only `pja2k` (JPEG 2000) |

Each of them also uses the codec's z variant for a block when it is smaller (see
below); you never name the z codecs. A name may appear once: `-sa:pja:pja7` is
refused (00730, "pja78 is written twice"), because `pja` already holds `pja78`. PJA's
codecs have one level, 2, which is the default: `-sa:pja+1` is refused.

**`-sa` goes with any method.** The files PJA takes are compressed by PJA; all the
others by `-m` or `-ma`, as without `-sa`:

```
# photos with PJA, everything else with the default method (-m8l)
zpaq-std a backup.zpaq c:\photos -sa

# everything else with -m5, or with zstd level 19
zpaq-std a backup.zpaq c:\photos -sa -m5
zpaq-std a backup.zpaq c:\photos -sa -ma:zstd:19

# only ordinary JPEGs go to PJA (MPOs, lossless JPEG, JPEG-LS go to -m)
zpaq-std a backup.zpaq c:\photos -sa:pja7

# more threads: blocks and PJA's bands in parallel; the archive is the same
zpaq-std a backup.zpaq c:\photos -sa -t8
```

**Later versions** use the same command: unchanged files are not stored again, as
always in zpaq, and new photos are grouped and compressed by PJA.

**Reading the archive needs nothing special.** `l`, `t`, `x` and every other command
work as with any archive; with the plugin, zpaq-std decodes PJA's blocks natively:

```
zpaq-std l backup.zpaq
zpaq-std t backup.zpaq
zpaq-std x backup.zpaq -to c:\restored
```

Without the plugin, or with another zpaq (zpaq 7.15, zpaqfranz), the archive still
extracts: each block runs the PJA decoder it carries, which is much slower.

```
zpaq x backup.zpaq -to restored
```

**To see what PJA does with each file**, write a test archive with `-sat` and the
same codecs. It shows, file by file, which codec takes it, what goes with the
previous file in one block, what goes to `-m` and why, and each block's sizes and
checks:

```
zpaq-std a test.zpaq c:\photos -sat:pja:pjax78:pja78:pjall8:pjals8:pjalsx8:pja2k
```

```
photos/a.jpg: pja78 takes it
photos/b.jpg: pja78 takes it, in the same block as the previous file
photos/c.jpg: pja78 would take it, but part of it is already in the archive: compressed as -m says
photos/a.jpg and 10 more: pja7z, 2.051.335 -> 651.254 bytes (31.7%) in 11 files, one segment each
```

**`+rcmd`: the codec recommends a method (since 2.9.0, only when asked for).** A codec
knows its format: a JPEG that PJA does not take is still a JPEG, and PJA knows which
of zpaq-std's methods does best on it. With `-sa:<codec>+rcmd` (or `-rcmd`, for every
codec; also with `-sae` and `-sat`) the files of a codec's format that it does not
take, those it would take that are partly in the archive already, and a group it
takes that gives no gain are written with the method the codec recommends: the first
`-ma` codec of its list that this zpaq-std has, else the first `-m` level of its
list. Every other file goes as the command says. A recommended `-ma` has to pay for
its ZPAQL decoder, or the block goes as the command says. It is optional because it
is a trade: with a strong `-m` (`-m5`) the recommended method is usually faster and a
little bigger; with the default method it is usually smaller. `-sat` shows, file by
file, what each got. `-rcmd` without `-sa` is an error (00786).

Use `-sat` only to look: a test archive is not meant to be kept. Since 2.2.1, `-sa`
itself prints one line with the codecs it uses, and `-sa -verbose` their details.

**PJA's stream v7 (2.1.0).** `pja7` and `pjax7` replace `pja` and `pjax` with PJA's
stream v7: a better model, and smaller decoders that run faster. A new format needs a
new name: the codec's name is what tells zpaq-std which decoder a block carries, so
`pja` and `pjax` keep meaning the old decoders. Nothing changes on the command line:
`-sa` and `-sa:pja` take the new codecs by themselves, and `-sa:pjax` still works:
it means `pjax7`. Archives made with `pja` and
`pjax` (1.7.0 to 2.0.3) are still read, natively with the plugin as before.

- PJA is in Free Pascal, so it comes as a plugin: put the `codecs/` folder of the
  `extra-codecs` download next to zpaq-std.
- A file goes to the codec that takes it, judged by its contents and never by its
  name; everything else is compressed as `-m`/`-ma` say.
- Every block carries PJA's ZPAQL decoder, so **any zpaq extracts the archive
  without the plugin** (slowly: the decoder is big). zpaq-std with the plugin
  decodes natively. The files a codec takes go into one block, one segment each,
  so the decoder is written once per block, not once per photo. Since 2.3.0 the
  other files wait until that block is full, so they no longer split it: in
  folders where photos sit among other files, `-sa` writes 1-2% less.
- Every block is decoded back by the plugin before it is written; one that does not
  come back identical is compressed as `-m` says.
- From 1.8.0 to 2.5.0, `-sa` warned that it was experimental (00737); 1.7.0 and,
  since it is stable, 2.6.0 do not.

### What repeats across photos: the z codecs (since 1.10.0)

The same picture saved again (progressive or not, other quantization tables, other
restart markers) gives JPEGs that differ byte for byte, but their PJA streams share
long stretches. So `-sa` also runs zpaq's level 1 LZ77 (the `-m1` method) over the
streams of a block's files, and a match may reach back into the files before it in
the block. The block then carries the codec's **z variant** (`pja7z`, `pjax7z`,
`pjallzo`, `pjalszo`, `pjalsxzo`; `pjallz`, `pjalsz` and `pjalsxz` up to 2.3.0, `pjaz`
and `pjaxz` up to 2.0.3): the same decoder with
an LZ77 expander in front.

- It is automatic: a block goes as z only when that takes fewer bytes, LZ77 output
  and decoder together. Up to 2.0.3 the z decoders were smaller than the codecs' own
  (`pjaz` 39,458 bytes, `pja` 62,294), so a photo alone in its block often went as
  z too. With stream v7 they are about the same size (`pja7` 35,104, `pja7z`
  35,829), so a block goes as z only when its files share something.
- A file that shares fragments with the archive joins its group whole (1.9.4 sent
  it to `-m`); the LZ77 takes back what repeats.
- Extracting with the plugin, zpaq-std expands the LZ77 itself, as fast as before.
  Without the plugin, any zpaq (and zpaq-std 1.7.0 to 1.9.4) runs the block's ZPAQL.
- The z codecs are never used by themselves: `-mae:pja:pja7z` or `-sat:pja:pja7z`
  are refused.
- With PJA's test sets, archive size as a share of the original:

| Set | 1.9.4 | 1.10.0 |
|---|---|---|
| 244 arithmetic-coded JPEGs (the same pictures saved in several ways) | 71.3% | 18.6% |
| 640 generated JPEGs | 72.3% | 17.7% |
| 151 photos, all different | 75.5% | 75.3% |

Stream v7 (2.1.0) against 2.0.3, `-sa -t8`, archive size in bytes:

| Set | 2.0.3 | 2.1.0 | |
|---|---:|---:|---:|
| 244 arithmetic-coded JPEGs | 1,251,109 | 1,212,377 | −3.1% |
| 640 generated JPEGs | 3,183,477 | 3,099,865 | −2.6% |
| MPO photos | 30,570,193 | 30,254,230 | −1.0% |
| JPEGs of the corpus | 23,290,117 | 22,739,830 | −2.4% |
| 151 photos, all different | 59,009,713 | 57,151,702 | −3.1% |

Writing is 1.3 to 1.6 times faster and extracting 1.2 to 1.6 times; zpaq 7.15, which
runs the blocks' ZPAQL, extracts 1.5 to 1.6 times faster (the 151 photos: 191 s to
121 s).

### `-jpg` (Komla) or `-sa`?

zpaq-std also has zpaqfranz's `-jpg` (since 2.22.0). Since 2.26.0 it is the one of
zpaqfranz 66.7: each JPEG keeps its name, `x.jpg`, and its block carries its own ZPAQL
decoder, so any zpaq gives the JPEG back, slowly; zpaq-std and zpaqfranz 66.7 use their
native decoder.

```
zpaq-std a photos.zpaq /photos -jpg           # JPEGs with Komla
zpaq-std x photos.zpaq -to out                # back to x.jpg
```

28 photos (106 MB), zpaq-std 2.26.0:

| | `-sa` (PJA) | `-jpg` (Komla) |
|---|---|---|
| Size | 80.8 MB | 79.1 MB |
| Memory to compress (`-t8`) | 1.05 GB | 0.55 GB |
| Time to extract | 7.0 s (107 s without the plugin) | 10.5 s |
| Needs a plugin | yes, to compress and to extract fast | no |

`-sa` extracts faster and also takes JPEG-LS, lossless JPEG and JPEG 2000: it is still
the one we recommend. If both are given, `-sa` takes the JPEGs and says so (00746).

**Archives of 2.22.0 to 2.25.0** hold `x.jpg.komla` files. `x -jpg` still gives the JPEGs
back, and `work komla2jpg` converts extracted `.komla` files. `work jpg2komla`, which made
them, is gone.

## What a command used: `-franztime`

`-franztime` (since 1.8.0), on any command, prints to stderr at the end what
zpaq-std used: wall time, CPU (user, kernel, average cores), memory (peak and final),
page faults and I/O, as Franco Corbelli's
[franztime](https://github.com/fcorbelli/franztime) reports it for a program it runs.
zpaq-std measures itself, so it works on Windows (7 and later) and on Linux.

```bash
zpaq-std a backup.zpaq /data -m3 -franztime
```

## Portability

**All 30 `-ma` switches write archives that any zpaq extracts** (zpaq 7.15,
zpaqfranz, and zpaq-std from pre20 on). `-ma:lz4*` writes the LZ4 blocks of 1.x
(zpaqfranz 65.3-65.4's `-m6`), `-ma:lzav` LZAV's format 4 since 2.5.0 (the `-m7` blocks are read); `-turbo` works with every `-ma` codec. The details are on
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

## Progress window: `-popgui`

Pass **`-popgui`** and zpaq-std shows its **own native progress window** while it
works — modelled on 7-Zip's **7zG.exe** and styled like an Inno Setup wizard page: a
comctl32 v6 progress bar, the operation and percentage in the **title bar**
(`Compressing... NN%` / `Extracting... NN%`), two columns of stat rows (**Elapsed time,
Remaining time, Total size, Speed, Processed, Compressed size, Compression ratio**), and
**Background** (minimise and keep working) / **Cancel** (confirm, then abort) buttons. It
**auto-detects the OS dark/light theme** — on Windows 10+ it follows `AppsUseLightTheme`
(dark background + dark title bar + dark progress trough); on Windows 8.1 and older it
stays light. It runs on a separate thread so the operation
is never blocked; the window updates as it goes and closes when finished (or on exit).
Normal console output is silenced.

```bash
# e.g. an installer extracting a bundled archive, with a progress window:
zpaq-std x "data.zpaq" -to "C:\Program Files\MyApp\" -popgui
```

- **`-innosetup` still works**: it is the old name of the same switch (up to
  65.4m-pre42), kept so installers already built with it keep working.
- **Windows only.** On any other OS the flag is **ignored** — zpaq-std runs exactly as
  if it had not been passed (normal output, nothing silenced).
- Works for any long operation (`a` compress, `x`/`t` extract, …). No installer
  scripting, output redirection or progress files needed — the window is self-contained.
- **Progress is real.** When compressing, the bar follows what has been
  compressed, not what has been read: at `-m5` those are minutes apart.
- **A failure is shown as one.** On a non-zero exit the title says "Extraction
  failed" (or Compression / Test), the bar and the taskbar button turn red, the
  first error is shown (e.g. `bad checksum`, `Archive not found: …`), and the
  window closes on **Close** or by itself after **10 s**, so an unattended
  (`/VERYSILENT`) install never hangs. The exit code is unchanged: the
  installer should still check it.

## For GUIs: `pakka`, `-catpaqmode` and `-json`

Three interfaces, inherited from zpaqfranz, are meant for programs rather than people:

- **`-json`** (since 2.12.0, zpaqfranz 65.21): stdout is one JSON object per line and
  nothing else. `{"ev":"start","proto":1,"ver":"65.21o","cmd":"t"}` first (`ver` is
  zpaqfranz's version), then `msg` (a message with its `code` and `sev`: `E` error,
  `W` warning, `I` information), `text` (a line with no code), `prog` (progress: `ph`
  is `dec` reading the archive, `ext` adding, extracting or testing, `prg`, `lst`;
  `pct`, `done`, `tot`, `eta`), and `{"ev":"end","rc":0,"sec":1.234}` last, with the
  exit code of the process. The format only grows: skip what you do not know.
  `pakka -json` writes its list as JSON lines too.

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

