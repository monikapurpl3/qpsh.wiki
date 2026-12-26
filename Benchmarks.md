qpsh against MSYS2, on the same PC with the same input and the same output: a laptop
with a Core i9-13900HX (24 cores, 32 threads), 32 GB RAM and an NVMe SSD, with Microsoft
Defender on.

There are three questions, and they have different answers: how long real builds
take, how fast the tools get through big files, and what a small command costs.

## A real project: FFmpeg 9.1

The same source, options (`--disable-doc --disable-autodetect
--enable-gpl`) and compilers, each time from a clean environment, on 32
threads:

| | MSVC (`cl`) | | clang (`clang-cl`) | | gcc | |
|---|---|---|---|---|---|---|
| | **qpsh** | MSYS2 | **qpsh** | MSYS2 | **qpsh** | MSYS2 |
| `configure` | **30 s** | 107 s | **33 s** | 113 s | **61 s** | 126 s |
| `make -j32` | **78 s** | 121 s | **100 s** | 128 s | **155 s** | 185 s |
| `make`, nothing to do | **0.8 s** | 2.9 s | **1.0 s** | 3.3 s | **0.4 s** | 2.6 s |
| `make install` | **1.8 s** | 8.4 s | **2.3 s** | 8.2 s | **1.4 s** | 7.2 s |

Both environments give the same `config.h` apart from folder names, and
all six `ffmpeg.exe` encode video. Most of the time in `make -j32` is the
compiler's own.

[`examples/build-ffmpeg.sh`](https://github.com/monikapurpl3/qpsh/blob/main/examples/build-ffmpeg.sh)
builds a fuller FFmpeg with qpsh alone: organic gets nasm and about 20
libraries (x264, x265, SVT-AV1, dav1d, opus, lame, freetype and more). There
is no MSYS2 and no manual setup: the Visual Studio environment loads by
itself.

`./configure` of other projects with MinGW gcc:

| | expat | m4 | make | pcre2 | sed | xz |
|---|---:|---:|---:|---:|---:|---:|
| **qpsh** | **10 s** | **75 s** | **17 s** | **10 s** | **56 s** | **17 s** |
| MSYS2 | 86 s | 314 s | 110 s | 73 s | 231 s | 122 s |

Both of these used MSYS2 with bash 5.2; the rest of this page a current one.

### With every compiler

FFmpeg again, with `--disable-doc --disable-autodetect` and `make -j32`, one build at a
time on 26 December 2026. `configure` + `make`:

| | qpsh | MSYS2 | qpsh is |
|---|---:|---:|---:|
| gcc (MinGW) | 50 s + 129 s | 112 s + 178 s | 1.6× faster |
| `cl` | 28 s + 83 s | 96 s + 134 s | 2.1× faster |
| `clang-cl` | 31 s + 104 s | 100 s + 152 s | 1.9× faster |
| LLVM's `clang` | 36 s + 95 s | doesn't build | |
| Intel's `icx-cl` | 41 s + 122 s | 114 s + 177 s | 1.8× faster |
| `zig cc` | 81 s + 98 s | 123 s + 153 s | 1.5× faster |
| llvm-mingw's `clang` | 46 s + 78 s | 105 s + 140 s | 2.0× faster |

What each of them needs before that is in [[Native toolchains]].

## More jobs: `make -j`

The time with more jobs, and how many times faster than with one. Each run alone, on 26
December 2026. The first build is 400 recipes of plain shell work: a test, `sed`, a
redirection and `mv`. The second is three of FFmpeg's libraries with gcc, where the compiler
does nearly all the work.

| 400 shell recipes | -j1 | -j2 | -j4 | -j8 | -j16 | -j32 |
|---|---:|---:|---:|---:|---:|---:|
| MSYS2 | 42.3 s | 20.5 s (2.1×) | 11.4 s (3.7×) | 8.9 s (4.8×) | 8.9 s (4.8×) | 9.1 s (4.7×) |
| **qpsh** | **0.34 s** | **0.25 s** | **0.18 s** | **0.20 s** | **0.20 s** | **0.22 s** |

| 3 FFmpeg libraries | -j1 | -j2 | -j4 | -j8 | -j16 | -j32 |
|---|---:|---:|---:|---:|---:|---:|
| MSYS2 | 134.0 s | 69.0 s (1.9×) | 40.2 s (3.3×) | 29.6 s (4.5×) | 27.5 s (4.9×) | 27.6 s (4.9×) |
| **qpsh** | **119.3 s** | **63.3 s** (1.9×) | **36.4 s** (3.3×) | **27.0 s** (4.4×) | **24.8 s** (4.8×) | **24.0 s** (5.0×) |

* A recipe takes MSYS2 about 100 ms, most of it for starting `sh`, `sed` and `mv`. It gets
  no faster with more than 8 jobs, and 32 threads don't change that. qpsh runs all three
  inside itself: with one job it does in a third of a second what MSYS2 does in 9 with
  32.
* Compiling scales alike in both, since it is gcc that runs. There qpsh is 9 to 15%
  faster.

`bench/jobs.py` measures this.

## Big files

How fast a tool is once it runs. The input is 2 GiB of text like a log (512 MiB where
noted), already in the file cache, so starting the program doesn't count.
Speed is input per second (for the decompressors, `head`, `tail` and `tar x`, output), best of two runs,
on 23 December 2026:

| | MSYS2, MB/s | qpsh, MB/s | qpsh is |
|---|---:|---:|---:|
| `cat f \| wc -c` | 1,037 | 7,265 | 7.0× faster |
| `cat f > out` | 2,718 | 3,919 | 1.4× faster |
| `wc` | 244 | 877 | 3.6× faster |
| `wc -l` | 5,407 | 7,713 | 1.4× faster |
| `grep -c ERROR` | 2,076 | 4,436 | 2.1× faster |
| `grep -c`, no match | 2,186 | 6,754 | 3.1× faster |
| `grep -ci` | 975 | 1,565 | 1.6× faster |
| `grep -cE 'ERROR [0-9]+7 .*tion'` | 1,064 | 3,986 | 3.7× faster |
| `sed s/ERROR/error/` | 241 | 548 | 2.3× faster |
| `awk '{s+=$3} …'` | 323 | 565 | 1.8× faster |
| `awk`, counting words ¹ | 38 | 104 | 2.8× faster |
| `cut -d' ' -f2,3` | 42 | 1,614 | 39× faster |
| `tr a-z A-Z` | 717 | 1,911 | 2.7× faster |
| `head -n 10000000` | 664 | 2,078 | 3.1× faster |
| `tail -n 10000000` | 416 | 1,842 | 4.4× faster |
| `sort` ¹ | 209 | 405 | 1.9× faster |
| `sort -n -k3,3` ¹ | 198 | 227 | 1.1× faster |
| `uniq -c` | 35 | 900 | 25× faster |
| `md5sum` | 847 | 1,048 | 1.2× faster |
| `sha1sum` | 898 | 2,571 | 2.9× faster |
| `sha256sum` | 423 | 2,104 | 5.0× faster |
| `sha512sum` | 616 | 761 | 1.2× faster |
| `b2sum` | 1,001 | 1,221 | 1.2× faster |
| `cksum` | 5,272 | 6,393 | 1.2× faster |
| `base64` ¹ | 455 | 1,604 | 3.5× faster |
| `base64 -d` ¹ | 191 | 700 | 3.7× faster |
| `gzip` ¹ | 35 | 452 | 13× faster |
| `gzip -d` ¹ | 189 | 271 | 1.4× faster |
| `zstd` | 785 | 1,689 | 2.2× faster |
| `zstd -T1` | 247 | 239 | level |
| `zstd -d` | 1,012 | 1,167 | 1.2× faster |
| `xz -T0` ¹ | 23 | 23 | level |
| `xz -T1` ² | 2.3 | 2.4 | level |
| `xz -d` ¹ | 689 | 908 | 1.3× faster |
| `tar c`, one big file | 1,517 | 3,628 | 2.4× faster |
| `tar x`, one big file | 1,429 | 3,522 | 2.5× faster |

¹ 512 MiB of text &nbsp; ² 64 MiB

MSYS2: coreutils 9.0, grep 3.12, sed 4.10, gawk 5.4.2, gzip 1.15, xz 5.8.5, zstd 1.6.0, tar 1.35.

* Same library in both: `xz` (liblzma 5.8.5) and `zstd` (1.6.0). With the same number of
  threads they tie. `zstd` is ahead by default because qpsh uses all cores and the
  original four.
* `gzip` in qpsh compresses on all cores; GNU's has one.
* `cut` and `uniq` are that slow in MSYS2 with `LC_ALL=C` too.
* Memory: most of these need about 10 MB whatever the size; `zstd` and `xz` on all
  cores 0.5 to 0.9 GB. `sort` keeps everything in memory, about 1.6 times the file's
  size, while three quarters of the free memory are enough for that, and uses temporary files
  otherwise, as GNU's does.

`bench/throughput.py` in the repository measures this.

## Small commands

Scripts mostly run small commands, thousands of them, and there the tool's speed
hardly matters. MSYS2 starts a program for each one, which takes it 20 to 30 ms. In qpsh
the commands are part of the shell, and a call takes about 0.05 ms:

| | MSYS2 | qpsh |
|---|---:|---:|
| `cat` of a small file | 22 ms | 0.02 ms |
| 300 × `x=$(echo hi)` | 3.18 s | 0.8 ms |
| 200 × `echo x \| cat` | 8.38 s | 27 ms |
| 20,000 × `cd s/d; cd ../..` | 12.0 s | 1.23 s |
| 100,000 function calls | 659 ms | 118 ms |
| `while read` over a file | 3.95 s | 251 ms |
| `make`, 5,000 targets, nothing to do | 989 ms | 100 ms |
| `make`, archive with 3,000 members, nothing to do | 11.9 s | 91 ms |
| starting the shell itself | 17 ms | 9 ms |
| starting a Windows program | 26 ms | 12 ms |

The first three are hundreds or thousands of times faster, but that's MSYS2's process start
being avoided, not `cat` being faster. It's why `configure` is 4 to 8 times
faster, and why a build that is mostly compiling gains less.

`bench/commands.py` runs 236 such commands and shell operations in both and compares
the output too.

## Where MSYS2 is faster

**Unpacking thousands of small files.** 5,000 files with `tar x`:

| | MSYS2 | qpsh |
|---|---:|---:|
| drive C: (NTFS), unpack | 1.2 s | 1.6 s |
| the same, then read them once | 17.8 s | 1.9 s |
| a Dev Drive (ReFS), unpack | 0.45 s | 1.5 s |
| the same, then read them once | 1.05 s | 1.4 s |

It's Defender. It checks each file that a program writes when the program is one it
doesn't know, one file at a time, and leaves files from well-known programs until someone
reads them. You built your qpsh yourself, so nobody knows it. MSYS2's own `tar.exe` with
one byte added to it, so that Defender doesn't know it either, went from 72 to over 400 µs a
file; qpsh takes about 290.

## Your own PC

A build with profile-guided optimization (see [[Installing]]) is another 5 to
6% faster on average, and up to 13% in shell scripts.
