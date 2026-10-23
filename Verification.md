# Verification

An archiver's only real promise is that what came out is what went in, so the
harness lives in the repo under **`test/testlab/`** (see its `LEEME.md`). Four
tools that measure different things:

| tool | what it checks |
|---|---|
| `difftest.sh A B` | two binaries agree: byte-identical archives, each reads the other's, same `l`/`t` verdict |
| `golden_gate.sh` | the current build still extracts `.zpaq` files written by **published** releases, with identical content and `t` == 0 |
| `os_msgs.sh A B` | destination shapes and the numbered messages — bare relative name, nonexistent chain, UTF-8, long paths, symlinks, unwritable directories, `-append` on an existing archive |
| `pin_corpus.sh` | pins the test corpus, so a comparison can't silently be run on different inputs |

`suite_*.sh` add round-trip sweeps over every `-ma` codec, every command,
corruption/robustness cases, `-tar`, Ctrl+C, the sylz plugin, `-mae`/`-mat`, `-sae`/`-sat` (several files per block included) and `-sa` with PJA; the corpus, golden archives and reference binaries
live outside the repo, with their sha256 manifests committed.

Before each release the whole battery runs against the previous release (`difftest`), the golden archives and Windows 7 x64 and x86; the release notes list what was checked.
