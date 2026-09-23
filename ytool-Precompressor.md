# Removed features: `-ytool` and `-pc`

> This page used to document `-ytool`. It is kept under the same name so older
> links still land somewhere useful.

Both flags were **precompressors**: they expanded compressed streams embedded in
files (deflate inside zip/pdf/png, JPEG, MP3…) so that zpaq could compress them
better. Both are gone.

| flag | what it was | removed in |
|---|---|---|
| `-ytool` | handed files to the external [ytool](https://github.com/YadeWira/ytool) binary; never left the experimental stage | `v64.8j-pre19` |
| `-pc` | the older preflate-based precompressor; `-ytool` had replaced it | `v64.8j-pre14` |

With `-ytool` went **the last external dependency**: every zpaq-std flag now
works with nothing installed on the host.

## If you have an archive that used them

Unlike most removed options, these two **do** matter for old archives. They did
not store your original file: they stored a **container** (`zYTL` for `-ytool`,
`zPCF` for `-pc`), and code was needed to turn it back into the original. That
code is no longer in zpaq-std.

What the current version does is **detect** the container on extraction and say
so, per file, instead of leaving a compressed file on disk behind an "all OK":

```
00568! WARN: <file> is -ytool content, removed in v64.8j-pre19; this
        build cannot reverse it. Left COMPRESSED on disk
```

To get the original files back, extract with an older release:

| archive written with | extract with |
|---|---|
| `-ytool` | **`v64.8j-pre18`** or earlier, **plus the ytool binary** on the host |
| `-pc` | **`v64.8j-pre13`** or earlier |

Both are on the [Releases](https://github.com/YadeWira/zpaq-std/releases) page.

Archives written **without** these flags are unaffected.
