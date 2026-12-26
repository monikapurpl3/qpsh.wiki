qpsh against MSYS2, on the same PC with the same input and the same output: a laptop
with a Core i9-13900HX (24 cores, 32 threads), 32 GB RAM and an NVMe SSD, with Microsoft
Defender on.

There are three questions, and they have different answers: how long real builds
take, how fast the tools get through big files, and what a small command costs.

## Building projects

14 projects from their release archives, as their own instructions say: `configure` or
CMake, `make -j16` or Ninja, install, and a test of what came out. The same gcc 16.2 for
all three, one build at a time, on 26 December 2026:

| | | qpsh | w64devkit 2.12 | MSYS2 |
|---|---|---:|---:|---:|
| curl | `configure` | **67 s** | 153 s | 449 s |
| OpenSSL | Perl | **153 s** | fails | 347 s |
| libiconv | `configure` | **28 s** | 75 s | 210 s |
| xz | `configure` | **29 s** | 61 s | 158 s |
| libvpx | its own `configure` | **30 s** | fails | 99 s |
| Opus | `configure` | **11 s** | 39 s | 95 s |
| PCRE2 | `configure` | **21 s** | 35 s | 90 s |
| libxml2 | `configure` | **13 s** | 31 s | 88 s |
| SQLite | `configure` | **42 s** | 52 s | 85 s |
| dav1d | Meson | 26 s | **25 s** | 55 s |
| libjpeg-turbo | CMake | **20 s** | 21 s | 23 s |
| zlib | CMake | **4 s** | **4 s** | 5 s |
| Lua | make | **2 s** | **2 s** | 3 s |
| bzip2 | make | **2 s** | **2 s** | **2 s** |

The 12 that all three build take 4.4, 8.3 and 21 minutes together. The more of a build is
`configure` and small tools, the larger the difference. Where nearly all of it is compiling
there is little, or none, as with CMake and Ninja.

All of it ran on the processor's 8 fast cores: on the slow ones, where Windows puts
background work now and then, everything takes twice as long, whichever shell it is.
If anything, this PC favours MSYS2 a little.

What w64devkit lacks for two of them, and what it does better: [[Why qpsh]].

## With every compiler: FFmpeg

A large project (FFmpeg 9.1), with each compiler that qpsh knows. `--disable-doc
--disable-autodetect` and `make -j32`, one build at a time on 26 December 2026.
`configure` + `make`:

| | qpsh | MSYS2 | qpsh is |
|---|---:|---:|---:|
| gcc (MinGW) | 50 s + 129 s | 112 s + 178 s | 1.6× faster |
| `cl` | 28 s + 83 s | 96 s + 134 s | 2.1× faster |
| `clang-cl` | 31 s + 104 s | 100 s + 152 s | 1.9× faster |
| LLVM's `clang` | 36 s + 95 s | doesn't build | |
| Intel's `icx-cl` | 41 s + 122 s | 114 s + 177 s | 1.8× faster |
| `zig cc` | 81 s + 98 s | 123 s + 153 s | 1.5× faster |
| llvm-mingw's `clang` | 46 s + 78 s | 105 s + 140 s | 2.0× faster |

Both give the same `config.h` apart from folder names, and all the `ffmpeg.exe` encode
video. A second `make` with nothing to do takes 0.4 to 1 s in qpsh and 2.6 to 3.3 s in
MSYS2, `make install` 1.4 to 2.3 s and 7.2 to 8.4 s.

What each of them needs before that is in [[Native toolchains]].

## More jobs: `make -j`

The time with more jobs, and how many times faster than with one. Each run alone, on 26
December 2026. The first build is 400 recipes of plain shell work: a test, `sed`, a
redirection and `mv`. The second is three of FFmpeg's libraries with gcc, where the compiler
does nearly all the work.

| 400 shell recipes | -j1 | -j2 | -j4 | -j8 | -j16 | -j32 |
|---|---:|---:|---:|---:|---:|---:|
| MSYS2 | 44.1 s | 22.3 s (2.0×) | 14.4 s (3.1×) | 11.0 s (4.0×) | 10.9 s (4.0×) | 11.4 s (3.9×) |
| **qpsh** | **0.28 s** | **0.20 s** | **0.20 s** | **0.20 s** | **0.20 s** | **0.23 s** |

| 3 FFmpeg libraries | -j1 | -j2 | -j4 | -j8 | -j16 | -j32 |
|---|---:|---:|---:|---:|---:|---:|
| MSYS2 | 136.8 s | 70.5 s (1.9×) | 40.1 s (3.4×) | 31.4 s (4.4×) | 30.0 s (4.6×) | 28.0 s (4.9×) |
| **qpsh** | **120.0 s** | **62.7 s** (1.9×) | **37.0 s** (3.2×) | **29.0 s** (4.1×) | **27.3 s** (4.4×) | **24.5 s** (4.9×) |

* A recipe takes MSYS2 about 110 ms, most of it for starting `sh`, `sed` and `mv`. It gets
  no faster with more than 8 jobs, and 32 threads don't change that. qpsh runs all three
  inside itself: with one job it does in 0.3 seconds what MSYS2 does in 11 with 8 or more.
* Compiling scales alike in both, since it is gcc that runs. There qpsh is 8% to 15%
  faster.

Up to 16 jobs ran on the fast cores, 32 on all of them. `bench/jobs.py` measures this.

## Big files

How fast a tool is once it runs. The input is 2 GiB of text like a log (512 MiB where
noted), already in the file cache, so starting the program doesn't count.
Speed is input per second (for the decompressors, `head`, `tail` and `tar x`, output), best of two runs,
on the fast cores, on 26 December 2026:

| | MSYS2, MB/s | qpsh, MB/s | qpsh is |
|---|---:|---:|---:|
| `cat f \| wc -c` | 1,263 | 6,508 | 5.2× faster |
| `cat f > out` | 2,497 | 3,768 | 1.5× faster |
| `wc` | 245 | 5,804 | 24× faster |
| `wc -l` | 4,383 | 7,405 | 1.7× faster |
| `grep -c ERROR` | 1,952 | 4,130 | 2.1× faster |
| `grep -c`, no match | 2,085 | 6,136 | 2.9× faster |
| `grep -ci` | 1,003 | 1,432 | 1.4× faster |
| `grep -cE 'ERROR [0-9]+7 .*tion'` | 1,048 | 3,977 | 3.8× faster |
| `sed s/ERROR/error/` | 246 | 1,042 | 4.2× faster |
| `awk '{s+=$3} …'` | 333 | 598 | 1.8× faster |
| `awk`, counting words ¹ | 36 | 98 | 2.8× faster |
| `cut -d' ' -f2,3` | 41 | 1,639 | 40× faster |
| `tr a-z A-Z` | 536 | 2,360 | 4.4× faster |
| `head -n 10000000` | 500 | 2,026 | 4.0× faster |
| `tail -n 10000000` | 297 | 1,762 | 5.9× faster |
| `sort` ¹ | 209 | 697 | 3.3× faster |
| `sort -n -k3,3` ¹ | 188 | 577 | 3.1× faster |
| `uniq -c` | 36 | 902 | 25× faster |
| `md5sum` | 891 | 1,101 | 1.2× faster |
| `sha1sum` | 930 | 2,619 | 2.8× faster |
| `sha256sum` | 457 | 2,261 | 4.9× faster |
| `sha512sum` | 637 | 823 | 1.3× faster |
| `b2sum` | 1,063 | 1,294 | 1.2× faster |
| `cksum` | 5,238 | 6,711 | 1.3× faster |
| `base64` ¹ | 484 | 1,790 | 3.7× faster |
| `base64 -d` ¹ | 546 | 1,933 | 3.5× faster |
| `gzip` ¹ | 38 | 340 | 8.8× faster |
| `gzip -d` ¹ | 195 | 287 | 1.5× faster |
| `zstd` | 826 | 1,309 | 1.6× faster |
| `zstd -T1` | 251 | 247 | level |
| `zstd -d` | 1,018 | 1,249 | 1.2× faster |
| `xz -T0` ¹ | 17 | 17 | level |
| `xz -T1` ² | 2.3 | 2.4 | level |
| `xz -d` ¹ | 532 | 735 | 1.4× faster |
| `tar c`, one big file | 1,227 | 3,703 | 3.0× faster |
| `tar x`, one big file | 1,213 | 3,579 | 3.0× faster |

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
hardly matters. MSYS2 starts a program for each one, which takes it 25 to 30 ms. In qpsh
the commands are part of the shell. Each time includes starting the shell:

| | MSYS2 | qpsh |
|---|---:|---:|
| 300 × `x=$(echo hi)` | 4.6 s | 18 ms |
| 200 × `echo x \| cat` | 10.3 s | 18 ms |
| 200 × `sed` on a small file | 5.9 s | 83 ms |
| a loop, 100,000 steps | 528 ms | 39 ms |
| 50,000 function calls | 548 ms | 37 ms |
| 50,000 × `${x##*/}` and `${x%%.*}` | 529 ms | 37 ms |
| `while read` over 20,000 lines | 367 ms | 61 ms |
| `make`, 3,000 targets, nothing to do | 630 ms | 146 ms |
| `make -j8`, 200 recipes with `sed` and `mv` | 4.5 s | 104 ms |
| starting the shell itself | 22 ms | 16 ms |
| starting a Windows program | 31 ms | 16 ms |

The first three are up to hundreds of times faster, but that's MSYS2's process start being avoided,
not `cat` or `sed` being faster. It's why projects with a large `configure` script gain so
much, and why a build that is mostly compiling gains less.

[[Why qpsh]] has the same for w64devkit and busybox-w32. `bench/commands.py` runs 237 commands and
shell operations in both and compares the output too.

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
