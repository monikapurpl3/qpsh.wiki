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

## Part by part

236 commands and shell operations, on the same input in both, measured on
23 December 2026 on a laptop with a Core i9-13900HX, 32 GB RAM and an NVMe SSD, with
Microsoft Defender on. MSYS2 is a current one (bash 5.3, coreutils 9.0, GNU make
4.4.1, gawk 5.4). "Typical" is the geometric mean:

| part | measured | qpsh is faster, typically | least | most |
|---|---:|---:|---:|---:|
| starting a shell or a Windows program | 2 | **2.0×** | 1.9× | 2.2× |
| shell language: loops, functions, `$(…)`, pipes… | 41 | **8.3×** | 1.06× | 4199× |
| reading and cutting text: `cat`, `cut`, `wc`, `tr`… | 35 | **11×** | 1.3× | 450× |
| `sort`, `uniq`, `diff`, `cmp`… | 10 | **6.4×** | 2.0× | 29× |
| `grep`, `sed`, `awk`, `m4` | 18 | **5.4×** | 2.3× | 19× |
| checksums and encodings | 11 | **3.0×** | 1.4× | 9.1× |
| files and folders: `ls`, `find`, `cp`, `rm`… | 19 | **6.1×** | 1.2× | 101× |
| archives and compression | 15 | **1.7×** | 0.74× | 9.2× |
| `make` | 2 | **32×** | 4.0× | 250× |
| one command on a small file, as scripts do | 83 | **452×** | 1.2× | 5493× |

Some of them:

| | MSYS2 | qpsh |
|---|---:|---:|
| 300 × `x=$(echo hi)` | 3.18 s | 0.8 ms |
| 200 × `echo x \| cat` | 8.38 s | 27 ms |
| 100,000 function calls | 659 ms | 118 ms |
| `while read` over a file | 3.95 s | 251 ms |
| 20,000 × `cd s/d; cd ../..` | 12.0 s | 1.23 s |
| 5,000 targets, nothing to do | 989 ms | 100 ms |
| archive with 3,000 members, nothing to do | 11.9 s | 91 ms |

What costs MSYS2 most is starting a program: it copies the whole shell process
first. In qpsh the commands are part of the shell.

**Slower than MSYS2:** unpacking an archive (`tar x`: 0.74×, `tar xJ`: 0.82×).
Defender scans the files as qpsh writes them; those written by MSYS2's tar it
scans later, when they are first read. Unpacking and reading them together is 9 times
faster in qpsh. `xz` and `lzma` use the same library in both and tie.

A build with profile-guided optimization (see [[Installing]]) is another 5 to
6% faster on average.

`bench/commands.py` in the repository measures all of this on your own PC, if you have
MSYS2.
