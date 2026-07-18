# ytool Precompressor (`-ytool`)

`-ytool` is zpaq-std's precompressor. It **replaces** the old preflate-based
`-pc`. A precompressor does not compress — it **expands** already-compressed
streams embedded in your files (a deflate stream inside a gzip/zip/pdf/png, a
JPEG, an MP3, a WAV, …) back into a form that zpaq's own CM codec + the `-ma:`
external pass can then compress **much** better than the pre-packed original.

The invariant is bit-exact: `decode(precomp(x)) == x`.

## What it is

[ytool](https://github.com/YadeWira/ytool) is an open-source Free Pascal
recreation of Razor12911's *xtool*. It is a separate binary plus a stack of
codec shared libraries — there is no clean C library to link — so zpaq-std talks
to it as an **external subprocess** through a single bridge
(`compressors/ytool/ytool_bridge.{h,cpp}`).

Codecs ytool can detect and expand: deflate (zlib / reflate / preflate),
JPEG (brunsli / packjpg), PNG (packpng), MP3 (packmp3), raw WAV/PCM
(flac / wavpack), LZO, LZ4, ZSTD.

## Usage

```bash
# Default: precompress with the standard codec set, then compress
zpaq-std a media.zpaq /photos -ytool -ma:flzma2:9

# Extract — the reverse (decode) is automatic and self-describing
zpaq-std x media.zpaq -to /restore
```

`-ytool` is worth it whenever the input contains packed streams (archives of
JPEGs, PDFs, PNGs, MP3s, zip/gz files). On already-raw data it finds nothing and
files are stored verbatim — no penalty beyond the scan.

### Custom parameters

Pass a codec list or raw ytool flags after a colon:

```bash
# Restrict to a codec subset (bare list -> becomes -m<list>)
zpaq-std a a.zpaq /data -ytool:preflate+brunsli

# Raw ytool flags (quote if there is a space)
zpaq-std a a.zpaq /data -ytool:"-mzlib -l0"
```

- A **bare codec list** (no leading `-`) is turned into `-m<list>`.
- Anything starting with `-` is passed through **verbatim**.
- `-l0` (store-only, no final lzma2) and `-t1` (single-thread → deterministic)
  are appended automatically if you did not specify `-l`/`-t` yourself.

There is **no universal best `-m`** — the ideal codec set is data-dependent. The
default set is a safe, broadly-good choice.

### Pointing at the ytool binary

zpaq-std resolves the ytool binary in this order:

1. an explicit path set at startup (reserved for a future `-ytool<path>` option),
2. the **`ZPAQ_YTOOL`** environment variable,
3. `ytool` on `PATH`.

```bash
ZPAQ_YTOOL=/opt/ytool/ytool zpaq-std a a.zpaq /data -ytool
```

## Runtime dependency ⚠

`-ytool` requires the **ytool binary and its shared libraries** to be present at
runtime. They are **not bundled** into zpaq-std (unlike the `-ma:` codecs). Ship
a matching ytool alongside zpaq-std, or `-ytool` cleanly falls back to storing
files verbatim (a warning, never corruption).

- Linux: ytool at e.g. `/opt/ytool/ytool` with its `.so` files reachable via
  `LD_LIBRARY_PATH`.
- Windows: `ytool.exe` + its `.dll` files in the same folder; point
  `ZPAQ_YTOOL` at `ytool.exe`.

Get ytool: <https://github.com/YadeWira/ytool/releases>

## Safe by construction

`-ytool` can never corrupt an archive:

1. **Verify-then-store.** At add time, a file is only stored as a ytool container
   if `decode(encode(x)) == x` was proven **byte-for-byte** first. Anything that
   fails the check (ytool absent, nothing to expand, an error, a mismatch) is
   stored **verbatim**.
2. **Authenticity by stored hash.** The container carries the original's
   size + CRC-32. On extract, the reversed bytes are re-checked against those
   stored values — authenticity is verified by the hash, **not** by re-encoding
   (which would be fragile because ytool's multi-thread precomp is not
   deterministic).
3. **Self-describing decode.** The `zYTL` container names the codec stream and
   the ytool version, so extraction needs no flags and warns on a
   producer/consumer version skew instead of guessing.

A poor parameter choice therefore only ever costs ratio — never correctness.

## Determinism & parallelism

Since ytool **≥ c052153**, precomp output is **thread-count-invariant** on Linux
(`-t1` == `-t4` == `-t8`, byte-for-byte — an earlier uninitialized field that
leaked stack bytes into the `.pmp` was fixed). zpaq-std still runs **one ytool
process per file in parallel** from its prefetch worker pool, and additionally
hands a lone/few large files more threads so they don't precompress
single-threaded — safe to do precisely because the output no longer depends on
the thread count. See **Platform status** below for the Windows caveat.

## Version compatibility

The `.pmp` codec streams are **cross-architecture** compatible (a Win-x64
archive extracts on Win-x86, verified byte-exact) but **not cross-version**
(ytool is pre-1.0; the stream format is not frozen). A version mismatch degrades
**safely** — the container's version guard emits a warning and the file is left
untouched, never decoded into garbage. **Ship a matched ytool per zpaq-std
release.**

## Container gating (`.tar` and other blobs)

`-ytool` normally decides whether to precompress a file from its first bytes (a
codec magic: gz, jpg, png, pdf, …). A **`.tar`** has no magic at offset 0 (its
`ustar` marker is at byte 257), so the streams *inside* a tarball used to be
invisible. Since v64.8j-pre5, a file with no offset-0 magic that looks like a
container — a POSIX tar header, or a very large blob — is probed with ytool's
cheap detect-only **`precomp -scan`**; if it reports streams, the file is
precompressed, otherwise stored verbatim. Small non-container files never pay a
scan. Needs ytool **≥ 5a6cb08** (which added `-scan`).

## Platform status ⚠

- **Linux:** fully confirmed — precomp is deterministic, container gating and
  thread-invariant `-t>1` validated end-to-end (byte-exact round-trips).
- **Windows:** **not yet at parity — two open ytool-side issues** (correctness
  is unaffected in both; files always round-trip byte-exact via the stored CRC):
  1. **Container gating is a no-op.** `precomp -scan` emits no `SCAN <n>` count
     on the Windows build (it works on Linux), so a `.tar` is stored verbatim
     instead of being probed. Plain magic-file precomp (gz/jpg/…) still works.
  2. **`preflate` is non-deterministic.** The deflate handler produces run-to-run
     byte differences in the `.pmp` (same size, decode correct; a suspected
     MinGW-specific `preflate_dll.dll` issue), so **dedup of deflate streams is
     weaker on Windows**.

  Verified on a real Win10 VM against ytool v0.9.7 (win-x64). Treat Windows
  `-ytool` as functional-but-not-at-parity until a fixed Windows ytool build
  lands.

## See also

- [[Internals]] — the `zYTL` container layout and the precompress pipeline.
- [[Usage]] — the `-ma:` external compressor table to pair with `-ytool`.
