qpsh wants your existing scripts and makefiles to work unchanged. It is compared
with the originals all the time; this page shows how, and where it differs.

## How it's tested

| part | compared with | result |
|---|---|---|
| shell | bash 5.2, [Oils spec tests](https://github.com/oils-for-unix/oils/tree/master/spec): 2,429 cases | same output and status in 86.7% |
| shell | bash's own test suite | 87.7% of the expected lines (bash itself: 98.7%) |
| shell | bash 5.2 on Linux: 8,000 random scripts (`bench/fuzz.py shell`) | same output and status in 99.7% |
| shell | [bats-core](https://github.com/bats-core/bats-core) 1.14.0's own tests: 482 | 468 pass (bash: 469) |
| shell and tools | release `configure` scripts of expat, m4, make, pcre2, sed, xz | the same `config.h` as in MSYS2, 4–8 times faster; one line differs in m4's and make's |
| make | GNU make 4.4.1: 93 recorded cases | identical |
| make | dry runs of FFmpeg, zstd, Lua, json-fortran, nvbandwidth | identical |
| pkg-config | pkgconf | identical in the test suite |
| tools and shell | MSYS2's, 236 commands and shell operations on the same input (`bench/commands.py`) | identical output |
| all of it | 15 projects (curl, OpenSSL, SQLite, xz...) with gcc, clang and `cl`, [on GitHub after every change](Projects) | they build, and what comes out works |
| all of it | FFmpeg 9.1 with seven compilers | the same `config.h` as in MSYS2, working programs |

The numbers of the first two look lower than daily use feels. About half of the
differing Oils cases are interactive features tried without a terminal, `C:/…`
paths, or for Oils' own shell. In bash's suite most of the missing lines are about
locales that aren't UTF-8, history in scripts, lists of all variables, and
warnings. The scripts that run these suites and the full list of what
differs are in
[conformance/](https://github.com/monikapurpl3/qpsh/tree/main/conformance).

## Different on purpose

A script that works in bash should work in qpsh. Where doing it differently
is better on Windows, or just better, qpsh does:

* Paths are shown as `C:/Users/me`, which every Windows program understands
  (`/c/Users/me` is accepted).
* `IFS=:` doesn't split `C:/a:D:/b` inside the drive letters.
* Scripts saved with a byte order mark or in UTF-16 run.
* `cut -c` and `tr` count characters, not bytes, in UTF-8 text.
* `gzip` uses all processor cores.
* `make -j` without a number starts one job per logical processor instead of
  unlimited ones, and never runs two recipes for members of one archive at once.
* `make` tells you what's missing and what you have instead, and when a program
  can't start for lack of a DLL, the shell says which one.

## Not there

* Named pipes in the file system (`mkfifo`), setuid, and file owners: Windows
  has no counterpart.
* Strings can't hold NUL bytes or invalid UTF-8.
* make's rules for RCS and SCCS.
* Some commands: `fmt`, `pr`, `shred`, `getopt`, `zgrep`, `zless` and the like,
  `bzgrep`, `xzgrep`, `flock`, `uuidgen`, `locate` and a few rarer ones.

[[Shell]], [[Make]] and [[Stability and limits]] have the details of each part.
Found something else? That's a bug: please
[report it](https://github.com/monikapurpl3/qpsh/issues).
