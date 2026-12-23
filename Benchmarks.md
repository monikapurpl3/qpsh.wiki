All runs were on the same machine, comparing against MSYS2 (bash 5.2, GNU
make 4.4.1, gawk 5.x) with identical output.

## A real project: FFmpeg 9.1

The same source, options (`--disable-doc --disable-autodetect
--enable-gpl`) and compilers, each time from a clean environment, on 32
threads. In seconds:

| | MSVC (`cl`) | | clang (`clang-cl`) | | gcc | |
|---|---|---|---|---|---|---|
| | **qpsh** | MSYS2 | **qpsh** | MSYS2 | **qpsh** | MSYS2 |
| `configure` | **30** | 107 | **33** | 113 | **61** | 126 |
| `make -j32` | **78** | 121 | **100** | 128 | **155** | 185 |
| `make`, nothing to do | **0.8** | 2.9 | **1.0** | 3.3 | **0.4** | 2.6 |
| `make install` | **1.8** | 8.4 | **2.3** | 8.2 | **1.4** | 7.2 |

Both environments give the same `config.h` apart from folder names, and
all six `ffmpeg.exe` encode video. Most of the time in `make -j32` is the
compiler's own.

[`examples/build-ffmpeg.sh`](https://github.com/monikapurpl3/qpsh/blob/main/examples/build-ffmpeg.sh)
builds a fuller FFmpeg with qpsh alone: organic gets nasm and about 20
libraries (x264, x265, SVT-AV1, dav1d, opus, lame, freetype and more). There
is no MSYS2 and no manual setup: the Visual Studio environment loads by
itself.

## Shell

| workload | qpsh | MSYS2 bash |
|---|---|---|
| 2000 × `x=$(echo hi)` | 0.07 s | 47.6 s |
| 500 × `echo … \| { read …; }` | 0.30 s | 31.9 s |
| 100k shell function calls | 1.08 s | 5.2 s |
| 300k-iteration arithmetic loop | 0.83 s | 1.59 s |
| 300 native process spawns | 4.8 s | 14.0 s |

## make

| workload | qpsh make | MSYS2 make |
|---|---|---|
| CMake "Unix Makefiles" project, 48 C files, `-j32` | 1.30 s | 4.70 s |
| same, no-op rebuild | 0.70 s | 1.20 s |
| same, one file touched | 0.73 s | 1.86 s |
| recursive make, 4 sub-makes × 40 jobs of 0.2 s, `-j32` | 1.15 s | 6.51 s |
| 5000-target makefile, no-op | 0.27 s | 1.08 s |

In the recursive build the jobserver held exactly 32 concurrent jobs. The
ideal time for that workload is 1.0 s.

## awk

On a 100 MB file of 3.2M lines and 5 columns:

| program | qpsh awk | gawk (MSYS2) |
|---|---|---|
| `{s+=$3} END{print s}` | 0.4–0.6 s | 1.7 s |
| `-F, '{print $2}'` | 0.40 s | 1.55 s |
| `/foo/ {n++}` | 0.27–0.37 s | 4.0 s |
| word frequency (16M words) | 3.5–4.0 s | 13.1 s |

## gzip

Same machine (32 threads); best of five runs, including process start.

| | qpsh gzip | qpsh `gzip -p 1` | GNU gzip 1.14 |
|---|---|---|---|
| 20 MB text, `-9` | 0.20 s | 2.64 s | 2.76 s |
| 20 MB text, `-6` | 0.12 s | 0.90 s | 0.95 s |
| 6.7 MB binary, `-9` | 0.19 s | 1.16 s | 1.25 s |
| 6.7 MB binary, `-1` | 0.13 s | 0.22 s | 0.30 s |
| decompress 20 MB text | 0.14 s | | 0.15 s |
| decompress 6.7 MB binary | 0.10 s | | 0.12 s |

Compressed sizes are within ±0.12% of GNU's.

## Decoders in organic

These are zstd and bzip2 decoders written from scratch for conda packages.
Decompressing a 6 MB zstd file takes 0.10 s through qpsh, including
process start, against 0.31 s for the reference `zstd` from MSYS2.
